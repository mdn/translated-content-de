---
title: Versionshinweise zu Firefox 42 für Entwickler
short-title: Firefox 42
slug: Mozilla/Firefox/Releases/42
l10n:
  sourceCommit: 7e06373508609bf607639a2c63b70c7cf215b186
---

[Installieren Sie Firefox Developer Edition, um die neuesten Entwicklerfunktionen von Firefox zu testen](https://www.firefox.com/en-US/channel/desktop/developer/). Firefox 42 wurde am 3. November 2015 veröffentlicht. Dieser Artikel führt wichtige Änderungen auf, die nicht nur für Webentwickler, sondern auch für Entwickler von Firefox, Gecko und Add-ons relevant sind.

## Änderungen für Webentwickler

### Entwicklerwerkzeuge

Highlights:

- [Firefox für Android über WLAN debuggen](https://firefox-source-docs.mozilla.org/devtools-user/about_colon_debugging/index.html#connecting-over-the-network)
- _Firefox-OS-Simulator in WebIDE konfigurieren_
- [Voreinstellungen für CSS-Filter](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/edit_css_filters/index.html#saving-filter-presets)

[Alle zwischen Firefox 41 und Firefox 42 behobenen Fehler in den Entwicklerwerkzeugen](https://bugzilla.mozilla.org/buglist.cgi?resolution=FIXED&classification=Client%20Software&chfieldto=2015-08-10&query_format=advanced&chfield=resolution&chfieldfrom=2015-06-29&chfieldvalue=FIXED&bug_status=RESOLVED&bug_status=VERIFIED&component=Developer%20Tools&component=Developer%20Tools%3A%203D%20View&component=Developer%20Tools%3A%20Canvas%20Debugger&component=Developer%20Tools%3A%20Console&component=Developer%20Tools%3A%20Debugger&component=Developer%20Tools%3A%20Framework&component=Developer%20Tools%3A%20Graphic%20Commandline%20and%20Toolbar&component=Developer%20Tools%3A%20Inspector&component=Developer%20Tools%3A%20Memory&component=Developer%20Tools%3A%20Netmonitor&component=Developer%20Tools%3A%20Object%20Inspector&component=Developer%20Tools%3A%20Performance%20Tools%20%28Profiler%2FTimeline%29&component=Developer%20Tools%3A%20Responsive%20Mode&component=Developer%20Tools%3A%20Scratchpad&component=Developer%20Tools%3A%20Source%20Editor&component=Developer%20Tools%3A%20Storage%20Inspector&component=Developer%20Tools%3A%20Style%20Editor&component=Developer%20Tools%3A%20User%20Stories&component=Developer%20Tools%3A%20Web%20Audio%20Editor&component=Developer%20Tools%3A%20WebGL%20Shader%20Editor&component=Developer%20Tools%3A%20WebIDE&product=Firefox&list_id=12478437).

### CSS

- Der vertikale {{cssxref('writing-mode')}} wird jetzt für RTL-Schriften unterstützt ([Firefox-Fehler 1131451](https://bugzil.la/1131451)).
- Die Werte von {{cssxref("caption-side")}} beziehen sich jetzt auf die Tabelle; ihre tatsächliche Bedeutung richtet sich nach dem Wert ihrer {{cssxref("writing-mode")}}-Eigenschaft ([Firefox-Fehler 1202993](https://bugzil.la/1202993)).
- Nicht standardisierte Eigenschaften wie `-moz-margin-start` sind jetzt Aliasse ihrer standardisierten Entsprechungen ({{cssxref('margin-inline-start')}}, …). Zuvor war es umgekehrt. Dies wirkt sich auf den von [`CSSStyleDeclaration.cssText`](/de/docs/Web/API/CSSStyleDeclaration/cssText) zurückgegebenen Wert und auf die Iteration über die Eigenschaften einer Stilregel aus, da beide die kanonische Form verwenden ([Firefox-Fehler 1118103](https://bugzil.la/1118103)).
- Die mit einem Präfix versehenen CSS-Gradienten können deaktiviert werden, indem die Einstellung `layout.css.prefixes.gradients` auf `false` gesetzt wird.
- Mehrere ältere Fehler im Zusammenhang mit {{cssxref("float")}} und dem Zusammenfallen von Außenabständen wurden behoben ([Firefox-Fehler 478834](https://bugzil.la/478834), [Firefox-Fehler 538194](https://bugzil.la/538194) und [Firefox-Fehler 451791](https://bugzil.la/451791)).

### HTML

- Experimentelle Unterstützung für das Attribut `referrer` von {{HTMLElement("img")}} ([Firefox-Fehler 1166910](https://bugzil.la/1166910)), {{htmlElement("iframe")}} ([Firefox-Fehler 1175736](https://bugzil.la/1175736)), {{HTMLElement("a")}} und {{HTMLElement("area")}} ([Firefox-Fehler 1174913](https://bugzil.la/1174913)) wurde hinzugefügt. Standardmäßig hat dies keine Auswirkungen, da `network.http.enablePerElementReferrer` standardmäßig auf `false` gesetzt ist.

### JavaScript

- Das Objekt {{jsxref("Reflect")}} wurde implementiert ([Firefox-Fehler 987514](https://bugzil.la/987514)).
- Die Implementierung des Traps {{jsxref("Global_Objects/Proxy/Proxy/ownKeys", "handler.ownKeys()")}} für {{jsxref("Proxy")}} wurde an die endgültige ES2015-Spezifikation angepasst ([Firefox-Fehler 1049662](https://bugzil.la/1049662)).
- Der Aufruf von {{jsxref("Map")}}, {{jsxref("Set")}} oder {{jsxref("WeakMap")}} ohne {{jsxref('Operators', 'new')}} löst jetzt einen {{jsxref("TypeError")}} aus ([Firefox-Fehler 1083752](https://bugzil.la/1083752)).

### Schnittstellen/APIs/DOM

#### DOM und HTML-DOM

- Bilder mit einem [`id`](/de/docs/Web/HTML/Reference/Global_attributes/id)-Attribut werden nicht mehr als Eigenschaften der [`Window`](/de/docs/Web/API/Window)-Schnittstelle aufgeführt: `<img id="login">` ist nicht mehr über `window.login` zugänglich. Dieses Verhalten wurde in Firefox 26 eingeführt und nun entfernt, um einer späteren Änderung der Spezifikation zu entsprechen ([Firefox-Fehler 959992](https://bugzil.la/959992)).
- [`MouseEvent.offsetX`](/de/docs/Web/API/MouseEvent/offsetX) und [`MouseEvent.offsetY`](/de/docs/Web/API/MouseEvent/offsetY) wurden hinzugefügt ([Firefox-Fehler 69787](https://bugzil.la/69787)).
- Die [`HTMLInputElement`](/de/docs/Web/API/HTMLInputElement)-Schnittstelle wurde experimentell erweitert, um das Hochladen von Verzeichnissen zu ermöglichen ([Firefox-Fehler 1164310](https://bugzil.la/1164310)). Diese vier Member können verfügbar gemacht werden, indem die Einstellung `dom.input.dirpicker` auf `true` gesetzt wird:
  - `HTMLInputElement.directory`
  - `HTMLInputElement.isFilesAndDirectoriesSupported`
  - `HTMLInputElement.getFilesAndDirectories()`
  - `HTMLInputElement.chooseDirectory()`

- Die [`Directory`](/de/docs/Web/API/Directory)-Schnittstelle wurde experimentell erweitert ([Firefox-Fehler 1177688](https://bugzil.la/1177688)). Die beiden Member [`Directory.path`](/de/docs/Web/API/Directory/path) und `Directory.getContents` können verfügbar gemacht werden, indem die Einstellung `dom.input.dirpicker` auf `true` gesetzt wird.
- `HTMLMediaElement.mozSrcObject` wurde in [`HTMLMediaElement.srcObject`](/de/docs/Web/API/HTMLMediaElement/srcObject) umbenannt ([Firefox-Fehler 1175523](https://bugzil.la/1175523)).

#### Service Workers

- `Request.context` wurde entfernt ([Firefox-Fehler 1188062](https://bugzil.la/1188062)).
- Die [Push API](/de/docs/Web/API/Push_API) wurde in Firefox für Desktop standardmäßig aktiviert ([Firefox-Fehler 1153499](https://bugzil.la/1153499)), allerdings nur in den Kanälen Nightly, Developer Edition und Beta. Im Release-Kanal bleibt sie standardmäßig deaktiviert, bis die Benutzeroberfläche für Endnutzer und die Debugging-Funktionen ordnungsgemäß implementiert sind ([Firefox-Fehler 1207875](https://bugzil.la/1207875)). Sie können die API weiterhin aktivieren, indem Sie die Einstellung `dom.push.enabled` in `about:config` einschalten.
- Die Methode `PushManager.hasPermission()` wurde in der Spezifikation als veraltet markiert und durch [`PushManager.permissionState()`](/de/docs/Web/API/PushManager/permissionState) ersetzt. Die Implementierung in Firefox wurde entsprechend angepasst ([Firefox-Fehler 1183853](https://bugzil.la/1183853)).
- Ergänzungen zur [Notifications API](/de/docs/Web/API/Notifications_API) im Zusammenhang mit Service Workers wurden implementiert ([Firefox-Fehler 1114554](https://bugzil.la/1114554)), sind in dieser Version jedoch deaktiviert.

#### Web Animations API

Unsere experimentelle Implementierung der [Web Animations API](/de/docs/Web/API/Web_Animations_API) wurde um Folgendes erweitert:

- Die Eigenschaft [`AnimationPlayer.playbackRate`](/de/docs/Web/API/Animation/playbackRate) ([Firefox-Fehler 1127380](https://bugzil.la/1127380)).
- Die Schnittstellen [`CSSAnimation`](/de/docs/Web/API/CSSAnimation) und [`CSSTransition`](/de/docs/Web/API/CSSTransition) ([Firefox-Fehler 1178186](https://bugzil.la/1178186)).
- Die Methode [`Animation.reverse()`](/de/docs/Web/API/Animation/reverse) ([Firefox-Fehler 1150808](https://bugzil.la/1150808)).
- Die Schnittstelle [`AnimationPlaybackEvent`](/de/docs/Web/API/AnimationPlaybackEvent) wurde hinzugefügt; außerdem werden die Ereignisse [`cancel`](/de/docs/Web/API/Animation/cancel_event) und [`finish`](/de/docs/Web/API/Animation/finish_event) jetzt auf [`Animation`](/de/docs/Web/API/Animation) ausgelöst ([Firefox-Fehler 1178664](https://bugzil.la/1178664)).

#### Web Components

Unsere experimentelle Implementierung des [Shadow DOM](/de/docs/Web/API/Web_components/Using_shadow_DOM) wurde geändert:

- Wird versucht, [`Node.cloneNode()`](/de/docs/Web/API/Node/cloneNode) auf einem [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) aufzurufen, wird eine `DataCloneError`-Ausnahme ausgelöst ([Firefox-Fehler 1176757](https://bugzil.la/1176757)).
- Wird [`Document.importNode()`](/de/docs/Web/API/Document/importNode) mit einem [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) als Argument aufgerufen, wird jetzt eine `NotSupportedError`-[`DOMException`](/de/docs/Web/API/DOMException) ausgelöst ([Firefox-Fehler 1177914](https://bugzil.la/1177914)).
- Wird [`Document.adoptNode()`](/de/docs/Web/API/Document/adoptNode) mit einem [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) als Argument aufgerufen, wird jetzt eine `HierarchyRequestError`-[`DOMException`](/de/docs/Web/API/DOMException) ausgelöst ([Firefox-Fehler 1177991](https://bugzil.la/1177991)).

#### WebGL

- WebGL2-[`WebGLTransformFeedback`](/de/docs/Web/API/WebGLTransformFeedback) wurde implementiert ([Firefox-Fehler 1048724](https://bugzil.la/1048724)).
- Um einen WebGL2-Kontext zu erhalten, akzeptiert [`HTMLCanvasElement.getContext()`](/de/docs/Web/API/HTMLCanvasElement/getContext) jetzt `webgl2` statt `experimental-webgl2` ([Firefox-Fehler 1187174](https://bugzil.la/1187174)).

#### WebRTC

- Der Datentyp `RTCOfferOptions` für die Optionen von [`RTCPeerConnection.createOffer()`](/de/docs/Web/API/RTCPeerConnection/createOffer) wurde überarbeitet, um der Spezifikation besser zu entsprechen. Unter anderem basiert er jetzt auf dem Dictionary `RTCOfferAnswerOptions`, das die Option `voiceActivityDetection` bereitstellt.
- Das Dictionary `RTCAnswerOptions` wurde hinzugefügt. Dieser Typ wird für den Parameter `options` von [`createAnswer()`](/de/docs/Web/API/RTCPeerConnection/createAnswer) verwendet.
- `RTCICECandidatePairStats.mozPriority` wurde in [`RTCICECandidatePairStats.priority`](/de/docs/Web/API/RTCIceCandidatePairStats/priority) umbenannt ([Firefox-Fehler 1184426](https://bugzil.la/1184426)).

#### Neue APIs

- Die Schnittstelle [`ImageBitmap`](/de/docs/Web/API/ImageBitmap) sowie die Methoden [`Window.createImageBitmap()`](/de/docs/Web/API/Window/createImageBitmap) und [`WorkerGlobalScope.createImageBitmap()`](/de/docs/Web/API/WorkerGlobalScope/createImageBitmap) wurden implementiert. Sie stehen in gewöhnlichen Window-Skripten und in Web Workers zur Verfügung und ermöglichen die effiziente Übertragung von Bildern zwischen Window- und Worker-Kontexten ([Firefox-Fehler 1044102](https://bugzil.la/1044102)).

#### Sonstiges

- Die Schnittstelle [`IDBCursorWithValue`](/de/docs/Web/API/IDBCursorWithValue) ist jetzt in [Web Workers](/de/docs/Web/API/Web_Workers_API) verfügbar ([Firefox-Fehler 1188115](https://bugzil.la/1188115)).
- In [Web Workers](/de/docs/Web/API/Web_Workers_API) ausgelöste Fehlerereignisse werden nicht mehr nach oben weitergegeben ([Firefox-Fehler 1188141](https://bugzil.la/1188141)).
- [Media Source Extensions](/de/docs/Web/API/Media_Source_Extensions_API) (MSE) wurden für alle Websites aktiviert und sind nicht mehr auf eine Positivliste von Websites beschränkt ([Firefox-Fehler 1185611](https://bugzil.la/1185611)).
- Die nicht standardisierte und veraltete Methode `Window.mozRequestAnimationFrame()` wurde entfernt ([Firefox-Fehler 909154](https://bugzil.la/909154)). Verwenden Sie stattdessen die standardisierte Methode [`Window.requestAnimationFrame()`](/de/docs/Web/API/Window/requestAnimationFrame).
- Sprachsynthese (Text-to-Speech) wurde in Firefox Desktop für Windows implementiert und ist über die Einstellung `media.webspeech.synth.enabled` in `about:config` verfügbar ([Firefox-Fehler 1003457](https://bugzil.la/1003457)). Weitere Informationen finden Sie unter [Web Speech API](/de/docs/Web/API/Web_Speech_API).

### MathML

_Keine Änderungen._

### SVG

_Keine Änderungen._

### Audio/Video

_Keine Änderungen._

## HTTP

- Firefox 41 und ältere Versionen akzeptierten fälschlicherweise nicht definierte oder ungültige Pseudo-Header-Felder in HTTP/2-Antworten. Dies wurde behoben: Ab Firefox 42 wird gemäß der Spezifikation nur noch das Pseudo-Header-Feld _:status_ akzeptiert. Antwort-Header mit beliebigen anderen Pseudo-Header-Feldern gelten als fehlerhaft ([Firefox-Fehler 1136727](https://bugzil.la/1136727)).

## Netzwerk

- Die CSP-Direktive [`upgrade-insecure-requests`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/upgrade-insecure-requests) wurde implementiert ([Firefox-Fehler 1139297](https://bugzil.la/1139297)).

## Sicherheit

- EV-Zertifikate mit einer Gültigkeitsdauer von mehr als 39 Monaten werden jetzt als DV-Zertifikate betrachtet und behandelt ([Firefox-Fehler 1145679](https://bugzil.la/1145679)).

## Änderungen für Add-on- und Mozilla-Entwickler

### Schnittstellen

#### nsIContentPolicy

- Die Konstante `TYPE_EMBED` wurde zu `nsIContentPolicy` hinzugefügt, damit Gecko-interner Code und Add-on-Code verschiedene Arten von Anfragen besser unterscheiden können. Zuvor wurde in diesen Fällen `TYPE_OBJECT` verwendet ([Firefox-Fehler 1148030](https://bugzil.la/1148030)).
- Ebenso wurde die Konstante `TYPE_SUBDOCUMENT` in `TYPE_FRAME` und `TYPE_IFRAME` aufgeteilt ([Firefox-Fehler 1148044](https://bugzil.la/1148044)).

### XUL

_Keine Änderungen._

### JavaScript-Codemodule

_Keine Änderungen._

### XPCOM

_Keine Änderungen._

### Sonstiges

_Keine Änderungen._
