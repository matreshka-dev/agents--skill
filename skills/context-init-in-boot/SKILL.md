---
name: context-init-in-boot
description: >-
  Когда в entry (Page/Dialog) нужен `await context.init()` в `boot()`, а когда
  хватает lazy или `preload`. Применять при ошибке «Context … is not
  initialized» и при проектировании загрузки данных Context.
---

# Когда звать `context.init()` в `boot()`

Если `content()` или `overlays()` читают данные через `this.context.get(...)` — ветвятся по ним или строят из них дерево, — контекст должен быть загружен до рендера. Иначе `get`/`set`/`watch` упадут с `Context … is not initialized`. Поэтому в таких entry `init()` вызывают в `boot()`.

Порядок при открытии страницы: `await page.boot()`, затем `page.serialize()`, который уже вызывает `content()`. Всё, что нужно рендеру, должно быть готово к концу `boot()`.

```typescript
override async boot(): Promise<unknown> {
  await super.boot();
  await this.context.init();
  return;
}
```

После `init()` данные можно синхронно подправить в том же `boot()`, до `serialize()`.

## Режимы загрузки

- **Lazy** (по умолчанию, только `data`) — контекст грузится по первому запросу клиента.
- **`preload: true`** — грузится сразу при авторизации клиента; подходит, когда данные нужны с первого кадра.
- **`await this.context.init()` в `boot()`** — когда сервер сам читает данные при построении дерева.

Если UI строится только на `ref()` и `when.*`, ручной `init()` обычно не нужен: клиент подтянет значения сам.

```typescript
// refs — init в boot не нужен
protected content() {
  return [
    textInput(this.context.ref("name")),
    text(
      { conditions: [when.notEquals(this.context.ref("greeting"), "")] },
      `Значение: ${this.context.ref("greeting").toString()}`,
    ),
  ];
}
```

```typescript
// get в рендере — init обязателен
protected content() {
  const items = this.context.get("items");
  return items.length ? [forEach({ /* … */ })] : [text("Пусто")];
}
```

```typescript
import { createContext } from '@matreshka/bff/core';

context = createContext({
  preload: true,
  data: async () => ({ cart: [] }),
});
```

## Нюансы

- Асинхронную загрузку держи в `Context.data`, а не в `content()`: рендер синхронный и может вызываться повторно.
- При переопределении `boot()` сначала `await super.boot()`.
- С `Dialog` то же самое: если рендер читает значения, `init()` в `boot()`.
- Подробности — JSDoc у `Context.init()` в `@matreshka/bff/core`.

Корзина или badge на всех маршрутах — отдельная история, см. `client-scoped-context-for-shared-ui`; не вызывай `init()` в каждом виджете.

Связанные: `prefer-context-ref-in-ui` (как обойтись без `get()` в props), `context-destroy-with-entry`.
