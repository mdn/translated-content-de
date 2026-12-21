---
title: Die Fetch API verwenden
slug: Web/API/Fetch_API/Using_Fetch
l10n:
  sourceCommit: 95a197a1ae461ae1413824c702c99812ed2e42a6
---

{{DefaultAPISidebar("Fetch API")}}

Die [Fetch API](/de/docs/Web/API/Fetch_API) bietet eine JavaScript-Schnittstelle zum Senden von HTTP-Anfragen und zum Verarbeiten der Antworten.

Fetch ist der moderne Ersatz für [`XMLHttpRequest`](/de/docs/Web/API/XMLHttpRequest): Anders als `XMLHttpRequest`, das Callbacks verwendet, basiert Fetch auf Promises und ist mit Funktionen des modernen Webs wie [Service Workers](/de/docs/Web/API/Service_Worker_API) und [Cross-Origin Resource Sharing (CORS)](/de/docs/Web/HTTP/Guides/CORS) integriert.

Mit der Fetch API senden Sie eine Anfrage, indem Sie [`fetch()`](/de/docs/Web/API/Window/fetch) aufrufen. Diese Funktion ist sowohl im [`window`](/de/docs/Web/API/Window)- als auch im [`worker`](/de/docs/Web/API/WorkerGlobalScope)-Kontext global verfügbar. Sie übergeben ihr ein [`Request`](/de/docs/Web/API/Request)-Objekt oder einen String mit der abzurufenden URL sowie optional ein Argument zur Konfiguration der Anfrage.

Die Funktion `fetch()` gibt eine {{jsxref("Promise")}} zurück, die mit einem [`Response`](/de/docs/Web/API/Response)-Objekt erfüllt wird, das die Antwort des Servers repräsentiert. Anschließend können Sie den Status der Anfrage prüfen und den Inhalt des Antwortkörpers in verschiedenen Formaten, darunter Text und JSON, extrahieren, indem Sie die entsprechende Methode der Antwort aufrufen.

Hier ist eine einfache Funktion, die mit `fetch()` JSON-Daten von einem Server abruft:

```js
async function getData() {
  const url = "https://example.org/products.json";
  try {
    const response = await fetch(url);
    if (!response.ok) {
      throw new Error(`Response status: ${response.status}`);
    }

    const result = await response.json();
    console.log(result);
  } catch (error) {
    console.error(error.message);
  }
}
```

Wir deklarieren einen String mit der URL und rufen dann `fetch()` auf, wobei wir die URL ohne weitere Optionen übergeben.

Die Funktion `fetch()` weist die Promise bei bestimmten Fehlern zurück, jedoch nicht, wenn der Server mit einem Fehlerstatus wie {{httpstatus("404")}} antwortet. Deshalb prüfen wir auch den Antwortstatus und lösen eine Ausnahme aus, wenn er nicht OK ist.

Andernfalls rufen wir den Inhalt des Antwortkörpers als {{Glossary("JSON", "JSON")}} ab, indem wir die Methode [`json()`](/de/docs/Web/API/Response/json) von `Response` aufrufen, und geben einen seiner Werte in der Konsole aus. Beachten Sie, dass `json()` ebenso wie `fetch()` selbst asynchron ist. Das gilt auch für alle anderen Methoden zum Zugriff auf den Inhalt des Antwortkörpers.

Im weiteren Verlauf dieser Seite betrachten wir die einzelnen Schritte dieses Vorgangs genauer.

## Eine Anfrage senden

Um eine Anfrage zu senden, rufen Sie `fetch()` auf und übergeben Folgendes:

1. Eine Definition der abzurufenden Ressource. Das kann Folgendes sein:
   - ein String mit der URL
   - ein Objekt, beispielsweise eine Instanz von [`URL`](/de/docs/Web/API/URL), mit einem {{Glossary("stringifier", "Stringifier")}}, der einen String mit der URL erzeugt
   - eine [`Request`](/de/docs/Web/API/Request)-Instanz
2. Optional ein Objekt mit Optionen zur Konfiguration der Anfrage.

In diesem Abschnitt betrachten wir einige der am häufigsten verwendeten Optionen. Eine vollständige Beschreibung aller verfügbaren Optionen finden Sie auf der Referenzseite zu [`fetch()`](/de/docs/Web/API/Window/fetch).

### Die Methode festlegen

Standardmäßig sendet `fetch()` eine {{httpmethod("GET")}}-Anfrage. Mit der Option `method` können Sie jedoch eine andere [Anfragemethode](/de/docs/Web/HTTP/Reference/Methods) verwenden:

```js
const response = await fetch("https://example.org/post", {
  method: "POST",
  // …
});
```

Wenn die Option `mode` auf `no-cors` gesetzt ist, muss `method` den Wert `GET`, `POST` oder `HEAD` haben.

### Einen Body festlegen

Der Body einer Anfrage ist ihre Nutzlast: die Daten, die der Client an den Server sendet. `GET`- und `HEAD`-Anfragen können keinen Body enthalten. Bei Anfragen, die Inhalte an den Server senden, etwa {{httpmethod("POST")}}- oder {{httpmethod("PUT")}}-Anfragen, ist er jedoch nützlich. Wenn Sie beispielsweise eine Datei auf den Server hochladen möchten, können Sie eine `POST`-Anfrage senden und die Datei als Body der Anfrage einfügen.

Um den Body einer Anfrage festzulegen, übergeben Sie ihn über die Option `body`:

```js
const response = await fetch("https://example.org/post", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ username: "example" }),
  // …
});
```

Sie können den Body als Instanz eines der folgenden Typen angeben:

- ein String
- {{jsxref("ArrayBuffer")}}
- {{jsxref("TypedArray")}}
- {{jsxref("DataView")}}
- [`Blob`](/de/docs/Web/API/Blob)
- [`File`](/de/docs/Web/API/File)
- [`URLSearchParams`](/de/docs/Web/API/URLSearchParams)
- [`FormData`](/de/docs/Web/API/FormData)
- [`ReadableStream`](/de/docs/Web/API/ReadableStream) (siehe [Den Body der Anfrage streamen](#den_body_der_anfrage_streamen))

Andere Objekte werden mithilfe ihrer Methode `toString()` in Strings umgewandelt.

Wenn Sie keinen {{httpheader("Content-Type")}}-Header festlegen, legt der Browser für einige Body-Typen selbst einen fest:

- ein String: `text/plain;charset=UTF-8`
- [`URLSearchParams`](/de/docs/Web/API/URLSearchParams): `application/x-www-form-urlencoded;charset=UTF-8`
- [`FormData`](/de/docs/Web/API/FormData): `multipart/form-data`, mit einem Boundary-String, der die einzelnen Teile voneinander trennt
- [`Blob`](/de/docs/Web/API/Blob) oder [`File`](/de/docs/Web/API/File): der Wert von [`type`](/de/docs/Web/API/Blob/type) des Objekts, falls vorhanden

Bei anderen Body-Typen, etwa einem `ArrayBuffer` oder einem `ReadableStream`, enthält die Anfrage keinen `Content-Type`-Header, sofern Sie ihn nicht [selbst festlegen](#header_festlegen). Sie sollten ihn auch festlegen, wenn der Standardwert Ihre Daten nicht korrekt beschreibt: Ein JSON-String wird beispielsweise als `text/plain` gesendet, sofern Sie den Header nicht auf `application/json` setzen.

Sie können beispielsweise ein [`URLSearchParams`](/de/docs/Web/API/URLSearchParams)-Objekt verwenden, um Formulardaten zu senden. Der Browser legt dann den `Content-Type`-Header für Sie fest:

```js
const response = await fetch("https://example.org/post", {
  method: "POST",
  // Automatically converted to "username=example&password=password"
  body: new URLSearchParams({ username: "example", password: "password" }),
  // …
});
```

Beachten Sie, dass der Body einer Anfrage ebenso wie der einer Antwort ein Stream ist. Beim Senden der Anfrage wird der Stream gelesen. Wenn eine Anfrage einen Body enthält, können Sie dieselbe Anfrage daher nicht zweimal senden:

```js example-bad
const request = new Request("https://example.org/post", {
  method: "POST",
  body: JSON.stringify({ username: "example" }),
});

const response1 = await fetch(request);
console.log(response1.status);

// Will throw: "Body has already been consumed."
const response2 = await fetch(request);
console.log(response2.status);
```

Stattdessen müssen Sie vor dem Senden [einen Klon der Anfrage erstellen](/de/docs/Web/API/Request/clone):

```js
const request1 = new Request("https://example.org/post", {
  method: "POST",
  body: JSON.stringify({ username: "example" }),
});

const request2 = request1.clone();

const response1 = await fetch(request1);
console.log(response1.status);

const response2 = await fetch(request2);
console.log(response2.status);
```

Weitere Informationen finden Sie unter [Gesperrte und bereits gelesene Streams](#gesperrte_und_bereits_gelesene_streams).

### Den Body der Anfrage streamen

Bei den meisten Body-Typen, beispielsweise einem String oder einem [`Blob`](/de/docs/Web/API/Blob), liegen sämtliche Daten bereits vor, bevor die Anfrage beginnt. Wenn Sie stattdessen einen [`ReadableStream`](/de/docs/Web/API/ReadableStream) als Body übergeben, kann Ihr Code die Daten während des Sendens der Anfrage Stück für Stück bereitstellen. So können Sie mit dem Senden beginnen, bevor alle Daten vorliegen, und müssen nicht den gesamten Body im Arbeitsspeicher halten.

Um den Body einer Anfrage zu streamen, müssen Sie die Option [`duplex`](/de/docs/Web/API/RequestInit#duplex) auf `"half"` setzen. Half-Duplex bedeutet, dass der Browser die gesamte Anfrage sendet, bevor er mit der Verarbeitung der Antwort beginnt. Wenn Sie `duplex` nicht festlegen, weist `fetch()` mit einem {{jsxref("TypeError")}} zurück.

Jeder vom Stream erzeugte Chunk muss ein {{jsxref("Uint8Array")}} sein. Erzeugt der Stream etwas anderes, beendet der Browser das Senden der Anfrage und `fetch()` weist mit einem `TypeError` zurück. Um Text zu senden, können Sie den Stream zunächst durch einen [`TextEncoderStream`](/de/docs/Web/API/TextEncoderStream) leiten, der Strings in `Uint8Array`-Chunks umwandelt.

Im folgenden Beispiel komprimiert die Funktion `uploadCompressed()` eine [`File`](/de/docs/Web/API/File) während des Hochladens. Die Methode [`stream()`](/de/docs/Web/API/Blob/stream) der Datei gibt einen Stream ihres Inhalts zurück, und [`ReadableStream.pipeThrough()`](/de/docs/Web/API/ReadableStream/pipeThrough) leitet diesen Stream durch einen [`CompressionStream`](/de/docs/Web/API/CompressionStream). Jeder Chunk wird komprimiert und gesendet, während der Rest der Datei noch gelesen wird. Die komprimierte Datei muss daher zu keinem Zeitpunkt vollständig im Arbeitsspeicher liegen.

```js
async function uploadCompressed(file) {
  const response = await fetch("https://example.org/upload", {
    method: "POST",
    headers: {
      "Content-Type": "application/gzip",
    },
    body: file.stream().pipeThrough(new CompressionStream("gzip")),
    duplex: "half",
  });
  if (!response.ok) {
    throw new Error(`Response status: ${response.status}`);
  }
}
```

Für gestreamte Anfrage-Bodys gelten einige Einschränkungen:

- Die Anfrage muss über {{Glossary("HTTP_2", "HTTP/2")}} oder {{Glossary("HTTP_3", "HTTP/3")}} gesendet werden. Wenn der Server nur HTTP/1.x unterstützt, weist `fetch()` mit einem `TypeError` zurück. Browser verwenden HTTP/2 und HTTP/3 nur für HTTPS-URLs; über unverschlüsseltes HTTP funktioniert Streaming daher nicht.
- Ein Stream kann nur einmal gelesen werden. Der Browser kann einen gestreamten Body deshalb nicht erneut senden. Wenn der Server mit einer Weiterleitung antwortet und die Option [`redirect`](/de/docs/Web/API/RequestInit#redirect) den Wert `follow` hat (die Standardeinstellung), weist `fetch()` daher mit einem `TypeError` zurück. Die einzige Ausnahme ist eine {{httpstatus("303", "303 See Other")}}-Weiterleitung: Ihr folgt der Browser mit einer `GET`-Anfrage ohne Body.
- Die Option [`mode`](/de/docs/Web/API/RequestInit#mode) darf nicht `no-cors` sein. Bei einer Cross-Origin-Anfrage mit einem gestreamten Body wird immer eine {{Glossary("preflight_request", "CORS-Preflight-Anfrage")}} gesendet. Der Server muss die Preflight-Anfrage daher akzeptieren, bevor der Browser den Body sendet.
- Die Option [`keepalive`](/de/docs/Web/API/RequestInit#keepalive) darf nicht `true` sein.

### Header festlegen

Anfrage-Header liefern dem Server Informationen über die Anfrage. Bei einer `POST`-Anfrage teilt der {{httpheader("Content-Type")}}-Header dem Server beispielsweise das Format des Anfrage-Bodys mit.

Um Anfrage-Header festzulegen, weisen Sie sie der Option `headers` zu.

Sie können hier ein Objektliteral mit Eigenschaften der Form `header-name: header-value` übergeben:

```js
const response = await fetch("https://example.org/post", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ username: "example" }),
  // …
});
```

Alternativ können Sie ein [`Headers`](/de/docs/Web/API/Headers)-Objekt erstellen, ihm mithilfe von [`Headers.append()`](/de/docs/Web/API/Headers/append) Header hinzufügen und anschließend das `Headers`-Objekt der Option `headers` zuweisen:

```js
const myHeaders = new Headers();
myHeaders.append("Content-Type", "application/json");

const response = await fetch("https://example.org/post", {
  method: "POST",
  headers: myHeaders,
  body: JSON.stringify({ username: "example" }),
  // …
});
```

Im Vergleich zu einfachen Objekten bietet das `Headers`-Objekt eine zusätzliche Bereinigung der Eingaben. Beispielsweise wandelt es Header-Namen in Kleinbuchstaben um, entfernt Leerzeichen am Anfang und Ende von Header-Werten und verhindert das Setzen bestimmter Header. Viele Header werden vom Browser automatisch gesetzt und können nicht durch ein Skript festgelegt werden. Diese heißen {{Glossary("Forbidden_request_header", "verbotene Anfrage-Header")}}. Wenn die Option [`mode`](/de/docs/Web/API/Request/mode) auf `no-cors` gesetzt ist, ist die Menge zulässiger Header zusätzlich eingeschränkt.

### Daten in einer GET-Anfrage senden

`GET`-Anfragen haben keinen Body. Sie können dennoch Daten an den Server senden, indem Sie sie als Query-String an die URL anhängen. Das ist eine gängige Methode, um Formulardaten an den Server zu senden. Dazu können Sie die Daten mit [`URLSearchParams`](/de/docs/Web/API/URLSearchParams) kodieren und anschließend an die URL anhängen:

```js
const params = new URLSearchParams();
params.append("username", "example");

// GET request sent to https://example.org/login?username=example
const response = await fetch(`https://example.org/login?${params}`);
```

### Cross-Origin-Anfragen senden

Ob eine Cross-Origin-Anfrage gesendet werden kann, hängt vom Wert der Option [`RequestInit.mode`](/de/docs/Web/API/RequestInit#mode) ab. Sie kann einen von drei Werten annehmen: `cors`, `same-origin` oder `no-cors`.

- Bei Fetch-Anfragen ist der Standardwert von `mode` `cors`. Das bedeutet, dass eine Cross-Origin-Anfrage den Mechanismus [Cross-Origin Resource Sharing (CORS)](/de/docs/Web/HTTP/Guides/CORS) verwendet. Dabei gilt:
  - Wenn es sich um eine [einfache Anfrage](/de/docs/Web/HTTP/Guides/CORS#simple_requests) handelt, wird sie immer gesendet. Der Server muss jedoch mit dem richtigen {{httpheader("Access-Control-Allow-Origin")}}-Header antworten, andernfalls stellt der Browser die Antwort dem aufrufenden Code nicht zur Verfügung.
  - Wenn es sich nicht um eine einfache Anfrage handelt, sendet der Browser eine [Preflight-Anfrage](/de/docs/Web/HTTP/Guides/CORS#preflighted_requests), um zu prüfen, ob der Server CORS unterstützt und die Anfrage zulässt. Die eigentliche Anfrage wird nur gesendet, wenn der Server auf die Preflight-Anfrage mit den entsprechenden CORS-Headern antwortet.

- Wenn `mode` auf `same-origin` gesetzt ist, sind Cross-Origin-Anfragen vollständig ausgeschlossen.

- Wenn `mode` auf `no-cors` gesetzt ist, wird CORS für Cross-Origin-Anfragen deaktiviert. Dadurch sind die Header, die gesetzt werden dürfen, sowie die Methoden auf GET, HEAD und POST beschränkt. Die Antwort ist _opak_: Ihre Header und ihr Body sind für JavaScript nicht zugänglich. In den meisten Fällen sollte eine Website `no-cors` nicht verwenden. Es wird hauptsächlich für bestimmte Anwendungsfälle mit Service Workers benötigt.

Weitere Informationen finden Sie in der Referenzdokumentation zu [`RequestInit.mode`](/de/docs/Web/API/RequestInit#mode).

### Anmeldedaten einbeziehen

Im Kontext der Fetch API sind Anmeldedaten zusätzliche Daten, die mit der Anfrage gesendet werden und die der Server zur Authentifizierung des Benutzers verwenden kann. Folgendes gilt als Anmeldedaten:

- HTTP-Cookies
- {{Glossary("TLS", "TLS")}}-Clientzertifikate
- Die Header {{httpheader("Authorization")}} und {{httpheader("Proxy-Authorization")}}.

Standardmäßig werden Anmeldedaten nur bei Same-Origin-Anfragen einbezogen. Um dieses Verhalten anzupassen und außerdem zu steuern, ob der Browser **`Set-Cookie`**-Antwort-Header berücksichtigt, setzen Sie die Option [`credentials`](/de/docs/Web/API/RequestInit#credentials). Sie kann einen der folgenden drei Werte annehmen:

- `omit`: Anmeldedaten weder in der Anfrage senden noch in der Antwort berücksichtigen.
- `same-origin` (Standardeinstellung): Anmeldedaten nur bei Same-Origin-Anfragen senden und berücksichtigen.
- `include`: Anmeldedaten immer einbeziehen, auch bei Cross-Origin-Anfragen.

Beachten Sie, dass ein Cookie nicht websiteübergreifend gesendet wird, wenn sein Attribut [`SameSite`](/de/docs/Web/HTTP/Reference/Headers/Set-Cookie#samesitesamesite-value) auf `Strict` oder `Lax` gesetzt ist – selbst wenn `credentials` den Wert `include` hat.

Das Einbeziehen von Anmeldedaten in Cross-Origin-Anfragen kann eine Website anfällig für {{Glossary("CSRF", "CSRF")}}-Angriffe machen. Deshalb muss der Server ihre Einbeziehung zusätzlich durch den Header {{httpheader("Access-Control-Allow-Credentials")}} in seiner Antwort erlauben, selbst wenn `credentials` auf `include` gesetzt ist. Außerdem muss der Server in diesem Fall im Antwort-Header {{httpheader("Access-Control-Allow-Origin")}} den Origin des Clients ausdrücklich angeben (`*` ist also nicht zulässig).

Wenn `credentials` auf `include` gesetzt ist und es sich um eine Cross-Origin-Anfrage handelt, bedeutet das:

- Bei einer [einfachen Anfrage](/de/docs/Web/HTTP/Guides/CORS#simple_requests) wird die Anfrage mit Anmeldedaten gesendet. Der Server muss jedoch die Antwort-Header {{httpheader("Access-Control-Allow-Credentials")}} und {{httpheader("Access-Control-Allow-Origin")}} setzen. Andernfalls meldet der Browser dem aufrufenden Code einen Netzwerkfehler. Setzt der Server die richtigen Header, wird die Antwort einschließlich der Anmeldedaten an den aufrufenden Code übermittelt.

- Wenn es sich nicht um eine einfache Anfrage handelt, sendet der Browser eine [Preflight-Anfrage](/de/docs/Web/HTTP/Guides/CORS#preflighted_requests) ohne Anmeldedaten. Der Server muss die Antwort-Header {{httpheader("Access-Control-Allow-Credentials")}} und {{httpheader("Access-Control-Allow-Origin")}} setzen. Andernfalls meldet der Browser dem aufrufenden Code einen Netzwerkfehler. Setzt der Server die richtigen Header, sendet der Browser anschließend die eigentliche Anfrage einschließlich der Anmeldedaten und übermittelt die eigentliche Antwort einschließlich der Anmeldedaten an den aufrufenden Code.

### Ein `Request`-Objekt erstellen

Der Konstruktor [`Request()`](/de/docs/Web/API/Request/Request) akzeptiert dieselben Argumente wie `fetch()` selbst. Statt Optionen an `fetch()` zu übergeben, können Sie sie daher an den Konstruktor `Request()` übergeben und anschließend das erstellte Objekt an `fetch()` übergeben.

Beispielsweise können wir eine POST-Anfrage senden, indem wir Optionen wie folgt an `fetch()` übergeben:

```js
const myHeaders = new Headers();
myHeaders.append("Content-Type", "application/json");

const response = await fetch("https://example.org/post", {
  method: "POST",
  body: JSON.stringify({ username: "example" }),
  headers: myHeaders,
});
```

Wir könnten den Code aber auch so umschreiben, dass dieselben Argumente an den Konstruktor `Request()` übergeben werden:

```js
const myHeaders = new Headers();
myHeaders.append("Content-Type", "application/json");

const myRequest = new Request("https://example.org/post", {
  method: "POST",
  body: JSON.stringify({ username: "example" }),
  headers: myHeaders,
});

const response = await fetch(myRequest);
```

Das bedeutet auch, dass Sie eine Anfrage auf Grundlage einer anderen Anfrage erstellen und dabei mithilfe des zweiten Arguments einige ihrer Eigenschaften ändern können:

```js
async function post(request) {
  try {
    const response = await fetch(request);
    const result = await response.json();
    console.log("Success:", result);
  } catch (error) {
    console.error("Error:", error);
  }
}

const request1 = new Request("https://example.org/post", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ username: "example1" }),
});

const request2 = new Request(request1, {
  body: JSON.stringify({ username: "example2" }),
});

post(request1);
post(request2);
```

## Eine Anfrage abbrechen

Um eine Anfrage abbrechbar zu machen, erstellen Sie einen [`AbortController`](/de/docs/Web/API/AbortController) und weisen dessen [`AbortSignal`](/de/docs/Web/API/AbortSignal) der Eigenschaft `signal` der Anfrage zu.

Um die Anfrage abzubrechen, rufen Sie die Methode [`abort()`](/de/docs/Web/API/AbortController/abort) des Controllers auf. Der Aufruf von `fetch()` weist die Promise dann mit einer `AbortError`-Ausnahme zurück.

```js
const controller = new AbortController();

const fetchButton = document.querySelector("#fetch");
fetchButton.addEventListener("click", async () => {
  try {
    console.log("Starting fetch");
    const response = await fetch("https://example.org/get", {
      signal: controller.signal,
    });
    console.log(`Response: ${response.status}`);
  } catch (e) {
    console.error(`Error: ${e}`);
  }
});

const cancelButton = document.querySelector("#cancel");
cancelButton.addEventListener("click", () => {
  controller.abort();
  console.log("Canceled fetch");
});
```

Wird die Anfrage abgebrochen, nachdem die Promise des `fetch()`-Aufrufs erfüllt wurde, aber bevor der Antwort-Body gelesen wurde, wird der Versuch, den Antwort-Body zu lesen, mit einer `AbortError`-Ausnahme zurückgewiesen.

```js
async function get() {
  const controller = new AbortController();
  const request = new Request("https://example.org/get", {
    signal: controller.signal,
  });

  const response = await fetch(request);
  controller.abort();
  // The next line will throw `AbortError`
  const text = await response.text();
  console.log(text);
}
```

## Die Antwort verarbeiten

Sobald der Browser den Antwortstatus und die Header vom Server empfangen hat – möglicherweise noch bevor der Antwort-Body selbst eingetroffen ist –, wird die von `fetch()` zurückgegebene Promise mit einem [`Response`](/de/docs/Web/API/Response)-Objekt erfüllt.

### Den Antwortstatus prüfen

Die von `fetch()` zurückgegebene Promise wird bei bestimmten Fehlern zurückgewiesen, etwa bei einem Netzwerkfehler oder einem ungültigen URL-Schema. Antwortet der Server jedoch mit einem Fehler wie {{httpstatus("404")}}, wird `fetch()` mit einer `Response` erfüllt. Wir müssen daher den Status prüfen, bevor wir den Antwort-Body lesen.

Die Eigenschaft [`Response.status`](/de/docs/Web/API/Response/status) gibt den numerischen Statuscode an. Die Eigenschaft [`Response.ok`](/de/docs/Web/API/Response/ok) gibt `true` zurück, wenn der Status im [200er-Bereich](/de/docs/Web/HTTP/Reference/Status#successful_responses) liegt.

Ein gängiges Vorgehen ist, den Wert von `ok` zu prüfen und eine Ausnahme auszulösen, wenn er `false` ist:

```js
async function getData() {
  const url = "https://example.org/products.json";
  try {
    const response = await fetch(url);
    if (!response.ok) {
      throw new Error(`Response status: ${response.status}`);
    }
    // …
  } catch (error) {
    console.error(error.message);
  }
}
```

### Den Antworttyp prüfen

Antworten haben eine Eigenschaft [`type`](/de/docs/Web/API/Response/type), die einen der folgenden Werte annehmen kann:

- `basic`: Die Anfrage war eine Same-Origin-Anfrage.
- `cors`: Die Anfrage war eine Cross-Origin-CORS-Anfrage.
- `opaque`: Die Anfrage war eine einfache Cross-Origin-Anfrage im Modus `no-cors`.
- `opaqueredirect`: Für die Anfrage wurde die Option `redirect` auf `manual` gesetzt und der Server gab einen [Weiterleitungsstatus](/de/docs/Web/HTTP/Reference/Status#redirection_messages) zurück.

Der Typ bestimmt, welche Inhalte die Antwort enthalten kann:

- Bei Basic-Antworten sind Antwort-Header ausgeschlossen, die auf der Liste der {{Glossary("Forbidden_response_header_name", "verbotenen Antwort-Header-Namen")}} stehen.

- CORS-Antworten enthalten nur Antwort-Header aus der Liste der {{Glossary("CORS-safelisted_response_header", "CORS-safelisted response headers")}}.

- Opake Antworten und opake Weiterleitungsantworten haben einen `status` von `0`, eine leere Header-Liste und einen `null`-Body.

### Header prüfen

Wie die Anfrage hat auch die Antwort eine Eigenschaft [`headers`](/de/docs/Web/API/Response/headers). Sie enthält ein [`Headers`](/de/docs/Web/API/Headers)-Objekt mit den Antwort-Headern, die für Skripte zugänglich sind, abzüglich der Header, die aufgrund des Antworttyps ausgeschlossen werden.

Ein häufiger Anwendungsfall ist die Prüfung des Inhaltstyps, bevor versucht wird, den Body zu lesen:

```js
async function fetchJSON(request) {
  try {
    const response = await fetch(request);
    const contentType = response.headers.get("content-type");
    if (!contentType || !contentType.includes("application/json")) {
      throw new TypeError("Oops, we haven't got JSON!");
    }
    // Otherwise, we can read the body as JSON
  } catch (error) {
    console.error("Error:", error);
  }
}
```

### Den Antwort-Body lesen

Die Schnittstelle `Response` bietet mehrere Methoden, mit denen sich der gesamte Body in unterschiedlichen Formaten abrufen lässt:

- [`Response.arrayBuffer()`](/de/docs/Web/API/Response/arrayBuffer)
- [`Response.blob()`](/de/docs/Web/API/Response/blob)
- [`Response.formData()`](/de/docs/Web/API/Response/formData)
- [`Response.json()`](/de/docs/Web/API/Response/json)
- [`Response.text()`](/de/docs/Web/API/Response/text)

All diese Methoden sind asynchron und geben eine {{jsxref("Promise")}} zurück, die mit dem Inhalt des Bodys erfüllt wird.

In diesem Beispiel rufen wir ein Bild ab und lesen es als [`Blob`](/de/docs/Web/API/Blob), mit dem wir anschließend eine Objekt-URL erstellen können:

```js
const image = document.querySelector("img");

const url = "flowers.jpg";

async function setImage() {
  try {
    const response = await fetch(url);
    if (!response.ok) {
      throw new Error(`Response status: ${response.status}`);
    }
    const blob = await response.blob();
    const objectURL = URL.createObjectURL(blob);
    image.src = objectURL;
  } catch (e) {
    console.error(e);
  }
}
```

Die Methode löst eine Ausnahme aus, wenn der Antwort-Body nicht im passenden Format vorliegt – beispielsweise, wenn Sie `json()` für eine Antwort aufrufen, die nicht als JSON geparst werden kann.

### Den Antwort-Body streamen

Anfrage- und Antwort-Bodys sind [`ReadableStream`](/de/docs/Web/API/ReadableStream)-Objekte. Wenn Sie sie lesen, streamen Sie also ihren Inhalt. Das ist speichereffizient, weil der Browser nicht die gesamte Antwort im Arbeitsspeicher zwischenspeichern muss, bevor der aufrufende Code sie mit einer Methode wie `json()` abruft.

Das bedeutet auch, dass der aufrufende Code den Inhalt nach und nach verarbeiten kann, während er empfangen wird.

Betrachten wir beispielsweise eine `GET`-Anfrage, die eine große Textdatei abruft und verarbeitet oder dem Benutzer anzeigt:

```js
const url = "https://www.example.org/a-large-file.txt";

async function fetchText(url) {
  try {
    const response = await fetch(url);
    if (!response.ok) {
      throw new Error(`Response status: ${response.status}`);
    }

    const text = await response.text();
    console.log(text);
  } catch (e) {
    console.error(e);
  }
}
```

Wenn wir wie oben [`Response.text()`](/de/docs/Web/API/Response/text) verwenden, müssen wir warten, bis die gesamte Datei empfangen wurde, bevor wir einen Teil davon verarbeiten können.

Wenn wir stattdessen die Antwort streamen, können wir die Chunks des Bodys verarbeiten, sobald sie über das Netzwerk eintreffen:

```js
const url = "https://www.example.org/a-large-file.txt";

async function fetchTextAsStream(url) {
  try {
    const response = await fetch(url);
    if (!response.ok) {
      throw new Error(`Response status: ${response.status}`);
    }

    const stream = response.body.pipeThrough(new TextDecoderStream());
    for await (const value of stream) {
      console.log(value);
    }
  } catch (e) {
    console.error(e);
  }
}
```

In diesem Beispiel {{jsxref("Statements/for-await...of", "iterieren wir asynchron", "", "nocode")}} über den Stream und verarbeiten jeden Chunk bei seinem Eintreffen.

Beachten Sie, dass Sie beim direkten Zugriff auf den Body die Rohbytes der Antwort erhalten und selbst umwandeln müssen. In diesem Fall rufen wir [`ReadableStream.pipeThrough()`](/de/docs/Web/API/ReadableStream/pipeThrough) auf, um die Antwort durch einen [`TextDecoderStream`](/de/docs/Web/API/TextDecoderStream) zu leiten, der die UTF-8-kodierten Body-Daten als Text dekodiert.

### Eine Textdatei Zeile für Zeile verarbeiten

Im folgenden Beispiel rufen wir eine Textressource ab und verarbeiten sie Zeile für Zeile. Dabei suchen wir mithilfe eines regulären Ausdrucks nach Zeilenenden. Der Einfachheit halber gehen wir davon aus, dass der Text UTF-8-kodiert ist, und behandeln keine Fehler beim Abrufen:

```js
async function* makeTextFileLineIterator(fileURL) {
  const response = await fetch(fileURL);
  const reader = response.body.pipeThrough(new TextDecoderStream()).getReader();

  let { value: chunk = "", done: readerDone } = await reader.read();

  const newline = /\r?\n/g;
  let startIndex = 0;

  while (true) {
    const result = newline.exec(chunk);
    if (!result) {
      if (readerDone) break;
      const remainder = chunk.slice(startIndex);
      ({ value: chunk, done: readerDone } = await reader.read());
      chunk = remainder + (chunk || "");
      startIndex = newline.lastIndex = 0;
      continue;
    }
    yield chunk.substring(startIndex, result.index);
    startIndex = newline.lastIndex;
  }

  if (startIndex < chunk.length) {
    // Last line didn't end in a newline char
    yield chunk.substring(startIndex);
  }
}

async function run(urlOfFile) {
  for await (const line of makeTextFileLineIterator(urlOfFile)) {
    processLine(line);
  }
}

function processLine(line) {
  console.log(line);
}

run("https://www.example.org/a-large-file.txt");
```

### Gesperrte und bereits gelesene Streams

Dass Anfrage- und Antwort-Bodys Streams sind, hat folgende Auswirkungen:

- Wenn einem Stream mithilfe von `ReadableStream.getReader()` ein Reader zugeordnet wurde, ist der Stream _gesperrt_. Andere können ihn nicht lesen.
- Wenn bereits Inhalt aus dem Stream gelesen wurde, gilt der Stream als _bereits gelesen_. Andere können dann nicht mehr daraus lesen.

Das bedeutet, dass derselbe Antwort-Body (oder Anfrage-Body) nicht mehr als einmal gelesen werden kann:

```js example-bad
async function getData() {
  const url = "https://example.org/products.json";
  try {
    const response = await fetch(url);
    if (!response.ok) {
      throw new Error(`Response status: ${response.status}`);
    }

    const result1 = await response.json();
    const result2 = await response.json(); // will throw
  } catch (error) {
    console.error(error.message);
  }
}
```

Wenn Sie den Body mehr als einmal lesen müssen, rufen Sie vor dem Lesen [`Response.clone()`](/de/docs/Web/API/Response/clone) auf:

```js
async function getData() {
  const url = "https://example.org/products.json";
  try {
    const response1 = await fetch(url);
    if (!response1.ok) {
      throw new Error(`Response status: ${response1.status}`);
    }

    const response2 = response1.clone();

    const result1 = await response1.json();
    const result2 = await response2.json();
  } catch (error) {
    console.error(error.message);
  }
}
```

Dies ist ein gängiges Vorgehen beim [Implementieren eines Offline-Caches mit Service Workers](/de/docs/Web/Progressive_web_apps/Guides/Caching). Der Service Worker möchte die Antwort an die Anwendung zurückgeben, sie aber auch im Cache speichern. Deshalb klont er die Antwort, gibt das Original zurück und speichert den Klon im Cache:

```js
async function cacheFirst(request) {
  const cachedResponse = await caches.match(request);
  if (cachedResponse) {
    return cachedResponse;
  }
  try {
    const networkResponse = await fetch(request);
    if (networkResponse.ok) {
      const cache = await caches.open("MyCache_1");
      cache.put(request, networkResponse.clone());
    }
    return networkResponse;
  } catch (error) {
    return Response.error();
  }
}

self.addEventListener("fetch", (event) => {
  if (precachedResources.includes(url.pathname)) {
    event.respondWith(cacheFirst(event.request));
  }
});
```

## Siehe auch

- [Service Worker API](/de/docs/Web/API/Service_Worker_API)
- [Streams API](/de/docs/Web/API/Streams_API)
- [CORS](/de/docs/Web/HTTP/Guides/CORS)
- [HTTP](/de/docs/Web/HTTP)
- [Fetch-Beispiele auf GitHub](https://github.com/mdn/dom-examples/tree/main/fetch)
