---
title: "Firefox 50: Versionshinweise für Entwickler"
short-title: Firefox 50
slug: Mozilla/Firefox/Releases/50
l10n:
  sourceCommit: 3e9f5cf16947e4710194c5c9289f4d0a9b904f76
---

[Installieren Sie Firefox Developer Edition, um die neuesten Entwicklerfunktionen von Firefox zu testen](https://www.firefox.com/en-US/channel/desktop/developer/).
Firefox 50 wurde am 15. November 2016 veröffentlicht. Dieser Artikel listet wichtige Änderungen auf, die nicht nur für Webentwickler, sondern auch für Firefox- und Gecko-Entwickler sowie Add-on-Entwickler nützlich sind.

## Änderungen für Webentwickler

### HTML

- Der Standardstil von {{HTMLElement("bdo")}} setzt {{cssxref("unicode-bidi")}} jetzt auf den Wert `isolate-override` ([Firefox-Bug 1249497](https://bugzil.la/1249497)).
- Das Setzen des Attributs [`src`](/de/docs/Web/HTML/Reference/Elements/track#src) des Elements {{HTMLElement("track")}} funktioniert jetzt korrekt ([Firefox-Bug 1281418](https://bugzil.la/1281418)).
- Das Attribut `referrerpolicy` für die Elemente {{HTMLElement("area")}}, {{HTMLElement("a")}}, {{HTMLElement("img")}}, {{HTMLElement("iframe")}} und {{HTMLElement("link")}} ist jetzt standardmäßig verfügbar ([Firefox-Bug 1223838](https://bugzil.la/1223838), [Firefox-Bug 1264165](https://bugzil.la/1264165)).

### CSS

- Ecken mit `border-radius` und gestricheltem oder gepunktetem Rahmen werden jetzt im angegebenen Stil statt mit einer durchgezogenen Linie dargestellt ([Firefox-Bug 382721](https://bugzil.la/382721)).
- Der nicht standardisierte Pseudoklassen-Selektor `:-moz-full-screen-ancestor` wurde entfernt ([Firefox-Bug 1199529](https://bugzil.la/1199529)).
- {{cssxref("box-sizing", "box-sizing: padding-box")}} wurde entfernt, da es nicht mehr Teil der Spezifikation ist und Firefox der einzige größere Browser war, der es implementierte ([Firefox-Bug 1166728](https://bugzil.la/1166728)).
- Die drei Werte `isolate`, `isolate-override` und `plaintext` der Eigenschaft {{cssxref("unicode-bidi")}} können jetzt ohne Präfix verwendet werden ([Firefox-Bug 1141895](https://bugzil.la/1141895)).
- Im Quirks-Modus übernimmt das Aufzählungszeichen eines Listeneintrags jetzt wie im Standards-Modus die Größe der Liste ([Firefox-Bug 648331](https://bugzil.la/648331)).
- Das Verhalten der Pseudoklassen {{cssxref(":in-range")}} und {{cssxref(":out-of-range")}} wurde geändert: Sie treffen nicht mehr auf deaktivierte oder schreibgeschützte Eingabefelder zu ([Firefox-Bug 1264157](https://bugzil.la/1264157)).
- Die Pseudoklasse {{cssxref(":any-link")}} kann jetzt ohne Präfix verwendet werden ([Firefox-Bug 843579](https://bugzil.la/843579)).
- Der Wert `space` für {{cssxref("border-image-repeat")}} wurde implementiert ([Firefox-Bug 720531](https://bugzil.la/720531)).

### JavaScript

- Die ES2015-Eigenschaft {{jsxref("Symbol.hasInstance")}} wurde implementiert ([Firefox-Bug 1054906](https://bugzil.la/1054906)).
- Die ES2017-Methode {{jsxref("Object.getOwnPropertyDescriptors()")}} wurde implementiert ([Firefox-Bug 1245024](https://bugzil.la/1245024)).
- Das Verhalten von \W in {{jsxref("RegExp")}} mit den Flags `unicode` und `ignoreCase` wurde an einen neueren Spezifikationsentwurf angepasst. Es trifft jetzt nicht mehr auf K, S, k, s, KELVIN SIGN (U+212A) und LATIN SMALL LETTER LONG S (U+017F) zu ([Firefox-Bug 1281739](https://bugzil.la/1281739)).

### Entwicklerwerkzeuge

- [Die Webkonsole unterstützt jetzt Source Maps.](https://firefox-source-docs.mozilla.org/devtools-user/web_console/console_messages/index.html#source-maps)
- [Im Storage Inspector können Sie jetzt einzelne Einträge aus IndexedDB-Object-Stores löschen.](https://firefox-source-docs.mozilla.org/devtools-user/storage_inspector/index.html#indexeddb)
- [Das Memory-Werkzeug ist standardmäßig aktiviert.](https://firefox-source-docs.mozilla.org/devtools-user/memory/index.html)
- [Die Boxmodell-Ansicht wurde in die Computed-Ansicht verschoben.](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/ui_tour/index.html#computed-view)
- [Die Webkonsole zeigt jetzt Stack-Traces für Netzwerkanfragen mit XHR oder Fetch() an.](https://firefox-source-docs.mozilla.org/devtools-user/web_console/console_messages/index.html#viewing-network-request-details)

[Alle zwischen Firefox 49 und Firefox 50 behobenen Bugs der Entwicklerwerkzeuge](https://bugzilla.mozilla.org/buglist.cgi?list_id=13263766&chfield=resolution&chfieldfrom=2016-06-06&chfieldvalue=FIXED&resolution=FIXED&classification=Client%20Software&chfieldto=2016-08-01&query_format=advanced&bug_status=RESOLVED&bug_status=VERIFIED&component=Developer%20Tools&component=Developer%20Tools%3A%20about%3Adebugging&component=Developer%20Tools%3A%20Animation%20Inspector&component=Developer%20Tools%3A%20Canvas%20Debugger&component=Developer%20Tools%3A%20Computed%20Styles%20Inspector&component=Developer%20Tools%3A%20Console&component=Developer%20Tools%3A%20CSS%20Rules%20Inspector&component=Developer%20Tools%3A%20Debugger&component=Developer%20Tools%3A%20DOM&component=Developer%20Tools%3A%20Font%20Inspector&component=Developer%20Tools%3A%20Framework&component=Developer%20Tools%3A%20Graphic%20Commandline%20and%20Toolbar&component=Developer%20Tools%3A%20Inspector&component=Developer%20Tools%3A%20JSON%20Viewer&component=Developer%20Tools%3A%20Memory&component=Developer%20Tools%3A%20Netmonitor&component=Developer%20Tools%3A%20Object%20Inspector&component=Developer%20Tools%3A%20Performance%20Tools%20%28Profiler%2FTimeline%29&component=Developer%20Tools%3A%20Responsive%20Design%20Mode&component=Developer%20Tools%3A%20Scratchpad&component=Developer%20Tools%3A%20Shared%20Components&component=Developer%20Tools%3A%20Source%20Editor&component=Developer%20Tools%3A%20Storage%20Inspector&component=Developer%20Tools%3A%20Style%20Editor&component=Developer%20Tools%3A%20User%20Stories&component=Developer%20Tools%3A%20Web%20Audio%20Editor&component=Developer%20Tools%3A%20WebGL%20Shader%20Editor&component=Developer%20Tools%3A%20WebIDE&product=Firefox).

### HTTP

- Das experimentelle (und veraltete) [SPDY](https://en.wikipedia.org/wiki/SPDY) 3.1 ist jetzt standardmäßig deaktiviert ([Firefox-Bug 1287132](https://bugzil.la/1287132)).
- Unterstützung für {{HTTPHeader("X-Content-Type-Options")}} wurde hinzugefügt ([Firefox-Bug 471020](https://bugzil.la/471020)).
- Die Cookie-Präfixe `__Host-` und `__Secure-` wurden implementiert. Siehe {{HTTPHeader("Set-Cookie")}} und [Firefox-Bug 1283368](https://bugzil.la/1283368).
- Der Header {{HTTPHeader("Referrer-Policy")}} wurde implementiert ([Firefox-Bug 1264164](https://bugzil.la/1264164)).

### Sicherheit

- Das Attribut [`ping`](/de/docs/Web/HTML/Reference/Elements/a#ping) des Elements {{htmlelement("a")}} beachtet jetzt die [CSP-1.1-Richtlinie](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy) [`connect-src`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/connect-src) ([Firefox-Bug 1100181](https://bugzil.la/1100181)).
- Unterstützung für die [CSP](/de/docs/Web/HTTP/Guides/CSP)-Direktive [`sandbox`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/sandbox) wurde hinzugefügt ([Firefox-Bug 671389](https://bugzil.la/671389)).
- Für Worker kann jetzt eine [Content Security Policy festgelegt werden](/de/docs/Web/API/Web_Workers_API/Using_web_workers#content_security_policy) ([Firefox-Bug 959388](https://bugzil.la/959388)).
- Die Methode [`Navigator.sendBeacon()`](/de/docs/Web/API/Navigator/sendBeacon) löst keine Ausnahme mehr aus, wenn die Beacon-Daten aufgrund einer Einschränkung durch eine [Content Security Policy](/de/docs/Web/HTTP/Guides/CSP) nicht gesendet werden konnten. Stattdessen gibt sie wie erwartet `false` zurück ([Firefox-Bug 1234813](https://bugzil.la/1234813)).
- Die Unterstützung für RC4-Verschlüsselung wurde in Firefox 36 als veraltet eingestuft und in Firefox 44 standardmäßig deaktiviert. Die einjährige Übergangsfrist ist abgelaufen, daher entfernt Firefox 50 die Unterstützung für RC4 vollständig (Google Chrome entfernte die Unterstützung für RC4 im August 2016). Wenn Firefox ab jetzt auf RC4-Verschlüsselung trifft, meldet es den Fehler `SSL_ERROR_NO_CYPHER_OVERLAP`.

### Netzwerk

- Wenn bei einer asynchronen [`XMLHttpRequest`](/de/docs/Web/API/XMLHttpRequest) ein Fehler aufgetreten ist, gibt die Methode [`XMLHttpRequest.getAllResponseHeaders()`](/de/docs/Web/API/XMLHttpRequest/getAllResponseHeaders) jetzt einen leeren String zurück ([Firefox-Bug 1286744](https://bugzil.la/1286744)).
- Eine asynchrone [`XMLHttpRequest`](/de/docs/Web/API/XMLHttpRequest), die aufgrund von CORS oder anderen Netzwerkeinschränkungen fehlschlägt, gibt nicht mehr `NetworkError` zurück, sondern löst ein [`error`](/de/docs/Web/API/XMLHttpRequestEventTarget/error_event)-Ereignis aus, das wie jeder andere Fehler abgefangen werden kann ([Firefox-Bug 709991](https://bugzil.la/709991)).
- [`XMLHttpRequest.getResponseHeader()`](/de/docs/Web/API/XMLHttpRequest/getResponseHeader) und [`XMLHttpRequest.getAllResponseHeaders()`](/de/docs/Web/API/XMLHttpRequest/getAllResponseHeaders) geben jetzt standardmäßig auch leere Header zurück. Dies lässt sich über die Einstellung `network.http.keep_empty_response_headers_as_empty_string` steuern ([Firefox-Bug 918721](https://bugzil.la/918721)).
- Die Option `only-if-cached` wurde zu [`Request.cache`](/de/docs/Web/API/Request/cache) hinzugefügt ([Firefox-Bug 1272436](https://bugzil.la/1272436)).

### DOM

- Die Option `once` für [`EventTarget.addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener) wird jetzt unterstützt ([Firefox-Bug 1287706](https://bugzil.la/1287706)).
- Die Schnittstelle [`NodeList`](/de/docs/Web/API/NodeList) ist jetzt iterierbar, und die Methoden [`forEach()`](/de/docs/Web/API/NodeList/forEach), [`values()`](/de/docs/Web/API/NodeList/values), [`NodeList.entries()`](/de/docs/Web/API/NodeList/entries) und [`NodeList.keys()`](/de/docs/Web/API/NodeList/keys) sind jetzt verfügbar ([Firefox-Bug 1290636](https://bugzil.la/1290636)).
- Die Schnittstelle [`DOMTokenList`](/de/docs/Web/API/DOMTokenList) ist jetzt iterierbar, und die Methoden [`forEach()`](/de/docs/Web/API/DOMTokenList/forEach), [`values()`](/de/docs/Web/API/DOMTokenList/values), [`DOMTokenList.entries()`](/de/docs/Web/API/DOMTokenList/entries) und [`DOMTokenList.keys()`](/de/docs/Web/API/DOMTokenList/keys) sind jetzt verfügbar ([Firefox-Bug 1290636](https://bugzil.la/1290636)).
- Die Methoden [`Document.createElement()`](/de/docs/Web/API/Document/createElement) und [`Document.createElementNS()`](/de/docs/Web/API/Document/createElementNS) verfügen jetzt über einen optionalen Parameter `options` zum Erstellen [benutzerdefinierter Elemente](/de/docs/Web/API/Web_components/Using_custom_elements) ([Firefox-Bug 1276579](https://bugzil.la/1276579)).

### SVG

- Das Attribut `allowReorder` wurde entfernt; das Verhalten, das es festlegte, ist jetzt für SVG-Elemente {{SVGElement("switch")}} der Standard ([Firefox-Bug 1279690](https://bugzil.la/1279690)).
- Das Schlüsselwort `defer` für das Attribut {{SVGAttr("preserveAspectRatio")}} von SVG-Elementen {{SVGElement("image")}} wurde entfernt, um der aktuellen SVG2-Spezifikation zu entsprechen ([Firefox-Bug 1280425](https://bugzil.la/1280425)).

### Drag-and-Drop-API

- Die Eigenschaft [`DataTransfer.items`](/de/docs/Web/API/DataTransfer/items) wurde implementiert. Sie ermöglicht den Zugriff auf mehrere Elemente, die mithilfe der HTML Drag and Drop API gezogen und abgelegt werden. Dafür werden jetzt auch die Schnittstellen [`DataTransferItem`](/de/docs/Web/API/DataTransferItem) und [`DataTransferItemList`](/de/docs/Web/API/DataTransferItemList) unterstützt ([Firefox-Bug 906420](https://bugzil.la/906420)). Dies ist standardmäßig aktiviert.
- Die alten, nicht mehr gebräuchlichen Firefox-spezifischen Drag-and-Drop-API-Ereignisse `dragdrop` und `draggesture` werden nicht mehr unterstützt. Aktualisieren Sie Code, der sie noch verwendet, sodass er die [HTML Drag and Drop API](/de/docs/Web/API/HTML_Drag_and_Drop_API) nutzt ([Firefox-Bug 1162050](https://bugzil.la/1162050)).

### Pointer Lock API

- Die [Pointer Lock API](/de/docs/Web/API/Pointer_Lock_API) kann jetzt ohne Präfix verwendet werden ([Firefox-Bug 991899](https://bugzil.la/991899)).
- Vor Firefox 50 fragte [`requestPointerLock()`](/de/docs/Web/API/Element/requestPointerLock) über eine eingeblendete Benachrichtigung um Erlaubnis; Pointer Lock wurde erst aktiviert, nachdem der Benutzer die Erlaubnis erteilt hatte. Ab Firefox 50 verhält sich Pointer Lock wie die [Fullscreen API](/de/docs/Web/API/Fullscreen_API): Der Zugriff wird sofort gewährt, aber eine Benachrichtigung erklärt dem Benutzer, wie er den Modus verlassen kann ([Firefox-Bug 1273351](https://bugzil.la/1273351)).

### IndexedDB

- Ein [`close`](/de/docs/Web/API/IDBDatabase/close_event)-Ereignis wird jetzt an das [`IDBDatabase`](/de/docs/Web/API/IDBDatabase)-Objekt gesendet, wenn die zugehörige Datenbank unerwartet geschlossen wird ([Firefox-Bug 1151017](https://bugzil.la/1151017)).

### Service Worker

- Die Methode [`WindowClient.navigate()`](/de/docs/Web/API/WindowClient/navigate) wurde implementiert. Mit ihr können Sie eine angegebene URL in einem Client-Fenster öffnen, das vom Service Worker gesteuert wird ([Firefox-Bug 1218148](https://bugzil.la/1218148)).

### WebGL

- Die WebGL-Erweiterung [`EXT_shader_texture_lod`](/de/docs/Web/API/EXT_shader_texture_lod) wurde implementiert ([Firefox-Bug 1111689](https://bugzil.la/1111689)).
- Die texImage-Methoden wurden für [WebGL 2](/de/docs/Web/API/WebGL2RenderingContext) aktualisiert, um PBOs (`PIXEL_UNPACK_BUFFER`) zu implementieren ([Firefox-Bug 1280499](https://bugzil.la/1280499)).

### WebRTC

- Das Hinzufügen eines Tracks zu einem [`MediaStream`](/de/docs/Web/API/MediaStream) erzeugt jetzt, wie in der Spezifikation beschrieben, das Ereignis [`addtrack`](/de/docs/Web/API/MediaStream/addtrack_event). Das Ereignis ist vom Typ [`MediaStreamTrackEvent`](/de/docs/Web/API/MediaStreamTrackEvent) und wird auf dem Stream ausgelöst, dem der Track hinzugefügt wurde. Sie können entweder [`MediaStream.addEventListener('addtrack', ...)`](/de/docs/Web/API/EventTarget/addEventListener) oder die Eigenschaft `onaddtrack` verwenden, um `"addtrack"`-Ereignisse zu verarbeiten.
- Die Schnittstelle [`MediaStreamTrack`](/de/docs/Web/API/MediaStreamTrack) unterstützt jetzt das Ereignis [`ended`](/de/docs/Web/API/MediaStreamTrack/ended_event) und dessen Event-Handler.
- Firefox unterstützt jetzt die Eigenschaft [`MediaStreamTrack.readyState`](/de/docs/Web/API/MediaStreamTrack/readyState), die angibt, ob der Track aktiv oder dauerhaft beendet ist.
- Die Methoden [`getConstraints()`](/de/docs/Web/API/MediaStreamTrack/getConstraints) und [`getSettings()`](/de/docs/Web/API/MediaStreamTrack/getSettings) der Schnittstelle [`MediaStreamTrack`](/de/docs/Web/API/MediaStreamTrack) wurden implementiert. Mit ihnen können Sie die zuletzt angewendeten individuellen Eigenschaftseinschränkungen beziehungsweise die tatsächlichen Werte aller einschränkbaren Eigenschaften des Tracks abrufen. Die zugehörigen Datentypen wurden ebenfalls dokumentiert.
- Die Eigenschaft `RTCDataChannel.stream` wurde entfernt. Sie wurde in [Firefox 24](/de/docs/Mozilla/Firefox/Releases/24) durch [`RTCDataChannel.id`](/de/docs/Web/API/RTCDataChannel/id) ersetzt, blieb aber aus Gründen der Abwärtskompatibilität unterstützt. Falls noch nicht geschehen, aktualisieren Sie Ihren Code, sodass er die Eigenschaft `id` verwendet.

### Web Audio API

- Die Schnittstelle [`PannerNode`](/de/docs/Web/API/PannerNode) unterstützt jetzt Eigenschaften für die Position ([`PannerNode.positionX`](/de/docs/Web/API/PannerNode/positionX), [`PannerNode.positionY`](/de/docs/Web/API/PannerNode/positionY) und [`PannerNode.positionZ`](/de/docs/Web/API/PannerNode/positionZ)) und Ausrichtung ([`PannerNode.orientationX`](/de/docs/Web/API/PannerNode/orientationX), [`PannerNode.orientationY`](/de/docs/Web/API/PannerNode/orientationY) und [`PannerNode.orientationZ`](/de/docs/Web/API/PannerNode/orientationZ)) einer Audioquelle im dreidimensionalen kartesischen Raum.
- Die Schnittstelle [`IIRFilterNode`](/de/docs/Web/API/IIRFilterNode), die einen allgemeinen Filter mit [unendlicher Impulsantwort](https://en.wikipedia.org/wiki/Infinite_impulse_response) (IIR) implementiert, wurde implementiert.
- Timer, die mit [`Window.setInterval()`](/de/docs/Web/API/Window/setInterval), [`WorkerGlobalScope.setInterval()`](/de/docs/Web/API/WorkerGlobalScope/setInterval), [`setTimeout()`](/de/docs/Web/API/Window/setTimeout) und [`setTimeout()`](/de/docs/Web/API/WorkerGlobalScope/setTimeout) erstellt wurden, werden in Hintergrund-Tabs nicht mehr gedrosselt, wenn ein [`AudioContext`](/de/docs/Web/API/AudioContext) der [Web Audio API](/de/docs/Web/API/Web_Audio_API) aktiv Ton wiedergibt. Dies soll Probleme bei zeitkritischer Audiowiedergabe im Hintergrund vermeiden, etwa bei Musikplayern, die einzelne Noten mithilfe von Timern erzeugen ([Firefox-Bug 1181073](https://bugzil.la/1181073)).

### Audio/Video

- Das Enum `AlignSetting`, das mögliche Werte für [`VTTCue.align`](/de/docs/Web/API/VTTCue/align) darstellt, enthielt bisher fälschlicherweise den Wert `"middle"` statt `"center"`. Dies wurde korrigiert ([Firefox-Bug 1276130](https://bugzil.la/1276130)).
- Die nicht standardisierte und experimentelle Methode `HTMLMediaElement.seekToNextFrame()` springt jetzt asynchron statt synchron zum nächsten Frame des Mediums und gibt ein {{jsxref("Promise")}} zurück, das erfüllt wird, sobald der Sprung abgeschlossen ist.
- Die Implementierung von [`HTMLTrackElement`](/de/docs/Web/API/HTMLTrackElement) wurde korrigiert, sodass {{HTMLElement("track")}}-Elemente Ressourcen laden können, auch wenn sie sich nicht in einem Dokument befinden ([Firefox-Bug 871747](https://bugzil.la/871747)).

### Battery API

- Die Eigenschaft `Navigator.battery`, die seit Firefox 43 als veraltet gilt, ist jetzt überholt und wurde entfernt. Verwenden Sie stattdessen die Methode [`navigator.getBattery()`](/de/docs/Web/API/Navigator/getBattery), um ein {{jsxref("Promise")}} für den Batteriestatus zu erhalten. Das Promise wird erfüllt, sobald der [`BatteryManager`](/de/docs/Web/API/BatteryManager) verfügbar ist; dieser wird an den Fulfillment-Handler des Promise übergeben ([Firefox-Bug 12593355](https://bugzil.la/12593355)).

### Dateien und Verzeichnisse

- Eine Teilmenge der [File and Directory Entries API](/de/docs/Web/API/File_and_Directory_Entries_API) wurde implementiert, um die Kompatibilität mit Websites zu verbessern, die zuvor nur mit Google Chrome kompatibel waren ([Firefox-Bug 1265767](https://bugzil.la/1265767)).
  - Die Schnittstellen der asynchronen API wurden implementiert, allerdings wird nur das Lesen von Dateien unterstützt. Beispielsweise führt die Methode [`FileSystemFileEntry.createWriter()`](/de/docs/Web/API/FileSystemFileEntry/createWriter) keine Aktion aus.
  - Diese Schnittstellen wurden implementiert:
    - [`FileSystem`](/de/docs/Web/API/FileSystem)
    - [`FileSystemEntry`](/de/docs/Web/API/FileSystemEntry) (nur Eigenschaften; die Methoden wurden nicht implementiert)
    - [`FileSystemFileEntry`](/de/docs/Web/API/FileSystemFileEntry) (außer [`createWriter()`](/de/docs/Web/API/FileSystemFileEntry/createWriter))
    - [`FileSystemDirectoryEntry`](/de/docs/Web/API/FileSystemDirectoryEntry) (außer [`removeRecursively()`](/de/docs/Web/API/FileSystemDirectoryEntry/removeRecursively))
    - [`FileSystemDirectoryReader`](/de/docs/Web/API/FileSystemDirectoryReader)

  - [`HTMLInputElement.webkitdirectory`](/de/docs/Web/API/HTMLInputElement/webkitdirectory) sowie das Attribut [`webkitdirectory`](/de/docs/Web/HTML/Reference/Elements/input#webkitdirectory) des Elements {{HTMLElement("input")}} wurden implementiert. Damit können Sie ein Datei-Eingabefeld so konfigurieren, dass es Verzeichnisse statt Dateien akzeptiert ([Firefox-Bug 1258489](https://bugzil.la/1258489)).
  - [`HTMLInputElement.webkitEntries`](/de/docs/Web/API/HTMLInputElement/webkitEntries) wurde implementiert. Die Eigenschaft gibt ein Array von Objekten zurück, die auf [`FileSystemEntry`](/de/docs/Web/API/FileSystemEntry) basieren und die ausgewählten Einträge darstellen.
  - [`File.webkitRelativePath`](/de/docs/Web/API/File/webkitRelativePath) wurde implementiert. Die Eigenschaft enthält den Pfad der Datei relativ zum Stammverzeichnis des enthaltenden [`FileSystemDirectoryEntry`](/de/docs/Web/API/FileSystemDirectoryEntry), der zu den von [`HTMLInputElement.webkitEntries`](/de/docs/Web/API/HTMLInputElement/webkitEntries) zurückgegebenen Einträgen gehörte.
  - Diese APIs sind jetzt standardmäßig aktiviert; einige waren zuvor nur über eine Einstellung verfügbar ([Firefox-Bug 1288683](https://bugzil.la/1288683)).

- [`DataTransferItem.webkitGetAsEntry()`](/de/docs/Web/API/DataTransferItem/webkitGetAsEntry) wurde als Teil der [File and Directory Entries API](/de/docs/Web/API/File_and_Directory_Entries_API) implementiert. Damit können Sie einen [`FileSystemEntry`](/de/docs/Web/API/FileSystemEntry) abrufen, der eine abgelegte Datei darstellt ([Firefox-Bug 1289255](https://bugzil.la/1289255)). Dies ist standardmäßig aktiviert.
- Die Eigenschaft `HTMLInputElement.directory`, die Teil des Vorschlags für die [Directory Upload API](https://wicg.github.io/directory-upload/proposal.html) ist, wurde in `allowdirs` umbenannt ([Firefox-Bug 1288681](https://bugzil.la/1288681)). Diese Eigenschaft ist nur über eine Einstellung verfügbar.
