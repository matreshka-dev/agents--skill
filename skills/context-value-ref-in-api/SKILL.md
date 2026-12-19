---
name: context-value-ref-in-api
description: >-
  Как писать сигнатуры хелперов, методов и компонентов BFF, которым нужна ссылка
  на значение: ContextRefOfValue / ContextArrayValueRef и Compatible*-типы на
  call site; чтение и запись через имеющийся ref (ref.get / ref.set) вместо
  context.set по тому же пути. Применять при добавлении input/output-хелперов,
  методов платформы, finally-блоков ServerAction, при замене ContextRef<any, any>.
---

# Ref по типу значения в API

На странице ref строгий: `ContextRef<MyContext, "amount">`. В общей функции, методе или фабрике контекст и путь не нужны, нужен только тип `get()`. `ContextRef<any, any>` такой тип не даёт, а `ContextRef<C, P>` без generic у самой функции тоже. Принимай `ContextRefOfValue<T>`: call site по-прежнему передаёт `this.context.ref("…")`, а TypeScript проверяет совместимость типа значения. Когда этот тип выбирать, а когда оставить `Context` / `ContextRef`, объясняет [prefer-context-value-ref](../prefer-context-value-ref/SKILL.md).

```typescript
import type { ContextRefOfValue } from "@matreshka/bff/core";
import { numberInput } from "@matreshka/bff/components";

type AmountRef = ContextRefOfValue<number | undefined>;

function amountField(ref: AmountRef, placeholder: string) {
  void ref.get(); // number | undefined
  return numberInput({ placeholder }, ref);
}

amountField(this.context.ref("amount"), "Сумма"); // OK
// amountField(this.context.ref("title"), "…"); // ошибка TS
```

Для списка и `forEach` — `ContextArrayValueRef<Item>` (generic задаёт тип элемента):

```typescript
import type { ContextArrayValueRef } from "@matreshka/bff/core";

function historyBlock(ref: ContextArrayValueRef<ChatMessage>) {
  return forEach({ ref, track: (m) => m.id, generator: … });
}
```

## Какой тип где

| Ситуация                                           | Тип                                                                                  |
| -------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Ref на число, строку, boolean                      | `ContextRefOfValue<T \| undefined>` или готовый alias (`NumberInputContextRef`)      |
| Ref на массив для списка                           | `ContextArrayValueRef<Item>`                                                         |
| Ref на поле ввода (запись)                         | `WritableContextRefOfValue<T>` — [writable-context-ref-for-inputs-and-local-actions](../writable-context-ref-for-inputs-and-local-actions/SKILL.md) |
| Конфиг компонента, нужно сохранить конкретный `R`  | `CompatibleContextRefOfValue<V, R>`, `CompatibleInputRef`, `CompatibleOutputRef`     |
| Вложенные `ref("a.b")` от параметра с проверкой путей | `ContextRef<C, P>` с generic — [preserve-context-generics](../preserve-context-generics/SKILL.md) |

В generic компонента ограничение `RefType extends …ContextRef` с default на тот же alias (как `StringInputContextRef` у `textInput`), а не `ContextRef<any, any>`.

## Читать и писать через ref

Если ref уже есть (параметр хелпера, `const loadingRef = …`, ref из `forEach`), работай через него: не лезь в `ref.context` и не повторяй путь строкой в `this.context.set({ field: … })`. Путь остаётся в одном месте, а типы значения проверяются сами.

- прочитать — `ref.get()`; ref ещё нет — `this.context.get("path")`;
- записать на BFF (handler, `ServerAction`, сервис) — `ref.set(value)`; ref ещё нет — `this.context.set({ path: value })`;
- мгновенно на клиенте из массива actions — `ref.local.set(value, config?)`; это не замена `ref.set` в async-коллбэке на BFF, см. [instant-ui-set-context-value](../instant-ui-set-context-value/SKILL.md).

`ref.set()` вызывает `context.set` по пути ref и синхронизирует клиент. Как и `context.set`, на уничтоженном контексте (например, диалог закрыли, пока шёл `await`) он бросает ошибку.

```typescript
function resetLoading(loadingRef: ContextRefOfValue<boolean | undefined>) {
  loadingRef.set(false);
}

// на странице после async submit
const loadingRef = this.context.ref("loading");
// …
finally {
  loadingRef.set(false);
}
```

Сброс `loadingRef` после submit — [prevent-duplicate-form-submit](../prevent-duplicate-form-submit/SKILL.md). Ref в props UI, а не `get()` в дереве — [prefer-context-ref-in-ui](../prefer-context-ref-in-ui/SKILL.md).
