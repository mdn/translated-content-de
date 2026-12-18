---
title: Befehl `network.removeIntercept`
short-title: removeIntercept
slug: Web/WebDriver/Reference/BiDi/Modules/network/removeIntercept
l10n:
  sourceCommit: f264f416489b3327a0a0df6da52f634efc4b2973
---

Der [Befehl](/de/docs/Web/WebDriver/Reference/BiDi/Modules#commands) `network.removeIntercept` des Moduls [`network`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network) entfernt einen [Intercept](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network#intercepts), der mit [`network.addIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/addIntercept) zur Sitzung hinzugefügt wurde.

## Syntax

```json-nolint
{
  "method": "network.removeIntercept",
  "params": {
    "intercept": "7a721ad7-7a58-4b0c-b4c0-d7d80051cd25"
  }
}
```

### Parameter

Das Feld `params` enthält:

- `intercept`
  - : Eine Zeichenfolge mit der ID des zu entfernenden [Intercepts](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network#intercepts).
    Intercept-IDs werden vom Befehl [`network.addIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/addIntercept) zurückgegeben.

### Rückgabewert

Das Feld `result` in der Antwort ist ein leeres Objekt (`{}`).

### Fehler

- [`invalid argument`](/de/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : Ein erforderlicher Parameter fehlt oder hat einen ungültigen Typ.
- `no such intercept`
  - : In der Sitzung wurde kein Intercept mit der in `intercept` angegebenen ID gefunden, beispielsweise weil er bereits entfernt wurde.

## Beschreibung

Nachdem der Client einen Intercept aus einer Sitzung entfernt hat, prüft der Browser Anfragen nicht mehr anhand dieses Intercepts.
Das Entfernen eines Intercepts wirkt sich nicht auf Anfragen aus, die der Browser bereits mithilfe dieses Intercepts blockiert hat.
Sie bleiben in ihrer aktuellen Phase blockiert, bis der Client sie mit einem in dieser Phase verfügbaren Befehl wie [`network.continueRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/continueRequest) oder [`network.failRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/failRequest) fortsetzt oder beendet, oder bis die Sitzung endet.
Der Browser verwendet den entfernten Intercept nicht mehr, um neue Anfragen oder laufende Anfragen in späteren Phasen zu blockieren.

Intercepts gehören zu der Sitzung, in der sie hinzugefügt wurden. Daher kann nur diese Sitzung sie entfernen.
Wenn die Sitzung endet, entfernt der Browser ihre Intercepts und setzt alle Anfragen fort, die in dieser Sitzung noch blockiert sind.

## Beispiele

### Einen Intercept entfernen

Angenommen, Sie haben eine [WebDriver-BiDi-Verbindung](/de/docs/Web/WebDriver/How_to/Create_BiDi_connection), eine [aktive Sitzung](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) und ein [Abonnement](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe) für [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent) und [`network.responseStarted`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/responseStarted).

Angenommen, Sie haben mit [`network.addIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/addIntercept) einen Intercept für `https://example.com/api/items` hinzugefügt und die Intercept-ID zurückerhalten.
Nun möchten Sie, dass neue Anfragen an diese URL fortgesetzt werden.
Senden Sie die folgende Nachricht, um den Intercept zu entfernen:

```json
{
  "id": 1,
  "method": "network.removeIntercept",
  "params": {
    "intercept": "7a721ad7-7a58-4b0c-b4c0-d7d80051cd25"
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

Ab diesem Zeitpunkt werden Anfragen an `https://example.com/api/items` nicht mehr blockiert, und in ihren `network.beforeRequestSent`-Ereignissen ist `isBlocked` auf `false` gesetzt (es werden nur einige Felder gezeigt):

```json
{
  "type": "event",
  "method": "network.beforeRequestSent",
  "params": {
    "context": "93ee5bd6-d256-4608-a002-9a8995cc0e5f",
    "isBlocked": false,
    "navigation": null,
    "redirectCount": 0,
    "request": {
      "method": "GET",
      "request": "b9e201af-6475-4bea-a174-51a8290f8087",
      "url": "https://example.com/api/items"
    },
    "timestamp": 1792058630153
  }
}
```

### Einen Intercept entfernen, während eine Anfrage blockiert ist

Angenommen, Sie haben mit derselben Verbindung, Sitzung und denselben Abonnements wie im ersten Beispiel einen weiteren Intercept mit [`network.addIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/addIntercept) hinzugefügt und dessen Intercept-ID zurückerhalten.
Dieser Intercept deckte sowohl die Phase `beforeRequestSent` als auch die Phase `responseStarted` ab.
Der Browser blockierte eine passende Anfrage und löste ein [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent)-Ereignis aus, das die Anfrage-ID enthielt.

Entfernen Sie nun mit `network.removeIntercept` den Intercept, den Sie in diesem Beispiel hinzugefügt haben.
Nach dem Entfernen des Intercepts bleibt die Anfrage blockiert. Die Seite wartet daher weiterhin auf die Antwort.
Senden Sie die folgende Nachricht, um die Anfrage fortzusetzen:

```json
{
  "id": 3,
  "method": "network.continueRequest",
  "params": {
    "request": "37cf22b4-f399-4450-828d-d54fce56004e"
  }
}
```

Der Browser antwortet mit einem leeren `result`-Objekt:

```json
{
  "id": 3,
  "type": "success",
  "result": {}
}
```

Der Browser sendet die fortgesetzte Anfrage.
Wenn die Antwort-Header eintreffen, ist im [`network.responseStarted`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/responseStarted)-Ereignis `isBlocked` auf `false` gesetzt, da der Browser den entfernten Intercept nicht mehr verwendet, um die Anfrage in dieser Phase zu blockieren (es werden nur einige Felder gezeigt):

```json
{
  "type": "event",
  "method": "network.responseStarted",
  "params": {
    "context": "93ee5bd6-d256-4608-a002-9a8995cc0e5f",
    "isBlocked": false,
    "navigation": null,
    "redirectCount": 0,
    "request": {
      "method": "GET",
      "request": "37cf22b4-f399-4450-828d-d54fce56004e",
      "url": "https://example.com/api/items"
    },
    "response": {
      "status": 200,
      "statusText": "OK",
      "url": "https://example.com/api/items"
    },
    "timestamp": 1792058631163
  }
}
```

### Einen nicht vorhandenen Intercept entfernen

Angenommen, Sie senden über dieselbe Verbindung und Sitzung wie im ersten Beispiel erneut `network.removeIntercept` mit der ID des Intercepts, den Sie im zweiten Beispiel entfernt haben.
Der Browser antwortet mit einem Fehler:

```json
{
  "type": "error",
  "id": 4,
  "error": "no such intercept",
  "message": "Network intercept with id ecc57375-44cc-46f8-abfd-f3f1c5489f71 not found",
  "stacktrace": ""
}
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Befehl [`network.addIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/addIntercept)
- Befehl [`network.continueRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/continueRequest)
- Befehl [`network.failRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/failRequest)
- Befehl [`session.end`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/end)
