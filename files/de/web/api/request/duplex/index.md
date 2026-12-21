---
title: "Request: duplex-Eigenschaft"
short-title: duplex
slug: Web/API/Request/duplex
l10n:
  sourceCommit: 95a197a1ae461ae1413824c702c99812ed2e42a6
---

{{APIRef("Fetch API")}}{{AvailableInWorkers}}

Die schreibgeschützte Eigenschaft **`duplex`** der Schnittstelle [`Request`](/de/docs/Web/API/Request) gibt den Duplexmodus der Anfrage zurück.

Die Spezifikation erlaubt nur Halbduplex-Anfragen. Das bedeutet, dass der Browser die gesamte Anfrage senden muss, bevor er die Antwort verarbeitet.

## Wert

Ein String mit dem folgenden möglichen Wert:

- `"half"`
  - : Der Browser muss die gesamte Anfrage senden, bevor er die Antwort verarbeitet.

## Beispiele

### Den Duplexmodus einer Anfrage prüfen

```js
const stream = new ReadableStream({/* ... */});
const request = new Request("/upload", {
  method: "POST",
  body: stream,
  duplex: "half", // Required for streaming requests
});

console.log(request.duplex); // "half"
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Fetch API](/de/docs/Web/API/Fetch_API)
- [`Request()`-Konstruktor](/de/docs/Web/API/Request/Request)
- [`RequestInit.duplex`](/de/docs/Web/API/RequestInit#duplex) in den Anfrageoptionen
- [Streaming des Anfragekörpers](/de/docs/Web/API/Fetch_API/Using_Fetch#streaming_the_request_body)
