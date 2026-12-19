---
name: client-scoped-context-for-shared-ui
description: >-
  Данные, общие для всех страниц сессии (badge, счётчики, корзина, профиль в
  шапке), хранить в одном Context на `Client`, а не создавать Context в каждом
  переиспользуемом виджете. Применять для shell/header-виджетов и когда одни и
  те же данные перезагружаются при каждой навигации.
---

# Один Context на клиента для общего shell UI

Счётчик уведомлений, корзина, профиль в шапке одинаковы на всех страницах пользователя. Храни их в одном контексте на `Client`, а не в `createContext()` внутри переиспользуемого виджета. Иначе каждый переход монтирует shell заново, снова делает `init()` и идёт в API за теми же данными.

Виджет только читает поля через `ContextRef` (см. `prefer-context-ref-in-ui`) или получает ref снаружи. Первичная загрузка — задача контекста сессии, один раз на клиента.

Данные, которые живут только на маршруте (список заказов, форма, деталка), остаются в контексте entry и умирают по `stopUsing$` (`context-destroy-with-entry`). Оба контекста дополняют друг друга: в page-контексте локальное состояние экрана, в client-scoped — то, что нужно shell везде.

## Как не надо

Виджет сам создаёт контекст и сам его уничтожает:

```typescript
import { createContext } from '@matreshka/bff/core';

export class NotificationBell extends Button {
  constructor(options: NotificationBellOptions = {}) {
    const context = createContext({
      preload: true,
      data: async () => ({ unreadCount: await countUnread() }),
    });
    void context.init();

    super({
      /* badge и иконки через context.ref('unreadCount') */
      onClick: options.onClick,
    });

    this.stopUsing$.subscribe(() => context.destroy());
  }
}
```

На каждой странице появляется новый `Context` и повторный запрос, а при уходе данные выбрасываются по `stopUsing$` кнопки. Типичный симптом: badge мигает и дёргает сеть при каждом переходе.

## Как надо

Геттер с кэшем по клиенту:

```typescript
import { Client, Context, createContext, currentClient } from '@matreshka/bff/core';

export type SessionUserContextValues = {
  unreadNotifications: number;
  // cart, profile snippet, …
};

const CACHE = new WeakMap<Client, Context<SessionUserContextValues>>();

export function currentSessionUserContext(): Context<SessionUserContextValues> {
  const client = currentClient();
  let context = CACHE.get(client);
  if (context === undefined) {
    context = createContext({
      preload: true,
      data: async () => ({
        unreadNotifications: await loadUnreadCount(),
      }),
    });
    CACHE.set(client, context);
  }
  return context;
}

export function destroySessionUserContext(client: Client = currentClient()): void {
  const context = CACHE.get(client);
  if (context === undefined) {
    return;
  }
  CACHE.delete(client);
  if (!context.isDestroyed()) {
    context.destroy();
  }
}
```

`WeakMap<Client, Context>` не даёт контексту пережить клиента. `destroySessionUserContext` вызывай при logout/disconnect, если в проекте есть единая точка завершения сессии.

Инициализируй один раз в базовой layout-странице или корне приложения для залогиненного пользователя:

```typescript
async boot(): Promise<unknown> {
  await super.boot();
  const session = currentSessionUserContext();
  await session.init(); // обязателен, если рендер читает get(), см. context-init-in-boot
  return;
}
```

Виджет берёт ref и ничего не создаёт и не уничтожает:

```typescript
export class NotificationBell extends Button {
  constructor(options: NotificationBellOptions = {}) {
    const unreadRef = currentSessionUserContext().ref('unreadNotifications');

    super({
      onClick: options.onClick,
      overlays: [/* badge через unreadRef, when.notEquals(unreadRef, 0) */],
      content: [/* иконки с when.equals / when.notEquals */],
    });
  }
}
```

Если виджет используют и там, где session-контекста нет (гостевой режим), принимай `unreadRef` параметром, пусть источник выбирают снаружи.

Обновляй значение из любого экрана, например после «прочитать всё»:

```typescript
currentSessionUserContext().set({ unreadNotifications: 0 });
```

Badge в шапке обновится без повторного mount shell и без второго контекста.

## Нюансы

- `persistent: true` для session shell не подходит: нужен контекст на каждый `Client`, а `persistent` — один на процесс для process-wide данных (см. `context-plan-destroy-on-create`).
- Если контекст нужен только для узкой зоны приложения, схема та же (один на `Client`), но destroy делай при уходе с раздела — из route guard или базовой страницы зоны; подписки через `takeUntil(client.destroy$)`. См. `route-guard-return-undefined`.
- Объёмные списки, нужные одной странице, в session-контекст не клади: они раздувают память и сериализацию на всех маршрутах.
- Если поле зависит от выбранного tenant/пространства, обновляй его в том же контексте (или во вложенном поле), а не заводи второй контекст на виджет.
- Имя `currentSessionUserContext` — условность проекта; важен scope по `Client`.

Связанные: `context-init-in-boot`, `context-destroy-with-entry`, `prefer-context-ref-in-ui`, `strict-context-ref`.
