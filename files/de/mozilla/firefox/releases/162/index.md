---
title: Firefox 162 – Versionshinweise für Entwickler (Stable)
short-title: Firefox 162 (Stable)
slug: Mozilla/Firefox/Releases/162
l10n:
  sourceCommit: 162155a37a57fc2ac6fab1f70d51ecd2d7e0b53d
---

Dieser Artikel informiert über die Änderungen in Firefox 162, die für Entwickler relevant sind.
Firefox 162 wurde am [8. Dezember 2026](https://whattrainisitnow.com/release/?version=162) veröffentlicht.

## Änderungen für Webentwickler

### HTML

- Die ARIA-Rollen `sectionheader` und `sectionfooter` werden jetzt unterstützt. Sie kennzeichnen den Header und Footer eines Abschnitts und unterscheiden sich damit von den seitenweiten Landmark-Rollen [`banner`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role) und [`contentinfo`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role). ([Firefox-Bug 1893684](https://bugzil.la/1893684))
- Das Attribut [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset) ist jetzt standardmäßig aktiviert. Damit können Sie die berechnete Überschriftenebene von Überschriften innerhalb eines Teilbaums um einen bestimmten Wert verschieben. ([Firefox-Bug 2044348](https://bugzil.la/2044348))

### CSS

- Die API [CSS Typed Object Model (CSS Typed OM)](/de/docs/Web/API/CSS_Typed_OM_API) ist jetzt in allen Kanälen standardmäßig aktiviert. Sie stellt CSS-Eigenschaftswerte als typisierte JavaScript-Objekte bereit, auf die über [`HTMLElement.attributeStyleMap`](/de/docs/Web/API/HTMLElement/attributeStyleMap) und [`Element.computedStyleMap()`](/de/docs/Web/API/Element/computedStyleMap) zugegriffen werden kann. Außerdem bietet sie [numerische CSS-Factory-Funktionen](/de/docs/Web/API/CSS/factory_functions_static) wie `CSS.px()` und `CSS.em()`. ([Firefox-Bug 2089681](https://bugzil.la/2089681))
- Der Wert `border-area` für die Eigenschaft {{cssxref("background-clip")}} wird jetzt unterstützt. Er beschränkt den Hintergrund auf den Bereich innerhalb des Rahmens des Elements, einschließlich der Bereiche unter transparenten Teilen des Rahmens. ([Firefox-Bug 2093287](https://bugzil.la/2093287))

### JavaScript

- Assertions für die Grenzen des Eingabestrings in regulären Ausdrücken (`\A` und `\z`) werden jetzt unterstützt. `\A` trifft nur am Anfang des Eingabestrings zu und `\z` nur an dessen Ende – unabhängig vom Flag `m` (multiline). Im Gegensatz dazu werden `^` und `$` von `m` beeinflusst. ([Firefox-Bug 2059792](https://bugzil.la/2059792))
- Mehrere [`<script type="importmap">`](/de/docs/Web/HTML/Reference/Elements/script/type/importmap)-Elemente werden jetzt in allen Kanälen standardmäßig unterstützt. Import Maps werden in Dokumentreihenfolge zusammengeführt. Bei gleichen Specifiers überschreiben spätere Einträge die früheren. ([Firefox-Bug 2093267](https://bugzil.la/2093267))

### HTTP

- Streaming-Request-Bodys werden jetzt in allen Kanälen standardmäßig unterstützt. Sie können einen [`ReadableStream`](/de/docs/Web/API/ReadableStream) als `body` eines [`Request`](/de/docs/Web/API/Request) übergeben. Dadurch sind schrittweise Uploads möglich, ohne zuvor die gesamte Nutzlast zwischenzuspeichern. ([Firefox-Bug 2089458](https://bugzil.la/2089458))

### APIs

#### DOM

- Die Eigenschaften `document.parsed`, `document.contentLoaded` und `document.loaded` werden jetzt unterstützt. Jede gibt eine {{jsxref("Promise")}} zurück, die erfüllt wird, sobald das Parsen des Dokuments abgeschlossen ist, `DOMContentLoaded` ausgelöst wurde beziehungsweise `load` ausgelöst wurde. ([Firefox-Bug 2091511](https://bugzil.la/2091511))
- Seitenübergreifende [View Transitions](/de/docs/Web/API/View_Transition_API) sind jetzt in allen Kanälen standardmäßig aktiviert. Wenn zwei Seiten in ihrem CSS mit {{cssxref("@view-transition")}} `{ navigation: auto; }` ihre Teilnahme festlegen, wird beim Navigieren zwischen ihnen eine View-Transition-Animation abgespielt. ([Firefox-Bug 2088945](https://bugzil.la/2088945))
- [Deklaratives Web Push](/de/docs/Web/API/Push_API) wird jetzt unterstützt. Damit können Seiten Push-Benachrichtigungen über ein HTML-Element `<link rel="push">` abonnieren, ohne dass zuvor ein Service Worker in JavaScript registriert werden muss. ([Firefox-Bug 1935325](https://bugzil.la/1935325))
- Die Maustasten 4 und 5 (die Zurück- und Vorwärts-Tasten des Browsers, die viele Mäuse besitzen) lösen auf Webseiten jetzt korrekt die Ereignisse [`mousedown`](/de/docs/Web/API/Element/mousedown_event), [`mouseup`](/de/docs/Web/API/Element/mouseup_event) und [`click`](/de/docs/Web/API/Element/click_event) aus. In Mausereignisobjekten werden sie als [`button`](/de/docs/Web/API/MouseEvent/button)-Werte `3` und `4` gemeldet. ([Firefox-Bug 2073171](https://bugzil.la/2073171))
- Die Schlüsselformat-Aliase `raw-secret` und `raw-public` werden jetzt in der [Web Crypto API](/de/docs/Web/API/Web_Crypto_API) unterstützt. Sie können als Argument `format` für [`SubtleCrypto.importKey()`](/de/docs/Web/API/SubtleCrypto/importKey) und [`SubtleCrypto.exportKey()`](/de/docs/Web/API/SubtleCrypto/exportKey) verwendet werden. ([Firefox-Bug 2086697](https://bugzil.la/2086697))
- Die Konfigurationsoption `iceCandidatePoolSize` von [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) wird jetzt unterstützt. Wenn Sie einen Wert ungleich null festlegen, werden ICE-Kandidaten gesammelt, bevor die Peer-Verbindung hergestellt wird. Dadurch verkürzt sich die Zeit für den Verbindungsaufbau. ([Firefox-Bug 1529398](https://bugzil.la/1529398))

#### Medien, WebRTC und Web Audio

- Die Eigenschaften [`audioLevel`](/de/docs/Web/API/RTCAudioSourceStats/audioLevel), [`totalAudioEnergy`](/de/docs/Web/API/RTCAudioSourceStats/totalAudioEnergy) und [`totalSamplesDuration`](/de/docs/Web/API/RTCAudioSourceStats/totalSamplesDuration) von [`RTCAudioSourceStats`](/de/docs/Web/API/RTCAudioSourceStats) werden jetzt unterstützt. Sie geben die Lautstärke und Dauer des Audiosignals an, das von einem lokalen Track erfasst und über eine [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) gesendet wird. So können Sie beispielsweise eine Mikrofon-Pegelanzeige darstellen oder prüfen, ob tatsächlich Audio gesendet wird. Für Audiotracks finden Sie diese Werte in den `media-source`-Statistiken, die [`RTCPeerConnection.getStats()`](/de/docs/Web/API/RTCPeerConnection/getStats) zurückgibt. ([Firefox-Bug 1728364](https://bugzil.la/1728364))
- MP3-Audiostreams werden jetzt in [Media Source Extensions (MSE)](/de/docs/Web/API/Media_Source_Extensions_API) unterstützt. Sie können MP3-Daten an einen [`SourceBuffer`](/de/docs/Web/API/SourceBuffer) anhängen, um sie mit [`MediaSource`](/de/docs/Web/API/MediaSource) zu verwenden. ([Firefox-Bug 1169485](https://bugzil.la/1169485))

#### Entfernungen

- Einige nicht standardisierte Attribute der Schnittstelle [`Gamepad`](/de/docs/Web/API/Gamepad), die nur in Firefox verfügbar waren, sind jetzt als veraltet markiert und geben eine Warnung in der Konsole aus. ([Firefox-Bug 2089662](https://bugzil.la/2089662))

### WebDriver-Konformität (WebDriver BiDi, Marionette)

#### WebDriver BiDi

- Für den Befehl `session.new` wurde der Abgleich von Capabilities implementiert. Firefox gleicht jetzt die Capabilities `browserName`, `browserVersion` und `platformName` mit dem laufenden Browser ab und gibt bei Abweichungen den Fehler `session not created` zurück. ([Firefox-Bug 1836288](https://bugzil.la/1836288)).

#### Marionette

- Die Einstellungen `marionette.navigate-after-click.enabled` und `marionette.navigate-after-click.timeout`, die zuvor keine Wirkung hatten, wurden korrigiert. Sie können damit jetzt das Warten auf eine mögliche Navigation nach einem Klick auf ein Element deaktivieren oder dessen Dauer ändern. ([Firefox-Bug 2086148](https://bugzil.la/2086148)).

## Änderungen für Add-on-Entwickler

- {{WebExtAPIRef("omnibox.setDefaultSuggestion")}} gibt jetzt eine {{jsxref("Promise")}} zurück. Zuvor wurde `undefined` zurückgegeben. Diese Änderung stellt die Kompatibilität mit Chrome her. ([Firefox-Bug 2090052](https://bugzil.la/2090052))

## Experimentelle Web-Funktionen

Diese Funktionen sind in Firefox 162 enthalten, aber standardmäßig deaktiviert.
Um sie auszuprobieren, suchen Sie auf der Seite `about:config` nach der jeweiligen Einstellung und setzen Sie sie auf `true`.
Weitere solche Funktionen finden Sie auf der Seite [Experimentelle Funktionen](/de/docs/Mozilla/Firefox/Experimental_features).

- **CSS-Funktion `ident()`** (`layout.css.ident-function.enabled`): Die CSS-Funktion `ident()` nimmt einen String als Argument entgegen und gibt ihn als CSS-Identifier zurück. Damit lassen sich Identifier in CSS dynamisch erzeugen. ([Firefox-Bug 2088337](https://bugzil.la/2088337))
- **CSS-Funktion `inherit()`** (`layout.css.inherit-function.enabled`): Die CSS-Funktion `inherit()` übernimmt den geerbten Wert einer CSS-Eigenschaft und erlaubt optionale Änderungen daran. Dadurch können berechnete Werte vom geerbten Wert abgeleitet werden. ([Firefox-Bug 2091710](https://bugzil.la/2091710))
- **CSS-Funktion `random-item()`** (`layout.css.random-item.enabled`): Die CSS-Funktion {{cssxref("random-item")}} wählt zufällig einen Wert aus einer Werteliste aus und verwendet ihn als Eigenschaftswert. ([Firefox-Bug 2092915](https://bugzil.la/2092915))
- **Blockieren von Cookies für `file:`-URLs** (nur Nightly): Eine neue Einstellung blockiert Cookies für `file:`-URLs und verhindert so, dass lokale HTML-Dateien Cookies setzen oder lesen. ([Firefox-Bug 2094146](https://bugzil.la/2094146))
