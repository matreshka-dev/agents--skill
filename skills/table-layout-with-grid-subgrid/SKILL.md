---
name: table-layout-with-grid-subgrid
description: >-
  Табличная вёрстка в Matreshka BFF через внешний grid и вложенные
  grid-строки с GridTemplateColumns.Subgrid вместо stack/flex. Применять при
  создании и ревью таблиц, выровненных строк и столбцов, кликабельных строк.
---

# Таблицы через Grid и Subgrid

Flex описывает только одну ось и не создаёт общих дорожек, поэтому колонки таблицы из `row`/`column` не выровняются между строками. Для таблиц нужен внешний `grid` с единым описанием колонок и вложенный `grid` на каждую логическую строку, колонки которого наследуются через `GridTemplateColumns.Subgrid`. Тогда заголовок и все строки делят одни и те же дорожки.

Строка растягивается на все колонки через `gridItem: { columnStart: 1, columnEnd: -1 }` — это работает при любом числе колонок. Кликабельную строку делай ссылкой на самом дочернем `grid` (`link`), а не на ячейках.

```typescript
grid(
  {
    columns: [GridColumnSize.MinContent, 1, 1],
    gap: 8,
  },
  [
    text("ID"),
    text("Имя"),
    text("Статус"),
    grid(
      {
        columns: GridTemplateColumns.Subgrid,
        gridItem: { columnStart: 1, columnEnd: -1 },
        link: { value: "/users/42" },
      },
      [text("42"), text("Alice"), text("Active")],
    ),
  ],
);
```

Для динамических данных возвращай grid строки прямо из `forEach.generator`, а `link.value` собирай из `ContextRef` через `toString()`. Между внешним и строковым grid не должно быть прослоек (в том числе `stack`), и у строки не должно быть своего описания колонок: иначе `subgrid` не получит дорожки таблицы.

```typescript
grid(
  {
    columns: [GridColumnSize.MinContent, 1, 1],
    gap: 8,
  },
  [
    text("ID"),
    text("Имя"),
    text("Статус"),
    forEach({
      ref: this.context.ref("users"),
      track: (user: UserSummary) => `${user.id}`,
      generator: ({ ref: userRef }) => [
        grid(
          {
            columns: GridTemplateColumns.Subgrid,
            gridItem: { columnStart: 1, columnEnd: -1 },
            link: { value: `./${userRef.ref("id").toString()}` },
          },
          [
            text(userRef.ref("id")),
            text(userRef.ref("name")),
            text(userRef.ref("status")),
          ],
        ),
      ],
    }),
  ],
);
```

Так делать не стоит — колонки получаются независимыми:

```typescript
row([
  column([text("42"), text("43")]),
  column([text("Alice"), text("Bob")]),
  column([text("Active"), text("Blocked")]),
]);
```

`stack` внутри отдельной ячейки допустим.
