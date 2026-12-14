---
title: cookies.remove()
slug: Mozilla/Add-ons/WebExtensions/API/cookies/remove
l10n:
  sourceCommit: 5d263f16ed54b120ac8cbf4dadcc758e1ed19472
---

Die Methode **`remove()`** der {{WebExtAPIRef("cookies")}}-API löscht ein Cookie anhand seines Namens und seiner URL.

Um diese Methode zu verwenden, benötigt eine Erweiterung die Berechtigung `"cookies"` und die entsprechenden Host-Berechtigungen. Weitere Informationen finden Sie unter [Cookie-Berechtigungen](/de/docs/Mozilla/Add-ons/WebExtensions/API/cookies#permissions).

Wenn für eine URL mehrere Cookies mit demselben Namen vorhanden sind, wird das Cookie mit dem längsten Pfad gelöscht. Bei Cookies mit gleich langen Pfaden wird das zuerst erstellte Cookie gelöscht. Wenn kein passendes Cookie gefunden wird, wird `null` zurückgegeben.

> [!NOTE]
> Vor Firefox 133 löschte Firefox bei mehreren Cookies mit demselben Namen das zuerst erstellte Cookie.

Dies ist eine asynchrone Funktion, die ein [`Promise`](/de/docs/Web/JavaScript/Reference/Global_Objects/Promise) zurückgibt.

## Syntax

```js-nolint
let removing = browser.cookies.remove(
  details               // object
)
```

### Parameter

- `details`
  - : Ein `object` mit Informationen zur Identifizierung des zu löschenden Cookies. Es enthält die folgenden Eigenschaften:
    - `firstPartyDomain` {{optional_inline}}
      - : Ein `string`, der die First-Party-Domain angibt, der das zu löschende Cookie zugeordnet ist. Diese Eigenschaft muss angegeben werden, wenn im Browser die First-Party-Isolation aktiviert ist. Siehe [First-Party-Isolation](/de/docs/Mozilla/Add-ons/WebExtensions/API/cookies#first-party_isolation).
    - `name`
      - : Ein `string`, der den Namen des zu löschenden Cookies angibt.
    - `partitionKey` {{optional_inline}}
      - : Ein `object`, das die [Speicherpartition](/de/docs/Mozilla/Add-ons/WebExtensions/API/cookies#storage_partitioning) angibt, die das Cookie enthält. Geben Sie dieses Objekt an, um ein Cookie aus partitioniertem Speicher zu löschen. Das Objekt enthält:
        - `topLevelSite` {{optional_inline}}
          - : Ein `string`, der die First-Party-URL der Speicherpartition der Top-Level-Site angibt, die das Cookie enthält.

    - `storeId` {{optional_inline}}
      - : Ein `string`, der die ID des Cookie-Speichers angibt, in dem nach dem Cookie gesucht werden soll. Wenn diese Eigenschaft nicht angegeben wird, wird im Cookie-Speicher des aktuellen Ausführungskontexts nach dem Cookie gesucht.
    - `url`
      - : Ein `string`, der die dem Cookie zugeordnete URL angibt. Der API-Aufruf schlägt fehl, wenn die Erweiterung für diese URL keine [Host-Berechtigungen](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions#host_permissions) besitzt.

### Rückgabewert

Ein [`Promise`](/de/docs/Web/JavaScript/Reference/Global_Objects/Promise), das mit einem {{WebExtAPIRef('cookies.Cookie')}}-Objekt erfüllt wird, das Einzelheiten zum gelöschten Cookie enthält. Wenn kein Cookie gefunden wird, das dem Parameter `details` entspricht, wird das Promise mit `null` erfüllt. Schlägt der Aufruf fehl, wird das Promise mit einer Fehlermeldung zurückgewiesen.

## Beispiele

Dieses Beispiel versucht, das Cookie namens „favorite-color“ zu löschen, dessen URL mit der URL des Dokuments im aktiven Tab übereinstimmt:

```js
function onRemoved(cookie) {
  console.log(`Removed: ${cookie}`);
}

function onError(error) {
  console.log(`Error removing cookie: ${error}`);
}

function removeCookie(tabs) {
  let removing = browser.cookies.remove({
    url: tabs[0].url,
    name: "favorite-color",
  });
  removing.then(onRemoved, onError);
}

let getActive = browser.tabs.query({ active: true, currentWindow: true });
getActive.then(removeCookie);
```

{{WebExtExamples}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf Chromiums [`chrome.cookies`](https://developer.chrome.com/docs/extensions/reference/api/cookies#method-remove)-API. Diese Dokumentation wurde aus [`cookies.json`](https://chromium.googlesource.com/chromium/src/+/main/extensions/common/api/cookies.json) im Chromium-Code abgeleitet.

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
