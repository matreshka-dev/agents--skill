---
name: register-color-tokens
description: >-
  Регистрация ColorToken в clientSettings.colors.registry Matreshka BFF после
  создания или использования токена. Применять при добавлении и правке токенов,
  при подключении colors: { [ColorRole.*]: ... } и при ошибке клиента
  "Color token ... not found".
---

# Регистрация color token

Недостаточно создать файл токена. Любой `ColorToken`, переданный в `colors` компонента или в `clientSettings.colors.default`, должен лежать в `clientSettings.colors.registry`. Клиент получает палитру при handshake именно оттуда, и без записи в реестре упадёт с `Color token <id> not found`. Id токена — хеш его содержимого (`colorTokenId`, SHA-1 от JSON), и по этому id клиент резолвит палитру.

Как это связано в конфиге приложения:

- определение — модуль с экспортом `*ColorToken` (обычно каталог вроде `color-tokens/`);
- регистрация — массив `clientSettings.colors.registry`;
- тема приложения — `clientSettings.colors.default`, роли на `html` (platform overlays, fallback); токены оттуда тоже должны быть в `registry`;
- использование — `colors: { [ColorRole.*]: ... }` на страницах и в общих компонентах.

На клиенте классы для `properties.colors` вешаются на `ServerComponentWrapper`, а `default` — на `document.documentElement`. Общие переходы вроде `colorRoleTransition` палитрой не являются, в `registry` их не добавляют.

## Состояния

В каждой теме (`default` или `light`/`dark`) обязательно только `default`; `hover`, `active` и `focus` опциональны:

- `hover` — `:hover` (`.interactive`, обёртки полей);
- `active` — `:active`;
- `focus` — `:focus-visible` и `:focus-within`, в том числе для `focusWithinStyle`.

Незаданные состояния клиент заменяет значением `default` (через `--{role}-color_hover`, `--{role}-color_focus` и т. д.). Поэтому у интерактивных токенов (кнопки, поля) задавай `focus` явно, иначе фокус по Tab или в input визуально не отличится от обычного состояния.

## Новый токен

1. Создай токен: экспорт `*ColorToken: ColorToken`, при необходимости `transition: colorRoleTransition`.
2. Импортируй его в модуль с `clientSettings` и добавь в `colors.registry`.
3. Используй в компонентах и (если нужно) в `colors.default` ту же константу.
4. Перезагрузи клиент, чтобы прошёл новый handshake; dev-сервер backend подхватывает изменения сам.

Токен, объявленный, но не попавший в `registry`, либо регистрируй, либо не используй в UI.

```typescript
// определение токена
export const bgAccentPrimaryTintColorToken: ColorToken = {
  light: { ... },
  dark: { ... },
  transition: colorRoleTransition,
};

// clientSettings
import { bgAccentPrimaryTintColorToken } from '...';
// ...
colors: {
  registry: [
    // ...
    bgAccentPrimaryTintColorToken,
  ],
  default: {
    [ColorRole.Background]: bgPrimaryColorToken,
  },
},

// компонент BFF
colors: { [ColorRole.Background]: bgAccentPrimaryTintColorToken },
```

Как не повторять одни и те же токены на каждом потомке — `inherit-color-roles-in-tree`.
