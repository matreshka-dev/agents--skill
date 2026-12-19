---
name: preserve-context-generics
description: >-
  Как принимать Context и ContextRef в функции Matreshka BFF без потери типов:
  generic-параметры функции вместо голого Context/ContextRef и Context<any>.
  Применять при написании хелперов с Context/ContextRef, ошибках присваивания и
  инвариантности, передаче ref по цепочке вызовов. Если нужен только тип
  значения, см. prefer-context-value-ref.
---

# Generic-параметры Context и ContextRef в сигнатурах

Если функция принимает `Context` или `ContextRef`, объяви их generic-параметрами самой функции — тогда TypeScript выведет их из аргумента, а типы контекста, пути и значения дойдут до тела функции.

Голый `ContextRef` — не «любой ref». Это `ContextRef<JsonObject, string>` (значения по умолчанию из объявления класса), и ref с конкретным контекстом сюда может не присвоиться: классы используют свои generic-параметры в методах и свойствах, поэтому ведут себя инвариантно. `any` ошибку уберёт, но вместе с ней и типизацию.

```typescript
// ❌ дефолты вместо реальных типов
function processRef(ref: ContextRef) {
  return ref.get();
}
// ❌ get() теряет тип
function processRef(ref: ContextRef<any>) {
  return ref.get();
}

// ✅ T и P выводятся из переданного ref, get() сохраняет тип значения
function processRef<T extends JsonObject, P extends string>(
  ref: ContextRef<T, P>,
) {
  return ref.get();
}
```

С `Context` то же самое. Повторяй ограничения из реального объявления класса: `Context<T extends JsonObject, S extends z.ZodObject | undefined = any>` (`ContextRef` — ещё и с `SchemaType`).

```typescript
function processContext<T extends JsonObject>(context: Context<T>) {
  // …
}
```

## Цепочка вызовов

Сохраняй generic на каждом уровне. Если по дороге ref превратится в `ContextRef` или `ContextRef<any>`, типы потеряются дальше по цепочке:

```typescript
function getReportRef<T extends JsonObject, P extends string>(
  ref: ContextRef<T, P>,
) {
  return processReportRef(ref);
}

function processReportRef<T extends JsonObject, P extends string>(
  ref: ContextRef<T, P>,
) {
  return ref.get();
}
```

## Сужение контекста и пути

Ограничивай generic ровно настолько, насколько реально требует функция:

```typescript
// любой путь в контексте отчёта
function processReportRef<
  T extends FinanceReportPageContext,
  P extends Paths<T>,
>(ref: ContextRef<T, P>) {}

// только поле report
function processReportRef<T extends FinanceReportPageContext>(
  ref: ContextRef<T, "report">,
) {}
```

## Ошибка совместимости

Когда TypeScript ругается на несовместимость, правь сигнатуру функции, а не ослабляй аргумент через `as any` или `as ContextRef<any>`. `Context<any>` / `ContextRef<any, any>` оправданы только в действительно динамической инфраструктуре, где тип контекста принципиально неизвестен, — и как осознанное решение, а не способ заглушить компилятор.

Связанное: [prefer-context-value-ref](../prefer-context-value-ref/SKILL.md) — когда generic по контексту не нужен вовсе; [strict-context-ref](../strict-context-ref/SKILL.md) — строгие ref на странице и в `forEach`.
