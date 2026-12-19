---
name: focus-within-style-field-wrappers
description: >-
  focusWithinStyle в Matreshka BFF на stack/surface/button вокруг инпутов и
  field-подобных контролов: hover и focus-цвета применяются к внешней обёртке,
  когда фокус внутри потомка. Применять при вёрстке text field, textarea,
  select, date-field и любых обёрток над input.
---

# `focusWithinStyle` для обёрток полей

Когда фокус клавиатуры попадает на потомка (вложенный input, textarea), а фон, рамка и hover/focus-цвета нужны на внешней обёртке, включи на ней `focusWithinStyle: true`. Без него оболочка при фокусе в input никак не реагирует.

Подходит для `Surface`/`stack` вокруг `text-input`, `textarea`, `password-input`, для select и tree-select, оформленных как `button` с `onClick` → popover/dialog (пресет обёртки тот же, что у text-input), и вообще для любой кастомной обёртки «border + padding + фон снаружи, ввод внутри».

На обёртке обычно нужны:

- `focusWithinStyle: true` — hover и `focus`-цвета палитры при `:focus-within`;
- `surface: true` — фон поверхности;
- `outline` с `OutlineType.Border` — рамка, цвет берётся из `ColorRole.Border`;
- `colors` — минимум `Background` и `Border`; для содержимого `Text`, `Placeholder`, `Icon` на обёртке или по наследованию (`inherit-color-roles-in-tree`);
- `radius` и `padding` — единый «ящик» поля.

Повторяющийся набор вынеси в общий пресет приложения (например, в `@styles/...`). Токены с состояниями `default` / `hover` / `active` / `focus` регистрируются в `clientSettings.colors.registry` (`register-color-tokens`); для полей критичен `focus`, а `active` нужен только если сама обёртка нажимается.

```typescript
import { fieldInputColors, fieldSurfaceStyles } from "../@styles/field";

export class ProjectTextInput extends Surface {
  constructor(config: ProjectTextInputInitConfig) {
    super({
      ...fieldSurfaceStyles,
      ...config,
      colors: {
        ...fieldSurfaceStyles.colors,
        ...fieldInputColors,
        ...config.colors,
      },
      content: config.content,
    });
  }
}
```

```typescript
// select с тем же пресетом обёртки, что у text-input
button(
  {
    ...fieldSurfaceStyles,
    onClick: () => { /* popover / dialog */ },
    colors: {
      ...fieldSurfaceStyles.colors,
      ...fieldInputColors,
    },
  },
  [text(labelRef), icon(/* chevron */)],
);
```

Два типичных промаха:

```typescript
// Рамка и фон есть, но без focusWithinStyle оболочка не реагирует на фокус в input
stack(
  {
    surface: true,
    outline: [{ type: OutlineType.Border, properties: { width: 1 } }],
    colors: { [ColorRole.Background]: fieldBgToken },
  },
  [textInput({ ref: "name" })],
);

// focusWithinStyle без surface/outline: показывать состояние нечем
stack({ focusWithinStyle: true }, [textInput({ ref: "name" })]);
```

Когда `focusWithinStyle` не нужен:

- обычная кнопка, пункт меню или ссылка без вложенного input — хватает `onClick` или `link` (см. `link-vs-navigate`);
- hover/active, управляемые через context и `rules` (например, меню с `onMouseEnter`) — `focusWithinStyle` их не заменяет;
- нужен только цвет нажатия — это `active` в токене, а не `focus`;
- декоративный stack без фокусируемых потомков.
