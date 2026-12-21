---
title: "Request: Request()-Konstruktor"
short-title: Request()
slug: Web/API/Request/Request
l10n:
  sourceCommit: 95a197a1ae461ae1413824c702c99812ed2e42a6
---

{{APIRef("Fetch API")}}{{AvailableInWorkers}}

Der **`Request()`**-Konstruktor erstellt ein neues [`Request`](/de/docs/Web/API/Request)-Objekt.

## Syntax

```js-nolint
new Request(input)
new Request(input, options)
```

### Parameter

- `input`
  - : Gibt die Ressource an, die Sie abrufen möchten. Dies kann Folgendes sein:
    - Ein String mit der URL der Ressource, die Sie abrufen möchten. Die URL kann relativ zur Basis-URL sein. Im Fensterkontext ist dies die [`baseURI`](/de/docs/Web/API/Node/baseURI) des Dokuments, im Worker-Kontext [`WorkerGlobalScope.location`](/de/docs/Web/API/WorkerGlobalScope/location).
    - Ein [`Request`](/de/docs/Web/API/Request)-Objekt, von dem damit eine Kopie erstellt wird. Beachten Sie die folgenden Verhaltensänderungen, die die Sicherheit wahren und zugleich die Wahrscheinlichkeit verringern, dass der Konstruktor Ausnahmen auslöst:
      - Wenn dieses Objekt von einer anderen Origin stammt als der Konstruktoraufruf, wird [`Request.referrer`](/de/docs/Web/API/Request/referrer) entfernt.
      - Wenn [`Request.mode`](/de/docs/Web/API/Request/mode) dieses Objekts den Wert `navigate` hat, wird der `mode`-Wert in `same-origin` umgewandelt.

- `options` {{optional_inline}}
  - : Ein [`RequestInit`](/de/docs/Web/API/RequestInit)-Objekt mit benutzerdefinierten Einstellungen, die Sie auf die Anfrage anwenden möchten.

    Wenn Sie aus einem vorhandenen `Request` einen neuen `Request` erstellen, ersetzen alle Optionen, die Sie im _options_-Argument für die neue Anfrage festlegen, die entsprechenden Optionen des ursprünglichen `Request`. Zum Beispiel:

    ```js
    const oldRequest = new Request(
      "https://github.com/mdn/content/issues/12959",
      { headers: { From: "webmaster@example.org" } },
    );
    oldRequest.headers.get("From"); // "webmaster@example.org"
    const newRequest = new Request(oldRequest, {
      headers: { From: "developer@example.org" },
    });
    newRequest.headers.get("From"); // "developer@example.org"
    ```

### Ausnahmen

- `NotAllowedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn die Verwendung von Operationen der [Private State Token API](/de/docs/Web/API/Private_State_Token_API) durch eine {{httpheader('Permissions-Policy/private-state-token-issuance','private-state-token-issuance')}}- oder {{httpheader('Permissions-Policy/private-state-token-redemption','private-state-token-redemption')}}-[Permissions Policy](/de/docs/Web/HTTP/Guides/Permissions_Policy) ausdrücklich untersagt ist und die Option `privateToken` angegeben wird, auch mit einem unzulässigen Typ für `privateToken.operation`.
- {{jsxref("TypeError")}}
  - : Wird ausgelöst, wenn:
    - die URL Zugangsdaten enthält, beispielsweise `http://user:password@example.com`, oder nicht geparst werden kann;
    - die Methode `GET` oder `HEAD` ist und die Anfrage einen Body hat (entweder ist die Option `body` auf einen anderen Wert als `null` gesetzt oder `input` ist ein `Request` mit einem `body`);
    - die Option `body` ein [`ReadableStream`](/de/docs/Web/API/ReadableStream) ist und mindestens eine der folgenden Bedingungen zutrifft:
      - Die Option `duplex` ist nicht gesetzt.
      - Die Option `mode` hat den Wert `no-cors`.
      - Die Option `keepalive` hat den Wert `true`.
      - Der Stream ist [gesperrt oder wurde bereits gelesen](/de/docs/Web/API/Fetch_API/Using_Fetch#locked_and_disturbed_streams).
    - die Option `privateToken` angegeben ist, auch mit dem Typ `send-redemption-record` für `privateToken.operation`, und das Array `privateToken.issuers` leer oder nicht gesetzt ist oder mindestens eine der angegebenen `issuers`-URLs keine vertrauenswürdige HTTPS-URL ist.

## Beispiele

In unserem [Fetch-Request-Beispiel](https://github.com/mdn/dom-examples/tree/main/fetch/fetch-request) (siehe [Fetch Request live](https://mdn.github.io/dom-examples/fetch/fetch-request/)) erstellen wir mit dem Konstruktor ein neues `Request`-Objekt und rufen es anschließend mit [`fetch()`](/de/docs/Web/API/Window/fetch) ab.
Da wir ein Bild abrufen, rufen wir [`Response.blob`](/de/docs/Web/API/Response/blob) für die Antwort auf, damit sie den richtigen MIME-Typ erhält und korrekt verarbeitet wird. Anschließend erstellen wir daraus eine Objekt-URL und zeigen das Bild in einem {{htmlelement("img")}}-Element an.

```js
const myImage = document.querySelector("img");
const myRequest = new Request("flowers.jpg");

fetch(myRequest)
  .then((response) => response.blob())
  .then((response) => {
    const objectURL = URL.createObjectURL(response);
    myImage.src = objectURL;
  });
```

In unserem [Fetch-Request-Beispiel mit init](https://github.com/mdn/dom-examples/tree/main/fetch/fetch-request-with-init) (siehe [Fetch Request init live](https://mdn.github.io/dom-examples/fetch/fetch-request-with-init/)) gehen wir genauso vor, übergeben beim Aufruf von `fetch()` jedoch zusätzlich ein _options_-Objekt.
In diesem Fall können wir einen Wert für {{httpheader("Cache-Control")}} festlegen, um anzugeben, welche Arten zwischengespeicherter Antworten wir akzeptieren:

```js
const myImage = document.querySelector("img");
const reqHeaders = new Headers();

// A cached response is okay unless it's more than a week old.
reqHeaders.set("Cache-Control", "max-age=604800");

const options = {
  headers: reqHeaders,
};

// pass init as an "options" object with our headers
const req = new Request("flowers.jpg", options);

fetch(req).then((response) => {
  // …
});
```

Sie können `options` auch direkt an den `fetch`-Aufruf übergeben, um denselben Effekt zu erzielen, zum Beispiel:

```js
fetch(req, options).then((response) => {
  // …
});
```

Sie können für `headers` in `options` auch ein Objektliteral verwenden.

```js
const options = {
  headers: {
    "Cache-Control": "max-age=60480",
  },
};

const req = new Request("flowers.jpg", options);
```

Sie können dem `Request()`-Konstruktor auch ein [`Request`](/de/docs/Web/API/Request)-Objekt übergeben, um eine Kopie davon zu erstellen. (Dies ähnelt einem Aufruf der Methode [`clone()`](/de/docs/Web/API/Request/clone).)

```js
const copy = new Request(req);
```

> [!NOTE]
> Diese letzte Verwendung ist wahrscheinlich nur in [ServiceWorkern](/de/docs/Web/API/Service_Worker_API) nützlich.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [ServiceWorker API](/de/docs/Web/API/Service_Worker_API)
- [HTTP-Zugriffskontrolle (CORS)](/de/docs/Web/HTTP/Guides/CORS)
- [HTTP](/de/docs/Web/HTTP)
