---
title: HTML-Attributwert `rel="compression-dictionary"`
short-title: compression-dictionary
slug: Web/HTML/Reference/Attributes/rel/compression-dictionary
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

Das Schlüsselwort **`compression-dictionary`** für das Attribut [`rel`](/de/docs/Web/HTML/Reference/Elements/link#rel) des Elements {{HTMLElement("link")}} kennzeichnet einen Link, über den Browser ein {{Glossary("Compression_dictionary_transport", "Komprimierungswörterbuch")}} herunterladen können. Dieses Wörterbuch kann verwendet werden, um spätere Downloads von Ressourcen dieser Website zu komprimieren, sodass die heruntergeladenen Datenmengen kleiner sind als bei der Standardkomprimierung.

**Hinweis:** Wenn die Website einen {{HTTPHeader("Content-Security-Policy")}}-Header verwendet, muss die Direktive `connect-src` (oder `default-src`, falls `connect-src` nicht gesetzt ist) den Speicherort der Wörterbuchressource zulassen, damit die Anfrage nicht blockiert wird.

Weitere Informationen finden Sie im [Leitfaden zum Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Leitfaden zum Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport)
