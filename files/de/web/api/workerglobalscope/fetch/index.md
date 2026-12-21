---
title: "WorkerGlobalScope: fetch()-Methode"
short-title: fetch()
slug: Web/API/WorkerGlobalScope/fetch
l10n:
  sourceCommit: 95a197a1ae461ae1413824c702c99812ed2e42a6
---

{{APIRef("Fetch API")}}{{AvailableInWorkers("worker")}}

Die Methode **`fetch()`** der Schnittstelle [`WorkerGlobalScope`](/de/docs/Web/API/WorkerGlobalScope) beginnt damit, eine Ressource aus dem Netzwerk abzurufen. Sie gibt ein Promise zurück, das erfüllt wird, sobald die Antwort verfügbar ist.

Das Promise wird mit dem [`Response`](/de/docs/Web/API/Response)-Objekt erfüllt, das die Antwort auf Ihre Anfrage repräsentiert.

Ein `fetch()`-Promise wird nur zurückgewiesen, wenn die Anfrage fehlschlägt, beispielsweise aufgrund einer fehlerhaften Anfrage-URL oder eines Netzwerkfehlers.
Ein `fetch()`-Promise wird _nicht_ zurückgewiesen, wenn der Server mit HTTP-Statuscodes antwortet, die auf Fehler hinweisen (`404`, `504` usw.).
Stattdessen muss ein `then()`-Handler die Eigenschaften [`Response.ok`](/de/docs/Web/API/Response/ok) und/oder [`Response.status`](/de/docs/Web/API/Response/status) prüfen.

Die Methode `fetch()` wird durch die `connect-src`-Direktive der [Content Security Policy](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy) gesteuert, nicht durch die Direktive der abgerufenen Ressourcen.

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
    - Eine Zeichenfolge oder ein anderes Objekt mit einem {{Glossary("stringifier", "Stringifier")}} – einschließlich eines [`URL`](/de/docs/Web/API/URL)-Objekts –, das die URL der abzurufenden Ressource bereitstellt. Die URL kann relativ zur Basis-URL sein. Diese ist in einem Window-Kontext die [`baseURI`](/de/docs/Web/API/Node/baseURI) des Dokuments und in einem Worker-Kontext [`WorkerGlobalScope.location`](/de/docs/Web/API/WorkerGlobalScope/location).
    - Ein [`Request`](/de/docs/Web/API/Request)-Objekt.

- `options` {{optional_inline}}
  - : Ein [`RequestInit`](/de/docs/Web/API/RequestInit)-Objekt mit benutzerdefinierten Einstellungen, die Sie auf die Anfrage anwenden möchten.

### Rückgabewert

Ein {{jsxref("Promise")}}, das mit einem [`Response`](/de/docs/Web/API/Response)-Objekt erfüllt wird.

### Ausnahmen

- `AbortError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Anfrage wurde durch einen Aufruf der Methode [`abort()`](/de/docs/Web/API/AbortController/abort) von [`AbortController`](/de/docs/Web/API/AbortController) abgebrochen.
- `NotAllowedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Verwendung der Operationen der [Private State Token API](/de/docs/Web/API/Private_State_Token_API) ist durch eine {{httpheader('Permissions-Policy/private-state-token-issuance','private-state-token-issuance')}}- oder {{httpheader('Permissions-Policy/private-state-token-redemption','private-state-token-redemption')}}-[Permissions Policy](/de/docs/Web/HTTP/Guides/Permissions_Policy) ausdrücklich untersagt, und die Option `privateToken` ist angegeben, einschließlich eines unzulässigen Typs für `privateToken.operation`.
- `TimeoutError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Anfrage wurde abgebrochen, weil die Zeitüberschreitung eines mit [`AbortSignal.timeout()`](/de/docs/Web/API/AbortSignal/timeout_static) erstellten Signals eingetreten ist.
- {{jsxref("TypeError")}}
  - : Ein Fehler, der auftritt, wenn der Abruf nicht ausgeführt werden konnte.
    Eine Liste möglicher Ursachen finden Sie unter den Ausnahmen von [`Window.fetch()`](/de/docs/Web/API/Window/fetch).

## Beispiele

Beispiele finden Sie unter [`fetch()`](/de/docs/Web/API/Window/fetch).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Window.fetch()`](/de/docs/Web/API/Window/fetch)
- [Fetch API](/de/docs/Web/API/Fetch_API)
- [ServiceWorker API](/de/docs/Web/API/Service_Worker_API)
- [HTTP-Zugriffskontrolle (CORS)](/de/docs/Web/HTTP/Guides/CORS)
- [HTTP](/de/docs/Web/HTTP)
