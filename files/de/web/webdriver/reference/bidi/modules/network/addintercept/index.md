---
title: "`network.addIntercept`-Befehl"
short-title: addIntercept
slug: Web/WebDriver/Reference/BiDi/Modules/network/addIntercept
l10n:
  sourceCommit: f264f416489b3327a0a0df6da52f634efc4b2973
---

Der [Befehl](/de/docs/Web/WebDriver/Reference/BiDi/Modules#commands) `network.addIntercept` des Moduls [`network`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network) fügt einen [Intercept](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network#intercepts) hinzu. Das ist eine Regel, anhand derer der Browser passende Anfragen in bestimmten Phasen blockiert.

## Syntax

```json-nolint
/* With required parameters */
{
  "method": "network.addIntercept",
  "params": {
    "phases": ["beforeRequestSent"]
  }
}

/* With required and optional parameters */
{
  "method": "network.addIntercept",
  "params": {
    "contexts": ["93ee5bd6-d256-4608-a002-9a8995cc0e5f"],
    "phases": ["beforeRequestSent"],
    "urlPatterns": [
      {
        "type": "pattern",
        "pathname": "/api/items"
      }
    ]
  }
}
```

### Parameter

Das Feld `params` enthält:

- `contexts` {{optional_inline}}
  - : Ein Array mit einer oder mehreren Kontext-ID-Zeichenfolgen. Jede bezeichnet einen [Top-Level-Kontext](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#top-level_context), dessen Anfragen dem Intercept entsprechen können.
    Auch Anfragen aus untergeordneten Kontexten dieser Top-Level-Kontexte, etwa aus iframes, können ihm entsprechen.
    Kontext-IDs werden von Befehlen wie [`browsingContext.getTree`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree) zurückgegeben.

    Wenn das Feld nicht angegeben ist, können Anfragen unabhängig vom Kontext dem Intercept entsprechen.

- `phases`
  - : Ein Array mit einer oder mehreren Zeichenfolgen, die angeben, in welchen Phasen der Intercept eine Anfrage blockieren kann.
    Jeder Wert kann einer der folgenden sein:
    - `authRequired`: Der Browser blockiert die Anfrage, wenn der Server eine Authentifizierung verlangt.
      Zu diesem Zeitpunkt löst der Browser das Ereignis [`network.authRequired`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/authRequired) aus.
    - `beforeRequestSent`: Der Browser blockiert die Anfrage, bevor er sie sendet.
      Zu diesem Zeitpunkt löst der Browser das Ereignis [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent) aus.
    - `responseStarted`: Der Browser blockiert die Anfrage, nachdem er die Antwort-Header empfangen hat.
      Zu diesem Zeitpunkt löst der Browser das Ereignis [`network.responseStarted`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/responseStarted) aus.
- `urlPatterns` {{optional_inline}}
  - : Ein Array von Objekten, die jeweils ein Muster angeben, mit dem Anfrage-URLs verglichen werden.
    Der Intercept erfasst eine Anfrage, wenn ihre URL einem der Muster entspricht.
    Wenn das Feld nicht angegeben oder das Array leer ist, erfasst der Intercept jede URL.

    Jedes Objekt enthält ein Feld [`type`](#type), das bestimmt, welche weiteren Felder das Objekt enthalten kann:
    - `hostname` {{optional_inline}}
      - : Eine Zeichenfolge mit dem abzugleichenden Hostnamen, beispielsweise `example.com`.
        Sie darf nicht leer sein, weder `/`, `?` noch `#` enthalten und außerhalb eckiger Klammern kein `:` enthalten; ein Port kann daher nicht angegeben werden.
        Das Feld darf nicht angegeben werden, wenn [`protocol`](#protocol) den Wert `file` hat.
        Dieses Feld gilt, wenn [`type`](#type) den Wert `pattern` hat.
    - `pathname` {{optional_inline}}
      - : Eine Zeichenfolge mit dem abzugleichenden Pfad, beispielsweise `/api/items`.
        Sie darf weder `?` noch `#` enthalten.
        Dieses Feld gilt, wenn [`type`](#type) den Wert `pattern` hat.
    - `pattern`
      - : Eine Zeichenfolge mit der abzugleichenden URL, beispielsweise `https://example.com/api/items`.
        Sie muss eine absolute URL sein.
        Eine Anfrage entspricht nur dann, wenn ihre URL dasselbe Protokoll, denselben Host, Port, Pfad und dieselbe Abfrage hat.
        Dieses Feld ist erforderlich, wenn [`type`](#type) den Wert `string` hat.
    - `port` {{optional_inline}}
      - : Eine Zeichenfolge mit dem abzugleichenden Port, beispielsweise `8080`.
        Sie darf nur Ziffern enthalten und nicht leer sein.
        Dieses Feld gilt, wenn [`type`](#type) den Wert `pattern` hat.
    - `protocol` {{optional_inline}}
      - : Eine Zeichenfolge mit dem abzugleichenden URL-Schema ohne Doppelpunkt, beispielsweise `https`.
        Sie darf nur ASCII-Buchstaben, Ziffern, `+`, `-` und `.` enthalten und nicht leer sein.
        Dieses Feld gilt, wenn [`type`](#type) den Wert `pattern` hat.
    - `search` {{optional_inline}}
      - : Eine Zeichenfolge mit der abzugleichenden Abfrage, mit oder ohne vorangestelltes `?`, beispielsweise `page=2`.
        Sie darf kein `#` enthalten.
        Dieses Feld gilt, wenn [`type`](#type) den Wert `pattern` hat.
    - `type`
      - : Eine Zeichenfolge, die angibt, wie das Muster geschrieben ist.
        Sie kann einen der folgenden Werte annehmen:
        - `pattern`: Das Muster ist auf die Felder [`hostname`](#hostname), [`pathname`](#pathname), [`port`](#port), [`protocol`](#protocol) und [`search`](#search) verteilt.
          Eine Anfrage entspricht dem Muster, wenn ihre URL jedem angegebenen Feld entspricht; ein nicht angegebenes Feld lässt jeden Wert zu.
        - `string`: Das Muster ist eine URL im Feld [`pattern`](#pattern).

    In jedem Feld müssen die Zeichen `(`, `)`, `*`, `{` und `}` mit einem Backslash (`\`) maskiert werden, der in JSON als `\\` geschrieben wird.
    Es gibt keine Platzhalter.
    Ein maskiertes `*` entspricht einem tatsächlichen Sternchen.
    Beispielsweise entspricht `"pathname": "/api/items\\*"` dem Pfad `/api/items*`.

### Rückgabewert

Das Objekt `result` in der Antwort enthält das folgende Feld:

- `intercept`
  - : Eine Zeichenfolge mit der ID des [Intercepts](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network#intercepts).
    Wenn der Browser eine Anfrage blockiert, die dem Intercept entspricht, enthält das zugehörige [Netzwerkereignis](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network#events) diese ID in seinem Feld `intercepts`.
    Verwenden Sie diese ID mit dem Befehl [`network.removeIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/removeIntercept), um den Intercept zu entfernen.

### Fehler

- [`invalid argument`](/de/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : Wird in einem der folgenden Fälle ausgelöst:
    - Ein erforderlicher Parameter fehlt oder ein Parameter hat einen ungültigen Typ.
    - `phases` ist leer.
    - Ein Wert in `phases` ist weder `authRequired` noch `beforeRequestSent` oder `responseStarted`.
    - `contexts` ist angegeben, aber leer.
    - Ein in `contexts` angegebener Kontext ist kein Top-Level-Kontext.
    - Ein URL-Muster ist ungültig, beispielsweise ein `pattern`, das keine absolute URL ist, ein Feld mit einem nicht maskierten `(`, `)`, `*`, `{` oder `}`, ein `hostname`, der einen Port enthält, oder ein `hostname` mit dem Protokoll `file`.
- `no such frame`
  - : Es wurde kein Kontext mit einer der in `contexts` angegebenen IDs gefunden.

## Beschreibung

Der Client fügt seiner Sitzung einen Intercept hinzu, um die Kriterien festzulegen, anhand derer der Browser Anfragen abgleicht.
Der Browser kann beliebig viele passende Anfragen in den für den Intercept angegebenen Phasen blockieren.
Je nach Phase kann der Client eine blockierte Anfrage fortsetzen, die Anfrage oder ihre Antwort vor dem Fortsetzen ändern oder die Anfrage fehlschlagen lassen.

### Bedingungen für das Blockieren von Anfragen

Eine Anfrage entspricht dem Intercept, wenn alle folgenden Bedingungen erfüllt sind:

- Die Anfrage erreicht eine der unter [`phases`](#phases) angegebenen Phasen.
- Die Anfrage-URL entspricht einem der unter [`urlPatterns`](#urlpatterns) angegebenen Muster.
  Wenn für den Intercept keine URL-Muster definiert sind, kann jede URL entsprechen.
- Die Anfrage stammt aus einem der unter [`contexts`](#contexts) angegebenen Kontexte oder aus einem untergeordneten Kontext.
  Wenn für den Intercept keine `contexts` angegeben sind, kann die Anfrage unabhängig vom Kontext entsprechen.

Der Browser blockiert eine passende Anfrage nur, wenn die Sitzung für den Empfang des Ereignisses für diese Phase aus dem Kontext der Anfrage [abonniert](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe) ist.
Um beispielsweise eine Anfrage in der Phase `beforeRequestSent` zu blockieren, muss die Sitzung das Ereignis `network.beforeRequestSent` abonniert haben.
Durch das Hinzufügen eines Intercepts abonniert die Sitzung kein Ereignis.
Ohne dieses Abonnement blockiert der Browser die Anfrage nicht.

Ein Muster vom Typ `string` entspricht nur URLs mit demselben Protokoll, Host, Port, Pfad und derselben Abfrage.
Beispielsweise entspricht `https://example.com/api/items` nicht `https://example.com/api/items?page=2`.
Um einen Pfad mit beliebiger Abfragezeichenfolge abzugleichen, verwenden Sie ein URL-Muster vom Typ `pattern` ohne das Feld `search`.
Ein Muster, das nur `pathname` angibt, entspricht diesem Pfad auf jedem Host, wie im [zweiten Beispiel](#anfragen_für_einen_pfad_in_einem_tab_blockieren) gezeigt.

### Umgang mit blockierten Anfragen

Wenn der Browser eine passende Anfrage blockiert, hat das Ereignis für diese Phase im Feld `isBlocked` den Wert `true`. Sein Feld `intercepts` enthält die IDs der passenden Intercepts.
Der Browser setzt die Anfrage erst fort, wenn der Client einen der Befehle für diese Phase sendet oder die Sitzung endet.
In der Phase `beforeRequestSent` gehören dazu beispielsweise [`network.continueRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/continueRequest) und [`network.failRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/failRequest).
Im Abschnitt [Intercepts](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network#intercepts) finden Sie die Befehle, mit denen eine Anfrage in den jeweiligen Phasen fortgesetzt werden kann.
Wenn mehr als ein Intercept passt, genügt ein Befehl, um die Anfrage fortzusetzen.

Ein Intercept gehört zu der Sitzung, die ihn hinzufügt.
Er bleibt wirksam, bis er durch den Befehl [`network.removeIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/removeIntercept) entfernt wird oder die Sitzung endet.
Wenn die Sitzung endet, setzt der Browser alle von ihr blockierten Anfragen fort.

## Beispiele

### Anfragen für eine URL blockieren

Angenommen, Sie verfügen über eine [WebDriver-BiDi-Verbindung](/de/docs/Web/WebDriver/How_to/Create_BiDi_connection), eine [aktive Sitzung](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) und ein [Abonnement](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe) für [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent).

Nehmen Sie außerdem an, dass ein Tab mit der zu testenden Seite geöffnet ist.
Dessen Kontext-ID haben Sie mit [`browsingContext.getTree`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree) ermittelt.

Angenommen, die Seite lädt mit [`fetch()`](/de/docs/Web/API/Window/fetch) eine Liste von Einträgen von `https://example.com/api/items`, und Sie möchten die Anfrage zurückhalten, während Sie prüfen, wie die Seite vor dem Eintreffen der Liste aussieht.
Senden Sie die folgende Nachricht, um einen Intercept hinzuzufügen, der Anfragen für diese URL blockiert, bevor der Browser sie sendet (Phase [`beforeRequestSent`](#phases)):

```json
{
  "id": 1,
  "method": "network.addIntercept",
  "params": {
    "phases": ["beforeRequestSent"],
    "urlPatterns": [
      {
        "type": "string",
        "pattern": "https://example.com/api/items"
      }
    ]
  }
}
```

Der Browser bestätigt, dass er den Intercept hinzugefügt hat, und antwortet mit dessen ID:

```json
{
  "id": 1,
  "type": "success",
  "result": {
    "intercept": "7a721ad7-7a58-4b0c-b4c0-d7d80051cd25"
  }
}
```

Wenn der Intercept aktiv ist, blockiert der Browser die Anfrage der Seite an `https://example.com/api/items` und sendet ein `network.beforeRequestSent`-Ereignis, bei dem `isBlocked` den Wert `true` hat und die ID des Intercepts in `intercepts` steht (es werden nur einige Felder gezeigt):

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
    "timestamp": 1792059953207
  }
}
```

Der `fetch()`-Aufruf der Seite wird nicht abgeschlossen, solange die Anfrage blockiert ist.
Wenn Sie bereit sind, senden Sie die folgende Nachricht, um die Anfrage unverändert fortzusetzen:

```json
{
  "id": 2,
  "method": "network.continueRequest",
  "params": {
    "request": "b9e201af-6475-4bea-a174-51a8290f8087"
  }
}
```

Der Browser antwortet mit einem leeren `result`-Objekt und sendet die Anfrage:

```json
{
  "id": 2,
  "type": "success",
  "result": {}
}
```

Anschließend erhält der `fetch()`-Aufruf die Antwort.

### Anfragen für einen Pfad in einem Tab blockieren

Verwenden Sie dieselbe Verbindung, Sitzung, dasselbe Abonnement und denselben Tab wie im ersten Beispiel.
Angenommen, Sie möchten Anfragen für `/api/items` aus diesem Tab unabhängig von der Abfragezeichenfolge blockieren.
Der neue Intercept soll beispielsweise Anfragen an `https://example.com/api/items?page=2` blockieren – eine URL, der das Intercept-Muster aus dem ersten Beispiel nicht entspricht.
Senden Sie die folgende Nachricht, um einen Intercept hinzuzufügen, der solche Anfragen nur in diesem Tab blockiert:

```json
{
  "id": 3,
  "method": "network.addIntercept",
  "params": {
    "contexts": ["93ee5bd6-d256-4608-a002-9a8995cc0e5f"],
    "phases": ["beforeRequestSent"],
    "urlPatterns": [
      {
        "type": "pattern",
        "pathname": "/api/items"
      }
    ]
  }
}
```

Der Browser bestätigt, dass er den neuen Intercept hinzugefügt hat, und antwortet mit dessen ID:

```json
{
  "id": 3,
  "type": "success",
  "result": {
    "intercept": "ecc57375-44cc-46f8-abfd-f3f1c5489f71"
  }
}
```

Wenn die Seite `https://example.com/api/items?page=2` anfragt, blockiert der Browser die Anfrage und sendet das folgende Ereignis (es werden nur einige Felder gezeigt):

```json
{
  "type": "event",
  "method": "network.beforeRequestSent",
  "params": {
    "context": "93ee5bd6-d256-4608-a002-9a8995cc0e5f",
    "intercepts": ["ecc57375-44cc-46f8-abfd-f3f1c5489f71"],
    "isBlocked": true,
    "navigation": null,
    "redirectCount": 0,
    "request": {
      "method": "GET",
      "request": "37cf22b4-f399-4450-828d-d54fce56004e",
      "url": "https://example.com/api/items?page=2"
    },
    "timestamp": 1792059954541
  }
}
```

Anfragen für andere Pfade, beispielsweise `https://example.com/api/v2/items`, werden nicht blockiert: In ihren Ereignissen hat `isBlocked` den Wert `false`.
Um die blockierte Anfrage fortzusetzen, senden Sie wie im ersten Beispiel [`network.continueRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/continueRequest) mit ihrer Anfrage-ID.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Befehl [`network.removeIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/removeIntercept)
- Befehl [`network.continueRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/continueRequest)
- Befehl [`network.failRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/failRequest)
- Ereignis [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent)
- Befehl [`session.subscribe`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe)
