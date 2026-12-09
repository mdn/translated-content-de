---
title: Firefox 162 – Versionshinweise für Entwickler (Stable)
short-title: Firefox 162 (Stable)
slug: Mozilla/Firefox/Releases/162
l10n:
  sourceCommit: 85a328c457e09389f5aa49e6df077fdebf695ae5
---

Dieser Artikel informiert über Änderungen in Firefox 162, die Entwickler betreffen.
Firefox 162 wurde am [8. Dezember 2026](https://whattrainisitnow.com/release/?version=162) veröffentlicht.

## Änderungen für Webentwickler

### HTML

- Die ARIA-Rollen `sectionheader` und `sectionfooter` werden jetzt unterstützt. Sie kennzeichnen den Kopf- und Fußbereich eines Abschnitts und unterscheiden sich damit von den Landmark-Rollen [`banner`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role) und [`contentinfo`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role) auf Seitenebene. ([Firefox-Bug 1893684](https://bugzil.la/1893684))
- Die globalen Attribute [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset) und [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset) werden jetzt unterstützt, ebenso wie die zugehörigen Eigenschaften [`HTMLElement.headingOffset`](/de/docs/Web/API/HTMLElement/headingOffset) und [`HTMLElement.headingReset`](/de/docs/Web/API/HTMLElement/headingReset). Das Attribut `headingoffset` erhöht die berechnete Überschriftenebene der Überschriften innerhalb eines Elements. Wenn beispielsweise eine wiederverwendbare Karte ein `<h1>` für ihren Titel verwendet, macht die Platzierung der Karte innerhalb von `<section headingoffset="1">` den Titel zu einer Überschrift der Ebene 2, ohne das Markup der Karte zu ändern. Das Attribut `headingreset` verhindert, dass die Offsets übergeordneter Elemente auf die Überschriften innerhalb des Elements angewendet werden, für das es gesetzt ist. ([Firefox-Bug 2044348](https://bugzil.la/2044348))
- Das Attribut `blocking="render"` der Elemente {{HTMLElement("link",,"blocking")}}, {{HTMLElement("script",,"blocking")}} und {{HTMLElement("style",,"blocking")}} wird jetzt unterstützt.
  Damit können Sie das {{Glossary("Render_blocking", "Rendering blockieren")}}, bis das entsprechend gekennzeichnete Stylesheet geladen oder das Skript ausgeführt wurde. So wird die Seite nicht zunächst ohne Styles oder unvollständig angezeigt.
  Sie können auch [`<link rel="expect">`](/de/docs/Web/HTML/Reference/Attributes/rel#expect) mit `blocking="render"` verwenden, um das Rendering zu blockieren, bis ein bestimmtes Element im Dokument geparst wurde.
  ([Firefox-Bug 2088945](https://bugzil.la/2088945)).

### CSS

- Die API [CSS Typed Object Model (CSS Typed OM)](/de/docs/Web/API/CSS_Typed_OM_API) ist jetzt in allen Veröffentlichungskanälen standardmäßig aktiviert. Sie stellt CSS-Eigenschaftswerte als typisierte JavaScript-Objekte bereit, auf die über [`HTMLElement.attributeStyleMap`](/de/docs/Web/API/HTMLElement/attributeStyleMap) und [`Element.computedStyleMap()`](/de/docs/Web/API/Element/computedStyleMap) zugegriffen werden kann, und bietet [numerische CSS-Factory-Funktionen](/de/docs/Web/API/CSS/factory_functions_static) wie `CSS.px()` und `CSS.em()`. ([Firefox-Bug 2089681](https://bugzil.la/2089681))
- Der Wert `border-area` für die Eigenschaft {{cssxref("background-clip")}} wird jetzt unterstützt. Er beschränkt den Hintergrund auf den Bereich innerhalb des Rahmens des Elements, einschließlich der Bereiche unter transparenten Teilen des Rahmens. ([Firefox-Bug 2093287](https://bugzil.la/2093287))
- Die Pseudoklassen {{cssxref(":heading")}} und {{cssxref(":heading_function", ":heading()")}} werden jetzt unterstützt. `:heading` wählt alle Überschriftenelemente (`<h1>` bis `<h6>`) aus. `:heading()` wählt Überschriftenelemente aus, deren Ebene in einer durch Kommas getrennten Liste von Ganzzahlen angegeben ist, beispielsweise `:heading(2, 3)`. `:heading()` verwendet die berechnete Überschriftenebene und berücksichtigt daher die Attribute [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset) und [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset). ([Firefox-Bug 2044348](https://bugzil.la/2044348))

### JavaScript

- Zusicherungen für die Grenzen des Eingabestrings in regulären Ausdrücken (`\A` und `\z`) werden jetzt unterstützt. `\A` stimmt nur am Anfang des Eingabestrings überein und `\z` nur an dessen Ende – unabhängig vom Flag `m` (multiline). Anders als `^` und `$` werden sie nicht von `m` beeinflusst. ([Firefox-Bug 2059792](https://bugzil.la/2059792))
- Mehrere [`<script type="importmap">`](/de/docs/Web/HTML/Reference/Elements/script/type/importmap)-Elemente werden jetzt in allen Veröffentlichungskanälen standardmäßig unterstützt. Import Maps werden in Dokumentreihenfolge zusammengeführt; spätere Einträge überschreiben frühere Einträge für denselben Specifier. ([Firefox-Bug 2093267](https://bugzil.la/2093267))

### HTTP

- Streaming-Request-Bodys werden jetzt in allen Veröffentlichungskanälen standardmäßig unterstützt. Sie können einen [`ReadableStream`](/de/docs/Web/API/ReadableStream) als `body` eines [`Request`](/de/docs/Web/API/Request) übergeben. Dadurch können Daten schrittweise hochgeladen werden, ohne zuvor die gesamte Nutzlast puffern zu müssen. ([Firefox-Bug 2089458](https://bugzil.la/2089458))

### APIs

#### DOM

- [View Transitions zwischen Dokumenten](/de/docs/Web/API/View_Transition_API/Using#basic_mpa_view_transition) werden jetzt mithilfe der {{cssxref("@view-transition")}}-At-Regel unterstützt.
  Sie animieren den Wechsel zwischen zwei Seiten desselben Ursprungs, wenn Benutzer in einer mehrseitigen Anwendung von einer Seite zur anderen navigieren.
  Mit dem `types`-Deskriptor der At-Regel lassen sich [View-Transition-Typen](/de/docs/Web/API/View_Transition_API/Using_types#using_types_with_cross-document_view_transitions_via_view-transition) festlegen, sodass Sie für verschiedene Arten der Navigation unterschiedliche Animationen verwenden können.
  Der Übergang lässt sich mit JavaScript über die Ereignisse [`pageswap`](/de/docs/Web/API/Window/pageswap_event) und [`pagereveal`](/de/docs/Web/API/Window/pagereveal_event) anpassen. Die At-Regel kann über die Schnittstelle [`CSSViewTransitionRule`](/de/docs/Web/API/CSSViewTransitionRule) untersucht werden.
  ([Firefox-Bug 2088945](https://bugzil.la/2088945)).
- Deklaratives Web Push wird jetzt als Teil der [Push API](/de/docs/Web/API/Push_API) unterstützt. Im deklarativen Format gesendete Push-Nachrichten werden ohne Beteiligung eines Service Workers direkt als Benachrichtigungen angezeigt. Die [`navigate`](/de/docs/Web/API/Notification/navigate)-URL der Benachrichtigung wird geöffnet, wenn Benutzer darauf klicken. Push-Abonnements können jetzt auch ohne Service-Worker-Registrierung über das von `window.pushManager` zurückgegebene [`PushManager`](/de/docs/Web/API/PushManager)-Objekt verwaltet werden. ([Firefox-Bug 1935325](https://bugzil.la/1935325))
- Die Maustasten 4 und 5 (falls vorhanden, üblicherweise die Tasten _Zurück_ und _Vorwärts_ des Browsers) lösen auf Desktop-Systemen jetzt die Ereignisse [`mousedown`](/de/docs/Web/API/Element/mousedown_event), [`mouseup`](/de/docs/Web/API/Element/mouseup_event) und [`auxclick`](/de/docs/Web/API/Element/auxclick_event) aus. Die Eigenschaft [`MouseEvent.button`](/de/docs/Web/API/MouseEvent/button) ist dabei auf `3` beziehungsweise `4` gesetzt. Wenn Sie [`preventDefault()`](/de/docs/Web/API/Event/preventDefault) für das `mouseup`-Ereignis aufrufen (nicht jedoch für `auxclick`), wird die Zurück- oder Vorwärtsnavigation verhindert. So können Sie die Tasten für eigene Aktionen verwenden. ([Firefox-Bug 2073171](https://bugzil.la/2073171), [Firefox-Bug 2094975](https://bugzil.la/2094975))
- Die Schlüsselformat-Aliase `raw-secret` und `raw-public` werden jetzt in der [Web Crypto API](/de/docs/Web/API/Web_Crypto_API) unterstützt. Sie können als `format`-Argument für [`SubtleCrypto.importKey()`](/de/docs/Web/API/SubtleCrypto/importKey) und [`SubtleCrypto.exportKey()`](/de/docs/Web/API/SubtleCrypto/exportKey) verwendet werden. ([Firefox-Bug 2086697](https://bugzil.la/2086697))

#### Medien, WebRTC und Web Audio

- Die Eigenschaften [`audioLevel`](/de/docs/Web/API/RTCAudioSourceStats/audioLevel), [`totalAudioEnergy`](/de/docs/Web/API/RTCAudioSourceStats/totalAudioEnergy) und [`totalSamplesDuration`](/de/docs/Web/API/RTCAudioSourceStats/totalSamplesDuration) von [`RTCAudioSourceStats`](/de/docs/Web/API/RTCAudioSourceStats) werden jetzt unterstützt. Sie geben Aufschluss über die Lautstärke und Dauer des Audiosignals, das von einem lokalen Track erfasst und über eine [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) gesendet wird. So können Sie beispielsweise eine Mikrofon-Pegelanzeige darstellen oder prüfen, ob tatsächlich Audio gesendet wird. Die Eigenschaften finden Sie in den `media-source`-Statistiken, die [`RTCPeerConnection.getStats()`](/de/docs/Web/API/RTCPeerConnection/getStats) für Audiotracks zurückgibt. ([Firefox-Bug 1728364](https://bugzil.la/1728364))
- MP3-Audiostreams werden jetzt in [Media Source Extensions (MSE)](/de/docs/Web/API/Media_Source_Extensions_API) unterstützt. Sie können MP3-Daten an einen [`SourceBuffer`](/de/docs/Web/API/SourceBuffer) anhängen, um sie mit [`MediaSource`](/de/docs/Web/API/MediaSource) zu verwenden. ([Firefox-Bug 1169485](https://bugzil.la/1169485))
- Die Option [`iceCandidatePoolSize`](/de/docs/Web/API/RTCPeerConnection/RTCPeerConnection#icecandidatepoolsize) des Konstruktors [`RTCPeerConnection()`](/de/docs/Web/API/RTCPeerConnection/RTCPeerConnection) und von [`RTCPeerConnection.setConfiguration()`](/de/docs/Web/API/RTCPeerConnection/setConfiguration) wird jetzt unterstützt. Damit können Sie ICE-Kandidaten sammeln, bevor [`RTCPeerConnection.setLocalDescription()`](/de/docs/Web/API/RTCPeerConnection/setLocalDescription) aufgerufen wird, sodass eine Verbindung schneller aufgebaut werden kann. ([Firefox-Bug 1529398](https://bugzil.la/1529398))

#### Veraltete Funktionen

- Die nicht standardisierten Eigenschaften [`hand`](/de/docs/Web/API/Gamepad/hand), [`hapticActuators`](/de/docs/Web/API/Gamepad/hapticActuators) und [`pose`](/de/docs/Web/API/Gamepad/pose) der Schnittstelle [`Gamepad`](/de/docs/Web/API/Gamepad) sind jetzt als veraltet gekennzeichnet. Bei ihrer Verwendung wird eine Warnung in der Konsole ausgegeben. Diese Eigenschaften werden nur in Firefox unterstützt und voraussichtlich in einer künftigen Version entfernt. ([Firefox-Bug 2089662](https://bugzil.la/2089662) und [Firefox-Bug 2091012](https://bugzil.la/2091012))

### WebDriver-Konformität (WebDriver BiDi, Marionette)

#### WebDriver BiDi

- Für den Befehl `session.new` wurde der Abgleich der Capabilities implementiert. Firefox gleicht jetzt die Capabilities `browserName`, `browserVersion` und `platformName` mit dem laufenden Browser ab und gibt bei fehlender Übereinstimmung den Fehler `session not created` zurück. ([Firefox-Bug 1836288](https://bugzil.la/1836288)).

#### Marionette

- Die Einstellungen `marionette.navigate-after-click.enabled` und `marionette.navigate-after-click.timeout`, die zuvor keine Wirkung hatten, wurden korrigiert. Sie können damit jetzt das Warten auf eine mögliche Navigation nach dem Klicken auf ein Element deaktivieren oder die Wartezeit ändern. ([Firefox-Bug 2086148](https://bugzil.la/2086148)).

## Änderungen für Add-on-Entwickler

- {{WebExtAPIRef("omnibox.setDefaultSuggestion")}} gibt jetzt ein {{jsxref("Promise")}} zurück. Zuvor wurde `undefined` zurückgegeben. Diese Änderung stellt die Kompatibilität mit Chrome her. ([Firefox-Bug 2090052](https://bugzil.la/2090052))

## Experimentelle Webfunktionen

Diese Funktionen sind in Firefox 162 enthalten, aber standardmäßig deaktiviert.
Um sie auszuprobieren, suchen Sie auf der Seite `about:config` nach der jeweiligen Einstellung und setzen Sie sie auf `true`.
Weitere solche Funktionen finden Sie auf der Seite [Experimentelle Funktionen](/de/docs/Mozilla/Firefox/Experimental_features).

- **CSS-Funktion `ident()`** (`layout.css.ident-function.enabled`): Die CSS-Funktion {{cssxref("ident_function", "ident()")}} verbindet einen oder mehrere Strings, Ganzzahlen und Bezeichner zu einem einzigen CSS-Bezeichner, beispielsweise um aus einem {{cssxref("var()")}}- oder {{cssxref("attr()")}}-Wert einen Namen zu bilden. Sie kann in CSS-Eigenschaftswerten verwendet werden, die einen Bezeichner zulassen. Diese Funktion ist in Nightly standardmäßig aktiviert. ([Firefox-Bug 2088337](https://bugzil.la/2088337))
- **CSS-Funktion `inherit()`** (`layout.css.inherit-function.enabled`): Die CSS-Funktion [`inherit()`](/de/docs/Web/CSS/Reference/Values/inherit_function) gibt den berechneten Wert einer [benutzerdefinierten Eigenschaft](/de/docs/Web/CSS/Reference/Properties/--*) des übergeordneten Elements zurück und akzeptiert optional einen Ersatzwert. So lässt sich ein neuer Wert aus dem Wert des übergeordneten Elements oder dem Ersatzwert ableiten, beispielsweise indem `inherit()` innerhalb von `calc()` verschachtelt wird. ([Firefox-Bug 2091710](https://bugzil.la/2091710))
- **CSS-Funktion `random-item()`** (`layout.css.random-item.enabled`): Die CSS-Funktion {{cssxref("random-item")}} wählt zufällig einen Wert aus einer Werteliste aus und verwendet ihn in einem Eigenschaftswert. ([Firefox-Bug 2092915](https://bugzil.la/2092915))
- **Blockieren von Cookies für `file:`-URLs** (nur Nightly): Eine neue Einstellung blockiert Cookies für `file:`-URLs und verhindert so, dass lokale HTML-Dateien Cookies setzen oder lesen. ([Firefox-Bug 2094146](https://bugzil.la/2094146))
- **Load Promises** (`dom.document.load_promises.enabled`): Die Eigenschaften `document.parsed`, `document.contentLoaded` und `document.loaded` werden jetzt unterstützt. Jede gibt ein {{jsxref("Promise")}} zurück, das jeweils erfüllt wird, wenn das Parsen des Dokuments abgeschlossen ist, `DOMContentLoaded` ausgelöst wurde beziehungsweise `load` ausgelöst wurde. ([Firefox-Bug 2091511](https://bugzil.la/2091511))
