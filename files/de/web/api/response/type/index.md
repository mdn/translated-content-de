---
title: "Response: type-Eigenschaft"
short-title: type
slug: Web/API/Response/type
l10n:
  sourceCommit: b4fdf41c726885be341a4ad7bbabff992b0a29bd
---

{{APIRef("Fetch API")}}{{AvailableInWorkers}}

Die schreibgeschützte Eigenschaft **`type`** der Schnittstelle [`Response`](/de/docs/Web/API/Response) enthält den Typ der Antwort. Der Typ bestimmt, ob Skripte auf den Antwortkörper und die Header zugreifen können.

## Wert

Ein String, der einen der folgenden Werte haben kann:

- `basic`
  - : Dies gilt in einem der folgenden Fälle:
    - Die Anfrage hat denselben Ursprung.
    - Das Schema der angefragten URL ist [`data:`](/de/docs/Web/URI/Reference/Schemes/data).
    - Der [`mode`](/de/docs/Web/API/Request/mode) der Anfrage ist `navigate` oder `websocket`.

    Bei diesem Typ sind alle Antwort-Header außer {{httpheader("Set-Cookie")}} zugänglich.

- `cors`
  - : Die Anfrage hatte einen anderen Ursprung und wurde erfolgreich mittels [CORS](/de/docs/Web/HTTP/Guides/CORS) verarbeitet. Bei diesem Typ sind nur {{Glossary("CORS-safelisted_response_header", "CORS-safelisted response headers")}} zugänglich.
- `default`
  - : Die Antwort wurde von einem Skript mit dem Konstruktor [`Response()`](/de/docs/Web/API/Response/Response), [`Response.json()`](/de/docs/Web/API/Response/json_static) oder [`Response.redirect()`](/de/docs/Web/API/Response/redirect_static) erstellt. Eine Antwort dieses Typs wird nicht von einem Aufruf von [`fetch()`](/de/docs/Web/API/Window/fetch) zurückgegeben.
- `error`
  - : Ein Netzwerkfehler ist aufgetreten. Die Eigenschaft [`status`](/de/docs/Web/API/Response/status) ist auf `0` gesetzt, [`body`](/de/docs/Web/API/Response/body) ist `null`, und die Header sind leer und unveränderlich.

    Dies ist der Typ der Antwort, die [`Response.error()`](/de/docs/Web/API/Response/error_static) zurückgibt. Eine Antwort dieses Typs wird nicht von einem Aufruf von [`fetch()`](/de/docs/Web/API/Window/fetch) zurückgegeben, da das Promise bei einem Netzwerkfehler abgelehnt wird.

- `opaque`
  - : Eine Antwort auf eine Anfrage mit einem anderen Ursprung, deren [`mode`](/de/docs/Web/API/Request/mode) auf `no-cors` gesetzt war. Die Eigenschaft [`status`](/de/docs/Web/API/Response/status) ist auf `0` gesetzt, [`body`](/de/docs/Web/API/Response/body) ist `null`, und die Header sind leer und unveränderlich.
- `opaqueredirect`
  - : Eine Antwort auf eine Anfrage, deren Option [`redirect`](/de/docs/Web/API/Request/redirect) auf `manual` gesetzt war und die vom Server umgeleitet wurde. Die Eigenschaft [`status`](/de/docs/Web/API/Response/status) ist auf `0` gesetzt, [`body`](/de/docs/Web/API/Response/body) ist `null`, und die Header sind leer und unveränderlich.

## Beispiele

### Eine `basic`-Antwort

Die folgende Anfrage mit demselben Ursprung gibt eine `basic`-Antwort zurück:

```js
const response = await fetch("flowers.jpg");

console.log(response.type); // "basic"
```

### Eine `cors`-Antwort

Wenn `https://example.org` nicht der Ursprung des Anfragenden ist und der Server mit den entsprechenden CORS-Headern antwortet, gibt diese Anfrage eine `cors`-Antwort zurück:

```js
const response = await fetch("https://example.org/flowers.jpg");

console.log(response.type); // "cors"
```

### Eine `opaque`-Antwort

Die folgende Anfrage wird mit der Option [`no-cors`](/de/docs/Web/API/Request/mode#no-cors) gestellt und gibt daher eine `opaque`-Antwort zurück:

```js
const response = await fetch("https://example.org/flowers.jpg", {
  mode: "no-cors",
});

console.log(response.type); // "opaque"
console.log(response.body); // null
console.log(response.status); // 0
```

### Eine `error`-Antwort

Der folgende Code verwendet [`Response.error()`](/de/docs/Web/API/Response/error_static), um eine `error`-Antwort zu erstellen:

```js
const response = Response.error();

console.log(response.type); // "error"
console.log(response.body); // null
console.log(response.status); // 0
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [ServiceWorker-API](/de/docs/Web/API/Service_Worker_API)
- [HTTP-Zugriffskontrolle (CORS)](/de/docs/Web/HTTP/Guides/CORS)
- [HTTP](/de/docs/Web/HTTP)
