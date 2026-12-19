---
name: instant-ui-set-context-value
description: >-
  API context.local / ref.local (set, toggle, inc, dec) для мгновенного
  обновления Context на клиенте без server-interaction. Применять для
  hover-флагов, переключателей, счётчиков и фильтров.
---

# `context.local` / `ref.local`: мгновенный UI через Context

Когда UI должен обновиться сразу, не дожидаясь `server-interaction`, меняй Context локальным действием: клиент обновит своё зеркало без round-trip. Решение «локально или на сервере» — в `prefer-local-actions`, а здесь только сами операции.

| Операция | Через context | Через ref |
|---|---|---|
| set | `context.local.set(patch, config?)` — patch по dotted-путям | `ref.local.set(value, config?)` |
| toggle | `context.local.toggle(path, config?)` — boolean-пути | `ref.local.toggle(config?)` |
| inc | `context.local.inc(path, step?, config?)` — числовые пути | `ref.local.inc(step?, config?)` |
| dec | `context.local.dec(path, step?, config?)` | `ref.local.dec(step?, config?)` |

Шаг у `inc` / `dec` по умолчанию `1`: его прибавляет или вычитает клиент. `toggle` и `inc`/`dec` типизированы по `PathValue`, то есть принимают только boolean- и number-пути соответственно. В `config` можно передать `conditions` (только клиентская фильтрация) и `sync`.

По умолчанию клиент после обновления зеркала шлёт `context-values` на BFF, и путь должен быть в `schema`. Если серверу значение не нужно, передай `{ sync: false }`; когда это уместно, описано в `context-local-sync-false`.

```typescript
stack(
  {
    onMouseEnter: this.context.local.set({ hovered: true }, { sync: false }),
    onMouseLeave: this.context.local.set({ hovered: false }, { sync: false }),
  },
  [text("Hover")],
);

button({ onClick: this.context.local.toggle("enabled") }, [text("Переключить")]);
button({ onClick: enabledRef.local.toggle() }, [text("Переключить")]);

button({ onClick: this.context.local.inc("quantity") }, [text("Добавить")]);
button({ onClick: this.context.local.dec("quantity") }, [text("Убрать")]);
button({ onClick: quantityRef.local.dec() }, [text("Убрать")]);

// sync по умолчанию: dirty должен быть в schema
button({ onClick: this.context.local.set({ dirty: true }) }, [
  text("Сохранить черновик"),
]);

// выполнится, только если на клиенте status === "on"
button(
  {
    onClick: deviceRef.local.set("off", {
      conditions: [when.equals(deviceRef.ref("status"), "on")],
    }),
  },
  [text("Power")],
);
```

Если выставлять `loading` только в серверном handler (`this.context.set({ loading: true })` внутри `onClick`), UI будет ждать сеть, и кнопку можно нажать повторно. Для loading при submit ставь `loadingRef.local.set(true, { sync: false })`; весь рецепт с защитой от повторной отправки — в `prevent-duplicate-form-submit`.

Связанные скиллы: `prefer-local-actions` (выбор local или server, компоненты и глобальные действия), `local-actions-boundaries` (как совмещать local и server в одном событии).
