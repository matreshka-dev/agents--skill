---
name: logical-px-for-bff-dimensions
description: >-
  Числа без единицы в размерах Matreshka BFF (padding, gap, radius, flexItem
  basis, size иконки, типографика) — это логические px из макета; клиент сам
  переводит их в rem. Применять при задании отступов и фиксированных размеров
  и при ревью размерных props.
---

# Логические пиксели в размерах BFF

Голое число в размерном prop на BFF — это логические пиксели из макета, а не rem и не «сырой» CSS px. При рендере клиент переводит их в `rem` (1rem = 16px), чтобы UI масштабировался вместе с настройками шрифта браузера и доступностью. Дизайнер дал 24px — пиши `24`, делить на 16 или заворачивать в `{ value: 1.5, unit: rem }` не нужно. Заодно значения легко сверять с Figma, а wire-сообщения короче: `padding: { top: 16 }` вместо объектов с `unit`.

Где встречаются такие числа (полный список смотри в JSDoc компонента):

- `stack` и алиасы: `gap`, `padding` (`top`, `bottom`, `start`, `end`), `radius`;
- `flexItem.basis`: число больше 1 — логические px;
- `icon({ size })`;
- `grid`: `gap` (число или `{ row?, column? }`);
- `fontSize` и `lineHeight` в client settings и `text`;
- смещения и keyframes в scroll, карте и анимациях — число или `{ value, unit: Px }` с той же семантикой.

```typescript
column(
  {
    gap: 12,
    padding: { start: 16, end: 16, top: 24, bottom: 24 },
    radius: 8,
  },
  [text("Контент")],
);

icon({ size: 20 }, readIcon("close"));
```

Явный `{ value, unit: DimensionalUnit.* }` нужен только для не-пиксельных единиц (`%`, `vw`, `vh`, …). Писать `{ value: 16, unit: DimensionalUnit.Px }` там, где достаточно `16`, — лишний шум.

```typescript
import { DimensionalUnit } from "@matreshka/bff/components";

stack(
  {
    flexItem: {
      basis: { value: 50, unit: DimensionalUnit.Percent },
    },
  },
  [text("Половина ширины")],
);
```

Ловушка с `flexItem.basis`: `0` и `1` означают `auto`, а не 0 и 1 пиксель; пиксели начинаются с чисел больше 1. То есть `basis: 1` и `basis: 16` — совсем разные вещи.

Связанные скиллы: `flex-item-in-stack` (`basis`, `grow`), `layout-start-end-not-left-right` (`padding` по `start`/`end`), `safe-area-with-fixed-flex-item` (px `basis` и системные insets).
