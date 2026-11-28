---
title: runtime.onMessage
slug: Mozilla/Add-ons/WebExtensions/API/runtime/onMessage
l10n:
  sourceCommit: a7a29a52744438c207ab630908ce027b5d3c5de0
---

Verwenden Sie dieses Ereignis, um auf Nachrichten aus einem anderen Teil Ihrer Erweiterung zu reagieren.

Einige Anwendungsbeispiele:

- **in einem [Content-Script](/de/docs/Mozilla/Add-ons/WebExtensions/Anatomy_of_a_WebExtension#content_scripts)** auf Nachrichten aus einem [Hintergrundskript](/de/docs/Mozilla/Add-ons/WebExtensions/Anatomy_of_a_WebExtension#background_scripts) reagieren.
- **in einem Hintergrundskript** auf Nachrichten aus einem Content-Script reagieren.
- **in einem Skript auf einer [Optionsseite oder in einem Popup](/de/docs/Mozilla/Add-ons/WebExtensions/Anatomy_of_a_WebExtension#sidebars_popups_and_options_pages)** auf Nachrichten aus einem Hintergrundskript reagieren.
- **in einem Hintergrundskript** auf Nachrichten aus einem Skript auf einer Optionsseite oder in einem Popup reagieren.
- **in einem Skript auf einer [Erweiterungsseite](/de/docs/Mozilla/Add-ons/WebExtensions/user_interface/Extension_pages)** auf Nachrichten reagieren, die die Ausführung von Code in den Skripten der Seite anfordern.

Um eine Nachricht zu senden, die vom `onMessage()`-Listener empfangen wird, verwenden Sie {{WebExtAPIRef("runtime.sendMessage()")}} oder – um eine Nachricht an ein Content-Script zu senden – {{WebExtAPIRef("tabs.sendMessage()")}}.

> [!NOTE]
> Vermeiden Sie es, mehrere `onMessage()`-Listener für denselben Nachrichtentyp zu erstellen, da die Reihenfolge, in der mehrere Listener aufgerufen werden, nicht garantiert ist.
>
> Wenn Sie sicherstellen möchten, dass eine Nachricht einen bestimmten Empfänger erreicht, verwenden Sie den [verbindungsbasierten Ansatz zum Nachrichtenaustausch](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts#connection-based_messaging).

Zusammen mit der Nachricht selbst erhält der Listener:

- ein `sender`-Objekt mit Angaben zum Absender der Nachricht.
- eine `sendResponse()`-Funktion, mit der eine Antwort an den Absender gesendet werden kann.

Sie können synchron auf die Nachricht antworten, indem Sie die `sendResponse()`-Funktion innerhalb Ihres Listeners aufrufen. Siehe das [Beispiel zum Senden einer synchronen Antwort](#eine_synchrone_antwort_senden).

Um asynchron zu antworten, gibt es zwei Möglichkeiten:

- Geben Sie im Ereignis-Listener `true` zurück. Dadurch bleibt die `sendResponse()`-Funktion nach der Rückkehr des Listeners gültig, sodass Sie sie später aufrufen können. Siehe das [Beispiel zum Senden einer asynchronen Antwort mit `sendResponse`](#eine_asynchrone_antwort_mit_sendresponse_senden).
  > [!WARNING]
  > Stellen Sie der Funktion kein `async` voran. Dadurch ändert sich die Bedeutung zu [Senden einer asynchronen Antwort mit einem Promise](#eine_asynchrone_antwort_mit_einem_promise_senden), was praktisch dasselbe wie `sendResponse(true)` ist.
- Geben Sie im Ereignis-Listener ein `Promise` zurück und lösen Sie es auf, sobald die Antwort vorliegt (oder lehnen Sie es im Fehlerfall ab). Siehe das [Beispiel zum Senden einer asynchronen Antwort mit einem Promise](#eine_asynchrone_antwort_mit_einem_promise_senden).

> [!NOTE]
> Sie können auch einen [verbindungsbasierten Ansatz zum Nachrichtenaustausch](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts#connection-based_messaging) verwenden.

## Syntax

```js-nolint
browser.runtime.onMessage.addListener(listener)
browser.runtime.onMessage.removeListener(listener)
browser.runtime.onMessage.hasListener(listener)
```

Ereignisse haben drei Funktionen:

- `addListener(listener)`
  - : Fügt diesem Ereignis einen Listener hinzu.
- `removeListener(listener)`
  - : Beendet das Abhören dieses Ereignisses. Das Argument `listener` bezeichnet den zu entfernenden Listener.
- `hasListener(listener)`
  - : Prüft, ob mindestens ein Listener für dieses Ereignis registriert ist. Gibt `true` zurück, wenn der angegebene Listener registriert ist, andernfalls `false`.

## Syntax von addListener

### Parameter

- `listener`
  - : Die Funktion, die aufgerufen wird, wenn dieses Ereignis eintritt. Der Funktion werden folgende Argumente übergeben:
    - `message`
      - : `object`. Die Nachricht. Dies ist ein serialisierbares Objekt (siehe [Algorithmus zum Klonen von Daten](/de/docs/Mozilla/Add-ons/WebExtensions/Chrome_incompatibilities#data_cloning_algorithm) und den Manifest-Schlüssel [`message_serialization`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/message_serialization)).
    - `sender`
      - : Ein {{WebExtAPIRef('runtime.MessageSender')}}-Objekt, das den Absender der Nachricht repräsentiert.
    - `sendResponse`
      - : Eine Funktion, die höchstens einmal aufgerufen werden kann, um eine Antwort auf die `message` zu senden. Die Funktion akzeptiert ein Argument: ein beliebiges serialisierbares Objekt (siehe [Algorithmus zum Klonen von Daten](/de/docs/Mozilla/Add-ons/WebExtensions/Chrome_incompatibilities#data_cloning_algorithm) und den Manifest-Schlüssel [`message_serialization`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/message_serialization)). Dieses Argument wird an den Absender der Nachricht zurückgegeben.

        Wenn im selben Dokument mehrere `onMessage()`-Listener vorhanden sind, kann nur einer davon eine Antwort senden.

        Um synchron zu antworten, rufen Sie `sendResponse()` auf, bevor die Listener-Funktion zurückkehrt.

        Um asynchron zu antworten, verwenden Sie eine der folgenden Möglichkeiten:
        - Geben Sie ein {{jsxref("Promise")}} aus der Listener-Funktion zurück und lösen Sie es auf, sobald die Antwort bereitsteht. Dies ist der bevorzugte Ansatz.
        - Bewahren Sie eine Referenz auf das Argument `sendResponse()` auf und geben Sie aus der Listener-Funktion `true` zurück. Rufen Sie anschließend `sendResponse()` auf, nachdem die Listener-Funktion zurückgekehrt ist.

          > [!NOTE]
          > Chrome unterstützt Promise als Rückgabewert ab Chrome 148 beziehungsweise ab Chrome 152 für Erweiterungen, die eine DevTools-Seite enthalten. Bei älteren Chrome-Versionen [geben Sie `true` zurück und verwenden Sie `sendResponse`](#eine_asynchrone_antwort_mit_sendresponse_senden).

    Die Funktion `listener` kann entweder einen booleschen Wert oder ein {{jsxref("Promise")}} zurückgeben.

    > [!NOTE]
    > Wenn Sie `addListener()` eine asynchrone Funktion übergeben, gibt der Listener für jede empfangene Nachricht ein Promise zurück. Dadurch können andere Listener nicht antworten:
    >
    > ```js example-bad
    > // don't do this
    > browser.runtime.onMessage.addListener(async (data, sender) => {
    >   if (data.type === "handle_me") {
    >     return "done";
    >   }
    > });
    > ```
    >
    > Angenommen, der Listener soll nur auf Nachrichten eines bestimmten Typs antworten. In diesem Fall müssen Sie ihn als nicht asynchrone Funktion definieren und nur für die Nachrichten ein Promise zurückgeben, auf die er antworten soll. Andernfalls geben Sie `false` oder `undefined` zurück:
    >
    > ```js example-good
    > browser.runtime.onMessage.addListener((data, sender) => {
    >   if (data.type === "handle_me") {
    >     return Promise.resolve("done");
    >   }
    >   return false;
    > });
    > ```

## Beispiele

### Einfaches Beispiel

Dieses Content-Script reagiert auf Klickereignisse auf der Webseite. Wenn auf einen Link geklickt wird, sendet es dem Hintergrundskript eine Nachricht mit der Ziel-URL:

```js
// content-script.js

window.addEventListener("click", notifyExtension);

function notifyExtension(e) {
  if (e.target.tagName !== "A") {
    return;
  }
  browser.runtime.sendMessage({ url: e.target.href });
}
```

Das Hintergrundskript reagiert auf diese Nachrichten und zeigt mithilfe der [`notifications`](/de/docs/Mozilla/Add-ons/WebExtensions/API/notifications)-API eine Benachrichtigung an:

```js
// background-script.js

browser.runtime.onMessage.addListener(notify);

function notify(message) {
  browser.notifications.create({
    type: "basic",
    iconUrl: browser.runtime.getURL("link.png"),
    title: "You clicked a link!",
    message: message.url,
  });
}
```

### Eine synchrone Antwort senden

Dieses Content-Script sendet eine Nachricht an das Hintergrundskript, wenn auf die Seite geklickt wird. Außerdem protokolliert es jede Antwort, die das Hintergrundskript sendet:

```js
// content-script.js

function handleResponse(message) {
  console.log(`background script sent a response: ${message.response}`);
}

function handleError(error) {
  console.log(`Error: ${error}`);
}

function sendMessage(e) {
  const sending = browser.runtime.sendMessage({
    content: "message from the content script",
  });
  sending.then(handleResponse, handleError);
}

window.addEventListener("click", sendMessage);
```

Hier ist eine Version des zugehörigen Hintergrundskripts, die innerhalb des Listeners synchron antwortet:

```js
// background-script.js

function handleMessage(request, sender, sendResponse) {
  console.log(`content script sent a message: ${request.content}`);
  sendResponse({ response: "response from background script" });
}

browser.runtime.onMessage.addListener(handleMessage);
```

Und hier ist eine weitere Version, die {{jsxref("Promise.resolve()")}} verwendet:

```js
// background-script.js

function handleMessage(request, sender, sendResponse) {
  console.log(`content script sent a message: ${request.content}`);
  return Promise.resolve({ response: "response from background script" });
}

browser.runtime.onMessage.addListener(handleMessage);
```

### Eine asynchrone Antwort mit sendResponse senden

Hier ist eine alternative Version des Hintergrundskripts aus dem vorherigen Beispiel. Sie sendet eine asynchrone Antwort, nachdem der Listener zurückgekehrt ist. Beachten Sie `return true;` im Listener: Damit teilen Sie dem Browser mit, dass Sie das Argument `sendResponse` nach der Rückkehr des Listeners verwenden möchten.

```js
// background-script.js

function handleMessage(request, sender, sendResponse) {
  console.log(`content script sent a message: ${request.content}`);
  setTimeout(() => {
    sendResponse({ response: "async response from background script" });
  }, 1000);
  return true;
}

browser.runtime.onMessage.addListener(handleMessage);
```

> [!WARNING]
> Stellen Sie der Funktion kein `async` voran. Dadurch ändert sich die Bedeutung zu [Senden einer asynchronen Antwort mit einem Promise](#eine_asynchrone_antwort_mit_einem_promise_senden), was praktisch dasselbe wie `sendResponse(true)` ist.

### Eine asynchrone Antwort mit einem Promise senden

> [!NOTE]
> Chrome unterstützt Promise als Rückgabewert ab Chrome 148 beziehungsweise ab Chrome 152 für Erweiterungen, die eine DevTools-Seite enthalten. Bei älteren Chrome-Versionen [geben Sie `true` zurück und verwenden Sie `sendResponse`](#eine_asynchrone_antwort_mit_sendresponse_senden).

Dieses Content-Script ermittelt den ersten `<a>`-Link auf der Seite und sendet eine Nachricht mit der Frage, ob die Zieladresse des Links als Lesezeichen gespeichert ist. Es erwartet eine boolesche Antwort (`true`, wenn die Adresse als Lesezeichen gespeichert ist, andernfalls `false`):

```js
// content-script.js

const firstLink = document.querySelector("a");

function handleResponse(isBookmarked) {
  if (isBookmarked) {
    firstLink.classList.add("bookmarked");
  }
}

browser.runtime
  .sendMessage({
    url: firstLink.href,
  })
  .then(handleResponse);
```

Hier ist das Hintergrundskript. Es verwendet {{WebExtAPIRef("bookmarks.search()")}}, um zu prüfen, ob der Link als Lesezeichen gespeichert ist. Diese Methode gibt ein {{jsxref("Promise")}} zurück:

```js
// background-script.js

function isBookmarked(message, sender, response) {
  return browser.bookmarks
    .search({
      url: message.url,
    })
    .then((results) => results.length > 0);
}

browser.runtime.onMessage.addListener(isBookmarked);
```

Wenn der asynchrone Handler kein Promise zurückgibt, können Sie ausdrücklich eines erstellen. Dieses eher konstruierte Beispiel sendet mithilfe von [`setTimeout()`](/de/docs/Web/API/Window/setTimeout) nach einer Verzögerung von einer Sekunde eine Antwort:

```js
// background-script.js

function handleMessage(request, sender, sendResponse) {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve({ response: "async response from background script" });
    }, 1000);
  });
}

browser.runtime.onMessage.addListener(handleMessage);
```

{{WebExtExamples}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf der [`chrome.runtime`](https://developer.chrome.com/docs/extensions/reference/api/runtime#event-onMessage)-API von Chromium. Diese Dokumentation wurde aus [`runtime.json`](https://chromium.googlesource.com/chromium/src/+/master/extensions/common/api/runtime.json) im Chromium-Code abgeleitet.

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
