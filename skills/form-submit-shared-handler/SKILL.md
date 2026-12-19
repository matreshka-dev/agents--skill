---
name: form-submit-shared-handler
description: >-
  Поля и кнопка подтверждения Matreshka BFF оборачиваются в form(), а form.onSubmit
  и button.onClick используют один общий обработчик. Применяй при создании и ревью форм
  и полей с кнопкой подтверждения для web и mobile.
---

# Один обработчик для submit и клика

Поля и кнопку подтверждения клади внутри `form`, а логику подтверждения выноси в одну функцию и передавай её и в `form.onSubmit`, и в `button.onClick`. `onSubmit` срабатывает на Enter, action мобильной клавиатуры и стандартный submit, `onClick` — на явное нажатие. Это два пути к одной операции, и с общим обработчиком они не разойдутся при правках.

```typescript
const submitForm = () => {
  const name = this.context.get("name");
  this.context.set({ result: `Привет, ${name}` });
};

form({ onSubmit: submitForm }, [
  textInput(this.context.ref("name")),
  button({ onClick: submitForm }, [text("Отправить")]),
]);
```

Копировать тело в два callback или держать две реализации (`confirmByClick` рядом с `submitForm`) не стоит. Если же поля и кнопка лежат в обычном `column` без `form`, Enter и клавиатурный submit работать не будут.

Защита от повторной отправки (флаг `loading`, условие на `ServerAction`) описана в `prevent-duplicate-form-submit`.
