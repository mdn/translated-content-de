---
title: Berechtigungselemente
slug: Web/HTML/Guides/Permission_elements
l10n:
  sourceCommit: 5dc5c4318de74fc4b62261d87ce29fbde7a64fda
---

**Berechtigungselemente** (auch **Page-Embedded Permission Controls** oder **PEPC** genannt) stellen Nutzern Steuerelemente bereit, mit denen sie auf einheitliche und intuitive Weise mit Browserfunktionen interagieren können, für die eine Berechtigung erforderlich ist. Sie erzeugen Schaltflächen für diese Funktionen, übernehmen die erforderlichen Berechtigungsabläufe und gewährleisten durch Validierung und Einschränkungen die Bedienbarkeit und Barrierefreiheit. Außerdem stehen JavaScript-Schnittstellen für den Zugriff auf ihre Daten zur Verfügung. Dieser Artikel erläutert die gemeinsamen Merkmale von Berechtigungselementen.

## Arten von Berechtigungselementen

- {{htmlelement("geolocation")}}
  - : Stellt einen Mechanismus für den Zugriff auf Geolokalisierungsdaten bereit. Siehe auch die Schnittstelle [`HTMLGeolocationElement`](/de/docs/Web/API/HTMLGeolocationElement).
- {{htmlelement("install")}}
  - : Erstellt ein Steuerelement innerhalb der Seite, mit dem eine {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} installiert werden kann. Siehe auch die Schnittstelle [`HTMLInstallElement`](/de/docs/Web/API/HTMLInstallElement).

## Hintergrund

Einige Funktionen, die die Webplattform Websites zur Verfügung stellt, gelten als _leistungsfähige Funktionen_: Sie sind für bestimmte Anwendungsfälle wichtig, können von Websites aber auch missbraucht werden. Um dieses Risiko zu verringern, erlauben Browser Websites die Nutzung solcher Funktionen erst, nachdem der Nutzer der Website die entsprechende Berechtigung erteilt hat. Üblicherweise löst die Website als Reaktion auf eine Nutzeraktion, etwa einen Klick auf eine Schaltfläche, per JavaScript eine Berechtigungsanfrage aus. Daraufhin sieht der Nutzer ein vom Browser erzeugtes Dialogfeld mit Optionen wie „Akzeptieren“ und „Ablehnen“.

Das kann problematisch sein, denn der Browser weiß lediglich, dass die Website als Reaktion auf eine Nutzeraktion um die Nutzung der Funktion gebeten hat. Er kann nicht zuverlässig erkennen, ob der Nutzer die Funktion tatsächlich verwenden wollte. Dadurch entstehen verwirrende Nutzererfahrungen: Berechtigungsanfragen erscheinen ohne erkennbaren Zusammenhang, werden leicht übersehen und können zu Situationen führen, aus denen sich nur schwer wieder herausfinden lässt, wenn ein Nutzer die Berechtigung versehentlich abgelehnt hat, weil ihm nicht klar war, worum er gebeten wurde.

Benutzeroberflächen zur Steuerung solcher Funktionen wurden entweder von der Website implementiert und waren damit uneinheitlich und nicht zwingend barrierefrei, oder sie waren Teil der integrierten Browseroberfläche und daher schwer zu finden.

Berechtigungselemente lösen diese Probleme, indem sie Schaltflächen innerhalb der Seite bereitstellen, deren Inhalt auf eine bestimmte leistungsfähige Funktion zugeschnitten ist. Nutzer können darauf klicken, um eine Anfrage zu starten. Da der Browser den Inhalt des Elements kontrolliert und dessen Gestaltung einschränkt, ist der Klick ein eindeutiges Signal für die Absicht des Nutzers. Zugleich kann das Element über verschiedene Websites hinweg einheitlich und barrierefrei sein. Beim Aktivieren erscheint eine vom Browser bereitgestellte Bestätigungsoberfläche. Weil der Browser weiß, dass der Nutzer das Steuerelement bewusst verwendet hat, kann er auch eine unkomplizierte Möglichkeit anbieten, eine zuvor abgelehnte Berechtigung erneut zu erteilen.

Berechtigungselemente verfügen außerdem über ein [Validierungssystem](#validierung_und_blockierung), das Nutzer zusammen mit den Gestaltungseinschränkungen vor Missbrauch wie [Clickjacking](/de/docs/Web/Security/Attacks/Clickjacking) schützt. Beispielsweise werden die Elemente ungültig und damit inaktiv, wenn sie von anderen Elementen verdeckt werden, außerhalb des Viewports liegen oder so gestaltet sind, dass sie schwer zu verstehen sind, etwa durch Text mit geringem Kontrast.

## Sprache der Schaltfläche festlegen

Berechtigungselemente verwenden das globale Attribut [`lang`](/de/docs/Web/HTML/Reference/Global_attributes/lang), um die Sprache des darin angezeigten Textes auszuwählen. Sie können ein `lang`-Attribut daher direkt auf einem Berechtigungselement oder auf einem seiner Vorfahren festlegen, um dem Browser die Sprache für die Beschriftung der Schaltfläche vorzugeben. Ist kein geeignetes `lang`-Attribut festgelegt, wird die bevorzugte Sprache des Browsers verwendet.

In einem auf Englisch eingestellten Browser wird ein `<geolocation>`-Element ohne verfügbares `lang`-Attribut beispielsweise mit einer Beschriftung wie „Use location“ dargestellt.

Wenn wir dem Element ein `lang`-Attribut geben:

```html
<geolocation lang="de"></geolocation>
```

Die Beschriftung ändert sich in eine Entsprechung in dieser Sprache, beispielsweise „Standort verwenden“, sofern für die Sprache ein Sprachpaket im Browser verfügbar ist.

## Fallback-Inhalte einfügen

Sie können zwischen dem öffnenden und dem schließenden Tag eines Berechtigungselements Fallback-Inhalte einfügen, die angezeigt werden, wenn das Element nicht unterstützt wird. Beispielsweise könnten Sie in ein `<geolocation>`-Element eine Meldung wie „Nicht unterstützt“ oder ein reguläres {{htmlelement("button")}}-Element aufnehmen, das mithilfe der [Geolocation API](/de/docs/Web/API/Geolocation_API) Standortdaten abruft:

```html
<geolocation>
  <button id="fallback">Use location</button>
</geolocation>
```

Bei einem `<install>`-Element könnten Sie eine Meldung einfügen, die auf Anleitungen zur Installation Ihrer Website als App über die Funktionen der Browseroberfläche verschiedener Browser verweist:

```html-nolint
<install>
  <p>
    Install this site as an app using your browser's install button
    (<a href="../install-instructions/">show me how</a>).
  </p>
</install>
```

## Validierung und Blockierung

Ein Grundgedanke bei der Gestaltung von Berechtigungselementen ist, dass ihre Verwendung eine bewusste Entscheidung des Nutzers für die zugehörige Funktion widerspiegeln soll. Gleichzeitig sollen böswillige Akteure daran gehindert werden, Nutzer zur Aktivierung eines solchen Elements zu verleiten, beispielsweise durch [Clickjacking](/de/docs/Web/Security/Attacks/Clickjacking). Deshalb erfasst der Browser für jedes dargestellte Element sogenannte **Blockierungsgründe**.

- Liegt für ein Berechtigungselement kein Blockierungsgrund vor, ist es **gültig** und funktioniert wie vorgesehen.
- Liegt ein Blockierungsgrund vor, ist das Berechtigungselement **ungültig** und kann daher nicht verwendet werden.

Ob ein Berechtigungselement gültig oder ungültig ist, können Sie anhand der Eigenschaft `isValid` seines DOM-Objekts abfragen. Ist es ungültig, finden Sie den Blockierungsgrund in der Eigenschaft `invalidReason` des DOM-Objekts; siehe [Gründe für Ungültigkeit](#gründe_für_ungültigkeit).

Das DOM-Objekt verfügt außerdem über ein `validationstatuschange`-Ereignis, das ausgelöst wird, sobald sich der Validierungsstatus des Berechtigungselements ändert. Die Änderung zeigt sich in der Eigenschaft `invalidReason` und, wenn das Element gültig oder ungültig geworden ist, auch in der Eigenschaft `isValid`.

### Gründe für Ungültigkeit

Dieser Abschnitt beschreibt die möglichen Gründe, aus denen ein Element ungültig sein kann. Jeder Grund hat eine „Blockierungsdauer“, die einer der folgenden Kategorien entspricht:

- **Dauerhaft**
  - : Das Element bleibt ungültig, bis der Entwickler den Code so ändert, dass der Blockierungsgrund nicht mehr auftritt.
- **Vorübergehend**
  - : Das Element bleibt ungültig, solange die blockierende Bedingung besteht. Danach wird aus der vorübergehenden Blockierung eine auslaufende Blockierung.
- **Auslaufend**
  - : Das Element ist für kurze Zeit ungültig und wird anschließend wieder gültig.

Die Gründe für Ungültigkeit sind:

| Grund                                   | Beschreibung                                                                                                                                                                                                                                                                                                                                                                                                                  |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| illegal_subframe                        | Das Element befindet sich innerhalb eines {{htmlelement("iframe")}}- oder {{htmlelement("fencedframe")}}-Elements (dauerhaft, nur `<install>`).                                                                                                                                                                                                                                                                               |
| illegal_sandbox                         | Für das Dokument des Elements gelten aktive Sandbox-Einschränkungen. Da `<install>`-Elemente nicht innerhalb von `<iframe>`-Elementen verwendet werden können, stammen diese höchstwahrscheinlich von der `sandbox`-Direktive des {{httpheader("Content-Security-Policy")}}. Derzeit verhindert jede Sandbox-Einschränkung die Installation, unabhängig davon, welche Fähigkeit sie einschränkt (dauerhaft, nur `<install>`). |
| intersection_changed                    | Das Element wird verschoben (auslaufend).                                                                                                                                                                                                                                                                                                                                                                                     |
| intersection_occluded_or_distorted      | Das Element wird vollständig innerhalb des Viewports dargestellt, ist aber auf irgendeine Weise verdeckt, beispielsweise durch andere Inhalte, hinter denen es dargestellt wird (vorübergehend).                                                                                                                                                                                                                              |
| intersection_out_of_viewport_or_clipped | Das Element wird außerhalb oder nur teilweise innerhalb des Viewports dargestellt (vorübergehend).                                                                                                                                                                                                                                                                                                                            |
| recently_attached                       | Das Element wurde erst vor Kurzem dem DOM hinzugefügt (auslaufend).                                                                                                                                                                                                                                                                                                                                                           |
| style_invalid                           | Auf das Element wurden eingeschränkte Styles angewendet (siehe [Gestaltungseinschränkungen](#gestaltungseinschränkungen)) (vorübergehend).                                                                                                                                                                                                                                                                                    |
| unsuccessful_registration               | Es wurden zu viele Elemente in dasselbe Dokument eingefügt. Die zulässige Anzahl hängt vom Element und von der Implementierung ab. In Chromium beträgt sie beispielsweise 24 für `<install>`-Elemente und 3 für `<geolocation>`-Elemente (vorübergehend).                                                                                                                                                                     |

## Gestaltungseinschränkungen

Für die CSS-Styles, die auf Berechtigungselemente angewendet werden können, gelten mehrere Einschränkungen. Sie fallen in die folgenden Kategorien:

- [**Styles, die das Element ungültig machen**](#styles,_die_das_element_ungültig_machen)
  - : Werden diese Vorgaben nicht eingehalten, wird das Element mit dem Grund `style_invalid` ungültig, um grundlegende Barrierefreiheit sicherzustellen.
- [**Styles, die auf einen bestimmten Wert oder Bereich beschränkt sind**](#styles,_die_auf_einen_bestimmten_wert_oder_bereich_beschränkt_sind)
  - : Diese Einschränkungen werden bei bestimmten Eigenschaften automatisch angewendet, um die Barrierefreiheit zu unterstützen und ein bestimmtes Erscheinungsbild und Bedienverhalten sicherzustellen.
- [**Styles, die frei angewendet werden können**](#styles,_die_frei_angewendet_werden_können)
  - : Für die in diesem Abschnitt aufgeführten Eigenschaften gelten keine Einschränkungen.
- **Styles, die ignoriert werden**
  - : Eigenschaften, die in den folgenden Unterabschnitten nicht aufgeführt sind und auch keiner dort aufgeführten physischen Eigenschaft logisch entsprechen, werden bei Berechtigungselementen ignoriert.

### Styles, die das Element ungültig machen

Eine dargestellte Schaltfläche eines Berechtigungselements wird aus Gründen der Barrierefreiheit ungültig, wenn die folgenden Vorgaben nicht eingehalten werden:

- Das Verhältnis des [Farbkontrasts](/de/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable/Color_contrast) zwischen {{cssxref("color")}} und {{cssxref("background-color")}} muss mindestens 3:1 betragen.
- Wenn {{cssxref("font-size")}} als [relatives Größen-Schlüsselwort](/de/docs/Web/CSS/Reference/Properties/font-size#larger) angegeben wird, muss daraus ein Wert zwischen `small` und `xx-large` resultieren. Andernfalls muss der berechnete Wert mindestens so groß sein wie der berechnete Wert für `small` und höchstens so groß wie der berechnete Wert für `xx-large`.

### Styles, die auf einen bestimmten Wert oder Bereich beschränkt sind

Für Berechtigungselemente gelten die folgenden Einschränkungen der CSS-Eigenschaftswerte. Wird versucht, eine dieser Eigenschaften auf einen Wert außerhalb der aufgeführten Vorgaben zu setzen, wird er auf den vorgegebenen Wert angepasst (bei einem festen Wert) beziehungsweise auf die nächstgelegene berechnete Unter- oder Obergrenze (bei einem Wertebereich).

| Eigenschaft                   | Einschränkung                                                  |
| ----------------------------- | -------------------------------------------------------------- |
| {{cssxref("appearance")}}     | `auto !important`                                              |
| {{cssxref("border-width")}}   | `1em` oder weniger.                                            |
| {{cssxref("box-sizing")}}     | `content-box !important`                                       |
| {{cssxref("cursor")}}         | `not-allowed` wird wie `pointer` behandelt.                    |
| {{cssxref("display")}}        | `none` wird wie `inline-block` behandelt.                      |
| {{cssxref("font-style")}}     | `italic` wird wie `normal` behandelt.                          |
| {{cssxref("font-weight")}}    | `200` oder höher.                                              |
| {{cssxref("letter-spacing")}} | Zwischen `-0.05em` und `0.2em`, einschließlich der Grenzwerte. |
| {{cssxref("line-height")}}    | `normal !important`                                            |
| {{cssxref("max-height")}}     | `3em` oder weniger.                                            |
| {{cssxref("min-height")}}     | `1em` oder mehr.                                               |
| {{cssxref("min-width")}}      | Der berechnete Wert von `fit-content` oder weniger.            |
| {{cssxref("opacity")}}        | `1.0`                                                          |
| {{cssxref("outline-offset")}} | `0` oder mehr.                                                 |
| {{cssxref("text-emphasis")}}  | `initial !important`                                           |
| {{cssxref("text-shadow")}}    | `initial !important`                                           |
| {{cssxref("user-select")}}    | `none !important`                                              |
| {{cssxref("vertical-align")}} | `middle !important`                                            |
| {{cssxref("white-space")}}    | `nowrap !important`                                            |
| {{cssxref("word-spacing")}}   | Zwischen `0` und `0.5em`, einschließlich der Grenzwerte.       |

#### Komplexe Einschränkungen

Für Berechtigungselemente gelten außerdem die folgenden komplexen Einschränkungen:

- **Innenabstand in Blockrichtung**
  - : Wenn {{cssxref("block-size")}} auf `auto` gesetzt ist, dürfen {{cssxref("padding-block-start")}} und {{cssxref("padding-block-end")}} (sowie die entsprechenden physischen Eigenschaften für den aktuellen [Schreibmodus](/de/docs/Web/CSS/Reference/Properties/writing-mode)) höchstens `1em` betragen und müssen gleich groß sein.
- **Innenabstand in Inline-Richtung**
  - : Wenn {{cssxref("inline-size")}} auf `auto` gesetzt ist, dürfen {{cssxref("padding-inline-start")}} und {{cssxref("padding-inline-end")}} (sowie die entsprechenden physischen Eigenschaften für den aktuellen [Schreibmodus](/de/docs/Web/CSS/Reference/Properties/writing-mode)) höchstens `5em` betragen und müssen gleich groß sein.
- **Einschränkung der maximalen Breite**
  - : Wenn das Element nicht zugleich einen `border-width`-Wert von mindestens `1`, ein Farbkontrastverhältnis zwischen `color` und `background-color` von mindestens 3:1 sowie einen Alphakanalwert von `1` aufweist, wird sein `max-width` auf höchstens das Dreifache seiner Inhaltsbreite begrenzt.

### Styles, die frei angewendet werden können

Die folgenden CSS-Eigenschaften können normal verwendet werden:

- {{cssxref("font-kerning")}}
- {{cssxref("font-optical-sizing")}}
- {{cssxref("font-stretch")}}
- {{cssxref("font-synthesis-weight")}}
- {{cssxref("font-synthesis-style")}}
- {{cssxref("font-synthesis-small-caps")}}
- {{cssxref("font-feature-settings")}}
- {{cssxref("forced-color-adjust")}}
- {{cssxref("text-rendering")}}
- {{cssxref("align-self")}}
- {{cssxref("anchor-name")}}
- {{cssxref("aspect-ratio")}}
- {{cssxref("border")}}, {{cssxref("border-top")}}, {{cssxref("border-right")}}, {{cssxref("border-bottom")}} und {{cssxref("border-left")}}
- {{cssxref("clear")}}
- {{cssxref("color-scheme")}}
- {{cssxref("contain-intrinsic-width")}}
- {{cssxref("contain-intrinsic-height")}}
- {{cssxref("container-name")}}
- {{cssxref("container-type")}}
- {{cssxref("counter-reset")}}, {{cssxref("counter-increment")}} und {{cssxref("counter-set")}}
- {{cssxref("flex")}}, {{cssxref("flex-grow")}}, {{cssxref("flex-shrink")}} und {{cssxref("flex-basis")}}
- {{cssxref("float")}}
- {{cssxref("height")}}
- {{cssxref("isolation")}}
- {{cssxref("justify-self")}}
- {{cssxref("left")}}
- {{cssxref("order")}}
- {{cssxref("orphans")}}
- {{cssxref("outline")}}, {{cssxref("outline-color")}} und {{cssxref("outline-style")}}
- {{cssxref("overflow-anchor")}}
- {{cssxref("overscroll-behavior")}}, {{cssxref("overscroll-behavior-inline")}}, {{cssxref("overscroll-behavior-block")}}, {{cssxref("overscroll-behavior-x")}} und {{cssxref("overscroll-behavior-y")}}
- {{cssxref("page")}}
- {{cssxref("position")}}
- {{cssxref("position-anchor")}}
- {{cssxref("right")}}
- {{cssxref("scroll-margin")}}, {{cssxref("scroll-margin-top")}}, {{cssxref("scroll-margin-right")}}, {{cssxref("scroll-margin-bottom")}} und {{cssxref("scroll-margin-left")}}
- {{cssxref("scroll-padding")}}, {{cssxref("scroll-padding-top")}}, {{cssxref("scroll-padding-right")}}, {{cssxref("scroll-padding-bottom")}}, {{cssxref("scroll-padding-left")}}, {{cssxref("scroll-padding-inline-start")}}, {{cssxref("scroll-padding-block-start")}}, {{cssxref("scroll-padding-block-start")}}, {{cssxref("scroll-padding-inline-end")}} und {{cssxref("scroll-padding-block-end")}}
- {{cssxref("text-spacing-trim")}}
- {{cssxref("text-transform")}}
- {{cssxref("top")}}
- {{cssxref("visibility")}}
- {{cssxref("x")}}
- {{cssxref("y")}}
- {{cssxref("ruby-position")}}
- {{cssxref("user-select")}}
- {{cssxref("width")}}
- {{cssxref("will-change")}}
- {{cssxref("z-index")}}

## Barrierefreiheit

Berechtigungselemente haben einen zugänglichen Namen in der [für sie festgelegten Sprache](#sprache_der_schaltfläche_festlegen). Sie besitzen außerdem die [`role`](/de/docs/Web/Accessibility/ARIA/Reference/Roles) [`button`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/button_role), damit Screenreader sie als Schaltflächen erkennen.

Darüber hinaus haben Berechtigungselemente standardmäßig einen [`tabindex`](/de/docs/Web/HTML/Reference/Global_attributes/tabindex)-Wert von `0`. In Bezug auf den Tastaturfokus verhalten sie sich daher wie reguläre `<button>`-Elemente.

Schließlich machen bestimmte Einschränkungen der CSS-Gestaltung Berechtigungselemente ungültig, wenn sie nicht eingehalten werden. Dadurch werden grundlegende Anforderungen an die Barrierefreiheit durchgesetzt. Siehe [Styles, die das Element ungültig machen](#styles,_die_das_element_ungültig_machen).
