---
title: "FormDataEvent: Konstruktor FormDataEvent()"
short-title: FormDataEvent()
slug: Web/API/FormDataEvent/FormDataEvent
l10n:
  sourceCommit: ff0e04fa1189a516b026ef4856d0e636868543d2
---

{{APIRef("DOM")}}

Der Konstruktor **`FormDataEvent()`** erstellt ein neues [`FormDataEvent`](/de/docs/Web/API/FormDataEvent)-Objekt.

## Syntax

```js-nolint
new FormDataEvent(type, formEventInit)
```

### Parameter

- `type`
  - : Ein String mit dem Namen des Ereignisses.
    Die Groß- und Kleinschreibung ist relevant, und Browser setzen den Wert immer auf `formdata`.
- `formEventInit`
  - : Ein Objekt, das _zusätzlich zu den in [`Event()`](/de/docs/Web/API/Event/Event) definierten Eigenschaften_ die folgenden Eigenschaften haben kann:
    - `formData`
      - : Ein [`FormData`](/de/docs/Web/API/FormData)-Objekt, mit dem das [`FormDataEvent`](/de/docs/Web/API/FormDataEvent) vorab befüllt wird.
        Auf dieses Objekt kann anschließend über die Eigenschaft [`FormDataEvent.formData`](/de/docs/Web/API/FormDataEvent/formData) zugegriffen werden.

### Rückgabewert

Ein neues [`FormDataEvent`](/de/docs/Web/API/FormDataEvent)-Objekt.

## Beispiele

```js
const fd = new FormData();
fd.append("test", "test");

const fdEv = new FormDataEvent("formdata", { formData: fd });

for (const value of fdEv.formData.values()) {
  console.log(value);
}
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`FormDataEvent`](/de/docs/Web/API/FormDataEvent)
