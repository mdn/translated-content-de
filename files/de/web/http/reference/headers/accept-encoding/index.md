---
title: Accept-Encoding header
short-title: Accept-Encoding
slug: Web/HTTP/Reference/Headers/Accept-Encoding
l10n:
  sourceCommit: be35405059b9fb289689a9c168e0833fb76faa29
---

Der HTTP-**`Accept-Encoding`**-{{Glossary("request_header", "Anfrage-")}} und {{Glossary("response_header", "Antwort-Header")}} gibt an, welche Inhaltskodierung (üblicherweise ein Komprimierungsalgorithmus) der Absender versteht.
Bei Anfragen wählt der Server mittels [Inhaltsaushandlung](/de/docs/Web/HTTP/Guides/Content_negotiation) eine der vom Client vorgeschlagenen Kodierungen aus und teilt dem Client seine Wahl mit dem Antwort-Header {{HTTPHeader("Content-Encoding")}} mit.
In Antworten gibt der Header an, welche Inhaltskodierungen der Server in Nachrichten an die angeforderte Ressource versteht, damit die Kodierung bei späteren Anfragen an diese Ressource verwendet werden kann.
Beispielsweise ist `Accept-Encoding` in einer {{HTTPStatus("415", "415 Unsupported Media Type")}}-Antwort enthalten, wenn bei einer Anfrage an eine Ressource (z. B. mit {{HTTPMethod("PUT")}}) eine nicht unterstützte Kodierung verwendet wurde.

Selbst wenn Client und Server dieselben Komprimierungsalgorithmen unterstützen, kann der Server entscheiden, den Antwortinhalt nicht zu komprimieren, sofern auch der Wert `identity` akzeptabel ist.
Das kommt häufig in zwei Fällen vor:

1. Die Daten sind bereits komprimiert. Eine erneute Komprimierung verringert die übertragene Datenmenge dann nicht und kann den Inhalt in manchen Fällen sogar vergrößern.
   Das gilt beispielsweise für bereits komprimierte Bildformate wie JPEG.
2. Der Server ist überlastet und kann keine Rechenressourcen für die Komprimierung bereitstellen. Microsoft empfiehlt beispielsweise, nicht zu komprimieren, wenn ein Server mehr als 80 % seiner Rechenleistung beansprucht.

Solange die Direktiven `identity;q=0` oder `*;q=0` den Wert `identity`, der keine Kodierung bedeutet, nicht ausdrücklich ausschließen, darf der Server niemals einen Fehler {{HTTPStatus("406", "406 Not Acceptable")}} zurückgeben.

> [!NOTE]
> Die IANA führt [eine Liste offizieller Inhaltskodierungen](https://www.iana.org/assignments/http-parameters#content-coding).
> Die Kodierungen `bzip` und `bzip2` sind nicht standardisiert, können aber in manchen Fällen verwendet werden, insbesondere zur Unterstützung älterer Systeme.

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">Header-Typ</th>
      <td>{{Glossary("Request_header", "Anfrage-Header")}}, {{Glossary("Response_header", "Antwort-Header")}}</td>
    </tr>
    <tr>
      <th scope="row">{{Glossary("Forbidden_request_header", "Verbotener Anfrage-Header")}}</th>
      <td>Ja</td>
    </tr>
  </tbody>
</table>

## Syntax

```http
Accept-Encoding: gzip
Accept-Encoding: compress
Accept-Encoding: deflate
Accept-Encoding: br
Accept-Encoding: zstd
Accept-Encoding: dcb
Accept-Encoding: dcz
Accept-Encoding: identity
Accept-Encoding: *

// Multiple algorithms, weighted with the quality value syntax:
Accept-Encoding: deflate, gzip;q=1.0, *;q=0.5
```

## Direktiven

- `gzip`
  - : Ein Komprimierungsformat, das die [Lempel-Ziv-Kodierung](https://en.wikipedia.org/wiki/LZ77_and_LZ78#LZ77) (LZ77) mit einer 32-Bit-CRC verwendet.
- `compress`
  - : Ein Komprimierungsformat, das den [Lempel-Ziv-Welch-Algorithmus](https://en.wikipedia.org/wiki/LZW) (LZW) verwendet.
- `deflate`
  - : Ein Komprimierungsformat, das die [zlib](https://en.wikipedia.org/wiki/Zlib)-Struktur mit dem Komprimierungsalgorithmus [_deflate_](https://en.wikipedia.org/wiki/DEFLATE) verwendet.
- `br`
  - : Ein Komprimierungsformat, das den [Brotli](https://en.wikipedia.org/wiki/Brotli)-Algorithmus verwendet.
- `zstd`
  - : Ein Komprimierungsformat, das den [Zstandard](https://en.wikipedia.org/wiki/Zstd)-Algorithmus verwendet.
- `dcb`
  - : Ein Format, das den [Dictionary-Compressed-Brotli](https://httpwg.org/specs/rfc9842.html#dictionary-compressed-brotli)-Algorithmus verwendet. Siehe [Übertragung von Komprimierungswörterbüchern](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport).
- `dcz`
  - : Ein Format, das den [Dictionary-Compressed-Zstandard](https://httpwg.org/specs/rfc9842.html#dictionary-compressed-zstandard)-Algorithmus verwendet. Siehe [Übertragung von Komprimierungswörterbüchern](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport).
- `identity`
  - : Bezeichnet die Identitätsfunktion (also ohne Veränderung oder Komprimierung). Dieser Wert gilt immer als akzeptabel, auch wenn er nicht angegeben wird.
- `*` (Platzhalter)
  - : Entspricht jeder Inhaltskodierung, die nicht bereits im Header aufgeführt ist. Dies ist der Standardwert, wenn der Header fehlt. Diese Direktive bedeutet nicht, dass ein bestimmter Algorithmus unterstützt wird, sondern gibt an, dass keine Präferenz besteht.
- `;q=` (Gewichtung durch Qualitätswerte)
  - : Die Werte werden nach Präferenz geordnet. Diese wird durch einen relativen {{Glossary("Quality_values", "Qualitätswert")}} ausgedrückt, der als _Gewicht_ bezeichnet wird.

## Beispiele

### Standardwerte für Accept-Encoding

Bei der Navigation im Browser hat der Anfrage-Header `Accept-Encoding` üblicherweise den folgenden Wert:

```http
GET /en-US/ HTTP/2
Host: developer.mozilla.org
Accept-Encoding: gzip, deflate, br, zstd
```

### Gewichtete Accept-Encoding-Werte

Der folgende Header zeigt `Accept-Encoding`-Präferenzen anhand eines Qualitätswerts zwischen `0` (niedrigste Priorität) und `1` (höchste Priorität).
Die Brotli-Komprimierung hat den Wert `1.0`. Damit ist `br` die erste Wahl des Clients, gefolgt von `gzip` mit der Priorität `0.8` und allen anderen Inhaltskodierungen mit `0.1`:

```http
Accept-Encoding: br;q=1.0, gzip;q=0.8, *;q=0.1
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{HTTPStatus("415", "415 Unsupported Media Type")}}
- HTTP-[Inhaltsaushandlung](/de/docs/Web/HTTP/Guides/Content_negotiation)
- Ein Header mit dem Ergebnis der Inhaltsaushandlung: {{HTTPHeader("Content-Encoding")}}
- Weitere ähnliche Header: {{HTTPHeader("TE")}}, {{HTTPHeader("Accept")}}, {{HTTPHeader("Accept-Language")}}
- {{Glossary("Brotli_compression", "Brotli-Komprimierung")}}
- {{Glossary("GZip_compression", "GZip-Komprimierung")}}
- {{Glossary("Zstandard_compression", "Zstandard-Komprimierung")}}
- [Leitfaden zur Übertragung von Komprimierungswörterbüchern](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport)
