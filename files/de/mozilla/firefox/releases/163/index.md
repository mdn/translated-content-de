---
title: Versionshinweise für Entwickler zu Firefox 163 (Beta)
short-title: Firefox 163 (Beta)
slug: Mozilla/Firefox/Releases/163
l10n:
  sourceCommit: aa36a6e20809649a5d24f933aeeb50eff6a6cb01
---

Dieser Artikel informiert über die Änderungen in Firefox 163, die Entwickler betreffen.
Firefox 163 ist die aktuelle [Beta-Version von Firefox](https://www.firefox.com/en-US/channel/desktop/#beta) und wird am [12. Januar 2027](https://whattrainisitnow.com/release/?version=163) veröffentlicht.

> [!NOTE]
> Die Versionshinweise für diese Firefox-Version sind noch in Bearbeitung.

<!-- Authors: Please uncomment any headings you are writing notes for -->

## Änderungen für Webentwickler

<!-- ### Developer Tools -->

<!-- ### HTML -->

<!-- No notable changes. -->

<!-- #### Removals -->

<!-- ### MathML -->

<!-- #### Removals -->

<!-- ### SVG -->

<!-- #### Removals -->

### CSS

- Die Funktion {{cssxref("ident_function", "ident()")}} wird jetzt unterstützt. Sie erstellt einen CSS-Identifier, indem sie Zeichenfolgen, Ganzzahlen und andere Identifier miteinander verbindet. So können Sie Werte wie {{cssxref("view-transition-name")}} oder {{cssxref("anchor-name")}} dynamisch zusammensetzen, beispielsweise aus {{cssxref("attr()")}} oder {{cssxref("sibling-index()")}}. ([Firefox-Bug 2096355](https://bugzil.la/2096355)).

<!-- #### Removals -->

<!-- ### JavaScript -->

<!-- No notable changes. -->

<!-- #### Removals -->

### HTTP

- Stylesheets, die über den Header {{httpheader("Link")}} mit `rel=stylesheet` geladen werden, berücksichtigen jetzt den Parameter `crossorigin`. Sie werden damit über [CORS](/de/docs/Web/HTTP/Guides/CORS) abgerufen, genau wie ein {{htmlelement("link")}}-Element mit dem Attribut [`crossorigin`](/de/docs/Web/HTML/Reference/Attributes/crossorigin). ([Firefox-Bug 2096556](https://bugzil.la/2096556)).

<!-- #### Removals -->

<!-- ### Security -->

<!-- #### Removals -->

### APIs

- Das Ereignis [`drag`](/de/docs/Web/API/HTMLElement/drag_event) gibt jetzt die Koordinaten des Zeigers in seinen Eigenschaften [`clientX`](/de/docs/Web/API/MouseEvent/clientX), [`clientY`](/de/docs/Web/API/MouseEvent/clientY), [`screenX`](/de/docs/Web/API/MouseEvent/screenX), [`screenY`](/de/docs/Web/API/MouseEvent/screenY) und verwandten Eigenschaften an, wie es auch andere Browser tun. Zuvor wurde eine feste Position gemeldet, die dem Zeiger nicht folgte. ([Firefox-Bug 505521](https://bugzil.la/505521)).
- Die Eigenschaft [`IntersectionObserver.delay`](/de/docs/Web/API/IntersectionObserver/delay) und die Option [`delay`](/de/docs/Web/API/IntersectionObserver/IntersectionObserver#delay) des Konstruktors [`IntersectionObserver()`](/de/docs/Web/API/IntersectionObserver/IntersectionObserver) werden jetzt unterstützt. Sie legen die Mindestzeit in Millisekunden zwischen Benachrichtigungen für ein bestimmtes Ziel fest. So können Sie begrenzen, wie häufig der Observer Änderungen meldet, beispielsweise während die Seite gescrollt wird. ([Firefox-Bug 2067944](https://bugzil.la/2067944)).
- Das Feature `texture-component-swizzle` von [WebGPU](/de/docs/Web/API/WebGPU_API) wird jetzt unterstützt (siehe [`GPUSupportedFeatures`](/de/docs/Web/API/GPUSupportedFeatures)). Wenn es auf einem Gerät aktiviert ist, kann die Option [`swizzle`](/de/docs/Web/API/GPUTexture/createView#swizzle) von [`GPUTexture.createView()`](/de/docs/Web/API/GPUTexture/createView) die Rot-, Grün-, Blau- und Alphakanäle einer Textur umordnen oder ersetzen, wenn ein Shader die Ansicht liest. ([Firefox-Bug 2005065](https://bugzil.la/2005065)).

<!-- #### DOM -->

#### Medien, WebRTC und Web Audio

- Die Eigenschaft [`performance`](/de/docs/Web/API/AudioWorkletGlobalScope/performance) von [`AudioWorkletGlobalScope`](/de/docs/Web/API/AudioWorkletGlobalScope) wird jetzt unterstützt. Sie gibt ein [`WorkletPerformance`](/de/docs/Web/API/WorkletPerformance)-Objekt zurück, dessen Methode [`now()`](/de/docs/Web/API/WorkletPerformance/now) dem Code eines Audio-Worklets einen hochauflösenden Zeitstempel liefert. Dieser liegt auf derselben Zeitachse wie [`performance.now()`](/de/docs/Web/API/Performance/now) im Fenster, das den Audio-Kontext erstellt hat. ([Firefox-Bug 2001624](https://bugzil.la/2001624)).

<!-- #### Removals -->

<!-- ### WebAssembly -->

<!-- #### Removals -->

<!-- ### WebDriver conformance (WebDriver BiDi, Marionette) -->

<!-- #### General -->

<!-- #### WebDriver BiDi -->

<!-- #### Marionette -->

## Änderungen für Add-on-Entwickler

<!-- ### Removals -->

<!-- ### Other -->

## Experimentelle Web-Features

Diese Features sind in Firefox 163 enthalten, aber standardmäßig deaktiviert.
Um sie auszuprobieren, suchen Sie auf der Seite `about:config` nach der entsprechenden Einstellung und setzen Sie sie auf `true`.
Weitere solcher Features finden Sie auf der Seite [Experimentelle Features](/de/docs/Mozilla/Firefox/Experimental_features).

- **AAC-Audio in Media Source Extensions** (Nightly): `media.mediasource.aac.enabled`

  [Media Source Extensions](/de/docs/Web/API/Media_Source_Extensions_API) unterstützen jetzt ADTS-AAC-Audio (den MIME-Typ `audio/aac`). Dadurch können unverarbeitete AAC-Streams an [`MediaSource.isTypeSupported()`](/de/docs/Web/API/MediaSource/isTypeSupported_static) und [`MediaSource.addSourceBuffer()`](/de/docs/Web/API/MediaSource/addSourceBuffer) übergeben und an einen [`SourceBuffer`](/de/docs/Web/API/SourceBuffer) angehängt werden, ohne sie zuvor als fragmentiertes MP4 neu verpacken zu müssen. [`MediaCapabilities.decodingInfo()`](/de/docs/Web/API/MediaCapabilities/decodingInfo) akzeptiert außerdem `audio/aac` für `media-source`-Konfigurationen.
  ([Firefox-Bug 1698881](https://bugzil.la/1698881)).

- **CSS-Eigenschaft `line-clamp`** (Nightly): `layout.css.line-clamp.enabled`

  Die Eigenschaft {{cssxref("line-clamp")}} ohne Präfix ist jetzt in Nightly standardmäßig aktiviert. Sie begrenzt den Inhalt eines Blocks auf eine bestimmte Anzahl von Zeilen, auf die Höhe seines Containers (`auto`) oder auf den kleineren der beiden Werte. An der Stelle, an der der Inhalt abgeschnitten wird, kann sie Auslassungspunkte, einen benutzerdefinierten `<string>` oder nichts (`no-ellipsis`) anzeigen. Die Unterstützung ist teilweise: Einige Layoutfälle funktionieren noch nicht, insbesondere die höhenbasierte Begrenzung mit `auto`. Die Eigenschaft `-webkit-line-clamp` mit Präfix ist jetzt ein Alias für `line-clamp`.
  ([Firefox-Bug 2092739](https://bugzil.la/2092739)).

- **Option `runScripts` für `setHTMLUnsafe()`** (Nightly): `dom.element.set-html-unsafe.run-scripts.enabled`

  Die Option `runScripts` von [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe) und [`ShadowRoot.setHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/setHTMLUnsafe) wird jetzt unterstützt. Wird sie auf `true` gesetzt, können {{htmlelement("script")}}-Elemente im eingefügten HTML ausgeführt werden. Standardmäßig werden die eingefügten Skriptelemente nicht ausgeführt.
  ([Firefox-Bug 2074433](https://bugzil.la/2074433)).
