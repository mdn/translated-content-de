---
title: 423 Locked
slug: Web/HTTP/Reference/Status/423
l10n:
  sourceCommit: fd83713d75ce357d3f75067180ab79f017bbc2f2
---

Der HTTP-Statuscode **`423 Locked`** für eine [Clientfehlerantwort](/de/docs/Web/HTTP/Reference/Status#client_error_responses) gibt an, dass eine Anfrage nicht erfolgreich war, weil die Ressource, auf die sie zugreifen würde, gesperrt ist.

Bei {{Glossary("WebDAV", "WebDAV")}}-Anfragen sollte der XML-Antworttext einen Vor- oder Nachbedingungscode enthalten, der den Sperrfehler erklärt, beispielsweise `lock-token-submitted`.
Andere Web-APIs verwenden den Statuscode ebenfalls, um anzugeben, dass eine Ressource gesperrt ist. Ihre Antworttexte können auch andere Formate wie JSON verwenden.

## Status

```http
423 Locked
```

## Beispiele

### WebDAV-Antwort mit 423 Locked

```http
HTTP/1.1 423 Locked
Content-Type: application/xml; charset="utf-8"
Content-Length: xxxx

<?xml version="1.0" encoding="utf-8" ?>
<D:error xmlns:D="DAV:">
  <D:lock-token-submitted>
    <D:href>/workspace/web-dav/</D:href>
  </D:lock-token-submitted>
</D:error>
```

## Spezifikationen

{{Specifications}}

## Siehe auch

- [HTTP-Antwortstatuscodes](/de/docs/Web/HTTP/Reference/Status)
