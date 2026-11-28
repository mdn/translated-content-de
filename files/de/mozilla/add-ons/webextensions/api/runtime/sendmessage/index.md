---
title: runtime.sendMessage()
slug: Mozilla/Add-ons/WebExtensions/API/runtime/sendMessage
l10n:
  sourceCommit: a7a29a52744438c207ab630908ce027b5d3c5de0
---

Sendet eine einzelne Nachricht an Event-Listener innerhalb Ihrer Erweiterung oder einer anderen Erweiterung.

Wenn Sie eine Nachricht an Ihre eigene Erweiterung senden, lassen Sie das Argument `extensionId` weg. Das Ereignis {{WebExtAPIRef('runtime.onMessage')}} wird auf jeder Seite Ihrer Erweiterung ausgelöst, mit Ausnahme des Frames, der `runtime.sendMessage` aufgerufen hat.

Wenn Sie eine Nachricht an eine andere Erweiterung senden, geben Sie das Argument `extensionId` mit der ID der anderen Erweiterung an. In der anderen Erweiterung wird {{WebExtAPIRef('runtime.onMessageExternal')}} ausgelöst. Standardmäßig kann Ihre Erweiterung Nachrichten mit sich selbst und jeder anderen Erweiterung austauschen, die durch `extensionId` angegeben wird. Mit dem Manifest-Schlüssel [`externally_connectable`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/externally_connectable) lässt sich die Kommunikation jedoch auf bestimmte Erweiterungen beschränken.

Erweiterungen können mit dieser Methode keine Nachrichten an Content Scripts senden. Verwenden Sie dafür {{WebExtAPIRef('tabs.sendMessage')}}.

Dies ist eine asynchrone Funktion, die eine [`Promise`](/de/docs/Web/JavaScript/Reference/Global_Objects/Promise) zurückgibt.

> [!NOTE]
> Sie können zum Austausch von Nachrichten auch einen [verbindungsbasierten Ansatz](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts#connection-based_messaging) verwenden.

## Syntax

```js-nolint
let sending = browser.runtime.sendMessage(
  extensionId,             // optional string
  message,                 // any
  options                  // optional object
)
```

### Parameter

- `extensionId` {{optional_inline}}
  - : `string`. Die ID der Erweiterung, an die die Nachricht gesendet werden soll. Geben Sie diesen Parameter an, um die Nachricht an eine andere Erweiterung zu senden. Wenn der vorgesehene Empfänger über den Schlüssel [browser_specific_settings](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/browser_specific_settings) in manifest.json ausdrücklich eine ID festgelegt hat, sollte `extensionId` diesen Wert haben. Andernfalls sollte der Wert die für den vorgesehenen Empfänger generierte ID sein.

    Wenn `extensionId` weggelassen wird, wird die Nachricht an Ihre eigene Erweiterung gesendet.

- `message`
  - : `any`. Ein Objekt, das mit dem Structured-Clone-Verfahren serialisiert werden kann (siehe [Algorithmus zum Klonen von Daten](/de/docs/Mozilla/Add-ons/WebExtensions/Chrome_incompatibilities#data_cloning_algorithm) und den Manifest-Schlüssel [`message_serialization`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/message_serialization)).
- `options` {{optional_inline}}
  - : `object`.
    - `includeTlsChannelId` {{optional_inline}}
      - : `boolean`. Gibt an, ob die TLS-Kanal-ID an {{WebExtAPIRef('runtime.onMessageExternal')}} für Prozesse übergeben wird, die auf das Verbindungsereignis warten.

        Diese Option wird nur in Chromium-basierten Browsern unterstützt.

Je nachdem, welche Argumente übergeben werden, kann diese API mehrdeutig sein. Es gelten die folgenden Regeln:

- **Wenn ein Argument übergeben wird**, ist es die zu sendende Nachricht. Die Nachricht wird innerhalb der eigenen Erweiterung gesendet.
- **Wenn zwei Argumente übergeben werden:**
  - Die Argumente werden als `(message, options)` interpretiert und die Nachricht wird innerhalb der eigenen Erweiterung gesendet, wenn das zweite Argument einer der folgenden Werte ist:
    1. ein gültiges `options`-Objekt (also ein Objekt, das nur vom Browser unterstützte Eigenschaften von `options` enthält)
    2. null
    3. undefined

  - Andernfalls werden die Argumente als `(extensionId, message)` interpretiert. Die Nachricht wird an die durch `extensionId` angegebene Erweiterung gesendet.

- **Wenn drei Argumente übergeben werden**, werden sie als `(extensionId, message, options)` interpretiert. Die Nachricht wird an die durch `extensionId` angegebene Erweiterung gesendet.

Beachten Sie, dass vor Firefox 55 für den Fall mit zwei Argumenten andere Regeln galten. Nach den alten Regeln wurde das erste Argument, wenn es ein String war, als `extensionId` behandelt und das zweite Argument als Nachricht. Wenn Sie `sendMessage()` beispielsweise mit den Argumenten `("my-message", {})` aufriefen, wurde dadurch eine leere Nachricht an die Erweiterung mit der ID „my-message“ gesendet. Nach den neuen Regeln wird mit diesen Argumenten die Nachricht „my-message“ innerhalb der eigenen Erweiterung gesendet, wobei ein leeres Optionsobjekt übergeben wird.

### Rückgabewert

Eine [`Promise`](/de/docs/Web/JavaScript/Reference/Global_Objects/Promise). Wenn der Empfänger eine Antwort gesendet hat, wird die Promise mit dieser Antwort erfüllt. Andernfalls wird sie ohne Argumente erfüllt. Wenn beim Herstellen der Verbindung zur Erweiterung ein Fehler auftritt, wird die Promise mit einer Fehlermeldung zurückgewiesen.

## Beispiele

Das folgende Content Script sendet eine Nachricht an das Hintergrundskript, wenn der Benutzer auf das Inhaltsfenster klickt. Der Nachrichteninhalt ist `{greeting: "Greeting from the content script"}`. Der Absender erwartet außerdem eine Antwort, die in der Funktion `handleResponse` verarbeitet wird:

```js
// content-script.js

function handleResponse(message) {
  console.log(`Message from the background script: ${message.response}`);
}

function handleError(error) {
  console.log(`Error: ${error}`);
}

function notifyBackgroundPage(e) {
  const sending = browser.runtime.sendMessage({
    greeting: "Greeting from the content script",
  });
  sending.then(handleResponse, handleError);
}

window.addEventListener("click", notifyBackgroundPage);
```

Das zugehörige Hintergrundskript sieht so aus:

```js
// background-script.js
function handleMessage(request, sender, sendResponse) {
  console.log(`A content script sent a message: ${request.greeting}`);
  sendResponse({ response: "Response from background script" });
}

browser.runtime.onMessage.addListener(handleMessage);
```

> [!NOTE]
> Für Firefox-Add-ons wird empfohlen, eine [`Promise`](/de/docs/Web/JavaScript/Reference/Global_Objects/Promise) zurückzugeben, statt `sendResponse()` zu verwenden.
> Beispiele mit einer Promise finden Sie im [Abschnitt „Beispiele“](/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/onMessage#examples) des {{WebExtAPIRef('runtime.onMessage')}}-Listeners.

{{WebExtExamples}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf der [`chrome.runtime`](https://developer.chrome.com/docs/extensions/reference/api/runtime#method-sendMessage)-API von Chromium. Diese Dokumentation wurde aus [`runtime.json`](https://chromium.googlesource.com/chromium/src/+/master/extensions/common/api/runtime.json) im Chromium-Code abgeleitet.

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
