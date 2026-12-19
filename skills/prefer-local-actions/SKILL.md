---
name: prefer-local-actions
description: >-
  Когда выбирать клиентский LocalAction вместо серверного handler и как
  адресовать локальные действия: component.local, instance.local, глобальный
  local. Применять при добавлении или ревью событий, команд компонентов,
  анимации, clipboard и другого чисто клиентского поведения.
---

# Когда выбирать LocalAction

Если действию не нужны BFF, backend, бизнес-правила, авторизация или серверный результат, делай его `LocalAction`: client runtime выполняет его сразу, без `server-interaction` и ожидания round-trip. Server handler нужен, когда надо обратиться к backend, проверить права или инварианты на актуальных данных, сохранить данные на сервере или обработать серверную ошибку.

`conditions` у `LocalAction` фильтруют только на клиенте. Это не проверка безопасности и не бизнес-правило, их место в server handler (`server-action-validate-in-handler`).

Как совмещать local и server в одном событии, описано в `local-actions-boundaries`.

## Контекст

Для изменений Context используй `context.local.*` и `ref.local.*`, это отдельная тема: операции — в `instant-ui-set-context-value`, `{ sync: false }` — в `context-local-sync-false`. `context.set` / `ref.set` не заменяй на `.local`, если запись должна произойти на BFF.

## Компоненты: component и instance

У local API компонента два уровня адресации:

- `component.local.*` адресовано базовому id компонента и выполняется у всех его активных instances в текущем клиенте. Это broadcast внутри одного client runtime, откуда пришло взаимодействие; другие клиенты его не получают.
- `instance.local.*` адресовано `instance.id` и выполняется у одного DOM-инстанса.

`Component` — BFF-объект с базовым `id`, `ComponentInstance` — одно появление компонента на клиенте. В обработчике события `instance` приходит в аргументе:

```ts
const map = new Map({
  apiKey: process.env.MAPS_KEY!,
  center: { latitude: 55.75, longitude: 37.62 },
  zoom: 12,
});

button(
  {
    onClick: ({ instance }) => [
      instance.local.setZoom(8), // только карта, по которой кликнули
      instance.component.local.zoomIn(), // все instances этого map-компонента
    ],
  },
  [text("Масштаб")],
);
```

Если instance нужен до события, создай его через `createInstance()` и положи каждый созданный `ComponentInstance` в дерево только один раз.

Типовые локальные методы:

- `map.local` и `board.local`: `setCenter`, `setZoom`, `zoomIn`, `zoomOut`;
- `stack.local.scrollTo`, `camera.local.switchCamera`;
- команды `textEditor.local`;
- `dialog.local.close`, `popover.local.close`.

Параметры обычно совпадают с серверными командами; дополнительно можно передать `ActionConfig` с `conditions`.

Закрытие entry — выбери область явно:

```ts
instance.local.close(); // один dialog/popover
instance.component.local.close(); // все instances компонента в текущем клиенте
```

Внутри самого entry dialog/popover доступно `this.local.close()` — закрытие без round-trip. Серверное `component.close()` / `this.close()` выполняется на BFF и может отправить команду инстансам на разных клиентах (или только явно переданным instances); используй его, когда нужен ack с BFF.

## Глобальные действия

Действия, не привязанные к компоненту, лежат в объекте `local`:

```ts
import { local } from "@matreshka/bff/core";

button({ onClick: [local.writeTextToClipboard("Скопировано")] }, [
  text("Скопировать"),
]);
```

`local.animate(...)` тоже глобальное: ему передают полную конфигурацию (`duration`, `effects`). Для анимации конкретного компонента укажи `componentId` или используй `component.local` / `instance.local`, если там есть такой метод.

Связанные скиллы: `instant-ui-set-context-value`, `context-local-sync-false`, `local-actions-boundaries`, `prevent-duplicate-form-submit`.
