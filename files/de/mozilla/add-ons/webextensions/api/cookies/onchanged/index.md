---
title: cookies.onChanged
slug: Mozilla/Add-ons/WebExtensions/API/cookies/onChanged
l10n:
  sourceCommit: 5d263f16ed54b120ac8cbf4dadcc758e1ed19472
---

Das `onChanged`-Ereignis der {{WebExtAPIRef("cookies")}}-API wird ausgelöst, wenn ein Cookie gesetzt oder entfernt wird, auf das die Erweiterung zugreifen kann.

> [!NOTE]
> Wenn die [Speicherpartitionierung](/de/docs/Mozilla/Add-ons/WebExtensions/API/cookies#storage_partitioning) aktiv ist, enthält `cookies.Cookie.partitionKey` eine Beschreibung der Speicherpartition des Cookies. Beim Ändern von Cookies ist es wichtig, diesen Wert an {{WebExtAPIRef("cookies.set()")}} oder {{WebExtAPIRef("cookies.remove()")}} zu übergeben, damit die Erweiterung mit dem richtigen Cookie arbeitet.

Beachten Sie, dass die Aktualisierung der Eigenschaften eines Cookies in zwei Schritten erfolgt:

1. Zuerst wird das zu aktualisierende Cookie entfernt. Dadurch wird eine Benachrichtigung mit dem {{WebExtAPIRef("cookies.OnChangedCause")}}-Wert `overwrite` erzeugt.
2. Anschließend wird ein neues Cookie mit den aktualisierten Werten geschrieben. Dadurch wird eine zweite Benachrichtigung mit dem {{WebExtAPIRef("cookies.OnChangedCause")}}-Wert `explicit` erzeugt.

## Syntax

```js-nolint
browser.cookies.onChanged.addListener(listener)
browser.cookies.onChanged.removeListener(listener)
browser.cookies.onChanged.hasListener(listener)
```

Diese API ist auch als `browser.cookies.onChanged.*` verfügbar.

Ereignisse haben drei Funktionen:

- `addListener(listener)`
  - : Fügt diesem Ereignis einen Listener hinzu.
- `removeListener(listener)`
  - : Beendet das Überwachen dieses Ereignisses. Das Argument `listener` gibt den zu entfernenden Listener an.
- `hasListener(listener)`
  - : Prüft, ob `listener` für dieses Ereignis registriert ist. Gibt `true` zurück, wenn dies der Fall ist, andernfalls `false`.

## Syntax von addListener

### Parameter

- `listener`
  - : Die Funktion, die beim Auftreten dieses Ereignisses aufgerufen wird. Ihr werden folgende Argumente übergeben:
    - `changeInfo`
      - : Ein `object` mit Details zur eingetretenen Änderung. Es hat folgende Eigenschaften:
        - `removed`
          - : Ein `boolean`, das `true` ist, wenn ein Cookie entfernt wurde, andernfalls `false`.
        - `cookie`
          - : Ein {{WebExtAPIRef('cookies.Cookie')}}-Objekt mit Informationen über das Cookie, das gesetzt oder entfernt wurde.
        - `cause`
          - : Ein {{WebExtAPIRef('cookies.OnChangedCause')}}-Wert, der den Grund für die Änderung des Cookies angibt.

## Beispiele

Dieses Beispiel überwacht `onChanged`-Ereignisse und protokolliert Details aus dem Argument `changeInfo`:

```js
browser.cookies.onChanged.addListener((changeInfo) => {
  console.log(
    `Cookie changed: \n` +
      ` * Cookie: ${JSON.stringify(changeInfo.cookie)}\n` +
      ` * Cause: ${changeInfo.cause}\n` +
      ` * Removed: ${changeInfo.removed}`,
  );
});
```

{{WebExtExamples}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf der [`chrome.cookies`](https://developer.chrome.com/docs/extensions/reference/api/cookies#event-onChanged)-API von Chromium. Diese Dokumentation basiert auf [`cookies.json`](https://chromium.googlesource.com/chromium/src/+/main/extensions/common/api/cookies.json) im Chromium-Code.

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
