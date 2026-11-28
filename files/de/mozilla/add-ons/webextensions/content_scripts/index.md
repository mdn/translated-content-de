---
title: Content-Skripte
slug: Mozilla/Add-ons/WebExtensions/Content_scripts
l10n:
  sourceCommit: a7a29a52744438c207ab630908ce027b5d3c5de0
---

Ein Content-Skript ist ein Teil Ihrer Erweiterung, der im Kontext einer Webseite ausgeführt wird. Es kann Seiteninhalte mithilfe der standardmäßigen [Web-APIs](/de/docs/Web/API) lesen und ändern. Content-Skripte verhalten sich ähnlich wie Skripte, die Teil einer Website sind, etwa solche, die über das Element {{HTMLElement("script")}} geladen werden. Content-Skripte können jedoch nur auf Seiteninhalte zugreifen, wenn [Host-Berechtigungen für den Ursprung der Webseite erteilt wurden](#berechtigungen).

Content-Skripte können auf [einen kleinen Teil der WebExtension-APIs](#webextension-apis) zugreifen. Über ein Nachrichtensystem können sie jedoch [mit Hintergrundskripten kommunizieren](#kommunikation_mit_hintergrundskripten) und so indirekt auf die WebExtension-APIs zugreifen. [Hintergrundskripte](/de/docs/Mozilla/Add-ons/WebExtensions/Background_scripts) können auf alle [WebExtension-JavaScript-APIs](/de/docs/Mozilla/Add-ons/WebExtensions/API) zugreifen, aber nicht direkt auf den Inhalt von Webseiten.

## Content-Skripte laden

Sie können ein Content-Skript auf folgende Weise in eine Webseite laden:

1. Bei der Installation in Seiten, die einem URL-Muster entsprechen.
   - Mit dem Schlüssel [`content_scripts`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_scripts) in Ihrer `manifest.json` können Sie den Browser anweisen, ein Content-Skript zu laden, sobald er eine Seite lädt, deren URL [einem bestimmten Muster entspricht](/de/docs/Mozilla/Add-ons/WebExtensions/Match_patterns).
2. Zur Laufzeit in Seiten, die einem URL-Muster entsprechen.
   - Mit {{WebExtAPIRef("scripting.registerContentScripts()")}} oder (nur in Manifest V2 in Firefox) {{WebExtAPIRef("contentScripts")}} können Sie den Browser anweisen, ein Content-Skript zu laden, sobald er eine Seite lädt, deren URL [einem bestimmten Muster entspricht](/de/docs/Mozilla/Add-ons/WebExtensions/Match_patterns). (Dies ähnelt Methode 1, _mit dem Unterschied_, dass Sie Content-Skripte zur Laufzeit hinzufügen und entfernen können.)
3. Zur Laufzeit in bestimmte Tabs.
   - Mit {{WebExtAPIRef("scripting.executeScript()")}} oder (nur in Manifest V2) {{WebExtAPIRef("tabs.executeScript()")}} können Sie jederzeit ein Content-Skript in einen bestimmten Tab laden. (Zum Beispiel als Reaktion darauf, dass ein Benutzer auf eine [Browser-Aktion](/de/docs/Mozilla/Add-ons/WebExtensions/user_interface/Toolbar_button) klickt.)

Es gibt nur einen globalen Gültigkeitsbereich _pro Frame und pro Erweiterung_. Das bedeutet, dass Variablen eines Content-Skripts für alle anderen Content-Skripte zugänglich sind, unabhängig davon, wie das Content-Skript geladen wurde.

> [!NOTE]
> [Dynamische JS-Modulimporte](/de/docs/Web/JavaScript/Guide/Modules#dynamic_module_loading) funktionieren jetzt in Content-Skripten. Weitere Informationen finden Sie unter [Firefox-Bug 1536094](https://bugzil.la/1536094).
> Es sind nur URLs mit dem Schema _moz-extension_ zulässig; Daten-URLs sind damit ausgeschlossen ([Firefox-Bug 1587336](https://bugzil.la/1587336)).

### Dauerhafte Registrierung

Content-Skripte, die mit {{WebExtAPIRef("scripting.executeScript()")}} oder (nur in Manifest V2) {{WebExtAPIRef("tabs.executeScript()")}} geladen werden, werden auf Anforderung ausgeführt und bleiben nicht registriert.

Content-Skripte, die über den Schlüssel [`content_scripts`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_scripts) der Manifestdatei oder mit der API {{WebExtAPIRef("scripting.registerContentScripts()")}} beziehungsweise (nur in Manifest V2 in Firefox) {{WebExtAPIRef("contentScripts")}} definiert werden, bleiben standardmäßig registriert. Ihre Registrierung bleibt bei Neustarts und Updates des Browsers sowie bei Neustarts der Erweiterung bestehen.

Mit der API {{WebExtAPIRef("scripting.registerContentScripts()")}} können Sie ein Skript jedoch als nicht dauerhaft registriert definieren. Das kann beispielsweise nützlich sein, wenn Ihre Erweiterung im Auftrag eines Benutzers ein Content-Skript nur für die aktuelle Browsersitzung aktivieren soll.

## Berechtigungen, Einschränkungen und Beschränkungen

### Berechtigungen

Registrierte Content-Skripte werden nur ausgeführt, wenn der Erweiterung [Host-Berechtigungen](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions#host_permissions) für die Domain erteilt wurden.

Um Skripte programmatisch einzufügen, benötigt die Erweiterung entweder die [`activeTab`-Berechtigung](/de/docs/Mozilla/Add-ons/WebExtensions/activeTab_permission) oder [Host-Berechtigungen](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions#host_permissions). Für die Verwendung von Methoden der API {{WebExtAPIRef("scripting")}} ist die `scripting`-Berechtigung erforderlich.

Bei der Installation kann eine Erweiterung Host-Berechtigungen für Hosts anfordern, die in den `matches`-Listen des Manifest-Schlüssels `content_scripts` stehen. Benutzer können Host-Berechtigungen nach der Installation der Erweiterung erteilen oder verweigern.

### Eingeschränkte Domains

Sowohl bei [Host-Berechtigungen](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions#host_permissions) als auch bei der [`activeTab`-Berechtigung](/de/docs/Mozilla/Add-ons/WebExtensions/activeTab_permission) gibt es Ausnahmen für bestimmte Domains. Auf diesen Domains wird die Ausführung von Content-Skripten blockiert, beispielsweise um Benutzer davor zu schützen, dass eine Erweiterung über spezielle Seiten ihre Berechtigungen ausweitet.

In Firefox betrifft dies folgende Domains:

- accounts-static.cdn.mozilla.net
- accounts.firefox.com
- addons.cdn.mozilla.net
- addons.mozilla.org
- api.accounts.firefox.com
- content.cdn.mozilla.net
- discovery.addons.mozilla.org
- install.mozilla.org
- oauth.accounts.firefox.com
- profile.accounts.firefox.com
- support.mozilla.org
- sync.services.mozilla.com

Andere Browser schränken den Zugriff auf Websites, von denen Erweiterungen installiert werden können, auf ähnliche Weise ein. In Chrome ist beispielsweise der Zugriff auf chrome.google.com eingeschränkt.

> [!NOTE]
> Da diese Einschränkungen auch addons.mozilla.org betreffen, stellen Benutzer, die Ihre Erweiterung unmittelbar nach der Installation verwenden möchten, möglicherweise fest, dass sie nicht funktioniert. Um dies zu vermeiden, sollten Sie einen entsprechenden Hinweis oder eine [Einführungsseite](https://extensionworkshop.com/documentation/develop/onboard-upboard-offboard-users/) hinzufügen, die Benutzer von `addons.mozilla.org` wegführt.

Die Menge der Domains kann durch Unternehmensrichtlinien weiter eingeschränkt werden: Firefox erkennt die Richtlinie `restricted_domains`, die unter [ExtensionSettings in mozilla/policy-templates](https://github.com/mozilla/policy-templates/blob/master/README.md#extensionsettings) dokumentiert ist. Die Chrome-Richtlinie `runtime_blocked_hosts` ist unter [ExtensionSettings-Richtlinie konfigurieren](https://support.google.com/chrome/a/answer/9867568) dokumentiert.

### Beschränkungen

Standardmäßig werden Content-Skripte nicht auf Seiten mit `about:blank`, `about:srcdoc`, `data:` oder `blob:` ausgeführt. Um ihre Ausführung dort zu ermöglichen, verwenden Sie die Option [`match_origin_as_fallback`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_scripts#match_origin_as_fallback) im Manifest-Schlüssel `content_scripts` oder die Option [`matchOriginAsFallback`](/de/docs/Mozilla/Add-ons/WebExtensions/API/scripting/RegisteredContentScript#matchoriginasfallback) in der API `scripting`.

Erweiterungen können keine Content-Skripte in privilegierte Seiten der Browseroberfläche (etwa `about:debugging`, `about:addons`, die Leseansicht, die Quelltextansicht oder den PDF-Betrachter) oder in [Erweiterungsseiten](/de/docs/Mozilla/Add-ons/WebExtensions/user_interface/Extension_pages) einfügen.

Wenn eine Erweiterung Code dynamisch auf einer Erweiterungsseite ausführen möchte, kann sie ein Skript in die Seite einbinden. Dieses Skript enthält den auszuführenden Code und registriert einen {{WebExtAPIRef("runtime.onMessage")}}-Listener, über den sich der Code ausführen lässt. Die Erweiterung kann dann eine Nachricht an den Listener senden, um die Ausführung auszulösen.

## Umgebung von Content-Skripten

### DOM-Zugriff

Content-Skripte können auf das DOM der Seite zugreifen und es ändern, genau wie gewöhnliche Seitenskripte. Sie können auch Änderungen am DOM erkennen, die von Seitenskripten vorgenommen wurden.

Content-Skripte erhalten jedoch eine „saubere“ Sicht auf das DOM. Das bedeutet:

- Content-Skripte können keine JavaScript-Variablen sehen, die von Seitenskripten definiert wurden.
- Wenn ein Seitenskript eine integrierte DOM-Eigenschaft neu definiert, sieht das Content-Skript die ursprüngliche Version der Eigenschaft und nicht die neu definierte Version.

Wie unter [„Umgebung von Content-Skripten“ bei den Chrome-Inkompatibilitäten](/de/docs/Mozilla/Add-ons/WebExtensions/Chrome_incompatibilities#content_script_environment) beschrieben, unterscheidet sich dieses Verhalten je nach Browser:

- In Firefox wird dieses Verhalten als [Xray-Sicht](/de/docs/Mozilla/Add-ons/WebExtensions/Sharing_objects_with_page_scripts#xray_vision_in_firefox) bezeichnet.
  Ein Content-Skript kann auf JavaScript-Objekte aus seinem globalen Gültigkeitsbereich oder auf Xray-umhüllte Versionen von der Webseite treffen. Auf gewöhnlichen Webseiten ist {{jsxref("globalThis")}} identisch mit `window`. In Firefox-Content-Skripten ist `globalThis` dagegen ein eigenständiges Objekt, das von `window` erbt. Für die Verfügbarkeit globaler APIs macht dieser Unterschied häufig keinen praktischen Unterschied. Eine Ausnahme besteht, wenn der globale Gültigkeitsbereich eine Definition einer Standard-API enthält, die die Definition in `window` verdeckt, wie etwa bei [`structuredClone` in Content-Skripten](/de/docs/Mozilla/Add-ons/WebExtensions/Sharing_objects_with_page_scripts#structuredclone).

- In Chrome wird dieses Verhalten durch eine [isolierte Welt](https://chromium.googlesource.com/chromium/src/+/master/third_party/blink/renderer/bindings/core/v8/V8BindingDesign.md#world) erzwungen, die einen grundlegend anderen Ansatz verwendet.

Betrachten Sie eine Webseite wie diese:

```html
<!doctype html>
<html lang="en-US">
  <head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8" />
  </head>

  <body>
    <script src="page-scripts/page-script.js"></script>
  </body>
</html>
```

Das Skript `page-script.js` führt Folgendes aus:

```js
// page-script.js

// add a new element to the DOM
let p = document.createElement("p");
p.textContent = "This paragraph was added by a page script.";
p.setAttribute("id", "page-script-para");
document.body.appendChild(p);

// define a new property on the window
window.foo = "This global variable was added by a page script";

// redefine the built-in window.confirm() function
window.confirm = () => {
  alert("The page script has also redefined 'confirm'");
};
```

Nun fügt eine Erweiterung ein Content-Skript in die Seite ein:

```js
// content-script.js

// can access and modify the DOM
let pageScriptPara = document.getElementById("page-script-para");
pageScriptPara.style.backgroundColor = "blue";

// can't see properties added by page-script.js
console.log(window.foo); // undefined

// sees the original form of redefined properties
window.confirm("Are you sure?"); // calls the original window.confirm()
```

Umgekehrt gilt dasselbe: Seitenskripte können JavaScript-Eigenschaften, die von Content-Skripten hinzugefügt wurden, nicht sehen.

Content-Skripte können sich somit darauf verlassen, dass sich DOM-Eigenschaften vorhersehbar verhalten, ohne befürchten zu müssen, dass ihre Variablen mit Variablen des Seitenskripts kollidieren.

Eine praktische Folge dieses Verhaltens ist, dass ein Content-Skript keinen Zugriff auf JavaScript-Bibliotheken hat, die von der Seite geladen wurden. Wenn die Seite beispielsweise jQuery einbindet, kann das Content-Skript nicht darauf zugreifen.

Wenn ein Content-Skript eine JavaScript-Bibliothek benötigt, sollte die Bibliothek selbst als Content-Skript _zusammen mit_ dem Content-Skript eingefügt werden, das sie verwenden möchte:

```json
"content_scripts": [
  {
    "matches": ["*://*.mozilla.org/*"],
    "js": ["jquery.js", "content-script.js"]
  }
]
```

> [!NOTE]
> Firefox stellt [cloneInto()](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts/cloneInto) und [exportFunction()](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts/exportFunction) bereit. Damit können Content-Skripte auf JavaScript-Objekte zugreifen, die von Seitenskripten erstellt wurden, und ihre eigenen JavaScript-Objekte für Seitenskripte verfügbar machen.
>
> Weitere Informationen finden Sie unter [Objekte mit Seitenskripten teilen](/de/docs/Mozilla/Add-ons/WebExtensions/Sharing_objects_with_page_scripts).

### WebExtension-APIs

Zusätzlich zu den standardmäßigen DOM-APIs können Content-Skripte diese WebExtension-APIs verwenden:

**Aus [`extension`](/de/docs/Mozilla/Add-ons/WebExtensions/API/extension):**

- [`getURL()`](/de/docs/Mozilla/Add-ons/WebExtensions/API/extension/getURL)
- [`inIncognitoContext`](/de/docs/Mozilla/Add-ons/WebExtensions/API/extension/inIncognitoContext)

**Aus [`runtime`](/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime):**

- [`connect()`](/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/connect)
- {{WebExtAPIRef("runtime.getDocumentId()","getDocumentId()")}}
- {{WebExtAPIRef("runtime.getFrameId()","getFrameId()")}}
- [`getManifest()`](/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/getManifest)
- {{WebExtAPIRef("runtime.getVersion()","getVersion()")}}
- [`getURL()`](/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/getURL)
- [`onConnect`](/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/onConnect)
- [`onMessage`](/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/onMessage)
- [`sendMessage()`](/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/sendMessage)

**Aus [`i18n`](/de/docs/Mozilla/Add-ons/WebExtensions/API/i18n):**

- [`getMessage()`](/de/docs/Mozilla/Add-ons/WebExtensions/API/i18n/getMessage)
- [`getAcceptLanguages()`](/de/docs/Mozilla/Add-ons/WebExtensions/API/i18n/getAcceptLanguages)
- [`getUILanguage()`](/de/docs/Mozilla/Add-ons/WebExtensions/API/i18n/getUILanguage)
- [`detectLanguage()`](/de/docs/Mozilla/Add-ons/WebExtensions/API/i18n/detectLanguage)

**Aus [`menus`](/de/docs/Mozilla/Add-ons/WebExtensions/API/menus):**

- [`getTargetElement`](/de/docs/Mozilla/Add-ons/WebExtensions/API/menus/getTargetElement)

**Alles aus:**

- [`storage`](/de/docs/Mozilla/Add-ons/WebExtensions/API/storage)

### XHR und Fetch

Content-Skripte können mit den gewöhnlichen APIs [`window.XMLHttpRequest`](/de/docs/Web/API/XMLHttpRequest) und [`window.fetch()`](/de/docs/Web/API/Fetch_API) Anfragen stellen.

> [!NOTE]
> In Firefox mit Manifest V2 erfolgen Anfragen von Content-Skripten (beispielsweise mit [`fetch()`](/de/docs/Web/API/Fetch_API/Using_Fetch)) im Kontext einer Erweiterung. Deshalb müssen Sie eine absolute URL angeben, um auf Seiteninhalte zu verweisen.
>
> In Chrome und Firefox mit Manifest V3 erfolgen diese Anfragen im Kontext der Seite, sodass sie an eine relative URL gesendet werden. Beispielsweise wird `/api` an `https://«current page URL»/api` gesendet.

Content-Skripte haben dieselben domainübergreifenden Berechtigungen wie der Rest der Erweiterung: Wenn die Erweiterung über den Schlüssel [`permissions`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions) in `manifest.json` domainübergreifenden Zugriff für eine Domain angefordert hat, erhalten auch ihre Content-Skripte Zugriff auf diese Domain.

> [!NOTE]
> Bei Verwendung von Manifest V3 können Content-Skripte ursprungsübergreifende Anfragen stellen, wenn der Zielserver dies über [CORS](/de/docs/Web/HTTP/Guides/CORS) zulässt. Host-Berechtigungen gelten jedoch nicht für Content-Skripte, wohl aber weiterhin für gewöhnliche Erweiterungsseiten.

Dies wird erreicht, indem dem Content-Skript XHR- und Fetch-Instanzen mit erweiterten Berechtigungen bereitgestellt werden. Als Nebeneffekt werden die Header [`Origin`](/de/docs/Web/HTTP/Reference/Headers/Origin) und [`Referer`](/de/docs/Web/HTTP/Reference/Headers/Referer) nicht so gesetzt wie bei einer Anfrage von der Seite selbst. Das ist oft erwünscht, damit die Anfrage ihren ursprungsübergreifenden Charakter nicht preisgibt.

> [!NOTE]
> In Firefox mit Manifest V2 können Erweiterungen, die Anfragen so ausführen müssen, als würden sie vom Seiteninhalt selbst gesendet, stattdessen `content.XMLHttpRequest` und `content.fetch()` verwenden.
>
> Bei browserübergreifenden Erweiterungen muss die Verfügbarkeit dieser Methoden durch Feature-Erkennung geprüft werden.
>
> In Manifest V3 ist dies nicht möglich, da `content.XMLHttpRequest` und `content.fetch()` nicht verfügbar sind.

> [!NOTE]
> In Chrome ab Version 73 und in Firefox ab Version 101 bei Verwendung von Manifest V3 unterliegen Content-Skripte derselben [CORS](/de/docs/Web/HTTP/Guides/CORS)-Richtlinie wie die Seite, auf der sie ausgeführt werden. Nur Hintergrundskripte verfügen über erweiterte domainübergreifende Berechtigungen. Siehe [Änderungen an ursprungsübergreifenden Anfragen in Content-Skripten von Chrome-Erweiterungen](https://www.chromium.org/Home/chromium-security/extension-content-script-fetches/).

### Sichere Kontexte

Seiten, die über HTTPS oder aus einer anderen vertrauenswürdigen Quelle wie `localhost` geladen werden, bieten einen [sicheren Kontext](/de/docs/Web/Security/Defenses/Secure_Contexts). Einige Web-APIs, etwa [`crypto.subtle`](/de/docs/Web/API/Crypto/subtle) und [`navigator.geolocation`](/de/docs/Web/API/Navigator/geolocation), sind nur in sicheren Kontexten verfügbar. Diese eingeschränkten APIs stellen Informationen oder Funktionen bereit, deren Nutzung auf einer Seite riskant wäre, die ein Angreifer manipulieren könnte.

Content-Skripte werden im Kontext der Seite ausgeführt, in die sie eingefügt wurden. Daher gilt die Einschränkung für diese APIs auch für Content-Skripte: Ein Content-Skript, das in einem unsicheren Kontext ausgeführt wird, kann keine Web-API verwenden, die einen sicheren Kontext erfordert – selbst wenn der Rest der Erweiterung weiterhin darauf zugreifen kann.

> [!NOTE]
> In Firefox kann die auf sichere Kontexte beschränkte API [`PointerEvent.getCoalescedEvents()`](/de/docs/Web/API/PointerEvent/getCoalescedEvents) aus Content-Skripten in unsicheren Kontexten aufgerufen werden.

## Kommunikation mit Hintergrundskripten

Content-Skripte können die meisten WebExtension-APIs zwar nicht direkt verwenden, aber über die Messaging-APIs mit den Hintergrundskripten der Erweiterung kommunizieren. Dadurch können sie indirekt auf dieselben APIs zugreifen wie die Hintergrundskripte.

Für die Kommunikation zwischen Hintergrundskripten und Content-Skripten gibt es zwei grundlegende Muster:

- Sie können **einmalige Nachrichten** senden (optional mit einer Antwort).
- Sie können eine **länger bestehende Verbindung zwischen beiden Seiten** herstellen und darüber Nachrichten austauschen.

Firefox serialisiert Nachrichten mit dem Structured-Clone-Algorithmus, während Chrome und Safari standardmäßig JSON-Serialisierung verwenden. In Chrome und Safari kann eine Erweiterung das Format mit dem Manifest-Schlüssel [`message_serialization`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/message_serialization) auswählen. Weitere Informationen finden Sie unter [Algorithmus zum Klonen von Daten](/de/docs/Mozilla/Add-ons/WebExtensions/Chrome_incompatibilities#data_cloning_algorithm).

### Einmalige Nachrichten

Zum Senden einmaliger Nachrichten mit optionaler Antwort können Sie die folgenden APIs verwenden:

<table class="fullwidth-table standard-table">
  <thead>
    <tr>
      <th scope="row"></th>
      <th scope="col">Im Content-Skript</th>
      <th scope="col">Im Hintergrundskript</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Nachricht senden</th>
      <td>
        <code
          ><a
            href="/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/sendMessage"
            >browser.runtime.sendMessage()</a
          ></code
        >
      </td>
      <td>
        <code
          ><a
            href="/de/docs/Mozilla/Add-ons/WebExtensions/API/tabs/sendMessage"
            >browser.tabs.sendMessage()</a
          ></code
        >
      </td>
    </tr>
    <tr>
      <th scope="row">Nachricht empfangen</th>
      <td>
        <code
          ><a
            href="/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/onMessage"
            >browser.runtime.onMessage</a
          ></code
        >
      </td>
      <td>
        <code
          ><a
            href="/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/onMessage"
            >browser.runtime.onMessage</a
          ></code
        >
      </td>
    </tr>
  </tbody>
</table>

Das folgende Content-Skript lauscht beispielsweise auf Klickereignisse auf der Webseite.

Wenn auf einen Link geklickt wurde, sendet es eine Nachricht mit der Ziel-URL an die Hintergrundseite:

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

Das Hintergrundskript lauscht auf diese Nachrichten und zeigt mithilfe der API [`notifications`](/de/docs/Mozilla/Add-ons/WebExtensions/API/notifications) eine Benachrichtigung an:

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

(Dieser Beispielcode wurde leicht vom Beispiel [notify-link-clicks-i18n](https://github.com/mdn/webextensions-examples/tree/main/notify-link-clicks-i18n) auf GitHub angepasst.)

### Verbindungsbasierte Nachrichtenübermittlung

Das Senden einmaliger Nachrichten kann umständlich werden, wenn Sie viele Nachrichten zwischen einem Hintergrundskript und einem Content-Skript austauschen. Eine Alternative besteht darin, eine länger bestehende Verbindung zwischen den beiden Kontexten herzustellen und darüber Nachrichten auszutauschen.

Beide Seiten verfügen über ein [`runtime.Port`](/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/Port)-Objekt, mit dem sie Nachrichten austauschen können.

So stellen Sie die Verbindung her:

- Eine Seite lauscht mit [`runtime.onConnect`](/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/onConnect) auf Verbindungen.
- Die andere Seite ruft Folgendes auf:
  - [`tabs.connect()`](/de/docs/Mozilla/Add-ons/WebExtensions/API/tabs/connect) (für eine Verbindung zu einem Content-Skript)
  - [`runtime.connect()`](/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/connect) (für eine Verbindung zu einem Hintergrundskript)

Der Aufruf gibt ein [`runtime.Port`](/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/Port)-Objekt zurück.

- Dem [`runtime.onConnect`](/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/onConnect)-Listener wird ein eigenes [`runtime.Port`](/de/docs/Mozilla/Add-ons/WebExtensions/API/runtime/Port)-Objekt übergeben.

Sobald beide Seiten über einen Port verfügen, können sie:

- Nachrichten mit `runtime.Port.postMessage()` senden
- Nachrichten mit `runtime.Port.onMessage()` empfangen

Das folgende Content-Skript führt beispielsweise unmittelbar nach dem Laden Folgendes aus:

- Es stellt eine Verbindung zum Hintergrundskript her.
- Es speichert den `Port` in der Variablen `myPort`.
- Es lauscht auf Nachrichten über `myPort` (und protokolliert sie).
- Es verwendet `myPort`, um Nachrichten an das Hintergrundskript zu senden, wenn der Benutzer auf das Dokument klickt.

```js
// content-script.js

let myPort = browser.runtime.connect({ name: "port-from-cs" });
myPort.postMessage({ greeting: "hello from content script" });

myPort.onMessage.addListener((m) => {
  console.log("In content script, received message from background script: ");
  console.log(m.greeting);
});

document.body.addEventListener("click", () => {
  myPort.postMessage({ greeting: "they clicked the page!" });
});
```

Das zugehörige Hintergrundskript:

- Es lauscht auf Verbindungsversuche des Content-Skripts.
- Wenn es einen Verbindungsversuch empfängt:
  - Es speichert den Port in einer Variablen namens `portFromCS`.
  - Es sendet über den Port eine Nachricht an das Content-Skript.
  - Es beginnt, auf über den Port empfangene Nachrichten zu lauschen, und protokolliert sie.

- Es sendet mithilfe von `portFromCS` Nachrichten an das Content-Skript, wenn der Benutzer auf die Browser-Aktion der Erweiterung klickt.

```js
// background-script.js

let portFromCS;

function connected(p) {
  portFromCS = p;
  portFromCS.postMessage({ greeting: "hi there content script!" });
  portFromCS.onMessage.addListener((m) => {
    portFromCS.postMessage({
      greeting: `In background script, received message from content script: ${m.greeting}`,
    });
  });
}

browser.runtime.onConnect.addListener(connected);

browser.browserAction.onClicked.addListener(() => {
  portFromCS.postMessage({ greeting: "they clicked the button!" });
});
```

#### Mehrere Content-Skripte

Wenn mehrere Content-Skripte gleichzeitig kommunizieren, kann es sinnvoll sein, die Verbindungen zu ihnen in einem Array zu speichern.

```js
// background-script.js

let ports = [];

function connected(p) {
  ports[p.sender.tab.id] = p;
  // …
}

browser.runtime.onConnect.addListener(connected);

browser.browserAction.onClicked.addListener(() => {
  ports.forEach((p) => {
    p.postMessage({ greeting: "they clicked the button!" });
  });
});
```

### Zwischen einmaligen Nachrichten und verbindungsbasierter Nachrichtenübermittlung wählen

Welche Art der Nachrichtenübermittlung Sie wählen, hängt davon ab, wie Ihre Erweiterung sie voraussichtlich nutzen wird.

Folgende Vorgehensweisen werden empfohlen:

- **Verwenden Sie einmalige Nachrichten, wenn …**
  - auf eine Nachricht nur eine Antwort erwartet wird.
  - nur wenige Skripte auf eingehende Nachrichten lauschen ({{WebExtAPIRef("runtime.onMessage")}}-Aufrufe).
- **Verwenden Sie verbindungsbasierte Nachrichtenübermittlung, wenn …**
  - Skripte über einen längeren Zeitraum mehrere Nachrichten austauschen.
  - die Erweiterung den Fortschritt einer Aufgabe oder deren Unterbrechung erkennen muss oder eine per Nachricht angestoßene Aufgabe unterbrechen möchte.

## Kommunikation mit der Webseite

Standardmäßig haben Content-Skripte keinen Zugriff auf Objekte, die von Seitenskripten erstellt wurden. Sie können jedoch über die DOM-APIs [`window.postMessage`](/de/docs/Web/API/Window/postMessage) und [`window.addEventListener`](/de/docs/Web/API/EventTarget/addEventListener) mit Seitenskripten kommunizieren.

Zum Beispiel:

```js
// page-script.js

let messenger = document.getElementById("from-page-script");

messenger.addEventListener("click", messageContentScript);

function messageContentScript() {
  window.postMessage(
    {
      direction: "from-page-script",
      message: "Message from the page",
    },
    "*",
  );
}
```

```js
// content-script.js

window.addEventListener("message", (event) => {
  if (
    event.source === window &&
    event?.data?.direction === "from-page-script"
  ) {
    alert(`Content script received message: "${event.data.message}"`);
  }
});
```

Ein vollständiges, funktionsfähiges Beispiel finden Sie auf der [Demoseite auf GitHub](https://mdn.github.io/webextensions-examples/content-script-page-script-messaging.html). Folgen Sie dort den Anweisungen.

> [!WARNING]
> Seien Sie sehr vorsichtig, wenn Sie auf diese Weise mit nicht vertrauenswürdigen Webinhalten interagieren! Erweiterungen sind privilegierter Code und können über weitreichende Fähigkeiten verfügen. Bösartige Webseiten können sie leicht dazu verleiten, diese Fähigkeiten einzusetzen.
>
> Ein einfaches Beispiel: Angenommen, der Code des Content-Skripts, der die Nachricht empfängt, führt Folgendes aus:
>
> ```js example-bad
> // content-script.js
>
> window.addEventListener("message", (event) => {
>   if (
>     event.source === window &&
>     event?.data?.direction === "from-page-script"
>   ) {
>     eval(event.data.message);
>   }
> });
> ```
>
> Nun kann das Seitenskript beliebigen Code mit allen Berechtigungen des Content-Skripts ausführen.

## `eval()` in Content-Skripten verwenden

> [!NOTE]
> `eval()` ist in Manifest V3 nicht verfügbar.

- In Chrome
  - : {{jsxref("Global_Objects/eval", "eval")}} führt Code immer im Kontext des **Content-Skripts** aus, nicht im Kontext der Seite.
- In Firefox
  - : Wenn Sie `eval()` aufrufen, wird Code im Kontext des **Content-Skripts** ausgeführt.

    Wenn Sie `window.eval()` aufrufen, wird Code im Kontext der **Seite** ausgeführt.

Betrachten Sie beispielsweise ein Content-Skript wie dieses:

```js
// content-script.js

window.eval("window.x = 1;");
eval("window.y = 2");

console.log(`In content script, window.x: ${window.x}`);
console.log(`In content script, window.y: ${window.y}`);

window.postMessage(
  {
    message: "check",
  },
  "*",
);
```

Dieser Code erstellt mit `window.eval()` und `eval()` lediglich die Variablen `x` und `y`, protokolliert ihre Werte und sendet anschließend eine Nachricht an die Seite.

Wenn das Seitenskript die Nachricht empfängt, protokolliert es dieselben Variablen:

```js
window.addEventListener("message", (event) => {
  if (event.source === window && event.data && event.data.message === "check") {
    console.log(`In page script, window.x: ${window.x}`);
    console.log(`In page script, window.y: ${window.y}`);
  }
});
```

In Chrome ergibt sich eine Ausgabe wie diese:

```plain
In content script, window.x: 1
In content script, window.y: 2
In page script, window.x: undefined
In page script, window.y: undefined
```

In Firefox ergibt sich eine Ausgabe wie diese:

```plain
In content script, window.x: undefined
In content script, window.y: 2
In page script, window.x: 1
In page script, window.y: undefined
```

Dasselbe gilt für [`setTimeout()`](/de/docs/Web/API/Window/setTimeout), [`setInterval()`](/de/docs/Web/API/Window/setInterval) und [`Function()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Function).

> [!WARNING]
> Seien Sie sehr vorsichtig, wenn Sie Code im Kontext der Seite ausführen!
>
> Die Umgebung der Seite wird von möglicherweise bösartigen Webseiten kontrolliert. Diese können Objekte, mit denen Sie interagieren, so neu definieren, dass sie sich unerwartet verhalten:
>
> ```js example-bad
> // page.js redefines console.log
>
> let original = console.log;
>
> console.log = () => {
>   original(true);
> };
> ```
>
> ```js example-bad
> // content-script.js calls the redefined version
>
> window.eval("console.log(false)");
> ```
