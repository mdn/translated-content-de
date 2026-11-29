---
title: alarms.create()
slug: Mozilla/Add-ons/WebExtensions/API/alarms/create
l10n:
  sourceCommit: f57bb8c446bc7acfd2f6e5a4e5fc34b0667acebb
---

Erstellt einen neuen Alarm für die aktuelle Browsersitzung. Ein Alarm kann einmal oder mehrmals ausgelöst werden. Nach seiner letzten Auslösung wird er gelöscht.

> [!NOTE]
> Ab Chrome 117 ist die Anzahl aktiver Alarme auf 500 begrenzt. Ist diese Grenze erreicht, schlägt das Erstellen eines Alarms fehl.

## Syntax

```js-nolint
browser.alarms.create(
  name,              // optional string
  alarmInfo          // optional object
)
```

### Parameter

- `name` {{optional_inline}}
  - : `string`. Ein Name für den Alarm. Standardmäßig eine leere Zeichenfolge. Darf nicht angegeben werden, wenn die Eigenschaft `name` in `alarmInfo` angegeben ist.

    Damit können Sie in {{WebExtAPIRef('alarms.get()')}} und {{WebExtAPIRef('alarms.clear()')}} auf einen bestimmten Alarm verweisen. Der Name steht auch in {{WebExtAPIRef('alarms.onAlarm')}} als Eigenschaft `name` des {{WebExtAPIRef('alarms.Alarm')}}-Objekts zur Verfügung, das an die Listener-Funktion übergeben wird.

    Alarmnamen sind innerhalb einer einzelnen Erweiterung eindeutig. Wenn bereits ein Alarm mit demselben Namen vorhanden ist, wird dieser gelöscht und durch den neu erstellten Alarm ersetzt.

    Ab Chrome 150 werden Alarmnamen mit mehr als 1024 Byte abgelehnt. Diese Grenze könnte auch in anderen Browsern eingeführt werden. Weitere Informationen finden Sie unter [Vorschlag: Begrenzung der Länge von Zeichenfolgen, die an WebExtension-APIs übergeben werden](https://github.com/w3c/webextensions/issues/935).

- `alarmInfo` {{optional_inline}}
  - : `object`. Damit können Sie festlegen, wann der Alarm erstmals ausgelöst wird: entweder als absoluter Zeitpunkt (`when`) oder als Verzögerung ab dem Zeitpunkt, zu dem der Alarm gesetzt wird (`delayInMinutes`). Damit der Alarm wiederholt ausgelöst wird, geben Sie `periodInMinutes` an.

    In Chrome werden Alarme höchstens alle 30 Sekunden ausgelöst, es sei denn, die Erweiterung wurde ohne Paketierung geladen. Wenn eine Erweiterung `delayInMinutes` auf einen Wert < 0.5 oder `when` auf einen Wert < 0.5 setzt, wird der Alarm 30 Sekunden nach dem Setzen ausgelöst. Wenn eine Erweiterung `periodInMinutes` auf einen Wert < 0.5 setzt, wird der Alarm alle 30 Sekunden ausgelöst. Das Setzen von `delayInMinutes` oder `periodInMinutes` auf < 0.5 führt zu einer Warnung. Die Auslösung von Alarmen kann sich beliebig lange verzögern. Vor Chrome 120 lag diese Grenze bei einer Minute.

    Das Objekt `alarmInfo` kann die folgenden Eigenschaften enthalten:
    - `name` {{optional_inline}}
      - : `string`. Ein Name für den Alarm. Standardmäßig eine leere Zeichenfolge. Darf nicht angegeben werden, wenn der übergeordnete Parameter `name` angegeben ist. Weitere Informationen zum Festlegen und Verwenden von Alarmnamen finden Sie beim Parameter [`name`](#name).
    - `when` {{optional_inline}}
      - : `double`. Der Zeitpunkt, zu dem der Alarm erstmals ausgelöst wird, angegeben als [Millisekunden seit der Unix-Epoche](https://en.wikipedia.org/wiki/Unix_time). Um die Anzahl der Millisekunden zwischen der Unix-Epoche und dem aktuellen Zeitpunkt zu ermitteln, verwenden Sie [`Date.now()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Date/now). Wenn Sie `when` angeben, geben Sie `delayInMinutes` nicht an.
    - `delayInMinutes` {{optional_inline}}
      - : `double`. Die Zeit bis zur ersten Auslösung des Alarms, angegeben in Minuten ab dem Zeitpunkt, zu dem der Alarm gesetzt wird. Wenn Sie `delayInMinutes` angeben, geben Sie `when` nicht an.
    - `periodInMinutes` {{optional_inline}}
      - : `double`. Wenn diese Eigenschaft angegeben ist, wird der Alarm nach seiner ersten Auslösung alle `periodInMinutes` erneut ausgelöst. Wenn Sie diesen Wert angeben, können Sie sowohl `when` als auch `delayInMinutes` weglassen. Der Alarm wird dann erstmals nach `periodInMinutes` ausgelöst. Wenn `periodInMinutes` nicht angegeben ist, wird der Alarm nur einmal ausgelöst.
    - `persistAcrossSessions` {{optional_inline}}
      - : `boolean`. Gibt an, ob der Alarm über Sitzungen hinweg (bei Browserneustarts) erhalten bleiben soll. Bei:
        - `true` bleibt der Alarm bestehen, bis die Erweiterung aktualisiert wird.
        - `false` wird der Alarm gelöscht, wenn die Erweiterung neu geladen oder aktualisiert wird oder der Browser neu gestartet wird (nachdem das letzte geöffnete Browserfenster geschlossen wurde). In Browsern, die Profile unterstützen (z. B. Chrome), wird ein in einem Profil gesetzter Alarm gelöscht, wenn alle Fenster desselben Profils (nicht im Inkognitomodus) geschlossen werden.

### Rückgabewert

Eine [`Promise`](/de/docs/Web/JavaScript/Reference/Global_Objects/Promise), die ohne Argumente erfüllt wird.

## Beispiele

Erstellen Sie einen einmaligen Alarm mit zeitlicher Verzögerung und "" als Namen:

```js
function onAdded() {
  console.log("Alarm Added!");
}

let delayInMinutes = 5;

let addingAlarm = browser.alarms.create({
  delayInMinutes,
});
addingAlarm.then(onAdded);
```

Erstellen Sie einen periodischen Alarm mit zeitlicher Verzögerung und dem Namen "my-periodic-alarm":

```js
const delayInMinutes = 5;
const periodInMinutes = 2;

browser.alarms.create("my-periodic-alarm", {
  delayInMinutes,
  periodInMinutes,
});
```

Erstellen Sie einen periodischen Alarm mit absolutem Startzeitpunkt und dem Namen "my-periodic-alarm":

```js
const when = 1545696000;
const periodInMinutes = 2;

browser.alarms.create("my-periodic-alarm", {
  when,
  periodInMinutes,
});
```

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf der Chromium-API [`chrome.alarms`](https://developer.chrome.com/docs/extensions/reference/api/alarms).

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
