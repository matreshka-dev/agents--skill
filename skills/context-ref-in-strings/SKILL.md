---
name: context-ref-in-strings
description: >-
  Как вставлять ContextRef в шаблонные строки BFF (text, link.value, button.link):
  явный toString(), вложенные ref внутри пути, strictRef для сегментов из другого
  Context. Применять, когда смешиваешь статический текст с данными контекста или
  чинишь сломанный динамический путь.
---

# ContextRef в строках

`ContextRef` — это ссылка на путь, а не значение. В шаблонной строке (`text`, `link.value`, `button.link`) она должна превратиться в плейсхолдер `@{<id>.<path>}`, который клиент подставит и обновит при изменении контекста. Для этого на каждом ref внутри `${…}` вызывай `toString()`.

```typescript
text(`Ваше имя: ${this.context.ref("name").toString()}`);

button({ link: { value: `/users/${this.context.ref("userId").toString()}` } }, [
  text("Открыть профиль"),
]);
```

Без `toString()` (`${this.context.ref("name")}`) тоже может сработать неявное приведение, но в проекте везде пишем его явно: сразу видно, что это плейсхолдер, а не значение. А `${this.context.get("name")}` — это снимок на момент сборки дерева, см. [prefer-context-ref-in-ui](../prefer-context-ref-in-ui/SKILL.md).

Если в тексте нет ничего, кроме одного поля, строка не нужна — передай ref напрямую: `text(this.context.ref("name"))`. Шаблон нужен для префикса, суффикса, нескольких полей и URL.

## Динамический сегмент в том же контексте

`ref()` принимает и другой ref того же контекста, так что индекс или ключ можно брать из соседнего поля. `toString()` вызывается один раз, на конце цепочки:

```typescript
// userId хранит индекс, имя лежит в users[userId].name
text(
  `Пользователь: ${this.context.ref("users").ref(this.context.ref("userId")).ref("name").toString()}`,
);
```

## Сегмент из другого Context

Если часть пути лежит в другом экземпляре `Context`, используй `strictRef`: в путь попадёт плейсхолдер второго контекста, а тип сегмента выведется из значения по этому ref. Обычный `ref(otherRef)` ждёт ref того же контекста и типы для чужого не свяжет.

```typescript
const dynamicTitleRef = cardsContext
  .ref("cards")
  .strictRef(indexContext.ref("key"));

text(`Карточка: ${dynamicTitleRef.toString()}`);
```

`strictRef` помечен `@experimental`; второй контекст должен быть известен рантайму (как для любых `@{…}`), например синхронизирован с клиентом.

Не путай строку с prop `ref` компонента: туда `ContextRef` передаётся как есть, без шаблона.

Связанное: [strict-context-ref](../strict-context-ref/SKILL.md) — типизация ref.
