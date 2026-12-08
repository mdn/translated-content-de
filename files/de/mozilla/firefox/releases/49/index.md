---
title: Versionshinweise zu Firefox 49 für Entwickler
short-title: Firefox 49
slug: Mozilla/Firefox/Releases/49
l10n:
  sourceCommit: 3e9f5cf16947e4710194c5c9289f4d0a9b904f76
---

[Installieren Sie Firefox Developer Edition, um die neuesten Entwicklerfunktionen von Firefox zu testen](https://www.firefox.com/en-US/channel/desktop/developer/). Firefox 49 wurde am 20. September 2016 veröffentlicht. Dieser Artikel führt wichtige Änderungen auf, die nicht nur für Webentwickler, sondern auch für Firefox- und Gecko-Entwickler sowie Add-on-Entwickler nützlich sind.

## Änderungen für Webentwickler

### Entwicklertools

- In der Konsole protokollierte JavaScript-Fehler enthalten [jetzt einen \[Mehr erfahren\]-Link](https://hacks.mozilla.org/2016/06/helping-web-developers-with-javascript-errors/) mit zusätzlichen Hilfestellungen für die Fehlersuche ([Firefox-Bug 1179876](https://bugzil.la/1179876)).
- CSS-Autovervollständigung: Im Vorschlagsfenster der Autovervollständigung werden mehr Vorschläge angezeigt ([Firefox-Bug 1260419](https://bugzil.la/1260419)).
- Der Animationsinspektor zeigt in den Entwicklertools jetzt [Informationen zur Leistung von Animationen](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/work_with_animations/index.html#further-information-about-animation-compositing) an ([Firefox-Bug 1254408](https://bugzil.la/1254408)).
- Das [Kontextmenü des Inspektors](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/examine_and_edit_html/index.html#element-popup-context-menu) wurde übersichtlicher und benutzerfreundlicher gestaltet ([Firefox-Bug 1211613](https://bugzil.la/1211613)).
- Der Inspektor unterstützt jetzt die Syntax `#RRGGBBAA` und `#RGBA` für Farbwerte ([Firefox-Bug 1271191](https://bugzil.la/1271191)).
- Die Entwicklertools zeigen selbstschließende Tags (wie {{HTMLElement("br")}} und {{HTMLElement("img")}}) auf HTML-Seiten nicht mehr so an, als hätten sie ein schließendes Tag. Für XHTML-Seiten bleibt das Verhalten unverändert ([Firefox-Bug 820926](https://bugzil.la/820926)).
- Verbesserungen der Barrierefreiheit:
  - Die Toolbox sorgt dafür, dass der Tastaturfokus besser sichtbar ist ([Firefox-Bug 1242851](https://bugzil.la/1242851)).
  - Steuerelemente ohne Beschriftung haben Beschriftungen für die Barrierefreiheit erhalten ([Firefox-Bug 1242715](https://bugzil.la/1242715)).
  - Der Markup-Ansicht des Inspektors wurden eine geeignete Baumansichtssemantik und Tastaturnavigation hinzugefügt ([Firefox-Bug 1242694](https://bugzil.la/1242694)).

- Der [Netzwerkmonitor](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/index.html) zeigt jetzt eine Spalte für die Ursache an, die Aufschluss darüber gibt, wodurch die jeweilige Netzwerkanfrage ausgelöst wurde ([Firefox-Bug 1134073](https://bugzil.la/1134073)).
- Auf der Add-ons-Seite von _about:debugging_ ist die Schaltfläche zum Neuladen nur für temporäre Add-ons aktiviert. Für alle anderen Add-ons ist sie deaktiviert ([Firefox-Bug 1273184](https://bugzil.la/1273184)).
- Auf der Workers-Seite von _about:debugging_ wird im Abschnitt für Service Workers eine Warnmeldung angezeigt, wenn [Service Workers mit der aktuellen Browserkonfiguration nicht kompatibel sind](https://firefox-source-docs.mozilla.org/devtools-user/about_colon_debugging/index.html#service-workers-not-compatible) ([Firefox-Bug 1266415](https://bugzil.la/1266415)).
- _about:debugging_ verfügt jetzt über eine [neue Tabs-Seite](https://firefox-source-docs.mozilla.org/devtools-user/about_colon_debugging/index.html#tabs), die eine vollständige Liste aller Tabs enthält, die in der aktuellen Firefox-Instanz geöffnet sind und debuggt werden können ([Firefox-Bug 1266128](https://bugzil.la/1266128)).
- Die Option _Disable Cache_ in den [erweiterten Toolbox-Einstellungen](https://firefox-source-docs.mozilla.org/devtools-user/settings/index.html#advanced-settings) wurde in _Disable HTTP Cache_ umbenannt. Damit wird deutlicher, dass sie den HTTP-Cache betrifft und nicht [Service Workers](/de/docs/Web/API/Service_Worker_API) oder die [Cache API](/de/docs/Web/API/Cache) (bug(1253018)).
- Im [Speicherinspektor können IndexedDB-Datenbanken jetzt über ihre Kontextmenüs gelöscht werden](https://firefox-source-docs.mozilla.org/devtools-user/storage_inspector/index.html#indexeddb) ([Firefox-Bug 1205123](https://bugzil.la/1205123)). Außerdem werden Warnmeldungen angezeigt, wenn eine IndexedDB-Datenbank aus irgendeinem Grund nicht gelöscht werden kann, beispielsweise weil noch aktive Verbindungen bestehen ([Firefox-Bug 1268460](https://bugzil.la/1268460)).

### HTML

- Unterstützung für die Elemente {{HTMLElement("details")}} und {{HTMLElement("summary")}} wurde hinzugefügt ([Firefox-Bug 1226455](https://bugzil.la/1226455)).
- Das Attribut [`pattern`](/de/docs/Web/HTML/Reference/Elements/input#pattern) des Elements {{HTMLElement("input")}} verwendet jetzt den Parameter `'u'` im zugrunde liegenden JavaScript-{{jsxref("RegExp")}} ([Firefox-Bug 1227906](https://bugzil.la/1227906)).
- Entsprechend einer Änderung der Spezifikation wird ein ungültiger Wert des Attributs [`kind`](/de/docs/Web/HTML/Reference/Elements/track#kind) des Elements {{HTMLElement('track')}} jetzt wie `"metadata"` statt wie `"subtitles"` behandelt ([Firefox-Bug 1269712](https://bugzil.la/1269712)).
- Das Attribut [`sandbox`](/de/docs/Web/HTML/Reference/Elements/iframe#sandbox) des Elements {{HTMLElement("iframe")}} unterstützt jetzt die Werte `'allow-popups-to-escape-sandbox'` und `'allow-modals'` ([Firefox-Bug 1190641](https://bugzil.la/1190641)).
- Die Unterstützung für Microdata-Attribute und die Microdata API wurde entfernt ([Firefox-Bug 909633](https://bugzil.la/909633)).
- Das Attribut [`referrerpolicy`](/de/docs/Web/HTML/Reference/Elements/a#referrerpolicy) des Elements {{HTMLElement("a")}} unterstützt jetzt `'no-referrer-when-downgrade'` und `'origin-when-cross-origin'` ([Firefox-Bug 1178337](https://bugzil.la/1178337)).
- Das Inhaltsattribut `form` des Elements {{HTMLElement("label")}} wurde entfernt. Die Eigenschaft [`HTMLLabelElement.form`](/de/docs/Web/API/HTMLLabelElement/form) existiert weiterhin, gibt jetzt aber das Formular zurück, dem das zum Label gehörende Steuerelement zugeordnet ist, sofern ein solches Steuerelement vorhanden und einem Formular zugeordnet ist ([Firefox-Bug 1268852](https://bugzil.la/1268852)).

### CSS

- {{cssxref("background-position-x")}} und {{cssxref("background-position-y")}} wurden hinzugefügt. Damit lassen sich die horizontalen und vertikalen Abstände, mit denen ein Hintergrundbild gezeichnet wird, getrennt angeben. Beide sind Bestandteile von {{cssxref("background-position")}} ([Firefox-Bug 550426](https://bugzil.la/550426)).
- Die Schlüsselwörter `round` und `space` werden jetzt für {{cssxref("background-repeat")}} unterstützt ([Firefox-Bug 548372](https://bugzil.la/548372)).
- Bei {{cssxref("background-clip")}} ist das Schlüsselwort `text` jetzt standardmäßig aktiviert ([Firefox-Bug 1264905](https://bugzil.la/1264905)).
- Farben mit Alphakanal können jetzt durch vier- und achtstellige hexadezimale CSS-[Farbwerte](/de/docs/Web/CSS/Reference/Values/color_value) angegeben werden (#RRGGBBAA und #RGBA) ([Firefox-Bug 567283](https://bugzil.la/567283)).
- Die Pseudoklasse {{cssxref(":dir")}} benötigt kein Präfix mehr ([Firefox-Bug 859301](https://bugzil.la/859301)).
- In unserer experimentellen Implementierung von {{cssxref("clip-path")}}, die noch nicht standardmäßig aktiviert ist, kann jetzt zwischen Werten von {{cssxref("&lt;basic-shape&gt;")}} interpoliert werden ([Firefox-Bug 1110460](https://bugzil.la/1110460)).
- Die [Längeneinheit `q`](/de/docs/Web/CSS/Reference/Values/length#q) wurde hinzugefügt ([Firefox-Bug 1274526](https://bugzil.la/1274526)).
- Die Eigenschaft {{cssxref("text-align-last")}} benötigt kein Präfix mehr ([Firefox-Bug 1039541](https://bugzil.la/1039541)).
- Unterstützung für {{cssxref("overflow-wrap")}} wurde hinzugefügt. Die Eigenschaft ersetzt `word-wrap`, das weiterhin als alternativer Name unterstützt wird ([Firefox-Bug 955857](https://bugzil.la/955857)).
- Unsere experimentelle Implementierung von [CSS Grids](/de/docs/Web/CSS/Guides/Grid_layout) wurde verbessert:
  - {{cssxref("&lt;percentage&gt;")}} wurde für die Eigenschaften `grid-gap`, `grid-row-gap` und `grid-column-gap` implementiert ([Firefox-Bug 1266268](https://bugzil.la/1266268)).
  - Die Unterstützung für die Werte `baseline` und `last-baseline` von {{cssxref("align-self")}} und {{cssxref("justify-self")}} im Grid-Layout wurde implementiert (auch als „baseline self-alignment“ bezeichnet) ([Firefox-Bug 1221525](https://bugzil.la/1221525)).
  - Die Ausrichtung des Inhalts von Grid-Elementen an der Grundlinie wurde implementiert ([Firefox-Bug 1256429](https://bugzil.la/1256429)).

- Unsere experimentelle Implementierung von [CSS Masks](/de/docs/Web/CSS/Guides/Masking) wurde verbessert:
  - Die Eigenschaft {{cssxref("mask-origin")}} verwendet jetzt `border-box` statt `padding-box` als Anfangswert, entsprechend der Spezifikation ([Firefox-Bug 1258286](https://bugzil.la/1258286)).
  - Die Eigenschaft {{cssxref("mask-repeat")}} unterstützt jetzt die Werte `space` und `round` ([Firefox-Bug 1258626](https://bugzil.la/1258626)).
  - Ein Problem wurde behoben, das die Animation des Attributs {{cssxref("mask-position")}} verhinderte ([Firefox-Bug 1273804](https://bugzil.la/1273804)).

- Die Einstellung zur Steuerung von {{cssxref("text-emphasis")}} wurde entfernt. Die Unterstützung für diese Eigenschaft kann daher nicht mehr deaktiviert werden ([Firefox-Bug 1229609](https://bugzil.la/1229609)).

### JavaScript

- Die ES2015-Traps {{jsxref("Global_Objects/Proxy/Proxy/getPrototypeOf", "getPrototypeOf()")}} und {{jsxref("Global_Objects/Proxy/Proxy/setPrototypeOf", "setPrototypeOf()")}} für {{jsxref("Proxy")}} wurden implementiert ([Firefox-Bug 888969](https://bugzil.la/888969)).
- Die ES2015-Methoden [`RegExp.prototype[Symbol.match]()`](/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/Symbol.match), [`RegExp.prototype[Symbol.replace]()`](/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/Symbol.replace), [`RegExp.prototype[Symbol.search]()`](/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/Symbol.search) und [`RegExp.prototype[Symbol.split]()`](/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/Symbol.split) sowie der Getter [`RegExp[Symbol.species]`](/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/Symbol.species) wurden implementiert ([Firefox-Bug 887016](https://bugzil.la/887016)).
- Das veraltete, nicht standardisierte Argument `flags` von {{jsxref("String.prototype.match")}}/{{jsxref("String.prototype.search", "search")}}/{{jsxref("String.prototype.replace", "replace")}} wurde entfernt ([Firefox-Bug 1108382](https://bugzil.la/1108382)).
- Das Verhalten der Methode {{jsxref("Date.parse()")}} beim Parsen zweistelliger Jahreszahlen wurde geändert, um die Interoperabilität mit dem Browser Google Chrome zu verbessern ([Firefox-Bug 1265136](https://bugzil.la/1265136)).

### Schnittstellen/APIs/DOM

#### DOM und HTML DOM

- Die Methode [`DOMTokenList.supports()`](/de/docs/Web/API/DOMTokenList/supports) wurde hinzugefügt ([Firefox-Bug 1257849](https://bugzil.la/1257849)).
- Die Methode [`DOMTokenList.replace()`](/de/docs/Web/API/DOMTokenList/replace) wurde hinzugefügt ([Firefox-Bug 1224186](https://bugzil.la/1224186)).
- Vorangestellte `'?'`-Zeichen im Parameter des Konstruktors [`URLSearchParams()`](/de/docs/Web/API/URLSearchParams/URLSearchParams) werden jetzt ignoriert ([Firefox-Bug 1268361](https://bugzil.la/1268361)).
- Der von [`URL.origin`](/de/docs/Web/API/URL/origin), [`HTMLAnchorElement.origin`](/de/docs/Web/API/HTMLAnchorElement/origin) und [`HTMLAreaElement.origin`](/de/docs/Web/API/HTMLAnchorElement/origin) für URLs mit dem Schema `blob:` zurückgegebene Wert ist nicht mehr fälschlicherweise `null`. Stattdessen wird der Ursprung der URL zurückgegeben, die durch Entfernen des vorangestellten `blob:` entsteht ([Firefox-Bug 1270451](https://bugzil.la/1270451)).
- Im Prerendering-Modus gibt die Eigenschaft [`Document.visibilityState`](/de/docs/Web/API/Document/visibilityState) jetzt `'prerender'` zurück ([Firefox-Bug 1069772](https://bugzil.la/1069772)).
- Die Eigenschaft [`Window.isSecureContext`](/de/docs/Web/API/Window/isSecureContext) wurde implementiert ([Firefox-Bug 1162772](https://bugzil.la/1162772)).
- Die DOM4-Methoden [`Element.before`](/de/docs/Web/API/Element/before), [`Element.after`](/de/docs/Web/API/Element/after), [`Element.replaceWith`](/de/docs/Web/API/Element/replaceWith), [`Element.append`](/de/docs/Web/API/Element/append) und [`Element.prepend`](/de/docs/Web/API/Element/prepend) wurden implementiert ([Firefox-Bug 911477](https://bugzil.la/911477)).
- Die Methode `TouchList.identifiedTouch()` wurde entfernt ([Firefox-Bug 1188539](https://bugzil.la/1188539)).
- Beim Aufruf von [`Window.open()`](/de/docs/Web/API/Window/open) ist die [`Window`](/de/docs/Web/API/Window)-Funktion `scrollbars` jetzt standardmäßig aktiviert. Zuvor wurde ihre Aktivierung zwar dringend empfohlen, sie war aber nicht standardmäßig aktiviert ([Firefox-Bug 1257887](https://bugzil.la/1257887)).
- Die _experimentelle_ und _nicht standardisierte_ Methode `HTMLMediaElement.seekToNextFrame()` wurde hinzugefügt. Sie ermöglicht es, Videoinhalte Bild für Bild zu durchlaufen ([Firefox-Bug 1235301](https://bugzil.la/1235301)). Experimentieren Sie gern mit dieser Methode, damit wir ihren Nutzen besser einschätzen können. _Verwenden Sie sie jedoch nicht in produktivem Code!_
- Die Eigenschaft [`HTMLLabelElement.form`](/de/docs/Web/API/HTMLLabelElement/form) gibt jetzt das Formular zurück, dem das zum Label gehörende Steuerelement zugeordnet ist, sofern ein solches Steuerelement vorhanden und einem Formular zugeordnet ist. Zuvor wurden Labels über diese Eigenschaft direkt mit Formularen verknüpft ([Firefox-Bug 1268852](https://bugzil.la/1268852)).
- Unterstützung für den dritten Parameter von [`EventTarget.addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener) wurde hinzugefügt. Er kann entweder ein {{jsxref("Boolean")}} oder ein `EventListenerOptions` sein ([Firefox-Bug 1266164](https://bugzil.la/1266164) und [Firefox-Bug 1266066](https://bugzil.la/1266066)).
- Die auf die Audiolautstärke bezogenen Werte von [`KeyboardEvent.key`](/de/docs/Web/API/KeyboardEvent/key) wurden umbenannt. `"VolumeDown"` heißt jetzt `"AudioVolumeDown"`, `"VolumeUp"` heißt `"AudioVolumeUp"` und `"VolumeMute"` heißt `"AudioVolumeMute"`. Damit entspricht Firefox dem neuesten Entwurf der UI-Events-Spezifikation ([Firefox-Bug 1272578](https://bugzil.la/1272578)). Eine vollständige Liste der verfügbaren Tastencodes finden Sie unter [Codewerte für Tastaturereignisse](/de/docs/Web/API/UI_Events/Keyboard_event_code_values).
- Die zuvor als `"MozHomeScreen"`, `"MozCameraFocusAdjust"` und `"MozPhoneCall"` bezeichneten Tasten haben jetzt offizielle Namen in der UI-Events-Spezifikation: `"GoHome"`, `"CameraFocus"` und `"Call"`. Firefox 49 wurde auf die neuen Namen umgestellt ([Firefox-Bug 1272599](https://bugzil.la/1272599)). Eine vollständige Liste der verfügbaren Tastencodes finden Sie unter [Codewerte für Tastaturereignisse](/de/docs/Web/API/UI_Events/Keyboard_event_code_values).
- Die Tastenwerte `"Separator"` und `"MediaSkip"` wurden entfernt, da sie veraltet waren und nicht verwendet wurden ([Firefox-Bug 1232919](https://bugzil.la/1232919)).
- Die Tastenwerte und entsprechenden Tastencodes `"Hyper"` und `"Super"` wurden hinzugefügt, um diese älteren Modifikatortasten darzustellen ([Firefox-Bug 1232919](https://bugzil.la/1232919)).
- Zwei Tastenwerte für Multimedia-Tasten auf dem Ziffernblock wurden hinzugefügt: `"Key11"` und `"Key12"` ([Firefox-Bug 1232919](https://bugzil.la/1232919)).
- Für Tasten zur Audiosteuerung wurden folgende neue Tastenwerte hinzugefügt: `"AudioBassBoostToggle"`, `"AudioTrebleDown"` und `"AudioTrebleUp"` ([Firefox-Bug 123919](https://bugzil.la/123919)).
- Für Tasten zur Mikrofonsteuerung wurden folgende Tastenwerte hinzugefügt: `MicrophoneToggle`, `MicrophoneVolumeDown`, `MicrophoneVolumeUp` und `MicrophoneVolumeMute` ([Firefox-Bug 123919](https://bugzil.la/123919)).
- Zur Unterstützung von Spracherkennungsgeräten wurden neue Tastenwerte hinzugefügt: `SpeechCorrectionList` und `SpeechInputToggle` ([Firefox-Bug 1232919](https://bugzil.la/1232919)).
- Zur Unterstützung spezieller Tasten auf Telefonen wurden neue Tastenwerte hinzugefügt: `AppSwitch`, `Call`, `CameraFocus`, `EndCall`, `GoBack`, `GoHome`, `HeadsetHook`, `LastNumberRedial`, `Notification`, `MannerMode` und `VoiceDial` ([Firefox-Bug 1232919](https://bugzil.la/1232919)).
- Folgende neue Tastenwerte für Anwendungen wurden hinzugefügt: `LaunchContacts` und `LaunchPhone` ([Firefox-Bug 1232919](https://bugzil.la/1232919)).
- Zur Unterstützung von Fernsehgeräten wurden neue Tastenwerte hinzugefügt: `TV3DMode`, `TVAntennaCable`, `TVAudioDescription`, `TVAudioDescriptionMixDown`, `TVAudioDescriptionMixUp`, `TVContentsMenu`, `TVDataService`, `TVInput`, `TVInputComponent1`, `TVInputComponent2`, `TVInputComposite1`, `TVInputComposite2`, `TVInputHDMI1`, `TVInputHDMI2`, `TVInputHDMI3`, `TVInputHDMI4`, `TVInputVGA1`, `TVMediaContext`, `TVNetwork`, `TVNumberEntry`, `TVRadioService`, `TVSatellite`, `TVSatelliteBS`, `TVSatelliteCS`, `TVSatelliteToggle`, `TVTerrestrialAnalog`, `TVTerrestrialDigital`, `TVTimer` und `DVR` ([Firefox-Bug 1232919](https://bugzil.la/1232919)).
- Der Tastenwert `MediaSelect` wurde durch den standardisierten Tastenwert `LaunchMediaPlayer` ersetzt ([Firefox-Bug 1272592](https://bugzil.la/1272592)).
- Außerdem wurden weitere Tastenwerte für Mediaplayer hinzugefügt: `MediaAudioTrack`, `MediaSkipBackward`, `MediaSkipForward`, `MediaStepBackward`, `MediaStepForward`, `MediaTopMenu`, `NavigateIn`, `NavigateNext`, `NavigateOut` und `NavigatePrevious` ([Firefox-Bug 1232919](https://bugzil.la/1232919)).

#### Canvas

- Die Eigenschaft [`CanvasRenderingContext2D.filter`](/de/docs/Web/API/CanvasRenderingContext2D/filter), mit der sich Filter auf ein Canvas anwenden lassen, ist jetzt standardmäßig aktiviert und muss nicht mehr über eine Einstellung aktiviert werden ([Firefox-Bug 1173545](https://bugzil.la/1173545)).

#### WebGL

- Die [WebGL-2](/de/docs/Web/API/WebGL2RenderingContext)-Erweiterung [`EXT_color_buffer_float`](/de/docs/Web/API/EXT_color_buffer_float) wurde implementiert ([Firefox-Bug 1129332](https://bugzil.la/1129332)).
- Das Ereignis [`webglcontextcreationerror`](/de/docs/Web/API/HTMLCanvasElement/webglcontextcreationerror_event), das ausgelöst wird, wenn die Erstellung eines WebGL-Kontexts fehlschlägt, wurde implementiert ([Firefox-Bug 1271478](https://bugzil.la/1271478)). Sie können damit sowohl bei der Fehlersuche als auch bei der Fehlerbehandlung im Produktivbetrieb besser nachvollziehen, was schiefgelaufen ist.

#### IndexedDB

- Sie können IndexedDB-Indizes jetzt umbenennen; die Eigenschaft [`IDBIndex.name`](/de/docs/Web/API/IDBIndex/name) ist nicht mehr schreibgeschützt ([Firefox-Bug 1118028](https://bugzil.la/1118028)).
- Sie können jetzt auch [`IDBObjectStore`](/de/docs/Web/API/IDBObjectStore)-Objekte umbenennen; die Eigenschaft [`IDBObjectStore.name`](/de/docs/Web/API/IDBObjectStore/name) ist nicht mehr schreibgeschützt ([Firefox-Bug 1118028](https://bugzil.la/1118028)).

#### Service Workers und Verwandtes

- Das [`Response`](/de/docs/Web/API/Response)-Objekt der [Fetch API](/de/docs/Web/API/Fetch_API) implementiert jetzt die Eigenschaft [`redirected`](/de/docs/Web/API/Response/redirected). Sie gibt an, ob die Antwort zu einer umgeleiteten Anfrage gehört. Lesen Sie vor der Verwendung dieser Eigenschaft die Sicherheitshinweise in der Dokumentation ([Firefox-Bug 1243792](https://bugzil.la/1243792)).
- In der [Permissions API](/de/docs/Web/API/Permissions_API) unterstützt Firefox den `PermissionDescriptor`-Dictionary-Typ 'push' nicht mehr, der in der Spezifikation als `PushPermissionDescriptor` bezeichnet wird. Stattdessen verwendet Firefox ein Quotensystem, um den Status `userVisibleOnly` zu steuern; beim Auftreten einer `PushPermissionDescriptor`-Instanz wurde deshalb ein Fehler ausgelöst ([Firefox-Bug 1266821](https://bugzil.la/1266821)). Nach dem Entfernen dieses Dictionary-Typs ignoriert Firefox ihn jetzt.

#### Medienstreams

- Früher konnte ein Aufruf von [`MediaDevices.getUserMedia()`](/de/docs/Web/API/MediaDevices/getUserMedia), der sowohl Audio als auch Video anforderte, erfolgreich sein, obwohl dem Benutzer nur für einen der beiden Typen Hardware zur Verfügung stand. Dies wurde behoben ([Firefox-Bug 802326](https://bugzil.la/802326)).
- In früheren Firefox-Versionen konnte ein Aufruf von [`MediaDevices.getUserMedia()`](/de/docs/Web/API/MediaDevices/getUserMedia), der sowohl Audio als auch Video anforderte, erfolgreich sein, obwohl der Benutzer den Zugriff auf eines der passenden Geräte verweigert hatte. Dies wurde behoben ([Firefox-Bug 802326](https://bugzil.la/802326)). Damit gehen auch kleinere Änderungen an der Benutzeroberfläche einher: Die Optionen „No audio“ und „No video“ werden bei der Abfrage der Berechtigungen nicht mehr angeboten.
- Die Methode [`MediaStream.getTrackById()`](/de/docs/Web/API/MediaStream/getTrackById) wurde implementiert ([Firefox-Bug 1208390](https://bugzil.la/1208390)).

#### WebRTC

- Die Methode [`RTCPeerConnection.addTrack()`](/de/docs/Web/API/RTCPeerConnection/addTrack) wurde aktualisiert. Der Verbindung können jetzt auch Tracks hinzugefügt werden, die nicht Teil der angegebenen Streams sind. Die Streams dienen stattdessen dazu, Tracks auf der empfangenden Seite der Verbindung zu gruppieren ([Firefox-Bug 1271669](https://bugzil.la/1271669)).

#### Neue APIs

- Die API [`PerformanceObserver`](/de/docs/Web/API/PerformanceObserver) ist in Nightly jetzt standardmäßig aktiviert. In anderen Versionen von Firefox 49 ist sie nicht standardmäßig verfügbar ([Firefox-Bug 1271487](https://bugzil.la/1271487)).

#### Sonstiges

- [`XMLHttpRequest.getResponseHeader()`](/de/docs/Web/API/XMLHttpRequest/getResponseHeader) und [`XMLHttpRequest.getAllResponseHeaders()`](/de/docs/Web/API/XMLHttpRequest/getAllResponseHeaders) geben leere Header zurück, wenn die Einstellung `network.http.keep_empty_response_headers_as_empty_string` auf `true` gesetzt ist ([Firefox-Bug 669259](https://bugzil.la/669259)).
- Die ausschließlich für Firefox OS verfügbare Data Store API wurde entfernt ([Firefox-Bug 1261009](https://bugzil.la/1261009)).
- Die Ereignis-Handler `Document.onfullscreenchange` und `Document.onfullscreenerror` der [Fullscreen API](/de/docs/Web/API/Fullscreen_API) wurden aus [`Element`](/de/docs/Web/API/Element) entfernt, da sie dort nie ausgelöst wurden. Die Versionen dieser Ereignis-Handler mit Präfix wurden dort aus Kompatibilitätsgründen beibehalten ([Firefox-Bug 1270386](https://bugzil.la/1270386)). Beachten Sie, dass dies noch nicht standardmäßig aktiviert ist, sondern von der Einstellung `full-screen-api.unprefix.enabled` abhängt ([Firefox-Bug 1268749](https://bugzil.la/1268749)).
- Die veraltete Eigenschaft `Document.mozFullScreen` wurde zu [`Document.fullscreen`](/de/docs/Web/API/Document/fullscreen) ohne Präfix umbenannt ([Firefox-Bug 1269157](https://bugzil.la/1269157)). Beachten Sie, dass dies noch nicht standardmäßig aktiviert ist, sondern von der Einstellung `full-screen-api.unprefix.enabled` abhängt ([Firefox-Bug 1268749](https://bugzil.la/1268749)).
- Die schreibgeschützten Eigenschaften [`Document.fullscreenElement`](/de/docs/Web/API/Document/fullscreenElement) und [`Document.fullscreenEnabled`](/de/docs/Web/API/Document/fullscreenEnabled) lösen bei einem Versuch, ihre Werte zu ändern, keine Ausnahme mehr aus. Stattdessen wird der neue Wert stillschweigend ignoriert und die Setter-Funktion hat keine Wirkung ([Firefox-Bug 1269798](https://bugzil.la/1269798)).
- Mit [`DataTransfer.getData()`](/de/docs/Web/API/DataTransfer/getData) können jetzt Daten beliebiger Art aus der Zwischenablage abgerufen werden. Zuvor wurden nur Daten bestimmter MIME-Typen unterstützt ([Firefox-Bug 860857](https://bugzil.la/860857)).
- Unsere Implementierung der Frame Timing API, bestehend aus den beiden Schnittstellen `PerformanceCompositeTiming` und `PerformanceRenderTiming`, wurde entfernt, da die Spezifikation vollständig neu geschrieben wurde ([Firefox-Bug 1271846](https://bugzil.la/1271846)).
- Entsprechend der Spezifikation gibt die Eigenschaft [`VTTCue.positionAlign`](/de/docs/Web/API/VTTCue/positionAlign) jetzt ein `PositionAlign`-Enum statt eines `Align`-Enums zurück ([Firefox-Bug 1276129](https://bugzil.la/1276129)).
- Der Teil der [Web Speech API](/de/docs/Web/API/Web_Speech_API#speech_synthesis) zur Sprachsynthese ist jetzt standardmäßig aktiviert ([Firefox-Bug 1268633](https://bugzil.la/1268633)).
- Die [Performance Timeline API](/de/docs/Web/API/Performance_API) ist in Nightly jetzt standardmäßig verfügbar, nicht jedoch in Aurora, Beta oder Release.
- Das Ereignis [`install`](/de/docs/Web/API/ServiceWorkerGlobalScope/install_event) und der Ereignis-Handler [`Window.oninstall`](/de/docs/Web/API/Window/appinstalled_event) werden jetzt für [Web Manifests](/de/docs/Web/Progressive_web_apps/Manifest) unterstützt ([Firefox-Bug 1265279](https://bugzil.la/1265279)).
- Bei Verwendung der Methode [`AudioContext.createPeriodicWave()`](/de/docs/Web/API/BaseAudioContext/createPeriodicWave) der [Web Audio API](/de/docs/Web/API/Web_Audio_API) können Sie jetzt festlegen, ob die resultierende periodische Welle normalisiert werden soll. Übergeben Sie dazu als dritten Parameter ein Dictionary-Objekt mit einem einzelnen Parameter: `{disableNormalization: true}` ([Firefox-Bug 1265405](https://bugzil.la/1265405)).
- In der WebVTT API gibt [`VTTCue.positionAlign`](/de/docs/Web/API/VTTCue/positionAlign) jetzt spezifikationsgemäß ein `PositionAlignSetting`-Enum zurück; zuvor wurde ein `AlignSetting`-Enum zurückgegeben ([Firefox-Bug 1276129](https://bugzil.la/1276129)).
- Der Teil der Web Speech API zur Sprachsynthese ist jetzt in allen Desktop-Browsern standardmäßig aktiviert ([Firefox-Bug 1268633](https://bugzil.la/1268633)).
- Der Konstruktor [`Animation()`](/de/docs/Web/API/Animation/Animation) der [Web Animations API](/de/docs/Web/API/Web_Animations_API) akzeptiert jetzt eine null-Timeline ([Firefox-Bug 1096776](https://bugzil.la/1096776)).
- Die Eigenschaft [`target`](/de/docs/Web/API/KeyframeEffect/target) von [`KeyframeEffect`](/de/docs/Web/API/KeyframeEffect) wird in Firefox jetzt unterstützt, wenn Sie [Web Animations](/de/docs/Web/API/Web_Animations_API) aktiviert haben ([Firefox-Bug 1067769](https://bugzil.la/1067769)).

### MathML

_Keine Änderungen._

### SVG

- Die Unterstützung für die veralteten Elemente `<altGlyph>`, `<altGlyphDef>` und `<altGlyphItem>` wurde entfernt ([Firefox-Bug 1260032](https://bugzil.la/1260032)).

### Audio/Video

_Keine Änderungen._

### Plugins und Flash

Ab Firefox 49 blockiert Firefox standardmäßig bestimmte Arten von Flash-Inhalten, die für das ordnungsgemäße Funktionieren von Websites nicht erforderlich sind. Dieses Verhalten wird durch die Einstellung `browser.safebrowsing.blockedURIs.enabled` gesteuert. Es verbessert die Leistung von Websites und Firefox insgesamt, ohne die Nutzbarkeit von Websites wesentlich zu beeinträchtigen. Zudem erhöht es die Stabilität beim Surfen, da eine wichtige Ursache für Abstürze entfällt. Zu den blockierten Flash-Modulen gehören mehrere, die ausschließlich zum Fingerprinting eingesetzt werden, sowie einige „Supercookie“-Module. Künftig können weitere Arten von Modulen blockiert werden. Einzelheiten finden Sie unter [Firefox-Bug 1275591](https://bugzil.la/1275591).

Dies ist der nächste Schritt auf dem Weg in eine Zukunft ohne Plugins. HTML ist inzwischen so weit, dass Plugins bald nicht mehr benötigt werden, um die entsprechenden Aufgaben zu erfüllen.

## HTTP

- Die Direktive [`Cache-Control: immutable`](/de/docs/Web/HTTP/Reference/Headers/Cache-Control) wurde implementiert ([Firefox-Bug 1267474](https://bugzil.la/1267474)). Weitere Informationen finden Sie auch in diesem [Blogbeitrag](https://bitsup.blogspot.com/2016/05/cache-control-immutable.html).
- `require-sri-for` für {{HTTPHeader("Content-Security-Policy")}} wurde implementiert ([Firefox-Bug 1265318](https://bugzil.la/1265318)).

## Netzwerk

- Die Implementierung der [automatischen Proxy-Konfiguration (PAC)](/de/docs/Web/HTTP/Guides/Proxy_servers_and_tunneling/Proxy_Auto-Configuration_PAC_file) wurde aktualisiert. `weekdayRange`, `dateRange` und `timeRange` unterstützen jetzt „umgekehrte Bereiche“. Beispielsweise ergibt `weekdayRange("SAT", "MON")` den Wert `true`, wenn der aktuelle Tag Samstag, Sonntag oder Montag ist ([Firefox-Bug 1251332](https://bugzil.la/1251332)).

## Sicherheit

- Die Eigenschaft [`Window.isSecureContext`](/de/docs/Web/API/Window/isSecureContext) wurde implementiert. Sie gibt an, ob ein Kontext Funktionen verwenden kann, die [sichere Kontexte](/de/docs/Web/Security/Defenses/Secure_Contexts) voraussetzen ([Firefox-Bug 1162772](https://bugzil.la/1162772)).

## Kompatibilität

Um die Kompatibilität mit bestehenden Inhalten zu verbessern, akzeptiert Firefox jetzt einige Eigenschaften und Attribute mit WebKit-Präfix.

- Die folgenden Eigenschaften funktionieren jetzt auch mit dem Präfix `-webkit`:
  - `-webkit-align-items`
  - `-webkit-align-content`
  - `-webkit-align-self`
  - `-webkit-animation`
  - `-webkit-animation-delay`
  - `-webkit-animation-direction`
  - `-webkit-animation-duration`
  - `-webkit-animation-fill-mode`
  - `-webkit-animation-iteration-count`
  - `-webkit-animation-name`
  - `-webkit-animation-play-state`
  - `-webkit-animation-timing-function`
  - `-webkit-backface-visibility`
  - `-webkit-background-clip`
  - `-webkit-background-origin`
  - `-webkit-background-size`
  - `-webkit-border-bottom-left-radius`
  - `-webkit-border-bottom-right-radius`
  - `-webkit-border-image`
  - `-webkit-border-top-left-radius`
  - `-webkit-border-top-right-radius`
  - `-webkit-border-radius`
  - `-webkit-box-shadow`
  - `-webkit-filter`
  - `-webkit-flex`
  - `-webkit-flex-basis`
  - `-webkit-flex-direction`
  - `-webkit-flex-flow`
  - `-webkit-flex-grow`
  - `-webkit-flex-shrink`
  - `-webkit-flex-wrap`
  - `-webkit-justify-content`
  - `-webkit-order`
  - `-webkit-perspective`
  - `-webkit-perspective-origin`
  - `-webkit-text-size-adjust`
  - `-webkit-transform`
  - `-webkit-transform-origin`
  - `-webkit-transform-style`
  - `-webkit-transition`
  - `-webkit-transition-delay`
  - `-webkit-transition-duration`
  - `-webkit-transition-property`
  - `-webkit-transition-timing-function`
  - `-webkit-user-select`

- Die folgenden Eigenschaften werden der entsprechenden Eigenschaft mit Präfix zugeordnet:
  - `-webkit-box-flex`
  - `-webkit-box-ordinal-group`
  - `-webkit-box-orient`
  - `-webkit-box-align`
  - `-webkit-box-pack`

- Für Werte von {{cssxref("&lt;image&gt;")}} gilt:
  - Die folgenden Funktionen werden ihren Entsprechungen ohne Präfix zugeordnet: `-webkit-linear-gradient()`, `-webkit-radial-gradient()`, `-webkit-repeating-linear-gradient()` und `-webkit-repeating-radial-gradient()`.
  - Das veraltete `-webkit-gradient` wird unterstützt und in einen regulären Farbverlauf umgewandelt.

- Die folgenden Werte von {{cssxref("display")}} werden umgewandelt:
  - `-webkit-box` in `-moz-box`
  - `-webkit-flex` in `flex`
  - `-webkit-inline-box` in `inline-flex`
  - `-webkit-inline-flex` in `-moz-inline-flex`

- Die folgenden Eigenschaften werden unterstützt, ohne einer Entsprechung ohne Präfix zugeordnet zu werden:
  - {{cssxref("-webkit-text-fill-color")}}
  - {{cssxref("-webkit-text-stroke-color")}}
  - {{cssxref("-webkit-text-stroke-width")}}
  - {{cssxref("-webkit-text-stroke")}}

- Die Schnittstelle `WebKitCSSMatrix` ist ein Alias für [`DOMMatrix`](/de/docs/Web/API/DOMMatrix).
- Die folgenden Media-Query-Merkmale wurden implementiert:
  - `-webkit-min-device-pixel-ratio` als Alias für [`min-resolution`](/de/docs/Web/CSS/Reference/At-rules/@media/resolution) mit demselben Wert (in `dppx)`). Dieses Merkmal ist jedoch [standardmäßig deaktiviert](https://bugzil.la/1237720) und kann über die about:config-Einstellung `layout.css.prefixes.device-pixel-ratio-webkit` aktiviert werden.
  - `-webkit-max-device-pixel-ratio` als Alias für [`max-resolution`](/de/docs/Web/CSS/Reference/At-rules/@media/resolution) mit demselben Wert (in `dppx`). Auch dieses Merkmal ist standardmäßig deaktiviert und wird über dieselbe about:config-Einstellung gesteuert.
  - [`-webkit-transform-3d`](/de/docs/Web/CSS/Reference/At-rules/@media/-webkit-transform-3d) trifft immer zu und zeigt damit Unterstützung für 3D-Transformationen an.

## Änderungen für Add-on- und Mozilla-Entwickler

### WebExtensions

- Unterstützung für {{WebExtAPIRef("history")}} wurde hinzugefügt. Damit können Sie auf den Browserverlauf zugreifen und Methoden verwenden, um ihn zu durchsuchen, Informationen zu zuvor besuchten Seiten abzurufen sowie Verlaufseinträge hinzuzufügen und zu entfernen.
- Die Methode {{WebExtAPIRef("tabs.removeCSS()")}} wurde zur tabs API hinzugefügt. Damit können Sie CSS entfernen, das zuvor durch einen Aufruf von {{WebExtAPIRef("tabs.insertCSS()")}} eingefügt wurde.

### Schnittstellen

- Bei [`EventTarget.addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener) ist der Wert `mozSystemGroup`, der nur in Code innerhalb von XBL oder Firefox-Chrome aktiv ist, ein {{jsxref("Boolean")}}. Er gibt an, ob der Listener der Systemgruppe hinzugefügt wird ([Firefox-Bug 1274520](https://bugzil.la/1274520)).

### Sonstiges

_Keine Änderungen._
