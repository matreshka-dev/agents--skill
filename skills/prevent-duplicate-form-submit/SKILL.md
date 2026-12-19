---
name: prevent-duplicate-form-submit
description: >-
  Защита формы Matreshka BFF от повторной отправки: флаг loading в Context,
  мгновенный ref.local.set(..., { sync: false }) на клиенте и ServerAction с условием.
  Применяй при создании и ревью форм, которые шлют запрос или запускают async-операцию.
---

# Защита формы от повторной отправки

Пока идёт запрос, пользователь может нажать кнопку ещё раз, и на BFF уйдёт второй interaction. Чтобы этого не было, заведи в `Context` булев флаг (например `loading`, по умолчанию `false`) и работай с ним так:

- при подтверждении первым делом ставь его в `true` на клиенте: `loadingRef.local.set(true, { sync: false })`;
- вешай на `ServerAction` условие `when.equals(loadingRef, false)`;
- после завершения операции, в том числе при ошибке, сбрасывай флаг на BFF: `loadingRef.set(false)` в `finally`.

Флаг нужен только клиенту для мгновенной блокировки. `{ sync: false }` не шлёт `context-values`, поэтому ключ `loading` не включай в Zod `schema` (подробности — `context-local-sync-false`). Условие на `ServerAction` тоже клиентское: BFF conditions не повторяет, так что идемпотентность и авторизацию проверяй в handler (`server-action-validate-in-handler`). Одной смены текста, видимости или доступности кнопки недостаточно: запрос уйдёт повторно, пока условия нет.

```typescript
const loadingRef = this.context.ref("loading");

const submitForm = [
  loadingRef.local.set(true, { sync: false }),
  new ServerAction(
    async () => {
      try {
        await signIn(this.context.get("login"), this.context.get("password"));
      } finally {
        loadingRef.set(false);
      }
    },
    { conditions: [when.equals(loadingRef, false)] },
  ),
];

return form({ onSubmit: submitForm }, [
  textInput(this.context.ref("login")),
  passwordInput(this.context.ref("password")),
  button(
    {
      onClick: submitForm,
      rules: [
        {
          conditions: [when.equals(loadingRef, true)],
          overrides: { content: [text("Отправляем...")] },
        },
      ],
    },
    [text("Отправить")],
  ),
]);
```

Клиент сначала отбирает действия по условиям, потом выполняет их. Поэтому при первой отправке `ServerAction` проходит условие по исходному `loading === false`, хотя соседний `local.set` тут же меняет флаг, а при следующем клике условие уже ложно.

Один список действий используется и в `form.onSubmit`, и в `button.onClick` — это приём из `form-submit-shared-handler`.

Связанные скиллы: `form-submit-shared-handler`, `context-local-sync-false`, `instant-ui-set-context-value`, `context-value-ref-in-api`, `rules-not-conditions-for-loading-ui` (текст кнопки через `rules`).
