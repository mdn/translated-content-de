---
title: "ClipboardItem: Konstruktor ClipboardItem()"
short-title: ClipboardItem()
slug: Web/API/ClipboardItem/ClipboardItem
l10n:
  sourceCommit: 4acc43a772dcd147cc64df2d384b139f7ef0937c
---

{{APIRef("Clipboard API")}} {{securecontext_header}}

Der Konstruktor **`ClipboardItem()`** erstellt ein neues [`ClipboardItem`](/de/docs/Web/API/ClipboardItem)-Objekt. Es repräsentiert Daten, die mit den Methoden [`clipboard.write()`](/de/docs/Web/API/Clipboard/write) und [`clipboard.read()`](/de/docs/Web/API/Clipboard/read) der [Clipboard API](/de/docs/Web/API/Clipboard_API) in der Zwischenablage gespeichert beziehungsweise aus ihr gelesen werden können.

> [!NOTE]
> Mit den Methoden `read()` und `write()` können Sie Textzeichenfolgen und beliebige Daten verarbeiten, die durch [`Blob`](/de/docs/Web/API/Blob)-Instanzen repräsentiert werden. Wenn Sie ausschließlich mit Text arbeiten, sind die Methoden [`Clipboard.readText()`](/de/docs/Web/API/Clipboard/readText) und [`Clipboard.writeText()`](/de/docs/Web/API/Clipboard/writeText) jedoch einfacher zu verwenden.

> [!NOTE]
> Die Unterstützung für Bildformate variiert je nach Browser. Weitere Informationen finden Sie in der [Browser-Kompatibilitätstabelle](/de/docs/Web/API/Clipboard#browser_compatibility) für das `Clipboard`-Interface.

## Syntax

```js-nolint
new ClipboardItem(data)
new ClipboardItem(data, options)
```

### Parameter

- `data`
  - : Ein {{jsxref("Object")}} mit einer oder mehreren Eigenschaften, die jeweils ein anderes Format desselben Zwischenablageeintrags repräsentieren.
    Der Schlüssel jeder Eigenschaft ist ein {{Glossary("MIME_type", "MIME-Typ")}}, beispielsweise `"text/plain"` oder `"text/html"`. Der zugehörige Wert enthält die Daten in diesem Format.

    Ein Schlüssel kann auch ein [benutzerdefiniertes Format](/de/docs/Web/API/Clipboard_API#custom_clipboard_formats) sein: ein MIME-Typ mit dem Präfix `"web "` (das Wort „web“ gefolgt von einem Leerzeichen), beispielsweise `"web text/x-my-format"`.

    Jeder Wert kann auf eine der folgenden Arten repräsentiert werden:
    - als [`Blob`](/de/docs/Web/API/Blob)
    - als Zeichenfolge
    - als {{jsxref("Promise")}}, das mit einem `Blob` oder einer Zeichenfolge erfüllt wird.

- `options` {{optional_inline}}
  - : Ein Objekt mit den folgenden Eigenschaften:
    - `presentationStyle` {{optional_inline}}
      - : Einer der drei Strings `unspecified`, `inline` oder `attachment`.
        Der Standardwert ist `unspecified`.

        `inline` signalisiert Anwendungen, in die der Inhalt eingefügt wird, dass das `ClipboardItem` an der Einfügestelle direkt in den Inhalt integriert werden soll. `attachment` signalisiert, dass das `ClipboardItem` als Anhang hinzugefügt werden soll. `unspecified` übermittelt diesen Anwendungen keine entsprechenden Informationen.

## Beispiele

Das folgende Beispiel ruft mit [`fetch()`](/de/docs/Web/API/Window/fetch) ein PNG-Bild ab und erstellt daraus mithilfe der Methode [`Response.blob()`](/de/docs/Web/API/Response/blob) ein neues [`ClipboardItem`](/de/docs/Web/API/ClipboardItem).
Anschließend wird dieses Element mit der Methode [`Clipboard.write()`](/de/docs/Web/API/Clipboard/write) in die Zwischenablage geschrieben.

Ein Beispiel, das mehrere Darstellungen mit unterschiedlichen MIME-Typen in ein `ClipboardItem` schreibt und wieder ausliest, finden Sie unter [Mehrere Formate aus der Zwischenablage lesen](/de/docs/Web/API/Clipboard/read#reading_multiple_formats_from_the_clipboard).

> [!NOTE]
> [`Clipboard.write()`](/de/docs/Web/API/Clipboard/write) akzeptiert ein Array von `ClipboardItem`-Objekten. Wenn das zugrunde liegende Betriebssystem das Schreiben mehrerer Elemente jedoch nicht unterstützt, wird nur das erste Element geschrieben.
> Einige Browserversionen lösen eine Ausnahme aus, wenn das Array mehr als ein Element enthält (siehe [Browser-Kompatibilität](/de/docs/Web/API/Clipboard/write#browser_compatibility) unter `Clipboard.write()`).

```js
async function writeClipImg() {
  try {
    if (ClipboardItem.supports("image/png")) {
      const imgURL = "/my-image.png";
      const data = await fetch(imgURL);
      const blob = await data.blob();
      await navigator.clipboard.write([
        new ClipboardItem({
          [blob.type]: blob,
        }),
      ]);
      console.log("Fetched image copied.");
    } else {
      console.log("image png is not supported");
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
