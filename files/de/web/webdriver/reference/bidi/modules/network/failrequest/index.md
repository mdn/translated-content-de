---
title: Befehl `network.failRequest`
short-title: failRequest
slug: Web/WebDriver/Reference/BiDi/Modules/network/failRequest
l10n:
  sourceCommit: f264f416489b3327a0a0df6da52f634efc4b2973
---

Der [Befehl](/de/docs/Web/WebDriver/Reference/BiDi/Modules#commands) `network.failRequest` des Moduls [`network`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network) löst einen Netzwerkfehler für eine Anfrage aus, die der Browser blockiert hat, weil sie einem [Intercept](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network#intercepts) entsprach.

## Syntax

```json-nolint
{
  "method": "network.failRequest",
  "params": {
    "request": "b9e201af-6475-4bea-a174-51a8290f8087"
  }
}
```

### Parameter

Das Feld `params` enthält:

- `request`
  - : Ein String mit der ID der blockierten [Anfrage](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network#requests).
    Anfrage-IDs stehen im Feld `request` des Objekts `request` in [`network`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network#events)-Ereignissen wie [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent).

### Rückgabewert

Das Feld `result` in der Antwort ist ein leeres Objekt (`{}`).

### Fehler

- [`invalid argument`](/de/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : Wird in einem der folgenden Fälle ausgelöst:
    - Ein erforderlicher Parameter fehlt oder hat einen ungültigen Typ.
    - Die Anfrage ist in der Phase `authRequired` blockiert.
- `no such request`
  - : In der Sitzung wurde keine blockierte Anfrage mit der in `request` angegebenen ID gefunden, beispielsweise weil die Anfrage bereits fortgesetzt wurde.

## Beschreibung

Der Befehl `network.failRequest` beendet eine Anfrage, die in der [Phase](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network#intercept_phases) `beforeRequestSent` oder `responseStarted` blockiert wurde.
Eine in der Phase `authRequired` blockierte Anfrage kann mit diesem Befehl nicht fehlschlagen: Der Befehl gibt den Fehler `invalid argument` zurück, und die Anfrage bleibt blockiert.
Um ohne Angabe von Zugangsdaten fortzufahren, verwenden Sie [`network.continueWithAuth`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/continueWithAuth) mit der Aktion `cancel`. Dadurch erhält die Seite die Antwort des Servers, beispielsweise mit dem Status `401`.

Der Befehl bewirkt, dass der Browser die Anfrage mit einem Netzwerkfehler scheitern lässt.
Die Stelle, die die Anfrage ausgelöst hat, erhält einen Netzwerkfehler: Beispielsweise wird ein Aufruf von [`fetch()`](/de/docs/Web/API/Window/fetch) mit einem {{jsxref("TypeError")}} zurückgewiesen.
Eine Anfrage, die in der Phase `beforeRequestSent` fehlschlägt, erreicht den Server nicht.
In der Phase `responseStarted` hat der Server bereits geantwortet, und der Browser verwirft die Antwort.

Wenn der Client für den Empfang von [`network.fetchError`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/fetchError) für die Anfrage abonniert ist, erhält er dieses Ereignis auch dann, wenn `network.failRequest` die Anfrage scheitern lässt.

## Beispiele

### Eine Anfrage vor dem Senden scheitern lassen

Angenommen, Sie haben eine [WebDriver-BiDi-Verbindung](/de/docs/Web/WebDriver/How_to/Create_BiDi_connection), eine [aktive Sitzung](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) und ein [Abonnement](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe) für [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent), [`network.fetchError`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/fetchError) und [`network.responseStarted`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/responseStarted).

Angenommen, Sie haben außerdem mit [`network.addIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/addIntercept) zwei Intercepts hinzugefügt und deren Intercept-IDs erhalten.
Der Browser verwendet den ersten Intercept, um Anfragen an `https://example.com/api/items` in der Phase `beforeRequestSent` zu blockieren.
Den zweiten Intercept verwendet er, wie im nächsten Beispiel gezeigt, um Anfragen an `https://example.com/api/cart` in der Phase `responseStarted` zu blockieren.

Angenommen, Sie möchten prüfen, wie die Seite damit umgeht, wenn eine Liste von Artikeln nicht geladen werden kann.
Wenn die Seite die Liste mit `fetch()` von `https://example.com/api/items` anfordert, blockiert der Browser die Anfrage und sendet das folgende Ereignis (nur einige Felder sind dargestellt):

```json
{
  "type": "event",
  "method": "network.beforeRequestSent",
  "params": {
    "context": "93ee5bd6-d256-4608-a002-9a8995cc0e5f",
    "intercepts": ["7a721ad7-7a58-4b0c-b4c0-d7d80051cd25"],
    "isBlocked": true,
    "navigation": null,
    "redirectCount": 0,
    "request": {
      "method": "GET",
      "request": "b9e201af-6475-4bea-a174-51a8290f8087",
      "url": "https://example.com/api/items"
    },
    "timestamp": 1792058890156
  }
}
```

Senden Sie die folgende Nachricht, um die Anfrage scheitern zu lassen. Verwenden Sie dazu die Anfrage-ID aus dem Ereignis `network.beforeRequestSent`:

```json
{
  "id": 1,
  "method": "network.failRequest",
  "params": {
    "request": "b9e201af-6475-4bea-a174-51a8290f8087"
  }
}
```

Der Browser antwortet mit einem leeren `result`-Objekt:

```json
{
  "id": 1,
  "type": "success",
  "result": {}
}
```

Der Browser lässt die Anfrage scheitern, bevor er sie sendet.
Er sendet für die Anfrage ein Ereignis `network.fetchError`, das vor oder nach der Antwort auf den Befehl `network.failRequest` eintreffen kann (nur einige Felder sind dargestellt):

```json
{
  "type": "event",
  "method": "network.fetchError",
  "params": {
    "context": "93ee5bd6-d256-4608-a002-9a8995cc0e5f",
    "errorText": "NS_ERROR_ABORT",
    "isBlocked": false,
    "navigation": null,
    "redirectCount": 0,
    "request": {
      "method": "GET",
      "request": "b9e201af-6475-4bea-a174-51a8290f8087",
      "url": "https://example.com/api/items"
    },
    "timestamp": 1792058890157
  }
}
```

Auf der Seite wird der Aufruf von `fetch()` für `/api/items` mit einem `TypeError` zurückgewiesen.

### Eine Anfrage nach Beginn der Antwort scheitern lassen

Angenommen, Sie verwenden dieselbe Verbindung, Sitzung, dieselben Abonnements und den zweiten Intercept wie im ersten Beispiel. Die Seite fordert den Warenkorb mit `fetch()` an, und der Server antwortet.
Wenn die Antwort-Header eintreffen, blockiert der Browser die Anfrage und sendet das folgende Ereignis (nur einige Felder sind dargestellt):

```json
{
  "type": "event",
  "method": "network.responseStarted",
  "params": {
    "context": "93ee5bd6-d256-4608-a002-9a8995cc0e5f",
    "intercepts": ["ecc57375-44cc-46f8-abfd-f3f1c5489f71"],
    "isBlocked": true,
    "navigation": null,
    "redirectCount": 0,
    "request": {
      "method": "GET",
      "request": "37cf22b4-f399-4450-828d-d54fce56004e",
      "url": "https://example.com/api/cart"
    },
    "response": {
      "status": 200,
      "statusText": "OK",
      "url": "https://example.com/api/cart"
    },
    "timestamp": 1792058890161
  }
}
```

Obwohl der Server bereits geantwortet hat, können Sie die Anfrage scheitern lassen.
Senden Sie die folgende Nachricht und verwenden Sie dabei die Anfrage-ID aus dem Ereignis `network.responseStarted`:

```json
{
  "id": 2,
  "method": "network.failRequest",
  "params": {
    "request": "37cf22b4-f399-4450-828d-d54fce56004e"
  }
}
```

Der Browser bestätigt, dass der Befehl erfolgreich war, und antwortet mit einem leeren `result`-Objekt.
Er verwirft die Antwort des Servers und sendet für die Anfrage ein Ereignis [`network.fetchError`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/fetchError).
Der Aufruf von `fetch()` für `/api/cart` auf der Seite wird wie im ersten Beispiel mit einem `TypeError` zurückgewiesen.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Befehl [`network.addIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/addIntercept)
- Befehl [`network.continueRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/continueRequest)
- Ereignis [`network.fetchError`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/fetchError)
