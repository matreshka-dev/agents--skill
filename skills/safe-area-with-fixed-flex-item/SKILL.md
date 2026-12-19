---
name: safe-area-with-fixed-flex-item
description: >-
  Как совмещать safeArea и фиксированный flexItem.basis в Matreshka BFF:
  safeArea на внешней обёртке, basis и padding на внутреннем контейнере.
  Применять для нижних и верхних панелей фиксированной высоты, боковых панелей
  фиксированной ширины, диалогов и overlays.
---

# `safeArea` вместе с фиксированным `flexItem`

Пиксельный `flexItem.basis` задаёт размер контейнера целиком, включая `padding`, а safe area прибавляется к padding. Если повесить всё на один контейнер, системный inset съест место у контента:

```text
контент = basis − padding по оси − safe area по оси
```

Размер inset известен только клиенту и платформе, так что заранее заложить его в `basis` на BFF нельзя. Решение — два уровня: внешний stack (или алиас — `column`, `row`, `surface`) держит только `safeArea`, внутренний — фиксированный `flexItem` и `padding`.

```typescript
// Плохо: inset уменьшит область контента внутри basis: 56
surface(
  {
    flexItem: { basis: 56 },
    padding: { horizontal: 16 },
    safeArea: [SafeAreaSide.Bottom],
  },
  [text("Нижняя панель")],
);

// Хорошо: обёртка растёт на размер inset, панель сохраняет 56
column({ safeArea: [SafeAreaSide.Bottom] }, [
  surface(
    {
      direction: StackDirection.Horizontal,
      flexItem: { basis: 56 },
      padding: { horizontal: 16 },
    },
    [text("Нижняя панель")],
  ),
]);
```

`flexItem` работает по главной оси родителя, поэтому конфликт возникает только по ней: в `column` фиксируется высота, и спорят `Top` и `Bottom`; в `row` фиксируется ширина, и спорят `Start` и `End`. С `flexItem: { grow: 1 }` проблемы нет — контейнер берёт долю свободного места, а не фиксированный бюджет в пикселях.

Общие правила покрытия сторон safe area в Page и Dialog — в `safe-area-for-page-dialog-overlays`.
