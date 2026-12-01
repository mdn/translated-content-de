---
title: Firefox 162 – Versionshinweise für Entwickler (Beta)
short-title: Firefox 162 (Beta)
slug: Mozilla/Firefox/Releases/162
l10n:
  sourceCommit: 82b6d4cfbe5ccb7f0daf16017eb9ca60706da15d
---

Dieser Artikel informiert über Änderungen in Firefox 162, die für Entwickler relevant sind.
Firefox 162 ist die aktuelle [Beta-Version von Firefox](https://www.firefox.com/en-US/channel/desktop/#beta) und erscheint am [8. Dezember 2026](https://whattrainisitnow.com/release/?version=162).

> [!NOTE]
> Die Versionshinweise für diese Firefox-Version sind noch in Bearbeitung.

<!-- Authors: Please uncomment any headings you are writing notes for -->

## Änderungen für Webentwickler

<!-- ### Developer Tools -->

### HTML

- Die ARIA-Rollen `sectionheader` und `sectionfooter` werden jetzt unterstützt. Sie kennzeichnen den Kopf- und Fußbereich eines Abschnitts und unterscheiden sich damit von den Landmark-Rollen [`banner`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role) und [`contentinfo`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role) für die gesamte Seite. ([Firefox-Bug 1893684](https://bugzil.la/1893684))
- Das Attribut [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset) ist jetzt standardmäßig aktiviert. Damit lässt sich die berechnete Ebene von Überschriften innerhalb eines Teilbaums um einen angegebenen Wert verschieben. ([Firefox-Bug 2044348](https://bugzil.la/2044348))

<!-- #### Removals -->

<!-- ### MathML -->

<!-- #### Removals -->

<!-- ### SVG -->

<!-- #### Removals -->

### CSS

- Die API [CSS Typed Object Model (CSS Typed OM)](/de/docs/Web/API/CSS_Typed_OM_API) ist jetzt auf allen Kanälen standardmäßig aktiviert. Sie stellt Werte von CSS-Eigenschaften als typisierte JavaScript-Objekte bereit, auf die über [`HTMLElement.attributeStyleMap`](/de/docs/Web/API/HTMLElement/attributeStyleMap) und [`Element.computedStyleMap()`](/de/docs/Web/API/Element/computedStyleMap) zugegriffen werden kann. Außerdem bietet sie [numerische CSS-Factory-Funktionen](/de/docs/Web/API/CSS/factory_functions_static) wie `CSS.px()` und `CSS.em()`. ([Firefox-Bug 2089681](https://bugzil.la/2089681))
- Der Wert `border-area` für die Eigenschaft {{cssxref("background-clip")}} wird jetzt unterstützt. Er beschränkt den Hintergrund auf den Bereich innerhalb des Rahmens eines Elements, einschließlich der Bereiche unter transparenten Teilen des Rahmens. ([Firefox-Bug 2093287](https://bugzil.la/2093287))

<!-- #### Removals -->

### JavaScript

- Zusicherungen für die Grenzen des Eingabepuffers in regulären Ausdrücken (`\A` und `\z`) werden jetzt unterstützt. `\A` stimmt nur am Anfang der Eingabezeichenfolge überein und `\z` nur an deren Ende – unabhängig vom Flag `m` (multiline). Anders als `\A` und `\z` werden `^` und `$` durch `m` beeinflusst. ([Firefox-Bug 2059792](https://bugzil.la/2059792))
- Mehrere [`<script type="importmap">`](/de/docs/Web/HTML/Reference/Elements/script/type/importmap)-Elemente werden jetzt auf allen Kanälen standardmäßig unterstützt. Import Maps werden in Dokumentreihenfolge zusammengeführt; spätere Einträge überschreiben frühere Einträge für denselben Specifier. ([Firefox-Bug 2093267](https://bugzil.la/2093267))

<!-- #### Removals -->

### HTTP

- Streaming-Request-Bodys werden jetzt auf allen Kanälen standardmäßig unterstützt. Sie können einen [`ReadableStream`](/de/docs/Web/API/ReadableStream) als `body` eines [`Request`](/de/docs/Web/API/Request) übergeben und so Daten schrittweise hochladen, ohne zuvor die gesamte Nutzlast zwischenspeichern zu müssen. ([Firefox-Bug 2089458](https://bugzil.la/2089458))

<!-- #### Removals -->

<!-- ### Security -->

<!-- #### Removals -->

### APIs

#### DOM

- Die Eigenschaften `document.parsed`, `document.contentLoaded` und `document.loaded` werden jetzt unterstützt. Jede gibt ein {{jsxref("Promise")}} zurück, das jeweils erfüllt wird, wenn das Parsen des Dokuments abgeschlossen ist, `DOMContentLoaded` ausgelöst wurde oder `load` ausgelöst wurde. ([Firefox-Bug 2091511](https://bugzil.la/2091511))
- Dokumentübergreifende [View Transitions](/de/docs/Web/API/View_Transition_API) sind jetzt auf allen Kanälen standardmäßig aktiviert. Wenn zwei Seiten in ihrem CSS mit {{cssxref("@view-transition")}} `{ navigation: auto; }` ihre Teilnahme festlegen, wird beim Wechsel zwischen ihnen eine View-Transition-Animation abgespielt. ([Firefox-Bug 2088945](https://bugzil.la/2088945))
- [Declarative Web Push](/de/docs/Web/API/Push_API) wird jetzt unterstützt. Damit können Seiten Push-Benachrichtigungen über ein HTML-Element `<link rel="push">` abonnieren, ohne dass zuvor in JavaScript ein Service Worker registriert werden muss. ([Firefox-Bug 1935325](https://bugzil.la/1935325))
- Die Maustasten 4 und 5 (die auf vielen Mäusen vorhandenen Zurück- und Vorwärts-Tasten des Browsers) lösen auf Webseiten jetzt korrekt die Ereignisse [`mousedown`](/de/docs/Web/API/Element/mousedown_event), [`mouseup`](/de/docs/Web/API/Element/mouseup_event) und [`click`](/de/docs/Web/API/Element/click_event) aus. In Mausereignisobjekten werden sie als [`button`](/de/docs/Web/API/MouseEvent/button)-Werte `3` und `4` gemeldet. ([Firefox-Bug 2073171](https://bugzil.la/2073171))
- Die Schlüsselformat-Aliase `raw-secret` und `raw-public` werden jetzt in der [Web Crypto API](/de/docs/Web/API/Web_Crypto_API) unterstützt. Sie können als Argument `format` für [`SubtleCrypto.importKey()`](/de/docs/Web/API/SubtleCrypto/importKey) und [`SubtleCrypto.exportKey()`](/de/docs/Web/API/SubtleCrypto/exportKey) verwendet werden. ([Firefox-Bug 2086697](https://bugzil.la/2086697))
- Die Konfigurationsoption `iceCandidatePoolSize` von [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) wird jetzt unterstützt. Bei einem Wert ungleich null werden ICE-Kandidaten vor dem Aufbau der Peer-Verbindung gesammelt, was die Zeit bis zum Verbindungsaufbau verkürzt. ([Firefox-Bug 1529398](https://bugzil.la/1529398))

#### Medien, WebRTC und Web Audio

- Die Eigenschaften [`audioLevel`](/de/docs/Web/API/RTCAudioSourceStats/audioLevel), [`totalAudioEnergy`](/de/docs/Web/API/RTCAudioSourceStats/totalAudioEnergy) und [`totalSamplesDuration`](/de/docs/Web/API/RTCAudioSourceStats/totalSamplesDuration) von [`RTCAudioSourceStats`](/de/docs/Web/API/RTCAudioSourceStats) werden jetzt unterstützt. Sie geben Auskunft über die Lautstärke und Dauer des Audios, das von einem lokalen Track erfasst und über eine [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) gesendet wird. So können Sie beispielsweise eine Mikrofon-Pegelanzeige darstellen oder prüfen, ob tatsächlich Audio gesendet wird. Die Eigenschaften finden Sie in den `media-source`-Statistiken, die [`RTCPeerConnection.getStats()`](/de/docs/Web/API/RTCPeerConnection/getStats) für Audio-Tracks zurückgibt. ([Firefox-Bug 1728364](https://bugzil.la/1728364))
- MP3-Audiostreams werden jetzt in [Media Source Extensions (MSE)](/de/docs/Web/API/Media_Source_Extensions_API) unterstützt. Sie können MP3-Daten an einen [`SourceBuffer`](/de/docs/Web/API/SourceBuffer) anhängen, um sie mit [`MediaSource`](/de/docs/Web/API/MediaSource) zu verwenden. ([Firefox-Bug 1169485](https://bugzil.la/1169485))

#### Entfernungen

- Einige nicht standardisierte Attribute der [`Gamepad`](/de/docs/Web/API/Gamepad)-Schnittstelle, die nur in Firefox verfügbar waren, sind jetzt als veraltet gekennzeichnet und geben eine Warnung in der Konsole aus. ([Firefox-Bug 2089662](https://bugzil.la/2089662))

<!-- ### WebAssembly -->

<!-- #### Removals -->

<!-- ### WebDriver conformance (WebDriver BiDi, Marionette) -->

<!-- #### General -->

<!-- #### WebDriver BiDi -->

<!-- #### Marionette -->

## Änderungen für Add-on-Entwickler

- {{WebExtAPIRef("omnibox.setDefaultSuggestion")}} gibt jetzt ein {{jsxref("Promise")}} zurück. Zuvor gab die Methode `undefined` zurück. Diese Änderung stellt die Kompatibilität mit Chrome her. ([Firefox-Bug 2090052](https://bugzil.la/2090052))

<!-- ### Removals -->

<!-- ### Other -->

## Experimentelle Webfunktionen

Diese Funktionen sind in Firefox 162 enthalten, aber standardmäßig deaktiviert.
Um sie auszuprobieren, suchen Sie auf der Seite `about:config` nach der entsprechenden Einstellung und setzen Sie sie auf `true`.
Weitere Funktionen dieser Art finden Sie auf der Seite [Experimentelle Funktionen](/de/docs/Mozilla/Firefox/Experimental_features).

- **CSS-Funktion `ident()`** (`layout.css.ident-function.enabled`): Die CSS-Funktion `ident()` nimmt eine Zeichenfolge als Argument entgegen und gibt sie als CSS-Bezeichner zurück. Dadurch können Bezeichner in CSS dynamisch erstellt werden. ([Firefox-Bug 2088337](https://bugzil.la/2088337))
- **CSS-Funktion `inherit()`** (`layout.css.inherit-function.enabled`): Die CSS-Funktion `inherit()` übernimmt den geerbten Wert einer CSS-Eigenschaft und ermöglicht optionale Änderungen daran. So lassen sich berechnete Werte aus dem geerbten Wert ableiten. ([Firefox-Bug 2091710](https://bugzil.la/2091710))
- **CSS-Funktion `random-item()`** (`layout.css.random-item.enabled`): Die CSS-Funktion `random-item()` wählt einen zufälligen Wert aus einer angegebenen Liste aus. Ein optionaler Parameter `<random-key>` synchronisiert die Auswahl zwischen Elementen oder Eigenschaften, die denselben Schlüssel verwenden. ([Firefox-Bug 2092915](https://bugzil.la/2092915))
- **Blockieren von Cookies für `file:`-URLs** (nur Nightly): Eine neue Einstellung blockiert Cookies für `file:`-URLs und verhindert so, dass lokale HTML-Dateien Cookies setzen oder lesen. ([Firefox-Bug 2094146](https://bugzil.la/2094146))
