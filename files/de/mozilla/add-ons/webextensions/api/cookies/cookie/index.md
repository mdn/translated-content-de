---
title: cookies.Cookie
slug: Mozilla/Add-ons/WebExtensions/API/cookies/Cookie
l10n:
  sourceCommit: 5d263f16ed54b120ac8cbf4dadcc758e1ed19472
---

Der Typ `Cookie` der {{WebExtAPIRef("cookies")}}-API enthält Informationen über ein HTTP-Cookie.

## Typ

Werte dieses Typs sind Objekte, die folgende Eigenschaften enthalten können:

- `domain`
  - : Ein `string`, der die Domain angibt, zu der das Cookie gehört (z. B. „www.google.com“ oder „example.com“).
- `expirationDate` {{optional_inline}}
  - : Eine `number`, die das Ablaufdatum des Cookies in Sekunden seit der UNIX-Epoche angibt. Der Nachkommateil enthält Millisekunden. Für Session-Cookies ist diese Eigenschaft nicht vorhanden.
- `firstPartyDomain`
  - : Ein `string`, der die mit dem Cookie verknüpfte First-Party-Domain angibt. Wenn das Cookie gesetzt wurde, während die First-Party-Isolierung deaktiviert war, ist dies eine leere Zeichenfolge. Siehe [First-Party-Isolierung](/de/docs/Mozilla/Add-ons/WebExtensions/API/cookies#first-party_isolation).
- `hostOnly`
  - : Ein `boolean`: `true`, wenn das Cookie ein Host-only-Cookie ist (d.h. der Host der Anfrage muss genau mit der Domain des Cookies übereinstimmen), andernfalls `false`.
- `httpOnly`
  - : Ein `boolean`: `true`, wenn das Cookie als HttpOnly gekennzeichnet ist (d.h. clientseitige Skripte können nicht darauf zugreifen), andernfalls `false`.
- `name`
  - : Ein `string`, der den Namen des Cookies angibt.
- `partitionKey` {{optional_inline}}
  - : Ein `object`, das die [Speicherpartition](/de/docs/Mozilla/Add-ons/WebExtensions/API/cookies#storage_partitioning) beschreibt, in der sich das Cookie befindet. Diese Eigenschaft fehlt (null), wenn sich das Cookie nicht in partitioniertem Speicher befindet. Das Objekt enthält folgende Eigenschaft:
    - `topLevelSite`
      - : Ein `string`, der die First-Party-URL der Speicherpartition des Cookies angibt, wenn sich das Cookie in einem nach Top-Level-Site partitionierten Speicher befindet.

- `path`
  - : Ein `string`, der den Pfad des Cookies angibt.
- `secure`
  - : Ein `boolean`: `true`, wenn das Cookie als sicher gekennzeichnet ist (d.h. seine Verwendung ist auf sichere Verbindungen, üblicherweise HTTPS, beschränkt), andernfalls `false`.
- `session`
  - : Ein `boolean`: `true`, wenn das Cookie ein Session-Cookie ist, oder `false`, wenn es ein dauerhaftes Cookie mit einem Ablaufdatum ist.
- `sameSite`
  - : Ein {{WebExtAPIRef("cookies.SameSiteStatus")}}-Wert, der den SameSite-Status des Cookies angibt.
- `storeId`
  - : Ein `string`, der die ID des Cookie-Speichers angibt, in dem sich dieses Cookie befindet, wie von {{WebExtAPIRef("cookies.getAllCookieStores()")}} bereitgestellt.
- `value`
  - : Ein `string`, der den Wert des Cookies angibt.

## Beispiele

Bei den meisten Methoden der cookies-API wird ein `Cookie`-Objekt als Eingabeparameter oder als Teil des Rückgabewerts verwendet. Beispielsweise gibt ein Aufruf von {{WebExtAPIRef("cookies.getAll()")}} ein Array von `Cookie`-Objekten zurück.

Dieses Beispiel ruft alle Cookies ab und protokolliert anschließend einige Werte aus jedem der zurückgegebenen `Cookie`-Objekte:

```js
function logCookies(cookies) {
  for (cookie of cookies) {
    console.log(`Domain: ${cookie.domain}`);
    console.log(`Name: ${cookie.name}`);
    console.log(`Value: ${cookie.value}`);
    console.log(`Persistent: ${!cookie.session}`);
  }
}

let gettingAll = browser.cookies.getAll({});
gettingAll.then(logCookies);
```

{{WebExtExamples}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf der [`chrome.cookies`](https://developer.chrome.com/docs/extensions/reference/api/cookies#type-Cookie)-API von Chromium. Diese Dokumentation wurde aus [`cookies.json`](https://chromium.googlesource.com/chromium/src/+/main/extensions/common/api/cookies.json) im Chromium-Code abgeleitet.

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
