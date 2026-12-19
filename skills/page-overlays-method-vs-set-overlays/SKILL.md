---
name: page-overlays-method-vs-set-overlays
description: >-
  Выбор между Page.overlays() и currentClientPlatform().setOverlays() в boot для
  FAB, нижних панелей и snackbar. Применять для наложений поверх страницы, но
  не для showDialog/showPopover и не для stack.overlays.
---

# Overlays страницы: `overlays()` и `setOverlays()`

Речь о компонентах, закреплённых на странице или клиенте через якоря `OverlayAnchor`. Модальные Dialog/Popover открываются через `showDialog` / `showPopover` — см. `dialog-vs-popover-platform`. Локальные бейджи на компоненте — `stack.overlays`, они описаны в docs (overlays.md).

Выбор простой:

- FAB, нижняя панель или snackbar, принадлежащие конкретной странице, — метод `protected overlays()` у `Page`. Это декларативно и живёт вместе со страницей.
- Глобальные overlays клиента, не привязанные к странице, — `currentClientPlatform().setOverlays([...])`, обычно в `boot()`.

В обоих случаях overlay создаётся только через `overlay({...})`: это класс, обычный объект не подойдёт. Якоря — `OverlayAnchor.*`, горизонтальные — `Start`/`End` (см. `layout-start-end-not-left-right`).

```typescript
class ListPage extends Page {
  protected overlays() {
    return [
      overlay({
        anchors: [OverlayAnchor.Bottom, OverlayAnchor.Center],
        component: button([text("Создать")]),
      }),
    ];
  }

  protected content() {
    return [text("Список")];
  }
}
```

```typescript
override async boot() {
  currentClientPlatform().setOverlays([
    overlay({
      anchors: [OverlayAnchor.Bottom, OverlayAnchor.Center],
      component: button([text("Создать")]),
    }),
  ]);

  return super.boot();
}
```

Если overlays в `boot()` зависят от `get()` из контекста, учти порядок с `super.boot()` — см. `context-init-in-boot`. Отступы под вырезы экрана для overlay — `safe-area-for-page-dialog-overlays`.
