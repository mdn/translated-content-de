---
title: "MediaSource: Methode addSourceBuffer()"
short-title: addSourceBuffer()
slug: Web/API/MediaSource/addSourceBuffer
l10n:
  sourceCommit: b2fffe0449f6163d7fdb1d66e0169eab93b9c5f3
---

{{APIRef("Media Source Extensions")}}{{AvailableInWorkers("window_and_dedicated")}}

Die Methode **`addSourceBuffer()`** der Schnittstelle [`MediaSource`](/de/docs/Web/API/MediaSource) erstellt einen neuen [`SourceBuffer`](/de/docs/Web/API/SourceBuffer) mit dem angegebenen {{Glossary("MIME_type", "MIME-Typ")}} und fügt ihn der Liste [`sourceBuffers`](/de/docs/Web/API/MediaSource/sourceBuffers) des `MediaSource` hinzu.
Der neue `SourceBuffer` wird außerdem zurückgegeben.

## Syntax

```js-nolint
addSourceBuffer(mimeType)
```

### Parameter

- `mimeType`
  - : Eine Zeichenfolge, die den {{Glossary("MIME_type", "MIME-Typ")}} der Daten angibt, die an den neuen [`SourceBuffer`](/de/docs/Web/API/SourceBuffer) angehängt werden.
    Es muss sich um einen unterstützten [Byte-Stream-Formattyp](/de/docs/Web/API/Media_Source_Extensions_API#byte_stream_formats) handeln, optional mit einem [`codecs`-Parameter](/de/docs/Web/Media/Guides/Formats/codecs_parameter).
    Beispielsweise gibt `video/mp4; codecs="avc1.42E01E, mp4a.40.2"` MP4 mit H.264-Video und AAC-Audio an, was weithin unterstützt wird.

### Rückgabewert

Ein [`SourceBuffer`](/de/docs/Web/API/SourceBuffer)-Objekt, das den neu erstellten und zur Medienquelle hinzugefügten Source Buffer darstellt.

### Ausnahmen

- `InvalidAccessError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der für `mimeType` angegebene Wert eine leere Zeichenfolge statt eines gültigen MIME-Typs ist.
- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn sich [`MediaSource`](/de/docs/Web/API/MediaSource) nicht im [`readyState`](/de/docs/Web/API/MediaSource/readyState) `"open"` befindet.
- `NotSupportedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der angegebene `mimeType` vom {{Glossary("user_agent", "User Agent")}} nicht unterstützt wird oder nicht mit den MIME-Typen anderer [`SourceBuffer`](/de/docs/Web/API/SourceBuffer)-Objekte kompatibel ist, die bereits in der Liste [`sourceBuffers`](/de/docs/Web/API/MediaSource/sourceBuffers) der Medienquelle enthalten sind.
- [`QuotaExceededError`](/de/docs/Web/API/QuotaExceededError)
  - : Wird ausgelöst, wenn der User Agent keine weiteren `SourceBuffer`-Objekte verarbeiten kann oder wenn das Erstellen eines neuen `SourceBuffer` mit dem angegebenen `mimeType` zu einer [nicht unterstützten Konfiguration von `SourceBuffer`-Objekten](https://w3c.github.io/media-source/#sourcebuffer-configuration) führen würde.

## Beispiele

Der folgende Ausschnitt stammt aus einem Beispiel von Nick Desaulniers ([vollständige Demo ansehen](https://nickdesaulniers.github.io/netfix/demo/bufferAll.html) oder [Quellcode herunterladen](https://github.com/nickdesaulniers/netfix/blob/gh-pages/demo/bufferAll.html), um es genauer zu untersuchen). Die hier nicht definierte Funktion `getMediaSource()` gibt einen `MediaSource` zurück.

```js
const assetURL = "frag_bunny.mp4";
// Need to be specific for Blink regarding codecs
// ./mp4info frag_bunny.mp4 | grep Codec
const mimeCodec = 'video/mp4; codecs="avc1.42E01E, mp4a.40.2"';
const mediaSource = getMediaSource();

if ("MediaSource" in window && MediaSource.isTypeSupported(mimeCodec)) {
  console.log(mediaSource.readyState); // closed
  mediaSource.addEventListener("sourceopen", sourceOpen);
  video.src = URL.createObjectURL(mediaSource);
} else {
  console.error("Unsupported MIME type or codec: ", mimeCodec);
}

function sourceOpen() {
  console.log(this.readyState); // open
  const sourceBuffer = mediaSource.addSourceBuffer(mimeCodec);
  fetchAB(assetURL, (buf) => {
    sourceBuffer.addEventListener("updateend", () => {
      mediaSource.endOfStream();
      video.play();
      console.log(mediaSource.readyState); // ended
    });
    sourceBuffer.appendBuffer(buf);
  });
}
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`SourceBuffer`](/de/docs/Web/API/SourceBuffer)
- [`SourceBufferList`](/de/docs/Web/API/SourceBufferList)
