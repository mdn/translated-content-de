---
title: "ClipboardItem: Statische Methode supports()"
short-title: supports()
slug: Web/API/ClipboardItem/supports_static
l10n:
  sourceCommit: 4acc43a772dcd147cc64df2d384b139f7ef0937c
---

{{APIRef("Clipboard API")}} {{securecontext_header}}

Die statische Methode **`supports()`** der Schnittstelle [`ClipboardItem`](/de/docs/Web/API/ClipboardItem) gibt `true` zurück, wenn die Zwischenablage den angegebenen {{Glossary("MIME_type", "MIME-Typ")}} unterstützt, andernfalls `false`.

Die [Clipboard API](/de/docs/Web/API/Clipboard_API) schreibt die Unterstützung für Klartext, HTML und PNG-Dateien vor. Für diese MIME-Typen gibt `supports()` daher immer `true` zurück; eine Prüfung ist nicht erforderlich.

## Syntax

```js-nolint
supports(type)
```

### Parameter

- `type`
  - : Ein String, der den zu prüfenden {{Glossary("MIME_type", "MIME-Typ")}} angibt.

    Diese MIME-Typen werden immer unterstützt:
    - `text/plain`
    - `text/html`
    - `image/png`

    Diese MIME-Typen werden möglicherweise unterstützt:
    - `image/svg+xml`
    - [Benutzerdefinierte Formate](/de/docs/Web/API/Clipboard_API#custom_clipboard_formats), die mit `"web "` beginnen.
      Der Text nach dem Präfix `"web "` muss ein [korrekt strukturierter Medientyp (MIME-Typ)](/de/docs/Web/HTTP/Guides/MIME_types#structure_of_a_mime_type) sein.

### Rückgabewert

`true`, wenn die Zwischenablage den angegebenen {{Glossary("MIME_type", "MIME-Typ")}} unterstützt, andernfalls `false`.

## Beispiele

### Ein Bild in die Zwischenablage schreiben

Das folgende Beispiel ruft ein SVG-Bild ab, stellt es als [`Blob`](/de/docs/Web/API/Blob) dar und schreibt es anschließend in die Zwischenablage.

Mit `supports()` prüfen wir, ob die Zwischenablage den MIME-Typ `"image/svg+xml"` unterstützt, bevor wir das Bild abrufen und mit [`clipboard.write()`](/de/docs/Web/API/Clipboard/write) in die Zwischenablage schreiben. Außerdem umschließen wir den gesamten Funktionskörper mit einer [`try...catch`](/de/docs/Web/JavaScript/Reference/Statements/try...catch)-Anweisung, um weitere Fehler abzufangen, etwa wenn `ClipboardItem` selbst nicht unterstützt wird.

```js
async function writeClipImg() {
  try {
    if (ClipboardItem.supports("image/svg+xml")) {
      const imgURL = "/my-image.svg";
      const data = await fetch(imgURL);
      const blob = await data.blob();
      await navigator.clipboard.write([
        new ClipboardItem({
          [blob.type]: blob,
        }),
      ]);
      console.log("Fetched image copied to clipboard.");
    } else {
      console.log("SVG image not supported by clipboard");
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
- [Artikel zur Unterstützung von Bildern mit der Async Clipboard API](https://web.dev/articles/async-clipboard)
