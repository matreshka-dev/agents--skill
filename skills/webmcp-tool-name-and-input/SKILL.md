---
name: webmcp-tool-name-and-input
description: >-
  Как объявлять WebMCP-тулзы Matreshka (webMcpTool / WebMcpTool): допустимое имя,
  inputSchema на Zod с понятными .describe(), условия видимости, ожидание команд
  платформы и доставки контекста, читаемые return и ошибки execute. Применяй при
  добавлении и правке тулзов, tools() в entry, setTools на платформе.
---

# WebMCP-тулзы

`webMcpTool({ ... })` и `new WebMcpTool({ ... })` — один и тот же класс, предпочтителен функциональный `webMcpTool`. `execute` остаётся на BFF и возвращает строку. Клиент отдаёт агенту `name`, `description` и JSON Schema из `inputSchema`.

## Имя

`name` после `trim` должно совпасть с `/^[A-Za-z0-9_-]+$/`, иначе конструктор бросит ошибку (только латиница, цифры, дефис и подчёркивание). Подходят `save_note`, `get-order-status`, `fillNote2`; пробел, кириллица, точка, слэш и пустая строка не пройдут.

Агент выбирает тулз по имени, поэтому у одновременно доступных тулзов имена должны различаться. При коллизии клиент допишет суффикс (`save_2`), и тулз станет хуже узнаваем.

## Input

Аргументы описывай схемой Zod 4 в `inputSchema`: TypeScript выведет из неё тип аргумента `execute`. BFF проверяет input до вызова `execute`; при ошибке агент получает текст Zod, а `execute` не запускается. Без `inputSchema` `execute` вызывается без аргументов.

В браузер уходит `z.toJSONSchema(inputSchema)`. Комментарии в коде агент не видит, а готовый JSON Schema-объект передавать нельзя. Смысл поля пиши через `.describe()`.

### Описание полей

Прежде чем писать схему, посмотри, что `execute` делает с input. Если значение попадает в `Context` (`context.set`, `ref.set`), найди все остальные места, откуда в это поле что-то пишется:

- стартовые `data()` и схема контекста;
- input, привязанный к тому же ref;
- `onClick`, submit и другие handler, которые делают `set` того же ключа;
- подписи, placeholder и варианты выбора рядом с контролом.

Тип Zod описывает хранимое значение. В `.describe()` оставь то, что нужно, чтобы выбрать значение: подпись и допустимые варианты. Context, BFF и то, куда значение потом запишется, агенту знать не нужно.

Голого `z.number()` или `z.string()` для id мало: агент увидит «число» и подставит произвольный id. Если набор значений известен в момент `tools()`, закрой его одним `z.literal` по id из того же массива, что рисует UI. В JSON Schema это станет `enum`. А в `.describe()` перечисли пары «значение — подпись» из того же массива.

С другими контролами так же: у `numberInput` укажи min, max, step и единицу, у текста — формат и то, что это не id, у даты — ISO с часовым поясом, у boolean — что означает `true` по подписи на экране.

`description` тулза отвечает на вопрос «зачем его вызывать», `.describe()` поля — «какое значение передать».

### Пример: селект, в контексте число

На экране селект «Тип доставки». В контекст и в тулз уходит `typeId`, подпись остаётся только в UI.

```ts
const deliveryTypes = [
  { id: 1, label: "Курьер" },
  { id: 2, label: "Самовывоз" },
  { id: 3, label: "Пункт выдачи" },
] as const;

// Тот же deliveryTypes питает селект на экране.
const typeIds = deliveryTypes.map((item) => item.id);
const typeIdOptions = deliveryTypes
  .map((item) => `${item.id} — «${item.label}»`)
  .join("; ");

webMcpTool({
  name: "set_delivery_type",
  description: "Выбирает тип доставки. Заказ не оформляет.",
  inputSchema: z.object({
    typeId: z.literal(typeIds).describe(`Тип доставки: ${typeIdOptions}.`),
  }),
  execute: async (input) => {
    await lastValueFrom(this.context.set({ typeId: input.typeId }));
    const label = deliveryTypes.find((item) => item.id === input.typeId)?.label;
    return `Выбран тип «${label}»`;
  },
});
```

`lastValueFrom` тут ждёт всех получателей контекста — это нормально, когда контекст существует для одного клиента. Как дождаться конкретного клиента, см. ниже.

Так не надо: имя с пробелом и кириллицей не создастся, `z.number()` не говорит, какое число какому пункту селекта соответствует, а `context.set` не дожидается доставки.

```ts
webMcpTool({
  name: "Выбрать тип",
  description: "Ставит тип",
  inputSchema: z.object({
    typeId: z.number(),
  }),
  execute: async (input) => {
    this.context.set({ typeId: input.typeId });
    return "ok";
  },
});
```

## Условия видимости

`conditions` решают, виден ли тулз агенту: пока они выполнены, клиент его показывает, когда перестают — убирает. Несколько условий в массиве означают «и». При самом вызове BFF `conditions` не проверяет, поэтому проверку на момент выполнения пиши в `execute`.

## Дождаться действия на клиенте

Перед `return` дождись всего, что должно быть уже видно в браузере, иначе агент получит ответ раньше, чем изменится экран.

Команды клиентской платформы возвращают Observable, из них и собирай цепочку. `firstValueFrom` ждёт согласованную точку: диалог смонтирован, геолокация получена, скачивание запущено. `context.set` и `ref.set` отдают прогресс доставки: в `delivered` копятся клиенты, уже получившие значения. Для экрана одного пользователя дождись, пока в списке появится его `Client`, а чтобы дождаться всех получателей, используй `lastValueFrom`.

```ts
const platform = currentClientPlatform();
const client = currentClient();
const dialog = new RequestDialog();

await firstValueFrom(platform.showDialog(dialog));
await firstValueFrom(
  dialog.context
    .set({ comment: input.comment })
    .pipe(filter(({ delivered }) => delivered.includes(client))),
);

return "Диалог заявки открыт, комментарий подставлен. Проверьте данные и сохраните.";
```

`showDialog` завершается, когда диалог смонтирован, а не когда пользователь его закрыл. Поэтому сначала открываем диалог, потом заполняем его контекст и только после этого отвечаем агенту.

## Результат и ошибка `execute`

Строку из `return` читает агент, так что пиши, что произошло: что создано, номер, статус. «ok», «true» и «done» ему ничего не говорят.

`throw new Error("...")` прерывает вызов, и агент видит текст ошибки, поэтому он должен быть понятным и без технических подробностей. Оберни вызов в `try`, в `catch` определи тип ошибки через `instanceof` и по нему собери текст. Если ошибку уже вернула команда платформы, отдай её текст как есть.

```ts
webMcpTool({
  name: "create_request",
  description: "Создаёт заявку на доставку.",
  inputSchema: z.object({
    comment: z.string().describe("Комментарий к заявке."),
  }),
  execute: async (input) => {
    try {
      const request = await this.requests.create(input.comment);
      return `Заявка №${request.number} создана. Статус: «Новая».`;
    } catch (error) {
      if (error instanceof AddressOutsideZoneError) {
        throw new Error("Доставка по этому адресу недоступна.");
      }
      if (error instanceof SlotTakenError) {
        throw new Error("Выбранное время доставки уже занято.");
      }
      throw new Error("Не удалось создать заявку.");
    }
  },
});
```
