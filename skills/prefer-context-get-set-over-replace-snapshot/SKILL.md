---
name: prefer-context-get-set-over-replace-snapshot
description: >-
  Для чтения и частичной записи Context на BFF использовать get и set(patch), а
  не snapshot и replace. Применять при правке handlers Page/Dialog, reload-
  хелперов и ревью обновлений состояния контекста.
---

# `get` / `set` вместо `snapshot` / `replace`

Для обычной правки формы, таба или чата хватает точечных API: прочитать поле — `context.get("path")` или `ref.get()`, обновить одно или несколько полей — `context.set({ … })` или `ref.set(value)`. `snapshot()` и `replace()` работают с целым корнем `T`, и на них лучше не опираться ради пары полей: лишнее копирование и риск затереть то, что изменилось в другом месте.

`set` принимает patch с dotted-путями: несколько полей за один вызов и один цикл синхронизации с клиентом.

```typescript
const history = this.context.get("history");

this.context.set({
  message: "",
  sending: false,
  history: [...history, item],
});

this.context.set({
  activeCategoryTabValue: tab,
  documents: filtered.slice(0, this.documentsLoadedCount),
});
```

Явный `undefined` в patch — намеренная запись, а не «пропустить ключ». Если в scope уже есть `ContextRef` на это поле, используй `ref.get()` / `ref.set(...)` ([context-value-ref-in-api](../context-value-ref-in-api/SKILL.md)).

Результат `get` не мутируй на месте: собери новое значение и передай в `set` или `replace`.

## Что вместо чего

```typescript
// replace ради двух полей
const data = this.context.snapshot();
this.context.replace({ ...data, sending: false, message: "" });
// лучше
this.context.set({ sending: false, message: "" });

// snapshot ради одного поля
const tab = this.context.snapshot().activeCategoryTabValue;
// лучше
const tab = this.context.get("activeCategoryTabValue");
```

## Когда `replace` и `snapshot` уместны

`replace(data: T)` — когда подменяется весь корневой снимок: результат `await load…()` без точечных правок или уже собранный merge, например `replace({ ...loaded, message: preserved })`.

`snapshot(): T` — когда нужна отсоединённая копия всего состояния (structured clone), скажем перед долгим `await`, чтобы не зависеть от живого состояния, которое успеет измениться. Для одного-двух полей хватит `get`.
