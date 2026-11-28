---
title: Inkompatibilitäten mit Chrome
slug: Mozilla/Add-ons/WebExtensions/Chrome_incompatibilities
l10n:
  sourceCommit: a7a29a52744438c207ab630908ce027b5d3c5de0
---

Die WebExtension-APIs sollen mit allen wichtigen Browsern kompatibel sein, damit Erweiterungen mit möglichst wenigen Änderungen in jedem Browser funktionieren.

Zwischen Chrome (und Chromium-basierten Browsern), Firefox und Safari gibt es jedoch erhebliche Unterschiede. Insbesondere:

- Die Unterstützung für WebExtension-APIs unterscheidet sich je nach Browser. Einzelheiten finden Sie unter [Browser-Unterstützung für JavaScript-APIs](/de/docs/Mozilla/Add-ons/WebExtensions/Browser_support_for_JavaScript_APIs).
- Die Unterstützung für `manifest.json`-Schlüssel unterscheidet sich je nach Browser. Weitere Einzelheiten finden Sie im Abschnitt [„Browser-Kompatibilität“](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json#browser_compatibility) auf der Seite zu [`manifest.json`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json).

Der Rest dieser Seite beschreibt diese und weitere Inkompatibilitäten.

Die Unterstützung für den `browser`-Namensraum und Promises ist keine Ursache für Inkompatibilitäten mehr. Siehe [Frühere Unterschiede](#frühere_unterschiede).

## JavaScript-APIs

### Teilweise unterstützte APIs

Die Seite [Browser-Unterstützung für JavaScript-APIs](/de/docs/Mozilla/Add-ons/WebExtensions/Browser_support_for_JavaScript_APIs) enthält Kompatibilitätstabellen für alle APIs, die in Firefox zumindest teilweise unterstützt werden. Gibt es Einschränkungen bei der Unterstützung einer API-Methode, einer Eigenschaft, eines Typs oder eines Events, wird dies in den Tabellen durch ein Sternchen „\*“ gekennzeichnet. Wenn Sie das Sternchen auswählen, wird die Tabelle um einen Hinweis zur jeweiligen Einschränkung erweitert.

Die Tabellen werden aus Kompatibilitätsdaten erstellt, die als [JSON-Dateien auf GitHub](https://github.com/mdn/browser-compat-data) gespeichert sind.

Der Rest dieses Abschnitts beschreibt die wichtigsten Kompatibilitätsprobleme, die Sie bei der Entwicklung einer browserübergreifenden Erweiterung berücksichtigen sollten. Prüfen Sie auch die Browser-Kompatibilitätstabellen, da sie zusätzliche Informationen enthalten können.

#### Notifications API

Für `notifications.create()` mit `type "basic"` gilt:

- **In Firefox**: `iconUrl` ist optional.
- **In Chrome**: `iconUrl` ist erforderlich.

Wenn der Benutzer auf eine Benachrichtigung klickt:

- **In Firefox**: Die Benachrichtigung wird sofort entfernt.
- **In Chrome**: Das ist nicht der Fall.

Wenn Sie `notifications.create()` mehrmals kurz hintereinander aufrufen:

- **In Firefox**: Die Benachrichtigungen werden möglicherweise nicht angezeigt. Nachfolgende Aufrufe erst innerhalb der Callback-Funktion von `notifications.create()` auszuführen, stellt keine ausreichende Verzögerung dar, um dies zu verhindern.

#### Proxy API

Firefox und Chrome verfügen über eine Proxy API. Die beiden APIs sind jedoch unterschiedlich aufgebaut und nicht miteinander kompatibel.

- **In Firefox**: Proxys werden über die Eigenschaft [proxy.settings](/de/docs/Mozilla/Add-ons/WebExtensions/API/proxy/settings) festgelegt oder mithilfe von [proxy.onRequest](/de/docs/Mozilla/Add-ons/WebExtensions/API/proxy/onRequest) dynamisch als [ProxyInfo](/de/docs/Mozilla/Add-ons/WebExtensions/API/proxy/ProxyInfo) bereitgestellt.
  Weitere Informationen zur API finden Sie unter [proxy](/de/docs/Mozilla/Add-ons/WebExtensions/API/proxy).
- **In Chrome**: Proxy-Einstellungen werden in einem [`proxy.ProxyConfig`](https://developer.chrome.com/docs/extensions/reference/api/proxy#type-ProxyConfig)-Objekt definiert. Je nach Proxy-Einstellungen von Chrome können die Einstellungen [`proxy.ProxyRules`](https://developer.chrome.com/docs/extensions/reference/api/proxy#type-ProxyRules) oder ein [`proxy.PacScript`](https://developer.chrome.com/docs/extensions/reference/api/proxy#type-PacScript) enthalten. Proxys werden über die Eigenschaft [proxy.settings](https://developer.chrome.com/docs/extensions/reference/api/proxy#property-settings) festgelegt.
  Weitere Informationen zur API finden Sie unter [chrome.proxy](https://developer.chrome.com/docs/extensions/reference/api/proxy).

#### Sidebar API

Firefox und Chrome bieten nicht miteinander kompatible APIs für die Arbeit mit einer [Seitenleiste](/de/docs/Mozilla/Add-ons/WebExtensions/user_interface/Sidebars).

- **In Firefox (und Opera)**: Eine Seitenleiste wird mit dem Manifest-Schlüssel [`sidebar_action`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/sidebar_action) angegeben und mit der API {{WebExtAPIRef("sidebarAction")}} gesteuert.
- **In Chrome**: Eine anfängliche Seitenleiste kann mit dem Manifest-Schlüssel `side_panel` angegeben werden. Mit der [`sidePanel` API](https://developer.chrome.com/docs/extensions/reference/api/sidePanel) lassen sich die Panels anschließend steuern.

#### Tabs API

Bei Verwendung von `tabs.executeScript()` oder `tabs.insertCSS()` gilt:

- **In Firefox**: Übergebene relative URLs werden relativ zur URL der aktuellen Seite aufgelöst.
- **In Chrome**: Relative URLs werden relativ zur Basis-URL der Erweiterung aufgelöst.

Damit der Code browserübergreifend funktioniert, können Sie den Pfad als absolute URL angeben, die beim Stammverzeichnis der Erweiterung beginnt, wie hier gezeigt:

```plain
/path/to/script.js
```

Beim Aufruf von `tabs.remove()` gilt:

- **In Firefox**: Das von `tabs.remove()` zurückgegebene Promise wird nach dem `beforeunload`-Event erfüllt.
- **In Chrome**: Der Callback wartet nicht auf `beforeunload`.

#### WebRequest API

- **In Firefox:**
  - Anfragen können nur umgeleitet werden, wenn ihre ursprüngliche URL das Schema `http:` oder `https:` verwendet.
  - Die [`activeTab`-Berechtigung](/de/docs/Mozilla/Add-ons/WebExtensions/activeTab_permission) erlaubt es nicht, Netzwerkanfragen im aktuellen Tab abzufangen. (Siehe [Bug 1617479](https://bugzil.la/1617479).)
  - Für Systemanfragen (beispielsweise Aktualisierungen von Erweiterungen oder Vorschläge in der Suchleiste) werden keine Events ausgelöst.
    - **Ab Firefox 57:** Firefox macht eine Ausnahme für Erweiterungen, die {{WebExtAPIRef("webRequest.onAuthRequired")}} zur Proxy-Authentifizierung abfangen müssen. Siehe die Dokumentation zu {{WebExtAPIRef("webRequest.onAuthRequired")}}.

  - Wenn eine Erweiterung eine öffentliche URL (z. B. eine HTTPS-URL) auf eine [Erweiterungsseite](/de/docs/Mozilla/Add-ons/WebExtensions/user_interface/Extension_pages) umleiten möchte, muss ihre `manifest.json`-Datei einen [`web_accessible_resources`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/web_accessible_resources)-Schlüssel mit der URL der Erweiterungsseite enthalten.

    > [!NOTE]
    > _Jede_ Website kann auf diese URL verlinken oder zu ihr umleiten. Erweiterungen sollten sämtliche Eingaben (beispielsweise POST-Daten) daher so behandeln, als stammten sie aus einer nicht vertrauenswürdigen Quelle – wie es auch eine gewöhnliche Webseite tun sollte.

  - Einige der `browser.webRequest.*`-APIs erlauben die Rückgabe von Promises, die asynchron zu `webRequest.BlockingResponse` aufgelöst werden.

- **In Chrome:** Nur `webRequest.onAuthRequired` unterstützt ein asynchrones `webRequest.BlockingResponse`: Dazu wird `'asyncBlocking'` angegeben und ein Callback anstelle eines Promise verwendet.

#### Windows API

- **In Firefox:** `onFocusChanged` der API {{WebExtAPIRef("windows")}} wird bei einer Fokusänderung mehrfach ausgelöst.

### Nicht unterstützte APIs

#### Debugger API

- **In Firefox:** Die [debugger](https://developer.chrome.com/docs/extensions/reference/api/debugger) API von Chrome [ist nicht implementiert](https://bugzil.la/1316741).

#### DeclarativeContent API

- **In Firefox:** Die [declarativeContent](https://developer.chrome.com/docs/extensions/reference/api/declarativeContent) API von Chrome [ist nicht implementiert](https://bugzil.la/1435864). Außerdem wird Firefox die API `declarativeContent.RequestContentScript` [nicht unterstützen](https://bugzil.la/1323433#c16). Diese API wird selten verwendet und ist in stabilen Chrome-Versionen nicht verfügbar.

### Weitere Inkompatibilitäten

#### URLs in CSS

- **In Firefox:** URLs in eingefügten CSS-Dateien werden relativ zur _CSS-Datei_ aufgelöst.
- **In Chrome:** URLs in eingefügten CSS-Dateien werden relativ zu _der Seite, in die sie eingefügt werden_, aufgelöst.

#### Unterstützung für Dialoge auf Hintergrundseiten

- **In Firefox:** [`alert()`](/de/docs/Web/API/Window/alert), [`confirm()`](/de/docs/Web/API/Window/confirm) und [`prompt()`](/de/docs/Web/API/Window/prompt) werden auf Hintergrundseiten nicht unterstützt.

#### web_accessible_resources

- **In Firefox:** Ressourcen erhalten eine zufällige {{Glossary("UUID", "UUID")}}, die sich für jede Firefox-Instanz ändert: `moz-extension://«random-UUID»/«path»`. Diese Zufälligkeit kann bestimmte Vorhaben verhindern, beispielsweise das Hinzufügen der URL Ihrer Erweiterung zur CSP-Richtlinie einer anderen Domain.
- **In Chrome:** Wenn eine Ressource in `web_accessible_resources` aufgeführt ist, ist sie unter `chrome-extension://«your-extension-id»/«path»` zugänglich. Die Erweiterungs-ID bleibt für eine Erweiterung gleich.

#### Manifest-Eigenschaft „key“

- **In Firefox:** Da Firefox für `web_accessible_resources` zufällige UUIDs verwendet, wird diese Eigenschaft nicht unterstützt. Firefox-Erweiterungen können ihre Erweiterungs-ID über den Manifest-Schlüssel `browser_specific_settings.gecko.id` festlegen (siehe [browser_specific_settings.gecko](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/browser_specific_settings#firefox_gecko_properties)).
- **In Chrome:** Bei der Arbeit mit einer entpackten Erweiterung kann das Manifest eine [`"key"`-Eigenschaft](https://developer.chrome.com/docs/extensions/reference/manifest/key) enthalten, um die Erweiterungs-ID auf verschiedenen Rechnern gleich zu halten. Das ist vor allem bei der Arbeit mit `web_accessible_resources` nützlich.

#### HTTP(S)-Anfragen von Content-Skripten

- **In Firefox:** Wenn ein Content-Skript eine HTTP(S)-Anfrage stellt, _müssen_ Sie absolute URLs angeben.
- **In Chrome:** Wenn ein Content-Skript eine Anfrage (beispielsweise mit [`fetch()`](/de/docs/Web/API/Fetch_API/Using_Fetch)) an eine relative URL wie `/api` stellt, wird sie an `https://example.com/api` gesendet.

#### Umgebung von Content-Skripten

- **In Firefox:** Der globale Gültigkeitsbereich der [Content-Skript-Umgebung](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts#content_script_environment) ist nicht strikt gleich `window` ([Firefox-Bug 1208775](https://bugzil.la/1208775)). Genauer gesagt besteht der globale Gültigkeitsbereich (`globalThis`) wie üblich aus den Standardfunktionen von JavaScript, wobei `window` als Prototyp des globalen Gültigkeitsbereichs dient. Die meisten DOM-APIs werden über `window` von der Seite geerbt. Dabei schützt [Xray vision](/de/docs/Mozilla/Add-ons/WebExtensions/Sharing_objects_with_page_scripts#xray_vision_in_firefox) das Content-Skript vor Änderungen durch die Webseite. Ein Content-Skript kann auf JavaScript-Objekte aus seinem globalen Gültigkeitsbereich oder auf Xray-umhüllte Versionen von Objekten der Webseite treffen.
- **In Chrome:** Der globale Gültigkeitsbereich ist `window`, und die verfügbaren DOM-APIs sind im Allgemeinen unabhängig von der Webseite (abgesehen vom gemeinsam genutzten zugrunde liegenden DOM). Content-Skripte können nicht direkt auf JavaScript-Objekte der Webseite zugreifen.

#### Event-Handler der Seite in Content-Skripten

- **In Firefox:** Es werden keine separaten Event-Handler pro World verwaltet. Das bedeutet, dass das zuletzt ausgeführte Content-Skript, das `element.onclick = xxx` setzt, die Event-Handler der Seite oder anderer Erweiterungen überschreibt.
- **In Chrome:** Pro World werden separate Event-Handler verwaltet. Chrome behält daher die Event-Handler einer Seite und jeder Erweiterung bei, die einen solchen Handler registriert.

Um diese Inkonsistenz zu umgehen, registrieren Sie Event-Listener mit [`addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener). Weitere Informationen finden Sie unter [Firefox-Bug 1965975](https://bugzil.la/1965975#c5).

#### Code aus einem Content-Skript auf einer Webseite ausführen

- **In Firefox:** {{jsxref("Global_Objects/eval", "eval")}} führt Code im Kontext des Content-Skripts aus, während `window.eval` Code im Kontext der Seite ausführt. Siehe [Verwendung von `eval` in Content-Skripten](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts#using_eval_in_content_scripts).
- **In Chrome:** Sowohl {{jsxref("Global_Objects/eval", "eval")}} als auch `window.eval` führen Code immer im Kontext des Content-Skripts aus, nicht im Kontext der Seite.

#### Variablen zwischen Content-Skripten gemeinsam nutzen

- **In Firefox:** Sie können Variablen nicht zwischen Content-Skripten gemeinsam nutzen, indem Sie sie in einem Skript `this.{variableName}` zuweisen und anschließend in einem anderen Skript über `window.{variableName}` darauf zugreifen. Diese Einschränkung ergibt sich aus der Sandbox-Umgebung von Firefox. Sie könnte künftig aufgehoben werden; siehe [Firefox-Bug 1208775](https://bugzil.la/1208775).

#### Lebenszyklus von Content-Skripten bei der Navigation

- **In Firefox:** Content-Skripte bleiben in eine Webseite eingefügt, nachdem der Benutzer sie verlassen hat. Die Eigenschaften des Window-Objekts werden jedoch entfernt. Wenn ein Content-Skript beispielsweise `window.prop1 = "prop"` setzt und der Benutzer die Seite anschließend verlässt und zu ihr zurückkehrt, ist `window.prop1` nicht definiert. Dieses Problem wird unter [Firefox-Bug 1525400](https://bugzil.la/1525400) verfolgt.

  Um das Verhalten von Chrome nachzubilden, reagieren Sie auf die Events [pageshow](/de/docs/Web/API/Window/pageshow_event) und [pagehide](/de/docs/Web/API/Window/pagehide_event). Simulieren Sie dann das Einfügen beziehungsweise Entfernen des Content-Skripts.

- **In Chrome:** Content-Skripte werden entfernt, wenn der Benutzer eine Webseite verlässt. Wenn der Benutzer über die Zurück-Schaltfläche im Browserverlauf zur Seite zurückkehrt, wird das Content-Skript erneut in die Webseite eingefügt.

#### Zoom-Verhalten „pro Tab“

- **In Firefox:** Die Zoomstufe bleibt beim Laden anderer Seiten und bei der Navigation innerhalb des Tabs erhalten.
- **In Chrome:** Zoomänderungen werden bei der Navigation zurückgesetzt; Seiten werden beim Navigieren innerhalb eines Tabs immer mit dem jeweiligen Zoomfaktor ihres Ursprungs geladen.

Siehe {{WebExtAPIRef("tabs.ZoomSettingsScope")}}.

## manifest.json-Schlüssel

Die Hauptseite zu [`manifest.json`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json) enthält eine Tabelle zur Browser-Unterstützung für `manifest.json`-Schlüssel. Gibt es Einschränkungen bei der Unterstützung eines bestimmten Schlüssels, wird dies in der Tabelle durch ein Sternchen „\*“ gekennzeichnet. Wenn Sie das Sternchen auswählen, wird die Tabelle um einen Hinweis zur jeweiligen Einschränkung erweitert.

Die Tabellen werden aus Kompatibilitätsdaten erstellt, die als [JSON-Dateien auf GitHub](https://github.com/mdn/browser-compat-data) gespeichert sind.

## Native Messaging

### Argumente bei verbindungsbasiertem Messaging

**Unter Linux und Mac:** Chrome übergibt der nativen Anwendung ein Argument: den Ursprung der Erweiterung, die sie gestartet hat, in der Form `chrome-extension://«extensionID/»` (der abschließende Schrägstrich ist erforderlich). So kann die Anwendung die Erweiterung identifizieren.

**Unter Windows:** Chrome übergibt zwei Argumente:

1. Den Ursprung der Erweiterung
2. Ein Handle für das native Chrome-Fenster, das die Anwendung gestartet hat

### allowed_extensions

- **In Firefox:** Der Manifest-Schlüssel heißt `allowed_extensions`.
- **In Chrome:** Der Manifest-Schlüssel heißt `allowed_origins`.

### Speicherort des Anwendungsmanifests

- **In Chrome:** Das Anwendungsmanifest muss sich an einem anderen Speicherort befinden. Siehe [Speicherort des Native-Messaging-Hosts](https://developer.chrome.com/docs/apps/nativeMessaging/#native-messaging-host-location) in der Chrome-Dokumentation.

### Fortbestehen der Anwendung

- **In Firefox:** Wenn eine Native-Messaging-Verbindung geschlossen wird, beendet Firefox die Unterprozesse, sofern sie sich nicht vom übergeordneten Prozess lösen. Unter Windows nimmt der Browser den Prozess der nativen Anwendung in ein [Job-Objekt](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects) auf und beendet den Job. Wenn die native Anwendung weitere Prozesse startet, die nach dem Beenden der nativen Anwendung weiterlaufen sollen, muss sie diese mit `CreateProcess` statt mit `ShellExecute` und dem Flag [`CREATE_BREAKAWAY_FROM_JOB`](https://learn.microsoft.com/en-us/windows/win32/procthread/process-creation-flags) starten.

## Algorithmus zum Klonen von Daten

Einige Erweiterungs-APIs ermöglichen es einer Erweiterung, Daten von einem Teil der Erweiterung an einen anderen zu senden. Dazu gehören {{WebExtAPIRef("runtime.sendMessage()")}}, {{WebExtAPIRef("tabs.sendMessage()")}}, {{WebExtAPIRef("runtime.onMessage")}}, die Methode `postMessage()` von {{WebExtAPIRef("runtime.port")}} und {{WebExtAPIRef("tabs.executeScript()")}}.

- **In Firefox:** Der [Structured-Clone-Algorithmus](/de/docs/Web/API/Web_Workers_API/Structured_clone_algorithm) wird verwendet.
- **In Chrome und Safari:** Standardmäßig wird der [JSON-Serialisierungsalgorithmus](/de/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify#description) verwendet. Mit dem Manifest-Schlüssel [`message_serialization`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/message_serialization) kann eine Erweiterung für die von ihr gesendeten Nachrichten den [Structured-Clone-Algorithmus](/de/docs/Web/API/Web_Workers_API/Structured_clone_algorithm) verwenden.

Der Structured-Clone-Algorithmus unterstützt mehr Typen als der JSON-Serialisierungsalgorithmus. Eine wichtige Ausnahme bilden (DOM-)Objekte mit einer `toJSON`-Methode. DOM-Objekte sind standardmäßig weder klonbar noch JSON-serialisierbar. Mit einer `toJSON()`-Methode können sie jedoch als JSON serialisiert werden (lassen sich aber weiterhin nicht mit dem Structured-Clone-Algorithmus klonen). Beispiele für JSON-serialisierbare Objekte, die sich nicht mit dem Structured-Clone-Algorithmus klonen lassen, sind Instanzen von [`URL`](/de/docs/Web/API/URL) und [`PerformanceEntry`](/de/docs/Web/API/PerformanceEntry).

Erweiterungen, die auf die `toJSON()`-Methode des JSON-Serialisierungsalgorithmus angewiesen sind, können {{jsxref("JSON.stringify()")}} gefolgt von {{jsxref("JSON.parse()")}} verwenden, um sicherzustellen, dass eine Nachricht übertragen werden kann. Ein geparster JSON-Wert lässt sich nämlich immer mit dem Structured-Clone-Algorithmus klonen.

## Frühere Unterschiede

### Namensräume chrome.\* und browser.\*

Vor Chrome 148 stellte Chrome APIs nur im Namensraum `chrome` statt unter `browser` bereit. Beispielsweise musste anstelle von `browser.browserAction.setIcon({ path: "path/to/icon.png" });` die Schreibweise `chrome.browserAction.setIcon({ path: "path/to/icon.png" });` verwendet werden.

Chrome führte mit Manifest V3 die Unterstützung für Promise-basierte Rückgabewerte von APIs ein; einige APIs wurden erst später unterstützt. Vor der Einführung von Promises wurde bei einem Aufruf wie `browser.cookies.set({ url: "https://developer.mozilla.org/" }).then(logCookie);` stattdessen ein Callback verwendet: `browser.cookies.set({ url: "https://developer.mozilla.org/" }, logCookie);`.

Für Erweiterungen, die den Manifest-Schlüssel `devtools_page` verwenden, wurde die Unterstützung für den Namensraum `browser` und Promises in Chrome 152 eingeführt.

Wenn Sie ältere Chrome-Versionen unterstützen möchten, bietet Firefox ein Polyfill für den Namensraum `browser` und die Unterstützung von Promises an: <https://github.com/mozilla/webextension-polyfill>.
