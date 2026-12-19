---
name: entry-lifecycle-on-enter-leave
description: >-
  У entry-компонентов (Page, Dialog, Popover) lifecycle и анимации задаются
  через `onEnter`/`onLeave`, а не `onShow`/`onHide`; `conditions` у них нет.
  Применять при правке lifecycle-обработчиков и анимаций появления/ухода.
---

# `onEnter` / `onLeave` у entry, `onShow` / `onHide` у остальных

У `Page`, `Dialog` и `Popover` собственный lifecycle: `onEnter` и `onLeave`, и `conditions` они не поддерживают. У обычных узлов (`stack`, `text`, `button`, `forEach`, …) — `onShow` и `onHide`, и `conditions` допустимы.

- `onEnter` — entry впервые показан клиенту.
- `onLeave` — entry начал уходить (окончательно ещё не уничтожен).
- `onShow` / `onHide` — узел появился или скрылся в дереве, в том числе из-за `conditions`.

```typescript
import { local } from "@matreshka/bff/core";

// функциональная форма
dialog(
  {
    onEnter: local.animate({ duration: 200, effects: { /* … */ } }),
    onLeave: local.animate({ duration: 200, effects: { /* … */ } }),
  },
  [text("Содержимое")],
);

// класс
class ConfirmDialog extends Dialog {
  protected content() {
    return [text("Содержимое")];
  }

  protected onEnter() {
    return local.animate({ duration: 200, effects: { /* … */ } });
  }

  protected onLeave() {
    return local.animate({ duration: 200, effects: { /* … */ } });
  }
}
```

Для узлов внутри дерева остаются `onShow`/`onHide`:

```typescript
stack(
  { onShow: local.animate({ duration: 250, effects: { /* opacity */ } }) },
  [text("Карточка")],
);
```

Чего у entry быть не должно: `onShow` на самом `Page` вместо `onEnter` и `conditions` на `Dialog` — видимостью entry управляют открытие и закрытие, а не условия.

```typescript
// плохо: у entry нет conditions
new Dialog({
  conditions: [when.defined(ref)],
  content: [text("…")],
});
```

Связанные: `context-destroy-with-entry`, `safe-area-for-page-dialog-overlays`.
