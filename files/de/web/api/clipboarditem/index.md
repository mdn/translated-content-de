---
title: ClipboardItem
slug: Web/API/ClipboardItem
l10n:
  sourceCommit: 4acc43a772dcd147cc64df2d384b139f7ef0937c
---

{{APIRef("Clipboard API")}}{{SecureContext_Header}}

Die Schnittstelle **`ClipboardItem`** der [Clipboard API](/de/docs/Web/API/Clipboard_API) repräsentiert ein einzelnes Datenelement, das in die Zwischenablage kopiert oder aus ihr gelesen wird. Sie wird mit [`Clipboard.write()`](/de/docs/Web/API/Clipboard/write) beziehungsweise [`Clipboard.read()`](/de/docs/Web/API/Clipboard/read) verwendet.

> [!NOTE]
> Mit den Methoden `read()` und `write()` können Sie sowohl Textzeichenfolgen als auch beliebige Daten verarbeiten, die durch [`Blob`](/de/docs/Web/API/Blob)-Instanzen repräsentiert werden. Wenn Sie ausschließlich mit Text arbeiten, sind die Methoden [`Clipboard.readText()`](/de/docs/Web/API/Clipboard/readText) und [`Clipboard.writeText()`](/de/docs/Web/API/Clipboard/writeText) jedoch einfacher zu verwenden.

## Konstruktor

- [`ClipboardItem()`](/de/docs/Web/API/ClipboardItem/ClipboardItem)
  - : Erstellt ein neues **`ClipboardItem`**-Objekt mit einem oder mehreren {{Glossary("MIME_type", "MIME-Typen")}} als Schlüsseln und den zugehörigen Daten als Werten.

## Instanzeigenschaften

- [`types`](/de/docs/Web/API/ClipboardItem/types) {{ReadOnlyInline}}
  - : Gibt ein {{jsxref("Array")}} von {{Glossary("MIME_type", "MIME-Typen")}} zurück, jeweils einen für jede Repräsentation der Daten im `ClipboardItem`.
- [`presentationStyle`](/de/docs/Web/API/ClipboardItem/presentationStyle) {{ReadOnlyInline}}
  - : Gibt einen der folgenden Werte zurück: `"unspecified"`, `"inline"` oder `"attachment"`.

## Statische Methoden

- [`ClipboardItem.supports()`](/de/docs/Web/API/ClipboardItem/supports_static)
  - : Prüft, ob ein bestimmter {{Glossary("MIME_type", "MIME-Typ")}} von der Zwischenablage unterstützt wird. So kann eine Website vor dem Schreiben von Daten feststellen, ob der MIME-Typ unterstützt wird.

## Instanzmethoden

- [`getType()`](/de/docs/Web/API/ClipboardItem/getType)
  - : Gibt ein {{jsxref("Promise")}} zurück, das mit einem [`Blob`](/de/docs/Web/API/Blob) des angeforderten {{Glossary("MIME_type", "MIME-Typs")}} erfüllt wird. Wird der MIME-Typ nicht gefunden, tritt ein Fehler auf.

## Beschreibung

Ein einzelnes `ClipboardItem` kann mehrere Repräsentationen derselben Daten gleichzeitig enthalten, die jeweils durch einen anderen {{Glossary("MIME_type", "MIME-Typ")}} gekennzeichnet sind. Beispielsweise könnte kopierter formatierter Text sowohl als `text/html` als auch als `text/plain` gespeichert werden.
Eine Repräsentation kann auch ein [benutzerdefiniertes Format](/de/docs/Web/API/Clipboard_API#custom_clipboard_formats) verwenden: einen MIME-Typ mit dem Präfix `"web "` für Daten, für die es keine standardisierte Repräsentation gibt.

Beim Erstellen eines `ClipboardItem` übergeben Sie diese Repräsentationen als Eigenschaften eines einzelnen Objekts, deren Schlüssel die MIME-Typen sind. Einzelheiten finden Sie unter [`ClipboardItem()`](/de/docs/Web/API/ClipboardItem/ClipboardItem).

Wenn Sie ein `ClipboardItem` lesen, finden Sie seine verfügbaren Formate in [`types`](/de/docs/Web/API/ClipboardItem/types) und können jedes Format einzeln mit [`getType()`](/de/docs/Web/API/ClipboardItem/getType) abrufen.

## Beispiele

### Text in die Zwischenablage schreiben

In diesem Beispiel definieren wir zunächst zwei Konstanten mit Referenzen auf ein {{htmlelement("p")}}-Element mit Text und ein {{htmlelement("button")}}-Element.

Anschließend definieren wir eine Funktion namens `copyToClipboard()`. Sie speichert zunächst den MIME-Typ `"text/plain"` in einer Konstanten und erstellt dann ein Objekt namens `clipboardItemData`. Dieses enthält eine Eigenschaft, deren Schlüssel dem MIME-Typ entspricht und deren Wert der Text ist, den wir in die Zwischenablage kopieren möchten – in diesem Fall der Inhalt des `<p>`-Elements. Da wir mit Text arbeiten, können wir ihn direkt übergeben, statt einen [`Blob`](/de/docs/Web/API/Blob) erstellen zu müssen.

Mit dem Konstruktor [`ClipboardItem()`](/de/docs/Web/API/ClipboardItem/ClipboardItem) erstellen wir ein neues `ClipboardItem`-Objekt und übergeben es an die Methode [`Clipboard.write()`](/de/docs/Web/API/Clipboard/write), um den Text in die Zwischenablage zu kopieren.

Zum Schluss fügen wir dem `<button>` einen Event-Listener hinzu, damit die Funktion beim Klicken ausgeführt wird.

```js
const textSource = document.querySelector("p");
const copyBtn = document.querySelector("button");

async function copyToClipboard() {
  const type = "text/plain";
  const clipboardItemData = {
    [type]: textSource.textContent,
  };
  const clipboardItem = new ClipboardItem(clipboardItemData);
  await navigator.clipboard.write([clipboardItem]);
}

copyBtn.addEventListener("click", copyToClipboard);
```

### Ein Bild in die Zwischenablage schreiben

Hier prüfen wir mit [`supports()`](/de/docs/Web/API/ClipboardItem/supports_static), ob der MIME-Typ `image/svg+xml` unterstützt wird.
Falls ja, rufen wir mit der [Fetch API](/de/docs/Web/API/Fetch_API) ein SVG-Bild ab und lesen es anschließend als [`Blob`](/de/docs/Web/API/Blob) ein. Damit erstellen wir ein `ClipboardItem`, das in die Zwischenablage geschrieben wird.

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
      console.log("Fetched image copied.");
    } else {
      console.log("SVG images are not supported by the clipboard.");
    }
  } catch (err) {
    console.error(err.name, err.message);
  }
}
```

### Aus der Zwischenablage lesen

Hier rufen wir über die Methode [`clipboard.read()`](/de/docs/Web/API/Clipboard/read) alle Elemente in der Zwischenablage ab.
Anschließend verwenden wir die Eigenschaft [`ClipboardItem.types`](/de/docs/Web/API/ClipboardItem/types), um den Parameter für [`getType()`](/de/docs/Web/API/ClipboardItem/getType) festzulegen und das entsprechende Blob-Objekt zurückzugeben.

Jedes `clipboardItem` kann dabei in `types` mehrere MIME-Typen aufführen, da ein einzelner Eintrag in der Zwischenablage mehrere Format-Repräsentationen gleichzeitig enthalten kann.

```js
async function getClipboardContents() {
  try {
    const clipboardItems = await navigator.clipboard.read();

    for (const clipboardItem of clipboardItems) {
      const formats = {};
      for (const type of clipboardItem.types) {
        formats[type] = await clipboardItem.getType(type);
      }
      console.log(formats); // e.g. { "text/html": Blob, "text/plain": Blob }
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

- [`Clipboard.read()`](/de/docs/Web/API/Clipboard/read)
- [`Clipboard.write()`](/de/docs/Web/API/Clipboard/write)
- [`ClipboardChangeEvent`](/de/docs/Web/API/ClipboardChangeEvent)
- [Clipboard API](/de/docs/Web/API/Clipboard_API)
- [Artikel zur Bildunterstützung für die Async Clipboard API](https://web.dev/articles/async-clipboard)
