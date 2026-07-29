# 03 — Контракты

Все схемы живут в `packages/contracts` и являются единственным источником правды. Изменил схему — TypeScript немедленно ломает всех потребителей на сборке.

## Структура пакета

```
packages/contracts/src/
  common.ts        Nano, коды ошибок, конверт ответа
  wallet/          commands.ts  events.ts
  game/            commands.ts  events.ts
  payment/         commands.ts  events.ts
  user/            events.ts
  http/            dto для REST
  ws/              события WebSocket
  subjects.ts      карта субъектов NATS
  index.ts
```

## Общее

```ts
import { z } from 'zod';

/** nanoTON. В JSON передаётся строкой — bigint не сериализуется. */
export const NanoSchema = z.string().regex(/^\d+$/).transform(BigInt);
export const NanoOut = (v: bigint) => v.toString();

export const ErrorCode = z.enum([
  'UNAUTHORIZED', 'FORBIDDEN', 'NOT_FOUND', 'VALIDATION_FAILED',
  'INSUFFICIENT_FUNDS', 'RESERVATION_NOT_FOUND', 'RESERVATION_EXPIRED',
  'GAME_NOT_ACTIVE', 'NOT_YOUR_TURN', 'TURN_EXPIRED', 'STALE_MOVE',
  'ALREADY_IN_GAME', 'STAKE_NOT_ALLOWED', 'TARGET_SCORE_NOT_ALLOWED',
  'WITHDRAWAL_LIMIT', 'WITHDRAWAL_COOLDOWN', 'ADDRESS_INVALID',
  'MAINTENANCE', 'RATE_LIMITED', 'INTERNAL',
]);

export const EnvelopeSchema = z.object({
  correlationId: z.string().uuid(),
  issuedAt: z.string().datetime(),
});
```

## Субъекты NATS

```ts
export const SUBJECTS = {
  wallet: {
    reserve:             'wallet.reserve',
    lockReservations:    'wallet.lockReservations',
    releaseReservations: 'wallet.releaseReservations',
    settleGame:          'wallet.settleGame',
    getBalance:          'wallet.getBalance',
    creditDeposit:       'wallet.creditDeposit',
    reserveWithdrawal:   'wallet.reserveWithdrawal',
    commitWithdrawal:    'wallet.commitWithdrawal',
  },
  game: {
    create:    'game.create',
    join:      'game.join',
    roll:      'game.roll',
    leave:     'game.leave',
    getState:  'game.getState',
    listLobby: 'game.listLobby',
    getHistory:'game.getHistory',
    getFairness:'game.getFairness',
  },
  payment: {
    createDepositIntent: 'payment.createDepositIntent',
    requestWithdrawal:   'payment.requestWithdrawal',
    getTreasuryBalance:  'payment.getTreasuryBalance',
    listWithdrawals:     'payment.listWithdrawals',
  },
  events: {
    balanceUpdated:      'evt.wallet.balance.updated',
    rakeCollected:       'evt.wallet.rake.collected',
    gameCreated:         'evt.game.created',
    gameStarted:         'evt.game.started',
    gameMoveMade:        'evt.game.move.made',
    gameTurnChanged:     'evt.game.turn.changed',
    gameFinished:        'evt.game.finished',
    gameCancelled:       'evt.game.cancelled',
    depositDetected:     'evt.payment.deposit.detected',
    depositCredited:     'evt.payment.deposit.credited',
    withdrawalSent:      'evt.payment.withdrawal.sent',
    withdrawalConfirmed: 'evt.payment.withdrawal.confirmed',
    withdrawalFailed:    'evt.payment.withdrawal.failed',
    userBanned:          'evt.user.banned',
    reconciliationFailed:'evt.system.reconciliation.failed',
  },
} as const;
```

## Команды wallet

```ts
export const ReserveCmd = z.object({
  reservationId: z.string().min(1),        // 'game:{gameId}:user:{userId}'
  userId: z.coerce.bigint(),
  amount: NanoSchema,
  purpose: z.enum(['game_stake', 'withdrawal']),
  ttlSeconds: z.number().int().min(10).max(600).default(60),
  refType: z.string().optional(),
  refId: z.string().optional(),
});
export const ReserveResult = z.object({
  reservationId: z.string(),
  status: z.enum(['held']),
  balanceAfter: z.string(),
});

export const SettleGameCmd = z.object({
  idempotencyKey: z.string(),              // 'settle:{gameId}'
  gameId: z.string(),
  reservationIds: z.array(z.string()).min(1),
  winnerUserId: z.coerce.bigint().nullable(),   // null = ничья, возврат без комиссии
  rakeBps: z.number().int().min(0).max(5000),
});
export const SettleGameResult = z.object({
  pot: z.string(),
  rake: z.string(),
  payout: z.string(),
  balances: z.array(z.object({ userId: z.string(), balance: z.string() })),
});

export const ReleaseReservationsCmd = z.object({
  reservationIds: z.array(z.string()).min(1),
  reason: z.string(),
});

export const LockReservationsCmd = z.object({
  reservationIds: z.array(z.string()).min(1),   // снимает TTL перед расчётом
});

export const CreditDepositCmd = z.object({
  idempotencyKey: z.string(),              // 'deposit:{txHash}:{lt}'
  userId: z.coerce.bigint(),
  amount: NanoSchema,
  txHash: z.string(),
});
```

## Команды game

```ts
export const CreateGameCmd = z.object({
  userId: z.coerce.bigint(),
  mode: z.enum(['bot', 'pvp']),
  stake: NanoSchema,
  targetScore: z.number().int(),
  diceCount: z.number().int().min(1).max(3).default(2),
  clientSeed: z.string().min(8).max(64),
  idempotencyKey: z.string(),
});

export const JoinGameCmd = z.object({
  userId: z.coerce.bigint(),
  gameId: z.string(),
  clientSeed: z.string().min(8).max(64),
});

export const RollCmd = z.object({
  userId: z.coerce.bigint(),
  gameId: z.string(),
  expectedMoveNumber: z.number().int().min(0),   // защита от повтора
});

export const GameSnapshot = z.object({
  id: z.string(),
  mode: z.enum(['bot', 'pvp']),
  status: z.enum(['waiting','pending_funds','active','settling','finished','cancelled']),
  targetScore: z.number(),
  diceCount: z.number(),
  stake: z.string(),
  rakeBps: z.number(),
  pot: z.string(),
  players: z.array(z.object({
    slot: z.number(),
    userId: z.string().nullable(),
    isBot: z.boolean(),
    username: z.string().nullable(),
    score: z.number(),
    result: z.string().nullable(),
  })),
  currentTurnSlot: z.number().nullable(),
  turnDeadline: z.string().datetime().nullable(),
  nextMoveNumber: z.number(),
  lastMove: z.object({
    slot: z.number(), dice: z.array(z.number()),
    rollTotal: z.number(), scoreAfter: z.number(),
  }).nullable(),
  winnerSlot: z.number().nullable(),
  isDraw: z.boolean(),
  serverSeedHash: z.string(),
  serverSeed: z.string().nullable(),      // только при status='finished'
});
```

## События

```ts
export const BaseEvent = z.object({
  eventId: z.string().uuid(),
  occurredAt: z.string().datetime(),
  correlationId: z.string().uuid().optional(),
  version: z.literal(1),
});

export const BalanceUpdatedEvent = BaseEvent.extend({
  userId: z.string(),
  balance: z.string(),
  delta: z.string(),
  reason: z.string(),
});

export const GameFinishedEvent = BaseEvent.extend({
  gameId: z.string(),
  winnerUserId: z.string().nullable(),
  isDraw: z.boolean(),
  pot: z.string(), rake: z.string(), payout: z.string(),
  players: z.array(z.object({ userId: z.string().nullable(), slot: z.number(), score: z.number() })),
  serverSeed: z.string(),
});

export const DepositDetectedEvent = BaseEvent.extend({
  depositId: z.string(),
  userId: z.string(),
  amount: z.string(),
  txHash: z.string(),
  txLt: z.string(),
});
```

`eventId` используется потребителями для дедупликации через `processed_events`.

---

## HTTP API (core-api)

Все ответы в конверте `{ ok, data } | { ok: false, error: { code, message } }`.
Авторизация — httpOnly-кука с access-JWT. Мутирующие запросы требуют заголовок `Idempotency-Key`.

```
POST   /api/auth/telegram          { initData }              → сессия в куках
POST   /api/auth/refresh                                     → ротация
POST   /api/auth/logout

GET    /api/me                                               → профиль + баланс + активная игра
GET    /api/wallet/balance
GET    /api/wallet/transactions    ?cursor&limit             → леджер пользователя
POST   /api/wallet/deposit-intent                            → { memo, treasuryAddress, minAmount }
POST   /api/wallet/withdraw        { toAddress, amount }
GET    /api/wallet/withdrawals

GET    /api/games/lobby            ?stake&targetScore
POST   /api/games                  { mode, stake, targetScore, diceCount, clientSeed }
GET    /api/games/:id
POST   /api/games/:id/join         { clientSeed }
POST   /api/games/:id/leave
GET    /api/games/:id/fairness
GET    /api/games/history          ?cursor&limit

GET    /api/leaderboard            ?period=day|week|all
GET    /api/settings                                         → публичные лимиты и rake

POST   /api/admin/**                                         → отдельная авторизация + 2FA
GET    /health/live  /health/ready
```

## WebSocket (socket.io, namespace `/`)

Авторизация в handshake по той же куке. Комната партии — `game:{id}`, персональная — `user:{id}`.

**Клиент → сервер:**
```ts
'game:join'      { gameId }
'game:roll'      { gameId, expectedMoveNumber }
'game:leave'     { gameId }
'lobby:subscribe' {}
```

**Сервер → клиент:**
```ts
'game:state'      GameSnapshot          // полный снапшот после каждого изменения
'game:finished'   { snapshot, payout }
'game:error'      { code, message }
'balance:updated' { balance, delta, reason }
'lobby:updated'   { games: LobbyItem[] }
'maintenance'     { enabled }
```

**Правила:**
- Сервер всегда шлёт **полный снапшот**, а не дельту — потерянный пакет не рассинхронизирует клиента.
- Rate limit на сокет: 5 событий в секунду, превышение → предупреждение, повторное → дисконнект.
- Каждое входящее сообщение валидируется Zod. Сокет — такой же недоверенный вход, как HTTP.
- Клиент при `connect`/реконнекте заново шлёт `game:join` и получает актуальное состояние.
