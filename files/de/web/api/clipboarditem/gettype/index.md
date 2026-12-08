---
title: "ClipboardItem: getType()-Methode"
short-title: getType()
slug: Web/API/ClipboardItem/getType
l10n:
  sourceCommit: 4acc43a772dcd147cc64df2d384b139f7ef0937c
---

{{APIRef("Clipboard API")}} {{securecontext_header}}

Die **`getType()`**-Methode der [`ClipboardItem`](/de/docs/Web/API/ClipboardItem)-Schnittstelle gibt eine {{jsxref("Promise")}} zurück, die mit einem [`Blob`](/de/docs/Web/API/Blob) des angeforderten {{Glossary("MIME_type", "MIME-Typs")}} erfüllt wird, oder einen Fehler, wenn der MIME-Typ nicht gefunden wird.

Die [`types`](/de/docs/Web/API/ClipboardItem/types)-Eigenschaft des Elements listet die Typen auf, für die Daten verfügbar sind.

## Syntax

```js-nolint
getType(type)
```

### Parameter

- `type`
  - : Ein gültiger {{Glossary("MIME_type", "MIME-Typ")}} oder ein [benutzerdefiniertes Format](/de/docs/Web/API/Clipboard_API#custom_clipboard_formats) wie `"web text/x-my-format"`.

### Rückgabewert

Eine {{jsxref("Promise")}}, die mit einem [`Blob`](/de/docs/Web/API/Blob)-Objekt erfüllt wird.

### Ausnahmen

- `NotFoundError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : `type` entspricht keinem bekannten {{Glossary("MIME_type", "MIME-Typ")}}.
- {{jsxref("TypeError")}}
  - : Es wurde kein Parameter angegeben oder `type` gehört nicht zu den Typen des [`ClipboardItem`](/de/docs/Web/API/ClipboardItem).

## Beispiele

Im folgenden Beispiel rufen wir mit der Methode [`clipboard.read()`](/de/docs/Web/API/Clipboard/read) alle Elemente aus der Zwischenablage ab. Für jedes Element übergeben wir einen Wert aus der Eigenschaft [`ClipboardItem.types`](/de/docs/Web/API/ClipboardItem/types) an die Methode `getType()`, die das entsprechende `Blob`-Objekt zurückgibt.

```js
async function getClipboardContents() {
  try {
    const clipboardItems = await navigator.clipboard.read();

    for (const clipboardItem of clipboardItems) {
      for (const type of clipboardItem.types) {
        const blob = await clipboardItem.getType(type);
        // we can now use blob here
      }
    }
  } catch (err) {
    console.error(err.name, err.message);
  }
}
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Clipboard API](/de/docs/Web/API/Clipboard_API)
- [Artikel zur Bildunterstützung für die Async Clipboard API](https://web.dev/articles/async-clipboard)
