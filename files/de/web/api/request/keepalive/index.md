---
title: "Request: keepalive-Eigenschaft"
short-title: keepalive
slug: Web/API/Request/keepalive
l10n:
  sourceCommit: 95a197a1ae461ae1413824c702c99812ed2e42a6
---

{{APIRef("Fetch API")}}{{AvailableInWorkers}}

Die schreibgeschützte Eigenschaft **`keepalive`** der Schnittstelle [`Request`](/de/docs/Web/API/Request) gibt einen booleschen Wert zurück. Dieser gibt an, ob der Browser die Anfrage aufrechterhält, wenn die Seite, die sie gestartet hat, vor Abschluss der Anfrage entladen wird.

So kann eine [`fetch()`](/de/docs/Web/API/Window/fetch)-Anfrage beispielsweise am Ende einer Sitzung Analysedaten senden, selbst wenn der Benutzer die Seite verlässt oder schließt. Gegenüber der Verwendung von [`Navigator.sendBeacon()`](/de/docs/Web/API/Navigator/sendBeacon) für denselben Zweck bietet dies einige Vorteile: Sie können andere HTTP-Methoden als [`POST`](/de/docs/Web/HTTP/Reference/Methods/POST) verwenden, Eigenschaften der Anfrage anpassen und über die Erfüllung des fetch-{{jsxref("Promise")}} auf die Serverantwort zugreifen.

## Wert

Ein boolescher Wert, der den `keepalive`-Status der Anfrage angibt.

## Beispiele

### Eine Request mit keepalive erstellen

Im folgenden Beispiel erstellen wir mit dem Konstruktor [`Request()`](/de/docs/Web/API/Request/Request) eine neue Anfrage, bei der `keepalive` auf `true` gesetzt ist. Anschließend speichern wir den `keepalive`-Wert der Anfrage in einer Variablen:

```js
const options = {
  keepalive: true,
};

const myRequest = new Request("flowers.jpg", options);
let myKeepAlive = myRequest.keepalive; // true
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [ServiceWorker-API](/de/docs/Web/API/Service_Worker_API)
- [HTTP-Zugriffskontrolle (CORS)](/de/docs/Web/HTTP/Guides/CORS)
- [HTTP](/de/docs/Web/HTTP)
