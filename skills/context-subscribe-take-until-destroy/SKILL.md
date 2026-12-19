---
name: context-subscribe-take-until-destroy
description: >-
  Подписка на `context.watch()` в Page, Dialog или Popover с `takeUntil(this.destroy$)`,
  чтобы она не переживала entry. Применять при добавлении подписок на Context,
  побочных эффектов и логирования изменений.
---

# `context.watch()` на entry — с `takeUntil(this.destroy$)`

Подписка на `this.context.watch()` в `Page`, `Dialog` или `Popover` должна заканчиваться вместе с entry. Иначе после закрытия UI она продолжает реагировать на изменения: лишняя работа, утечки, обработка уже закрытого экрана.

```typescript
import { takeUntil } from "rxjs";

override async boot() {
  await super.boot();

  this.context
    .watch()
    .pipe(takeUntil(this.destroy$))
    .subscribe((data) => {
      // реакция на изменение контекста
    });
}
```

`watch()` сам дожидается `init()`, если хранилище ещё не создано.

```typescript
// плохо: подписка живёт дольше entry
this.context.watch().subscribe(() => {
  this.doSomething();
});
```

Если задача чисто визуальная, подписка не нужна: хватит `ref` с `conditions`/`rules` и серверных обработчиков.

`takeUntil` закрывает только подписку. Сам Context уничтожается отдельно, см. `context-destroy-with-entry`. Вместо `takeUntil` можно отписаться явно в `onLeave`/destroy-хуке.
