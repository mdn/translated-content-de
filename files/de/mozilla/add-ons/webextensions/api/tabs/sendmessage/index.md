---
title: tabs.sendMessage()
slug: Mozilla/Add-ons/WebExtensions/API/tabs/sendMessage
l10n:
  sourceCommit: a7a29a52744438c207ab630908ce027b5d3c5de0
---

Sendet eine einzelne Nachricht von den Hintergrundskripten der Erweiterung (oder anderen Skripten mit erweiterten Berechtigungen, etwa Popup-Skripten oder Skripten einer Optionsseite) an [Content-Skripte](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts) oder Seiten/Iframes der Erweiterung, die zum angegebenen Tab gehören und darin ausgeführt werden.

Die Nachricht wird im Kontext der Erweiterung von allen Listenern für das Ereignis {{WebExtAPIRef("runtime.onMessage")}} empfangen. Listener können dem Absender optional eine Antwort zurückgeben.

Dies ist eine asynchrone Funktion, die ein {{jsxref("Promise")}} zurückgibt.

> [!NOTE]
> Sie können Nachrichten auch über eine [verbindungsbasierte Methode austauschen](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts#connection-based_messaging).

## Syntax

```js-nolint
const sending = browser.tabs.sendMessage(
  tabId,     // integer
  message,   // any
  options    // optional object
)
```

### Parameter

- `tabId`
  - : `integer`. ID des Tabs, an dessen Content-Skripte die Nachricht gesendet werden soll.
- `message`
  - : `any`. Ein Objekt, das serialisiert werden kann (siehe [Algorithmus zum Klonen von Daten](/de/docs/Mozilla/Add-ons/WebExtensions/Chrome_incompatibilities#data_cloning_algorithm) und den Manifest-Schlüssel [`message_serialization`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/message_serialization)).
- `options` {{optional_inline}}
  - : `object`.
    - `documentId` {{optional_inline}}
      - : `string`. Sendet die Nachricht an ein bestimmtes Dokument statt an alle Frames im Tab. Weitere Informationen finden Sie im Artikel [Mit documentId arbeiten](/de/docs/Mozilla/Add-ons/WebExtensions/Work_with_documentId).
    - `frameId` {{optional_inline}}
      - : `integer`. Sendet die Nachricht an einen bestimmten Frame statt an alle Frames im Tab. Ob das Content-Skript in allen Frames ausgeführt wird, hängt von der Einstellung `all_frames` im Abschnitt [`content_scripts`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_scripts) von `manifest.json` ab.

### Rückgabewert

Ein {{jsxref("Promise")}}, das mit dem Antwortobjekt erfüllt wird, das der Handler der Nachricht im Content-Skript gesendet hat, oder ohne Wert, wenn das Content-Skript keine Antwort gesendet hat.

Falls beim Herstellen der Verbindung zum angegebenen Tab oder anderweitig ein Fehler auftritt, wird das Promise mit einer Fehlermeldung zurückgewiesen.

Wenn mehrere Frames auf die Nachricht antworten, wird das Promise mit einer der Antworten erfüllt.

## Beispiele

Hier sehen Sie ein Beispiel für ein Hintergrundskript, das eine Nachricht an die im aktiven Tab ausgeführten Content-Skripte sendet, wenn die nutzende Person auf die Browser-Aktion klickt. Das Hintergrundskript erwartet außerdem eine Antwort vom Content-Skript:

```js
// background-script.js
"use strict";

function onError(error) {
  console.error(`Error: ${error}`);
}

function sendMessageToTabs(tabs) {
  for (const tab of tabs) {
    browser.tabs
      .sendMessage(tab.id, { greeting: "Hi from background script" })
      .then((response) => {
        console.log("Message from the content script:");
        console.log(response.response);
      })
      .catch(onError);
  }
}

browser.browserAction.onClicked.addListener(() => {
  browser.tabs
    .query({
      currentWindow: true,
      active: true,
    })
    .then(sendMessageToTabs)
    .catch(onError);
});
```

Hier ist das zugehörige Content-Skript:

```js
// content-script.js
"use strict";

browser.runtime.onMessage.addListener((request) => {
  console.log("Message from the background script:");
  console.log(request.greeting);
  return Promise.resolve({ response: "Hi from content script" });
});
```

{{WebExtExamples}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf der [`chrome.tabs`](https://developer.chrome.com/docs/extensions/reference/api/tabs#method-sendMessage)-API von Chromium. Diese Dokumentation wurde aus [`tabs.json`](https://chromium.googlesource.com/chromium/src/+/master/chrome/common/extensions/api/tabs.json) im Chromium-Code abgeleitet.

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
