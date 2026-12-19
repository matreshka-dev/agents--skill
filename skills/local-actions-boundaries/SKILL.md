---
name: local-actions-boundaries
description: >-
  Как совмещать LocalAction и серверный handler в одном событии: local-действие
  не вызывают внутри server callback, а объявляют рядом, с учётом порядка и
  ошибок. Применять при ревью и правке dialog, popover, button, form и entry.
---

# LocalAction и серверный handler в одном событии

`LocalAction` выполняется на клиенте, а серверный handler (`() => { … }`) — на BFF, поэтому вызов `component.local.*` или `instance.local.*` внутри тела handler ничего не сделает: действие нужно отдать клиенту, а не исполнить на сервере.

```ts
// не сработает: код callback выполняется на BFF
onClick: () => {
  dialog.local.close();
};
```

Local-действие передавай прямо в свойство события или в массив действий, рядом с серверной частью:

```ts
button(
  { onClick: [sidebarOpenRef.local.set(false), dialog.local.close()] },
  [text("Закрыть")],
);

onClick: [() => clearErrors(), dialog.local.close()];
```

То же относится к любому локальному эффекту: `close`, `local.set(...)`, анимации, clipboard. Какой target выбрать — `component` или `instance`, см. `prefer-local-actions`.

## Когда эффект остаётся на сервере

Если эффект часть серверного сценария и должен случиться только при его успехе, оставь его в handler серверной командой:

```ts
onClick: () => {
  saveChanges();
  dialog.close();
};
```

Local подходит, когда эффект происходит всегда, независимо от результата серверной работы. Закрывать entry локально до серверной операции нельзя, если при ошибке он должен остаться открытым; порядок действий в массиве должен соответствовать сценарию.

Сохранение, очистка контекста, проверки, навигация и доменная логика в любом случае остаются в server handler.

## Local + server для loading

Типичное сочетание: сразу заблокировать UI локально, а работу сделать на сервере.

```ts
button(
  {
    onClick: [
      this.context.local.set({ loading: true }, { sync: false }),
      async () => {
        await this.orders.submit();
        this.context.set({ loading: false });
      },
    ],
  },
  [text("Отправить")],
);
```

Критические проверки всё равно остаются в handler. Полноценный рецепт с защитой от повторной отправки — `prevent-duplicate-form-submit`.

Связанные скиллы: `prefer-local-actions`, `instant-ui-set-context-value`.
