---
title: runtime.connect()
slug: Mozilla/Add-ons/WebExtensions/API/runtime/connect
l10n:
  sourceCommit: a7a29a52744438c207ab630908ce027b5d3c5de0
---

Stellt eine Verbindung zwischen verschiedenen Kontexten innerhalb einer Erweiterung her.

Sie können diese Funktion aufrufen:

- in den Content-Skripten einer Erweiterung, um eine Verbindung zu den Hintergrundskripten der Erweiterung herzustellen (oder zu Skripten mit ähnlichen Berechtigungen, etwa Popup-Skripten oder Skripten für Optionsseiten).
- in den Hintergrundskripten einer Erweiterung (oder in Skripten mit ähnlichen Berechtigungen), um eine Verbindung zu einer anderen Erweiterung herzustellen.

Beachten Sie, dass Sie mit dieser Funktion keine Verbindung von einer Erweiterung zu ihren Content-Skripten herstellen können. Verwenden Sie dazu {{WebExtAPIRef('tabs.connect()')}}.

Standardmäßig ermöglicht diese Verbindung der Erweiterung, Nachrichten mit sich selbst oder einer anderen Erweiterung auszutauschen (wenn `extensionId` angegeben ist). Mit dem Manifest-Schlüssel [`externally_connectable`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/externally_connectable) lässt sich die Kommunikation jedoch auf bestimmte Erweiterungen beschränken und die Kommunikation mit Websites ermöglichen. Verbindungen innerhalb der Erweiterung lösen das Ereignis {{WebExtAPIRef('runtime.onConnect')}} aus; Verbindungen von anderen Erweiterungen oder Webseiten lösen das Ereignis {{WebExtAPIRef('runtime.onConnectExternal')}} aus.

Über die Verbindung gesendete Nachrichten werden serialisiert. Firefox serialisiert Nachrichten mit dem [Structured-Clone-Algorithmus](/de/docs/Web/API/Web_Workers_API/Structured_clone_algorithm). Chrome und Safari verwenden standardmäßig die JSON-Serialisierung, können aber über den Manifest-Schlüssel [`message_serialization`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/message_serialization) so eingestellt werden, dass sie den Structured-Clone-Algorithmus verwenden.

## Syntax

```js-nolint
let port = browser.runtime.connect(
  extensionId, // optional string
  connectInfo  // optional object
)
```

### Parameter

- `extensionId` {{optional_inline}}
  - : `string`. Die ID der Erweiterung, zu der die Verbindung hergestellt werden soll. Wenn für die Zielerweiterung mithilfe des Schlüssels [browser_specific_settings](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/browser_specific_settings) in manifest.json ausdrücklich eine ID festgelegt wurde, sollte `extensionId` diesen Wert haben. Andernfalls sollte `extensionId` die für die Zielerweiterung generierte ID haben.
- `connectInfo` {{optional_inline}}
  - : `object`. Details der Verbindung:
    - `name` {{optional_inline}}
      - : `string`. Wird an {{WebExtAPIRef("runtime.onConnect")}} für Prozesse übergeben, die auf das Verbindungsereignis warten.
    - `includeTlsChannelId` {{optional_inline}}
      - : `boolean`. Gibt an, ob die TLS-Kanal-ID an {{WebExtAPIRef("runtime.onConnectExternal")}} für Prozesse übergeben wird, die auf das Verbindungsereignis warten.

### Rückgabewert

{{WebExtAPIRef('runtime.Port')}}. Port, über den Nachrichten gesendet und empfangen werden können. Das Ereignis `onDisconnect` des Ports wird ausgelöst, wenn die Erweiterung nicht existiert.

## Beispiele

Dieses Content-Skript:

- stellt eine Verbindung zum Hintergrundskript her und speichert den `Port` in einer Variablen namens `myPort`.
- wartet auf Nachrichten an `myPort` und protokolliert sie.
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
  - sendet es dem Content-Skript über den Port eine Nachricht.
  - beginnt es, auf Nachrichten zu warten, die über den Port empfangen werden, und protokolliert sie.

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

{{WebExtExamples}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf der [`chrome.runtime`](https://developer.chrome.com/docs/extensions/reference/api/runtime#method-connect)-API von Chromium. Diese Dokumentation basiert auf [`runtime.json`](https://chromium.googlesource.com/chromium/src/+/master/extensions/common/api/runtime.json) im Chromium-Code.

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
