---
name: route-guard-return-undefined
description: >-
  Route guard в Matreshka BFF: callback addPage возвращает undefined, чтобы Router
  перешёл к следующему подходящему обработчику, плюс fallback-маршрут `**`.
  Применяй при защищённых маршрутах, проверках доступа и страницах 403/404.
---

# Route guard: `undefined` и fallback

Callback `addPage` может вернуть `undefined` — тогда `Router` ищет следующий подходящий handler. На этом строится guard: проверил доступ, вернул `Page` либо `undefined`, а отдельный маршрут `**` (или цепочка маршрутов) показывает 403/404.

```typescript
app.router.addPage("/admin", async (client) => {
  if (!(await canAccessAdmin(client))) {
    return undefined;
  }
  return new AdminPage();
});

app.router.addPage("**", async () => new ForbiddenPage());
```

Параметры пути и wildcard-группы:

```typescript
app.router.addPage("/users/{id}", async (_client, params) => new UserPage(params.id));
app.router.addPage("/docs/*", async () => new DocsSectionPage());
```

Не бросай `throw` вместо `undefined`, если нужен следующий handler: исключение до fallback не дойдёт.

```typescript
// плохо
app.router.addPage("/admin", async () => {
  if (!isAdmin) throw new Error("forbidden");
});
```

Вернуть `new ForbiddenPage()` прямо из guard тоже можно, но тогда `**` этот случай не подхватит, так что цепочку проектируй явно.

Данные для guard, которые нужны до создания страницы (JWT, tenant), бери из `client.storage`, а не из Context — см. `storage-vs-context`.
