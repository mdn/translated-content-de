---
title: message_serialization
slug: Mozilla/Add-ons/WebExtensions/manifest.json/message_serialization
l10n:
  sourceCommit: a7a29a52744438c207ab630908ce027b5d3c5de0
---

<table class="fullwidth-table standard-table">
  <tbody>
    <tr>
      <th scope="row">Typ</th>
      <td><code>String</code></td>
    </tr>
    <tr>
      <th scope="row">Erforderlich</th>
      <td>Nein</td>
    </tr>
    <tr>
      <th scope="row">Manifest-Version</th>
      <td>2 oder höher (3 oder höher in Chrome)</td>
    </tr>
    <tr>
      <th scope="row">Beispiel</th>
      <td>
        <pre class="brush: json">"message_serialization": "structured_clone"</pre>
      </td>
    </tr>
  </tbody>
</table>

Mit dem Schlüssel `message_serialization` legen Sie fest, wie Chrome- und Safari-Erweiterungen die Nachrichten serialisieren, die sie mit {{WebExtAPIRef("runtime.sendMessage()")}}, {{WebExtAPIRef("tabs.sendMessage()")}}, {{WebExtAPIRef("runtime.connect()")}}, {{WebExtAPIRef("tabs.connect()")}} und der Methode `postMessage()` von {{WebExtAPIRef("runtime.Port")}} senden.

Der Wert ist eine Zeichenfolge, die einen der folgenden Werte annehmen kann:

- `"json"` (Standardwert): Nachrichten werden als JSON serialisiert, wie bei [`JSON.stringify()`](/de/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify). Werte, die JSON nicht darstellen kann, etwa eine {{jsxref("Map")}}, ein {{jsxref("Date")}}, ein {{jsxref("ArrayBuffer")}} oder ein [`Blob`](/de/docs/Web/API/Blob), kommen als leeres Objekt oder als Zeichenfolge an.
- `"structured_clone"`: Nachrichten werden mit dem [Structured-Clone-Algorithmus](/de/docs/Web/API/Web_Workers_API/Structured_clone_algorithm) serialisiert, der mehr Typen als JSON unterstützt. Binärdaten und Werte wie `Map` und `Date` können gesendet werden, ohne sie vorher zu kodieren.

Firefox verwendet immer den [Structured-Clone-Algorithmus](/de/docs/Web/API/Web_Workers_API/Structured_clone_algorithm) und ignoriert diesen Schlüssel.

## Den Structured-Clone-Algorithmus verwenden

Der Structured-Clone-Algorithmus ist kein Ersatz für die JSON-Serialisierung. Prüfen Sie vor seiner Verwendung, ob Ihre Erweiterung und alle Bibliotheken, die sie zum Senden von Nachrichten verwendet, nicht vom Verhalten der JSON-Serialisierung abhängen. Bei der Verwendung des Structured-Clone-Algorithmus gilt:

- **`toJSON()`-Methoden werden ignoriert.** Bei der JSON-Serialisierung wird die Methode `toJSON()` eines Objekts aufgerufen und ihr Ergebnis gesendet. Beim strukturierten Klonen wird sie nicht aufgerufen; stattdessen werden die aufzählbaren Eigenschaften des Objekts kopiert. Ein Objekt, das `toJSON()` verwendet, um Eigenschaften wegzulassen oder umzuwandeln, sendet dadurch andere Daten. Wenn einige Nachrichten Ihrer Erweiterung auf `toJSON()` angewiesen sind, können Sie die Methode für diese Nachrichten anwenden. Siehe [Einen Wert mit einer `toJSON()`-Methode senden](#send_a_value_that_has_a_tojson_method).
- **Manche Werte, die JSON überspringt, lösen einen Fehler aus.** Die JSON-Serialisierung lässt Eigenschaften, deren Werte Funktionen sind, stillschweigend weg. Beim strukturierten Klonen wird stattdessen ein `DataCloneError` ausgelöst. Auch Objekte, die in einen {{jsxref("Proxy")}} eingeschlossen sind, etwa die reaktiven Zustandsobjekte mancher UI-Frameworks, können nicht geklont werden.
- **Klasseninstanzen kommen als einfache Objekte an.** Der Prototyp und die Methoden des gesendeten Objekts bleiben nicht erhalten.
- **Bibliotheken verwenden dieselbe Einstellung.** Der Schlüssel gilt für jede Nachricht, die die Erweiterung sendet, einschließlich der Nachrichten von Drittanbieterbibliotheken. Eine Bibliothek, die vom Verhalten der JSON-Serialisierung abhängt, funktioniert möglicherweise nicht mehr.

In Chrome können Erweiterungen, die unterschiedliche Serialisierungsformate verwenden, keine Nachrichten austauschen. Wenn Erweiterung A die JSON-Serialisierung verwendet und eine Nachricht an Erweiterung B sendet, die strukturiertes Klonen verwendet, kann die Nachricht nicht gesendet werden und der Port wird geschlossen. Safari unterstützt keine Nachrichtenübermittlung zwischen Erweiterungen. Nachrichten von Webseiten, die über [`externally_connectable`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/externally_connectable) gesendet werden, die Antworten darauf sowie Nachrichten an native Anwendungen verwenden immer JSON – auch wenn die Erweiterung strukturiertes Klonen verwendet. Eine Webseite, die auf `toJSON()` angewiesen ist, funktioniert daher weiterhin.

Um zu prüfen, ob eine Erweiterung strukturiertes Klonen verwendet, lesen Sie den Schlüssel aus dem Manifest:

```js
const usesStructuredClone =
  browser.runtime.getManifest().message_serialization === "structured_clone";
```

## Beispiele

So wählen Sie den Structured-Clone-Algorithmus aus:

```json
"message_serialization": "structured_clone"
```

Wenn dieser Schlüssel gesetzt ist, kann ein Hintergrundskript eine `Map` an ein Content-Skript senden, und das Content-Skript empfängt eine `Map`:

```js
// background.js
const tabs = await browser.tabs.query({ active: true, currentWindow: true });
browser.tabs.sendMessage(tabs[0].id, {
  headers: new Map([["Content-Language", "en"]]),
});

// content-script.js
browser.runtime.onMessage.addListener((message) => {
  console.log(message.headers.get("Content-Language")); // "en"
});
```

### Einen Wert mit einer `toJSON()`-Methode senden

Beim strukturierten Klonen wird `toJSON()` nicht aufgerufen. Um das JSON-Ergebnis für eine Nachricht beizubehalten, wenden Sie die Methode vor dem Senden an. Andere Nachrichten verwenden weiterhin strukturiertes Klonen.

```js
class Account {
  constructor(name, token) {
    this.name = name;
    this.token = token;
  }

  toJSON() {
    return { name: this.name };
  }
}

const account = new Account("Alice", "a1b2c3");

// Sends { name: "Alice", token: "a1b2c3" }, because toJSON() is ignored.
browser.runtime.sendMessage(account);

// Sends { name: "Alice" }.
browser.runtime.sendMessage(account.toJSON());

// Applies toJSON() to nested objects too.
browser.runtime.sendMessage(JSON.parse(JSON.stringify(account)));
```

## Browser-Kompatibilität

{{Compat}}
