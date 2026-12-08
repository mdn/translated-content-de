---
title: Dictionary-ID header
short-title: Dictionary-ID
slug: Web/HTTP/Reference/Headers/Dictionary-ID
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

Der HTTP-Anfrage-Header **`Dictionary-ID`** verweist auf ein Wörterbuch, das bei {{Glossary("Compression_Dictionary_Transport", "Compression Dictionary Transport")}} verwendet werden kann, um die Antwort des Servers zu komprimieren.

Ein Server kann mit dem Header {{httpheader("Use-As-Dictionary")}} in seiner Antwort angeben, dass eine Ressource als Wörterbuch verwendet werden kann. Der Server kann im Header `Use-As-Dictionary` eine `id`-Direktive angeben und dem Wörterbuch damit eine ID zuweisen. Wenn der Browser anschließend eine Ressource anfordert, die mithilfe dieses Wörterbuchs komprimiert werden kann, muss die Anfrage den Header `Dictionary-ID` enthalten. Dessen Wert muss mit der in `Use-As-Dictionary` angegebenen ID übereinstimmen.

So kann der Server ein Wörterbuch über einen beliebigen Schlüssel identifizieren und finden, statt den {{Glossary("hash_function", "Wörterbuch-Hash")}} als Schlüssel verwenden zu müssen. Bei letzterem Ansatz müsste der Server jede Antwort mit dem Header `Use-As-Dictionary` hashen, da die Ressource möglicherweise später als Wörterbuch verwendet wird.

Auch wenn der Server das Wörterbuch anhand seiner `Dictionary-ID` identifizieren und finden kann, muss er weiterhin den Hash aus dem Header `Available-Dictionary` prüfen, um sicherzustellen, dass es sich um das richtige Wörterbuch handelt.

Weitere Informationen finden Sie im [Leitfaden zu Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport).

## Syntax

```http
Dictionary-ID: "<string-identifier>"
```

## Direktiven

- `<string-identifier>`
  - : Eine Zeichenfolge, die die vom Server zugewiesene ID des Wörterbuchs darstellt.

## Beispiele

Angenommen, der Server hat einen Header `Use-As-Dictionary` mit der Direktive `id="dictionary-12345"` gesendet:

```http
Use-As-Dictionary: match="/js/app.*.js", id="dictionary-12345"
```

Wenn der Client eine passende Ressource anfordert, fügt er diesen `id`-Wert in den Header `Dictionary-ID` ein:

```http
Accept-Encoding: gzip, br, zstd, dcb, dcz
Available-Dictionary: :pZGm1Av0IEBKARczz7exkNYsZb8LzaMrV7J32a2fFG4=:
Dictionary-ID: "dictionary-12345"
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Leitfaden zu Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport)
- {{HTTPHeader("Available-Dictionary")}}
- {{HTTPHeader("Use-As-Dictionary")}}
