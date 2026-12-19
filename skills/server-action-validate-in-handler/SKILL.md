---
name: server-action-validate-in-handler
description: >-
  Объясняет, что conditions у действий Matreshka BFF проверяются только на клиенте,
  поэтому права и инварианты нужно проверять в обработчике ServerAction.
  Применяй при добавлении ServerAction и ревью серверных обработчиков с авторизацией.
---

# Проверки в серверном обработчике

`conditions` у действия (`LocalAction`, `ServerAction`, анимации и т. д.) вычисляются только на клиенте. Они экономят лишние сообщения на BFF и лишние клиентские действия, но защитой не являются: контекст на момент срабатывания обработчика может устареть, а при нестрогой валидации — быть подменён злоумышленником. Поэтому права и инварианты проверяй в самом обработчике, а не в `conditions` и не по `this.context.get(...)`.

```typescript
new ServerAction(async () => {
  const userId = this.session.userId(); // источник авторизации
  const orderId = this.context.get("orderId");

  const allowed = await this.orders.canCancel(userId, orderId);
  if (!allowed) {
    return;
  }

  await this.orders.cancel(orderId);
});
```

Проверку делай перед любым побочным эффектом (запись, оплата, удаление) — через сервис или API с данными авторизации. `conditions` оставь для UX, например не слать interaction, пока `loading === true`.

## Как диспетчеризуется ServerAction

- Клиент снимает `conditions` по исходному Context до выполнения действий из того же массива.
- Для каждого прошедшего фильтр `server-interaction` в сообщение уходит его индекс в `interactions[event][]` (индексы считаются вместе с local actions из этого массива).
- BFF выполняет только `ServerAction` с индексами из `handlers` и conditions повторно не проверяет.
- Если ни один server-handler фильтр не прошёл, interaction на BFF вообще не отправляется.

Несколько `ServerAction` на одно событие с разными (в том числе взаимоисключающими) `conditions` — нормальный паттерн: клиент передаст индексы только тех, что прошли снимок. Для критичных операций guard в handler всё равно нужен.

Связанные скиллы: `prevent-duplicate-form-submit`, `return-server-action-promise`, `context-zod-draft-not-live-strict`.
