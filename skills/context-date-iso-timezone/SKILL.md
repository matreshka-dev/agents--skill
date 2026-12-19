---
name: context-date-iso-timezone
description: >-
  Как передавать даты в Context BFF: строка ISO 8601 с поясом (toJSON /
  toISOString), а не Date и не «голый» день. Применять при работе с datetime(),
  projectDateField, showDatePicker, data()/preload и при переносе дат из
  Prisma/API в Context.
---

# Даты в Context

Поле даты или времени в контексте — `string`, а не `Date`. Момент из `Date` (Prisma, `new Date(...)`) сериализуй в ISO 8601 с явным поясом (`Z` или смещение вроде `+03:00`): тогда клиент однозначно разберёт его через `new Date(value)`. Для `Date` `toJSON()` и `toISOString()` дают одно и то же (UTC с `Z`):

```typescript
const iso = dbDate.toISOString();
context.set({ bornAt: iso });

// в data() или map*ToFormValues
bornAt: user.birthday ? user.birthday.toJSON() : "",
```

Хорошо: `"2026-06-25T08:30:00.000Z"`, `"2026-06-25T11:30:00+03:00"`.

## Почему не «только день» и не строка без пояса

`toISOString().slice(0, 10)` и голый `YYYY-MM-DD` теряют привязку к моменту, и календарный день на клиенте может сдвинуться. Строку без пояса вроде `"2026-06-25T11:30:00"` клиент может истолковать как локальное время устройства, так что момент станет неоднозначным. `Date` в данных контекста тоже не годится: клиенту уходит JSON, и результат непредсказуем.

```typescript
// плохо
bornAt: user.birthday.toISOString().slice(0, 10);
data: { bornAt: user.birthday };
```

## Где это важно

- `datetime(..., context.ref('…'))`, `projectDateField({ valueRef })`, `showDatePicker(..., ref)`;
- `preload` / `data()` диалогов и страниц: значения уходят клиенту как JSON-строки;
- строка из metadata или БД, которая не ISO с поясом: разбери через `Date.parse` и снова сериализуй `toISOString()` / `toJSON()`, не обрезай `slice(0, 10)`;
- запись в Prisma из контекста: `new Date(trimmed)` после валидации. Правила домена («только день» или момент) не зависят от формата строки в UI.

В UI используй `context.ref('field')`, а не `get()` в дереве компонентов ([prefer-context-ref-in-ui](../prefer-context-ref-in-ui/SKILL.md)). Про `datetime()` подробнее в `matreshka/docs/reference/components-list.md`.
