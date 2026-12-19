---
name: rules-not-conditions-for-loading-ui
description: >-
  Меняй текст и вид кнопки во время загрузки в Matreshka BFF через rules и overrides,
  а не двумя кнопками с взаимоисключающими conditions. Применяй для визуального
  состояния loading; сам submit-сценарий описан в prevent-duplicate-form-submit.
---

# Loading-состояние через `rules`

`conditions` у компонента показывают узел или убирают его из дерева. `rules` оставляют узел на месте и при выполнении условий подменяют его props через `overrides`. Для кнопки, которая во время async-работы должна выглядеть иначе, нужен второй вариант: одна кнопка, а текст и вид меняются через `overrides.content` (и другие props).

```typescript
const loadingRef = this.context.ref("loading");

button(
  {
    rules: [
      {
        conditions: [when.equals(loadingRef, true)],
        overrides: { content: [text("Загрузка")] },
      },
    ],
  },
  [text("Отправить")],
);
```

Две кнопки («Отправить» и «Загрузка») с взаимоисключающими `conditions` ломают единый submit-сценарий: на одной висит handler, на другой нет, и узлы в дереве подменяются.

```typescript
// плохо
button({ conditions: [when.equals(loadingRef, false)], onClick: submit }, [
  text("Отправить"),
]);
button({ conditions: [when.equals(loadingRef, true)] }, [text("Загрузка")]);
```

Здесь только визуал. Как ставить флаг `loading`, защищать `ServerAction` и собирать `form` — в `prevent-duplicate-form-submit`, мгновенная запись флага на клиенте — в `instant-ui-set-context-value`.
