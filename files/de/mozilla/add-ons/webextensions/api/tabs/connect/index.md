---
title: tabs.connect()
slug: Mozilla/Add-ons/WebExtensions/API/tabs/connect
l10n:
  sourceCommit: a7a29a52744438c207ab630908ce027b5d3c5de0
---

Rufen Sie diese Funktion auf, um eine Verbindung zwischen den Hintergrundskripten der Erweiterung (oder anderen privilegierten Skripten wie Popup-Skripten oder Skripten der Optionsseite) und den [Content-Skripten](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts) dieser Erweiterung herzustellen, die im angegebenen Tab ausgeführt werden. Die Funktion gibt ein {{WebExtAPIRef("runtime.Port")}}-Objekt zurück.

Beim Aufruf wird das Ereignis {{WebExtAPIRef('runtime.onConnect')}} in jedem Content-Skript dieser Erweiterung ausgelöst, das im angegebenen Tab ausgeführt wird. Der Ereignis-Listener erhält ein weiteres {{WebExtAPIRef("runtime.Port")}}-Objekt. Anschließend können beide Seiten über die `Port`-Objekte Nachrichten austauschen.

Weitere Einzelheiten finden Sie unter [Verbindungsbasierte Nachrichtenübermittlung](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts#connection-based_messaging). Sie können Nachrichten auch ohne Verbindung senden. Hilfe bei der Entscheidung zwischen den beiden Möglichkeiten finden Sie unter [Wahl zwischen einmaligen Nachrichten und verbindungsbasierter Nachrichtenübermittlung](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts#choosing_between_one-off_messages_and_connection-based_messaging).

Über die Verbindung gesendete Nachrichten werden serialisiert. Firefox serialisiert Nachrichten mit dem [Structured-Clone-Algorithmus](/de/docs/Web/API/Web_Workers_API/Structured_clone_algorithm). Chrome und Safari verwenden standardmäßig JSON-Serialisierung, können aber über den Manifest-Schlüssel [`message_serialization`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/message_serialization) so konfiguriert werden, dass sie den Structured-Clone-Algorithmus verwenden.

## Syntax

```js-nolint
browser.tabs.connect(
  tabId,      // integer
  connectInfo // optional object
)
```

### Parameter

- `tabId`
  - : `integer`. ID des Tabs, zu dessen Content-Skripten eine Verbindung hergestellt werden soll.
- `connectInfo` {{optional_inline}}
  - : Ein Objekt mit den folgenden Eigenschaften:
    - `documentId` {{optional_inline}}
      - : `string`. Öffnet einen Port zu einem bestimmten Dokument statt zu allen Frames im Tab. Weitere Informationen finden Sie im Artikel [Arbeiten mit documentId](/de/docs/Mozilla/Add-ons/WebExtensions/Work_with_documentId).
    - `name` {{optional_inline}}
      - : `string`. Wird an die Ereignis-Listener von {{WebExtAPIRef("runtime.onConnect")}} in den Content-Skripten dieser Erweiterung übergeben, die im angegebenen Tab ausgeführt werden.
    - `frameId` {{optional_inline}}
      - : `integer`. Öffnet einen Port zu einem bestimmten, durch `frameId` identifizierten Frame statt zu allen Frames im Tab.

### Rückgabewert

{{WebExtAPIRef('runtime.Port')}}. Ein Port, über den mit den Content-Skripten kommuniziert werden kann, die im angegebenen Tab ausgeführt werden.

## Beispiele

In diesem Beispiel wartet ein Hintergrundskript auf einen Klick auf eine [Browser-Aktion](/de/docs/Mozilla/Add-ons/WebExtensions/user_interface/Toolbar_button), stellt dann eine Verbindung zum aktuell aktiven Tab her und sendet anschließend über den von `connect()` zurückgegebenen `Port` eine Nachricht:

```js
function connectToTab(tabs) {
  if (tabs.length > 0) {
    let examplePort = browser.tabs.connect(tabs[0].id, {
      name: "tabs-connect-example",
    });
    examplePort.postMessage({ greeting: "Hi from background script" });
  }
}

function onError(error) {
  console.log(`Error: ${error}`);
}

browser.browserAction.onClicked.addListener(() => {
  let gettingActive = browser.tabs.query({
    currentWindow: true,
    active: true,
  });
  gettingActive.then(connectToTab, onError);
});
```

{{WebExtExamples}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf der [`chrome.tabs`](https://developer.chrome.com/docs/extensions/reference/api/tabs#method-connect)-API von Chromium. Diese Dokumentation wurde aus [`tabs.json`](https://chromium.googlesource.com/chromium/src/+/master/chrome/common/extensions/api/tabs.json) im Chromium-Code abgeleitet.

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
