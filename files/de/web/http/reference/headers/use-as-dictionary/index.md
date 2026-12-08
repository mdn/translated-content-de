---
title: Use-As-Dictionary header
short-title: Use-As-Dictionary
slug: Web/HTTP/Reference/Headers/Use-As-Dictionary
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

Der HTTP-Response-Header **`Use-As-Dictionary`** legt die Kriterien fest, nach denen ein Wörterbuch für {{Glossary("Compression_Dictionary_Transport", "Compression Dictionary Transport")}} bei zukünftigen Anfragen verwendet werden darf.

Der Browser verwendet das Wörterbuch nur, solange die Antwort, die diesen Header enthält, [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist oder `stale-while-revalidate` noch erlaubt, diese Antwort als veraltet bereitzustellen. Eine mit `no-cache` oder `no-store` gesendete Antwort wird niemals als Wörterbuch verwendet. Eine mit `must-revalidate` gesendete Antwort wird nur verwendet, bis ihr `max-age` abgelaufen ist. Weitere Einzelheiten finden Sie unter [Aktualität von Wörterbüchern](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport#dictionary_freshness).

Weitere Informationen finden Sie im [Leitfaden zu Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport).

## Syntax

```http
Use-As-Dictionary: match="<url-pattern>"
Use-As-Dictionary: match-dest=("<destination1>" "<destination2>", …)
Use-As-Dictionary: id="<string-identifier>"
Use-As-Dictionary: type="raw"

// Multiple, in any order
Content-Encoding: match="<url-pattern>", match-dest=("<destination1>")
```

## Direktiven

- `match`
  - : Ein String-Wert mit einem [URL Pattern](/de/docs/Web/API/URL_Pattern_API): Nur Ressourcen, deren URLs diesem Muster entsprechen, dürfen diese Ressource als Wörterbuch verwenden. Capture-Gruppen für reguläre Ausdrücke sind nicht zulässig; [`URLPattern.hasRegExpGroups`](/de/docs/Web/API/URLPattern/hasRegExpGroups) muss daher `false` sein.
- `match-dest`
  - : Eine durch Leerzeichen getrennte Liste von Strings, wobei jeder String in Anführungszeichen steht und der gesamte Wert in Klammern eingeschlossen ist. Sie gibt die [Fetch-Anfrageziele](/de/docs/Web/API/Request/destination) an, denen Anfragen entsprechen müssen, um dieses Wörterbuch verwenden zu können.
- `id`
  - : Ein String-Wert, der eine Serverkennung für das Wörterbuch festlegt. Dieser ID-Wert wird dem Anfrage-Header {{HTTPHeader("Dictionary-ID")}} hinzugefügt, wenn der Browser eine Ressource anfordert, die dieses Wörterbuch verwenden kann.
- `type`
  - : Ein String-Wert, der das Dateiformat des bereitgestellten Wörterbuchs beschreibt. Derzeit wird nur `raw` unterstützt (dies ist auch der Standardwert); die Direktive dient daher vor allem der zukünftigen Kompatibilität.

## Beispiele

### Pfadpräfix

```http
Use-As-Dictionary: match="/product/*"
```

Dies bedeutet, dass das Wörterbuch nur für URLs verwendet werden darf, die mit `/product/` beginnen.

### Versionierte Verzeichnisse

```http
Use-As-Dictionary: match="/app/*/main.js"
```

Hier wird ein Platzhalter verwendet, um mehrere Versionen einer Datei abzugleichen.

### Anfrageziele

```http
Use-As-Dictionary: match="/product/*", match-dest=("document")
```

Hier stellt `match-dest` sicher, dass das Wörterbuch nur für `document`-Anfragen verwendet wird. Ressourcenanfragen wie `<script src="/product/js/app.js">` würden daher nicht übereinstimmen.

```http
Use-As-Dictionary: match="/product/*", match-dest=("document" "frame")
```

Damit könnte das Wörterbuch sowohl für Dokumente der obersten Ebene als auch für iframes verwendet werden.

### ID

```http
Use-As-Dictionary: match="/product/*", id="dictionary-12345"
```

Wenn `Use-As-Dictionary` wie in diesem Beispiel eine `id`-Direktive enthält, wird der `id`-Wert bei Anfragen nach Ressourcen, die dieses Wörterbuch verwenden können, in den Anfrage-Header {{HTTPHeader("Dictionary-ID")}} aufgenommen. Die Ressourcenanfrage enthält außerdem den von Doppelpunkten umschlossenen SHA-256-Hash des Wörterbuchs im Header {{HTTPHeader("Available-Dictionary")}}:

```http
Accept-Encoding: gzip, br, zstd, dcb, dcz
Available-Dictionary: :pZGm1Av0IEBKARczz7exkNYsZb8LzaMrV7J32a2fFG4=:
Dictionary-ID: "dictionary-12345"
```

Der Server muss weiterhin den Hash aus dem Header `Available-Dictionary` prüfen. `Dictionary-ID` liefert dem Server zusätzliche Informationen zur Identifizierung des Wörterbuchs, ersetzt aber nicht den Header `Available-Dictionary`.

### Typ

```http
Use-As-Dictionary: match="/product/*", type="raw"
```

Derzeit wird nur `raw` unterstützt (dies ist auch der Standardwert); die Direktive dient daher vor allem der zukünftigen Kompatibilität.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Leitfaden zu Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport)
- {{HTTPHeader("Available-Dictionary")}}
- {{HTTPHeader("Dictionary-ID")}}
