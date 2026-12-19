---
name: prefer-context-value-ref
description: >-
  Выбор типа параметра для общих хелперов BFF, которым нужна ссылка на поле:
  ContextRefOfValue<T> / ContextArrayValueRef<Item> вместо целого Context,
  выдуманного ContextRef<{ field: T }, "field"> или generic по всему контексту.
  Применять при добавлении shared-хелперов и рефакторинге. Если нужна структура
  контекста или вложенные пути — preserve-context-generics.
---

# Тип по значению вместо Context и выдуманного ContextRef

Если хелперу нужна ссылка на поле и важно лишь, что в `get()` / `set()` лежит `T`, принимай `ContextRefOfValue<T>` (для списков — `ContextArrayValueRef<Item>`). Остальные поля контекста, имя поля и путь в сигнатуру не попадают, и хелпер работает с любым подходящим ref.

`Context<C>` или `ContextRef<C, P>` с generic нужны, когда функция работает с несколькими полями одного контекста или строит вложенные `ref("a.b")` от реального `C` — тогда см. [preserve-context-generics](../preserve-context-generics/SKILL.md).

В коде тип называется `ContextRefOfValue` (модель имён — `docs/architecture/context-ref-type-naming.md` в matreshka); `ContextRefValueType<R>` — это другое: вычисляет тип значения по ref `R`, в сигнатуры не подставляется. Как ими пользоваться (`get`/`set`, компоненты, списки) — в [context-value-ref-in-api](../context-value-ref-in-api/SKILL.md).

## Что не принимать

Целый контекст ради одного поля. Передай ref на поле, и функция не будет зависеть от формы всего диалога:

```typescript
// ❌
function toggleDraft(context: Context<DialogValues>, roleId: number) {
  const ids = context.get("draftSelectedIds");
  context.set({ draftSelectedIds: /* … */ });
}

// ✅
function toggleDraft(
  selectedIdsRef: ContextRefOfValue<number[]>,
  roleId: number,
) {
  const ids = selectedIdsRef.get();
  selectedIdsRef.set(/* … */);
}
```

Фейковый контекст ради имени поля. `ContextRef<{ amount: number }, "amount">` обманывает TypeScript: реальный контекст другой, и на call site появятся касты или ложное чувство типобезопасности.

```typescript
// ❌
type AmountRef = ContextRef<{ amount: number }, "amount">;

// ✅
function amountField(ref: ContextRefOfValue<number | undefined>) {}
```

Union путей, когда важен только тип значения:

```typescript
// ❌
function sectionToggle(
  expandedRef: ContextRef<DetailsPage, "blockAExpanded" | "blockBExpanded">,
) {}

// ✅
function sectionToggle(expandedRef: ContextRefOfValue<boolean | undefined>) {}
```

Generic по контексту только ради ref на список:

```typescript
// ❌
function cards<C extends JsonObject, P extends PathToCardList<C>>(
  listRef: ContextRef<C, P>,
) {}

// ✅
function cards(listRef: ContextArrayValueRef<Card>) {}
```

## Какой именно T

Бери `T` из реального типа поля в контексте страницы или диалога (`ContextValues`, схема Zod, данные loader'а), а не «с запасом». Для обязательного поля `undefined` не добавляй, для опционального или ещё не загруженного — добавь, как в типе контекста. Лишний `undefined` вредит так же, как целый `Context` в параметре: call site уже несёт точный ref, и сигнатура должна ему соответствовать. В примерах выше `| undefined` у скаляров стоит там, где поле опциональное или это черновик формы; если в вашем `ContextValues` поле строго `boolean`, пиши `ContextRefOfValue<boolean>`.

Связанное: [strict-context-ref](../strict-context-ref/SKILL.md) — ref на странице и в `forEach`; [writable-context-ref-for-inputs-and-local-actions](../writable-context-ref-for-inputs-and-local-actions/SKILL.md) — если хелпер ещё и пишет в ref.
