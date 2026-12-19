---
name: create-instance-before-serialize
description: >-
  Когда в Matreshka BFF нужен Component.createInstance(): animate по componentId,
  различение источника события, popover с отдельным anchor, если один Component
  стоит в дереве несколько раз. Применяй при переиспользовании кнопки или текста в разных местах дерева.
---

# `createInstance()` и instance id

Один BFF-объект `Component` может сериализоваться несколько раз, и тогда DOM-узлы получают instance id `{baseId}-0`, `{baseId}-1` и так далее. События приходят с `instance` того узла, где случился клик или hover. Для простого дублирования достаточно положить один `Component` в дерево дважды: инстансы создадутся при serialize. `createInstance()` нужен, когда ссылку на конкретный будущий инстанс надо получить на BFF заранее.

Анимация другого компонента — по его `id`:

```typescript
import { local } from "@matreshka/bff/core";

const banner = text("Сохранено");

[
  banner,
  button(
    {
      onClick: local.animate({
        componentId: banner.id,
        duration: 300,
        effects: { /* opacity */ },
      }),
    },
    [text("Подсветить")],
  ),
];
```

Две кнопки с общим handler различаются по `instance`:

```typescript
const demoButton = button(
  {
    onClick: ({ instance }) => {
      if (instance === firstButton) { /* … */ }
      if (instance === secondButton) { /* … */ }
    },
  },
  [text("Текст")],
);

const firstButton = demoButton.createInstance();
const secondButton = demoButton.createInstance();
```

Для popover `source` — это `instance` из `onClick`, а не базовый `component.id`. Если визуальный anchor другой (шапка, обёртка поля), нужна отдельная ссылка на него: `createInstance()` или поле, сохранённое при сборке страницы. Тогда `showPopover({ source: instance, anchor: headerInstance }, …)`. Второй инстанс должен быть известен до клика.

Ограничение: `instance.serialize()` можно вызвать на instance только один раз, повторный вызов — ошибка. Для обновления UI используй команды BFF→client или новый instance. Не путай базовый id Component с instance id в `target` interaction.

Связанный скилл: `dialog-vs-popover-platform`.
