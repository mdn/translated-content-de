---
title: cookies.set()
slug: Mozilla/Add-ons/WebExtensions/API/cookies/set
l10n:
  sourceCommit: 5d263f16ed54b120ac8cbf4dadcc758e1ed19472
---

Setzt ein Cookie. Diese Methode entspricht dem Senden eines HTTP-Headers `Set-Cookie` während einer Anfrage an eine URL.

Um diese Methode zu verwenden, benötigt eine Erweiterung die Berechtigung `"cookies"` sowie die entsprechenden Host-Berechtigungen. Weitere Informationen finden Sie unter [Cookie-Berechtigungen](/de/docs/Mozilla/Add-ons/WebExtensions/API/cookies#permissions).

## Syntax

```js-nolint
let setting = browser.cookies.set(
  details               // object
)
```

### Parameter

- `details`
  - : Ein `object` mit den Angaben zum Cookie, das Sie setzen möchten. Es kann folgende Eigenschaften enthalten:
    - `domain` {{optional_inline}}
      - : Ein `string`, der die Domain des Cookies angibt. Wird die Eigenschaft weggelassen, wird das Cookie zu einem Host-only-Cookie.
    - `expirationDate` {{optional_inline}}
      - : Eine `number`, die das Ablaufdatum des Cookies in Sekunden seit der UNIX-Epoche angibt. Der Nachkommateil kann Millisekunden enthalten. Wird die Eigenschaft weggelassen, wird das Cookie zu einem Sitzungscookie.
    - `firstPartyDomain` {{optional_inline}}
      - : Ein `string`, der die First-Party-Domain angibt, der das Cookie zugeordnet ist. Diese Eigenschaft muss angegeben werden, wenn im Browser die First-Party-Isolation aktiviert ist. Siehe [First-Party-Isolation](/de/docs/Mozilla/Add-ons/WebExtensions/API/cookies#first-party_isolation).
    - `httpOnly` {{optional_inline}}
      - : Ein `boolean`, der angibt, ob das Cookie als HttpOnly gekennzeichnet ist (`true`) oder nicht (`false`). Wird die Eigenschaft weggelassen, ist der Standardwert `false`.
    - `name` {{optional_inline}}
      - : Ein `string`, der den Namen des Cookies angibt. Wird die Eigenschaft weggelassen, ist der Standardwert ein leerer String (`""`).
    - `partitionKey` {{optional_inline}}
      - : Ein `object`, das die [Speicherpartition](/de/docs/Mozilla/Add-ons/WebExtensions/API/cookies#storage_partitioning) angibt, in der das Cookie gesetzt werden soll. Geben Sie dieses Objekt an, um ein Cookie in partitioniertem Speicher zu setzen. Das Objekt enthält:
        - `topLevelSite` {{optional_inline}}
          - : Ein `string`, der die First-Party-URL der Speicherpartition der Top-Level-Site angibt, in der sich das Cookie befindet.

    - `path` {{optional_inline}}
      - : Ein `string`, der den Pfad des Cookies angibt. Wird die Eigenschaft weggelassen, ist der Standardwert der Pfadanteil des URL-Parameters.
    - `sameSite` {{optional_inline}}
      - : Ein {{WebExtAPIRef("cookies.SameSiteStatus")}}-Wert, der den SameSite-Status des Cookies angibt. Wird die Eigenschaft weggelassen, ist der Standardwert `unspecified`.
    - `secure` {{optional_inline}}
      - : Ein `boolean`, der angibt, ob das Cookie als sicher gekennzeichnet ist (`true`) oder nicht (`false`). Wird die Eigenschaft weggelassen, ist der Standardwert `false`.
    - `storeId` {{optional_inline}}
      - : Ein `string`, der die ID des Cookie-Speichers angibt, in dem das Cookie gesetzt werden soll. Wird die Eigenschaft weggelassen, wird das Cookie im Cookie-Speicher des aktuellen Ausführungskontexts gesetzt.
    - `url`
      - : Ein `string`, der die Anfrage-URI angibt, der das Cookie zugeordnet werden soll. Dieser Wert kann die Standardwerte für Domain und Pfad des erstellten Cookies beeinflussen. Sind die Host-Berechtigungen für diese URL nicht in der Manifestdatei angegeben, schlägt der Methodenaufruf fehl.
    - `value` {{optional_inline}}
      - : Ein `string`, der den Wert des Cookies angibt. Wird die Eigenschaft weggelassen, ist der Standardwert ein leerer String (`""`).

### Rückgabewert

Eine [`Promise`](/de/docs/Web/JavaScript/Reference/Global_Objects/Promise), die mit einem {{WebExtAPIRef('cookies.Cookie')}}-Objekt erfüllt wird, das Angaben zum gesetzten Cookie enthält.

Gibt es für eine URL mehrere Cookies mit demselben Namen, wird das Cookie mit dem längsten Pfad zurückgegeben. Bei Cookies mit gleich langen Pfaden wird das Cookie mit dem frühesten Erstellungszeitpunkt zurückgegeben.

> [!NOTE]
> Vor Firefox 133 gab Firefox bei mehreren Cookies mit demselben Namen das Cookie mit dem frühesten Erstellungszeitpunkt zurück.

Wenn das angeforderte Cookie ungültig ist oder der Aufruf aus einem anderen Grund fehlschlägt, wird die Promise mit einer Fehlermeldung zurückgewiesen.

> [!NOTE]
> Vor Firefox 145 wurden ungültige Cookies erstellt.

## Beispiele

Dieses Beispiel setzt ein Cookie für das Dokument, das im aktiven Tab geladen ist:

```js
let getActive = browser.tabs.query({ active: true, currentWindow: true });
getActive.then(setCookie);

function setCookie(tabs) {
  browser.cookies.set({
    url: tabs[0].url,
    name: "favorite-color",
    value: "red",
  });
}
```

{{WebExtExamples}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf der Chromium-API [`chrome.cookies`](https://developer.chrome.com/docs/extensions/reference/api/cookies#method-set). Diese Dokumentation basiert auf [`cookies.json`](https://chromium.googlesource.com/chromium/src/+/main/extensions/common/api/cookies.json) im Chromium-Code.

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
