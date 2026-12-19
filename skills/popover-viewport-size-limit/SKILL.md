---
name: popover-viewport-size-limit
description: >-
  Как клиент Matreshka ограничивает Popover размером экрана: с positionArea —
  динамический max до края viewport, без него — CSS 100vh/100vw; прокрутка на
  внутреннем column/surface. Применять при правке select-popover, positionArea
  и Overflow.Auto в содержимом popover.
---

# Лимит размера Popover по экрану

Это поведение клиента, отдельного поля в BFF для него нет. Любой popover из `showPopover` ограничивается экраном:

- с `positionArea` клиент считает max-height/max-width до края visual viewport от места у якоря (через JS, переменные `--popover-max-*`);
- без `positionArea` действуют CSS `max-height: 100vh` и `max-width: 100vw`, а позицию выбирает браузер.

Поэтому для меню у кнопки задавай `positionArea` (например `PopoverPositionArea.LogicalBlockEnd`): положение считается от визуального anchor, а при `showPopover({ anchor, source }, …)` это не обязательно тот же DOM-узел, что и source. Полагаться на позицию браузера и 100vh/100vw стоит только если привязка к якорю не нужна.

Прокрутка у корня popover не появится. Длинный список оборачивай во внутренний `column` или `surface` с `Overflow.Auto`, а отступ от края экрана давай через `padding`/`gap` потомков в `content`.

```typescript
super({
  positionArea: PopoverPositionArea.LogicalBlockEnd,
  size: 1,
  content: [
    column({ padding: { vertical: 8 }, overflow: Overflow.Auto }, [
      surface({ padding: 16, overflow: Overflow.Auto /* … */ }, [
        selectOptionsList({ /* … */ }),
      ]),
    ]),
  ],
});
```

Лимит в BFF дублировать не надо (`70vh`, лишний `basis` «чтобы влезло») — клиент уже всё ограничивает.

Открытие popover — `dialog-vs-popover-platform`. Подробнее: docs `matreshka/usage/components-list.md`, раздел «Ограничение размера по экрану».
