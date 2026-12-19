---
name: writable-context-ref-for-inputs-and-local-actions
description: >-
  WritableContextRefOfValue<T> для ref полей ввода и local-действий Context
  (set, toggle, inc, dec): запись только в writable-пути схемы, без generic по ref.
  Применять при типизации input-компонентов и хелперов, которые пишут в ref;
  для чтения достаточно ContextRefOfValue<T>.
---

# WritableContextRefOfValue для инпутов и local-действий

Если ref используется для записи (привязка input, `local.set`, `toggle`, `inc`, `dec`), мало совместимости по типу значения: путь должен быть ещё и writable в схеме, иначе значение нельзя отправить на BFF. Такой ref принимай как `WritableContextRefOfValue<T>`, а для чтения и отображения хватит `ContextRefOfValue<T>`.

Generic по самому ref не нужен. Writable-принадлежность выражена структурно: у ref с путём вне схемы `local.set` без `{ sync: false }` не вызывается, поэтому такой ref просто не пройдёт проверку. Новые методы `local` подхватываются из `ContextRef.local` автоматически.

```typescript
import type {
  ContextRefOfValue,
  WritableContextRefOfValue,
} from "@matreshka/bff/core";

function readAmount(ref: ContextRefOfValue<number | undefined>) {
  return ref.get();
}

function resetAmount(ref: WritableContextRefOfValue<number | undefined>) {
  ref.set(0);
}

function amountInput(ref: WritableContextRefOfValue<number | undefined>) {
  return numberInput(ref);
}
```

Для компонентов ввода в `@matreshka/bff/components` уже есть готовые типы (`InputContextRef<T>`, `StringInputContextRef`, `NumberInputContextRef`). Если поле нужно только показывать, это output с обычным `ContextRefOfValue<T>`.

## Local-действия и sync: false

`ref.local.set(…)`, `toggle()`, `inc(…)`, `dec(…)` без `{ sync: false }` пишут и на клиенте, и на BFF, поэтому требуют writable-путь. С `{ sync: false }` пишется только клиентское зеркало: путь в схеме не нужен, хватает `ContextRefOfValue<T>`. Когда ставить `sync: false` — [context-local-sync-false](../context-local-sync-false/SKILL.md).

```typescript
// клиентская блокировка кнопки; сброс на BFF — через ref.set
function lockSubmit(loadingRef: ContextRefOfValue<boolean | undefined>) {
  return loadingRef.local.set(true, { sync: false });
}

function unlockSubmit(loadingRef: ContextRefOfValue<boolean | undefined>) {
  return loadingRef.set(false);
}
```

Что здесь ломается:

```typescript
// ❌ по типу значения подходит, но путь может быть read-only
function badToggle(ref: ContextRefOfValue<boolean | undefined>) {
  ref.local.toggle();
}

// ❌ any стирает проверку writable-пути
function badInput(ref: any) {
  return textInput(ref);
}

// ❌ устаревший стиль: generic по ref и Compatible*-тип
function oldStyle<R extends AnySchemaContextRef>(
  ref: CompatibleWritableContextRefOfValue<number | undefined, R>,
) {}
```

`T` бери из реального типа поля в context values, без лишних union — [prefer-context-value-ref](../prefer-context-value-ref/SKILL.md). Общие правила сигнатур — [context-value-ref-in-api](../context-value-ref-in-api/SKILL.md), мгновенные обновления UI — [instant-ui-set-context-value](../instant-ui-set-context-value/SKILL.md).
