---
name: layout-start-end-not-left-right
description: >-
  Горизонтальные стороны в Matreshka BFF задаются логически: Start/End,
  OverlayAnchor, SafeAreaSide, а не Left/Right. Применять при настройке padding,
  выравнивания, overlays и safe area у stack и страниц.
---

# `Start` / `End` вместо Left / Right

Горизонталь в API Matreshka описывается логическими сторонами: `Start` — начало строки (в LTR слева, в RTL справа), `End` — конец. Так один и тот же BFF-код работает и в LTR, и в RTL, а `Left`/`Right` в props просто не существуют.

Где встречается:

- `padding: { start, end, top, bottom }`;
- `OverlayAnchor.Start` / `OverlayAnchor.End`;
- `SafeAreaSide.Start` / `SafeAreaSide.End`.

```typescript
stack(
  {
    padding: { start: 12, end: 12, top: 16, bottom: 16 },
    safeArea: [
      SafeAreaSide.Top,
      SafeAreaSide.Bottom,
      SafeAreaSide.Start,
      SafeAreaSide.End,
    ],
  },
  [text("Контент")],
);
```

```typescript
overlay({
  anchors: [OverlayAnchor.Bottom, OverlayAnchor.End],
  component: fab,
});
```

Для `align` и `justify` в row/column тоже используй start/end, где DSL это предусматривает (см. docs по layout).

Связанные скиллы: `safe-area-for-page-dialog-overlays`, `flex-item-in-stack`.
