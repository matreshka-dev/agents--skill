---
name: inherit-color-roles-in-tree
description: >-
  Роли цвета Matreshka BFF каскадируют по дереву: палитру секции задают на
  родительском контейнере, а не повторяют ColorToken на каждом потомке.
  Применять при стилизации страниц, stack/surface, общих layout-хелперов и при
  ревью дублирующихся блоков colors: { [ColorRole.*]: ... }.
---

# Наследование color roles по дереву

Клиент выставляет переменные ролей на узле `ServerComponentWrapper`, и потомки наследуют их, пока какая-то ветка не задаст `colors` заново. Поэтому палитру секции достаточно один раз описать на контейнере, а не копировать одни и те же `ColorToken` в каждый `text()`, `icon()` и `button()`.

Токены при этом всё равно надо зарегистрировать в `clientSettings.colors.registry` — см. `register-color-tokens`.

Палитра берётся с трёх уровней:

- приложение — `clientSettings.colors.default` на `html`; его видят platform overlays и узлы без своих `colors`;
- секция — `colors` на `stack`, `surface`, `column`, `row`, Page, Dialog; действует на всю ветку ниже;
- отдельный компонент — перекрывает предка и `default`, но только для своей ветки.

Ставь `colors` на корень страницы, диалога или крупного блока (карточка, панель, список) сразу всеми нужными ролями: `Background`, `Text`, `Icon`, `Border` и т. д. На потомке `colors` нужны, когда ветка должна отличаться (акцентная кнопка на нейтральном фоне, вторичный текст, «островная» surface), когда роль нужна только там (`ColorRole.Link` у `text()` с link-процессором) или когда переиспользуемый компонент сам гарантирует контраст и не должен зависеть от неизвестного предка.

```typescript
// Палитра секции на контейнере
stack(
  {
    colors: {
      [ColorRole.Background]: surfaceColorToken,
      [ColorRole.Text]: primaryTextColorToken,
      [ColorRole.Icon]: accentIconColorToken,
    },
  },
  [
    text("Заголовок"),
    text("Описание"),
    button([icon("edit"), text("Изменить")]),
  ],
);

// Те же токены на каждом ребёнке — лишнее дублирование
stack({}, [
  text({ colors: { [ColorRole.Text]: primaryTextColorToken } }, "Заголовок"),
  text({ colors: { [ColorRole.Text]: primaryTextColorToken } }, "Описание"),
]);
```

```typescript
// Переопределение только там, где нужен акцент
stack(
  {
    colors: {
      [ColorRole.Background]: bgPrimaryColorToken,
      [ColorRole.Text]: textPrimaryColorToken,
    },
  },
  [
    text("Обычный текст"),
    button(
      {
        colors: {
          [ColorRole.Background]: bgAccentColorToken,
          [ColorRole.Text]: textOnAccentColorToken,
        },
      },
      [text("Действие")],
    ),
  ],
);
```

Учти: `colors` только подставляют цвет для роли, но сами border, shadow и прочий chrome не включают. `ColorRole.Border` сработает лишь у компонента, который границу действительно рисует.
