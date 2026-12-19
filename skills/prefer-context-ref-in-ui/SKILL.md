---
name: prefer-context-ref-in-ui
description: >-
  В дереве UI Matreshka BFF данные контекста передаются как ContextRef, а не как
  снимок из context.get(). Применять при сборке output/input, when.*, forEach и
  операндов local-действий, а также при ревью страниц, где get() попадает в
  props отображения.
---

# Ref вместо get() в UI

Когда `content()`, хелпер верстки или `forEach`-generator собирают дерево, поле контекста нужно отдавать как `ContextRef`. `get()` читает значение один раз при сериализации: текст останется замороженным, и после `textInput`, `set` или ответа сервера клиент его не перерисует. Ref привязывает компонент к пути, и клиент обновляет его сам.

```typescript
// ✅ обновляется вместе с контекстом
text(this.context.ref("name"));
textInput(this.context.ref("draft"));
text({
  conditions: [when.defined(this.context.ref("subtitle"))],
  ref: this.context.ref("subtitle"),
});
forEach({
  ref: this.context.ref("items"),
  generator: ({ ref: itemRef }) => text(itemRef.ref("title")),
});

// ❌ имя зафиксировано при serialize
text(this.context.get("name"));
text(`Привет, ${this.context.get("name")}`); // смешанный текст — через ref().toString()
forEach({
  ref: this.context.ref("items"),
  generator: ({ ref: itemRef }) => text(itemRef.get().title),
});
```

Смешанный текст собирается через `ref().toString()` — [context-ref-in-strings](../context-ref-in-strings/SKILL.md).

## Операнды local-действий

То же касается значений, которые уходят в `local.set` / `inc` / `dec`: `get()` в дереве запишет значение, прочитанное при сборке, а не в момент события. Передай ref — клиент разрешит его при выполнении действия.

```typescript
// ❌ в hoveredAccrualId запишется id, прочитанный при serialize
onMouseEnter: this.context.ref("hoveredAccrualId").local.set(rowRef.get().id);

// ✅ id читается в момент mouseenter
onMouseEnter: this.context.ref("hoveredAccrualId").local.set(rowRef.ref("id"));
```

Если значение после сборки гарантированно не меняется, снимок допустим.

## Где get() на месте

`get()` — для логики на BFF, а не для показа поля пользователю:

- обработчики (`onClick`, `onSubmit`), сервисы: прочитать, посчитать, вызвать API. Записывать лучше через уже имеющийся ref (`ref.set`), иначе `context.set({ path })` — см. [context-value-ref-in-api](../context-value-ref-in-api/SKILL.md);
- структура дерева: набор блоков зависит от длины списка, роли, feature-flag. Данные при этом нужно загрузить заранее: [context-init-in-boot](../context-init-in-boot/SKILL.md);
- `boot()`: нормализация данных до первой сериализации.

```typescript
const greetingRef = this.context.ref("greeting");

onSubmit: () => {
  const name = this.context.get("name");
  greetingRef.set(`Привет, ${name}`);
};
```

Видимость блоков лучше выражать через `when.*` на ref, чем через `if (this.context.get("loading"))` с разными статическими ветками: клиент переключит блок без пересборки дерева на сервере.
