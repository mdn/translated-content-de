---
title: Befehl `network.continueRequest`
short-title: continueRequest
slug: Web/WebDriver/Reference/BiDi/Modules/network/continueRequest
l10n:
  sourceCommit: f264f416489b3327a0a0df6da52f634efc4b2973
---

Der [Befehl](/de/docs/Web/WebDriver/Reference/BiDi/Modules#commands) `network.continueRequest` des Moduls [`network`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network) setzt eine Anfrage fort, die einem [Intercept](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network#intercepts) entsprach und vom Browser vor dem Senden blockiert wurde.
Der Client kann vor dem Fortsetzen die URL, die Methode, die Header, die Cookies oder den Body der Anfrage ändern.

## Syntax

```json-nolint
/* With required parameters */
{
  "method": "network.continueRequest",
  "params": {
    "request": "b9e201af-6475-4bea-a174-51a8290f8087"
  }
}

/* With required and optional parameters */
{
  "method": "network.continueRequest",
  "params": {
    "body": {
      "type": "string",
      "value": "{\"name\":\"Mug\"}"
    },
    "cookies": [
      {
        "name": "theme",
        "value": {
          "type": "string",
          "value": "light"
        }
      }
    ],
    "headers": [
      {
        "name": "Content-Type",
        "value": {
          "type": "string",
          "value": "application/json"
        }
      }
    ],
    "method": "POST",
    "request": "b9e201af-6475-4bea-a174-51a8290f8087",
    "url": "https://example.com/api/v2/items"
  }
}
```

### Parameter

Das Feld `params` enthält:

- `body` {{optional_inline}}
  - : Ein Objekt, das den Body angibt, der anstelle des ursprünglichen Anfrage-Bodys gesendet werden soll.
    Es enthält die folgenden Felder:
    - `type`
      - : Ein String, der angibt, wie der Body kodiert ist.
        Er kann einen der folgenden Werte haben:
        - `base64`: Der Wert besteht aus {{Glossary("Base64", "Base64")}}-kodierten Bytes.
        - `string`: Der Wert ist Text, den der Browser als {{Glossary("UTF-8", "UTF-8")}}-kodierte Bytes sendet.
    - `value`
      - : Ein String, der den Body in der durch das Feld [`type`](#type) angegebenen Kodierung enthält.
- `cookies` {{optional_inline}}
  - : Ein Array von Objekten, die jeweils ein mit der Anfrage zu sendendes Cookie angeben.
    Die Cookies ersetzen den Wert des {{HTTPHeader("Cookie")}}-Headers der Anfrage oder werden in einem neuen `Cookie`-Header gesendet, wenn die Anfrage keinen solchen Header hat.
    Sie ändern nicht die Cookies, die der Browser speichert.

    Jedes Objekt enthält die folgenden Felder:
    - `name`
      - : Ein String, der den Namen des Cookies enthält.
    - `value`
      - : Ein Objekt, das den Wert des Cookies angibt.
        Es enthält die folgenden Felder:
        - `type`
          - : Ein String, der angibt, wie der Cookie-Wert kodiert ist.
            Er kann einen der folgenden Werte haben:
            - `base64`: Der Wert besteht aus {{Glossary("Base64", "Base64")}}-kodierten Bytes.
            - `string`: Der Wert ist Text, den der Browser als {{Glossary("UTF-8", "UTF-8")}}-kodierte Bytes sendet.
        - `value`
          - : Ein String, der den Cookie-Wert in der durch das Feld [`type`](#type_2) angegebenen Kodierung enthält.
- `headers` {{optional_inline}}
  - : Ein Array von Objekten, die jeweils einen mit der Anfrage zu sendenden Header angeben.
    Das Array ersetzt die vorhandenen Header der Anfrage.
    Der Browser sendet einen Header möglicherweise nicht, wenn Sie ihn aus dem Array weglassen.
    Um einen Header hinzuzufügen oder zu ändern, verwenden Sie zunächst das Array `headers` aus dem Objekt `request` des Ereignisses [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent) und senden Sie es mit Ihren Änderungen.

    Jedes Objekt enthält die folgenden Felder:
    - `name`
      - : Ein String, der den Header-Namen enthält, beispielsweise `X-Test-Run`.
        Er muss ein gültiger Name für einen [HTTP-Header](/de/docs/Web/HTTP/Reference/Headers) sein.
    - `value`
      - : Ein Objekt, das den Header-Wert angibt.
        Es enthält die folgenden Felder:
        - `type`
          - : Ein String, der angibt, wie der Header-Wert kodiert ist.
            Er kann einen der folgenden Werte haben:
            - `base64`: Der Wert besteht aus {{Glossary("Base64", "Base64")}}-kodierten Bytes.
            - `string`: Der Wert ist Text, den der Browser als {{Glossary("UTF-8", "UTF-8")}}-kodierte Bytes sendet.
        - `value`
          - : Ein String, der den Header-Wert in der durch das Feld [`type`](#type_3) angegebenen Kodierung enthält.
            Der dekodierte Header-Wert darf weder Zeilenumbrüche noch Nullzeichen enthalten; außerdem darf er weder mit einem Leerzeichen oder Tabulator beginnen noch damit enden.
- `method` {{optional_inline}}
  - : Ein String, der die [HTTP-Anfragemethode](/de/docs/Web/HTTP/Reference/Methods) enthält, die anstelle der ursprünglichen Anfragemethode verwendet werden soll, beispielsweise `POST`.
    Er muss ein gültiger HTTP-Methodenname sein.
- `request`
  - : Ein String, der die ID der blockierten [Anfrage](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network#requests) enthält.
    Anfrage-IDs stehen im Feld `request` des Objekts `request` in [`network`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network#events)-Ereignissen, beispielsweise in `network.beforeRequestSent`.
- `url` {{optional_inline}}
  - : Ein String, der die absolute URL enthält, welche die ursprüngliche URL der Anfrage ersetzen soll.

### Rückgabewert

Das Feld `result` in der Antwort ist ein leeres Objekt (`{}`).

### Fehler

- [`invalid argument`](/de/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : Wird in einem der folgenden Fälle ausgelöst:
    - Ein erforderlicher Parameter fehlt oder ein Parameter hat einen ungültigen Typ.
    - Das Feld `type` im Objekt `body` oder im Objekt `value` eines Cookies oder Headers ist weder `base64` noch `string`.
    - Die Anfrage ist in einer anderen Phase als `beforeRequestSent` blockiert.
    - `url` ist keine gültige absolute URL.
    - `method` ist ungültig.
    - Ein Header-Name in `headers` ist ungültig.
    - Ein Header-Wert in `headers` ist ungültig.
- `no such request`
  - : In der Sitzung wurde keine blockierte Anfrage mit der in `request` angegebenen ID gefunden, beispielsweise weil die Anfrage bereits fortgesetzt wurde.

## Beschreibung

Verwenden Sie `network.continueRequest` für eine Anfrage, die in der Phase `beforeRequestSent` blockiert wurde. In diesem Fall hat ihr Ereignis `network.beforeRequestSent` für `isBlocked` den Wert `true`.
Für eine Anfrage, die nach Beginn der Antwort oder bei einer Authentifizierungsanforderung des Servers blockiert wurde, verwenden Sie die anderen unter [Intercept-Phasen](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network#intercept_phases) aufgeführten Befehle.

### Umgang mit Befehlsfehlern

Wenn der Befehl einen anderen Fehler als `no such request` zurückgibt, bleibt die Anfrage blockiert.
Die vor dem Fehler verarbeiteten Parameter könnten die Anfrage bereits geändert haben.

Senden Sie `network.continueRequest` erneut oder beenden Sie die Anfrage mit [`network.failRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/failRequest) oder [`network.provideResponse`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/provideResponse).

### Ändern der Anfrage

Der Browser wendet die Änderungen an, bevor er die Anfrage sendet. Der Server erhält daher die geänderte Anfrage.
Geben Sie nur die Parameter an, die Sie ändern möchten; der Browser lässt den Rest der Anfrage unverändert.
Um beispielsweise nur die URL zu ändern, senden Sie `url` ohne `headers`.

> [!NOTE]
> Das Array `headers` wird nicht mit den Headern der Anfrage zusammengeführt, sondern ersetzt sie vollständig.
> Um einen Header hinzuzufügen oder zu ändern, senden Sie jeden Header mit, den die Anfrage behalten soll, wie unter [Hinzufügen eines Headers zu einer Anfrage](#hinzufügen_eines_headers_zu_einer_anfrage) gezeigt.

Eine geänderte `url` ist keine Weiterleitung: Der Browser sendet kein neues Ereignis `network.beforeRequestSent`, das Feld `redirectCount` in späteren Ereignissen der Anfrage ändert sich nicht, und ein auf diese Weise geladenes Dokument behält die ursprüngliche URL als seinen Standort.
Das Feld `url` im Objekt `request` späterer Ereignisse, beispielsweise [`network.responseStarted`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/responseStarted), enthält die neue URL.

## Beispiele

### Hinzufügen eines Headers zu einer Anfrage

Es wird vorausgesetzt, dass Sie über eine [WebDriver-BiDi-Verbindung](/de/docs/Web/WebDriver/How_to/Create_BiDi_connection), eine [aktive Sitzung](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) und ein [Abonnement](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe) für [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent) verfügen.

Außerdem wird vorausgesetzt, dass Sie mit [`network.addIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/addIntercept) einen Intercept für die Phase `beforeRequestSent` hinzugefügt haben.
Der Intercept erfasst Anfragen an `https://example.com/echo` und `https://example.com/api/items`.

Angenommen, der Browser hat für die Website ein Cookie `theme=dark`, und die Seite ruft `fetch("/echo", { headers: { "X-Debug": "1" } })` auf.
Der Browser blockiert die Anfrage und sendet ein Ereignis `network.beforeRequestSent`.
Das Objekt `request` des Ereignisses enthält die Anfrage-ID in seinem Feld `request` und die verfügbaren Header in seinem Array `headers`.

Senden Sie die folgende Nachricht mit der Anfrage-ID aus dem Ereignis, um die Anfrage mit diesen Headern und einem am Ende hinzugefügten Header `X-Test-Run` fortzusetzen:

```json
{
  "id": 1,
  "method": "network.continueRequest",
  "params": {
    "headers": [
      { "name": "Host", "value": { "type": "string", "value": "example.com" } },
      {
        "name": "User-Agent",
        "value": {
          "type": "string",
          "value": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:159.0) Gecko/20100101 Firefox/159.0"
        }
      },
      { "name": "Accept", "value": { "type": "string", "value": "*/*" } },
      {
        "name": "Accept-Language",
        "value": { "type": "string", "value": "en-US,en;q=0.9" }
      },
      {
        "name": "Accept-Encoding",
        "value": { "type": "string", "value": "gzip, deflate, br, zstd" }
      },
      {
        "name": "Referer",
        "value": { "type": "string", "value": "https://example.com/" }
      },
      { "name": "X-Debug", "value": { "type": "string", "value": "1" } },
      {
        "name": "Connection",
        "value": { "type": "string", "value": "keep-alive" }
      },
      {
        "name": "Cookie",
        "value": { "type": "string", "value": "theme=dark" }
      },
      {
        "name": "Sec-Fetch-Dest",
        "value": { "type": "string", "value": "empty" }
      },
      {
        "name": "Sec-Fetch-Mode",
        "value": { "type": "string", "value": "cors" }
      },
      {
        "name": "Sec-Fetch-Site",
        "value": { "type": "string", "value": "same-origin" }
      },
      {
        "name": "X-Test-Run",
        "value": { "type": "string", "value": "checkout-flow" }
      }
    ],
    "request": "b9e201af-6475-4bea-a174-51a8290f8087"
  }
}
```

Der Browser antwortet mit einem leeren Objekt `result`:

```json
{
  "id": 1,
  "type": "success",
  "result": {}
}
```

Der Server erhält die Anfrage mit allen ursprünglichen Headern und `X-Test-Run: checkout-flow`.
Wenn `headers` nur den Header `X-Test-Run` enthalten hätte, wäre die Anfrage ohne den Header `X-Debug` der Seite und ohne weitere Header aus der Liste, beispielsweise `Accept`, gesendet worden.

### Ändern der mit einer Anfrage gesendeten Cookies

Verwenden Sie dieselbe Verbindung, Sitzung, dasselbe Abonnement und denselben Intercept wie im ersten Beispiel.
Angenommen, die Seite hat ein Cookie `theme=dark`, und Sie möchten prüfen, wie der Server auf eine Anfrage mit anderen Cookies antwortet, ohne die im Browser gespeicherten Cookies zu ändern.

Wenn der Browser die nächste Anfrage der Seite an `/echo` blockiert und ein Ereignis [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent) mit der Anfrage-ID sendet, senden Sie die folgende Nachricht, um die Cookies der Anfrage zu ersetzen:

```json
{
  "id": 2,
  "method": "network.continueRequest",
  "params": {
    "cookies": [
      {
        "name": "theme",
        "value": {
          "type": "string",
          "value": "light"
        }
      },
      {
        "name": "currency",
        "value": {
          "type": "string",
          "value": "EUR"
        }
      }
    ],
    "request": "37cf22b4-f399-4450-828d-d54fce56004e"
  }
}
```

Der Browser antwortet mit einem leeren Objekt `result`:

```json
{
  "id": 2,
  "type": "success",
  "result": {}
}
```

Die Anfrage wird mit dem Header `Cookie: theme=light;currency=EUR` gesendet.
Der Wert von [`document.cookie`](/de/docs/Web/API/Document/cookie) der Seite bleibt `theme=dark`.

### Ändern des Bodys einer Anfrage

Verwenden Sie dieselbe Verbindung, Sitzung, dasselbe Abonnement und denselben Intercept wie im ersten Beispiel.
Angenommen, die Seite fügt einer Liste ein Element hinzu, indem sie `{"name":"Pen"}` in einer `POST`-Anfrage an `https://example.com/api/items` sendet, und Sie möchten den Server mit einem anderen Elementnamen testen.

Wenn der Browser die Anfrage blockiert und ein Ereignis [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent) mit der Anfrage-ID sendet, senden Sie die folgende Nachricht, um den Body der Anfrage zu ersetzen:

```json
{
  "id": 3,
  "method": "network.continueRequest",
  "params": {
    "body": {
      "type": "string",
      "value": "{\"name\":\"Mug\"}"
    },
    "request": "ef49027d-aa97-44e4-bbe6-6ff8dbaa0c97"
  }
}
```

Der Browser antwortet mit einem leeren Objekt `result`:

```json
{
  "id": 3,
  "type": "success",
  "result": {}
}
```

Der Server erhält `{"name":"Mug"}`, und der Aufruf `fetch()` der Seite erhält die Antwort des Servers für dieses Element.

### Laden einer anderen URL bei einer Navigation

Es wird vorausgesetzt, dass Sie dieselbe Verbindung, Sitzung und dasselbe Abonnement wie im ersten Beispiel verwenden und zusätzlich ein Abonnement für [`network.responseStarted`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/responseStarted) haben.

Angenommen, Sie möchten eine neue Version einer Checkout-Seite testen, die unter `https://example.com/new-checkout` bereitgestellt wird, ohne die Links zu ändern, die auf `https://example.com/checkout` verweisen.
Sie fügen mit [`network.addIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/addIntercept) einen Intercept für `https://example.com/checkout` in der Phase `beforeRequestSent` hinzu. Der Befehl gibt die Intercept-ID zurück.
Anschließend navigieren Sie mit [`browsingContext.navigate`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/navigate) den Tab zu dieser URL.

Der Browser blockiert die Anfrage und sendet das folgende Ereignis (nur einige Felder sind dargestellt):

```json
{
  "type": "event",
  "method": "network.beforeRequestSent",
  "params": {
    "context": "93ee5bd6-d256-4608-a002-9a8995cc0e5f",
    "intercepts": ["ecc57375-44cc-46f8-abfd-f3f1c5489f71"],
    "isBlocked": true,
    "navigation": "a1b2c3d4-5678-90ab-cdef-1234567890ab",
    "redirectCount": 0,
    "request": {
      "method": "GET",
      "request": "9d004add-4652-4dd9-9fe7-362dbd1c39ac",
      "url": "https://example.com/checkout"
    },
    "timestamp": 1792059259636
  }
}
```

Senden Sie die folgende Nachricht mit der Anfrage-ID aus dem Ereignis `network.beforeRequestSent`, um stattdessen die neue Seite zu laden:

```json
{
  "id": 6,
  "method": "network.continueRequest",
  "params": {
    "request": "9d004add-4652-4dd9-9fe7-362dbd1c39ac",
    "url": "https://example.com/new-checkout"
  }
}
```

Der Browser antwortet mit einem leeren Objekt `result`:

```json
{
  "id": 6,
  "type": "success",
  "result": {}
}
```

Der Browser ruft `https://example.com/new-checkout` ab und sendet das folgende Ereignis mit der neuen URL und demselben Wert für `redirectCount` (nur einige Felder sind dargestellt):

```json
{
  "type": "event",
  "method": "network.responseStarted",
  "params": {
    "context": "93ee5bd6-d256-4608-a002-9a8995cc0e5f",
    "isBlocked": false,
    "navigation": "a1b2c3d4-5678-90ab-cdef-1234567890ab",
    "redirectCount": 0,
    "request": {
      "method": "GET",
      "request": "9d004add-4652-4dd9-9fe7-362dbd1c39ac",
      "url": "https://example.com/new-checkout"
    },
    "response": {
      "status": 200,
      "statusText": "OK",
      "url": "https://example.com/new-checkout"
    },
    "timestamp": 1792059259639
  }
}
```

Der Tab zeigt die neue Seite an, aber seine URL bleibt `https://example.com/checkout`.
Auch das Feld `url` in der Antwort auf `browsingContext.navigate` enthält die ursprüngliche URL.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Befehl [`network.addIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/addIntercept)
- Befehl [`network.failRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/failRequest)
- Ereignis [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent)
- Befehl [`network.setExtraHeaders`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/setExtraHeaders)
