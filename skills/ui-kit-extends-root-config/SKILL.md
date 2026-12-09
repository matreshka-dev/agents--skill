---
name: ui-kit-extends-root-config
description: >-
  Types the config of a Matreshka ui.* kit constructor as the init config of
  the root component it returns, plus kit-only fields. Hides a root field only
  when a kit field sets it itself (iconButton round sets radius). Use when
  adding or reviewing packages/ui/kit constructors, or when padding, colors,
  or flexItem should reach the root of ui.button, ui.iconButton, inputs, or
  selects.
---

# Конфиг `ui.*` расширяет конфиг корня

## Правило

Конструктор кита принимает всё, что принимает его корневой компонент, и сверху — свои поля. Пользователь не должен упираться в «этого поля у кита нет», если корень его поддерживает.

```ts
type KitConfig = Omit<RootInitConfig, HiddenKeys> & KitFields;
```

- `RootInitConfig` — конфиг компонента, который функция **возвращает** (`ButtonInitConfig`, `ColumnInitConfig`, `SurfaceInitConfig`), а не вложенного узла.
- Если кит не меняет `content`, оставь его как есть; убирай `content` только когда кит собирает содержимое сам.
- Простой кит без своих полей — просто алиас: `type Config = SurfaceInitConfig`.

## Порядок слияния

1. Стили кита по умолчанию.
2. Конфиг пользователя поверх них.
3. `colors` — вложенное слияние: палитра кита, затем `colors` пользователя. Частичный `colors` не стирает остальную палитру.
4. `undefined`-поля пользователя не должны затирать значения по умолчанию (например, `flexItem`).

## Когда скрывать поле корня

Только если поле кита полностью определяет его значение:

- `ui.iconButton`: `round` ставит `radius: 100` → `radius` из конфига убран.
- `ui.select`, `ui.multiSelect`, `ui.treeSelect`: `onClick` скрыт — открытие списка ставит сам компонент.

Не скрывай, если поле кита лишь задаёт набор значений: `size` и `style` у `ui.button` выставляют отступы, шрифт и т.д., но `radius` остаётся доступным.

## Корень и внутренний узел

Поля корня ставь на корень. Если жест или отрисовку обрабатывает внутренний узел, продублируй нужные поля и на него.

Пример `ui.iconButton`: корень — `Column`, а клик, ссылку, `rules` и `colors` читает внутренняя кнопка, поэтому они заданы на обоих. Дополнительно на кнопку идут только `size`, `style` и `radius` от `round`.

## Чеклист ревью

- Тип конфига выведен из корня, а не переписан вручную по полям.
- Каждое скрытое поле объяснено полем кита.
- Пользовательский конфиг идёт после дефолтов.
- `colors` сливаются, а не заменяются.
- Поля, нужные внутреннему узлу, до него доходят.
