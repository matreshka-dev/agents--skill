---
name: safe-area-for-page-dialog-overlays
description: >-
  Покрытие safe area (Top, Bottom, Start, End) в Page, Dialog и их overlays:
  каждая сторона ровно один раз на ветку дерева. Применять при создании и
  ревью страниц, диалогов и fullscreen-контента с учётом вырезов и системного UI.
---

# Safe area для Page, Dialog и overlays

Клиент не убирает вложенные safe area автоматически: если родитель и потомок оба содержат `SafeAreaSide.Top`, верхний inset добавится дважды. Поэтому в каждой ветке дерева каждая из четырёх сторон (`Top`, `Bottom`, `Start`, `End`) должна быть назначена ровно одному контейнеру.

Деревья проверяются независимо друг от друга. Safe area в `content()` не защищает overlay, даже если он визуально лежит поверх страницы:

- `content` страницы и каждый компонент из `Page.overlays()`;
- `content` диалога и каждый компонент из `Dialog.overlays`.

Сторону отдавай тому контейнеру, которому она естественно принадлежит, он не обязан быть корнем: `Top` — header, `Bottom` — нижней панели, `Start`/`End` — всем блокам, которые доходят до боковых краёв. Все четыре стороны на одном корневом `stack` подходят, только если это действительно общая полноэкранная обёртка и внутренняя раскладка от этого не усложняется.

```typescript
const allSafeAreaSides = [
  SafeAreaSide.Top,
  SafeAreaSide.Bottom,
  SafeAreaSide.Start,
  SafeAreaSide.End,
];

class UsersPage extends Page {
  protected content() {
    return [
      column([
        surface(
          { safeArea: [SafeAreaSide.Top, SafeAreaSide.Start, SafeAreaSide.End] },
          [pageHeader],
        ),
        column(
          {
            flexItem: { grow: 1 },
            safeArea: [SafeAreaSide.Start, SafeAreaSide.End],
          },
          [usersContent],
        ),
        row(
          {
            safeArea: [
              SafeAreaSide.Bottom,
              SafeAreaSide.Start,
              SafeAreaSide.End,
            ],
          },
          [bottomNavigation],
        ),
      ]),
    ];
  }

  protected overlays(): Overlay[] {
    return [
      overlay({
        anchors: [OverlayAnchor.Bottom, OverlayAnchor.End],
        component: column({ safeArea: allSafeAreaSides }, [createUserButton]),
      }),
    ];
  }
}
```

Диалог устроен так же: `content` раскладывается по header / контент / actions, а каждый overlay из `overlays` получает `safeArea: allSafeAreaSides`.

```typescript
new Dialog({
  content: [
    column([
      surface(
        { safeArea: [SafeAreaSide.Top, SafeAreaSide.Start, SafeAreaSide.End] },
        [dialogHeader],
      ),
      column({ safeArea: [SafeAreaSide.Start, SafeAreaSide.End] }, [
        dialogContent,
      ]),
      row(
        {
          safeArea: [SafeAreaSide.Bottom, SafeAreaSide.Start, SafeAreaSide.End],
        },
        [dialogActions],
      ),
    ]),
  ],
  overlays: [
    overlay({
      anchors: [OverlayAnchor.Top, OverlayAnchor.End],
      component: column({ safeArea: allSafeAreaSides }, [closeButton]),
    }),
  ],
});
```

Типичная ошибка — повтор стороны у предка и потомка. Если сторону должен обрабатывать вложенный компонент, сними её с предка.

```typescript
column({ safeArea: [SafeAreaSide.Top] }, [
  // Top здесь уже учтён родителем и применится второй раз
  column({ safeArea: [SafeAreaSide.Top, SafeAreaSide.Bottom] }, [content]),
]);
```

Если у контейнера с safe area ещё и фиксированный `flexItem.basis`, вынеси safe area на обёртку — см. `safe-area-with-fixed-flex-item`. Стороны `Start`/`End` вместо Left/Right — `layout-start-end-not-left-right`.
