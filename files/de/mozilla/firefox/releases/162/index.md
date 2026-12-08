---
title: Versionshinweise für Entwickler zu Firefox 162 (Stable)
short-title: Firefox 162 (Stable)
slug: Mozilla/Firefox/Releases/162
l10n:
  sourceCommit: 03ff0f2e7ad3792ec1baacc3c2ce1261363d9fde
---

Dieser Artikel informiert über die Änderungen in Firefox 162, die Entwickler betreffen.
Firefox 162 wurde am [8. Dezember 2026](https://whattrainisitnow.com/release/?version=162) veröffentlicht.

## Änderungen für Webentwickler

### HTML

- Die ARIA-Rollen `sectionheader` und `sectionfooter` werden jetzt unterstützt. Sie kennzeichnen den Kopf- und Fußbereich eines Abschnitts und unterscheiden sich damit von den Landmark-Rollen [`banner`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role) und [`contentinfo`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role) auf Seitenebene. ([Firefox-Bug 1893684](https://bugzil.la/1893684))
- Das Attribut [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset) ist jetzt standardmäßig aktiviert. Damit können Sie die berechnete Überschriftenebene von Überschriften innerhalb eines Teilbaums um einen festgelegten Wert verschieben. ([Firefox-Bug 2044348](https://bugzil.la/2044348))
- Das Attribut `blocking="render"` der Elemente {{HTMLElement("link",,"blocking")}}, {{HTMLElement("script",,"blocking")}} und {{HTMLElement("style",,"blocking")}} wird jetzt unterstützt.
  Damit können Sie das {{Glossary("Render_blocking", "Rendering blockieren")}}, bis das gekennzeichnete Stylesheet geladen oder das Skript ausgeführt wurde. So erscheint die Seite nicht zunächst ohne Styling oder unvollständig.
  Sie können auch [`<link rel="expect">`](/de/docs/Web/HTML/Reference/Attributes/rel#expect) mit `blocking="render"` verwenden, um das Rendering zu blockieren, bis ein bestimmtes Element im Dokument geparst wurde.
  ([Firefox-Bug 2088945](https://bugzil.la/2088945)).

### CSS

- Die API [CSS Typed Object Model (CSS Typed OM)](/de/docs/Web/API/CSS_Typed_OM_API) ist jetzt in allen Veröffentlichungskanälen standardmäßig aktiviert. Sie stellt CSS-Eigenschaftswerte als typisierte JavaScript-Objekte bereit, auf die über [`HTMLElement.attributeStyleMap`](/de/docs/Web/API/HTMLElement/attributeStyleMap) und [`Element.computedStyleMap()`](/de/docs/Web/API/Element/computedStyleMap) zugegriffen werden kann. Außerdem bietet sie [numerische CSS-Factory-Funktionen](/de/docs/Web/API/CSS/factory_functions_static) wie `CSS.px()` und `CSS.em()`. ([Firefox-Bug 2089681](https://bugzil.la/2089681))
- Der Wert `border-area` für die Eigenschaft {{cssxref("background-clip")}} wird jetzt unterstützt. Er begrenzt den Hintergrund auf den Bereich innerhalb des Rahmens des Elements, einschließlich der Bereiche unter transparenten Teilen des Rahmens. ([Firefox-Bug 2093287](https://bugzil.la/2093287))

### JavaScript

- Assertions für die Grenzen des Eingabepuffers in regulären Ausdrücken (`\A` und `\z`) werden jetzt unterstützt. `\A` findet nur am Anfang der Eingabezeichenfolge eine Übereinstimmung und `\z` nur an deren Ende – unabhängig vom Flag `m` (multiline). Im Gegensatz dazu werden `^` und `$` von `m` beeinflusst. ([Firefox-Bug 2059792](https://bugzil.la/2059792))
- Mehrere [`<script type="importmap">`](/de/docs/Web/HTML/Reference/Elements/script/type/importmap)-Elemente werden jetzt in allen Veröffentlichungskanälen standardmäßig unterstützt. Import Maps werden in Dokumentreihenfolge zusammengeführt; bei gleichem Spezifizierer überschreiben spätere Einträge frühere. ([Firefox-Bug 2093267](https://bugzil.la/2093267))

### HTTP

- Streaming-Anfragekörper werden jetzt in allen Veröffentlichungskanälen standardmäßig unterstützt. Sie können einen [`ReadableStream`](/de/docs/Web/API/ReadableStream) als `body` eines [`Request`](/de/docs/Web/API/Request) übergeben. Dadurch lassen sich Daten schrittweise hochladen, ohne zuvor die gesamte Nutzlast zwischenzuspeichern. ([Firefox-Bug 2089458](https://bugzil.la/2089458))

### APIs

#### DOM

- Die Eigenschaften `document.parsed`, `document.contentLoaded` und `document.loaded` werden jetzt unterstützt. Jede gibt ein {{jsxref("Promise")}} zurück, das erfüllt wird, sobald das Parsen des Dokuments abgeschlossen ist, `DOMContentLoaded` ausgelöst wurde beziehungsweise `load` ausgelöst wurde. ([Firefox-Bug 2091511](https://bugzil.la/2091511))
- [Dokumentübergreifende View Transitions](/de/docs/Web/API/View_Transition_API/Using#basic_mpa_view_transition) werden jetzt mit der At-Regel {{cssxref("@view-transition")}} unterstützt.
  Sie animieren den Wechsel zwischen zwei Seiten desselben Ursprungs, wenn Benutzer in einer Mehrseitenanwendung von einer Seite zur anderen navigieren.
  Mit dem Deskriptor `types` der At-Regel können Sie [View-Transition-Typen](/de/docs/Web/API/View_Transition_API/Using_types#using_types_with_cross-document_view_transitions_via_view-transition) festlegen, um für unterschiedliche Navigationsarten unterschiedliche Animationen anzuwenden.
  Die Transition lässt sich mit JavaScript über die Ereignisse [`pageswap`](/de/docs/Web/API/Window/pageswap_event) und [`pagereveal`](/de/docs/Web/API/Window/pagereveal_event) anpassen. Die At-Regel kann über die Schnittstelle [`CSSViewTransitionRule`](/de/docs/Web/API/CSSViewTransitionRule) untersucht werden.
  ([Firefox-Bug 2088945](https://bugzil.la/2088945)).
- [Declarative Web Push](/de/docs/Web/API/Push_API) wird jetzt unterstützt. Dadurch können Seiten Push-Benachrichtigungen über ein HTML-Element `<link rel="push">` abonnieren, ohne dass zuvor ein Service Worker in JavaScript registriert werden muss. ([Firefox-Bug 1935325](https://bugzil.la/1935325))
- Die Maustasten 4 und 5 (sofern vorhanden, üblicherweise die Tasten _Zurück_ und _Vorwärts_ des Browsers) lösen auf Desktop-Systemen jetzt die Ereignisse [`mousedown`](/de/docs/Web/API/Element/mousedown_event), [`mouseup`](/de/docs/Web/API/Element/mouseup_event) und [`auxclick`](/de/docs/Web/API/Element/auxclick_event) aus. Die Eigenschaft [`MouseEvent.button`](/de/docs/Web/API/MouseEvent/button) hat dabei den Wert `3` beziehungsweise `4`. Wenn Sie [`preventDefault()`](/de/docs/Web/API/Event/preventDefault) für das Ereignis `mouseup` aufrufen (nicht jedoch für `auxclick`), wird die Zurück- oder Vorwärtsnavigation verhindert. So können Sie die Tasten für eigene Aktionen verwenden. ([Firefox-Bug 2073171](https://bugzil.la/2073171), [Firefox-Bug 2094975](https://bugzil.la/2094975))
- Die Schlüsselformat-Aliasse `raw-secret` und `raw-public` werden jetzt in der [Web Crypto API](/de/docs/Web/API/Web_Crypto_API) unterstützt. Sie können als Argument `format` für [`SubtleCrypto.importKey()`](/de/docs/Web/API/SubtleCrypto/importKey) und [`SubtleCrypto.exportKey()`](/de/docs/Web/API/SubtleCrypto/exportKey) verwendet werden. ([Firefox-Bug 2086697](https://bugzil.la/2086697))

#### Medien, WebRTC und Web Audio

- Die Eigenschaften [`audioLevel`](/de/docs/Web/API/RTCAudioSourceStats/audioLevel), [`totalAudioEnergy`](/de/docs/Web/API/RTCAudioSourceStats/totalAudioEnergy) und [`totalSamplesDuration`](/de/docs/Web/API/RTCAudioSourceStats/totalSamplesDuration) von [`RTCAudioSourceStats`](/de/docs/Web/API/RTCAudioSourceStats) werden jetzt unterstützt. Sie geben die Lautstärke und Dauer des Audiosignals an, das von einem lokalen Track erfasst und über eine [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) gesendet wird. Damit können Sie beispielsweise eine Mikrofonpegelanzeige darstellen oder prüfen, ob tatsächlich Audio gesendet wird. Sie finden diese Werte in den `media-source`-Statistiken, die [`RTCPeerConnection.getStats()`](/de/docs/Web/API/RTCPeerConnection/getStats) für Audiotracks zurückgibt. ([Firefox-Bug 1728364](https://bugzil.la/1728364))
- MP3-Audiostreams werden jetzt in [Media Source Extensions (MSE)](/de/docs/Web/API/Media_Source_Extensions_API) unterstützt. Sie können MP3-Daten an einen [`SourceBuffer`](/de/docs/Web/API/SourceBuffer) anhängen, um sie mit [`MediaSource`](/de/docs/Web/API/MediaSource) zu verwenden. ([Firefox-Bug 1169485](https://bugzil.la/1169485))
- Die Option [`iceCandidatePoolSize`](/de/docs/Web/API/RTCPeerConnection/RTCPeerConnection#icecandidatepoolsize) des Konstruktors [`RTCPeerConnection()`](/de/docs/Web/API/RTCPeerConnection/RTCPeerConnection) und von [`RTCPeerConnection.setConfiguration()`](/de/docs/Web/API/RTCPeerConnection/setConfiguration) wird jetzt unterstützt. Damit können Sie ICE-Kandidaten sammeln, bevor [`RTCPeerConnection.setLocalDescription()`](/de/docs/Web/API/RTCPeerConnection/setLocalDescription) aufgerufen wird, sodass eine Verbindung schneller aufgebaut werden kann. ([Firefox-Bug 1529398](https://bugzil.la/1529398))

#### Entfernungen

- Die nicht standardisierten Eigenschaften [`hand`](/de/docs/Web/API/Gamepad/hand), [`hapticActuators`](/de/docs/Web/API/Gamepad/hapticActuators) und [`pose`](/de/docs/Web/API/Gamepad/pose) der Schnittstelle [`Gamepad`](/de/docs/Web/API/Gamepad) sind jetzt veraltet. Ihre Verwendung gibt eine Warnung in der Konsole aus. Diese Eigenschaften werden nur in Firefox unterstützt und voraussichtlich in einer zukünftigen Version entfernt. ([Firefox-Bug 2089662](https://bugzil.la/2089662) und [Firefox-Bug 2091012](https://bugzil.la/2091012))

### WebDriver-Konformität (WebDriver BiDi, Marionette)

#### WebDriver BiDi

- Für den Befehl `session.new` wurde der Abgleich der Capabilities implementiert. Firefox prüft jetzt die Capabilities `browserName`, `browserVersion` und `platformName` gegen den laufenden Browser und gibt den Fehler `session not created` zurück, wenn sie nicht übereinstimmen. ([Firefox-Bug 1836288](https://bugzil.la/1836288)).

#### Marionette

- Die Einstellungen `marionette.navigate-after-click.enabled` und `marionette.navigate-after-click.timeout`, die zuvor keine Wirkung hatten, wurden korrigiert. Sie können damit jetzt das Warten auf eine mögliche Navigation nach einem Klick auf ein Element deaktivieren oder die Wartezeit ändern. ([Firefox-Bug 2086148](https://bugzil.la/2086148)).

## Änderungen für Add-on-Entwickler

- {{WebExtAPIRef("omnibox.setDefaultSuggestion")}} gibt jetzt ein {{jsxref("Promise")}} zurück. Zuvor wurde `undefined` zurückgegeben. Diese Änderung stellt die Kompatibilität mit Chrome her. ([Firefox-Bug 2090052](https://bugzil.la/2090052))

## Experimentelle Webfunktionen

Diese Funktionen sind in Firefox 162 enthalten, aber standardmäßig deaktiviert.
Um sie auszuprobieren, suchen Sie auf der Seite `about:config` nach der jeweiligen Einstellung und setzen Sie sie auf `true`.
Weitere solche Funktionen finden Sie auf der Seite [Experimentelle Funktionen](/de/docs/Mozilla/Firefox/Experimental_features).

- **CSS-Funktion `ident()`** (`layout.css.ident-function.enabled`): Die CSS-Funktion `ident()` akzeptiert eine Zeichenfolge als Argument und gibt sie als CSS-Bezeichner zurück. Dadurch lassen sich Bezeichner in CSS dynamisch erstellen. ([Firefox-Bug 2088337](https://bugzil.la/2088337))
- **CSS-Funktion `inherit()`** (`layout.css.inherit-function.enabled`): Die CSS-Funktion `inherit()` übernimmt den geerbten Wert einer CSS-Eigenschaft und ermöglicht optionale Änderungen daran. So können berechnete Werte vom geerbten Wert abgeleitet werden. ([Firefox-Bug 2091710](https://bugzil.la/2091710))
- **CSS-Funktion `random-item()`** (`layout.css.random-item.enabled`): Die CSS-Funktion {{cssxref("random-item")}} wählt zufällig einen Wert aus einer Liste aus und verwendet ihn als Eigenschaftswert. ([Firefox-Bug 2092915](https://bugzil.la/2092915))
- **Blockieren von Cookies für `file:`-URLs** (nur Nightly): Eine neue Einstellung blockiert Cookies für `file:`-URLs und verhindert so, dass lokale HTML-Dateien Cookies setzen oder lesen. ([Firefox-Bug 2094146](https://bugzil.la/2094146))
