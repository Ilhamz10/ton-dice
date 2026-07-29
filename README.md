# TON Dice — инструкции для агента

Игра в кости на TON внутри Telegram Mini App. Гибридная бэкенд-архитектура: 3 сервиса, NATS, PostgreSQL, Docker Compose. Фронтенд — React SPA по методологии FSD.

Разработчик один. Приложение работает с реальными деньгами пользователей.

## Документация

Читай перед работой над соответствующей частью:

| Файл | Когда нужен |
|---|---|
| `docs/01-architecture.md` | Границы сервисов, кто за что отвечает |
| `docs/02-data-model.md` | Любая работа с БД, полный DDL |
| `docs/03-contracts.md` | Любое межсервисное взаимодействие, NATS |
| `docs/04-money.md` | **Обязательно** перед любым кодом, касающимся балансов |
| `docs/05-game-rules.md` | Игровая логика, provably fair |
| `docs/06-frontend.md` | Любая работа в `apps/web` |
| `docs/07-infra.md` | Docker, nginx, env, деплой |
| `docs/08-roadmap.md` | Список задач с критериями приёмки |

## Правила, нарушение которых недопустимо

### Деньги

1. **Все суммы — `bigint` в nanoTON.** Никогда `number`, никогда `float`. В БД — `BIGINT`. 1 TON = 1_000_000_000n.
2. **Арифметика денег — только через `@ton-dice/money`.** Не пиши расчёты руками на месте.
3. **Балансы изменяет только модуль `wallet` внутри `core-api`.** Ни `game-service`, ни `payment-service` не имеют доступа к схеме `wallet` — они отправляют команды через NATS.
4. **Списание — всегда `UPDATE ... WHERE balance >= amount` с проверкой количества затронутых строк.** Никогда «прочитал, проверил в JS, записал».
5. **Каждая денежная операция идемпотентна** — по внешнему ключу (`reservationId`, `idempotencyKey`, `txHash+lt`).
6. **Проводки в `ledger_entries` неизменяемы.** Никаких `UPDATE`/`DELETE`. Ошибка исправляется обратной проводкой.
7. Округление комиссии — всегда вниз (целочисленное деление `bigint`).

### Случайность

8. **Только `crypto.randomBytes` и `crypto.createHmac`.** `Math.random()` в кодовой базе бэкенда запрещён — ESLint это проверяет.
9. Генерация бросков — только через `@ton-dice/fairness`. Не дублируй логику.
10. `serverSeed` не покидает сервер до завершения игры.

### Доверие к вводу

11. **Клиент присылает только намерения, никогда результаты.** Значения кубиков, счёт, факт победы, суммы выигрыша вычисляет сервер.
12. `userId` берётся **только** из проверенной сессии, никогда из тела запроса или параметров.
13. Каждый вход валидируется Zod-схемой из `@ton-dice/contracts` — и HTTP, и WebSocket, и внутренние NATS-сообщения.

### Код

14. TypeScript `strict: true`. `any` запрещён — ESLint ошибка. Для неизвестных данных используй `unknown` + Zod.
15. Никаких секретов в коде и в логах. `BOT_TOKEN`, мнемоника кошелька, токены — только через env.
16. Все внешние вызовы (NATS, TON API, БД) — с таймаутом.
17. Ошибки наружу отдаются кодом из общего перечня, детали пишутся в лог с `correlationId`.

## Стек

- **Монорепо:** pnpm workspaces + Turborepo
- **Бэкенд:** NestJS 11, TypeScript strict, Drizzle ORM, PostgreSQL 16
- **Шина:** NATS 2.10 + JetStream
- **Кэш/локи:** Redis 7
- **Фронтенд:** React 19, Vite 6, TypeScript, Zustand, TanStack Query v5, Tailwind, socket.io-client
- **Блокчейн:** `@ton/ton`, `@ton/crypto`, TON Connect UI
- **Тесты:** Vitest (unit + integration через Testcontainers), Playwright (e2e)
- **Инфра:** Docker Compose, nginx

## Структура репозитория

```
apps/
  web/              React SPA (FSD)
  core-api/         Публичный HTTP + WebSocket. Модули: auth, users, wallet, admin, realtime
  game-service/     Движок игры, provably fair, матчмейкинг, бот. Только NATS
  payment-service/  TON: депозиты и выводы. Только NATS. ВСЕГДА одна реплика
packages/
  contracts/        Zod-схемы всех команд и событий — единственный источник правды
  money/            bigint-арифметика nanoTON, расчёт комиссии
  fairness/         HMAC-RNG, provably fair
  nest-common/      Логгер, фильтры ошибок, health, tracing, NATS-обёртки
  config/           Общие eslint/tsconfig/prettier
infra/
  docker/           docker-compose.yml, Dockerfile'ы
  nginx/
docs/
```

## Конвенции

**Именование NATS:** команды `<домен>.<действие>` (`wallet.reserve`), события `evt.<домен>.<сущность>.<действие в прошедшем>` (`evt.game.finished`).

**Формат HTTP-ответа:**
```ts
{ ok: true, data: T }
{ ok: false, error: { code: string, message: string } }
```

**Файлы:** `kebab-case.ts`. Классы `PascalCase`, переменные `camelCase`, константы `SCREAMING_SNAKE`.

**Коммиты:** Conventional Commits (`feat(wallet): ...`, `fix(game): ...`).

**Ветки:** `feat/<область>-<кратко>`.

## Порядок работы над задачей

1. Прочитай задачу в `docs/08-roadmap.md` и упомянутые в ней документы.
2. Если задача касается денег — перечитай `docs/04-money.md` целиком.
3. Реализуй.
4. Напиши тесты (для денежного и игрового кода — обязательно, включая тест на гонку).
5. Проверь все пункты «Готово когда» из задачи.
6. Прогони `pnpm lint && pnpm typecheck && pnpm test`.

## Чего не делать без явного запроса

- Не подключай новые зависимости, если задача решается имеющимися.
- Не создавай абстракции «на будущее». Три сервиса — не повод для фабрик фабрик.
- Не выноси модули `wallet`/`auth`/`users` в отдельные сервисы — это осознанное решение (см. `docs/01-architecture.md`).
- Не меняй правила игры или экономику — они зафиксированы в `docs/05-game-rules.md`.
- Не трогай `packages/contracts` без обновления всех потребителей.
