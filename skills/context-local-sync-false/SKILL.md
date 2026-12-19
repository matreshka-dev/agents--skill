---
name: context-local-sync-false
description: >-
  Когда у context.local / ref.local ставить { sync: false }: клиентское
  состояние (hover, loading-lock формы), которое серверу не нужно. Применять
  при добавлении или ревью local-записей в Context.
---

# `{ sync: false }` у local-записи Context

По умолчанию `context.local.*` / `ref.local.*` обновляют зеркало на клиенте и тут же шлют то же изменение на BFF сообщением `context-values`. Для hover или флага `loading` это лишний трафик, а ключ приходится заводить в Zod `schema`, хотя сервер значение не читает.

Если серверу текущее клиентское значение не нужно, передай `{ sync: false }`:

- клиент пишет только своё зеркало, `context-values` не уходит;
- ключ в `schema` не добавляется (TypeScript потребует `{ sync: false }` для пути вне схемы);
- сервер по-прежнему может писать этот ключ через `ref.set` / `context.set`, и клиент получит новое значение.

Если значение читает серверный handler или его надо валидировать (фильтры, черновики, счётчики) — оставь sync по умолчанию и добавь путь в `schema`.

## Hover

```typescript
stack(
  {
    onMouseEnter: this.context.local.set(
      { hoveredMenuItem: "accruals" },
      { sync: false },
    ),
    onMouseLeave: this.context.ref("hoveredMenuItem").local.set(null, {
      sync: false,
    }),
  },
  [text("Меню")],
);
```

Без `{ sync: false }` каждый `mouseenter` / `mouseleave` отправлял бы `context-values`. Ключ `hoveredMenuItem` в `schema` не описывают.

## Loading при submit

```typescript
const loadingRef = this.context.ref("loading");

const submitForm = [
  loadingRef.local.set(true, { sync: false }),
  new ServerAction(
    async () => {
      try {
        await submit();
      } finally {
        loadingRef.set(false);
      }
    },
    { conditions: [when.equals(loadingRef, false)] },
  ),
];
```

Клиенту `loading` нужен, чтобы сразу заблокировать повторную отправку. Серверу клиентское `true` не нужно: он сам сбрасывает флаг через `loadingRef.set(false)`. Полный рецепт формы — в `prevent-duplicate-form-submit`.

## Типичные ошибки

```typescript
// hover с sync по умолчанию — лишний трафик на BFF
onMouseEnter: this.context.local.set({ hovered: true });

// client-only loading в schema: ключ открыт для входящего context-values
schema: z.object({ loading: z.boolean(), login: z.string() });
loadingRef.local.set(true); // без sync: false
```

Связанные скиллы: `instant-ui-set-context-value` (API `.local`), `context-validate-untrusted-sources` (что класть в `schema`), `prevent-duplicate-form-submit`, `writable-context-ref-for-inputs-and-local-actions` (типы ref для sync и `{ sync: false }`).
