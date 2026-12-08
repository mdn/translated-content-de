---
title: "ClipboardItem: types-Eigenschaft"
short-title: types
slug: Web/API/ClipboardItem/types
l10n:
  sourceCommit: 4acc43a772dcd147cc64df2d384b139f7ef0937c
---

{{APIRef("Clipboard API")}} {{securecontext_header}}

Die schreibgeschützte Eigenschaft **`types`** der Schnittstelle [`ClipboardItem`](/de/docs/Web/API/ClipboardItem) gibt ein {{jsxref("Array")}} der im [`ClipboardItem`](/de/docs/Web/API/ClipboardItem) verfügbaren {{Glossary("MIME_type", "MIME-Typen")}} zurück.

## Wert

Ein {{jsxref("Array")}} der verfügbaren {{Glossary("MIME_type", "MIME-Typen")}}.
[Benutzerdefinierte Formate](/de/docs/Web/API/Clipboard_API#custom_clipboard_formats) sind mit ihrem Präfix `"web "` enthalten, beispielsweise `"web text/x-my-format"`.

## Beispiele

Im folgenden Beispiel werden zunächst alle Elemente aus der Zwischenablage mit der Methode [`Clipboard.read()`](/de/docs/Web/API/Clipboard/read) abgerufen. Anschließend wird anhand der Eigenschaft `types` geprüft, welche Typen verfügbar sind. Mit der Methode [`ClipboardItem.getType()`](/de/docs/Web/API/ClipboardItem/getType) wird dann jedes Datenelement als [`Blob`](/de/docs/Web/API/Blob) zurückgegeben. Wenn für den angegebenen Typ kein Inhalt in der Zwischenablage gefunden wird, wird ein Fehler zurückgegeben.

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
- [Artikel zur Unterstützung von Bildern in der Async Clipboard API](https://web.dev/articles/async-clipboard)
