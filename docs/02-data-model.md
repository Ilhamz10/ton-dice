# 02 — Модель данных

PostgreSQL 16. Пять схем, роль на сервис. Все суммы — `BIGINT` в nanoTON.

## Роли и доступ

```sql
CREATE SCHEMA auth;
CREATE SCHEMA users;
CREATE SCHEMA wallet;
CREATE SCHEMA game;
CREATE SCHEMA payments;

CREATE ROLE core_api  LOGIN PASSWORD :'core_pw';
CREATE ROLE game_svc  LOGIN PASSWORD :'game_pw';
CREATE ROLE pay_svc   LOGIN PASSWORD :'pay_pw';

GRANT USAGE ON SCHEMA auth, users, wallet TO core_api;
GRANT USAGE ON SCHEMA game     TO game_svc;
GRANT USAGE ON SCHEMA payments TO pay_svc;

-- каждая роль получает права только на свою схему
GRANT ALL ON ALL TABLES IN SCHEMA auth, users, wallet TO core_api;
GRANT ALL ON ALL TABLES IN SCHEMA game     TO game_svc;
GRANT ALL ON ALL TABLES IN SCHEMA payments TO pay_svc;

ALTER DEFAULT PRIVILEGES FOR ROLE core_api IN SCHEMA auth, users, wallet
  GRANT ALL ON TABLES TO core_api;
-- аналогично для остальных

REVOKE ALL ON SCHEMA wallet FROM game_svc, pay_svc;
REVOKE ALL ON SCHEMA game   FROM core_api, pay_svc;
```

Схема `game` недоступна `core_api` намеренно: если понадобятся игровые данные — запрос через NATS.

---

## Схема `users`

```sql
CREATE TABLE users.users (
  id            bigserial PRIMARY KEY,
  telegram_id   bigint UNIQUE NOT NULL,
  username      text,
  first_name    text,
  last_name     text,
  language_code text,
  photo_url     text,
  is_premium    boolean NOT NULL DEFAULT false,
  is_banned     boolean NOT NULL DEFAULT false,
  ban_reason    text,
  banned_at     timestamptz,
  created_at    timestamptz NOT NULL DEFAULT now(),
  last_seen_at  timestamptz
);
CREATE INDEX ON users.users (telegram_id);

CREATE TABLE users.user_stats (
  user_id       bigint PRIMARY KEY REFERENCES users.users(id),
  games_played  int NOT NULL DEFAULT 0,
  games_won     int NOT NULL DEFAULT 0,
  total_wagered bigint NOT NULL DEFAULT 0,
  total_won     bigint NOT NULL DEFAULT 0,
  updated_at    timestamptz NOT NULL DEFAULT now()
);
```

---

## Схема `auth`

```sql
CREATE TABLE auth.refresh_tokens (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id       bigint NOT NULL,
  token_hash    text UNIQUE NOT NULL,     -- sha256 токена, сам токен не храним
  family_id     uuid NOT NULL,            -- цепочка ротации
  device_hash   text,
  ip            inet,
  expires_at    timestamptz NOT NULL,
  used_at       timestamptz,              -- одноразовость
  revoked_at    timestamptz,
  created_at    timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON auth.refresh_tokens (user_id);
CREATE INDEX ON auth.refresh_tokens (family_id);

CREATE TABLE auth.admin_users (
  user_id       bigint PRIMARY KEY,
  login         text UNIQUE NOT NULL,
  password_hash text NOT NULL,            -- argon2id
  totp_secret   text NOT NULL,
  role          text NOT NULL,            -- admin | support
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE auth.audit_log (
  id          bigserial PRIMARY KEY,
  actor_type  text NOT NULL,              -- user | admin | system
  actor_id    bigint,
  action      text NOT NULL,
  target_type text,
  target_id   text,
  payload     jsonb NOT NULL DEFAULT '{}',
  ip          inet,
  created_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON auth.audit_log (actor_id, created_at DESC);
```

---

## Схема `wallet` — ядро системы

```sql
CREATE TABLE wallet.accounts (
  id         bigserial PRIMARY KEY,
  kind       text NOT NULL,               -- user | house_rake | reserved | treasury | liability
  user_id    bigint,                      -- только для kind='user'
  currency   text NOT NULL DEFAULT 'TON',
  balance    bigint NOT NULL DEFAULT 0,
  version    bigint NOT NULL DEFAULT 0,
  created_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT balance_non_negative CHECK (balance >= 0)
);
CREATE UNIQUE INDEX ON wallet.accounts (user_id, currency) WHERE kind = 'user';
CREATE UNIQUE INDEX ON wallet.accounts (kind, currency) WHERE kind <> 'user';

CREATE TABLE wallet.ledger_entries (
  id          bigserial PRIMARY KEY,
  transfer_id uuid NOT NULL,              -- группа проводок одной операции
  account_id  bigint NOT NULL REFERENCES wallet.accounts(id),
  amount      bigint NOT NULL,            -- + приход, − расход
  type        text NOT NULL,              -- deposit|withdrawal|reserve|release|bet|payout|rake|refund|adjustment
  ref_type    text,                       -- game|deposit|withdrawal|manual
  ref_id      text,
  metadata    jsonb NOT NULL DEFAULT '{}',
  created_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON wallet.ledger_entries (account_id, created_at DESC);
CREATE INDEX ON wallet.ledger_entries (transfer_id);
CREATE INDEX ON wallet.ledger_entries (ref_type, ref_id);
-- UPDATE и DELETE запрещены триггером
```

```sql
CREATE OR REPLACE FUNCTION wallet.forbid_mutation() RETURNS trigger AS $$
BEGIN
  RAISE EXCEPTION 'ledger_entries immutable';
END $$ LANGUAGE plpgsql;

CREATE TRIGGER ledger_immutable
  BEFORE UPDATE OR DELETE ON wallet.ledger_entries
  FOR EACH ROW EXECUTE FUNCTION wallet.forbid_mutation();
```

```sql
CREATE TABLE wallet.reservations (
  id           text PRIMARY KEY,          -- 'game:{gameId}:user:{userId}' — идемпотентный ключ
  account_id   bigint NOT NULL REFERENCES wallet.accounts(id),
  user_id      bigint NOT NULL,
  amount       bigint NOT NULL CHECK (amount > 0),
  status       text NOT NULL,             -- held | locked | committed | released | expired
  purpose      text NOT NULL,             -- game_stake | withdrawal
  ref_type     text,
  ref_id       text,
  expires_at   timestamptz NOT NULL,      -- самолечение зависших саг
  created_at   timestamptz NOT NULL DEFAULT now(),
  settled_at   timestamptz
);
CREATE INDEX ON wallet.reservations (status, expires_at) WHERE status = 'held';
CREATE INDEX ON wallet.reservations (ref_type, ref_id);

CREATE TABLE wallet.idempotency_keys (
  key          text PRIMARY KEY,
  scope        text NOT NULL,
  request_hash text NOT NULL,
  response     jsonb,
  status       text NOT NULL,             -- in_progress | completed
  created_at   timestamptz NOT NULL DEFAULT now(),
  expires_at   timestamptz NOT NULL
);

CREATE TABLE wallet.outbox (
  id           bigserial PRIMARY KEY,
  event_type   text NOT NULL,
  payload      jsonb NOT NULL,
  aggregate_id text,
  published_at timestamptz,
  attempts     int NOT NULL DEFAULT 0,
  created_at   timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON wallet.outbox (created_at) WHERE published_at IS NULL;

CREATE TABLE wallet.processed_events (
  event_id     text NOT NULL,
  consumer     text NOT NULL,
  processed_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (event_id, consumer)
);

CREATE TABLE wallet.settings (
  key        text PRIMARY KEY,
  value      jsonb NOT NULL,
  updated_by bigint,
  updated_at timestamptz NOT NULL DEFAULT now()
);
```

**Начальные настройки:**
```
rake_bps                    1000            -- 10%
allowed_stakes              [500000000, 1000000000, 5000000000, 10000000000]
allowed_target_scores       [15, 30, 50]
max_stake                   500000000       -- 0.5 TON на старте, повышать вручную
min_deposit                 100000000       -- 0.1 TON
min_withdrawal              500000000       -- 0.5 TON
withdrawal_auto_approve     10000000000     -- 10 TON
withdrawal_daily_limit      50000000000
withdrawal_cooldown_hours   1
maintenance_mode            false
```

**Системные счета создаются миграцией:** `house_rake`, `reserved`, `treasury`, `liability`.

---

## Схема `game`

```sql
CREATE TABLE game.games (
  id                   bigserial PRIMARY KEY,
  mode                 text NOT NULL,      -- bot | pvp
  status               text NOT NULL,      -- waiting|pending_funds|active|settling|finished|cancelled
  target_score         int NOT NULL,
  dice_count           int NOT NULL DEFAULT 2,
  stake                bigint NOT NULL,
  rake_bps             int NOT NULL,       -- фиксируется при создании
  pot                  bigint NOT NULL DEFAULT 0,
  rake_amount          bigint,
  payout_amount        bigint,
  current_turn_slot    int,
  turn_deadline        timestamptz,
  turn_timeouts        int NOT NULL DEFAULT 0,
  first_slot           int,                -- кто ходит первым (жребий)
  winner_slot          int,
  is_draw              boolean NOT NULL DEFAULT false,
  version              int NOT NULL DEFAULT 0,
  created_by           bigint NOT NULL,
  created_at           timestamptz NOT NULL DEFAULT now(),
  started_at           timestamptz,
  finished_at          timestamptz
);
CREATE INDEX ON game.games (status, created_at DESC);
CREATE INDEX ON game.games (status, turn_deadline) WHERE status = 'active';

CREATE TABLE game.game_players (
  game_id     bigint NOT NULL REFERENCES game.games(id),
  slot        int NOT NULL CHECK (slot IN (0, 1)),
  user_id     bigint,                     -- NULL = бот
  is_bot      boolean NOT NULL DEFAULT false,
  score       int NOT NULL DEFAULT 0,
  client_seed text NOT NULL,
  result      text,                       -- win | lose | draw | forfeit
  PRIMARY KEY (game_id, slot)
);
CREATE UNIQUE INDEX ON game.game_players (game_id, user_id) WHERE user_id IS NOT NULL;
-- один пользователь не может занять оба слота

-- один пользователь — одна активная игра
CREATE UNIQUE INDEX one_active_game_per_user ON game.game_players (user_id)
  WHERE user_id IS NOT NULL AND result IS NULL;

CREATE TABLE game.game_moves (
  id          bigserial PRIMARY KEY,
  game_id     bigint NOT NULL REFERENCES game.games(id),
  move_number int NOT NULL,
  slot        int NOT NULL,
  user_id     bigint,
  dice        int[] NOT NULL,
  roll_total  int NOT NULL,
  score_after int NOT NULL,
  is_auto     boolean NOT NULL DEFAULT false,
  created_at  timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT uniq_move UNIQUE (game_id, move_number)
);

CREATE TABLE game.fairness_rounds (
  game_id              bigint PRIMARY KEY REFERENCES game.games(id),
  server_seed          text NOT NULL,     -- раскрывается только при finished
  server_seed_hash     text NOT NULL,
  combined_client_seed text NOT NULL,
  revealed_at          timestamptz
);

CREATE TABLE game.outbox (LIKE wallet.outbox INCLUDING ALL);
CREATE TABLE game.processed_events (LIKE wallet.processed_events INCLUDING ALL);
```

Индекс `one_active_game_per_user` — важная защита: он делает физически невозможным участие в двух партиях одновременно, даже при гонке запросов.

---

## Схема `payments`

```sql
CREATE TABLE payments.deposit_intents (
  id         bigserial PRIMARY KEY,
  user_id    bigint NOT NULL,
  memo       text UNIQUE NOT NULL,        -- уникальный комментарий к переводу
  status     text NOT NULL,               -- pending | credited | expired
  expires_at timestamptz NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON payments.deposit_intents (user_id, status);

CREATE TABLE payments.deposits (
  id           bigserial PRIMARY KEY,
  user_id      bigint,
  intent_id    bigint REFERENCES payments.deposit_intents(id),
  tx_hash      text NOT NULL,
  tx_lt        bigint NOT NULL,
  from_address text NOT NULL,
  amount       bigint NOT NULL,
  memo         text,
  status       text NOT NULL,             -- detected | credited | unmatched | rejected
  raw          jsonb,
  created_at   timestamptz NOT NULL DEFAULT now(),
  credited_at  timestamptz,
  CONSTRAINT uniq_tx UNIQUE (tx_hash, tx_lt)
);

CREATE TABLE payments.withdrawals (
  id              bigserial PRIMARY KEY,
  user_id         bigint NOT NULL,
  to_address      text NOT NULL,
  amount          bigint NOT NULL CHECK (amount > 0),
  network_fee     bigint NOT NULL DEFAULT 0,
  status          text NOT NULL,          -- requested|approved|processing|sent|confirmed|failed|rejected
  requires_review boolean NOT NULL DEFAULT false,
  reviewed_by     bigint,
  reviewed_at     timestamptz,
  reservation_id  text NOT NULL,          -- резерв в wallet
  seqno           int,
  valid_until     timestamptz,
  tx_hash         text,
  failure_reason  text,
  idempotency_key text UNIQUE NOT NULL,
  created_at      timestamptz NOT NULL DEFAULT now(),
  sent_at         timestamptz,
  confirmed_at    timestamptz
);
CREATE INDEX ON payments.withdrawals (status, created_at);
CREATE INDEX ON payments.withdrawals (user_id, created_at DESC);

CREATE TABLE payments.wallet_state (
  key        text PRIMARY KEY,            -- last_processed_lt, last_seqno
  value      text NOT NULL,
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE payments.outbox (LIKE wallet.outbox INCLUDING ALL);
CREATE TABLE payments.processed_events (LIKE wallet.processed_events INCLUDING ALL);
```

---

## Инварианты (проверяет реконсиляция каждые 5 минут)

1. `SELECT SUM(amount) FROM wallet.ledger_entries` = **0**.
2. Для каждого счёта: `accounts.balance` = `SUM(ledger_entries.amount)` по этому счёту.
3. Нет счетов с отрицательным балансом.
4. `SUM(balance) WHERE kind IN ('user','reserved','house_rake')` ≤ баланс казны on-chain − сумма выводов в статусе `sent`.
5. Нет резервов `status='held'` с `expires_at < now() - 5 минут`.
6. Нет игр в статусе `settling` дольше 2 минут.
7. Для каждой завершённой игры: `pot = stake × число игроков` и `payout_amount + rake_amount = pot`.

Любое нарушение → алерт админам в Telegram + автоматическое включение `maintenance_mode`.
