---
name: strict-context-ref
description: >-
  Строгая типизация ContextRef<C, P> на страницах и диалогах Matreshka BFF: без
  ContextRef<any, any>, с явным типом контекста и типизированными ref в forEach.
  Применять при описании контекста Page/Dialog, путей context.ref и вложенных ref
  в списках. Для общих хелперов по типу значения см. context-value-ref-in-api.
---

# Строгий ContextRef на странице

`ContextRef<any, any>` рвёт связь ref с контекстом: TypeScript не знает, что вернёт `get()`, не ловит опечатки в `ref("…")`, а в `forEach` теряется тип элемента. Поэтому в публичных сигнатурах `any` не используй.

На странице строгий ref получается сам, достаточно явно описать тип контекста:

```typescript
type ChatRoomContext = { history: ChatMessage[]; message: string };

this.context.ref("history"); // ContextRef<ChatRoomContext, "history">
this.context.ref("message"); // ContextRef<ChatRoomContext, "message">
```

Передавай такой ref дальше как есть, без приведения к `any`. Если тип поля нужно назвать, пиши alias: `ContextRef<ChatRoomContext, "message">`. Тип значения по уже имеющемуся ref даёт `ContextRefValueType<typeof ref>`.

`ContextRef<C, P>` в сигнатуре оправдан, когда хелпер привязан к конкретному полю конкретной страницы или нужен вложенный `ref("a.b")` от реального `C`. Если функции важен только тип значения — это [context-value-ref-in-api](../context-value-ref-in-api/SKILL.md), а если нужно принять произвольный `C` и `P` — [preserve-context-generics](../preserve-context-generics/SKILL.md).

## Списки и forEach

На call site ref списка остаётся строгим: `this.context.ref("messages")`. Конфиг `forEach` принимает ref через `CompatibleForEachRef<R>`, то есть только ref на массив, а тип item-ref в generator выводится из ref списка — не подменяй его на `{ ref: any }`:

```typescript
forEach({
  ref: this.context.ref("messages"),
  track: (message) => message.id,
  generator: ({ ref: itemRef }) => {
    itemRef.ref("text"); // путь проверяется по типу элемента
  },
});
```

Плохо — типы выброшены, `displayName` TypeScript не проверит:

```typescript
function userMultiSelect(usersRef: ContextRef<any, any>) {
  forEach({
    ref: usersRef,
    generator: ({ ref: userRef }: { ref: any }) => {
      userRef.ref("displayName");
    },
  });
}
```

`any` допустим во временном прототипе (с последующим сужением) и внутри самого фреймворка, но не в публичном API приложения.
