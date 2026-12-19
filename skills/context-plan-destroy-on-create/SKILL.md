---
name: context-plan-destroy-on-create
description: >-
  Как заранее решить, когда уничтожается новый Context (`createContext`): кто
  владеет данными и кто вызывает `destroy()`. Про auto-destroy при отвязке
  последнего клиента и про `persistent: true`. Применять при создании Context и
  ревью утечек.
---

# Когда умрёт этот Context

Создавая `createContext(...)`, сразу реши, когда он должен исчезнуть из runtime: кто владеет данными, когда сценарий закончен и кто вызовет `context.destroy()` (с проверкой `isDestroyed()`).

## Что BFF делает сам

У обычного контекста (`persistent: false`, по умолчанию) BFF сам вызывает `destroy()`, когда отвязан последний клиент (`authorizeClient` → `client.destroy$` → unbind). Без клиентов такой контекст на BFF не остаётся.

Но «последний клиент ушёл» может наступить нескоро: навигация внутри живой сессии контексты не трогает. Поэтому ручной `destroy()` (по `stopUsing$` entry, при logout, при инвалидации) освобождает память и подписки раньше, и для page-scoped состояния он нужен.

## `persistent: true`

Флаг отключает auto-destroy при нуле клиентов: контекст переживает период без потребителей, и на процесс приходится одно состояние для всех привязанных `Client`.

```typescript
import { createContext } from '@matreshka/bff/core';

createContext({
  persistent: true,
  preload: true,
  data: async () => loadGlobalCatalog(),
});
```

- `persistent` не значит «вечный»: если данные не должны жить весь runtime (перезагрузка справочника, новая версия, shutdown), нужен явный `context.destroy()`.
- Это не client-scoped (`WeakMap<Client, Context>`): там память растёт с числом клиентов, а у `persistent` один контекст на процесс.
- Персональные данные в `persistent` без строгой изоляции класть нельзя.

```typescript
// плохо: persistent без плана инвалидации — висит на BFF навсегда
export const cache = createContext({
  persistent: true,
  data: async () => loadHuge(),
});
```

## Выбор момента destroy

- **Страница или диалог** — `entry.stopUsing$`, раньше последнего клиента: `context-destroy-with-entry`. Диалог, который так и не открыли, — `destroy()` сразу.
- **Сессия пользователя (shell)** — logout или `destroy…Context(client)`, подписки через `takeUntil(client.destroy$)`: `client-scoped-context-for-shared-ui`.
- **Раздел приложения** — уход с зоны в route guard: `client-scoped-context-for-shared-ui` и `route-guard-return-undefined`.
- **Process-wide кэш** — `persistent: true` и явный destroy при инвалидации; см. `matreshka/docs/advanced/context-destroy-scenarios.md`.
- **Внутренний Context BFF-компонента** — `component.stopUsing$`.

Что проверить при добавлении Context:
- записано «контекст X уничтожается, когда Y»;
- подписки завершаются вместе с владельцем (`takeUntil(destroy$)` entry или `client.destroy$`);
- после `await` в server action проверяется `isDestroyed()` (или `ref.set()` в `finally`).

Связанные: `context-destroy-with-entry`, `client-scoped-context-for-shared-ui`, `context-init-in-boot`, `context-subscribe-take-until-destroy`, `storage-vs-context`. Документация: `matreshka/docs/advanced/context-destroy-scenarios.md`, `matreshka/docs/architecture/context-lifecycle.md`.
