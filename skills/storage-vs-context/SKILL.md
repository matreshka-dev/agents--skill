---
name: storage-vs-context
description: >-
  Что класть в клиентский `client.storage`, а что в BFF Context: токены,
  tenant id, флаги онбординга против состояния страницы и формы. Применять при
  сохранении данных, в route guard и при проектировании состояния страницы.
---

# `client.storage` или `Context`

`client.storage` хранит данные клиента: он держит snapshot в `client-state`, переживает reload и сессии, и доступен в роутере ещё до создания `Page`. `Context` живёт на BFF, синхронизируется с клиентом и описывает состояние текущего сценария: поля формы, списки, loading UI.

Поэтому в `storage` идёт всё, что нужно до построения страницы или после перезагрузки (JWT, tenant id, флаги онбординга), а в `Context` — редактируемый UI, который синхронизируется через `ref`.

```typescript
// guard до Page: решение принимается по storage
app.router.addPage("/admin", async (client) => {
  const jwt = client.storage.get("jwt");
  const session = await authService.findSessionByJwt(jwt);
  return session?.role === "admin" ? new AdminPage() : undefined;
});

// запись токена с BFF
client.storage.set("jwt", token);
```

```typescript
import { createContext } from '@matreshka/bff/core';

// состояние экрана
class ProfilePage extends Page {
  context = createContext({
    data: async () => ({ name: "", editing: false }),
  });
}
```

Типичные промахи: JWT только в `Context`, когда роутер должен решать доступ до создания `Page` (контекста там ещё нет), и черновик формы в `storage`, когда он не нужен между визитами.

О guard — `route-guard-return-undefined`.
