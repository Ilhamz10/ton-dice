# 04 — Деньги

Самый ответственный документ. Читать целиком перед любой задачей, затрагивающей балансы.

## Базовые принципы

1. **Double-entry.** Баланс — не поле, которое меняют, а производная от неизменяемых проводок. Поле `accounts.balance` — кэш, обновляемый строго в той же транзакции, что и проводки.
2. **Сумма проводок любой операции = 0.** Всегда. Это то, что позволяет реконсиляции ловить ошибки.
3. **Всё в `bigint` nanoTON.** В JSON — строка, в БД — `BIGINT`.
4. **Идемпотентность на уровне БД**, а не на уровне проверок в коде: `UNIQUE`-констрейнты и `ON CONFLICT DO NOTHING`.
5. **Никогда не читай баланс, чтобы потом его записать.** Только `UPDATE ... WHERE balance >= amount`.

## Счета

| Счёт | Смысл |
|---|---|
| `user:{id}` | Доступные средства игрока |
| `reserved` | Средства, удержанные под ставки и выводы |
| `house_rake` | Заработок дома |
| `treasury` | Зеркало on-chain баланса казны |
| `liability` | Балансирующий счёт обязательств перед игроками |

**Проводки по операциям:**

```
Депозит N:        treasury +N,  liability −N,  user +N,  liability... 
                  → корректно: treasury +N, user +N, liability −2N? Нет.

Правильно:
Депозит N:        treasury  +N
                  liability −N        (обязательство выросло)
                  user:{id} +N
                  liability... 
```

Чтобы не путаться, используем простую двухсчётную модель:

```
Депозит N:              user:{id} +N,  liability −N
Резерв N:               user:{id} −N,  reserved  +N
Освобождение резерва N: reserved  −N,  user:{id} +N
Расчёт игры (pot=P, rake=R, payout=Y):
                        reserved  −P
                        winner    +Y
                        house_rake +R          (Y + R = P ✓)
Ничья:                  reserved  −P,  игрок A +stake,  игрок B +stake
Вывод N:                user:{id} −N,  liability +N
```

Счёт `treasury` ведётся отдельно и не участвует в пользовательских проводках — он сверяется с блокчейном в реконсиляции (инвариант 4 в `docs/02-data-model.md`).

## Резервирование — двухфазный протокол

Это то, что делает распределённые саги безопасными.

```
Фаза 1 — HOLD
  wallet.reserve { reservationId, userId, amount, ttlSeconds }
  → атомарно: user −amount, reserved +amount, reservation(status=held, expires_at)
  → повтор с тем же reservationId возвращает существующий резерв, не создаёт новый

Фаза 2 — исход
  wallet.lockReservations      снимает TTL (переход в status=locked) перед расчётом
  wallet.settleGame            фиксирует, распределяет выигрыш и комиссию
  wallet.releaseReservations   компенсация, возврат средств
```

**TTL — механизм самолечения.** Если `game-service` упал между двумя резервами, второй игрок не заблокирован навсегда: sweeper в `wallet` каждые 10 секунд освобождает резервы с истёкшим `expires_at`. Деньги возвращаются без вмешательства человека.

**Критический нюанс:** перед расчётом игры резервы обязательно переводятся в `locked` (TTL перестаёт действовать). Иначе есть окно, где sweeper освободит резерв, а `settleGame` следом выплатит выигрыш — двойная выплата.

## Реализация reserve

```ts
async reserve(cmd: ReserveCmd): Promise<ReserveResult> {
  return this.db.transaction(async (tx) => {
    // 1. Идемпотентность: резерв уже мог быть создан ретраем
    const existing = await tx.query.reservations.findFirst({
      where: eq(reservations.id, cmd.reservationId),
    });
    if (existing) {
      if (existing.amount !== cmd.amount || existing.userId !== cmd.userId) {
        throw new AppError('VALIDATION_FAILED', 'reservation key reuse with different params');
      }
      return toResult(existing);   // тот же ответ, без побочных эффектов
    }

    const account = await this.getUserAccount(tx, cmd.userId);

    // 2. Списание с проверкой в самом UPDATE — защита от гонки
    const updated = await tx.update(accounts)
      .set({ balance: sql`balance - ${cmd.amount}`, version: sql`version + 1` })
      .where(and(eq(accounts.id, account.id), gte(accounts.balance, cmd.amount)))
      .returning({ balance: accounts.balance });

    if (updated.length === 0) throw new AppError('INSUFFICIENT_FUNDS');

    await tx.update(accounts)
      .set({ balance: sql`balance + ${cmd.amount}` })
      .where(eq(accounts.kind, 'reserved'));

    // 3. Проводки — сумма равна нулю
    const transferId = randomUUID();
    await tx.insert(ledgerEntries).values([
      { transferId, accountId: account.id,      amount: -cmd.amount, type: 'reserve', refType: cmd.refType, refId: cmd.refId },
      { transferId, accountId: this.reservedId, amount:  cmd.amount, type: 'reserve', refType: cmd.refType, refId: cmd.refId },
    ]);

    // 4. Сам резерв
    await tx.insert(reservations).values({
      id: cmd.reservationId, accountId: account.id, userId: cmd.userId,
      amount: cmd.amount, status: 'held', purpose: cmd.purpose,
      refType: cmd.refType, refId: cmd.refId,
      expiresAt: new Date(Date.now() + cmd.ttlSeconds * 1000),
    });

    // 5. Событие через outbox — в этой же транзакции
    await tx.insert(outbox).values({
      eventType: SUBJECTS.events.balanceUpdated,
      payload: { userId: String(cmd.userId), balance: updated[0].balance.toString(), delta: `-${cmd.amount}`, reason: 'reserve' },
    });

    return { reservationId: cmd.reservationId, status: 'held', balanceAfter: updated[0].balance.toString() };
  });
}
```

Обрати внимание: три независимых рубежа защиты от овердрафта — `WHERE balance >= amount`, `CHECK (balance >= 0)` в БД, и проверка `updated.length`.

## Сага «старт игры»

```
game-service:
  1. INSERT game (status = pending_funds)
  2. wallet.reserve(игрок A)  [timeout 3s, до 2 ретраев с тем же reservationId]
  3. wallet.reserve(игрок B)  (в PvE — резерв со счёта house под ставку бота)
  4a. оба успешно → status = active, жребий первого хода, outbox: evt.game.started
  4b. любой сбой  → wallet.releaseReservations(успешные), status = cancelled
```

**Сценарии отказа и что происходит:**

| Что случилось | Результат |
|---|---|
| `game-service` упал между шагами 2 и 3 | Резерв A истекает по TTL через 60 с, деньги возвращаются автоматически |
| Timeout на шаге 2, но резерв создался | Ретрай с тем же `reservationId` вернёт существующий резерв. Дубля нет |
| У игрока B не хватило средств | Release резерва A, игра отменена, A получает деньги назад немедленно |
| `wallet` недоступен | Игра остаётся в `pending_funds`, sweeper `game-service` отменяет её через 2 минуты |

## Сага «завершение игры»

Сведена к одному вызову, чтобы вся денежная часть была одной ACID-транзакцией.

```
game-service:
  1. определил победителя → status = settling
  2. wallet.lockReservations([resA, resB])
  3. wallet.settleGame({ idempotencyKey: `settle:${gameId}`, ... })
  4. status = finished, раскрытие serverSeed, outbox: evt.game.finished
```

Если шаг 3 не получил ответа — retry-воркер `game-service` повторяет каждые 10 секунд с тем же `idempotencyKey`, пока не получит подтверждение. Резервы в статусе `locked` не истекают, поэтому средства никуда не денутся.

Расчёт внутри `wallet.settleGame` — одна транзакция:

```
pot    = сумма резервов
rake   = pot × rakeBps / 10000    (целочисленное деление, округление вниз)
payout = pot − rake
проводки: reserved −pot, winner +payout, house_rake +rake
резервы → committed
outbox: balance.updated ×N, rake.collected
```

Ничья: комиссия не берётся, каждому возвращается его ставка.

## Расчёт комиссии

```ts
// packages/money
export function calcRake(pot: bigint, rakeBps: number): { rake: bigint; payout: bigint } {
  if (rakeBps < 0 || rakeBps > 5000) throw new Error('invalid rakeBps');
  const rake = (pot * BigInt(rakeBps)) / 10_000n;   // деление bigint округляет вниз
  const payout = pot - rake;
  if (rake + payout !== pot) throw new Error('rake invariant broken');
  return { rake, payout };
}
```

Пример: ставка 10 TON с каждого, pot = 20 TON, rake 10% → дом получает 2 TON, победитель 18 TON, проигравший теряет свои 10 TON.

`rakeBps` фиксируется в записи игры при её создании — изменение настройки администратором не влияет на идущие партии.

## Депозиты

```
1. Игрок нажимает «+» → POST /api/wallet/deposit-intent
2. payment-service создаёт intent с memo вида 'd-7f3a91c2' (TTL 1 час)
3. Клиент через TON Connect отправляет транзакцию на адрес казны с этим комментарием
4. deposit-watcher опрашивает входящие транзакции казны каждые 10 секунд
5. Совпадение по memo → INSERT deposits (UNIQUE tx_hash+lt отсекает дубли)
   → outbox: evt.payment.deposit.detected
6. wallet потребляет событие → дедупликация по eventId → зачисление проводками
   → outbox: evt.wallet.balance.updated
7. core-api транслирует в WebSocket, notification шлёт сообщение в боте
```

**Обязательные к обработке случаи:**

- перевод без комментария или с чужим memo → `status='unmatched'`, ручная очередь, **деньги не теряются**;
- сумма меньше `min_deposit` → в ручную очередь;
- истёкший intent, но платёж пришёл → зачисляем по memo всё равно. **Memo не переиспользуется никогда**;
- перезапуск воркера → продолжаем с `last_processed_lt` из `payments.wallet_state`;
- дубликат обработки → `UNIQUE (tx_hash, tx_lt)`.

## Выводы

Самая опасная операция в системе.

**Порядок:**
```
1. POST /api/wallet/withdraw → проверки: не забанен, адрес валиден, лимиты,
   кулдаун после депозита, не maintenance
2. wallet.reserveWithdrawal — средства списываются НЕМЕДЛЕННО в резерв
   (иначе игрок закажет вывод и успеет проиграть те же деньги)
3. INSERT withdrawals (status=requested); если сумма > auto_approve → requires_review
4. withdrawal-worker (строго один экземпляр) берёт следующую заявку:
   - получает seqno кошелька
   - формирует сообщение с valid_until = now + 90 секунд
   - подписывает, отправляет, status=sent
5. Подтверждение: транзакция найдена в блокчейне → status=confirmed
   → wallet.commitWithdrawal (резерв → committed, проводка user −N, liability +N)
6. Неуспех: ТОЛЬКО после истечения valid_until и подтверждения отсутствия
   транзакции → status=failed → wallet.releaseReservations (возврат игроку)
```

**Правила, каждое из которых закрывает конкретный способ потерять деньги:**

| Правило | Что предотвращает |
|---|---|
| Один экземпляр воркера + leader-lock в Redis | Гонка за `seqno` → задвоенная отправка |
| `valid_until` 90 секунд | Зависшее сообщение не исполнится «внезапно» через час |
| Refund только после истечения `valid_until` | Двойная выплата: возврат + прошедшая транзакция |
| Резерв в момент создания заявки | Проигрыш средств, уже заказанных к выводу |
| `idempotency_key UNIQUE` | Двойная заявка от повторного клика |
| Whitelist: только адрес из TON Connect или адрес депозита | Кража после угона сессии |
| Ручное ревью выше порога | Крупная кража при пробое остальных рубежей |
| Дневной лимит и кулдаун после депозита | Отмывание, быстрый вывод при найденной уязвимости |
| Горячий кошелёк держит минимум | Ограничение ущерба при компрометации ключей |

## Реконсиляция

Джоб в `wallet`, каждые 5 минут, проверяет все семь инвариантов из `docs/02-data-model.md`.

При любом нарушении:
1. `maintenance_mode = true` — приём ставок и выводов останавливается;
2. `evt.system.reconciliation.failed` → алерт админам в Telegram;
3. подробности расхождения в лог с уровнем `fatal`.

Это единственная защита, которая работает против ошибок, которые не были предусмотрены заранее. Реализовать её нужно рано — в этапе 3, а не «когда-нибудь потом».
