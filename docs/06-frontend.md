# 06 — Фронтенд

React 19 + Vite 6 + TypeScript strict. Zustand для клиентского состояния, TanStack Query для серверного. Методология Feature-Sliced Design.

## Структура

```
apps/web/src/
  app/
    providers/     QueryProvider, RouterProvider, TelegramProvider,
                   TonConnectProvider, SocketProvider, ErrorBoundary
    router/        описание маршрутов
    styles/        глобальные стили, темизация Telegram
    index.tsx

  pages/           композиция виджетов, ноль бизнес-логики
    home/  game/  wallet/  history/  leaderboard/  fairness/

  widgets/
    game-board/         поле партии: счёт, кубики, кнопка, таймер
    lobby-list/         список открытых партий
    balance-card/       баланс + кнопки пополнить/вывести
    deposit-sheet/      шторка пополнения
    withdraw-sheet/     шторка вывода
    transaction-list/
    game-result-modal/
    bottom-nav/

  features/
    auth-telegram/  connect-wallet/  create-game/  join-game/
    roll-dice/  leave-game/  deposit-ton/  withdraw-ton/  verify-fairness/

  entities/
    user/  wallet/  game/  move/  transaction/

  shared/
    api/       http-client, socket-client, generated-типы из @ton-dice/contracts
    ui/        Button, Sheet, Dice, Amount, Skeleton, Toast, Spinner, Timer
    lib/       formatTon, useCountdown, cn, haptics
    config/    routes, env, constants
    types/
```

## Правила FSD

Порядок слоёв, импорт **только вниз**:

```
app → pages → widgets → features → entities → shared
```

1. Слайсы одного слоя **не импортируют друг друга**. `features/roll-dice` ничего не знает про `features/join-game`. Нужна связь — композиция поднимается в `widgets` или `pages`.
2. Импорт только через публичный API слайса:
   `@/features/roll-dice` ✅  ·  `@/features/roll-dice/ui/RollButton` ❌
3. Сегменты внутри слайса: `ui` (вёрстка) · `model` (стор, типы, чистая логика) · `api` (запросы) · `lib` (утилиты слайса) · `config`.
4. Кросс-сущностные связи — через нотацию `@x`: `entities/game/@x/user.ts`.

**Граница entity и feature на примере:** `entities/game/ui/DiceView` умеет *показать* выпавшие кости — это про данные. `features/roll-dice/ui/RollDiceButton` умеет *инициировать* бросок — это про действие.

**Автоматический контроль обязателен:** `steiger` + `eslint-plugin-boundaries` + правило `no-internal-modules`. Отдельный шаг в CI, который валит сборку при нарушении. Без автоматики FSD размывается за пару месяцев.

## Пример слайса

```
features/roll-dice/
  ui/RollDiceButton.tsx     кнопка, состояния disabled/loading/cooldown
  model/use-roll.ts         мутация, блокировка двойного клика, оптимистичная анимация
  api/roll.ts               socket.emit('game:roll', { gameId, expectedMoveNumber })
  lib/animate-dice.ts
  index.ts                  export { RollDiceButton }
```

## Разделение состояния

Частая ошибка в этом стеке — дублировать серверные данные в Zustand. Разделение жёсткое:

| TanStack Query — серверная правда | Zustand — клиентское состояние |
|---|---|
| Профиль, баланс, история транзакций | Живое состояние текущей партии (приходит по WS) |
| Список партий в лобби | Статус сокета: connecting / online / reconnecting |
| История игр, лидерборд | UI: открытые шторки, модалки, выбранная ставка |
| Публичные настройки (rake, лимиты) | Черновик формы вывода |

**Мост между ними** — в `SocketProvider`. События WS не переписывают кэш вручную, а обновляют его точечно или инвалидируют:

```ts
socket.on('balance:updated', ({ balance }) => {
  queryClient.setQueryData(['wallet', 'balance'], { balance });
});

socket.on('game:state', (snapshot) => {
  useGameStore.getState().applySnapshot(snapshot);
});

socket.on('game:finished', () => {
  queryClient.invalidateQueries({ queryKey: ['games', 'history'] });
  queryClient.invalidateQueries({ queryKey: ['wallet'] });
});
```

**Сторы Zustand — по слайсам, не один глобальный:**
- `entities/game/model/game-store.ts` — состояние активной партии;
- `shared/api/socket-store.ts` — статус соединения;
- `app/providers/ui-store.ts` — модалки и шторки.

Обязательно селекторы (`useGameStore(s => s.myScore)`), иначе всё дерево ре-рендерится на каждый бросок.

## Ключи TanStack Query

```ts
['me']
['wallet', 'balance']
['wallet', 'transactions', { cursor }]
['wallet', 'withdrawals']
['games', 'lobby', filters]
['games', 'history', { cursor }]
['games', gameId]
['settings']
['leaderboard', period]
```

`staleTime` для `settings` — 5 минут, для баланса — 0 (обновляется через WS).

## Специфика Telegram Mini App

- `viewport.expand()` при старте.
- Учитывать `safe-area-inset-bottom`, иначе кнопки уедут под системную панель на iOS.
- Тема: читать CSS-переменные Telegram (`--tg-theme-bg-color`, `--tg-theme-button-color` и др.), поддержать светлую и тёмную.
- Использовать нативные `BackButton` и `MainButton` там, где уместно — это заметно повышает ощущение «родного» приложения.
- `hapticFeedback` на бросок и на результат.
- Приложение открывается в iframe Telegram, поэтому `X-Frame-Options: DENY` ставить нельзя — только `frame-ancestors` в CSP.

## Работа с деньгами на клиенте

- Суммы приходят строками, хранятся строками, для арифметики — `BigInt`. **Никогда `parseFloat`.**
- Отображение через `formatTon` из `shared/lib`: 9 знаков после запятой, обрезка незначащих нулей.
- Ввод суммы вывода — строка, валидация регуляркой, конвертация в nanoTON через `toNano`.
- Клиент **никогда не вычисляет** выигрыш, комиссию или счёт — только отображает то, что пришло с сервера.

## Анимация броска

Оптимистичная, но без выдумывания результата:

1. По клику кубики начинают крутиться немедленно.
2. Через 100–300 мс приходит `game:state` с настоящими значениями.
3. Анимация «доезжает» до полученных значений и останавливается.

Если ответ не пришёл за 3 секунды — показать индикатор переподключения, не подставлять случайные числа.

## Реконнект

При событии `connect` (в том числе после разрыва) клиент заново отправляет `game:join` для активной партии и получает полный снапшот. Состояние никогда не собирается из накопленных дельт.

Деплой бэкенда вызывает короткий разрыв соединений — корректный реконнект делает его незаметным для игроков. Это не опциональная полировка, а требование.

## Производительность

- Code splitting по маршрутам.
- Целевой initial bundle: **< 200 КБ gzip**. Мобильный интернет.
- `React.memo` на `DiceView` и элементы списка лобби.
- Изображения — WebP, иконки — SVG-спрайт.

## Тесты

- **Vitest:** `formatTon` / `toNano`, селекторы сторов, редьюсер применения снапшота, `rollDice` из `@ton-dice/fairness` (тот же тест, что на бэкенде — гарантия совпадения проверки честности).
- **Playwright:** авторизация с mock-`initData`, создание партии, PvP в двух контекстах браузера, реконнект в середине партии, просрочка хода.
