---
title: Befehl `storage.getCookies`
short-title: getCookies
slug: Web/WebDriver/Reference/BiDi/Modules/storage/getCookies
l10n:
  sourceCommit: 4d9c18cdec3999fd8c559cdf590ac8e4b5d973e6
---

Der [Befehl](/de/docs/Web/WebDriver/Reference/BiDi/Modules#commands) `storage.getCookies` des Moduls [`storage`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage) ruft aus einer angegebenen [Speicherpartition](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#storage_partitions) null oder mehr {{Glossary("Cookie", "Cookies")}} ab, die einem angegebenen Filter entsprechen.

## Syntax

```json-nolint
/* Without optional parameters */
{
  "method": "storage.getCookies",
  "params": {}
}

/* With optional parameters */
{
  "method": "storage.getCookies",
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
  - : Ein Objekt, das die Cookie-Attribute angibt, mit denen eine Übereinstimmung vorliegen muss.
    Ein Cookie stimmt nur überein, wenn alle angegebenen Attribute exakt übereinstimmen.
    Wird der Filter weggelassen oder ist er leer, stimmt er mit jedem Cookie in der durch den Parameter [`partition`](#partition) angegebenen Speicherpartition überein.
    Das Objekt kann die folgenden Felder enthalten, um die Filterkriterien festzulegen:
    - `domain` {{optional_inline}}
      - : Ein String, der die Cookie-Domain angibt, mit der eine exakte Übereinstimmung vorliegen muss, beispielsweise `example.com`.
    - `expiry` {{optional_inline}}
      - : Eine nicht negative Ganzzahl, die den Ablaufzeitpunkt des Cookies angibt, mit dem eine Übereinstimmung vorliegen muss, als Anzahl der seit der [Epoche](/de/docs/Web/JavaScript/Reference/Global_Objects/Date#the_epoch_timestamps_and_invalid_date) verstrichenen Sekunden.
        Nur Cookies mit exakt diesem Ablaufzeitstempel stimmen überein.
    - `httpOnly` {{optional_inline}}
      - : Ein boolescher Wert, der angibt, ob Cookies übereinstimmen sollen, die den Zugriff durch Seitenskripte verhindern.
        - `false`: Stimmt mit Cookies überein, auf die Seitenskripte zugreifen können.
        - `true`: Stimmt mit Cookies überein, auf die Seitenskripte nicht zugreifen können.
    - `name` {{optional_inline}}
      - : Ein String, der den Cookie-Namen angibt, mit dem eine Übereinstimmung vorliegen muss.
    - `path` {{optional_inline}}
      - : Ein String, der den Cookie-Pfad angibt, mit dem eine Übereinstimmung vorliegen muss.
    - `sameSite` {{optional_inline}}
      - : Ein String, der angibt, ob Cookies übereinstimmen sollen, die bei Cross-Site-Anfragen gesendet werden können.
        Er kann einen der folgenden Werte annehmen:
        - `default`: Stimmt mit Cookies ohne explizite [SameSite-Richtlinie](/de/docs/Web/HTTP/Guides/Cookies#controlling_third-party_cookies_with_samesite) überein.
        - `lax`: Stimmt mit Cookies überein, die die Richtlinie `Lax` verwenden.
          Diese Cookies können bei Same-Site-Anfragen und bei seitenübergreifenden Top-Level-Navigationen gesendet werden, die eine sichere HTTP-Methode wie `GET` verwenden.
        - `none`: Stimmt mit Cookies überein, die die Richtlinie `None` verwenden.
          Diese Cookies können sowohl bei Same-Site- als auch bei Cross-Site-Anfragen gesendet werden.
        - `strict`: Stimmt mit Cookies überein, die die Richtlinie `Strict` verwenden.
          Diese Cookies können nur bei Same-Site-Anfragen gesendet werden.
    - `secure` {{optional_inline}}
      - : Ein boolescher Wert, der angibt, ob Cookies übereinstimmen sollen, die nur über sichere Verbindungen gesendet werden.
        - `false`: Stimmt mit Cookies überein, die sowohl über sichere als auch über unsichere Verbindungen gesendet werden können.
        - `true`: Stimmt mit Cookies überein, die nur über sichere Verbindungen gesendet werden.
    - `size` {{optional_inline}}
      - : Eine nicht negative Ganzzahl, die die kombinierte Größe von Name und Wert des Cookies in Byte angibt, mit der eine Übereinstimmung vorliegen muss.
    - `value` {{optional_inline}}
      - : Ein Objekt, das den Cookie-Wert angibt, mit dem eine Übereinstimmung vorliegen muss.
        Es enthält die folgenden Felder:
        - `type`
          - : Ein String, der angibt, wie der Cookie-Wert kodiert ist.
            Er kann einen der folgenden Werte annehmen:
            - `base64`: Der Browser dekodiert den angegebenen `value` aus {{Glossary("Base64", "Base64")}}, bevor er ihn mit Cookie-Werten vergleicht.
            - `string`: Der Browser kodiert den angegebenen `value` als {{Glossary("UTF-8", "UTF-8")}}-Bytes, bevor er ihn mit Cookie-Werten vergleicht.
        - `value`
          - : Ein String, der den Cookie-Wert in der durch `type` angegebenen Kodierung enthält.
- `partition` {{optional_inline}}
  - : Ein Objekt, das die [Speicherpartition](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#storage_partitions) auswählt, aus der übereinstimmende Cookies abgerufen werden.
    Wird es weggelassen, wählt der Browser anhand seiner Standardeinstellungen eine Speicherpartition aus.
    Es enthält das folgende Feld, um festzulegen, wie die Speicherpartition ausgewählt wird:
    - `type`
      - : Ein String, der angibt, wie die Speicherpartition ausgewählt wird, und bestimmt, welche weiteren Felder im Objekt `partition` verfügbar sind.
        Er kann einen der folgenden Werte annehmen:
        - `context`: Wählt eine Speicherpartition aus, die dem angegebenen Kontext zugeordnet ist.
          Bei diesem Wert für `type` enthält das Objekt `partition` das folgende Feld:
          - `context`
            - : Ein String, der die ID des [Kontexts](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#contexts) enthält, der der zu verwendenden Speicherpartition zugeordnet ist.
              Kontext-IDs werden von Befehlen wie [`browsingContext.getTree`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree) zurückgegeben.
        - `storageKey`: Wählt eine Speicherpartition anhand ihrer Attribute aus.
          Bei diesem Wert für `type` kann das Objekt `partition` die folgenden Attribute der Speicherpartition angeben:
          - `sourceOrigin` {{optional_inline}}
            - : Ein String, der den Ursprung von Ressourcen angibt, die auf die Speicherpartition zugreifen können, beispielsweise `https://example.com`.
          - `userContext` {{optional_inline}}
            - : Ein String, der die ID des [Benutzerkontexts](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser#user_contexts) enthält, der der Speicherpartition zugeordnet ist.
              Benutzerkontext-IDs werden von Befehlen wie [`browser.createUserContext`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) und [`browser.getUserContexts`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) zurückgegeben.

          Ein Browser kann zusätzliche Attribute für Speicherpartitionen unterstützen, deren Namen mit einem Herstellerpräfix beginnen, auf das ein Doppelpunkt (`:`) folgt.
          Die Standardwerte der Attribute von Speicherpartitionen und die Menge der erforderlichen Attribute hängen vom Speicherpartitionierungsmodell des Browsers ab.

### Rückgabewert

Das Objekt `result` in der Antwort enthält die folgenden Felder:

- `cookies`
  - : Ein Array von Objekten, das die übereinstimmenden Cookies repräsentiert.
    Das Array ist leer, wenn keine Cookies den angegebenen Filterkriterien entsprechen.

    Jedes Objekt im Array enthält die folgenden Felder:
    - `domain`
      - : Ein String, der die Cookie-Domain enthält.
    - `expiry` {{optional_inline}}
      - : Eine nicht negative Ganzzahl, die den Ablaufzeitpunkt des Cookies als Anzahl der seit der [Epoche](/de/docs/Web/JavaScript/Reference/Global_Objects/Date#the_epoch_timestamps_and_invalid_date) verstrichenen Sekunden angibt.
        Bei Sitzungscookies wird dieses Feld weggelassen.
    - `httpOnly`
      - : Ein boolescher Wert, der angibt, ob Seitenskripte nicht auf das Cookie zugreifen können (`true`) oder darauf zugreifen können (`false`).
    - `name`
      - : Ein String, der den Cookie-Namen enthält.
    - `path`
      - : Ein String, der den Cookie-Pfad enthält.
    - `sameSite`
      - : Ein String, der die SameSite-Richtlinie des Cookies angibt.
        Er kann einen der folgenden Werte haben: `default`, `lax`, `none` oder `strict`.
    - `secure`
      - : Ein boolescher Wert, der angibt, ob das Cookie nur über sichere Verbindungen (`true`) oder sowohl über sichere als auch über unsichere Verbindungen (`false`) gesendet werden kann.
    - `size`
      - : Eine nicht negative Ganzzahl, die die kombinierte Größe von Name und Wert des Cookies in Byte angibt.
    - `value`
      - : Ein Objekt, das den Cookie-Wert repräsentiert.
        Es enthält die folgenden Felder:
        - `type`
          - : Ein String, der angibt, wie der Cookie-Wert kodiert ist.
            Er kann einen der folgenden Werte haben: `base64` oder `string`.
        - `value`
          - : Ein String, der den Cookie-Wert in der durch `type` angegebenen Kodierung enthält.

        Der Browser gibt den Cookie-Wert als String zurück, wenn dessen Bytes gültiges UTF-8 sind, andernfalls als Base64-kodierte Bytes.
        Diese Kodierung kann sich von der Kodierung unterscheiden, die beim [Setzen des Cookies](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/setCookie) verwendet wurde.
- `partitionKey`
  - : Ein Objekt, das den [Partitionsschlüssel](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#partition_keys) repräsentiert, mit dem die durchsuchte [Speicherpartition](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#storage_partitions) identifiziert wird.
    Es kann die folgenden Attribute des Partitionsschlüssels enthalten:
    - `sourceOrigin` {{optional_inline}}
      - : Ein String, der das Attribut [`sourceOrigin`](#sourceorigin) der durchsuchten Speicherpartition enthält und den Ursprung von Ressourcen angibt, die auf diese Speicherpartition zugreifen können.
    - `userContext` {{optional_inline}}
      - : Ein String, der das Attribut [`userContext`](#usercontext) der durchsuchten Speicherpartition enthält und den ihr zugeordneten Benutzerkontext angibt.

    Welche Attribute enthalten sind, hängt vom Speicherpartitionierungsmodell des Browsers ab. Dazu können auch Erweiterungen mit Herstellerpräfix gehören.

### Fehler

- [`invalid argument`](/de/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : Wird in einem der folgenden Fälle ausgelöst:
    - Ein erforderlicher Parameter fehlt oder ein Parameter hat einen ungültigen Typ.
    - Das Feld [`expiry`](#expiry) oder [`size`](#size) des Parameters `filter` liegt außerhalb des Bereichs von `0` bis `9007199254740991`.
    - Das Feld [`type`](#type) des `value`-Objekts im Filter, das Feld [`type`](#type_2) des Parameters `partition` oder das Feld [`sameSite`](#samesite) hat einen unbekannten Wert.
- `no such frame`
  - : Wird ausgelöst, wenn kein Kontext mit der ID gefunden wird, die im Feld [`context`](#context) des Parameters `partition` angegeben ist.
- `no such storage partition`
  - : Wird ausgelöst, wenn die angegebenen Partitionsinformationen keine vorhandene Speicherpartition identifizieren.
- `no such user context`
  - : Wird ausgelöst, wenn kein Benutzerkontext mit der ID gefunden wird, die im Feld [`userContext`](#usercontext) des Parameters `partition` angegeben ist.
- `underspecified storage partition`
  - : Wird ausgelöst, wenn ein erforderliches Attribut der Speicherpartition nicht angegeben wurde.

## Beschreibung

Der Befehl `storage.getCookies` ruft Cookies aus dem Cookie-Speicher einer ausgewählten [Speicherpartition](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage#storage_partitions) ab.
Mit dem Parameter [`filter`](#filter) können Sie nur Cookies abrufen, die bestimmten Kriterien wie Name, Domain oder Größe entsprechen.
Der Parameter [`partition`](#partition) wählt die Speicherpartition aus, aus der Cookies abgerufen werden.
Mit dem Parameter `partition` können Sie eine Speicherpartition auf zwei Arten auswählen: entweder indem Sie einen Kontext angeben, um dessen zugeordnete Speicherpartition zu verwenden, oder indem Sie Attribute der Speicherpartition wie `userContext` oder `sourceOrigin` angeben.

Wenn `filter` weggelassen wird oder ein leeres Objekt (`{}`) ist, ruft der Befehl alle Cookies aus dem ausgewählten Cookie-Speicher ab.
Ein Cookie wird nur zurückgegeben, wenn jedes angegebene Filterfeld exakt übereinstimmt.
Beispielsweise stimmt ein `domain`-Filter mit dem Wert `example.com` nicht mit einer gespeicherten Domain `shop.example.com` überein, und ein `path`-Filter mit dem Wert `/` stimmt nicht mit `/settings` überein.
Cookie-Werte werden nach dem Dekodieren verglichen. Daher stimmen gleichwertige `string`- und `base64`-Werte mit denselben Bytes überein.

Bei Erfolg enthält die Antwort auf den Befehl ein Array [`cookies`](#cookies) mit den übereinstimmenden Cookies und einen [`partitionKey`](#partitionkey), der die durchsuchte Speicherpartition identifiziert.
Der Befehl ist auch dann erfolgreich, wenn keine Cookies übereinstimmen. In diesem Fall gibt er ein leeres Array `cookies` zurück.

## Beispiele

### Informationen zu zwei Theme-Cookies abrufen

Angenommen, Sie verfügen über eine [WebDriver-BiDi-Verbindung](/de/docs/Web/WebDriver/How_to/Create_BiDi_connection), eine [aktive Sitzung](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) und eine Benutzerkontext-ID, die Sie mit dem Befehl [`browser.createUserContext`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) erhalten haben.

Um Informationen zu den beiden `theme`-Cookies abzurufen, die in den [Beispielen zu `storage.setCookie`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/setCookie#examples) erstellt wurden, wählen Sie die Speicherpartition anhand der Benutzerkontext-ID aus.
Senden Sie die folgende Nachricht, um die Cookies anhand von Name und Domain abzugleichen und ihre Informationen abzurufen:

```json
{
  "id": 6,
  "method": "storage.getCookies",
  "params": {
    "filter": {
      "domain": "example.com",
      "name": "theme"
    },
    "partition": {
      "type": "storageKey",
      "userContext": "89c8263b-c468-4338-b348-a53d77225db0"
    }
  }
}
```

Der Browser antwortet mit Informationen zu den übereinstimmenden Cookies und einem Partitionsschlüssel, der die ID des zugeordneten Benutzerkontexts enthält:

```json
{
  "id": 6,
  "type": "success",
  "result": {
    "cookies": [
      {
        "domain": "example.com",
        "httpOnly": false,
        "name": "theme",
        "path": "/",
        "sameSite": "lax",
        "secure": false,
        "size": 9,
        "value": {
          "type": "string",
          "value": "dark"
        }
      },
      {
        "domain": "example.com",
        "httpOnly": false,
        "name": "theme",
        "path": "/settings",
        "sameSite": "lax",
        "secure": false,
        "size": 10,
        "value": {
          "type": "string",
          "value": "light"
        }
      }
    ],
    "partitionKey": {
      "userContext": "89c8263b-c468-4338-b348-a53d77225db0"
    }
  }
}
```

Das zurückgegebene Array [`cookies`](#cookies) enthält zwei Objekte: eines für das `theme`-Cookie unter `/` mit dem Wert `dark` und eines für das `theme`-Cookie unter `/settings` mit dem Wert `light`.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Befehl [`storage.deleteCookies`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/deleteCookies)
- Befehl [`storage.setCookie`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/setCookie)
- Befehl [`browser.createUserContext`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext)
- Leitfaden zu [HTTP-Cookies](/de/docs/Web/HTTP/Guides/Cookies)
- [Drittanbieter-Cookies mit SameSite steuern](/de/docs/Web/HTTP/Guides/Cookies#controlling_third-party_cookies_with_samesite)
- Leitfaden zur [Partitionierung von Zustandsdaten](/de/docs/Web/Privacy/Guides/State_Partitioning)
