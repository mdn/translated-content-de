---
title: "Firefox 162: Versionshinweise für Entwickler (Stable)"
short-title: Firefox 162 (Stable)
slug: Mozilla/Firefox/Releases/162
l10n:
  sourceCommit: 4cdad53ab878d7611668cdfc83be3c3e914e35a6
---

Dieser Artikel informiert über Änderungen in Firefox 162, die für Entwickler relevant sind.
Firefox 162 wurde am [8. Dezember 2026](https://whattrainisitnow.com/release/?version=162) veröffentlicht.

## Änderungen für Webentwickler

### Barrierefreiheit

- Die ARIA-Rollen [`sectionheader`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/sectionheader_role) und [`sectionfooter`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/sectionfooter_role) werden jetzt unterstützt. Sie kennzeichnen den Kopf- und Fußbereich eines Abschnitts und unterscheiden sich damit von den Landmark-Rollen [`banner`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role) und [`contentinfo`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role) auf Seitenebene. Ein {{HTMLElement("header")}}- oder {{HTMLElement("footer")}}-Element innerhalb eines `<article>`-, `<aside>`-, `<main>`-, `<nav>`- oder `<section>`-Elements hat jetzt die Rolle `sectionheader` beziehungsweise `sectionfooter` statt `generic`. ([Firefox-Bug 1893684](https://bugzil.la/1893684))

### HTML

- Die globalen Attribute [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset) und [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset) werden jetzt unterstützt, ebenso die zugehörigen Eigenschaften [`HTMLElement.headingOffset`](/de/docs/Web/API/HTMLElement/headingOffset) und [`HTMLElement.headingReset`](/de/docs/Web/API/HTMLElement/headingReset). Das Attribut `headingoffset` erhöht die berechnete Überschriftenebene der Überschriften innerhalb eines Elements. Wenn beispielsweise eine wiederverwendbare Karte für ihren Titel ein `<h1>` verwendet, wird der Titel durch Einfügen der Karte in `<section headingoffset="1">` zu einer Überschrift der Ebene 2, ohne dass das Markup der Karte geändert werden muss. Das Attribut `headingreset` verhindert, dass die Offsets übergeordneter Elemente auf die Überschriften innerhalb des Elements angewendet werden, für das es gesetzt ist. ([Firefox-Bug 2044348](https://bugzil.la/2044348))
- Das Attribut `blocking="render"` der Elemente {{HTMLElement("link",,"blocking")}}, {{HTMLElement("script",,"blocking")}} und {{HTMLElement("style",,"blocking")}} wird jetzt unterstützt.
  Damit können Sie das {{Glossary("Render_blocking", "Rendering")}} der Seite blockieren, bis das entsprechend gekennzeichnete Stylesheet geladen oder das Skript ausgeführt wurde. So erscheint die Seite nicht zunächst ohne Formatierung oder unvollständig.
  Sie können außerdem [`<link rel="expect">`](/de/docs/Web/HTML/Reference/Attributes/rel#expect) mit `blocking="render"` verwenden, um das Rendering zu blockieren, bis ein bestimmtes Element im Dokument geparst wurde.
  ([Firefox-Bug 2088945](https://bugzil.la/2088945))
- Ein Dokument kann jetzt mehr als ein [`<script type="importmap">`](/de/docs/Web/HTML/Reference/Elements/script/type/importmap)-Element enthalten. Firefox [führt mehrere Import-Maps zusammen](/de/docs/Web/HTML/Reference/Elements/script/type/importmap#merging_multiple_import_maps), während es sie registriert. Sie müssen daher nicht mehr alle Modulzuordnungen im Voraus in einer einzigen Import-Map deklarieren. ([Firefox-Bug 2093267](https://bugzil.la/2093267))

### CSS

- Die API [CSS Typed Object Model (CSS Typed OM)](/de/docs/Web/API/CSS_Typed_OM_API) ist jetzt in allen Kanälen standardmäßig aktiviert. Sie stellt CSS-Eigenschaftswerte als typisierte JavaScript-Objekte bereit, die über [`HTMLElement.attributeStyleMap`](/de/docs/Web/API/HTMLElement/attributeStyleMap) und [`Element.computedStyleMap()`](/de/docs/Web/API/Element/computedStyleMap) zugänglich sind. Außerdem bietet sie [numerische CSS-Factory-Funktionen](/de/docs/Web/API/CSS/factory_functions_static) wie `CSS.px()` und `CSS.em()`. ([Firefox-Bug 2089681](https://bugzil.la/2089681))
- Der Wert `border-area` für die Eigenschaft {{cssxref("background-clip")}} wird jetzt unterstützt. Er beschränkt den Hintergrund auf den Bereich innerhalb des Rahmens eines Elements, einschließlich der Bereiche unter transparenten Teilen des Rahmens. ([Firefox-Bug 2093287](https://bugzil.la/2093287))
- Die Pseudoklassen {{cssxref(":heading")}} und {{cssxref(":heading_function", ":heading()")}} werden jetzt unterstützt. `:heading` stimmt mit allen Überschriftenelementen (`<h1>` bis `<h6>`) überein. `:heading()` stimmt mit den Überschriftenelementen überein, deren Ebene in einer durch Kommas getrennten Liste ganzer Zahlen steht, beispielsweise `:heading(2, 3)`. `:heading()` verwendet die berechnete Überschriftenebene und berücksichtigt daher die Attribute [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset) und [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset). ([Firefox-Bug 2044348](https://bugzil.la/2044348))

### JavaScript

- Assertions für die Grenzen des Eingabestrings in regulären Ausdrücken (`\A` und `\z`) werden jetzt unterstützt. `\A` stimmt nur am Anfang des Eingabestrings überein und `\z` nur an dessen Ende, unabhängig vom Flag `m` (Multiline). Anders als `^` und `$` werden sie also nicht von `m` beeinflusst. ([Firefox-Bug 2059792](https://bugzil.la/2059792))

### HTTP

- Streaming-Request-Bodys werden jetzt in allen Kanälen standardmäßig unterstützt. Sie können einen [`ReadableStream`](/de/docs/Web/API/ReadableStream) als `body` eines [`Request`](/de/docs/Web/API/Request) übergeben. Dadurch ist ein schrittweiser Upload möglich, ohne zuerst die gesamte Nutzlast zwischenspeichern zu müssen. ([Firefox-Bug 2089458](https://bugzil.la/2089458))

### APIs

#### DOM

- [Dokumentübergreifende View Transitions](/de/docs/Web/API/View_Transition_API/Using#basic_mpa_view_transition) werden jetzt mithilfe der {{cssxref("@view-transition")}}-At-Regel unterstützt.
  Sie animieren den Wechsel zwischen zwei Seiten desselben Ursprungs, wenn der Benutzer in einer mehrseitigen Anwendung von einer Seite zur anderen navigiert.
  Mit dem Deskriptor `types` der At-Regel können Sie [View-Transition-Typen](/de/docs/Web/API/View_Transition_API/Using_types#using_types_with_cross-document_view_transitions_via_view-transition) festlegen und so unterschiedliche Animationen für verschiedene Arten der Navigation verwenden.
  Die Transition kann mit JavaScript über die Ereignisse [`pageswap`](/de/docs/Web/API/Window/pageswap_event) und [`pagereveal`](/de/docs/Web/API/Window/pagereveal_event) angepasst werden. Die At-Regel lässt sich über die Schnittstelle [`CSSViewTransitionRule`](/de/docs/Web/API/CSSViewTransitionRule) untersuchen.
  ([Firefox-Bug 2088945](https://bugzil.la/2088945))
- Declarative Web Push wird jetzt als Teil der [Push API](/de/docs/Web/API/Push_API) unterstützt. Im deklarativen Format gesendete Push-Nachrichten werden direkt als Benachrichtigungen angezeigt, ohne einen Service Worker einzubeziehen. Die [`navigate`](/de/docs/Web/API/Notification/navigate)-URL der Benachrichtigung wird geöffnet, wenn der Benutzer darauf klickt. Push-Abonnements können jetzt auch ohne Service-Worker-Registrierung über das von `window.pushManager` zurückgegebene [`PushManager`](/de/docs/Web/API/PushManager)-Objekt verwaltet werden. ([Firefox-Bug 1935325](https://bugzil.la/1935325))
- Die Maustasten 4 und 5 – sofern vorhanden, üblicherweise die Tasten _Zurück_ und _Vorwärts_ des Browsers – lösen auf Desktop-Systemen jetzt die Ereignisse [`mousedown`](/de/docs/Web/API/Element/mousedown_event), [`mouseup`](/de/docs/Web/API/Element/mouseup_event) und [`auxclick`](/de/docs/Web/API/Element/auxclick_event) aus. Die Eigenschaft [`MouseEvent.button`](/de/docs/Web/API/MouseEvent/button) hat dabei den Wert `3` beziehungsweise `4`. Ein Aufruf von [`preventDefault()`](/de/docs/Web/API/Event/preventDefault) beim `mouseup`-Ereignis – nicht aber bei `auxclick` – verhindert die Zurück- oder Vorwärtsnavigation. So können Sie die Tasten für eigene Aktionen verwenden. ([Firefox-Bug 2073171](https://bugzil.la/2073171), [Firefox-Bug 2094975](https://bugzil.la/2094975))
- Die Key-Format-Aliase `raw-secret` und `raw-public` werden jetzt in der [Web Crypto API](/de/docs/Web/API/Web_Crypto_API) unterstützt. Sie können als `format`-Argument an [`SubtleCrypto.importKey()`](/de/docs/Web/API/SubtleCrypto/importKey) und [`SubtleCrypto.exportKey()`](/de/docs/Web/API/SubtleCrypto/exportKey) übergeben werden. ([Firefox-Bug 2086697](https://bugzil.la/2086697))

#### Medien, WebRTC und Web Audio

- Die Eigenschaften [`audioLevel`](/de/docs/Web/API/RTCAudioSourceStats/audioLevel), [`totalAudioEnergy`](/de/docs/Web/API/RTCAudioSourceStats/totalAudioEnergy) und [`totalSamplesDuration`](/de/docs/Web/API/RTCAudioSourceStats/totalSamplesDuration) von [`RTCAudioSourceStats`](/de/docs/Web/API/RTCAudioSourceStats) werden jetzt unterstützt. Sie geben Auskunft über die Lautstärke und Dauer des Audiosignals, das von einem lokalen Track erfasst und über eine [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) gesendet wird. Damit können Sie beispielsweise eine Mikrofonpegelanzeige darstellen oder prüfen, ob tatsächlich Audio gesendet wird. Die Eigenschaften sind in den `media-source`-Statistiken für Audio-Tracks enthalten, die [`RTCPeerConnection.getStats()`](/de/docs/Web/API/RTCPeerConnection/getStats) zurückgibt. ([Firefox-Bug 1728364](https://bugzil.la/1728364))
- MP3-Audiostreams werden jetzt in [Media Source Extensions (MSE)](/de/docs/Web/API/Media_Source_Extensions_API) unterstützt. Sie können MP3-Daten an einen [`SourceBuffer`](/de/docs/Web/API/SourceBuffer) anhängen, um sie mit [`MediaSource`](/de/docs/Web/API/MediaSource) zu verwenden. ([Firefox-Bug 1169485](https://bugzil.la/1169485))
- Die Option [`iceCandidatePoolSize`](/de/docs/Web/API/RTCPeerConnection/RTCPeerConnection#icecandidatepoolsize) des Konstruktors [`RTCPeerConnection()`](/de/docs/Web/API/RTCPeerConnection/RTCPeerConnection) und von [`RTCPeerConnection.setConfiguration()`](/de/docs/Web/API/RTCPeerConnection/setConfiguration) wird jetzt unterstützt. Damit können Sie ICE-Kandidaten sammeln, bevor [`RTCPeerConnection.setLocalDescription()`](/de/docs/Web/API/RTCPeerConnection/setLocalDescription) aufgerufen wird, sodass eine Verbindung schneller aufgebaut werden kann. ([Firefox-Bug 1529398](https://bugzil.la/1529398))

#### Entfallende Funktionen

- Die nicht standardisierten Eigenschaften [`hand`](/de/docs/Web/API/Gamepad/hand), [`hapticActuators`](/de/docs/Web/API/Gamepad/hapticActuators) und [`pose`](/de/docs/Web/API/Gamepad/pose) der Schnittstelle [`Gamepad`](/de/docs/Web/API/Gamepad) gelten jetzt als veraltet. Bei ihrer Verwendung wird eine Warnung in der Konsole ausgegeben. Diese Eigenschaften werden nur in Firefox unterstützt und voraussichtlich in einer zukünftigen Version entfernt. ([Firefox-Bug 2089662](https://bugzil.la/2089662) und [Firefox-Bug 2091012](https://bugzil.la/2091012))

### WebDriver-Konformität (WebDriver BiDi, Marionette)

#### WebDriver BiDi

- Für den Befehl `session.new` wurde die Überprüfung der angeforderten Fähigkeiten implementiert. Firefox vergleicht jetzt die Fähigkeiten `browserName`, `browserVersion` und `platformName` mit dem laufenden Browser und gibt bei Abweichungen den Fehler `session not created` zurück. ([Firefox-Bug 1836288](https://bugzil.la/1836288))

#### Marionette

- Die Einstellungen `marionette.navigate-after-click.enabled` und `marionette.navigate-after-click.timeout`, die zuvor keine Wirkung hatten, wurden korrigiert. Sie können damit jetzt das Warten auf eine mögliche Navigation nach einem Klick auf ein Element deaktivieren oder dessen Dauer ändern. ([Firefox-Bug 2086148](https://bugzil.la/2086148))

## Änderungen für Add-on-Entwickler

- {{WebExtAPIRef("omnibox.setDefaultSuggestion")}} gibt jetzt eine {{jsxref("Promise")}} zurück. Zuvor gab die Methode `undefined` zurück. Diese Änderung sorgt für Kompatibilität mit Chrome. ([Firefox-Bug 2090052](https://bugzil.la/2090052))

## Experimentelle Webfunktionen

Diese Funktionen sind in Firefox 162 enthalten, aber standardmäßig deaktiviert.
Um sie auszuprobieren, suchen Sie auf der Seite `about:config` nach der jeweiligen Einstellung und setzen Sie sie auf `true`.
Weitere solche Funktionen finden Sie auf der Seite [Experimentelle Funktionen](/de/docs/Mozilla/Firefox/Experimental_features).

- **CSS-Funktion `ident()`** (`layout.css.ident-function.enabled`): Die CSS-Funktion {{cssxref("ident_function", "ident()")}} verbindet einen oder mehrere Strings, ganze Zahlen und Identifikatoren zu einem einzigen CSS-Identifikator. So lässt sich beispielsweise aus einem Wert von {{cssxref("var()")}} oder {{cssxref("attr()")}} ein Name bilden. Die Funktion kann in CSS-Eigenschaftswerten verwendet werden, die einen Identifikator zulassen. In Nightly ist sie standardmäßig aktiviert. ([Firefox-Bug 2088337](https://bugzil.la/2088337))
- **CSS-Funktion `inherit()`** (`layout.css.inherit-function.enabled`): Die CSS-Funktion [`inherit()`](/de/docs/Web/CSS/Reference/Values/inherit_function) gibt den berechneten Wert einer [benutzerdefinierten Eigenschaft](/de/docs/Web/CSS/Reference/Properties/--*) des Elternelements zurück und akzeptiert einen optionalen Fallback-Wert. Damit lässt sich aus dem Wert des Elternelements oder dem Fallback-Wert ein neuer Wert ableiten, beispielsweise indem `inherit()` innerhalb von `calc()` verwendet wird. ([Firefox-Bug 2091710](https://bugzil.la/2091710))
- **CSS-Funktion `random-item()`** (`layout.css.random-item.enabled`): Die CSS-Funktion {{cssxref("random-item")}} wählt zufällig einen Wert aus einer Werteliste aus und verwendet ihn in einem Eigenschaftswert. ([Firefox-Bug 2092915](https://bugzil.la/2092915))
- **Blockieren von Cookies für `file:`-URLs** (nur Nightly): Eine neue Einstellung blockiert Cookies für `file:`-URLs und verhindert damit, dass lokale HTML-Dateien Cookies setzen oder lesen. ([Firefox-Bug 2094146](https://bugzil.la/2094146))
- **Promises für das Laden von Dokumenten** (`dom.document.load_promises.enabled`): Die Eigenschaften `document.parsed`, `document.contentLoaded` und `document.loaded` werden jetzt unterstützt. Jede gibt eine {{jsxref("Promise")}} zurück, die erfüllt wird, sobald das Parsen des Dokuments abgeschlossen ist, `DOMContentLoaded` ausgelöst wurde beziehungsweise das Dokument und seine Unterressourcen vollständig geladen wurden. ([Firefox-Bug 2091511](https://bugzil.la/2091511))
