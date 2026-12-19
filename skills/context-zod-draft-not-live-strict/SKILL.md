---
name: context-zod-draft-not-live-strict
description: >-
  Как не ломать живой ввод строгой Zod-схемой Context: draft-поля и проверка
  формата на submit. Применять при описании schema для форм и фильтров, где
  клиент шлёт context-values на каждый символ.
---

# Zod и «живой» ввод в Context

`schema` у `Context` отклоняет невалидные `context-values` от клиента. Поле, привязанное к `textInput`, обновляется на каждый символ, поэтому `z.string().email()` или жёсткий regex на нём не пропустит промежуточное `test@`. Для BFF такое значение просто не применится, и ввод «откатится».

Формат проверяй на submit, а в схеме оставляй то, что допустимо на любом шаге ввода. Два рабочих варианта.

**Draft и проверенное значение в разных ключах.** Клиент пишет в `emailDraft`, handler проверяет и кладёт результат в `email`:

```typescript
import { createContext } from "@matreshka/bff/core";

context = createContext({
  schema: z.strictObject({
    emailDraft: z.string(),
    email: z.string().email().optional(),
  }),
  data: async () => ({ emailDraft: "", email: undefined }),
});

// onSubmit: прочитать emailDraft, при успехе set({ email: validated }),
// иначе показать ошибку
```

**Мягкая схема без draft.** Оставь `email: z.string()` и проверяй формат только в server handler. Проще, если отдельное «проверенное» значение не нужно.

Строгая схема подходит там, где клиент ключ не редактирует посимвольно: поля, которые приходят только с BFF после проверки, или submit, где клиент отправляет уже собранные значения.

Связанный скилл: `context-validate-untrusted-sources` — что вообще должно быть в `schema`.
