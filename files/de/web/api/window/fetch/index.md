---
title: "Window: Methode fetch()"
short-title: fetch()
slug: Web/API/Window/fetch
l10n:
  sourceCommit: 95a197a1ae461ae1413824c702c99812ed2e42a6
---

{{APIRef("Fetch API")}}

Die Methode **`fetch()`** der Schnittstelle [`Window`](/de/docs/Web/API/Window) beginnt, eine Ressource aus dem Netzwerk abzurufen, und gibt ein Promise zurück, das erfüllt wird, sobald die Antwort verfügbar ist.

Das Promise wird mit dem [`Response`](/de/docs/Web/API/Response)-Objekt erfüllt, das die Antwort auf Ihre Anfrage darstellt.

Ein `fetch()`-Promise wird nur zurückgewiesen, wenn die Anfrage fehlschlägt, beispielsweise aufgrund einer fehlerhaft formatierten Anfrage-URL oder eines Netzwerkfehlers.
Ein `fetch()`-Promise wird _nicht_ zurückgewiesen, wenn der Server mit HTTP-Statuscodes antwortet, die auf Fehler hinweisen (`404`, `504` usw.).
Stattdessen muss ein `then()`-Handler die Eigenschaften [`Response.ok`](/de/docs/Web/API/Response/ok) und/oder [`Response.status`](/de/docs/Web/API/Response/status) prüfen.

Die Methode `fetch()` wird durch die Direktive `connect-src` der [Content Security Policy](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy) gesteuert, nicht durch die Direktive der Ressourcen, die sie abruft.

> [!NOTE]
> Die Parameter der Methode `fetch()` sind mit denen des Konstruktors [`Request()`](/de/docs/Web/API/Request/Request) identisch.

## Syntax

```js-nolint
fetch(resource)
fetch(resource, options)
```

### Parameter

- `resource`
  - : Definiert die Ressource, die Sie abrufen möchten. Dies kann Folgendes sein:
    - Ein String oder ein anderes Objekt mit einem {{Glossary("stringifier", "Stringifier")}} – einschließlich eines [`URL`](/de/docs/Web/API/URL)-Objekts –, das die URL der abzurufenden Ressource bereitstellt. Die URL kann relativ zur Basis-URL sein. Im Window-Kontext ist dies die [`baseURI`](/de/docs/Web/API/Node/baseURI) des Dokuments, im Worker-Kontext [`WorkerGlobalScope.location`](/de/docs/Web/API/WorkerGlobalScope/location).
    - Ein [`Request`](/de/docs/Web/API/Request)-Objekt.

- `options` {{optional_inline}}
  - : Ein [`RequestInit`](/de/docs/Web/API/RequestInit)-Objekt mit benutzerdefinierten Einstellungen, die Sie auf die Anfrage anwenden möchten.

### Rückgabewert

Ein {{jsxref("Promise")}}, das mit einem [`Response`](/de/docs/Web/API/Response)-Objekt erfüllt wird.

### Ausnahmen

- `AbortError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Anfrage wurde durch einen Aufruf der Methode [`abort()`](/de/docs/Web/API/AbortController/abort) eines [`AbortController`](/de/docs/Web/API/AbortController) abgebrochen.
- `NotAllowedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Verwendung der Operationen der [Private State Token API](/de/docs/Web/API/Private_State_Token_API) wird durch eine {{httpheader('Permissions-Policy/private-state-token-issuance','private-state-token-issuance')}}- oder {{httpheader('Permissions-Policy/private-state-token-redemption','private-state-token-redemption')}}-[Permissions Policy](/de/docs/Web/HTTP/Guides/Permissions_Policy) ausdrücklich untersagt, und die Option `privateToken` ist angegeben, einschließlich eines unzulässigen Typs für `privateToken.operation`.
- `TimeoutError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Anfrage wurde abgebrochen, weil die Zeitüberschreitung eines mit [`AbortSignal.timeout()`](/de/docs/Web/API/AbortSignal/timeout_static) erzeugten Signals eingetreten ist.
- {{jsxref("TypeError")}}
  - : Kann aus folgenden Gründen auftreten:
    - Die angeforderte URL ist ungültig.
    - Die angeforderte URL enthält Anmeldedaten (Benutzername und Passwort).
    - Das als Wert von `options` übergebene [`RequestInit`](/de/docs/Web/API/RequestInit)-Objekt enthält Eigenschaften mit ungültigen Werten.
    - Die Anfrage wird blockiert, beispielsweise durch eine [Content Security Policy](/de/docs/Web/HTTP/Guides/CSP) oder weil es sich um [gemischte Inhalte](/de/docs/Web/Security/Defenses/Mixed_content) handelt.
    - Es liegt ein Netzwerkfehler vor (beispielsweise weil das Gerät keine Netzwerkverbindung hat).
    - Die Methode ist `GET` oder `HEAD`, und die Anfrage hat einen Body (entweder ist die Option `body` auf einen anderen Wert als `null` gesetzt, oder `resource` ist ein `Request` mit einem `body`).
    - Die Option `body` ist ein [`ReadableStream`](/de/docs/Web/API/ReadableStream), und mindestens eine der folgenden Bedingungen trifft zu:
      - Die Option `duplex` ist nicht gesetzt.
      - Die Option `mode` ist `no-cors`.
      - Die Option `keepalive` ist `true`.
      - Der Stream ist [gesperrt oder bereits verwendet](/de/docs/Web/API/Fetch_API/Using_Fetch#locked_and_disturbed_streams).
      - Die Verbindung zum Server verwendet HTTP/1.x.
      - Der Server antwortet mit einer anderen Weiterleitung als {{httpstatus("303")}}, und die Option [`redirect`](/de/docs/Web/API/RequestInit#redirect) ist `follow` (der Standardwert).
      - Der Stream erzeugt einen Chunk, der kein {{jsxref("Uint8Array")}} ist.
      - Während die Anfrage gesendet wird, tritt im Stream ein Fehler auf.
    - Die Option `privateToken` ist mit dem Typ `send-redemption-record` für `privateToken.operation` angegeben, und das Array `privateToken.issuers` ist leer oder nicht gesetzt, oder mindestens eine der angegebenen `issuers` ist keine vertrauenswürdige HTTPS-URL.

## Beispiele

In unserem [Beispiel für eine Fetch-Anfrage](https://github.com/mdn/dom-examples/tree/main/fetch/fetch-request) (siehe [Live-Beispiel der Fetch-Anfrage](https://mdn.github.io/dom-examples/fetch/fetch-request/)) erstellen wir mit dem entsprechenden Konstruktor ein neues [`Request`](/de/docs/Web/API/Request)-Objekt und rufen die Ressource anschließend mit `fetch()` ab. Da wir ein Bild abrufen, wenden wir [`Response.blob()`](/de/docs/Web/API/Response/blob) auf die Antwort an, damit es den richtigen MIME-Typ erhält und korrekt verarbeitet wird. Anschließend erstellen wir daraus eine Objekt-URL und zeigen das Bild in einem {{htmlelement("img")}}-Element an.

```js
const myImage = document.querySelector("img");

const myRequest = new Request("flowers.jpg");

window
  .fetch(myRequest)
  .then((response) => {
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }

    return response.blob();
  })
  .then((response) => {
    myImage.src = URL.createObjectURL(response);
  });
```

In unserem [Beispiel für eine Fetch-Anfrage mit init](https://github.com/mdn/dom-examples/tree/main/fetch/fetch-request-with-init) (siehe [Live-Beispiel der Fetch-Anfrage mit init](https://mdn.github.io/dom-examples/fetch/fetch-request-with-init/)) machen wir dasselbe, übergeben beim Aufruf von `fetch()` jedoch zusätzlich ein _options_-Objekt.
In diesem Fall können wir einen Wert für {{HTTPHeader("Cache-Control")}} festlegen, um anzugeben, welche Arten zwischengespeicherter Antworten wir akzeptieren:

```js
const myImage = document.querySelector("img");
const reqHeaders = new Headers();

// A cached response is okay unless it's more than a week old
reqHeaders.set("Cache-Control", "max-age=604800");

const options = {
  headers: reqHeaders,
};

// Pass init as an "options" object with our headers.
const req = new Request("flowers.jpg", options);

fetch(req).then((response) => {
  // …
});
```

Sie können das `init`-Objekt auch an den `Request`-Konstruktor übergeben, um dasselbe Ergebnis zu erzielen:

```js
const req = new Request("flowers.jpg", options);
```

Sie können in `init` auch ein Objektliteral als `headers` verwenden:

```js
const options = {
  headers: {
    "Cache-Control": "max-age=60480",
  },
};

const req = new Request("flowers.jpg", options);
```

Der Artikel [Fetch verwenden](/de/docs/Web/API/Fetch_API/Using_Fetch) enthält weitere Beispiele für die Verwendung von `fetch()`.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`WorkerGlobalScope.fetch()`](/de/docs/Web/API/WorkerGlobalScope/fetch)
- [Fetch API](/de/docs/Web/API/Fetch_API)
- [ServiceWorker API](/de/docs/Web/API/Service_Worker_API)
- [HTTP-Zugriffskontrolle (CORS)](/de/docs/Web/HTTP/Guides/CORS)
- [HTTP](/de/docs/Web/HTTP)
