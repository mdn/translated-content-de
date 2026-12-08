---
title: Available-Dictionary header
short-title: Available-Dictionary
slug: Web/HTTP/Reference/Headers/Available-Dictionary
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

Der HTTP-Request-Header **`Available-Dictionary`** ermöglicht es dem Browser, das am besten passende verfügbare Wörterbuch anzugeben, damit der Server {{Glossary("Compression_Dictionary_Transport", "Compression Dictionary Transport")}} für eine Ressourcenanfrage verwenden kann.

Clients können einen `Available-Dictionary`-Header senden, wenn sie die Kodierungen `dcb` oder `dcz` unterstützen. Der Header enthält einen von Doppelpunkten umschlossenen, Base64-kodierten SHA-256-{{Glossary("Hash_function", "Hash")}} des Wörterbuchinhalts.

Weitere Informationen finden Sie im [Leitfaden zu Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport).

## Syntax

```http
Available-Dictionary: :<base64-hash>:
```

## Direktiven

- `<base64-hash>`
  - : Ein Base64-kodierter SHA-256-{{Glossary("Hash_function", "Hash")}} des Wörterbuchinhalts.

## Beispiele

```http
Accept-Encoding: gzip, br, zstd, dcb, dcz
Available-Dictionary: :pZGm1Av0IEBKARczz7exkNYsZb8LzaMrV7J32a2fFG4=:
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Leitfaden zu Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport)
- {{HTTPHeader("Use-As-Dictionary")}}
- {{HTTPHeader("Dictionary-ID")}}
