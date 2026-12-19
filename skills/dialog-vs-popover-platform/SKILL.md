---
name: dialog-vs-popover-platform
description: >-
  Выбор между showDialog и showPopover (source или { anchor, source }) для
  подтверждений и контекстных меню. Применять при открытии слоёв из onClick, но
  не для Page.overlays() и stack.overlays.
---

# `showDialog` и `showPopover`

Это entry-слои через platform API. Декларативные `Page.overlays()` и `stack.overlays` — другое, см. `page-overlays-method-vs-set-overlays`.

- Подтверждение, отдельный ввод или любой слой без привязки к элементу — `showDialog(new Dialog({...}))`.
- Меню или действия рядом с кнопкой, карточкой, строкой — `showPopover(instance, new Popover({...}))`, где `instance` берётся из события.
- Открыли с одного элемента, а показать нужно у другого (шапка, поле) — `showPopover({ source, anchor }, popover)`: `source` приходит из `onClick`, `anchor` — заранее известный инстанс.

```typescript
button(
  {
    onClick: () => {
      currentClientPlatform().showDialog(
        new Dialog({ content: [text("Вы уверены?")] }),
      );
    },
  },
  [text("Удалить")],
);
```

```typescript
button(
  {
    onClick: ({ instance }) => {
      currentClientPlatform().showPopover(
        instance,
        new Popover({
          content: [button([text("Редактировать")]), button([text("Удалить")])],
        }),
      );
    },
  },
  [text("Действия")],
);
```

```typescript
// Клик по кнопке в строке, popover у шапки
// (headerInstance — createInstance или ref из boot)
button(
  {
    onClick: ({ instance }) => {
      currentClientPlatform().showPopover(
        { source: instance, anchor: headerInstance },
        new Popover({
          positionArea: PopoverPositionArea.LogicalBlockEnd,
          content: [/* … */],
        }),
      );
    },
  },
  [text("Фильтр")],
);
```

FAB и snackbar на странице — не `showDialog`, а `Page.overlays()`.

Связанные скиллы: `popover-viewport-size-limit` (лимит по экрану, `positionArea`, скролл), `entry-lifecycle-on-enter-leave` (Dialog/Popover как entry), `context-destroy-with-entry` (Context внутри dialog), `create-instance-before-serialize` (инстанс якоря popover), `safe-area-for-page-dialog-overlays` (safe area у Dialog).
