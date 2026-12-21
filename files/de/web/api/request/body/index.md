---
title: "Request: Eigenschaft body"
short-title: body
slug: Web/API/Request/body
l10n:
  sourceCommit: 95a197a1ae461ae1413824c702c99812ed2e42a6
---

{{APIRef("Fetch API")}}{{AvailableInWorkers}}

Die schreibgeschützte Eigenschaft **`body`** der Schnittstelle [`Request`](/de/docs/Web/API/Request) gibt einen [`ReadableStream`](/de/docs/Web/API/ReadableStream) zurück, der den Body der Anfrage enthält, oder `null`, wenn die Anfrage keinen Body hat.

## Wert

Ein [`ReadableStream`](/de/docs/Web/API/ReadableStream) oder [`null`](/de/docs/Web/JavaScript/Reference/Operators/null), wenn die Anfrage keinen Body hat.

## Beschreibung

Der Body wird über die Option [`body`](/de/docs/Web/API/RequestInit#body) des Konstruktors [`Request()`](/de/docs/Web/API/Request/Request) oder der Methode [`fetch()`](/de/docs/Web/API/Window/fetch) festgelegt. Sie können ihn in einem von mehreren Typen angeben, beispielsweise als String, als [`Blob`](/de/docs/Web/API/Blob) oder als [`FormData`](/de/docs/Web/API/FormData)-Objekt. Diese Eigenschaft gibt ihn jedoch immer als Bytestream zurück. Wenn Sie den Body als `ReadableStream` angeben, gibt die Eigenschaft denselben Stream zurück.

Eine Anfrage mit der Methode `GET` oder `HEAD` kann keinen Body haben. Daher ist diese Eigenschaft bei solchen Anfragen immer `null`.

Sobald Sie aus dem Stream lesen, ist der Body verbraucht: [`Request.bodyUsed`](/de/docs/Web/API/Request/bodyUsed) wird zu `true`, und die Anfrage kann nicht mehr mit `fetch()` gesendet werden.

## Beispiele

### Den Body einer Anfrage abrufen

In diesem Beispiel wird der Body als String angegeben, und `body` gibt einen Stream zurück, der die Bytes des Strings enthält.

```js
const request = new Request("/myEndpoint", {
  method: "POST",
  body: "Hello world",
});

request.body; // ReadableStream
```

### Einen gestreamten Body abrufen

In diesem Beispiel wird der Body als `ReadableStream` angegeben. Daher gibt `body` denselben Stream zurück.

```js
const stream = new ReadableStream({
  start(controller) {
    controller.enqueue(new TextEncoder().encode("Hello world"));
    controller.close();
  },
});

const request = new Request("/upload", {
  method: "POST",
  body: stream,
  duplex: "half",
});

console.log(request.body === stream); // true
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Request.bodyUsed`](/de/docs/Web/API/Request/bodyUsed)
- [`Request.duplex`](/de/docs/Web/API/Request/duplex)
- [Den Request-Body streamen](/de/docs/Web/API/Fetch_API/Using_Fetch#streaming_the_request_body)
