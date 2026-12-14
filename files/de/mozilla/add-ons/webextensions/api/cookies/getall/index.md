---
title: cookies.getAll()
slug: Mozilla/Add-ons/WebExtensions/API/cookies/getAll
l10n:
  sourceCommit: 5d263f16ed54b120ac8cbf4dadcc758e1ed19472
---

Die Methode **`getAll()`** der {{WebExtAPIRef("cookies")}}-API ruft alle Cookies aus einem Cookie-Speicher ab, die den angegebenen Kriterien entsprechen.

Um diese Methode zu verwenden, benötigt eine Erweiterung die Berechtigung `"cookies"` und die entsprechenden Host-Berechtigungen. Weitere Informationen finden Sie unter [Berechtigungen für `cookies`](/de/docs/Mozilla/Add-ons/WebExtensions/API/cookies#permissions).

Diese asynchrone Funktion gibt ein [`Promise`](/de/docs/Web/JavaScript/Reference/Global_Objects/Promise) zurück.

## Syntax

```js-nolint
let getting = browser.cookies.getAll(
  details                // object
)
```

### Parameter

- `details`
  - : Ein `object` mit Kriterien für die abzurufenden Cookies. Es kann die folgenden Eigenschaften enthalten (weitere Informationen dazu finden Sie unter [Cookie-Typ](/de/docs/Mozilla/Add-ons/WebExtensions/API/cookies/Cookie#type)):
    - `domain` {{optional_inline}}
      - : Ein `string`, der eine Domain angibt, der die Cookies zugeordnet sein müssen. Sie können entweder genau dieser Domain oder einer ihrer Subdomains zugeordnet sein.
    - `firstPartyDomain` {{optional_inline}}
      - : Ein `string`, der die First-Party-Domain angibt, der das abzurufende Cookie zugeordnet ist.

        Diese Eigenschaft muss angegeben werden, wenn im Browser die First-Party-Isolierung aktiviert ist. Wenn Sie `null` übergeben, werden sowohl Cookies mit einem beliebigen Wert für `firstPartyDomain` als auch Cookies ohne gesetzte `firstPartyDomain` in die Ergebnisse aufgenommen. Siehe [First-Party-Isolierung](/de/docs/Mozilla/Add-ons/WebExtensions/API/cookies#first-party_isolation).

    - `name` {{optional_inline}}
      - : Ein `string`, der den Namen angibt, den die Cookies haben müssen.
    - `partitionKey` {{optional_inline}}
      - : Ein `object`, das festlegt, aus welchen [Speicherpartitionen](/de/docs/Mozilla/Add-ons/WebExtensions/API/cookies#storage_partitioning) Cookies zurückgegeben werden:
        - Wenn die Eigenschaft weggelassen wird, werden nur Cookies aus nicht partitioniertem Speicher zurückgegeben.
        - Wenn sie ohne `topLevelSite` angegeben wird, werden alle Cookies aus partitioniertem und nicht partitioniertem Speicher zurückgegeben.
        - Wenn sie mit `topLevelSite` angegeben wird, werden Cookies aus der angegebenen Speicherpartition zurückgegeben.

        Dieses Objekt enthält:
        - `topLevelSite` {{optional_inline}}
          - : Ein `string`, der die First-Party-URL der Speicherpartition der Top-Level-Site angibt, die die Cookies enthält.

    - `path` {{optional_inline}}
      - : Ein `string`, der einen Pfad angibt. Der Pfad der Cookies muss mit diesem Pfad übereinstimmen.
    - `secure` {{optional_inline}}
      - : Ein `boolean`, der Cookies anhand ihrer Eigenschaft `secure` filtert. So können Sie nach sicheren oder nicht sicheren Cookies filtern.
    - `session` {{optional_inline}}
      - : Ein `boolean`, der Cookies anhand ihrer Eigenschaft `session` filtert. So können Sie nach Session-Cookies oder persistenten Cookies filtern.
    - `storeId` {{optional_inline}}
      - : Ein `string`, der den Cookie-Speicher angibt, aus dem Cookies abgerufen werden sollen. Wenn die Eigenschaft weggelassen wird, wird der Cookie-Speicher des aktuellen Ausführungskontexts verwendet.
    - `url` {{optional_inline}}
      - : Ein `string`, der eine URL angibt, der die abgerufenen Cookies zugeordnet sein müssen.

### Rückgabewert

Ein [`Promise`](/de/docs/Web/JavaScript/Reference/Global_Objects/Promise), das mit einem Array von {{WebExtAPIRef('cookies.Cookie')}}-Objekten erfüllt wird, die den im Parameter `details` angegebenen Eigenschaften entsprechen. Es werden nur nicht abgelaufene Cookies zurückgegeben. Die zurückgegebenen Cookies sind nach Pfadlänge sortiert, vom längsten zum kürzesten Pfad. Wenn mehrere Cookies dieselbe Pfadlänge haben, stehen die zuerst erstellten Cookies an erster Stelle.

> [!NOTE]
> Vor Firefox 133 sortierte Firefox die zurückgegebenen Cookies nach Erstellungszeitpunkt, wobei die zuerst erstellten Cookies an erster Stelle standen.

## Beispiele

Dieses Beispiel ruft alle Cookies ab, die der Browser unter dem Namen „favorite-color“ gespeichert hat. Sobald das Ergebnis vorliegt, gibt der Code den Wert jedes zurückgegebenen Cookies in der Konsole aus.

```js
function logCookies(cookies) {
  for (const cookie of cookies) {
    console.log(cookie.value);
  }
}

browser.cookies
  .getAll({
    name: "favorite-color",
  })
  .then(logCookies);
```

{{WebExtExamples}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf der [`chrome.cookies`](https://developer.chrome.com/docs/extensions/reference/api/cookies#method-getAll)-API von Chromium. Diese Dokumentation wurde aus [`cookies.json`](https://chromium.googlesource.com/chromium/src/+/main/extensions/common/api/cookies.json) im Chromium-Code abgeleitet.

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
