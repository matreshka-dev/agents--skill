---
name: return-server-action-promise
description: >-
  Обработчики ServerAction и серверных событий Matreshka BFF должны возвращать или
  await-ить асинхронную работу, иначе reject не попадёт в client.error$.
  Применяй при написании и ревью async onClick, onSubmit, lifecycle-обработчиков и ServerAction.
---

# Возвращай Promise из ServerAction

`ServerAction` ловит reject только у того Promise, который вернул обработчик. Синхронный `throw` и ошибки после `await` внутри async-функции тоже попадают в `client.error$`. Но если спрятать вызов за внутренним `void`, обработчик вернёт `undefined`, BFF не увидит Promise, и reject станет unhandledRejection.

```typescript
// плохо: Promise скрыт, reject не попадёт в client.error$
onClick: () => {
  void this.save();
};

// хорошо: Promise возвращён
onClick: () => this.save();

// хорошо: async-обработчик ждёт и возвращает свой Promise
onClick: async () => {
  await this.save();
};
```

С явным `ServerAction` то же самое:

```typescript
// плохо: execute() получает undefined
new ServerAction(() => {
  void this.save();
});

// хорошо
new ServerAction(() => this.save());
new ServerAction(async () => {
  await this.save();
});
```

Механика такая: `ServerAction` перехватывает синхронный `throw`, смотрит на возвращённое значение, а если это Promise — подписывается на его `catch` и отправляет ошибку в `client.error$`.

`void` допустим только для намеренного fire-and-forget, когда вызываемый код сам полностью обрабатывает reject:

```typescript
onClick: () => {
  void this.runInBackground().catch((error) => {
    this.backgroundErrors.report(error);
  });
};
```

Если сомневаешься, возвращай Promise.
