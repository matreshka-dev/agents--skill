---
name: context-destroy-with-entry
description: >-
  Привязка Context к Page или Dialog через `stopUsing$`: при уходе со страницы
  или закрытии диалога вызывать `context.destroy()`. Без этого подписки и
  фоновые обновления переживают entry.
---

# Уничтожай Context вместе с Page / Dialog

Context страницы или диалога нужно уничтожать, когда entry перестал использоваться на клиенте. Иначе подписки, незавершённая загрузка (`init`) и фоновые обновления живут дольше самой страницы.

Обычный контекст BFF и так уничтожит при отвязке последнего клиента, но это может случиться нескоро: клиент после навигации ещё жив. Привязка к entry снимает состояние сразу. С `persistent: true` auto-destroy отключён, и destroy entry не заменяет ручную инвалидацию такого кэша (см. `context-plan-destroy-on-create`).

## Почему `stopUsing$`

У любого BFF-компонента (включая `Page` и `Dialog`) есть два сигнала: `startUsing$` — появился первый client-instance, `stopUsing$` — снят последний (уход со страницы, закрытие диалога, размонтирование). Второй как раз и означает «entry больше не нужен».

`Context.destroy()` снимает подписки, завершает поток `watch()`, шлёт клиентам `ContextDestroyMessage` и убирает контекст из реестра.

## Утилита

```typescript
import type { Context } from '@matreshka/bff/core';
import type { JsonObject } from '@matreshka/client-bff-protocol/types/json';
import type { Observable } from 'rxjs';

type DestroyableEntry = {
  stopUsing$: Observable<void>;
};

export function destroyContextWithEntry<T extends JsonObject>(
  entry: DestroyableEntry,
  context: Context<T>,
): Context<T> {
  entry.stopUsing$.subscribe(() => {
    if (!context.isDestroyed()) {
      context.destroy();
    }
  });

  return context;
}
```

## Использование

```typescript
import { createContext } from '@matreshka/bff/core';

export class ExamplePage extends Page {
  context = destroyContextWithEntry(
    this,
    createContext({ /* preload, data, initDataCallback */ }),
  );

  async boot(): Promise<unknown> {
    await super.boot();
    await this.context.init(); // если рендер читает get(), см. context-init-in-boot
    return;
  }
}
```

В `Dialog` то же самое: `destroyContextWithEntry(this, context)`. Если таких вызовов много, можно завести обёртку на базовом классе страниц:

```typescript
protected entryContext<T extends JsonObject>(context: Context<T>): Context<T> {
  return destroyContextWithEntry(this, context);
}

context = this.entryContext(createContext({ ... }));
```

## Нюансы

- Если на entry несколько контекстов, привязывай каждый (контекст, локальный дочернему entry, — к нему).
- После destroy server action не должен трогать контекст без проверки: смотри `return-server-action-promise` и `isDestroyed()` в `finally`.
- Подписке на `stopUsing$` обычно не нужен `takeUntil`: entry и контекст уходят вместе. Если в проекте есть общий стиль отписок, следуй ему, но `destroy()` в обработчике оставь.

Без этой привязки страница течёт:

```typescript
export class LeakyPage extends Page {
  context = createContext({ preload: true, /* ... */ });
  // нет подписки на this.stopUsing$ — destroy не вызовется при уходе
}
```

Связанные: `context-plan-destroy-on-create`, `context-init-in-boot`.
