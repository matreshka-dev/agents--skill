---
name: context-validate-untrusted-sources
description: >-
  Zod на границе BFF для недоверенных данных: входящих context-values от клиента
  (schema у Context) и ответов сторонних API. Применять при добавлении Context,
  инпутов, local-записей, интеграций или ревью входящих значений.
---

# Zod для данных из недоверенных источников

TypeScript проверяет только код, который пишет сервер. Всё, что приходит снаружи, надо проверять Zod в рантайме до использования: сообщение клиента, ответ стороннего API, внешний сервис. Важно не где выполняется код, а можно ли доверять данным: формат ответа может смениться, интеграция может сломаться, клиент может прислать заведомо некорректное сообщение.

Собственные записи сервера (`data()`, `context.set`, `ref.set`, `replace`) схема не проверяет, их тип обеспечивает TypeScript.

## Клиент и `schema` Context

Для клиента `schema` делает две вещи: перечисляет ключи, которые ему можно менять, и проверяет тип значения. Входящее `context-values` затрагивает только ключи из этой схемы.

В `schema` нужен ключ, который клиент меняет и это изменение уходит на BFF:

- в него пишет компонент через `ref`: `textInput`, `passwordInput`, `numberInput`, `textarea`, `textEditor`;
- его пишет `context.local.*` / `ref.local.*` (`set`, `toggle`, `inc`, `dec`) без `{ sync: false }`.

Ключи только для BFF и ключи, которые клиент пишет с `{ sync: false }` (см. `context-local-sync-false`), в схему не добавляют. Чтение ref (`text`, `when.equals`) клиентской записи не создаёт. Если клиентских записей на BFF нет, `schema` не нужна. Если ключ меняют и клиент, и сервер, он остаётся в схеме: серверную запись она не ограничивает.

Без `schema` любое входящее `context-values` отклоняется ошибкой. Ключ вне схемы тоже даёт ошибку, и весь patch сообщения не применяется. Ошибка уходит в стандартный поток ошибок клиента.

### Почему список ключей нужен явно

Любая сериализованная ссылка на контекст (компонент, condition, плейсхолдер `@{…}`, payload local-действия) привязывает клиента ко всему контексту: он получает полный snapshot (`context-init`) и может прислать `context-values` по любому ключу, в том числе несуществующему или с другим типом. Типы `textInput(ref)` и `context.local.*` защищают только исходный код BFF, но не входящее сообщение. Поэтому ключи только для BFF не должны попадать в схему: иначе клиент сможет записать в них значение подходящего типа.

`schema` данные не скрывает: ключ вне схемы всё равно есть в snapshot. Всё, что клиент видеть не должен (секреты, внутренние поля), не клади в сериализуемый контекст.

## Как описать схему клиентских ключей

Тип в схеме должен совпадать с тем, что контрол или local-действие реально отправляет:

- строковый input — `z.string()` (пустая строка допустима);
- `numberInput`, `inc`, `dec` — `z.number()`;
- `toggle` — `z.boolean()`;
- `local.set` объекта или массива — та же форма, что в patch.

Вложенный путь (`user.email`, `items[0].qty`) описывай деревом `z.object` / `z.array`, иначе пути в схеме не будет.

Схема отвечает за тип и право писать в ключ. Формат вроде email на каждый символ и бизнес-правила проверяются на submit в server handler (см. `context-zod-draft-not-live-strict`, `server-action-validate-in-handler`).

```typescript
import { createContext } from "@matreshka/bff/core";

context = createContext({
  schema: z.object({
    query: z.string(),
    quantity: z.number(),
    enabled: z.boolean(),
  }),
  data: async () => ({
    query: "",
    quantity: 1,
    enabled: false,
    orderId: "srv-1",
    role: "viewer",
  }),
});

textInput({ ref: this.context.ref("query") });
button({ onClick: this.context.local.inc("quantity") }, [text("+")]);
button({ onClick: this.context.ref("enabled").local.toggle() }, [text("Вкл")]);

// orderId и role пишет только BFF
this.context.set({ role: "editor" });
```

Контекст, в который пишет только сервер, остаётся без `schema`:

```typescript
context = createContext({
  data: async () => ({ title: "Счёт", balance: 0 }),
});
```

Частая ошибка — input без схемы:

```typescript
context = createContext({
  data: async () => ({ query: "", role: "viewer" }),
});

textInput({ ref: this.context.ref("query") });
```

Клиент меняет `query`, а схемы нет, поэтому BFF отклонит `context-values`. Добавь в `schema` только `query`; `role` клиенту менять нельзя.

## Сторонний API

Ответ внешнего сервиса недоверен, даже если запрос делает сервер и для клиента интеграции есть типы. Разбери payload как `unknown` и проверь Zod до записи в Context: `parse()` упадёт на границе получения данных, а не позже в компоненте.

Поля, которые клиент менять не должен, не добавляй в `schema` Context только ради `parse`: ключи схемы одновременно разрешены клиенту на запись. Проверь их отдельной Zod-схемой и запиши результат через `set` или `replace`:

```typescript
const deliverySchema = z.object({
  status: z.enum(["pending", "shipped", "delivered"]),
  trackingNumber: z.string(),
});

context = createContext({
  data: async () => ({ status: "pending", trackingNumber: "" }),
});

const response = await fetch(deliveryApiUrl);
const payload: unknown = await response.json();
const delivery = deliverySchema.parse(payload);

this.context.set(delivery);
```

Если эти же поля клиенту менять можно, перенеси схему в `Context` и разбирай ответ через `context.schema.parse`. Приведение типа вместо `parse` (`await response.json() as Delivery`) ничего не проверяет.

Связанные скиллы: `context-zod-draft-not-live-strict`, `context-local-sync-false`, `instant-ui-set-context-value`, `server-action-validate-in-handler`.
