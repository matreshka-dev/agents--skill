---
name: foreach-stable-track
description: >-
  В forEach Matreshka BFF track должен возвращать стабильный бизнес-id элемента,
  а не индекс или случайное значение. Применяй при рендере списков, корзин,
  чатов и динамических строк из массивов Context.
---

# Стабильный `track` в `forEach`

По `track` Matreshka сопоставляет старые и новые строки UI при изменении массива (добавление, сортировка, фильтр). Поэтому возвращай id или slug элемента — значение, которое не меняется вместе с позицией. Индекс годится только если порядок никогда не меняется, а `Math.random()` и `Date.now()` пересоздают все строки при каждом обновлении.

```typescript
forEach({
  ref: this.context.ref("items"),
  track: (item) => item.id,
  generator: ({ ref }) => text(ref.ref("title")),
});
```

```typescript
// плохо: при перестановке строки UI пересоздаются
track: (_item, index) => index,
```

В `generator` `ref` указывает на элемент массива, вложенные поля берутся через `ref.ref("title")` (типизация — `strict-context-ref`). Пустой список обрабатывай отдельным узлом с `when.isEmpty(ref)` перед `forEach`.

Для этого у каждой сущности в массиве должен быть стабильный `id`. Если один и тот же BFF-объект `forEach` стоит в двух местах, смотри docs `component-instance` (это разные instance).
