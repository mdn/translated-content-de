---
title: Befehl `storage.setCookie`
short-title: setCookie
slug: Web/WebDriver/Reference/BiDi/Modules/storage/setCookie
l10n:
  sourceCommit: 4d9c18cdec3999fd8c559cdf590ac8e4b5d973e6
---

Der [Befehl](/de/docs/Web/WebDriver/Reference/BiDi/Modules#commands) `storage.setCookie` des Moduls [`storage`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage) erstellt oder ersetzt ein {{Glossary("Cookie", "Cookie")}} im Cookie-Speicher einer angegebenen [Speicherpartition](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#storage_partitions).

## Syntax

```json-nolint
/* With required parameters */
{
  "method": "storage.setCookie",
  "params": {
    "cookie": {
      "domain": "example.com",
      "name": "theme",
      "value": {
        "type": "string",
        "value": "dark"
      }
    }
  }
}

/* With required and optional parameters */
{
  "method": "storage.setCookie",
  "params": {
    "cookie": {
      "domain": "example.com",
      "expiry": 1800000000,
      "httpOnly": true,
      "name": "theme",
      "path": "/settings",
      "sameSite": "strict",
      "secure": true,
      "value": {
        "type": "string",
        "value": "dark"
      }
    },
    "partition": {
      "sourceOrigin": "https://shop.example",
      "type": "storageKey",
      "userContext": "3c173b12-d357-4f72-9a93-f7dfe55e68a5"
    }
  }
}
```

### Parameter

Das Feld `params` enthält:

- `cookie`
  - : Ein Objekt, das das zu erstellende oder zu ersetzende Cookie angibt.
    Es kann die folgenden Felder enthalten:
    - `domain`
      - : Eine Zeichenfolge, die die Cookie-Domain angibt, beispielsweise `example.com`.
    - `expiry` {{optional_inline}}
      - : Eine nicht negative Ganzzahl, die die Ablaufzeit des Cookies als Anzahl der Sekunden seit der [Epoche](/de/docs/Web/JavaScript/Reference/Global_Objects/Date#the_epoch_timestamps_and_invalid_date) angibt.
        Der Browser kann die Ablaufzeit des Cookies begrenzen.
        Wird das Feld weggelassen, bleibt die Ablaufzeit ungesetzt; das Cookie ist dann ein Sitzungscookie.
    - `httpOnly` {{optional_inline}}
      - : Ein boolescher Wert, der angibt, ob Seitenskripte am Zugriff auf das Cookie gehindert werden sollen.
        - `false`: Seitenskripte können auf das Cookie zugreifen.
          Dies ist die Standardeinstellung.
        - `true`: Seitenskripte können nicht auf das Cookie zugreifen.
    - `name`
      - : Eine Zeichenfolge, die den Namen des Cookies angibt.
    - `path` {{optional_inline}}
      - : Eine Zeichenfolge, die den Cookie-Pfad angibt.
        In WebDriver BiDi ist der Standardwert `/`.
        Anders als bei Cookies, die über den HTTP-Header [`Set-Cookie`](/de/docs/Web/HTTP/Reference/Headers/Set-Cookie#pathpath-value) gesetzt werden, hängt dieser Standardwert nicht von einer Anfrage-URL ab.
    - `sameSite` {{optional_inline}}
      - : Eine Zeichenfolge, die angibt, ob das Cookie bei Cross-Site-Anfragen gesendet werden soll.
        Sie kann einen der folgenden Werte annehmen:
        - `default`: Es ist keine ausdrückliche [SameSite-Richtlinie](/de/docs/Web/HTTP/Guides/Cookies#controlling_third-party_cookies_with_samesite) festgelegt.
          Dies ist die Standardeinstellung.
        - `lax`: Das Cookie verwendet die Richtlinie `Lax`.
          Es kann bei Same-Site-Anfragen und bei Cross-Site-Navigationen auf oberster Ebene gesendet werden, die eine sichere HTTP-Methode wie `GET` verwenden.
        - `none`: Das Cookie verwendet die Richtlinie `None`.
          Es kann sowohl bei Same-Site- als auch bei Cross-Site-Anfragen gesendet werden.
          Für diesen Wert muss das Feld [`secure`](#secure) auf `true` gesetzt sein.
        - `strict`: Das Cookie verwendet die Richtlinie `Strict`.
          Es kann nur bei Same-Site-Anfragen gesendet werden.
    - `secure` {{optional_inline}}
      - : Ein boolescher Wert, der angibt, ob das Cookie nur über sichere Verbindungen gesendet werden soll.
        - `false`: Das Cookie kann sowohl über sichere als auch über unsichere Verbindungen gesendet werden.
          Dies ist die Standardeinstellung.
        - `true`: Das Cookie wird nur über sichere Verbindungen gesendet.
    - `value`
      - : Ein Objekt, das den Cookie-Wert angibt.
        Es enthält die folgenden Felder:
        - `type`
          - : Eine Zeichenfolge, die angibt, wie der Cookie-Wert codiert ist.
            Sie kann einen der folgenden Werte annehmen:
            - `base64`: Der Wert besteht aus {{Glossary("Base64", "Base64")}}-codierten Bytes.
            - `string`: Der Wert ist eine Zeichenfolge, die der Browser als {{Glossary("UTF-8", "UTF-8")}}-Bytes codiert.
        - `value`
          - : Eine Zeichenfolge, die den Cookie-Wert in der durch `type` angegebenen Codierung enthält.
- `partition` {{optional_inline}}
  - : Ein Objekt, das die [Speicherpartition](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#storage_partitions) auswählt, in der das Cookie erstellt oder ersetzt werden soll.
    Wird es weggelassen, wählt der Browser anhand seiner Standardeinstellungen eine Speicherpartition aus.
    Es enthält das folgende Feld, um anzugeben, wie die Speicherpartition ausgewählt werden soll:
    - `type`
      - : Eine Zeichenfolge, die angibt, wie die Speicherpartition ausgewählt wird, und bestimmt, welche weiteren Felder im Objekt `partition` verfügbar sind.
        Sie kann einen der folgenden Werte annehmen:
        - `context`: Wählt eine Speicherpartition aus, die dem angegebenen Kontext zugeordnet ist.
          Bei diesem Wert für `type` enthält das Objekt `partition` das folgende Feld:
          - `context`
            - : Eine Zeichenfolge mit der ID des [Kontexts](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#contexts), der der zu verwendenden Speicherpartition zugeordnet ist.
              Kontext-IDs werden von Befehlen wie [`browsingContext.getTree`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree) zurückgegeben.
        - `storageKey`: Wählt eine Speicherpartition anhand ihrer Attribute aus.
          Bei diesem Wert für `type` kann das Objekt `partition` die folgenden Attribute der Speicherpartition angeben:
          - `sourceOrigin` {{optional_inline}}
            - : Eine Zeichenfolge, die den Ursprung von Ressourcen angibt, die auf die Speicherpartition zugreifen können, beispielsweise `https://example.com`.
          - `userContext` {{optional_inline}}
            - : Eine Zeichenfolge mit der ID des [Benutzerkontexts](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser#user_contexts), der der Speicherpartition zugeordnet ist.
              Benutzerkontext-IDs werden von Befehlen wie [`browser.createUserContext`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) und [`browser.getUserContexts`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) zurückgegeben.

          Ein Browser kann zusätzliche Attribute für Speicherpartitionen unterstützen, deren Namen mit einem Anbieterpräfix beginnen, auf das ein Doppelpunkt (`:`) folgt.
          Die Standardwerte der Attribute von Speicherpartitionen und die Menge der erforderlichen Attribute hängen vom Modell des Browsers zur Partitionierung des Speichers ab.

### Rückgabewert

Das Objekt `result` in der Antwort enthält die folgenden Felder:

- `partitionKey`
  - : Ein Objekt, das den [Partitionsschlüssel](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#partition_keys) für die [Speicherpartition](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#storage_partitions) darstellt, in der das Cookie erstellt oder ersetzt wurde.
    Es kann die folgenden Attribute des Partitionsschlüssels enthalten:
    - `sourceOrigin` {{optional_inline}}
      - : Eine Zeichenfolge mit dem Attribut [`sourceOrigin`](#sourceorigin) der Speicherpartition, in der das Cookie erstellt oder ersetzt wurde. Es bezeichnet den Ursprung der Ressourcen, die auf diese Speicherpartition zugreifen können.
    - `userContext` {{optional_inline}}
      - : Eine Zeichenfolge mit dem Attribut [`userContext`](#usercontext) der Speicherpartition, in der das Cookie erstellt oder ersetzt wurde. Es bezeichnet den zugehörigen Benutzerkontext.

    Welche Attribute enthalten sind, hängt vom Modell des Browsers zur Partitionierung des Speichers ab. Auch Erweiterungen mit Anbieterpräfix können enthalten sein.

### Fehler

- [`invalid argument`](/de/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : Wird in einem der folgenden Fälle ausgelöst:
    - Ein erforderlicher Parameter fehlt oder ein Parameter hat einen ungültigen Typ.
    - Das Feld [`expiry`](#expiry) des Parameters `cookie` liegt außerhalb des Bereichs von `0` bis `9007199254740991`.
    - Das Feld [`type`](#type) des Objekts `value` des Cookies, das Feld [`type`](#type_2) des Parameters `partition` oder das Feld [`sameSite`](#samesite) hat einen unbekannten Wert.
- `no such frame`
  - : Wird ausgelöst, wenn kein Kontext mit der ID gefunden wird, die im Feld [`context`](#context) des Parameters `partition` angegeben ist.
- `no such storage partition`
  - : Wird ausgelöst, wenn die angegebenen Partitionsinformationen keine vorhandene Speicherpartition identifizieren.
- `no such user context`
  - : Wird ausgelöst, wenn kein Benutzerkontext mit der ID gefunden wird, die im Feld [`userContext`](#usercontext) des Parameters `partition` angegeben ist.
- `unable to set cookie`
  - : Wird ausgelöst, wenn der Browser das Cookie nicht in den Cookie-Speicher der ausgewählten Speicherpartition einfügen kann.
- `underspecified storage partition`
  - : Wird ausgelöst, wenn ein erforderliches Attribut der Speicherpartition nicht angegeben wurde.

## Beschreibung

Der Befehl `storage.setCookie` erstellt oder ersetzt ein Cookie im Cookie-Speicher einer ausgewählten [Speicherpartition](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#storage_partitions).
Der Parameter [`cookie`](#cookie) legt dessen Eigenschaften fest, beispielsweise Name, Wert und Domain.
Der Parameter [`partition`](#partition) wählt die Speicherpartition aus, in der das Cookie gespeichert werden soll.
Mit dem Parameter `partition` können Sie eine Speicherpartition auf zwei Arten auswählen: entweder durch Angabe eines Kontexts, um die ihm zugeordnete Speicherpartition zu verwenden, oder durch Angabe von Attributen der Speicherpartition, beispielsweise `userContext` oder `sourceOrigin`.

Wenn der ausgewählte Cookie-Speicher bereits ein Cookie mit demselben Namen, derselben Domain und demselben Pfad enthält, ersetzt der Befehl dieses Cookie.
Andernfalls erstellt er ein neues Cookie.
Cookies mit demselben Namen können nebeneinander bestehen, wenn sich ihre Domains oder Pfade unterscheiden.

Bei Erfolg enthält die Antwort auf den Befehl einen [`partitionKey`](#partitionkey), der die Speicherpartition identifiziert, in der das Cookie erstellt oder ersetzt wurde.
Der Wert und die Attribute des Cookies werden nicht zurückgegeben.
Um diese Angaben abzurufen, verwenden Sie den Befehl [`storage.getCookies`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/getCookies) mit demselben Parameter `partition`, der an `storage.setCookie` übergeben wurde, sowie einem Filter, der dem Namen, der Domain und dem Pfad des Cookies entspricht.

## Beispiele

### Ein Theme-Cookie in einem Benutzerkontext erstellen

Angenommen, Sie verfügen über eine [WebDriver-BiDi-Verbindung](/de/docs/Web/WebDriver/How_to/Create_BiDi_connection), eine [aktive Sitzung](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) und eine Benutzerkontext-ID, die Sie mit dem Befehl [`browser.createUserContext`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) erhalten haben.

Sie möchten ein Cookie namens `theme` mit dem Wert `dark` und der Domain `example.com` unter `/` in der Speicherpartition erstellen, die diesem Benutzerkontext zugeordnet ist.
Der Cookie-Speicher der Speicherpartition enthält noch kein Cookie mit diesem Namen, dieser Domain und diesem Pfad.
Das zu erstellende Cookie verwendet die SameSite-Richtlinie `Lax`, und sein Wert wird als Zeichenfolge angegeben.

Senden Sie die folgende Nachricht, um das Cookie zu erstellen. Verwenden Sie dabei die Benutzerkontext-ID zur Auswahl der Speicherpartition:

```json
{
  "id": 3,
  "method": "storage.setCookie",
  "params": {
    "cookie": {
      "domain": "example.com",
      "name": "theme",
      "path": "/",
      "sameSite": "lax",
      "value": {
        "type": "string",
        "value": "dark"
      }
    },
    "partition": {
      "type": "storageKey",
      "userContext": "89c8263b-c468-4338-b348-a53d77225db0"
    }
  }
}
```

Der Browser antwortet mit einem Partitionsschlüssel, der die ID des zugehörigen Benutzerkontexts enthält:

```json
{
  "id": 3,
  "type": "success",
  "result": {
    "partitionKey": {
      "userContext": "89c8263b-c468-4338-b348-a53d77225db0"
    }
  }
}
```

Um Einzelheiten zu dem erstellten Cookie abzurufen, können Sie den Befehl [`storage.getCookies`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/getCookies) mit demselben Parameter `partition` und einem `filter` verwenden, der `name: "theme"`, `domain: "example.com"` und `path: "/"` enthält.
Das zurückgegebene Array [`cookies`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/getCookies#cookies) enthält ein `theme`-Cookie mit dem Wert `dark`.

### Ein weiteres Theme-Cookie unter einem anderen Pfad erstellen

Angenommen, Sie möchten mit derselben Verbindung, Sitzung und demselben Benutzerkontext wie im ersten Beispiel ein weiteres Cookie mit demselben Namen (`theme`) und derselben Domain (`example.com`), aber mit einem anderen Wert (`light`) und unter einem anderen Pfad (`/settings`) erstellen. Unter diesem Pfad ist noch kein Cookie mit diesem Namen und dieser Domain vorhanden.

Verwenden Sie denselben Parameter `partition` wie im ersten Beispiel.
Setzen Sie im Parameter `cookie` das Feld `path` auf `/settings` und das Feld `value` des Objekts `value` auf `light`.
Senden Sie die folgende Nachricht, um das zweite Cookie zu erstellen:

```json
{
  "id": 5,
  "method": "storage.setCookie",
  "params": {
    "cookie": {
      "domain": "example.com",
      "name": "theme",
      "path": "/settings",
      "sameSite": "lax",
      "value": {
        "type": "string",
        "value": "light"
      }
    },
    "partition": {
      "type": "storageKey",
      "userContext": "89c8263b-c468-4338-b348-a53d77225db0"
    }
  }
}
```

Der Browser gibt eine Erfolgsantwort mit demselben Partitionsschlüssel zurück:

```json
{
  "id": 5,
  "type": "success",
  "result": {
    "partitionKey": {
      "userContext": "89c8263b-c468-4338-b348-a53d77225db0"
    }
  }
}
```

Das zweite Cookie ersetzt das Cookie unter `/` nicht, da sich ihre Pfade unterscheiden.

Um beide Cookies abzurufen, verwenden Sie den Befehl [`storage.getCookies`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/getCookies) mit demselben Parameter `partition` und einem `filter`, der nur `name: "theme"` und `domain: "example.com"` enthält.
Das zurückgegebene Array `cookies` enthält zwei Objekte: eines für das Cookie unter `/` mit dem Wert `dark` und eines für das Cookie unter `/settings` mit dem Wert `light`.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Befehl [`storage.deleteCookies`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/deleteCookies)
- Befehl [`storage.getCookies`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/getCookies)
- Befehl [`browser.createUserContext`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext)
- Leitfaden zu [HTTP-Cookies](/de/docs/Web/HTTP/Guides/Cookies)
- [Steuerung von Drittanbieter-Cookies mit SameSite](/de/docs/Web/HTTP/Guides/Cookies#controlling_third-party_cookies_with_samesite)
- Leitfaden zur [Partitionierung von Zustandsdaten](/de/docs/Web/Privacy/Guides/State_Partitioning)
