---
title: runtime.Port
slug: Mozilla/Add-ons/WebExtensions/API/runtime/Port
l10n:
  sourceCommit: a7a29a52744438c207ab630908ce027b5d3c5de0
---

Ein `Port`-Objekt stellt ein Ende einer Verbindung zwischen zwei bestimmten Kontexten dar, über die Nachrichten ausgetauscht werden können.

Eine Seite stellt die Verbindung über eine `connect()`-API her. Diese gibt ein `Port`-Objekt zurück. Die andere Seite wartet mit einem `onConnect`-Listener auf Verbindungsversuche. Diesem wird ein entsprechendes `Port`-Objekt übergeben.

Sobald beide Seiten über `Port`-Objekte verfügen, können sie mit `Port.postMessage()` und `Port.onMessage` Nachrichten austauschen. Wenn die Verbindung nicht mehr benötigt wird, kann jede Seite sie mit `Port.disconnect()` trennen. Dadurch wird am anderen Ende ein `Port.onDisconnect`-Ereignis ausgelöst, sodass dort erforderliche Bereinigungen durchgeführt werden können.

Ein `Port` kann auch durch verschiedene Ereignisse getrennt werden. Siehe [Lebenszyklus](#lebenszyklus).

Dieses Muster können Sie für die Kommunikation zwischen folgenden Komponenten verwenden:

- verschiedenen Teilen Ihrer Erweiterung (beispielsweise zwischen [Content-Skripten](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts) und [Hintergrundskripten](/de/docs/Mozilla/Add-ons/WebExtensions/Anatomy_of_a_WebExtension#background_scripts))
- Ihrer Erweiterung und einer [nativen Anwendung auf dem Computer des Benutzers](/de/docs/Mozilla/Add-ons/WebExtensions/Native_messaging)
- Ihrer Erweiterung und einer anderen Erweiterung

Für verschiedene Arten von Verbindungen müssen Sie unterschiedliche Verbindungs-APIs verwenden, wie in der folgenden Tabelle beschrieben.

<table class="fullwidth-table standard-table">
  <thead>
    <tr>
      <th scope="col">Verbindungstyp</th>
      <th scope="col">Verbindungsversuch starten</th>
      <th scope="col">Verbindungsversuch verarbeiten</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Hintergrundskript zu Content-Skript</td>
      <td>{{WebExtAPIRef("tabs.connect()")}}</td>
      <td>{{WebExtAPIRef("runtime.onConnect")}}</td>
    </tr>
    <tr>
      <td>Content-Skript zu Hintergrundskript</td>
      <td>{{WebExtAPIRef("runtime.connect()")}}</td>
      <td>{{WebExtAPIRef("runtime.onConnect")}}</td>
    </tr>
    <tr>
      <td>Erweiterung zu nativer Anwendung</td>
      <td>{{WebExtAPIRef("runtime.connectNative()")}}</td>
      <td>
        Nicht zutreffend (siehe
        <a href="/de/docs/Mozilla/Add-ons/WebExtensions/Native_messaging"
          >Native Messaging</a
        >).
      </td>
    </tr>
    <tr>
      <td>Erweiterung zu Erweiterung</td>
      <td>{{WebExtAPIRef("runtime.connect()")}}</td>
      <td>{{WebExtAPIRef("runtime.onConnectExternal")}}</td>
    </tr>
  </tbody>
</table>

## Typ

Werte dieses Typs sind Objekte. Sie enthalten die folgenden Eigenschaften:

- `name`
  - : `string`. Der Name des Ports, der im Aufruf von {{WebExtAPIRef("runtime.connect()")}} oder {{WebExtAPIRef("tabs.connect()")}} festgelegt wurde, mit dem er erstellt wurde. Ist dieser Port mit einer nativen Anwendung verbunden, entspricht sein Name dem Namen der nativen Anwendung.
- `disconnect`
  - : `function`. Trennt einen Port. Jede Seite kann diese Funktion aufrufen, wenn sie den Port nicht mehr benötigt. Dadurch wird am anderen Ende `onDisconnect` ausgelöst. Das ist nützlich, wenn die andere Seite einen Zustand verwaltet, der mit diesem Port zusammenhängt und beim Trennen bereinigt werden kann. Ist dieser Port mit einer nativen Anwendung verbunden, schließt diese Funktion die native Anwendung.
- `error`
  - : `object`. Wurde der Port aufgrund eines Fehlers getrennt, wird diese Eigenschaft auf ein Objekt mit der String-Eigenschaft `message` gesetzt, die weitere Informationen zum Fehler enthält. Siehe `onDisconnect`.
- `onDisconnect`
  - : `object`. Enthält die Funktionen `addListener()` und `removeListener()`, die allen Ereignissen von Erweiterungen gemeinsam sind, die mit WebExtension-APIs erstellt wurden. Listener-Funktionen werden aufgerufen, wenn die andere Seite `Port.disconnect()` aufgerufen hat. Dieses Ereignis wird für jeden Port nur einmal ausgelöst. Der Listener-Funktion wird das `Port`-Objekt übergeben. Wurde der Port aufgrund eines Fehlers getrennt, enthält das übergebene `Port`-Objekt eine `error`-Eigenschaft mit weiteren Informationen zum Fehler:

    ```js
    port.onDisconnect.addListener((p) => {
      if (p.error) {
        console.log(`Disconnected due to an error: ${p.error.message}`);
      }
    });
    ```

    Beachten Sie, dass `port.error` in Google Chrome nicht unterstützt wird. Verwenden Sie stattdessen {{WebExtAPIRef("runtime.lastError")}}, um die Fehlermeldung abzurufen.

- `onMessage`
  - : `object`. Enthält die Funktionen `addListener()` und `removeListener()`, die allen Ereignissen von Erweiterungen gemeinsam sind, die mit WebExtension-APIs erstellt wurden. Listener-Funktionen werden aufgerufen, wenn die andere Seite eine Nachricht an diesen Port gesendet hat. Dem Listener wird der von der anderen Seite gesendete Wert übergeben.
- `postMessage`
  - : `function`. Sendet eine Nachricht an die andere Seite. Die Funktion erwartet ein Argument: einen serialisierbaren Wert (siehe [Algorithmus zum Klonen von Daten](/de/docs/Mozilla/Add-ons/WebExtensions/Chrome_incompatibilities#data_cloning_algorithm) und den Manifest-Schlüssel [`message_serialization`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/message_serialization)), der die zu sendende Nachricht darstellt. Die Nachricht wird an jedes Skript übermittelt, das auf das `onMessage`-Ereignis des Ports wartet, oder an die native Anwendung, falls dieser Port mit einer nativen Anwendung verbunden ist.
- `sender` {{optional_inline}}
  - : {{WebExtAPIRef('runtime.MessageSender')}}. Enthält Informationen über den Absender der Nachricht. Nur bei Ports vorhanden, die an Listener für {{WebExtAPIRef('runtime.onConnect')}}, {{WebExtAPIRef('runtime.onConnectExternal')}} oder {{WebExtAPIRef("runtime.onUserScriptConnect")}} übergeben werden.

## Lebenszyklus

Der Lebenszyklus eines `Port` wird [in der Chrome-Dokumentation](https://developer.chrome.com/docs/extensions/develop/concepts/messaging#port-lifetime) beschrieben.

Es gibt jedoch einen wichtigen Unterschied zwischen Firefox und Chrome, der darauf beruht, dass die APIs `runtime.connect` und `tabs.connect` Broadcast-Kanäle sind. Das bedeutet, dass es möglicherweise mehr als einen Empfänger gibt. Dadurch ist nicht eindeutig, was geschieht, wenn einer der Kontexte mit einem `runtime.onConnect`-Aufruf geschlossen wird. In Chrome bleibt ein Port aktiv, solange es noch einen anderen Empfänger gibt. In Firefox wird der Port geschlossen, sobald einer der Kontexte entladen wird. Anders ausgedrückt: Die in Chrome geltende Bedingung für das Trennen der Verbindung

- Alle Frames, die den Port (über `runtime.onConnect`) empfangen haben, wurden entladen.

wird in Firefox durch folgende Bedingung ersetzt:

- _Einer_ der Frames, die den Port (über `runtime.onConnect`) empfangen haben, wurde entladen.

Siehe [Bug 1465514](https://bugzil.la/1465514).

## Beispiele

### Verbindung von Content-Skripten aus herstellen

Dieses Content-Skript:

- stellt eine Verbindung zum Hintergrundskript her und speichert den `Port` in einer Variablen namens `myPort`.
- wartet auf Nachrichten auf `myPort` und protokolliert sie.
- sendet über `myPort` Nachrichten an das Hintergrundskript, wenn der Benutzer auf das Dokument klickt.

```js
// content-script.js

let myPort = browser.runtime.connect({ name: "port-from-cs" });
myPort.postMessage({ greeting: "hello from content script" });

myPort.onMessage.addListener((m) => {
  console.log("In content script, received message from background script: ");
  console.log(m.greeting);
});

document.body.addEventListener("click", () => {
  myPort.postMessage({ greeting: "they clicked the page!" });
});
```

Das zugehörige Hintergrundskript:

- wartet auf Verbindungsversuche des Content-Skripts.
- wenn es einen Verbindungsversuch empfängt:
  - speichert es den Port in einer Variablen namens `portFromCS`.
  - sendet es über den Port eine Nachricht an das Content-Skript.
  - beginnt es, auf Nachrichten auf dem Port zu warten und diese zu protokollieren.

- sendet über `portFromCS` Nachrichten an das Content-Skript, wenn der Benutzer auf die Browser-Aktion der Erweiterung klickt.

```js
// background-script.js

let portFromCS;

function connected(p) {
  portFromCS = p;
  portFromCS.postMessage({ greeting: "hi there content script!" });
  portFromCS.onMessage.addListener((m) => {
    console.log("In background script, received message from content script");
    console.log(m.greeting);
  });
}

browser.runtime.onConnect.addListener(connected);

browser.browserAction.onClicked.addListener(() => {
  portFromCS.postMessage({ greeting: "they clicked the button!" });
});
```

#### Mehrere Content-Skripte

Wenn mehrere Content-Skripte gleichzeitig kommunizieren, können Sie jede Verbindung in einem Array speichern.

```js
// background-script.js

let ports = [];

function connected(p) {
  ports[p.sender.tab.id] = p;
  // …
}

browser.runtime.onConnect.addListener(connected);

browser.browserAction.onClicked.addListener(() => {
  ports.forEach((p) => {
    p.postMessage({ greeting: "they clicked the button!" });
  });
});
```

### Verbindung zu nativen Anwendungen herstellen

Dieses Beispiel stellt eine Verbindung zur nativen Anwendung „ping_pong“ her und beginnt, auf Nachrichten von ihr zu warten. Außerdem sendet es eine Nachricht an die native Anwendung, wenn der Benutzer auf das Symbol einer Browser-Aktion klickt:

```js
/*
On startup, connect to the "ping_pong" app.
*/
let port = browser.runtime.connectNative("ping_pong");

/*
Listen for messages from the app.
*/
port.onMessage.addListener((response) => {
  console.log(`Received: ${response}`);
});

/*
On a click on the browser action, send the app a message.
*/
browser.browserAction.onClicked.addListener(() => {
  console.log("Sending:  ping");
  port.postMessage("ping");
});
```

{{WebExtExamples}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf der [`chrome.runtime`](https://developer.chrome.com/docs/extensions/reference/api/runtime#type-Port)-API von Chromium. Diese Dokumentation wurde aus [`runtime.json`](https://chromium.googlesource.com/chromium/src/+/master/extensions/common/api/runtime.json) im Chromium-Code abgeleitet.

<!--
// Copyright 2015 The Chromium Authors. All rights reserved.
//
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are
// met:
//
//    * Redistributions of source code must retain the above copyright
// notice, this list of conditions and the following disclaimer.
//    * Redistributions in binary form must reproduce the above
// copyright notice, this list of conditions and the following disclaimer
// in the documentation and/or other materials provided with the
// distribution.
//    * Neither the name of Google Inc. nor the names of its
// contributors may be used to endorse or promote products derived from
// this software without specific prior written permission.
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
// "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
// LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
// A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
// OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
// LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
// DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
// THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
// (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
// OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
-->
