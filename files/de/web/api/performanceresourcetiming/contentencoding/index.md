---
title: "PerformanceResourceTiming: Eigenschaft contentEncoding"
short-title: contentEncoding
slug: Web/API/PerformanceResourceTiming/contentEncoding
l10n:
  sourceCommit: be35405059b9fb289689a9c168e0833fb76faa29
---

{{APIRef("Performance API")}}{{AvailableInWorkers}}{{SeeCompatTable}}

Die schreibgeschützte Eigenschaft **`contentEncoding`** der Schnittstelle [`PerformanceResourceTiming`](/de/docs/Web/API/PerformanceResourceTiming) ist ein String, der die Inhaltskodierung der abgerufenen Ressource angibt.

Die Inhaltskodierung wird aus dem HTTP-Header {{httpheader("Content-Encoding")}} der Antwort beim Abrufen der Ressource ermittelt.

## Wert

Ein String, der die Inhaltskodierung angibt. Er kann einen der folgenden Werte haben:

- `gzip`
  - : Ein Format, das die [Lempel-Ziv-Kodierung](https://en.wikipedia.org/wiki/LZ77_and_LZ78#LZ77) (LZ77) mit einer 32-Bit-CRC verwendet.
    Dies ist das ursprüngliche Format des UNIX-Programms _gzip_.
    Der HTTP/1.1-Standard empfiehlt außerdem, dass Server, die diese Inhaltskodierung unterstützen, aus Kompatibilitätsgründen `x-gzip` als Alias erkennen.
- `compress`
  - : Ein Format, das den [Lempel-Ziv-Welch-Algorithmus](https://en.wikipedia.org/wiki/LZW) (LZW) verwendet.
    Der Name des Werts stammt vom UNIX-Programm _compress_, das diesen Algorithmus implementierte.
    Wie das Programm _compress_, das aus den meisten UNIX-Distributionen verschwunden ist, wird diese Inhaltskodierung heute von vielen Browsern nicht verwendet, unter anderem aufgrund einer Patentproblematik (das Patent lief 2003 aus).
- `deflate`
  - : Verwendet die [zlib](https://en.wikipedia.org/wiki/Zlib)-Struktur (definiert in {{rfc(1950)}}) mit dem [deflate](https://en.wikipedia.org/wiki/Deflate)-Kompressionsalgorithmus (definiert in {{rfc(1951)}}).
- `br`
  - : Ein Format, das die Struktur des {{Glossary("Brotli_compression", "Brotli")}}-Algorithmus verwendet (definiert in {{rfc(7932)}}).
- `zstd`
  - : Ein Format, das die Struktur des {{Glossary("Zstandard_compression", "Zstandard")}}-Algorithmus verwendet (definiert in {{rfc(8878)}}).
- `dcb` {{experimental_inline}}
  - : Ein Format, das den [Dictionary-Compressed Brotli-Algorithmus](https://httpwg.org/specs/rfc9842.html#dictionary-compressed-brotli) verwendet. Siehe [Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport).
- `dcz` {{experimental_inline}}
  - : Ein Format, das den [Dictionary-Compressed Zstandard-Algorithmus](https://httpwg.org/specs/rfc9842.html#dictionary-compressed-zstandard) verwendet. Siehe [Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport).

## Beispiele

### Ressourcen filtern

Mit der Eigenschaft `contentEncoding` lassen sich gezielt Resource-Timing-Einträge abrufen, beispielsweise nur solche, die sich auf [Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport) beziehen.

Das folgende Beispiel verwendet einen [`PerformanceObserver`](/de/docs/Web/API/PerformanceObserver), um über neue `resource`-Performance-Einträge zu informieren, sobald sie in der Performance-Timeline des Browsers erfasst werden.
Mit der Option `buffered` kann auch auf Einträge zugegriffen werden, die vor der Erstellung des Observers erfasst wurden.

```js
const observer = new PerformanceObserver((list) => {
  const dictionaryCompressedResources = list
    .getEntries()
    .filter(
      (entry) =>
        entry.contentEncoding === "dcb" || entry.contentEncoding === "dcz",
    );
  console.log(dictionaryCompressedResources);
});

observer.observe({ type: "resource", buffered: true });
```

Das folgende Beispiel verwendet [`Performance.getEntriesByType()`](/de/docs/Web/API/Performance/getEntriesByType). Die Methode gibt nur die `resource`-Performance-Einträge zurück, die zum Zeitpunkt ihres Aufrufs in der Performance-Timeline des Browsers vorhanden sind.

```js
const dictionaryCompressedResources = performance
  .getEntriesByType("resource")
  .filter(
    (entry) =>
      entry.contentEncoding === "dcb" || entry.contentEncoding === "dcz",
  );
console.log(dictionaryCompressedResources);
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
