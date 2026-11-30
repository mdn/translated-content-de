---
title: menus.create()
slug: Mozilla/Add-ons/WebExtensions/API/menus/create
l10n:
  sourceCommit: 9f14a2a9c07d1e15f9147bbbdfb7bad7b8033e57
---

Erstellt mithilfe eines Optionsobjekts, das die Eigenschaften des Eintrags festlegt, einen Menüeintrag.

Anders als andere asynchrone Funktionen gibt diese Funktion kein Promise zurück. Stattdessen verwendet sie einen optionalen Callback, um Erfolg oder Fehlschlag mitzuteilen. Das liegt daran, dass ihr Rückgabewert die ID des neuen Eintrags ist.

Aus Gründen der Kompatibilität mit anderen Browsern stellt Firefox diese Methode sowohl im Namespace `contextMenus` als auch im Namespace `menus` bereit.

> **Menüs in Erweiterungen mit und ohne dauerhaft aktive Hintergrundseiten erstellen**
>
> Wie Sie Menüeinträge erstellen, hängt davon ab, ob Ihre Erweiterung Folgendes verwendet:
>
> - Nicht dauerhaft aktive Hintergrundseiten (Event Pages), bei denen Menüs auch nach einem Neustart des Browsers oder der Erweiterung erhalten bleiben. Rufen Sie `menus.create` (mit einer menüspezifischen ID) innerhalb eines {{WebExtAPIRef("runtime.onInstalled")}}-Listeners auf. Dadurch wird vermieden, dass bei jedem Neustart der Seiten erneut versucht wird, den Menüeintrag zu erstellen, wie es bei einem Aufruf auf oberster Ebene der Fall wäre.
> - Dauerhaft aktive Hintergrundseiten:
>   - In Chrome bleiben Menüeinträge von dauerhaft aktiven Hintergrundseiten erhalten. Erstellen Sie Ihre Menüs in einem {{WebExtAPIRef("runtime.onInstalled")}}-Listener.
>   - In Firefox bleiben Menüeinträge von dauerhaft aktiven Hintergrundseiten nie erhalten. Rufen Sie `menus.create` ohne Bedingung auf oberster Ebene auf, um die Menüeinträge zu registrieren.
>
> Weitere Informationen finden Sie unter [Die Erweiterung initialisieren](/de/docs/Mozilla/Add-ons/WebExtensions/Background_scripts#initialize_the_extension) auf der Seite zu Hintergrundskripten und unter [Ereignisgesteuerte Hintergrundskripte](https://extensionworkshop.com/documentation/develop/manifest-v3-migration-guide/#event-driven-background-scripts) auf Extension Workshop.

## Syntax

```js-nolint
browser.menus.create(
  createProperties, // object
  () => {/* … */}   // optional function
)
```

### Parameter

- `createProperties`
  - : `object`. Eigenschaften des neuen Menüeintrags.
    - `checked` {{optional_inline}}
      - : `boolean`. Der Anfangszustand eines Kontrollkästchen- oder Optionsfeldeintrags: `true` für ausgewählt und `false` für nicht ausgewählt. In einer Gruppe von Optionsfeldeinträgen kann jeweils nur ein Eintrag ausgewählt sein.
    - `command` {{optional_inline}}
      - : `string`. Zeichenfolge, die eine Aktion beschreibt, die beim Klicken auf den Eintrag ausgeführt werden soll. Folgende Werte werden erkannt:
        - `"_execute_browser_action"`: Simuliert einen Klick auf die Browser-Aktion der Erweiterung und öffnet deren Popup, falls vorhanden (nur Manifest V2).
        - `"_execute_action"`: Simuliert einen Klick auf die Aktion der Erweiterung und öffnet deren Popup, falls vorhanden (nur Manifest V3).
        - `"_execute_page_action"`: Simuliert einen Klick auf die Seitenaktion der Erweiterung und öffnet deren Popup, falls vorhanden.
        - `"_execute_sidebar_action"`: Öffnet die Seitenleiste der Erweiterung.

        Einzelheiten finden Sie in der Dokumentation zu speziellen Tastenkombinationen für den manifest.json-Schlüssel [`commands`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/commands#special_shortcuts).

        Wenn einer der erkannten Werte angegeben ist, löst ein Klick auf den Eintrag nicht das Ereignis {{WebExtAPIRef("menus.onClicked")}} aus. Stattdessen wird die Standardaktion ausgeführt, beispielsweise das Öffnen eines Popups. Andernfalls löst ein Klick auf den Eintrag {{WebExtAPIRef("menus.onClicked")}} aus. Dieses Ereignis kann verwendet werden, um ein Ausweichverhalten zu implementieren.

    - `contexts` {{optional_inline}}
      - : `array` von {{WebExtAPIRef('menus.ContextType')}}. Array der Kontexte, in denen dieser Menüeintrag angezeigt wird. Wenn diese Option weggelassen wird:
        - erhält das Menü in Chrome ein Kontext-Array mit \["page"].
        - erbt der Eintrag in Firefox die Kontexte seines über `parentId` angegebenen übergeordneten Eintrags, sofern für diesen Kontexte festgelegt sind. Andernfalls erhält der Eintrag ein Kontext-Array mit \["page"].

    - `documentUrlPatterns` {{optional_inline}}
      - : `array` von `string`. Damit können Sie den Eintrag auf Dokumente beschränken, deren URL einem der angegebenen [Übereinstimmungsmuster](/de/docs/Mozilla/Add-ons/WebExtensions/Match_patterns) entspricht. Dies gilt auch für Frames.
    - `enabled` {{optional_inline}}
      - : `boolean`. Gibt an, ob dieser Menüeintrag aktiviert oder deaktiviert ist. Der Standardwert ist `true`.
    - `icons` {{optional_inline}}
      - : `object`. Ein oder mehrere benutzerdefinierte Icons, die neben dem Eintrag angezeigt werden. Benutzerdefinierte Icons können nur für Einträge in Untermenüs festgelegt werden. Diese Eigenschaft ist ein Objekt mit einer Eigenschaft für jedes angegebene Icon: Der Name der Eigenschaft sollte die Größe des Icons in Pixeln enthalten, und der Pfad zum Icon ist relativ zum Stammverzeichnis der Erweiterung. Der Browser versucht, für eine normale Anzeige ein Icon mit 16 × 16 Pixeln und für eine Anzeige mit hoher Pixeldichte ein Icon mit 32 × 32 Pixeln auszuwählen. Um eine Skalierung zu vermeiden, können Sie Icons wie folgt angeben:

        ```js
        browser.menus.create({
          icons: {
            16: "path/to/geo-16.png",
            32: "path/to/geo-32.png",
          },
        });
        ```

        Alternativ können Sie ein einzelnes SVG-Icon angeben, das entsprechend skaliert wird:

        ```js
        browser.menus.create({
          icons: {
            16: "path/to/geo.svg",
          },
        });
        ```

        > [!NOTE]
        > Für den Menüeintrag auf oberster Ebene werden die im Manifest angegebenen [Icons](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/icons) verwendet, nicht die über diesen Schlüssel festgelegten.

    - `id` {{optional_inline}}
      - : `string`. Die eindeutige ID, die diesem Eintrag zugewiesen wird. Sie ist für nicht dauerhaft aktive [Hintergrundseiten (Event Pages)](/de/docs/Mozilla/Add-ons/WebExtensions/Background_scripts) in Manifest V2 und für Manifest V3 erforderlich. Sie darf nicht mit einer anderen ID dieser Erweiterung übereinstimmen.
    - `onclick` {{optional_inline}}
      - : `function`. Die Funktion, die aufgerufen wird, wenn auf den Menüeintrag geklickt wird. Event Pages können diese Eigenschaft nicht verwenden. Stattdessen sollten sie einen Listener für {{WebExtAPIRef('menus.onClicked')}} registrieren.
    - `parentId` {{optional_inline}}
      - : `integer` oder `string`. Die ID eines übergeordneten Menüeintrags. Dadurch wird der Eintrag zum untergeordneten Eintrag eines zuvor hinzugefügten Eintrags. Hinweis: Wenn Sie mehr als einen Menüeintrag erstellt haben, werden die Einträge in einem Untermenü platziert. Der übergeordnete Eintrag des Untermenüs wird mit dem Namen der Erweiterung beschriftet.
    - `targetUrlPatterns` {{optional_inline}}
      - : `array` von `string`. Ähnlich wie `documentUrlPatterns`, ermöglicht aber das Filtern anhand des Attributs `href` von Anchor-Tags und des Attributs `src` von img/audio/video-Tags. Dieser Parameter unterstützt jedes URL-Schema, auch solche, die in einem Übereinstimmungsmuster normalerweise nicht zulässig sind.
    - `title` {{optional_inline}}
      - : `string`. Der Text, der im Eintrag angezeigt wird. Erforderlich, sofern `type` nicht "separator" ist.

        Sie können `%s` in der Zeichenfolge verwenden. Wenn Sie dies in einem Menüeintrag tun und beim Anzeigen des Menüs Text auf der Seite ausgewählt ist, wird der ausgewählte Text in den Titel eingefügt. Wenn `title` beispielsweise "Translate '%s' to Pig Latin" lautet, der Benutzer das Wort "cool" auswählt und anschließend das Menü aktiviert, lautet der Titel des Menüeintrags: "Translate 'cool' to Pig Latin".

        Wenn der Titel ein kaufmännisches Und-Zeichen „&“ enthält, wird das nächste Zeichen als Zugriffstaste für den Eintrag verwendet und das kaufmännische Und-Zeichen nicht angezeigt. Ausnahmen sind:
        - Wenn das nächste Zeichen ebenfalls ein kaufmännisches Und-Zeichen ist, wird ein einzelnes kaufmännisches Und-Zeichen angezeigt und keine Zugriffstaste festgelegt. Mit „&&“ wird also ein einzelnes kaufmännisches Und-Zeichen angezeigt.
        - Wenn die nächsten Zeichen die Einfügeanweisung „%s“ sind, wird das kaufmännische Und-Zeichen nicht angezeigt und keine Zugriffstaste festgelegt.
        - Wenn das kaufmännische Und-Zeichen das letzte Zeichen des Titels ist, wird es nicht angezeigt und keine Zugriffstaste festgelegt.

        Nur das erste kaufmännische Und-Zeichen wird verwendet, um eine Zugriffstaste festzulegen. Nachfolgende kaufmännische Und-Zeichen werden nicht angezeigt und legen keine weiteren Zugriffstasten fest. Daher wird „\&A and \&B“ als „A and B“ angezeigt und „A“ als Zugriffstaste festgelegt.

        In einigen lokalisierten Versionen von Firefox (Japanisch und Chinesisch) wird die Zugriffstaste in Klammern an die Menübeschriftung angehängt, _es sei denn_, der Menütitel selbst endet bereits mit der Zugriffstaste (beispielsweise `"toolkit(&K)"`). Weitere Einzelheiten finden Sie unter [Firefox-Bug 1647373](https://bugzil.la/1647373).

    - `type` {{optional_inline}}
      - : {{WebExtAPIRef('menus.ItemType')}}. Der Typ des Menüeintrags: "normal", "checkbox", "radio" oder "separator". Der Standardwert ist "normal".
    - `viewTypes` {{optional_inline}}
      - : {{WebExtAPIRef('extension.ViewType')}}. Liste der Ansichtstypen, in denen der Menüeintrag angezeigt wird. Standardmäßig wird er in jeder Ansicht angezeigt, auch in solchen ohne `viewType`.
    - `visible` {{optional_inline}}
      - : `boolean`. Gibt an, ob der Eintrag im Menü angezeigt wird. Der Standardwert ist `true`.

- `callback` {{optional_inline}}
  - : `function`. Wird aufgerufen, wenn der Eintrag erstellt wurde. Falls beim Erstellen des Eintrags Probleme aufgetreten sind, stehen Einzelheiten in {{WebExtAPIRef('runtime.lastError')}} zur Verfügung.

### Rückgabewert

`integer` oder `string`. Die `ID` des neu erstellten Eintrags.

## Beispiele

Dieses Beispiel erstellt einen Kontextmenüeintrag, der angezeigt wird, wenn der Benutzer Text auf der Seite ausgewählt hat. Der ausgewählte Text wird lediglich in der Konsole ausgegeben:

```js
browser.menus.create({
  id: "log-selection",
  title: "Log '%s' to the console",
  contexts: ["selection"],
});

browser.menus.onClicked.addListener((info, tab) => {
  if (info.menuItemId === "log-selection") {
    console.log(info.selectionText);
  }
});
```

Dieses Beispiel fügt zwei Optionsfeldeinträge hinzu, mit denen Sie der Seite einen grünen oder blauen Rahmen zuweisen können. Für dieses Beispiel ist die [Berechtigung `activeTab`](/de/docs/Mozilla/Add-ons/WebExtensions/activeTab_permission) erforderlich.

```js
function onCreated() {
  if (browser.runtime.lastError) {
    console.log("error creating item:", browser.runtime.lastError);
  } else {
    console.log("item created successfully");
  }
}

browser.menus.create(
  {
    id: "radio-green",
    type: "radio",
    title: "Make it green",
    contexts: ["all"],
    checked: false,
  },
  onCreated,
);

browser.menus.create(
  {
    id: "radio-blue",
    type: "radio",
    title: "Make it blue",
    contexts: ["all"],
    checked: false,
  },
  onCreated,
);

let makeItBlue = 'document.body.style.border = "5px solid blue"';
let makeItGreen = 'document.body.style.border = "5px solid green"';

browser.menus.onClicked.addListener((info, tab) => {
  if (info.menuItemId === "radio-blue") {
    browser.tabs.executeScript(tab.id, {
      code: makeItBlue,
    });
  } else if (info.menuItemId === "radio-green") {
    browser.tabs.executeScript(tab.id, {
      code: makeItGreen,
    });
  }
});
```

{{WebExtExamples}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf der API [`chrome.contextMenus`](https://developer.chrome.com/docs/extensions/reference/api/contextMenus#method-create) von Chromium. Diese Dokumentation wurde aus [`context_menus.json`](https://chromium.googlesource.com/chromium/src/+/master/chrome/common/extensions/api/context_menus.json) im Chromium-Code abgeleitet.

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
