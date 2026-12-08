---
title: Content-Encoding header
short-title: Content-Encoding
slug: Web/HTTP/Reference/Headers/Content-Encoding
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

Der HTTP-{{Glossary("representation_header", "Repräsentationsheader")}} **`Content-Encoding`** listet die Kodierungen und die Reihenfolge auf, in der sie auf eine Ressource angewendet wurden.
So erfährt der Empfänger, wie er die Daten dekodieren muss, um das ursprüngliche, im Header {{HTTPHeader("Content-Type")}} beschriebene Inhaltsformat zu erhalten.
Die Inhaltskodierung wird hauptsächlich verwendet, um Inhalte zu komprimieren, ohne Informationen über den ursprünglichen Medientyp zu verlieren.

Server sollten Daten so weit wie möglich komprimieren und, wo sinnvoll, eine Inhaltskodierung verwenden.
Die erneute Komprimierung bereits komprimierter Medientypen wie .zip oder .jpeg ist normalerweise nicht sinnvoll, da sie die Dateigröße erhöhen kann.
Wenn das ursprüngliche Medium bereits kodiert ist (z. B. als .zip-Datei), wird diese Information nicht in den Header `Content-Encoding` aufgenommen.

Wenn der Header `Content-Encoding` vorhanden ist, beziehen sich andere Metadaten (z. B. {{HTTPHeader("Content-Length")}}) auf die kodierte Form der Daten und nicht auf die ursprüngliche Ressource, sofern nicht ausdrücklich etwas anderes angegeben ist.
Die Inhaltskodierung unterscheidet sich von {{HTTPHeader("Transfer-Encoding")}}: `Transfer-Encoding` regelt, wie die HTTP-Nachrichten selbst [von Station zu Station](/de/docs/Web/HTTP/Reference/Headers#hop-by-hop_headers) über das Netzwerk übertragen werden.

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">Header-Typ</th>
      <td>{{Glossary("Representation_header", "Repräsentationsheader")}}</td>
    </tr>
    <tr>
      <th scope="row">{{Glossary("Forbidden_request_header", "Verbotener Anfrageheader")}}</th>
      <td>Nein</td>
    </tr>
  </tbody>
</table>

## Syntax

```http
Content-Encoding: gzip
Content-Encoding: compress
Content-Encoding: deflate
Content-Encoding: br
Content-Encoding: zstd
Content-Encoding: dcb
Content-Encoding: dcz

// Multiple, in the order in which they were applied
Content-Encoding: deflate, gzip
```

## Direktiven

- `gzip`
  - : Ein Format, das die [Lempel-Ziv-Kodierung](https://en.wikipedia.org/wiki/LZ77_and_LZ78#LZ77) (LZ77) mit einer 32-Bit-CRC verwendet.
    Dies ist das ursprüngliche Format des UNIX-Programms _gzip_.
    Der HTTP/1.1-Standard empfiehlt außerdem, dass Server, die diese Inhaltskodierung unterstützen, aus Kompatibilitätsgründen `x-gzip` als Alias erkennen.
- `compress`
  - : Ein Format, das den [Lempel-Ziv-Welch-Algorithmus](https://en.wikipedia.org/wiki/LZW) (LZW) verwendet.
    Der Name des Werts stammt vom UNIX-Programm _compress_, das diesen Algorithmus implementierte.
    Wie das Programm _compress_, das aus den meisten UNIX-Distributionen verschwunden ist, wird diese Inhaltskodierung heute von vielen Browsern nicht verwendet, unter anderem wegen eines Patentproblems (das Patent lief 2003 aus).
- `deflate`
  - : Verwendet die [zlib](https://en.wikipedia.org/wiki/Zlib)-Struktur (definiert in {{rfc(1950)}}) mit dem [deflate](https://en.wikipedia.org/wiki/Deflate)-Komprimierungsalgorithmus (definiert in {{rfc(1951)}}).
- `br`
  - : Ein Format, das die Struktur des {{Glossary("Brotli_compression", "Brotli")}}-Algorithmus verwendet (definiert in {{rfc(7932)}}).
- `zstd`
  - : Ein Format, das die Struktur des {{Glossary("Zstandard_compression", "Zstandard")}}-Algorithmus verwendet (definiert in {{rfc(8878)}}).
- `dcb`
  - : Ein Format, das den [Dictionary-Compressed-Brotli-Algorithmus](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-compression-dictionary#name-dictionary-compressed-brotl) verwendet. Siehe [Übertragung von Komprimierungswörterbüchern](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport).

- `dcz`
  - : Ein Format, das den [Dictionary-Compressed-Zstandard-Algorithmus](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-compression-dictionary#name-dictionary-compressed-zstan) verwendet. Siehe [Übertragung von Komprimierungswörterbüchern](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport).

## Beispiele

### Komprimierung mit gzip

Auf Clientseite können Sie eine Liste von Komprimierungsverfahren angeben, die mit einer HTTP-Anfrage gesendet wird. Der Header {{HTTPHeader("Accept-Encoding")}} wird verwendet, um die Inhaltskodierung auszuhandeln.

```http
Accept-Encoding: gzip, deflate
```

Der Server antwortet mit dem verwendeten Verfahren, das im Antwortheader `Content-Encoding` angegeben wird.

```http
Content-Encoding: gzip
```

Ob ein Server die vom Client angeforderten Komprimierungsverfahren verwendet, hängt von seiner Konfiguration und seinen Fähigkeiten ab.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{HTTPHeader("Accept-Encoding")}}
- {{HTTPHeader("Transfer-Encoding")}}
- {{Glossary("Brotli_compression", "Brotli-Komprimierung")}}
- {{Glossary("GZip_compression", "GZip-Komprimierung")}}
- {{Glossary("Zstandard_compression", "Zstandard-Komprimierung")}}
- [Leitfaden zur Übertragung von Komprimierungswörterbüchern](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport)
