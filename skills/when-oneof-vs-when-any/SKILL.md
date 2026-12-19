---
name: when-oneof-vs-when-any
description: >-
  Выбор между when.oneOf, when.any и when.all для составных conditions в Matreshka BFF
  (OR по одному полю против OR по разным проверкам). Применяй при написании conditions
  компонентов и действий с логикой И/ИЛИ.
---

# `when.oneOf`, `when.any` и `when.all`

Плоский список `conditions: [A, B, C]` — это A И B И C. Для «ИЛИ» есть два инструмента:

- `when.oneOf(ref, [a, b, …])` — одно поле и список допустимых значений;
- `when.any([…])` — разные проверки (разные ref, массивы, `device`); группу «И» внутри оборачивай в `when.all([…])`.

```typescript
// одно поле, несколько значений
when.oneOf(this.context.ref("status"), ["active", "pending"]);

// разные поля / права
when.any([
  when.equals(this.context.ref("role"), "admin"),
  when.equals(permissions.ref("canModerate"), true),
]);

// (csv И rows) ИЛИ (pdf И template)
when.any([
  when.all([
    when.equals(filters.ref("format"), "csv"),
    when.notEmpty(table.ref("rows")),
  ]),
  when.all([
    when.equals(filters.ref("format"), "pdf"),
    when.defined(templates.ref("selectedId")),
  ]),
]);

// (desktop ИЛИ tablet) И userId
conditions: [
  when.any([device.desktop(), device.tablet()]),
  when.defined(session.ref("userId")),
],
```

Не пытайся выразить «ИЛИ» по одному ref несколькими `when.equals` подряд: список условий — это «И», и такое условие никогда не выполнится.

```typescript
// плохо: это И, а не ИЛИ
when.equals(ref, "a"),
when.equals(ref, "b"),
```

У `conditions` действий логика та же (см. docs events-and-actions).
