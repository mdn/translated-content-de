---
title: RequestInit
slug: Web/API/RequestInit
l10n:
  sourceCommit: 95a197a1ae461ae1413824c702c99812ed2e42a6
---

{{APIRef("Fetch API")}}

Das **`RequestInit`**-Dictionary der [Fetch API](/de/docs/Web/API/Fetch_API) enthält die Optionen, mit denen sich eine [Fetch-Anfrage](/de/docs/Web/API/Window/fetch) konfigurieren lässt.

Sie können ein `RequestInit`-Objekt an den Konstruktor [`Request()`](/de/docs/Web/API/Request/Request) oder direkt an die Funktion [`fetch()`](/de/docs/Web/API/Window/fetch) übergeben.

Sie können auch ein `Request`-Objekt mit einem `RequestInit`-Objekt erstellen und das `Request`-Objekt zusammen mit einem weiteren `RequestInit`-Objekt an `fetch()` übergeben. Wenn dieselbe Option an beiden Stellen gesetzt ist, wird der direkt an `fetch()` übergebene Wert verwendet.

## Instanzeigenschaften

- `attributionReporting` {{optional_inline}} {{deprecated_inline}}
  - : Gibt an, dass die Antwort auf die Anfrage eine JavaScript-basierte [Attributionsquelle](/de/docs/Web/API/Attribution_Reporting_API/Registering_sources#javascript-based_event_sources) oder einen [Attributionstrigger](/de/docs/Web/API/Attribution_Reporting_API/Registering_triggers#javascript-based_attribution_triggers) registrieren können soll. `attributionReporting` ist ein Objekt mit den folgenden Eigenschaften:
    - `eventSourceEligible`
      - : Ein boolescher Wert. Bei `true` darf die Antwort auf die Anfrage eine Attributionsquelle registrieren, bei `false` nicht.
    - `triggerEligible`
      - : Ein boolescher Wert. Bei `true` darf die Antwort auf die Anfrage einen Attributionstrigger registrieren, bei `false` nicht.

    Weitere Informationen finden Sie unter [Attribution Reporting API](/de/docs/Web/API/Attribution_Reporting_API).

- `body` {{optional_inline}}
  - : Der Anfrage-Body enthält Inhalte, die an den Server gesendet werden sollen, beispielsweise bei einer {{httpmethod("POST")}}- oder {{httpmethod("PUT")}}-Anfrage. Anfragen mit der Methode `GET` oder `HEAD` können keinen Body haben. Der Wert wird als Instanz eines der folgenden Typen angegeben:
    - eine Zeichenfolge
    - {{jsxref("ArrayBuffer")}}
    - [`Blob`](/de/docs/Web/API/Blob)
    - {{jsxref("DataView")}}
    - [`File`](/de/docs/Web/API/File)
    - [`FormData`](/de/docs/Web/API/FormData)
    - {{jsxref("TypedArray")}}
    - [`URLSearchParams`](/de/docs/Web/API/URLSearchParams)
    - [`ReadableStream`](/de/docs/Web/API/ReadableStream)

    Andere Objekte werden mit ihrer Methode `toString()` in Zeichenfolgen umgewandelt. Um ein JavaScript-Objekt als JSON zu senden, wandeln Sie es zuerst mit {{jsxref("JSON.stringify()")}} um und setzen Sie den Header {{httpheader("Content-Type")}} auf `application/json`.

    Wenn der Body ein [`ReadableStream`](/de/docs/Web/API/ReadableStream) ist, müssen Sie außerdem die Option [`duplex`](#duplex) auf `"half"` setzen. Weitere Einschränkungen finden Sie unter [Streamen des Anfrage-Bodys](/de/docs/Web/API/Fetch_API/Using_Fetch#streaming_the_request_body).

    Weitere Informationen finden Sie unter [Festlegen eines Bodys](/de/docs/Web/API/Fetch_API/Using_Fetch#setting_a_body).

- `browsingTopics` {{optional_inline}} {{deprecated_inline}}
  - : Ein boolescher Wert, der angibt, dass die ausgewählten Themen für den aktuellen Benutzer in einem {{httpheader("Sec-Browsing-Topics")}}-Header mit der zugehörigen Anfrage gesendet werden sollen.

- `cache` {{optional_inline}}
  - : Der [Cache-Modus](/de/docs/Web/API/Request/cache), den Sie für die Anfrage verwenden möchten. Er kann einen der folgenden Werte haben:
    - `default`
      - : Der Browser sucht in seinem HTTP-Cache nach einer Antwort, die zur Anfrage passt.
        - Wenn eine passende Antwort vorhanden und [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist, wird sie aus dem Cache zurückgegeben.
        - Wenn eine passende Antwort vorhanden, aber [veraltet](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist, sendet der Browser eine [bedingte Anfrage](/de/docs/Web/HTTP/Guides/Conditional_requests) an den entfernten Server. Wenn der Server angibt, dass sich die Ressource nicht geändert hat, wird sie aus dem Cache zurückgegeben. Andernfalls wird die Ressource vom Server heruntergeladen und der Cache aktualisiert.
        - Wenn keine passende Antwort vorhanden ist, sendet der Browser eine normale Anfrage und aktualisiert den Cache mit der heruntergeladenen Ressource.

    - `no-store`
      - : Der Browser ruft die Ressource vom entfernten Server ab, ohne vorher im Cache zu suchen, _und aktualisiert den Cache nicht_ mit der heruntergeladenen Ressource.
    - `reload`
      - : Der Browser ruft die Ressource vom entfernten Server ab, ohne vorher im Cache zu suchen, _aktualisiert anschließend aber_ den Cache mit der heruntergeladenen Ressource.
    - `no-cache`
      - : Der Browser sucht in seinem HTTP-Cache nach einer Antwort, die zur Anfrage passt.
        - Wenn eine passende Antwort vorhanden ist, _ob aktuell oder veraltet_, sendet der Browser eine [bedingte Anfrage](/de/docs/Web/HTTP/Guides/Conditional_requests) an den entfernten Server. Wenn der Server angibt, dass sich die Ressource nicht geändert hat, wird sie aus dem Cache zurückgegeben. Andernfalls wird die Ressource vom Server heruntergeladen und der Cache aktualisiert.
        - Wenn keine passende Antwort vorhanden ist, sendet der Browser eine normale Anfrage und aktualisiert den Cache mit der heruntergeladenen Ressource.

    - `force-cache`
      - : Der Browser sucht in seinem HTTP-Cache nach einer Antwort, die zur Anfrage passt.
        - Wenn eine passende Antwort vorhanden ist, _ob aktuell oder veraltet_, wird sie aus dem Cache zurückgegeben.
        - Wenn keine passende Antwort vorhanden ist, sendet der Browser eine normale Anfrage und aktualisiert den Cache mit der heruntergeladenen Ressource.

    - `only-if-cached`
      - : Der Browser sucht in seinem HTTP-Cache nach einer Antwort, die zur Anfrage passt. {{experimental_inline}}
        - Wenn eine passende Antwort vorhanden ist, _ob aktuell oder veraltet_, wird sie aus dem Cache zurückgegeben.
        - Wenn keine passende Antwort vorhanden ist, wird ein Netzwerkfehler zurückgegeben.

    Der Modus `"only-if-cached"` kann nur verwendet werden, wenn [`mode`](/de/docs/Web/API/Request/mode) für die Anfrage auf `"same-origin"` gesetzt ist. Weiterleitungen im Cache werden befolgt, wenn die Eigenschaft `redirect` der Anfrage auf `"follow"` gesetzt ist und die Weiterleitungen nicht gegen den Modus `"same-origin"` verstoßen.

- `credentials` {{optional_inline}}
  - : Steuert, ob der Browser Anmeldedaten mit der Anfrage sendet und ob **`Set-Cookie`**-Antwort-Header berücksichtigt werden. Zu den Anmeldedaten zählen Cookies, {{Glossary("TLS", "TLS")}}-Clientzertifikate und Authentifizierungs-Header mit Benutzername und Passwort. Diese Option kann einen der folgenden Werte haben:
    - `omit`
      - : Niemals Anmeldedaten mit der Anfrage senden oder Anmeldedaten aus der Antwort berücksichtigen.
    - `same-origin`
      - : Anmeldedaten nur bei Same-Origin-Anfragen senden und berücksichtigen.
    - `include`
      - : Anmeldedaten immer einbeziehen, auch bei Cross-Origin-Anfragen.

    Das Einbeziehen von Anmeldedaten in Cross-Origin-Anfragen kann eine Website anfällig für {{Glossary("CSRF", "CSRF")}}-Angriffe machen. Daher muss der Server ihrer Einbeziehung auch dann zustimmen, wenn `credentials` auf `include` gesetzt ist. Dazu muss er den Header {{httpheader("Access-Control-Allow-Credentials")}} in seine Antwort aufnehmen. Außerdem muss der Server in diesem Fall den Origin des Clients im Antwort-Header {{httpheader("Access-Control-Allow-Origin")}} ausdrücklich angeben (`*` ist also nicht zulässig).

    Weitere Informationen finden Sie unter [Einbeziehen von Anmeldedaten](/de/docs/Web/API/Fetch_API/Using_Fetch#including_credentials).

    Der Standardwert ist `same-origin`.

- `duplex` {{optional_inline}} {{experimental_inline}}
  - : Steuert das Duplexverhalten der Anfrage. Wenn diese Option angegeben wird, muss sie den Wert `half` haben. Das bedeutet, dass der Browser die gesamte Anfrage senden muss, bevor er die Antwort verarbeitet.

    Diese Option muss angegeben werden, wenn [`body`](#body) ein [`ReadableStream`](/de/docs/Web/API/ReadableStream) ist.

- `headers` {{optional_inline}}
  - : Die Header, die Sie Ihrer Anfrage hinzufügen möchten, entweder in einem [`Headers`](/de/docs/Web/API/Headers)-Objekt oder in einem Objektliteral, dessen Schlüssel die Header-Namen und dessen Werte die Header-Werte sind.

    Viele Header werden automatisch vom Browser gesetzt und können nicht durch ein Skript gesetzt werden. Diese werden als {{Glossary("Forbidden_request_header", "verbotene Anfrage-Header")}} bezeichnet.

    Wenn die Option `mode` auf `no-cors` gesetzt ist, können Sie nur {{Glossary("CORS-safelisted_request_header", "CORS-safelisted request headers")}} setzen.

    Weitere Informationen finden Sie unter [Festlegen von Headern](/de/docs/Web/API/Fetch_API/Using_Fetch#setting_headers).

- `integrity` {{optional_inline}}
  - : Enthält den Wert für die [Subresource Integrity](/de/docs/Web/Security/Defenses/Subresource_Integrity) der Anfrage.

    Dieser Wert wird beim Abrufen der Ressource geprüft, genau wie beim Setzen des Attributs [`integrity`](/de/docs/Web/HTML/Reference/Elements/script#integrity) für ein {{htmlelement("script")}}-Element. Der Browser berechnet den {{Glossary("hash_function", "Hash")}} der abgerufenen Ressource mit dem angegebenen Algorithmus. Wenn das Ergebnis nicht mit dem angegebenen Wert übereinstimmt, weist der Browser die Fetch-Anfrage mit einem Netzwerkfehler zurück.

    Das Format dieser Option ist `<hash-algo>-<hash-source>`, wobei:
    - `<hash-algo>` einer der folgenden Werte ist: `sha256`, `sha384` oder `sha512`
    - `<hash-source>` die {{Glossary("base64", "Base64-Kodierung")}} des Ergebnisses ist, das beim Hashen der Ressource mit dem angegebenen Hash-Algorithmus entsteht.

    Der Standardwert ist eine leere Zeichenfolge.

- `keepalive` {{optional_inline}}
  - : Ein boolescher Wert.
    Bei `true` bricht der Browser die zugehörige Anfrage nicht ab, wenn die Seite, von der sie ausging, vor Abschluss der Anfrage entladen wird.
    Dadurch kann eine [`fetch()`](/de/docs/Web/API/Window/fetch)-Anfrage am Ende einer Sitzung Analysedaten senden, selbst wenn der Benutzer die Seite verlässt oder schließt.

    Dies bietet gegenüber [`Navigator.sendBeacon()`](/de/docs/Web/API/Navigator/sendBeacon) für denselben Zweck einige Vorteile.
    Beispielsweise können Sie andere HTTP-Methoden als [`POST`](/de/docs/Web/HTTP/Reference/Methods/POST) verwenden, Anfrageeigenschaften anpassen und über die Erfüllung des von Fetch zurückgegebenen {{jsxref("Promise")}} auf die Serverantwort zugreifen.
    Die Option ist auch in [Service Workern](/de/docs/Web/API/Service_Worker_API) verfügbar.

    Die Body-Größe von `keepalive`-Anfragen ist auf 64 Kibibyte begrenzt.

    Der Standardwert ist `false`.

- `method` {{optional_inline}}
  - : Die [Anfragemethode](/de/docs/Web/HTTP/Reference/Methods).

    Der Standardwert ist {{httpmethod("GET")}}.

- `mode` {{optional_inline}}
  - : Legt das Cross-Origin-Verhalten der Anfrage fest. Einer der folgenden Werte:
    - `same-origin`
      - : Verhindert Cross-Origin-Anfragen. Wenn eine `same-origin`-Anfrage an einen anderen Origin gesendet wird, ist das Ergebnis ein Netzwerkfehler.

    - `cors`
      - : Wenn die Anfrage Cross-Origin ist, verwendet sie den Mechanismus [Cross-Origin Resource Sharing (CORS)](/de/docs/Web/HTTP/Guides/CORS). In der Antwort sind nur {{Glossary("CORS-safelisted_response_header", "CORS-safelisted response headers")}} zugänglich.

    - `no-cors`
      - : Deaktiviert CORS für Cross-Origin-Anfragen. Für diese Option gelten die folgenden Einschränkungen:
        - Als Methode ist nur `HEAD`, `GET` oder `POST` zulässig.
        - Als Header sind nur {{Glossary("CORS-safelisted_request_header", "CORS-safelisted request headers")}} zulässig. Zusätzlich ist auch der Header {{httpheader("Range")}} nicht erlaubt. Dies gilt ebenso für Header, die von Service Workern hinzugefügt werden.
        - Die Antwort ist _opak_. Das bedeutet, dass ihre Header und ihr Body für JavaScript nicht zugänglich sind und ihr [Statuscode](/de/docs/Web/API/Response/status) immer `0` ist.

        `no-cors` wird hauptsächlich in Service Workern verwendet: Obwohl JavaScript die Antwort auf eine `no-cors`-Anfrage nicht lesen kann, kann ein Service Worker sie zwischenspeichern und später als Antwort auf eine abgefangene Fetch-Anfrage verwenden. Beachten Sie, dass Sie in diesem Fall nicht wissen, ob die Anfrage erfolgreich war. Daher sollten Sie eine Cache-Strategie verwenden, bei der die zwischengespeicherte Antwort über das Netzwerk aktualisiert werden kann, etwa [„Cache first with cache refresh“](/de/docs/Web/Progressive_web_apps/Guides/Caching#cache_first_with_cache_refresh).

    - `navigate`
      - : Wird nur bei HTML-Navigation verwendet. Eine `navigate`-Anfrage entsteht ausschließlich bei der Navigation zwischen Dokumenten.

    Weitere Informationen finden Sie unter [Stellen von Cross-Origin-Anfragen](/de/docs/Web/API/Fetch_API/Using_Fetch#making_cross-origin_requests).

    Der Standardwert ist `cors`.

- `priority` {{optional_inline}}
  - : Gibt die Priorität der Fetch-Anfrage im Verhältnis zu anderen Anfragen desselben Typs an. Der Wert muss einer der folgenden sein:
    - `high`
      - : Eine Fetch-Anfrage mit hoher Priorität im Verhältnis zu anderen Anfragen desselben Typs.
    - `low`
      - : Eine Fetch-Anfrage mit niedriger Priorität im Verhältnis zu anderen Anfragen desselben Typs.
    - `auto`
      - : Keine benutzerseitige Vorgabe für die Fetch-Priorität.
        Dieser Wert wird verwendet, wenn kein oder ein ungültiger Wert gesetzt ist.

    Der Standardwert ist `auto`.

- `privateToken` {{optional_inline}}
  - : Ein Objekt mit Optionen zum Starten einer [Private-State-Token](/de/docs/Web/API/Private_State_Token_API/Using)-Operation. Mögliche Eigenschaften sind:
    - `issuers`
      - : Ein Array von Zeichenfolgen mit den URLs der Aussteller, für die Sie Einlösungsnachweise weiterleiten möchten. Diese Einstellung wird ignoriert, sofern `operation` nicht auf `send-redemption-record` gesetzt ist. In diesem Fall muss das Array `issuers` angegeben werden.
    - `operation`
      - : Eine Zeichenfolge, die den Typ der Token-Operation angibt, die Sie starten möchten. Wenn Sie die Option `privateToken` angeben, ist diese Eigenschaft erforderlich. Mögliche Werte sind:
        - `token-request`
          - : Startet eine [Token-Anfrage](/de/docs/Web/API/Private_State_Token_API/Using#issuing_a_token_via_your_server).
        - `token-redemption`
          - : Startet eine [Token-Einlösung](/de/docs/Web/API/Private_State_Token_API/Using#redeeming_a_token_via_your_server).
        - `send-redemption-record`
          - : Startet eine Operation zum [Senden eines Einlösungsnachweises](/de/docs/Web/API/Private_State_Token_API/Using#redemption_record_usage_2).
    - `refreshPolicy`
      - : Ein Aufzählungswert, der das erwartete Verhalten festlegt, wenn für den aktuellen Benutzer und die aktuelle Website bereits ein noch nicht abgelaufener Einlösungsnachweis vorhanden ist. Diese Einstellung wird ignoriert, sofern `operation` nicht auf `token-redemption` gesetzt ist. Mögliche Werte sind:
        - `none`
          - : Der zuvor angelegte Einlösungsnachweis soll verwendet und kein neuer ausgestellt werden. Dies ist der Standardwert.
        - `refresh`
          - : Es wird immer ein neuer Einlösungsnachweis ausgestellt.
    - `version`
      - : Eine Zahl, die angibt, welche Version des kryptografischen Protokolls Sie beim Erzeugen eines Tokens verwenden möchten. Derzeit ist dieser Wert immer `1`, da die Spezifikation nur diese Version unterstützt. Wenn Sie die Option `privateToken` angeben, ist diese Eigenschaft erforderlich.

- `redirect` {{optional_inline}}
  - : Bestimmt das Verhalten des Browsers, wenn der Server mit einem [Weiterleitungsstatus](/de/docs/Web/HTTP/Reference/Status#redirection_messages) antwortet. Einer der folgenden Werte:
    - `follow`
      - : Weiterleitungen automatisch folgen.
    - `error`
      - : Das Promise mit einem Netzwerkfehler zurückweisen, wenn ein Weiterleitungsstatus zurückgegeben wird.
    - `manual`
      - : Eine Antwort zurückgeben, aus der fast alle Felder herausgefiltert wurden, damit ein Service Worker die Antwort speichern und später erneut verwenden kann.

    Der Standardwert ist `follow`.

- `referrer` {{optional_inline}}
  - : Eine Zeichenfolge, die den Wert für den {{httpheader("Referer")}}-Header der Anfrage angibt. Eine der folgenden Möglichkeiten:
    - Eine relative oder absolute Same-Origin-URL
      - : Den `Referer`-Header auf den angegebenen Wert setzen. Relative URLs werden relativ zur URL der Seite aufgelöst, von der die Anfrage ausging.
    - Eine leere Zeichenfolge
      - : Den `Referer`-Header weglassen.
    - `about:client`
      - : Den `Referer`-Header auf den Standardwert für den Kontext der Anfrage setzen, beispielsweise auf die URL der Seite, von der die Anfrage ausging.

    Der Standardwert ist `about:client`.

- `referrerPolicy` {{optional_inline}}
  - : Eine Zeichenfolge, die eine Richtlinie für den {{httpheader("Referer")}}-Header festlegt. Syntax und Semantik dieser Option entsprechen genau denen des Headers {{httpheader("Referrer-Policy")}}.
- `signal` {{optional_inline}}
  - : Ein [`AbortSignal`](/de/docs/Web/API/AbortSignal). Wenn diese Option gesetzt ist, kann die Anfrage durch Aufrufen von [`abort()`](/de/docs/Web/API/AbortController/abort) auf dem zugehörigen `AbortController` abgebrochen werden.
- `targetAddressSpace` {{optional_inline}}
  - : Ein Aufzählungswert, der angibt, ob die Anfrage an eine Loopback-, lokale oder öffentliche Adresse gerichtet ist. Dies steuert, wie der User Agent mit gemischten Inhalten umgeht.
    Zulässige Werte sind:
    - `local`
      - : Die Anfrage richtet sich an eine lokale Adresse, die nur im lokalen Netzwerk erreichbar ist. Ihr Ziel unterscheidet sich je nach Netzwerk. Ein Beispiel ist `192.168.0.1`.
    - `loopback`
      - : Die Anfrage richtet sich an eine Loopback-Adresse, die nur auf dem lokalen Gerät erreichbar ist. Ihr Ziel unterscheidet sich je nach Gerät. Ein Beispiel ist `127.0.0.1`, allgemein als `localhost` bekannt.
    - `public`
      - : Die Anfrage richtet sich an eine Adresse, die von überall im Internet erreichbar ist. Ihr Ziel ist weltweit für alle Geräte gleich.

    Weitere Informationen finden Sie unter [Local Network Access](/de/docs/Web/Security/Defenses/Local_network_access).

## Beispiele

### Optionen an `fetch()` übergeben

In diesem Beispiel übergeben wir die Optionen `method`, `body` und `headers` direkt an den Aufruf der Methode [`fetch()`](/de/docs/Web/API/Window/fetch):

```js
async function post() {
  const response = await fetch("https://example.org/post", {
    method: "POST",
    body: JSON.stringify({ username: "example" }),
    headers: {
      "Content-Type": "application/json",
    },
  });

  console.log(response.status);
}
```

### Optionen an den Konstruktor `Request()` übergeben

In diesem Beispiel erstellen wir ein [`Request`](/de/docs/Web/API/Request)-Objekt, übergeben dieselben Optionen an seinen Konstruktor und übergeben anschließend die Anfrage an `fetch()`:

```js
async function post() {
  const request = new Request("https://example.org/post", {
    method: "POST",
    body: JSON.stringify({ username: "example" }),
    headers: {
      "Content-Type": "application/json",
    },
  });

  const response = await fetch(request);

  console.log(response.status);
}
```

### Optionen sowohl an `Request()` als auch an `fetch()` übergeben

In diesem Beispiel erstellen wir ein [`Request`](/de/docs/Web/API/Request)-Objekt und übergeben die Optionen `method`, `headers` und `body` an seinen Konstruktor. Anschließend übergeben wir die Anfrage zusammen mit den Optionen `body` und `referrer` an `fetch()`:

```js
async function post() {
  const request = new Request("https://example.org/post", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ username: "example1" }),
  });

  const response = await fetch(request, {
    body: JSON.stringify({ username: "example2" }),
    referrer: "",
  });

  console.log(response.status);
}
```

In diesem Fall wird die Anfrage mit den folgenden Optionen gesendet:

- `method: "POST"`
- `headers: {"Content-Type": "application/json"}`
- `body: '{"username":"example2"}'`
- `referrer: ""`

## Spezifikationen

{{Specifications}}

## Siehe auch

- [Fetch verwenden](/de/docs/Web/API/Fetch_API/Using_Fetch)
- [ServiceWorker API](/de/docs/Web/API/Service_Worker_API)
- [HTTP-Zugriffskontrolle (CORS)](/de/docs/Web/HTTP/Guides/CORS)
- [HTTP](/de/docs/Web/HTTP)
