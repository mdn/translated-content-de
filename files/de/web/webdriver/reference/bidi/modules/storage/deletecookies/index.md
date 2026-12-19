---
title: Befehl `storage.deleteCookies`
short-title: deleteCookies
slug: Web/WebDriver/Reference/BiDi/Modules/storage/deleteCookies
l10n:
  sourceCommit: 4d9c18cdec3999fd8c559cdf590ac8e4b5d973e6
---

Der [Befehl](/de/docs/Web/WebDriver/Reference/BiDi/Modules#commands) `storage.deleteCookies` des Moduls [`storage`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage) entfernt null oder mehr {{Glossary("Cookie", "Cookies")}}, die einem angegebenen Filter entsprechen, aus einer angegebenen [Speicherpartition](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#storage_partitions).

## Syntax

```json-nolint
/* Without optional parameters */
{
  "method": "storage.deleteCookies",
  "params": {}
}

/* With optional parameters */
{
  "method": "storage.deleteCookies",
  "params": {
    "filter": {
      "domain": "example.com",
      "expiry": 1800000000,
      "httpOnly": true,
      "name": "theme",
      "path": "/settings",
      "sameSite": "strict",
      "secure": true,
      "size": 9,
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

- `filter` {{optional_inline}}
  - : Ein Objekt, das die Attribute angibt, nach denen bei der Auswahl der zu löschenden Cookies gefiltert wird.
    Ein Cookie wird nur gelöscht, wenn alle angegebenen Attribute exakt übereinstimmen.
    Wenn das Feld fehlt oder leer ist, löscht der Befehl alle Cookies in der Speicherpartition, die durch den Parameter [`partition`](#partition) angegeben ist.
    Das Objekt kann die folgenden Felder enthalten, um die Filterkriterien festzulegen:
    - `domain` {{optional_inline}}
      - : Ein String, der die Cookie-Domain angibt, die exakt übereinstimmen muss, beispielsweise `example.com`.
    - `expiry` {{optional_inline}}
      - : Eine nicht negative Ganzzahl, die die Ablaufzeit des Cookies angibt, die übereinstimmen muss, in Sekunden seit der [Epoch](/de/docs/Web/JavaScript/Reference/Global_Objects/Date#the_epoch_timestamps_and_invalid_date).
        Nur Cookies mit exakt diesem Ablaufzeitstempel stimmen überein.
    - `httpOnly` {{optional_inline}}
      - : Ein boolescher Wert, der festlegt, ob Cookies ausgewählt werden, auf die Seitenskripte zugreifen können.
        - `false`: Wählt Cookies aus, auf die Seitenskripte zugreifen können.
        - `true`: Wählt Cookies aus, auf die Seitenskripte nicht zugreifen können.
    - `name` {{optional_inline}}
      - : Ein String, der den Cookie-Namen angibt, der übereinstimmen muss.
    - `path` {{optional_inline}}
      - : Ein String, der den Cookie-Pfad angibt, der übereinstimmen muss.
    - `sameSite` {{optional_inline}}
      - : Ein String, der festlegt, welche Cookies anhand ihrer Richtlinie für Cross-Site-Anfragen ausgewählt werden.
        Er kann einen der folgenden Werte annehmen:
        - `default`: Wählt Cookies ohne explizite [SameSite-Richtlinie](/de/docs/Web/HTTP/Guides/Cookies#controlling_third-party_cookies_with_samesite) aus.
        - `lax`: Wählt Cookies aus, die die Richtlinie `Lax` verwenden.
          Diese Cookies können bei Same-Site-Anfragen und bei Cross-Site-Navigationen auf oberster Ebene gesendet werden, die eine sichere HTTP-Methode wie `GET` verwenden.
        - `none`: Wählt Cookies aus, die die Richtlinie `None` verwenden.
          Diese Cookies können sowohl bei Same-Site- als auch bei Cross-Site-Anfragen gesendet werden.
        - `strict`: Wählt Cookies aus, die die Richtlinie `Strict` verwenden.
          Diese Cookies können nur bei Same-Site-Anfragen gesendet werden.
    - `secure` {{optional_inline}}
      - : Ein boolescher Wert, der festlegt, ob Cookies ausgewählt werden, die nur über sichere Verbindungen gesendet werden.
        - `false`: Wählt Cookies aus, die sowohl über sichere als auch über unsichere Verbindungen gesendet werden können.
        - `true`: Wählt Cookies aus, die nur über sichere Verbindungen gesendet werden.
    - `size` {{optional_inline}}
      - : Eine nicht negative Ganzzahl, die die übereinstimmende Gesamtgröße von Cookie-Name und -Wert in Bytes angibt.
    - `value` {{optional_inline}}
      - : Ein Objekt, das den Cookie-Wert angibt, der übereinstimmen muss.
        Es enthält die folgenden Felder:
        - `type`
          - : Ein String, der angibt, wie der Cookie-Wert kodiert ist.
            Er kann einen der folgenden Werte annehmen:
            - `base64`: Der Browser dekodiert den angegebenen `value` aus {{Glossary("Base64", "Base64")}}, bevor er ihn mit Cookie-Werten vergleicht.
            - `string`: Der Browser kodiert den angegebenen `value` als {{Glossary("UTF-8", "UTF-8")}}-Bytes, bevor er ihn mit Cookie-Werten vergleicht.
        - `value`
          - : Ein String, der den Cookie-Wert in der durch `type` angegebenen Kodierung enthält.
- `partition` {{optional_inline}}
  - : Ein Objekt, das die [Speicherpartition](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#storage_partitions) auswählt, aus der übereinstimmende Cookies gelöscht werden.
    Wenn das Feld fehlt, wählt der Browser anhand seiner Standardeinstellungen eine Speicherpartition aus.
    Es enthält das folgende Feld, um festzulegen, wie die Speicherpartition ausgewählt wird:
    - `type`
      - : Ein String, der angibt, wie die Speicherpartition ausgewählt wird, und bestimmt, welche weiteren Felder im Objekt `partition` verfügbar sind.
        Er kann einen der folgenden Werte annehmen:
        - `context`: Wählt eine Speicherpartition aus, die dem angegebenen Kontext zugeordnet ist.
          Bei diesem Wert für `type` enthält das Objekt `partition` das folgende Feld:
          - `context`
            - : Ein String, der die ID des [Kontexts](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#contexts) enthält, dem die zu verwendende Speicherpartition zugeordnet ist.
              Kontext-IDs werden von Befehlen wie [`browsingContext.getTree`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree) zurückgegeben.
        - `storageKey`: Wählt eine Speicherpartition anhand ihrer Attribute aus.
          Bei diesem Wert für `type` kann das Objekt `partition` die folgenden Attribute der Speicherpartition angeben:
          - `sourceOrigin` {{optional_inline}}
            - : Ein String, der den Ursprung von Ressourcen angibt, die auf die Speicherpartition zugreifen können, beispielsweise `https://example.com`.
          - `userContext` {{optional_inline}}
            - : Ein String, der die ID des [Benutzerkontexts](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser#user_contexts) enthält, dem die Speicherpartition zugeordnet ist.
              Benutzerkontext-IDs werden von Befehlen wie [`browser.createUserContext`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) und [`browser.getUserContexts`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) zurückgegeben.

          Ein Browser kann zusätzliche Attribute für Speicherpartitionen unterstützen, deren Namen mit einem Anbieterpräfix gefolgt von einem Doppelpunkt (`:`) beginnen.
          Die Standardwerte der Attribute von Speicherpartitionen und die Menge der erforderlichen Attribute hängen vom Modell des Browsers zur Speicherpartitionierung ab.

### Rückgabewert

Das Objekt `result` in der Antwort enthält die folgenden Felder:

- `partitionKey`
  - : Ein Objekt, das den [Partitionsschlüssel](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#partition_keys) darstellt, mit dem die durchsuchte [Speicherpartition](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#storage_partitions) identifiziert wird.
    Es kann die folgenden Attribute des Partitionsschlüssels enthalten:
    - `sourceOrigin` {{optional_inline}}
      - : Ein String, der das Attribut [`sourceOrigin`](#sourceorigin) der durchsuchten Speicherpartition enthält und den Ursprung der Ressourcen angibt, die auf diese Speicherpartition zugreifen können.
    - `userContext` {{optional_inline}}
      - : Ein String, der das Attribut [`userContext`](#usercontext) der durchsuchten Speicherpartition enthält und ihren zugeordneten Benutzerkontext angibt.

    Welche Attribute enthalten sind, hängt vom Modell des Browsers zur Speicherpartitionierung ab. Sie können auch Erweiterungen mit Anbieterpräfix umfassen.

### Fehler

- [`invalid argument`](/de/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : Wird in einem der folgenden Fälle ausgelöst:
    - Ein erforderlicher Parameter fehlt oder ein Parameter hat einen ungültigen Typ.
    - Das Feld [`expiry`](#expiry) oder [`size`](#size) des Parameters `filter` liegt außerhalb des Bereichs von `0` bis `9007199254740991`.
    - Das Feld [`type`](#type) des Objekts `value` im Filter, das Feld [`type`](#type_2) des Parameters `partition` oder das Feld [`sameSite`](#samesite) hat einen unbekannten Wert.
- `no such frame`
  - : Wird ausgelöst, wenn kein Kontext mit der ID gefunden wird, die im Feld [`context`](#context) des Parameters `partition` angegeben ist.
- `no such storage partition`
  - : Wird ausgelöst, wenn die angegebenen Partitionsinformationen keine vorhandene Speicherpartition identifizieren.
- `no such user context`
  - : Wird ausgelöst, wenn kein Benutzerkontext mit der ID gefunden wird, die im Feld [`userContext`](#usercontext) des Parameters `partition` angegeben ist.
- `underspecified storage partition`
  - : Wird ausgelöst, wenn ein erforderliches Attribut der Speicherpartition nicht angegeben ist.

## Beschreibung

Der Befehl `storage.deleteCookies` entfernt Cookies aus dem Cookie-Speicher einer angegebenen [Speicherpartition](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#storage_partitions).
Dieser Befehl akzeptiert dieselben Parameter `filter` und `partition` wie [`storage.getCookies`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/getCookies).
Mit dem Parameter `partition` können Sie eine Speicherpartition auf zwei Arten auswählen: entweder durch Angabe eines Kontexts, um die ihm zugeordnete Speicherpartition zu verwenden, oder durch Angabe von Attributen der Speicherpartition wie `userContext` oder `sourceOrigin`.

Wenn `filter` fehlt oder ein leeres Objekt (`{}`) ist, löscht der Befehl alle Cookies im ausgewählten Cookie-Speicher.
Ein Cookie wird nur gelöscht, wenn jedes angegebene Filterfeld exakt übereinstimmt.
Beispielsweise stimmt ein `domain`-Filter mit dem Wert `example.com` nicht mit einer gespeicherten Domain `shop.example.com` überein, und ein `path`-Filter mit dem Wert `/` stimmt nicht mit `/settings` überein.
Cookie-Werte werden nach der Dekodierung verglichen. Daher entsprechen gleichwertige Werte vom Typ `string` und `base64` denselben Bytes.

Bei Erfolg enthält die Antwort des Befehls einen [`partitionKey`](#partitionkey), der die durchsuchte Speicherpartition identifiziert.
Der Befehl ist auch dann erfolgreich, wenn keine Cookies übereinstimmen.
Die Antwort enthält weder die gelöschten Cookies noch die Anzahl der Löschungen.

## Beispiele

### Das Theme-Cookie an einem bestimmten Pfad löschen

Angenommen, Sie verfügen über eine [WebDriver-BiDi-Verbindung](/de/docs/Web/WebDriver/How_to/Create_BiDi_connection), eine [aktive Sitzung](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) und eine Benutzerkontext-ID, die Sie mit dem Befehl [`browser.createUserContext`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) erhalten haben.

Von den beiden `theme`-Cookies, die in den [Beispielen zu `storage.setCookie`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/setCookie#examples) erstellt wurden, möchten Sie das Cookie unter `/` löschen und das Cookie unter `/settings` beibehalten.

Verwenden Sie die Benutzerkontext-ID im Parameter `partition`, um die Speicherpartition auszuwählen, die die Cookies enthält.
Senden Sie die folgende Nachricht, um das Cookie anhand von Name, Domain und Pfad auszuwählen und zu löschen:

```json
{
  "id": 7,
  "method": "storage.deleteCookies",
  "params": {
    "filter": {
      "domain": "example.com",
      "name": "theme",
      "path": "/"
    },
    "partition": {
      "type": "storageKey",
      "userContext": "89c8263b-c468-4338-b348-a53d77225db0"
    }
  }
}
```

Der Browser antwortet mit einem Partitionsschlüssel, der die ID des zugeordneten Benutzerkontexts enthält:

```json
{
  "id": 7,
  "type": "success",
  "result": {
    "partitionKey": {
      "userContext": "89c8263b-c468-4338-b348-a53d77225db0"
    }
  }
}
```

Um zu bestätigen, dass das Cookie gelöscht wurde, können Sie den Befehl [`storage.getCookies`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/getCookies) mit demselben Parameter `partition` und einem `filter` mit `name: "theme"` und `domain: "example.com"` verwenden.
Das zurückgegebene Array [`cookies`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/getCookies#cookies) enthält dann nur noch ein `theme`-Cookie unter `/settings` mit dem Wert `light`.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Befehl [`storage.getCookies`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/getCookies)
- Befehl [`storage.setCookie`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/setCookie)
- Befehl [`browser.createUserContext`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext)
- Leitfaden zu [HTTP-Cookies](/de/docs/Web/HTTP/Guides/Cookies)
- [Drittanbieter-Cookies mit SameSite steuern](/de/docs/Web/HTTP/Guides/Cookies#controlling_third-party_cookies_with_samesite)
- Leitfaden zur [Zustandspartitionierung](/de/docs/Web/Privacy/Guides/State_Partitioning)
