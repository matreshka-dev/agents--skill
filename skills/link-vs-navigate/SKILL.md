---
name: link-vs-navigate
description: >-
  Выбор между link.value (настоящая ссылка) и currentClientPlatform().navigate()
  в onClick (переход, решаемый на BFF) в Matreshka BFF. Применяй при добавлении
  кнопок, ссылок и навигации из BFF-обработчиков.
---

# `link` или `navigate()`

Если URL известен или собирается из контекста, используй `link: { value }`: в браузере это настоящая ссылка, работают новая вкладка и «открыть в…». Если путь выбирается на BFF после логики (авторизация, флаги, сервисы), вызывай `currentClientPlatform().navigate(path)` в `onClick`. Переход тогда выполняется без `<a href>`.

```typescript
// статический URL
button({ link: { value: "/settings" } }, [text("Настройки")]);

// URL с значением из контекста — всё равно link
button(
  { link: { value: `/users/${this.context.ref("userId").toString()}` } },
  [text("Профиль")],
);

// путь решает сервер в момент клика
button(
  {
    onClick: () => {
      const ok = this.context.get("isAuthorized");
      currentClientPlatform().navigate(ok ? "/dashboard" : "/login");
    },
  },
  [text("Продолжить")],
);
```

Частая ошибка — вешать `navigate()` на кнопку, которой нужна обычная ссылка: пользователь теряет открытие в новой вкладке.

```typescript
// плохо: URL известен, а ссылки нет
button({ onClick: () => currentClientPlatform().navigate(`/users/${id}`) }, [
  text("Профиль"),
]);
```

Динамическую часть пути в `link` вставляй через `ref.toString()` в шаблонной строке (см. `context-ref-in-strings`).
