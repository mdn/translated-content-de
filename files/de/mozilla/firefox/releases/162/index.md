---
title: Versionshinweise zu Firefox 162 für Entwickler (Stable)
short-title: Firefox 162 (Stable)
slug: Mozilla/Firefox/Releases/162
l10n:
  sourceCommit: fb043377390f0e0613a7e10629dad3a1da46b0d0
---

Dieser Artikel informiert über die Änderungen in Firefox 162, die für Entwickler relevant sind.
Firefox 162 wurde am [8. Dezember 2026](https://whattrainisitnow.com/release/?version=162) veröffentlicht.

## Änderungen für Webentwickler

### Barrierefreiheit

- Die ARIA-Rollen [`sectionheader`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/sectionheader_role) und [`sectionfooter`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/sectionfooter_role) werden jetzt unterstützt. Sie kennzeichnen die Kopf- und Fußzeile eines Abschnitts und unterscheiden sich damit von den seitenweiten Landmark-Rollen [`banner`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role) und [`contentinfo`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role). Ein {{HTMLElement("header")}}- oder {{HTMLElement("footer")}}-Element innerhalb eines `<article>`-, `<aside>`-, `<main>`-, `<nav>`- oder `<section>`-Elements hat jetzt die Rolle `sectionheader` beziehungsweise `sectionfooter` statt `generic`. ([Firefox-Bug 1893684](https://bugzil.la/1893684))

### HTML

- Die globalen Attribute [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset) und [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset) sowie die entsprechenden Eigenschaften [`HTMLElement.headingOffset`](/de/docs/Web/API/HTMLElement/headingOffset) und [`HTMLElement.headingReset`](/de/docs/Web/API/HTMLElement/headingReset) werden jetzt unterstützt. Das Attribut `headingoffset` erhöht die berechnete Ebene der Überschriften innerhalb eines Elements. Verwendet beispielsweise eine wiederverwendbare Karte ein `<h1>` für ihren Titel, wird dieser durch das Einfügen der Karte in `<section headingoffset="1">` zu einer Überschrift der Ebene 2, ohne dass das Markup der Karte geändert werden muss. Das Attribut `headingreset` verhindert, dass sich die Offsets übergeordneter Elemente auf die Überschriften innerhalb des Elements auswirken, für das es gesetzt ist. ([Firefox-Bug 2044348](https://bugzil.la/2044348))
- Das Attribut `blocking="render"` der Elemente {{HTMLElement("link",,"blocking")}}, {{HTMLElement("script",,"blocking")}} und {{HTMLElement("style",,"blocking")}} wird jetzt unterstützt.
  Damit können Sie das {{Glossary("Render_blocking", "Rendering")}} der Seite blockieren, bis das gekennzeichnete Stylesheet geladen oder das Skript ausgeführt wurde. So erscheint die Seite nicht zunächst ohne Styles oder unvollständig.
  Sie können auch [`<link rel="expect">`](/de/docs/Web/HTML/Reference/Attributes/rel#expect) mit `blocking="render"` verwenden, um das Rendering zu blockieren, bis ein bestimmtes Element im Dokument geparst wurde.
  ([Firefox-Bug 2088945](https://bugzil.la/2088945))
- Ein Dokument kann jetzt mehr als ein [`<script type="importmap">`](/de/docs/Web/HTML/Reference/Elements/script/type/importmap)-Element enthalten. Firefox [führt mehrere Import-Maps zusammen](/de/docs/Web/HTML/Reference/Elements/script/type/importmap#merging_multiple_import_maps), während sie registriert werden. Dadurch müssen Sie nicht mehr alle Modulzuordnungen im Voraus in einer einzigen Import-Map deklarieren. ([Firefox-Bug 2093267](https://bugzil.la/2093267))

### CSS

- Die API [CSS Typed Object Model (CSS Typed OM)](/de/docs/Web/API/CSS_Typed_OM_API) ist jetzt in allen Kanälen standardmäßig aktiviert. Sie stellt CSS-Eigenschaftswerte als typisierte JavaScript-Objekte bereit, auf die über [`HTMLElement.attributeStyleMap`](/de/docs/Web/API/HTMLElement/attributeStyleMap) und [`Element.computedStyleMap()`](/de/docs/Web/API/Element/computedStyleMap) zugegriffen werden kann. Außerdem bietet sie [numerische CSS-Factory-Funktionen](/de/docs/Web/API/CSS/factory_functions_static) wie `CSS.px()` und `CSS.em()`. ([Firefox-Bug 2089681](https://bugzil.la/2089681))
- Der Wert `border-area` für die Eigenschaft {{cssxref("background-clip")}} wird jetzt unterstützt. Er beschneidet den Hintergrund auf den Bereich innerhalb des Rahmens des Elements, einschließlich der Bereiche unter transparenten Rahmenteilen. ([Firefox-Bug 2093287](https://bugzil.la/2093287))
- Die Pseudoklassen {{cssxref(":heading")}} und {{cssxref(":heading_function", ":heading()")}} werden jetzt unterstützt. `:heading` stimmt mit allen Überschriftenelementen (`<h1>` bis `<h6>`) überein. `:heading()` stimmt mit Überschriftenelementen überein, deren Ebene in einer durch Kommas getrennten Liste von Ganzzahlen angegeben ist, beispielsweise `:heading(2, 3)`. `:heading()` verwendet die berechnete Überschriftenebene und berücksichtigt daher die Attribute [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset) und [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset). ([Firefox-Bug 2044348](https://bugzil.la/2044348))

### JavaScript

- Anker für die Grenzen des Eingabestrings in regulären Ausdrücken (`\A` und `\z`) werden jetzt unterstützt. `\A` stimmt nur am Anfang des Eingabestrings überein und `\z` nur am Ende – unabhängig vom Flag `m` (Multiline). Im Gegensatz dazu werden `^` und `$` von `m` beeinflusst. ([Firefox-Bug 2059792](https://bugzil.la/2059792))

### HTTP

- Request-Bodys können jetzt gestreamt werden. Dadurch können Webanwendungen Daten mithilfe eines [`ReadableStream`](/de/docs/Web/API/ReadableStream) schrittweise senden, ohne zuvor den gesamten Body zwischenzuspeichern. Der `ReadableStream` kann als [`body`](/de/docs/Web/API/RequestInit#body) eines Aufrufs von [`fetch()`](/de/docs/Web/API/Window/fetch) oder eines [`Request`](/de/docs/Web/API/Request) übergeben werden, wenn die Option [`duplex`](/de/docs/Web/API/RequestInit#duplex) auf `"half"` gesetzt ist. Streaming-Uploads erfordern eine HTTP/2- oder HTTP/3-Verbindung. Auch die Eigenschaften [`Request.body`](/de/docs/Web/API/Request/body) und [`Request.duplex`](/de/docs/Web/API/Request/duplex) werden jetzt unterstützt. ([Firefox-Bug 2089458](https://bugzil.la/2089458))

### APIs

- Die Schlüsselformat-Aliasse [`raw-secret`](/de/docs/Web/API/SubtleCrypto/importKey#raw_secret) und [`raw-public`](/de/docs/Web/API/SubtleCrypto/importKey#raw_public) werden jetzt in der [Web Crypto API](/de/docs/Web/API/Web_Crypto_API) unterstützt. Sie können als `format`-Argument für [`SubtleCrypto.importKey()`](/de/docs/Web/API/SubtleCrypto/importKey), [`SubtleCrypto.exportKey()`](/de/docs/Web/API/SubtleCrypto/exportKey), [`SubtleCrypto.wrapKey()`](/de/docs/Web/API/SubtleCrypto/wrapKey) und [`SubtleCrypto.unwrapKey()`](/de/docs/Web/API/SubtleCrypto/unwrapKey) verwendet werden. ([Firefox-Bug 2086697](https://bugzil.la/2086697))

#### DOM

- [Dokumentübergreifende View Transitions](/de/docs/Web/API/View_Transition_API/Using#basic_mpa_view_transition) werden jetzt mithilfe der {{cssxref("@view-transition")}}-At-Regel unterstützt.
  Sie animieren den Wechsel zwischen zwei Seiten desselben Ursprungs, wenn Nutzer in einer mehrseitigen Anwendung von einer Seite zur anderen navigieren.
  Mit dem Deskriptor `types` der At-Regel können [View-Transition-Typen](/de/docs/Web/API/View_Transition_API/Using_types#using_types_with_cross-document_view_transitions_via_view-transition) festgelegt werden, sodass Sie für verschiedene Arten der Navigation unterschiedliche Animationen verwenden können.
  Die Transition kann mit JavaScript über die Ereignisse [`pageswap`](/de/docs/Web/API/Window/pageswap_event) und [`pagereveal`](/de/docs/Web/API/Window/pagereveal_event) angepasst werden. Die At-Regel kann über die Schnittstelle [`CSSViewTransitionRule`](/de/docs/Web/API/CSSViewTransitionRule) untersucht werden.
  ([Firefox-Bug 2088945](https://bugzil.la/2088945))
- Deklaratives Web Push wird jetzt als Teil der [Push API](/de/docs/Web/API/Push_API) unterstützt. Push-Nachrichten, die im deklarativen Format gesendet werden, erscheinen direkt als Benachrichtigungen, ohne dass ein Service Worker beteiligt ist. Die [`navigate`](/de/docs/Web/API/Notification/navigate)-URL der Benachrichtigung wird geöffnet, wenn Nutzer darauf klicken. Push-Abonnements können jetzt auch ohne Service-Worker-Registrierung über das von `window.pushManager` zurückgegebene [`PushManager`](/de/docs/Web/API/PushManager)-Objekt verwaltet werden. ([Firefox-Bug 1935325](https://bugzil.la/1935325))
- Die Maustasten 4 und 5 (falls vorhanden, üblicherweise die Tasten _Zurück_ und _Vorwärts_ des Browsers) lösen auf Desktop-Systemen jetzt die Ereignisse [`mousedown`](/de/docs/Web/API/Element/mousedown_event), [`mouseup`](/de/docs/Web/API/Element/mouseup_event) und [`auxclick`](/de/docs/Web/API/Element/auxclick_event) aus. Dabei ist die Eigenschaft [`MouseEvent.button`](/de/docs/Web/API/MouseEvent/button) auf `3` beziehungsweise `4` gesetzt. Ein Aufruf von [`preventDefault()`](/de/docs/Web/API/Event/preventDefault) für das `mouseup`-Ereignis (nicht jedoch für `auxclick`) verhindert die Zurück- oder Vorwärtsnavigation. So können Sie die Tasten für eigene Aktionen verwenden. ([Firefox-Bug 2073171](https://bugzil.la/2073171), [Firefox-Bug 2094975](https://bugzil.la/2094975))

#### Medien, WebRTC und Web Audio

- Die Eigenschaften [`audioLevel`](/de/docs/Web/API/RTCAudioSourceStats/audioLevel), [`totalAudioEnergy`](/de/docs/Web/API/RTCAudioSourceStats/totalAudioEnergy) und [`totalSamplesDuration`](/de/docs/Web/API/RTCAudioSourceStats/totalSamplesDuration) von [`RTCAudioSourceStats`](/de/docs/Web/API/RTCAudioSourceStats) werden jetzt unterstützt. Sie geben Auskunft über die Lautstärke und Dauer der Audiodaten, die von einem lokalen Track erfasst und über eine [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) gesendet werden. So können Sie beispielsweise eine Mikrofonpegelanzeige einblenden oder prüfen, ob tatsächlich Audiodaten gesendet werden. Sie finden diese Werte in den `media-source`-Statistiken, die [`RTCPeerConnection.getStats()`](/de/docs/Web/API/RTCPeerConnection/getStats) für Audiotracks zurückgibt. ([Firefox-Bug 1728364](https://bugzil.la/1728364))
- MP3-Audiostreams werden jetzt in [Media Source Extensions (MSE)](/de/docs/Web/API/Media_Source_Extensions_API) unterstützt. Sie können MP3-Daten an einen [`SourceBuffer`](/de/docs/Web/API/SourceBuffer) anhängen, um sie mit [`MediaSource`](/de/docs/Web/API/MediaSource) zu verwenden. ([Firefox-Bug 1169485](https://bugzil.la/1169485))
- Die Option [`iceCandidatePoolSize`](/de/docs/Web/API/RTCPeerConnection/RTCPeerConnection#icecandidatepoolsize) des Konstruktors [`RTCPeerConnection()`](/de/docs/Web/API/RTCPeerConnection/RTCPeerConnection) und von [`RTCPeerConnection.setConfiguration()`](/de/docs/Web/API/RTCPeerConnection/setConfiguration) wird jetzt unterstützt. Damit können Sie ICE-Kandidaten im Voraus sammeln, bevor [`RTCPeerConnection.setLocalDescription()`](/de/docs/Web/API/RTCPeerConnection/setLocalDescription) aufgerufen wird, sodass eine Verbindung schneller aufgebaut werden kann. ([Firefox-Bug 1529398](https://bugzil.la/1529398))

#### Entfernungen

- Die nicht standardisierten Eigenschaften [`hand`](/de/docs/Web/API/Gamepad/hand), [`hapticActuators`](/de/docs/Web/API/Gamepad/hapticActuators) und [`pose`](/de/docs/Web/API/Gamepad/pose) der Schnittstelle [`Gamepad`](/de/docs/Web/API/Gamepad) sind jetzt veraltet. Bei ihrer Verwendung wird eine Warnung in der Konsole ausgegeben. Diese Eigenschaften werden nur in Firefox unterstützt und voraussichtlich in einer zukünftigen Version entfernt. ([Firefox-Bug 2089662](https://bugzil.la/2089662) und [Firefox-Bug 2091012](https://bugzil.la/2091012))

### WebDriver-Konformität (WebDriver BiDi, Marionette)

#### WebDriver BiDi

- Der Abgleich der Capabilities für den Befehl `session.new` wurde implementiert. Firefox gleicht jetzt die Capabilities `browserName`, `browserVersion` und `platformName` mit dem laufenden Browser ab und gibt den Fehler `session not created` zurück, wenn sie nicht übereinstimmen. ([Firefox-Bug 1836288](https://bugzil.la/1836288))

#### Marionette

- Die Einstellungen `marionette.navigate-after-click.enabled` und `marionette.navigate-after-click.timeout`, die zuvor keine Wirkung hatten, wurden korrigiert. Sie können damit jetzt das Warten auf eine mögliche Navigation nach dem Klicken auf ein Element deaktivieren oder die Wartezeit ändern. ([Firefox-Bug 2086148](https://bugzil.la/2086148))

## Änderungen für Add-on-Entwickler

- {{WebExtAPIRef("omnibox.setDefaultSuggestion")}} gibt jetzt eine {{jsxref("Promise")}} zurück. Zuvor wurde `undefined` zurückgegeben. Diese Änderung stellt die Kompatibilität mit Chrome her. ([Firefox-Bug 2090052](https://bugzil.la/2090052))

## Experimentelle Webfunktionen

Diese Funktionen sind in Firefox 162 enthalten, aber standardmäßig deaktiviert.
Um sie auszuprobieren, suchen Sie auf der Seite `about:config` nach der entsprechenden Einstellung und setzen Sie sie auf `true`.
Weitere solche Funktionen finden Sie auf der Seite [Experimentelle Funktionen](/de/docs/Mozilla/Firefox/Experimental_features).

- **CSS-Funktion `ident()`** (`layout.css.ident-function.enabled`): Die CSS-Funktion {{cssxref("ident_function", "ident()")}} verbindet eine oder mehrere Zeichenfolgen, Ganzzahlen und Identifier zu einem einzigen CSS-Identifier, beispielsweise um aus einem Wert von {{cssxref("var()")}} oder {{cssxref("attr()")}} einen Namen zu bilden. Sie kann in CSS-Eigenschaftswerten verwendet werden, die einen Identifier akzeptieren. Diese Funktion ist in Nightly standardmäßig aktiviert. ([Firefox-Bug 2088337](https://bugzil.la/2088337))
- **CSS-Funktion `inherit()`** (`layout.css.inherit-function.enabled`): Die CSS-Funktion [`inherit()`](/de/docs/Web/CSS/Reference/Values/inherit_function) gibt den berechneten Wert des übergeordneten Elements für eine [benutzerdefinierte Eigenschaft](/de/docs/Web/CSS/Reference/Properties/--*) zurück und akzeptiert optional einen Fallback-Wert. Dadurch lässt sich ein neuer Wert aus dem Wert des übergeordneten Elements oder dem Fallback-Wert ableiten, beispielsweise indem `inherit()` innerhalb von `calc()` verschachtelt wird. ([Firefox-Bug 2091710](https://bugzil.la/2091710))
- **CSS-Funktion `random-item()`** (`layout.css.random-item.enabled`): Die CSS-Funktion {{cssxref("random-item")}} wählt zufällig einen Wert aus einer Liste aus und verwendet ihn als Eigenschaftswert. ([Firefox-Bug 2092915](https://bugzil.la/2092915))
- **Blockieren von Cookies für `file:`-URLs** (nur Nightly): Eine neue Einstellung blockiert Cookies für `file:`-URLs und verhindert damit, dass lokale HTML-Dateien Cookies setzen oder lesen. ([Firefox-Bug 2094146](https://bugzil.la/2094146))
- **Promises für das Laden von Dokumenten** (`dom.document.load_promises.enabled`): Die Eigenschaften `document.parsed`, `document.contentLoaded` und `document.loaded` werden jetzt unterstützt. Jede gibt eine {{jsxref("Promise")}} zurück. Diese wird jeweils erfüllt, wenn das Parsen des Dokuments abgeschlossen ist, wenn `DOMContentLoaded` ausgelöst wurde beziehungsweise wenn das Dokument und seine Unterressourcen vollständig geladen sind. ([Firefox-Bug 2091511](https://bugzil.la/2091511))
