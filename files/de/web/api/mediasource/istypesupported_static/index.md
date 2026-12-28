---
title: "MediaSource: Statische Methode isTypeSupported()"
short-title: isTypeSupported()
slug: Web/API/MediaSource/isTypeSupported_static
l10n:
  sourceCommit: b2fffe0449f6163d7fdb1d66e0169eab93b9c5f3
---

{{APIRef("Media Source Extensions")}}{{AvailableInWorkers("window_and_dedicated")}}

Die statische Methode **`isTypeSupported()`** der Schnittstelle [`MediaSource`](/de/docs/Web/API/MediaSource) gibt einen booleschen Wert zurück. Er ist `true`, wenn der angegebene MIME-Typ und der (optionale) Codec vom aktuellen {{Glossary("user_agent", "User-Agent")}} _wahrscheinlich_ unterstützt werden.

Das bedeutet, dass der User-Agent für diesen Medientyp [`SourceBuffer`](/de/docs/Web/API/SourceBuffer)-Objekte erstellen kann. Ist der Rückgabewert `false`, kann der User-Agent Medien im angegebenen Format mit Sicherheit _nicht_ verarbeiten.

## Syntax

```js-nolint
MediaSource.isTypeSupported(type)
```

### Parameter

- `type`
  - : Eine Zeichenfolge, die den MIME-Typ eines [Bytestromformats](/de/docs/Web/API/Media_Source_Extensions_API#byte_stream_formats) angibt und optional einen [`codecs`-Parameter](/de/docs/Web/Media/Guides/Formats/codecs_parameter) mit einer kommagetrennten Liste der unterstützten Codecs enthält.

### Rückgabewert

Der Wert `false`, wenn Medien des angegebenen Typs _nicht_ wiedergegeben werden können.

Der Wert `true`, wenn der Browser Medien des angegebenen Typs _wahrscheinlich_ wiedergeben kann. Dies ist _keine_ Garantie. Ihr Code muss darauf vorbereitet sein, dass die Medien möglicherweise nicht korrekt oder gar nicht wiedergegeben werden.

Alle Web-APIs, die mit Mediendateien arbeiten, verwenden einen Ansatz mit den Abstufungen „nein/vielleicht/wahrscheinlich“ (oder in diesem Fall „nein oder wahrscheinlich“), um zu bestimmen, ob ein Medientyp verwendet werden kann. Mediendateien sind komplexe Gebilde mit zu vielen feinen Unterschieden, um sich sicher sein zu können, bevor ihre Inhalte tatsächlich verwendet werden.

## Beispiele

Der folgende Ausschnitt stammt aus einem Beispiel von Nick Desaulniers ([vollständige Demo ansehen](https://nickdesaulniers.github.io/netfix/demo/bufferAll.html) oder [Quellcode herunterladen](https://github.com/nickdesaulniers/netfix/blob/gh-pages/demo/bufferAll.html)). Die hier nicht definierte Funktion `getMediaSource()` gibt eine `MediaSource` zurück.

```js
const assetURL = "frag_bunny.mp4";
// Need to be specific for Blink regarding codecs
// ./mp4info frag_bunny.mp4 | grep Codec
const mimeCodec = 'video/mp4; codecs="avc1.42E01E, mp4a.40.2"';
let mediaSource;

if ("MediaSource" in window && MediaSource.isTypeSupported(mimeCodec)) {
  mediaSource = getMediaSource();
  console.log(mediaSource.readyState); // closed
  video.src = URL.createObjectURL(mediaSource);
  mediaSource.addEventListener("sourceopen", sourceOpen);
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

- [Media Source Extensions API](/de/docs/Web/API/Media_Source_Extensions_API)
- [Leitfaden zu Medientypen und -formaten im Web](/de/docs/Web/Media/Guides/Formats)
- [Codecs in gängigen Medientypen](/de/docs/Web/Media/Guides/Formats/codecs_parameter)
- [`SourceBuffer`](/de/docs/Web/API/SourceBuffer)
- [`SourceBufferList`](/de/docs/Web/API/SourceBufferList)
