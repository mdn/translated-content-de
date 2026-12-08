---
title: Firefox 128 – Versionshinweise für Entwickler
short-title: Firefox 128
slug: Mozilla/Firefox/Releases/128
l10n:
  sourceCommit: 3e9f5cf16947e4710194c5c9289f4d0a9b904f76
---

Dieser Artikel informiert über die Änderungen in Firefox 128, die für Entwickler relevant sind. Firefox 128 wurde am [9. Juli 2024](https://whattrainisitnow.com/release/?version=128) veröffentlicht.

## Änderungen für Webentwickler

### HTML

- Das Attribut [`target`](/de/docs/Web/HTML/Reference/Elements/base#target) des Elements `<base>` erlaubt jetzt keine ASCII-Zeilenumbrüche, Tabulatoren oder das Zeichen `<` mehr. Wenn eines davon enthalten ist, wird der Wert in `_blank` geändert. Dies verhindert Angriffe durch die Einschleusung von Markup mithilfe eines nicht geschlossenen `target`-Attributs ([Firefox-Bug 1835157](https://bugzil.la/1835157)).

### CSS

- Die [relative Farbsyntax](/de/docs/Web/CSS/Guides/Colors/Using_relative_colors) ist jetzt standardmäßig aktiviert. Mit ihr können Sie einen Farbwert relativ zu einer Ausgangsfarbe erstellen und eine Farbe mithilfe von [Farbfunktionen](/de/docs/Web/CSS/Guides/Colors#functions) in einem anderen {{Glossary("Color_space", "Farbraum")}} ändern ([Firefox-Bug 1900251](https://bugzil.la/1900251)).
- Die Eigenschaft [`content`](/de/docs/Web/CSS/Reference/Properties/content) unterstützt jetzt [Alternativtext](/de/docs/Web/CSS/Reference/Properties/content#alternative_text_string_counter_attr) für Inhalte, die ein Bild enthalten. Der Alternativtext wird dann im Accessibility Tree des Browsers bereitgestellt. (Siehe [Firefox-Bug 1281158](https://bugzil.la/1281158) und [Firefox-Bug 1896047](https://bugzil.la/1896047).)
- Der Deskriptor [`syntax`](/de/docs/Web/CSS/Reference/At-rules/@property/syntax) der At-Regel {{cssxref("@property")}} unterstützt jetzt den Namen der Syntaxkomponente `<string>`. (Siehe [Firefox-Bug 1846635](https://bugzil.la/1846635).)

#### Entfernungen

- Die Eigenschaften `align-tracks` und `justify-tracks` für das Masonry-Layout wurden entfernt. Diese Eigenschaften waren nur in Firefox implementiert und wurden vor Kurzem [aus der Spezifikation gestrichen](https://github.com/w3c/csswg-drafts/issues/8208) ([Firefox-Bug 1900195](https://bugzil.la/1900195)).

### JavaScript

- Größenveränderbare {{jsxref("ArrayBuffer")}} und erweiterbare {{jsxref("SharedArrayBuffer")}} werden jetzt unterstützt. Damit lässt sich die Größe von Buffern ändern, ohne einen neuen Buffer zuzuweisen und die Daten hineinzukopieren ([Firefox-Bug 1884150](https://bugzil.la/1884150)).
  Die entsprechenden Methoden und Eigenschaften sind:
  - Erweitern Sie einen {{jsxref("SharedArrayBuffer")}} mit der Methode {{jsxref("SharedArrayBuffer.prototype.grow()")}}.
    Die maximal zulässige Größe des Buffers wird über den Parameter `options.maxByteLength` des [Konstruktors `SharedArrayBuffer()`](/de/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer/SharedArrayBuffer#maxbytelength) angegeben.
    Die Eigenschaften {{jsxref("SharedArrayBuffer.prototype.growable")}} und {{jsxref("SharedArrayBuffer.prototype.maxByteLength")}} geben an, ob der Buffer erweitert werden kann beziehungsweise wie groß er maximal sein darf.
  - Ändern Sie die Größe eines {{jsxref("ArrayBuffer")}} mit der Methode {{jsxref("ArrayBuffer.prototype.resize()")}}.
    Die maximal zulässige Größe des Buffers wird über den Parameter `options.maxByteLength` des [Konstruktors `ArrayBuffer()`](/de/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer/ArrayBuffer#maxbytelength) angegeben.
    Die Eigenschaften {{jsxref("ArrayBuffer.prototype.resizable")}} und {{jsxref("ArrayBuffer.prototype.maxByteLength")}} geben an, ob die Größe des Buffers geändert werden kann beziehungsweise wie groß er maximal sein darf.

### HTTP

- Der HTTP-Header [`Accept`](/de/docs/Web/HTTP/Reference/Headers/Accept) enthält bei [Standardanfragen und Bildanfragen](/de/docs/Web/HTTP/Guides/Content_negotiation/List_of_default_Accept_values) jetzt den MIME-Typ `image/svg+xml` ([Firefox-Bug 1711622](https://bugzil.la/1711622)).
- Das {{rfc("9218", "Extensible Prioritization Scheme for HTTP")}} wird jetzt unterstützt. Dazu gehören der HTTP-Anfrage- und Antwort-Header [`Priority`](/de/docs/Web/HTTP/Reference/Headers/Priority), mit dem Clients die erwartete relative Priorität von Ressourcen angeben können, die über eine Verbindung übertragen werden, sowie die HTTP/2- und HTTP/3-Frames `PRIORITY_UPDATE`, mit denen die Priorität nach dem Senden des Headers geändert werden kann ([Firefox-Bug 1865040](https://bugzil.la/1865040)).

### APIs

- [`RTCRtpReceiver.getParameters()`](/de/docs/Web/API/RTCRtpReceiver/getParameters) und [`RTCRtpSender.getParameters()`](/de/docs/Web/API/RTCRtpSender/getParameters) werden jetzt unterstützt. Sie geben jeweils ein Objekt zurück, das die aktuell für die Kodierung und Übertragung von Medien auf den Tracks des Empfängers beziehungsweise Senders verwendeten Codecs beschreibt. ([Firefox-Bug 1534687](https://bugzil.la/1534687).)
- [`Request.bytes()`](/de/docs/Web/API/Request/bytes) und [`Response.bytes()`](/de/docs/Web/API/Response/bytes) werden jetzt unterstützt. Sie bieten eine einfache Möglichkeit, einen {{jsxref("Uint8Array")}} aus einem [`Request`](/de/docs/Web/API/Request) beziehungsweise einer [`Response`](/de/docs/Web/API/Response) zu erhalten. ([Firefox-Bug 1896475](https://bugzil.la/1896475).)
- [`PushMessageData.bytes()`](/de/docs/Web/API/PushMessageData/bytes) wird jetzt unterstützt und gibt die Daten einer Push-Nachricht als Byte-Array in einem {{jsxref("Uint8Array")}}-Objekt zurück. ([Firefox-Bug 1897871](https://bugzil.la/1897871).)
- [`Blob.bytes()`](/de/docs/Web/API/Blob/bytes) wird unterstützt und gibt die Daten eines [`Blob`](/de/docs/Web/API/Blob) als Byte-Array in einem {{jsxref("Uint8Array")}}-Objekt zurück. ([Firefox-Bug 1896509](https://bugzil.la/1896509).)
- [`MediaKeys.getStatusForPolicy()`](/de/docs/Web/API/MediaKeys/getStatusForPolicy) wird jetzt unterstützt. Damit lässt sich prüfen, ob das CDM-Modul, das zum Entschlüsseln DRM-geschützter Inhalte verwendet wird, die Wiedergabe verschlüsselter Mediendaten mit einem „hypothetischen“ Schlüssel anhand vorgegebener Richtlinienanforderungen zulassen würde. Zu diesen Anforderungen gehört beispielsweise die vom System unterstützte Version von [High-bandwidth Digital Content Protection (HDCP)](https://en.wikipedia.org/wiki/High-bandwidth_Digital_Content_Protection).
  So kann eine Anwendung bereits im Voraus feststellen, ob die Wiedergabe in optimaler Auflösung zulässig ist, ohne eine Media-Key-Sitzung erstellen oder eine echte Lizenz abrufen zu müssen. ([Firefox-Bug 1878714](https://bugzil.la/1878714).)
- [`RTCRtpTransceiver.setCodecPreferences()`](/de/docs/Web/API/RTCRtpTransceiver/setCodecPreferences) wird jetzt unterstützt. Damit können die Codecs, die ein lokaler WebRTC-Peer zum Dekodieren empfangener Daten verwenden kann, in der bevorzugten Reihenfolge festgelegt werden. Webanwendungen können so bewirken, dass der entfernte Peer einen bevorzugten Codec auswählt, und die Aushandlung bestimmter Codecs deaktivieren – auch solcher, die für erneute Übertragung, Redundanz und Vorwärtsfehlerkorrektur verwendet werden. ([Firefox-Bug 1396922](https://bugzil.la/1396922).)
- Die Serialisierung von [deklarativem Shadow DOM](/de/docs/Web/API/Web_components/Using_shadow_DOM#declaratively_with_html) wird unterstützt, einschließlich der Methoden [`ShadowRoot.getHTML()`](/de/docs/Web/API/ShadowRoot/getHTML) und [`Element.getHTML()`](/de/docs/Web/API/Element/getHTML) sowie der zugehörigen Eigenschaften [`ShadowRoot.serializable`](/de/docs/Web/API/ShadowRoot/serializable) und [`HTMLTemplateElement.shadowRootSerializable`](/de/docs/Web/API/HTMLTemplateElement/shadowRootSerializable).
- Das Interface [`CSSPropertyRule`](/de/docs/Web/API/CSSPropertyRule) wird jetzt standardmäßig unterstützt und repräsentiert eine CSS-At-Regel [`@property`](/de/docs/Web/CSS/Reference/At-rules/@property). Über das Interface können Sie die Werte von CSS Custom Properties abrufen, die mit der At-Regel `@property` definiert wurden. Dazu gehören [`name`](/de/docs/Web/API/CSSPropertyRule/name), [`syntax`](/de/docs/Web/API/CSSPropertyRule/syntax), [`inherits`](/de/docs/Web/API/CSSPropertyRule/inherits) und [`initialValue`](/de/docs/Web/API/CSSPropertyRule/initialValue) ([Firefox-Bug 1864818](https://bugzil.la/1864818)).
- Die Methode [`registerProperty()`](/de/docs/Web/API/CSS/registerProperty_static) wird jetzt standardmäßig unterstützt. Mit ihr können Sie [CSS Custom Properties](/de/docs/Web/CSS/Reference/Properties/--*) über JavaScript definieren, ähnlich wie mit der At-Regel `@property` in CSS ([Firefox-Bug 1864818](https://bugzil.la/1864818)).

#### Medien, WebRTC und Web Audio

#### Entfernungen

- Die nicht standardisierte Methode `HTMLMediaElement.seekToNextFrame()` wurde entfernt und wird nun von keinem Browser mehr unterstützt. ([Firefox-Bug 1336404](https://bugzil.la/1336404).)

### WebDriver-Konformität (WebDriver BiDi, Marionette)

#### Allgemein

- Die erweiterte Capability „unhandledPromptBehavior“ wird jetzt unterstützt. Sie kann entweder ein String (WebDriver Classic) oder ein JSON-Objekt (WebDriver BiDi) sein. Der Objekttyp bietet für WebDriver BiDi zusätzliche Möglichkeiten, etwa den Umgang mit „beforeunload“-Dialogen. ([Firefox-Bug 1884650](https://bugzil.la/1884650))

#### WebDriver BiDi

- Die Unterstützung für das „BiDi flag“ einer WebDriver-Sitzung wurde hinzugefügt, um der WebDriver-BiDi-Spezifikation zu entsprechen. Damit können Sie Sitzungen erkennen, die für WebDriver BiDi erstellt oder darauf umgestellt wurden. ([Firefox-Bug 1898719](https://bugzil.la/1898719))
- Für den Befehl `network.continueRequest` werden jetzt mehrere zusätzliche Argumente unterstützt. Damit können Sie Header, Cookies, Methode und Body einer Anfrage ändern, bevor sie über das Netzwerk gesendet wird. ([Firefox-Bug 1850680](https://bugzil.la/1850680))
- Das Argument `userContext` wird jetzt im Befehl `permissions.setPermission` unterstützt. Damit können Sie eine Berechtigung auf einen bestimmten Benutzerkontext beschränken, der in Firefox als Container implementiert ist. ([Firefox-Bug 1894217](https://bugzil.la/1894217))
- Ein Fehler in `browsingContext.navigate` wurde behoben, bei dem ein Navigationsfehler eine Fehlerseite lud und nachfolgende Befehle fehlschlagen ließ. ([Firefox-Bug 1878690](https://bugzil.la/1878690))
- Die Reihenfolge, in der `network.responseCompleted`-Ereignisse bei Weiterleitungen ausgegeben werden, wurde korrigiert. Das `responseCompleted`-Ereignis der ursprünglichen Anfrage wird jetzt immer vor den Ereignissen für die Weiterleitung ausgegeben. ([Firefox-Bug 1879580](https://bugzil.la/1879580))
- Um dem aktuellen Verhalten von Firefox zu entsprechen, wurde ein Workaround eingeführt: Cookies, die mit dem Befehl „storage.setCookie“ für dieselbe Domain wie die im Zielkontext geladene Seite hinzugefügt werden, werden nicht partitioniert. ([Firefox-Bug 1898222](https://bugzil.la/1898222))
- Der Befehl `input.setFiles` wurde aktualisiert und löst jetzt einen `UnsupportedOperation`-Fehler aus, wenn die angegebene Datei nicht existiert. ([Firefox-Bug 1887644](https://bugzil.la/1887644))

#### Marionette

- Die Unterstützung für das „HTTP flag“ einer WebDriver-Sitzung wurde hinzugefügt, um der WebDriver-Classic-Spezifikation zu entsprechen. Damit können Sie Sitzungen erkennen, die für WebDriver Classic erstellt wurden. ([Firefox-Bug 1884090](https://bugzil.la/1884090))
- Die Unterstützung für die Permissions API in WebDriver Classic wurde hinzugefügt. ([Firefox-Bug 1524074](https://bugzil.la/1524074))

## Änderungen für Add-on-Entwickler

- Regeln in statischen Regelsätzen für deklarative Netzwerkanfragen können jetzt mit {{WebExtAPIRef("declarativeNetRequest.updateStaticRules")}} aktiviert und deaktiviert werden. Mit {{WebExtAPIRef("declarativeNetRequest.getDisabledRuleIds")}} lassen sich die deaktivierten Regeln eines statischen Regelsatzes auflisten ([Firefox-Bug 1810762](https://bugzil.la/1810762)).
- Eine statische Regel für deklarative Netzwerkanfragen, die über den [Manifest-Schlüssel `declarative_net_request`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/declarative_net_request) definiert wurde, wird jetzt auch dann geladen, wenn sie unbekannte Eigenschaften enthält, ansonsten aber gültig ist ([Firefox-Bug 1886608](https://bugzil.la/1886608)).
- Die Eigenschaften {{WebExtAPIRef("declarativeNetRequest.MAX_NUMBER_OF_DYNAMIC_RULES","MAX_NUMBER_OF_DYNAMIC_RULES")}} und {{WebExtAPIRef("declarativeNetRequest.MAX_NUMBER_OF_SESSION_RULES","MAX_NUMBER_OF_SESSION_RULES")}} wurden zu {{WebExtAPIRef("declarativeNetRequest")}} hinzugefügt. Sie geben die maximale Anzahl dynamischer beziehungsweise sitzungsgebundener Regeln an, die eine Erweiterung hinzufügen kann. Sie ersetzen {{WebExtAPIRef("declarativeNetRequest.MAX_NUMBER_OF_DYNAMIC_AND_SESSION_RULES","MAX_NUMBER_OF_DYNAMIC_AND_SESSION_RULES")}}, das jetzt veraltet ist ([Firefox-Bug 1894128](https://bugzil.la/1894128)).
- Der Standardwert der Eigenschaft `proxyDNS` von {{WebExtAPIRef("proxy.settings")}} ist jetzt bei Verwendung von SOCKS4 `false` und bei SOCKS5 `true`. Zuvor war der Standardwert sowohl für SOCKS4 als auch für SOCKS5 `false` ([Firefox-Bug 1741375](https://bugzil.la/1741375)).
- {{WebExtAPIRef("webRequest.onAuthRequired")}} kann Authentifizierungsanfragen jetzt asynchron verarbeiten, wenn im `addListener`-Parameter `extraInfoSpec` der Wert `"asyncBlocking"` angegeben wird ([Firefox-Bug 1889897](https://bugzil.la/1889897)).
- Der Manifest-Schlüssel [optional_host_permissions](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/optional_host_permissions) wurde hinzugefügt. Damit können Erweiterungen zur Laufzeit Zugriff für APIs anfordern, die Host-Daten lesen oder ändern. Der Benutzer kann diesen Zugriff nach der Installation der Erweiterung gewähren ([Firefox-Bug 1766026](https://bugzil.la/1766026)).
- Die nicht standardisierten Web-API-Ereignisse `overflow` und `underflow` sind jetzt veraltet. Sie sollten vor der Veröffentlichung von Firefox 131 aus Dokumenten von Erweiterungen entfernt werden ([Firefox-Bug 1898445](https://bugzil.la/1898445)).
- Skripte können jetzt in der Ausführungsumgebung der Webseite ausgeführt werden. Dies wird durch die Unterstützung von `MAIN` in {{WebExtAPIRef("scripting.executionWorld","ExecutionWorld")}} für die API {{WebExtAPIRef("scripting")}}, die Ergänzung von `world` in der API {{WebExtAPIRef("contentScripts.register()")}} und die Unterstützung von `world` im Manifest-Schlüssel [`content_scripts`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_scripts) ermöglicht ([Firefox-Bug 1736575](https://bugzil.la/1736575)).
- Die API {{WebExtAPIRef("scripting")}} kann jetzt Skripte und CSS in Seiten mit `about:blank`-, `about:srcdoc`- und `data:`-URLs injizieren, die in einer Sandbox ausgeführt werden. Dies wurde für {{WebExtAPIRef("scripting.executeScript")}}, {{WebExtAPIRef("scripting.insertCSS")}} und {{WebExtAPIRef("scripting.removeCSS")}} in [Firefox-Bug 1475831](https://bugzil.la/1475831) sowie für {{WebExtAPIRef("scripting.registerContentScripts")}} und {{WebExtAPIRef("scripting.updateContentScripts")}} in [Firefox-Bug 1853411](https://bugzil.la/1853411) durch die Einführung von `matchOriginAsFallback` in {{WebExtAPIRef("scripting.RegisteredContentScript")}} umgesetzt.
- Content Scripts werden jetzt auch auf [`http`-, `https`- und `file:`-URLs in einer Sandbox](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/sandbox) ausgeführt ([Firefox-Bug 1411641](https://bugzil.la/1411641)).
- Der [Manifest-Schlüssel `content_scripts`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_scripts) unterstützt jetzt `match_origin_as_fallback`, und {{WebExtAPIRef("contentScripts.register")}} unterstützt `matchOriginAsFallback`. Dadurch können Skripte in `about:`-, `data:`- und `blob:`-Seiten injiziert werden, wenn der Ursprung des Dokuments aufgrund von CSP oder einer iframe-Sandbox opak ist ([Firefox-Bug 1475831](https://bugzil.la/1475831) und [Firefox-Bug 1896669](https://bugzil.la/1896669)). Außerdem können Skripte, die über den Manifest-Schlüssel `content_scripts` registriert wurden, in `blob:`-Seiten jetzt nur noch ausgeführt werden, wenn `match_origin_as_fallback` den Wert `true` hat ([Firefox-Bug 1897113](https://bugzil.la/1897113)).
- Die Eigenschaft `domainType` von {{WebExtAPIRef("declarativeNetRequest.RuleCondition")}} wird jetzt unterstützt ([Firefox-Bug 1797408](https://bugzil.la/1797408)).
- Erweiterungen mit einer unbekannten Eigenschaft im [Manifest-Schlüssel `browser_specific_settings.gecko`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/browser_specific_settings) werden jetzt mit einer Warnung geladen. Zuvor schlug die Installation dieser Erweiterungen fehl. Wenn eine neue Eigenschaft zu `browser_specific_settings.gecko` hinzugefügt wird, können Erweiterungen, die sie verwenden, dadurch auch in Firefox-Versionen ab dieser Version geladen werden ([Firefox-Bug 1757293](https://bugzil.la/1757293)).
- Kontextmenüs, die mit {{WebExtAPIRef("menus.create")}} in Erweiterungen mit einem nicht persistenten Hintergrundskript erstellt wurden, bleiben bei einem Neustart der Erweiterung jetzt zuverlässiger erhalten. Zuvor konnte die Menüregistrierung beim Neustart verloren gehen ([Firefox-Bug 1771328](https://bugzil.la/1771328)).

## Experimentelle Webfunktionen

Diese Funktionen sind neu in Firefox 128 enthalten, aber standardmäßig deaktiviert. Wenn Sie sie ausprobieren möchten, suchen Sie auf der Seite `about:config` nach der jeweiligen Einstellung und setzen Sie sie auf `true`. Weitere solche Funktionen finden Sie auf der Seite [Experimentelle Funktionen](/de/docs/Mozilla/Firefox/Experimental_features).

- **MIME-Typ `image/jxl` im Accept-Header für Standard- und Bildanfragen:** `image.jxl.enabled`.

  Der HTTP-Header [`Accept`](/de/docs/Web/HTTP/Reference/Headers/Accept) kann bei [Standardanfragen und Bildanfragen](/de/docs/Web/HTTP/Guides/Content_negotiation/List_of_default_Accept_values) so konfiguriert werden, dass er die Unterstützung für den MIME-Typ `image/jxl` angibt. ([Firefox-Bug 1711622](https://bugzil.la/1711622).)

- **Cookies Having Independent Partitioned State (CHIPS):** `network.cookie.CHIPS.enabled`.

  Mit [CHIPS](/de/docs/Web/Privacy/Guides/Third-party_cookies/Partitioned_cookies), auch „partitionierte Cookies“ genannt, können Entwickler ein Cookie mithilfe der Direktive [`partitioned`](/de/docs/Web/HTTP/Reference/Headers/Set-Cookie#partitioned) des HTTP-Headers `Set-Cookie` in einen partitionierten Speicher aufnehmen. Ist die Direktive gesetzt, werden Cookies für jede Top-Level-Site getrennt gespeichert. Sie können nur innerhalb der Top-Level-Site, auf der sie gesetzt wurden, und deren Subdomains gelesen werden. Dies verhindert Cross-Site-Tracking, ermöglicht aber weiterhin legitime Verwendungen von Drittanbieter-Cookies, etwa das Beibehalten des Zustands eingebetteter Karten oder Chat-Widgets über verschiedene Subdomains einer Website hinweg. ([Firefox-Bug 1898253](https://bugzil.la/1898253).)

- **Privacy Preserving Attribution API (PPA):** `dom.origin-trials.private-attribution.state`.

  Die [PPA API](https://support.mozilla.org/en-US/kb/privacy-preserving-attribution) bietet eine Alternative zum Tracking von Benutzern für die Zuordnung von Werbewirkung. Sie verwendet das neue Objekt `navigator.privateAttribution` mit den Methoden `saveImpression()` und `measureConversion()`. Weitere Informationen zu PPA finden Sie in der [ursprünglichen Erläuterung](https://github.com/mozilla/explainers/tree/main/archive/ppa-experiment) und der [vorgeschlagenen Spezifikation](https://w3c.github.io/ppa/). Dieses Experiment kann für Websites über einen [Origin Trial](https://wiki.mozilla.org/Origin_Trials) oder im Browser durch Setzen der Einstellung auf `1` aktiviert werden. ([Firefox-Bug 1900929](https://bugzil.la/1900929).)
