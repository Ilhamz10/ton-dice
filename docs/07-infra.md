# 07 — Инфраструктура

Docker Compose на одном VPS. PostgreSQL — managed (Neon или аналог), не в контейнере: за бэкапы и восстановление базы с чужими деньгами не стоит отвечать самому.

Минимальный VPS: 4 vCPU / 8 GB RAM / 80 GB SSD.

## docker-compose.yml

```yaml
name: ton-dice

services:
  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD}
    volumes: [redis-data:/data]
    healthcheck:
      test: ["CMD", "redis-cli", "--no-auth-warning", "-a", "${REDIS_PASSWORD}", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    restart: unless-stopped
    networks: [internal]

  nats:
    image: nats:2.10-alpine
    command: >
      --jetstream --store_dir /data
      --user ${NATS_USER} --pass ${NATS_PASSWORD}
      --http_port 8222
    volumes: [nats-data:/data]
    healthcheck:
      test: ["CMD", "wget", "-q", "-O-", "http://localhost:8222/healthz"]
      interval: 10s
      retries: 5
    restart: unless-stopped
    networks: [internal]

  core-api:
    build:
      context: .
      dockerfile: infra/docker/Dockerfile.nest
      args: { APP: core-api }
    env_file: [.env]
    environment:
      SERVICE_NAME: core-api
      DATABASE_URL: ${DATABASE_URL_CORE}
    depends_on:
      redis: { condition: service_healthy }
      nats:  { condition: service_healthy }
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://localhost:3000/health/ready').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 15s
      timeout: 5s
      retries: 5
      start_period: 30s
    restart: unless-stopped
    networks: [internal]
    # публичного порта нет — только через nginx

  game-service:
    build:
      context: .
      dockerfile: infra/docker/Dockerfile.nest
      args: { APP: game-service }
    env_file: [.env]
    environment:
      SERVICE_NAME: game-service
      DATABASE_URL: ${DATABASE_URL_GAME}
    depends_on:
      nats: { condition: service_healthy }
    restart: unless-stopped
    networks: [internal]

  payment-service:
    build:
      context: .
      dockerfile: infra/docker/Dockerfile.nest
      args: { APP: payment-service }
    env_file: [.env]
    environment:
      SERVICE_NAME: payment-service
      DATABASE_URL: ${DATABASE_URL_PAY}
    depends_on:
      nats:  { condition: service_healthy }
      redis: { condition: service_healthy }
    deploy:
      replicas: 1        # ⚠ НИКОГДА не увеличивать: конфликт seqno кошелька
    restart: unless-stopped
    networks: [internal]

  nginx:
    image: nginx:1.27-alpine
    ports: ["80:80", "443:443"]
    volumes:
      - ./infra/nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./apps/web/dist:/var/www/web:ro
      - certbot-conf:/etc/letsencrypt:ro
    depends_on: [core-api]
    restart: unless-stopped
    networks: [internal]

volumes:
  redis-data:
  nats-data:
  certbot-conf:

networks:
  internal:
    driver: bridge
```

`docker-compose.dev.yml` дополнительно поднимает локальный postgres и adminer.

## Dockerfile для сервисов NestJS

```dockerfile
# infra/docker/Dockerfile.nest
FROM node:22-alpine AS base
RUN corepack enable
WORKDIR /repo

FROM base AS deps
COPY pnpm-lock.yaml pnpm-workspace.yaml package.json ./
COPY packages ./packages
COPY apps ./apps
RUN pnpm install --frozen-lockfile

FROM deps AS build
ARG APP
RUN pnpm turbo build --filter=@ton-dice/${APP}...

FROM base AS runtime
ARG APP
ENV NODE_ENV=production
RUN addgroup -S app && adduser -S app -G app
COPY --from=build --chown=app:app /repo/node_modules ./node_modules
COPY --from=build --chown=app:app /repo/packages ./packages
COPY --from=build --chown=app:app /repo/apps/${APP}/dist ./dist
COPY --from=build --chown=app:app /repo/apps/${APP}/package.json ./
USER app
CMD ["node", "dist/main.js"]
```

`.dockerignore` обязателен, иначе `node_modules` уедут в образ:
```
node_modules
**/node_modules
**/dist
.git
*.md
.env*
```

## nginx

```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=20r/s;

upstream core_api { server core-api:3000; }

server {
    listen 80;
    server_name app.example.com;
    location /.well-known/acme-challenge/ { root /var/www/certbot; }
    location / { return 301 https://$host$request_uri; }
}

server {
    listen 443 ssl;
    http2 on;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;

    # SPA
    location / {
        root /var/www/web;
        try_files $uri $uri/ /index.html;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }
    location = /index.html { root /var/www/web; add_header Cache-Control "no-store"; }

    # API — тот же origin, поэтому httpOnly-куки работают без CORS
    location /api/ {
        proxy_pass http://core_api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        limit_req zone=api burst=40 nodelay;
        client_max_body_size 1m;
    }

    # WebSocket
    location /socket.io/ {
        proxy_pass http://core_api;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }

    add_header Strict-Transport-Security "max-age=63072000" always;
    add_header X-Content-Type-Options nosniff always;
    add_header Referrer-Policy no-referrer always;
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' https://telegram.org; connect-src 'self' wss://app.example.com https://tonapi.io https://toncenter.com; img-src 'self' data: https:; style-src 'self' 'unsafe-inline'; frame-ancestors https://web.telegram.org https://telegram.org" always;
    # X-Frame-Options НЕ ставим: мини-апп открывается в iframe Telegram
}
```

## Переменные окружения

```bash
# ── Общее ────────────────────────────────────────────
NODE_ENV=production
APP_URL=https://app.example.com
LOG_LEVEL=info

# ── Telegram ─────────────────────────────────────────
TELEGRAM_BOT_TOKEN=                # только core-api. НИКОГДА не в VITE_*
TELEGRAM_ADMIN_CHAT_ID=

# ── JWT ──────────────────────────────────────────────
JWT_PRIVATE_KEY=                   # RS256, PEM
JWT_PUBLIC_KEY=
ACCESS_TOKEN_TTL=15m
REFRESH_TOKEN_TTL=30d

# ── БД (роль на сервис) ──────────────────────────────
DATABASE_URL_CORE=postgres://core_api:...@host/db?sslmode=require
DATABASE_URL_GAME=postgres://game_svc:...@host/db?sslmode=require
DATABASE_URL_PAY=postgres://pay_svc:...@host/db?sslmode=require

# ── Инфраструктура ───────────────────────────────────
REDIS_URL=redis://:${REDIS_PASSWORD}@redis:6379
REDIS_PASSWORD=
NATS_URL=nats://${NATS_USER}:${NATS_PASSWORD}@nats:4222
NATS_USER=
NATS_PASSWORD=

# ── TON ──────────────────────────────────────────────
TON_NETWORK=mainnet
TON_TREASURY_ADDRESS=
TON_HOT_WALLET_MNEMONIC=           # ⚠ ТОЛЬКО payment-service
TONAPI_KEY=
TONCENTER_API_KEY=
DEPOSIT_POLL_INTERVAL_MS=10000
WITHDRAWAL_VALID_SECONDS=90

# ── Экономика (дублируется в wallet.settings, env как фолбэк) ──
RAKE_BPS=1000
MAX_STAKE_NANO=500000000           # 0.5 TON на старте
MIN_DEPOSIT_NANO=100000000
MIN_WITHDRAWAL_NANO=500000000
WITHDRAWAL_AUTO_APPROVE_NANO=10000000000

# ── Фронтенд (всё публично, ничего секретного) ───────
VITE_API_URL=/api
VITE_TON_TREASURY_ADDRESS=
VITE_TON_MANIFEST_URL=https://app.example.com/tonconnect-manifest.json
VITE_SENTRY_DSN=
```

**Правило:** `TELEGRAM_BOT_TOKEN` и `TON_HOT_WALLET_MNEMONIC` передаются только тем сервисам, которым нужны. `game-service` не должен видеть мнемонику кошелька — если игровой код скомпрометирован, ключи остаются недоступны.

## Изоляция секретов по сервисам

| Секрет | core-api | game-service | payment-service |
|---|:---:|:---:|:---:|
| `TELEGRAM_BOT_TOKEN` | ✅ | ❌ | ❌ |
| `TON_HOT_WALLET_MNEMONIC` | ❌ | ❌ | ✅ |
| `JWT_PRIVATE_KEY` | ✅ | ❌ | ❌ |
| `DATABASE_URL_*` | только свой | только свой | только свой |

В Compose это делается через отдельные `env_file` на сервис, а не один общий `.env` на всех.

## Наблюдаемость

- **Логи:** pino в JSON, обязательный `correlationId`, рождающийся в `core-api` и протаскиваемый через все NATS-сообщения. Сбор — `docker compose logs` на старте, Loki при росте.
- **Sentry** на фронте и всех трёх сервисах.
- **Метрики:** `/metrics` в формате Prometheus. Технические (latency, ошибки, лаг очередей, пул БД) и бизнесовые: депозиты в час, комиссия за день, средний winrate, объём висящих резервов, результат последней реконсиляции.
- **Алерты в Telegram админам:** провал реконсиляции, `payment-service` недоступен, очередь выводов больше 10, winrate игрока выше 65% на 100+ партиях, всплеск 5xx.
- **Никогда не логировать:** мнемонику, токены, `initData`, содержимое кук.

## Бэкапы

- База — managed, автобэкапы провайдера. Проверить, что настроен **point-in-time recovery**.
- Раз в неделю — тестовое восстановление в отдельную базу. Непроверенный бэкап не считается бэкапом.
- Мнемоника горячего кошелька — офлайн, в двух физических местах.

## Деплой

```bash
git pull
pnpm install --frozen-lockfile
pnpm turbo build --filter=@ton-dice/web         # статика для nginx
pnpm db:migrate                                  # миграции всех схем
docker compose build
docker compose up -d
docker compose ps                                # проверить healthcheck
```

Даунтайм — 20–40 секунд, соединения рвутся. Именно поэтому корректный реконнект на фронте (`docs/06-frontend.md`) обязателен: для игроков перезапуск должен быть незаметен.

Порядок при обновлении с миграциями: сначала миграции, совместимые со старым кодом, потом деплой. Не наоборот.

## Когда переходить на Kubernetes

Не раньше, чем появится хотя бы одно из: второй разработчик в инфраструктуре, потребность в нулевом даунтайме, стабильно больше нескольких тысяч одновременных соединений.

Чтобы переход остался дешёвым, соблюдай 12-factor с самого начала — конфиг только из env, сервисы stateless, логи в stdout, health-эндпоинты, graceful shutdown (`app.enableShutdownHooks()`), ничего не пишется на локальный диск. Это не требует дополнительных усилий сейчас, но экономит недели потом.
