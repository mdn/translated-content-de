---
title: cookies.CookieStore
slug: Mozilla/Add-ons/WebExtensions/API/cookies/CookieStore
l10n:
  sourceCommit: 5d263f16ed54b120ac8cbf4dadcc758e1ed19472
---

Der Typ `CookieStore` der {{WebExtAPIRef("cookies")}}-API repräsentiert einen Cookie-Speicher im Browser.

Fenster in verschiedenen Browsermodi können unterschiedliche Cookie-Speicher verwenden. Beispielsweise verwendet ein Fenster im privaten Modus (oder Inkognitomodus) einen anderen Cookie-Speicher als ein nicht privates Fenster. In Firefox kann ein Fenster außerdem mehrere Cookie-Speicher haben, wenn [Container-Tabs](https://wiki.mozilla.org/Security/Contextual_Identity_Project/Containers) verwendet werden.

Weitere Informationen zu Cookie-Speichern finden Sie unter [Mit der Cookies-API arbeiten](/de/docs/Mozilla/Add-ons/WebExtensions/Work_with_the_Cookies_API#cookie_stores).

## Typ

Werte dieses Typs sind Objekte, die folgende Eigenschaften enthalten können:

- `id`
  - : Ein `string`, der die eindeutige Kennung des Cookie-Speichers enthält.
- `incognito` {{optional_inline}}
  - : Ein boolescher Wert, der angibt, ob es sich um einen Cookie-Speicher für den Inkognitomodus handelt.
    Diese Eigenschaft wird in Chrome und Safari nicht unterstützt. In Chrome können Sie Cookie-Speicher für den Inkognitomodus jedoch daran erkennen, dass ihre `id` immer "1" ist.
- `tabIds`
  - : Ein `array` von `integers`, das alle Browser-Tabs identifiziert, die diesen Cookie-Speicher gemeinsam nutzen.

## Beispiele

In diesem Codeausschnitt wird die Methode {{WebExtAPIRef("cookies.getAllCookieStores()")}} verwendet, um alle im Browser verfügbaren Cookie-Speicher abzurufen. Anschließend werden die ID jedes Cookie-Speichers und die Tabs ausgegeben, die ihn gemeinsam nutzen.

```js
function logStores(cookieStores) {
  for (const store of cookieStores) {
    console.log(`Cookie store: ${store.id}\n Tab IDs: ${store.tabIds}`);
  }
}

browser.cookies.getAllCookieStores().then(logStores);
```

Dieser Codeausschnitt ruft alle Cookie-Speicher ab und protokolliert anschließend die Gesamtzahl der Speicher sowie die Anzahl der Speicher für den Inkognitomodus.

```js
browser.cookies.getAllCookieStores().then((stores) => {
  const incognitoStores = stores.map((store) => store.incognito);
  console.log(
    `Of ${stores.length} cookie stores, ${incognitoStores.length} are incognito.`,
  );
});
```

{{WebExtExamples}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf der [`chrome.cookies`](https://developer.chrome.com/docs/extensions/reference/api/cookies#type-CookieStore)-API von Chromium. Diese Dokumentation wurde aus [`cookies.json`](https://chromium.googlesource.com/chromium/src/+/main/extensions/common/api/cookies.json) im Chromium-Code abgeleitet.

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
