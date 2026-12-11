---
title: Compression Dictionary Transport
slug: Glossary/Compression_dictionary_transport
l10n:
  sourceCommit: be35405059b9fb289689a9c168e0833fb76faa29
---

**Compression Dictionary Transport** ermöglicht die Verwendung eines gemeinsam genutzten Komprimierungswörterbuchs anstelle des statischen Standardwörterbuchs der {{Glossary("Brotli_compression", "Brotli-Komprimierung")}} oder {{Glossary("Zstandard_compression", "Zstandard-Komprimierung")}}. Dadurch lässt sich die Übertragungsgröße von HTTP-Antworten erheblich reduzieren.

Wenn ein Client beispielsweise `app.v2.js` herunterlädt und bereits über `app.v1.js` verfügt, kann er diese Datei als Wörterbuch verwenden. So müssen im Wesentlichen nur die Unterschiede und einige Verweise auf die Datei `v1` übertragen werden.

Weitere Informationen finden Sie im [Leitfaden zu Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport).

## Siehe auch

- [Leitfaden zu Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport)
- Verwandte Glossarbegriffe:
  - {{Glossary("Brotli_compression", "Brotli-Komprimierung")}}
  - {{Glossary("Zstandard_compression", "Zstandard-Komprimierung")}}
- [`<link rel="compression-dictionary">`](/de/docs/Web/HTML/Reference/Attributes/rel/compression-dictionary)
- {{HTTPHeader("Accept-encoding")}}
- {{HTTPHeader("Content-encoding")}}
- {{HTTPHeader("Available-Dictionary")}}
- {{HTTPHeader("Dictionary-ID")}}
- {{HTTPHeader("Use-As-Dictionary")}}
- [RFC 9842: Compression Dictionary Transport](https://httpwg.org/specs/rfc9842.html)
