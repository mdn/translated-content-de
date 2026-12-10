---
title: Berechtigungselemente
slug: Web/HTML/Guides/Permission_elements
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

**Berechtigungselemente** (auch **Page-Embedded Permission Controls** oder **PEPC** genannt) stellen Steuerelemente bereit, mit denen Benutzer auf einheitliche und intuitive Weise mit Browserfunktionen interagieren können, für die eine Berechtigung erforderlich ist. Sie erzeugen Schaltflächen für die Interaktion mit diesen Funktionen, verwalten die erforderlichen Berechtigungen, gewährleisten durch Validierung und Einschränkungen die Bedienbarkeit und Barrierefreiheit und werden durch JavaScript-Schnittstellen ergänzt, die Zugriff auf ihre Daten bieten. Dieser Artikel erläutert die gemeinsamen Eigenschaften von Berechtigungselementen.

## Arten von Berechtigungselementen

- {{htmlelement("geolocation")}}
  - : Bietet einen Mechanismus für den Zugriff auf Geolokalisierungsdaten. Siehe auch die Schnittstelle [`HTMLGeolocationElement`](/de/docs/Web/API/HTMLGeolocationElement).
- {{htmlelement("install")}}
  - : Erstellt ein Steuerelement innerhalb der Seite, mit dem eine {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} installiert werden kann. Siehe auch die Schnittstelle [`HTMLInstallElement`](/de/docs/Web/API/HTMLInstallElement).

## Hintergrund

Einige Funktionen, die die Webplattform Websites zur Verfügung stellt, gelten als _leistungsfähige Funktionen_: Sie sind für bestimmte Anwendungsfälle wichtig, können aber potenziell von Websites missbraucht werden. Um dieses Risiko zu verringern, erlauben Browser Websites die Nutzung solcher Funktionen erst, nachdem der Benutzer der Website die entsprechende Berechtigung erteilt hat. Üblicherweise löst die Website als Reaktion auf eine Benutzeraktion, etwa einen Klick auf eine Schaltfläche, über JavaScript eine Berechtigungsanfrage aus. Daraufhin wird dem Benutzer ein vom Browser erzeugtes Dialogfeld mit Optionen wie „Akzeptieren“ und „Ablehnen“ angezeigt.

Das kann problematisch sein: Der Browser weiß lediglich, dass die Website als Reaktion auf eine Benutzeraktion um die Nutzung der Funktion gebeten hat. Er hat keinen verlässlichen Hinweis darauf, dass der Benutzer die Funktion tatsächlich verwenden wollte. Das führt zu einer verwirrenden Benutzererfahrung: Berechtigungsabfragen erscheinen ohne erkennbaren Kontext und können leicht übersehen werden. Lehnt ein Benutzer eine Berechtigung versehentlich ab, weil ihm nicht klar ist, worum er gebeten wird, lässt sich dieser Zustand oft nur schwer rückgängig machen.

Benutzeroberflächen zur Steuerung solcher Funktionen wurden bisher entweder von der Website implementiert und waren daher uneinheitlich, ohne garantierte Barrierefreiheit, oder sie waren Teil der integrierten Browseroberfläche, wodurch sie schwerer zu entdecken waren.

Berechtigungselemente lösen diese Probleme durch Schaltflächen innerhalb der Seite, deren Inhalt auf eine bestimmte leistungsfähige Funktion zugeschnitten ist. Benutzer können darauf klicken, um eine Anfrage zu starten. Da der Browser den Inhalt des Elements kontrolliert und seine Gestaltung einschränkt, ist der Klick ein klares Signal für die Absicht des Benutzers. Zudem kann das Element über verschiedene Websites hinweg einheitlich und barrierefrei sein. Durch die Aktivierung wird eine vom Browser bereitgestellte Bestätigungsoberfläche geöffnet. Weil der Browser weiß, dass der Benutzer das Steuerelement bewusst betätigt hat, kann er eine einfache Möglichkeit bieten, eine frühere Ablehnung rückgängig zu machen.

Berechtigungselemente verfügen außerdem über ein [Validierungssystem](#validierung_und_blockierung), das Benutzer zusammen mit den Gestaltungseinschränkungen vor Missbrauch wie [Clickjacking](/de/docs/Web/Security/Attacks/Clickjacking) schützt. Beispielsweise werden die Elemente ungültig und damit inaktiv, wenn sie von anderen Elementen verdeckt werden, außerhalb des Viewports liegen oder so gestaltet sind, dass sie schwer zu verstehen sind, etwa durch kontrastarmen Text.

## Sprache der Schaltfläche festlegen

Berechtigungselemente verwenden das globale Attribut [`lang`](/de/docs/Web/HTML/Reference/Global_attributes/lang), um die Sprache des darin angezeigten Textes auszuwählen. Sie können ein `lang`-Attribut daher direkt auf einem Berechtigungselement oder einem seiner Vorfahren setzen, um dem Browser die Sprache für die Beschriftung der Schaltfläche vorzugeben. Ist kein geeignetes `lang`-Attribut gesetzt, wird die bevorzugte Spracheinstellung des Browsers verwendet.

In einem auf Englisch eingestellten Browser wird beispielsweise ein `<geolocation>`-Element ohne verfügbares `lang`-Attribut mit einer Beschriftung wie „Use location“ dargestellt.

Wenn wir ihm ein `lang`-Attribut geben:

```html
<geolocation lang="de"></geolocation>
```

Die Beschriftung wird in eine Entsprechung in dieser Sprache geändert (beispielsweise „Standort verwenden“), sofern für diese Sprache ein Sprachpaket im Browser verfügbar ist.

## Fallback-Inhalt einfügen

Sie können zwischen dem öffnenden und dem schließenden Tag eines Berechtigungselements Fallback-Inhalt einfügen, der angezeigt wird, wenn das Element nicht unterstützt wird. Beispielsweise könnten Sie in einem `<geolocation>`-Element die Meldung „Nicht unterstützt“ oder ein reguläres {{htmlelement("button")}}-Element einfügen, das über die [Geolocation API](/de/docs/Web/API/Geolocation_API) Standortdaten abruft:

```html
<geolocation>
  <button id="fallback">Use location</button>
</geolocation>
```

Bei einem `<install>`-Element könnten Sie eine Nachricht einfügen, die auf Anleitungen verweist, wie sich Ihre Website in verschiedenen Browsern mithilfe der Funktionen der Browseroberfläche als App installieren lässt:

```html-nolint
<install>
  <p>
    Install this site as an app using your browser's install button
    (<a href="../install-instructions/">show me how</a>).
  </p>
</install>
```

## Validierung und Blockierung

Ein zentraler Gedanke bei der Gestaltung von Berechtigungselementen ist, dass ihre Aktivierung eine bewusste Entscheidung des Benutzers für die Verwendung der zugehörigen Funktion widerspiegeln soll. Zugleich soll verhindert werden, dass böswillige Akteure Benutzer beispielsweise durch [Clickjacking](/de/docs/Web/Security/Attacks/Clickjacking) zur Aktivierung verleiten. Deshalb erfasst der Browser für jedes dargestellte Element Gründe, die als **Blocker** bezeichnet werden.

- Hat ein Berechtigungselement keinen Blocker, ist es **gültig** und funktioniert wie erwartet.
- Hat ein Berechtigungselement einen Blocker, ist es **ungültig** und kann daher nicht verwendet werden.

Ob ein Berechtigungselement gültig oder ungültig ist, können Sie über die Eigenschaft `isValid` seines DOM-Objekts abfragen. Ist es ungültig, finden Sie den Blocker in der Eigenschaft `invalidReason` des DOM-Objekts; siehe [Gründe für Ungültigkeit](#gründe_für_ungültigkeit).

Das DOM-Objekt verfügt außerdem über ein `validationstatuschange`-Ereignis, das ausgelöst wird, wenn sich der Validierungsstatus des Berechtigungselements ändert. Diese Änderung zeigt sich in einem geänderten Wert der Eigenschaft `invalidReason` und, wenn das Element gültig oder ungültig geworden ist, auch in einem geänderten Wert der Eigenschaft `isValid`.

### Gründe für Ungültigkeit

In diesem Abschnitt werden die möglichen Gründe erläutert, aus denen ein Element ungültig sein kann. Jeder Grund hat eine „Blockerdauer“, die einer der folgenden Kategorien entspricht:

- **Dauerhaft**
  - : Das Element bleibt ungültig, bis der Entwickler den Code so ändert, dass der Blocker nicht mehr auftritt.
- **Vorübergehend**
  - : Das Element ist ungültig, solange die blockierende Bedingung besteht. Danach wird aus dem vorübergehenden Blocker ein ablaufender Blocker.
- **Ablaufend**
  - : Das Element ist für kurze Zeit ungültig und wird danach wieder gültig.

Die Gründe für Ungültigkeit sind:

| Grund                                   | Beschreibung                                                                                                                                                                                                                                                                                                                                                                                                             |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| illegal_subframe                        | Das Element ist in einem {{htmlelement("iframe")}}- oder {{htmlelement("fencedframe")}}-Element verschachtelt (dauerhaft, nur `<install>`).                                                                                                                                                                                                                                                                              |
| illegal_sandbox                         | Für das Dokument des Elements gelten Sandbox-Einschränkungen. Da `<install>`-Elemente nicht innerhalb von `<iframe>`-Elementen verwendet werden können, stammen diese wahrscheinlich von der `sandbox`-Direktive des {{httpheader("Content-Security-Policy")}}-Headers. Derzeit verhindert jede Sandbox-Einschränkung die Installation, unabhängig davon, welche Fähigkeit sie einschränkt (dauerhaft, nur `<install>`). |
| intersection_changed                    | Das Element wird verschoben (ablaufend).                                                                                                                                                                                                                                                                                                                                                                                 |
| intersection_occluded_or_distorted      | Das Element wird vollständig innerhalb des Viewports dargestellt, ist aber auf irgendeine Weise verdeckt, beispielsweise durch davor dargestellten Inhalt (vorübergehend).                                                                                                                                                                                                                                               |
| intersection_out_of_viewport_or_clipped | Das Element wird außerhalb oder nur teilweise innerhalb des Viewports dargestellt (vorübergehend).                                                                                                                                                                                                                                                                                                                       |
| recently_attached                       | Das Element wurde erst vor Kurzem in das DOM eingefügt (ablaufend).                                                                                                                                                                                                                                                                                                                                                      |
| style_invalid                           | Auf das Element werden bestimmte eingeschränkte Styles angewendet (siehe [Gestaltungseinschränkungen](#gestaltungseinschränkungen)) (vorübergehend).                                                                                                                                                                                                                                                                     |
| unsuccessful_registration               | Es wurden zu viele Elemente in dasselbe Dokument eingefügt. Die zulässige Anzahl hängt vom Element und von der Implementierung ab. In Chromium sind es beispielsweise 24 für `<install>`-Elemente und 3 für `<geolocation>`-Elemente (vorübergehend).                                                                                                                                                                    |

## Gestaltungseinschränkungen

Für Berechtigungselemente gelten mehrere Einschränkungen hinsichtlich der CSS-Styles, die auf sie angewendet werden können. Diese lassen sich in folgende Kategorien einteilen:

- [**Styles, die das Element ungültig machen**](#styles,_die_das_element_ungültig_machen)
  - : Wenn diese Einschränkungen nicht eingehalten werden, wird das Element mit dem Grund `style_invalid` ungültig gemacht, um grundlegende Barrierefreiheit sicherzustellen.
- [**Styles, die auf einen bestimmten Wert oder Bereich begrenzt sind**](#styles,_die_auf_einen_bestimmten_wert_oder_bereich_begrenzt_sind)
  - : Diese Einschränkungen werden für bestimmte Eigenschaften automatisch angewendet, um die Barrierefreiheit zu unterstützen und ein bestimmtes Erscheinungsbild und Verhalten sicherzustellen.
- [**Styles, die frei angewendet werden können**](#styles,_die_frei_angewendet_werden_können)
  - : Für die in diesem Abschnitt aufgeführten Eigenschaften gelten keine Einschränkungen.
- **Styles, die ignoriert werden**
  - : Alle Eigenschaften, die in den folgenden Unterabschnitten nicht aufgeführt sind oder nicht logisch einer dort aufgeführten physischen Eigenschaft entsprechen, werden ignoriert, wenn sie für Berechtigungselemente gesetzt werden.

### Styles, die das Element ungültig machen

Eine dargestellte Schaltfläche eines Berechtigungselements wird aus Gründen der Barrierefreiheit ungültig, wenn die folgenden Einschränkungen nicht eingehalten werden:

- Das [Farbkontrastverhältnis](/de/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable/Color_contrast) zwischen {{cssxref("color")}} und {{cssxref("background-color")}} muss mindestens 3:1 betragen.
- Wenn {{cssxref("font-size")}} als [relatives Größen-Schlüsselwort](/de/docs/Web/CSS/Reference/Properties/font-size#larger) angegeben wird, muss daraus ein Wert zwischen `small` und `xx-large` resultieren. Andernfalls muss sein berechneter Wert mindestens so groß wie der berechnete Wert für `small` und höchstens so groß wie der berechnete Wert für `xx-large` sein.

### Styles, die auf einen bestimmten Wert oder Bereich begrenzt sind

Für Berechtigungselemente gelten die folgenden Beschränkungen für CSS-Eigenschaftswerte. Wird versucht, eine dieser Eigenschaften auf einen Wert außerhalb der aufgeführten Grenzen zu setzen, wird der Wert angepasst: Bei einem fest vorgegebenen Wert wird dieser verwendet, bei einem Wertebereich die nächstgelegene berechnete Unter- oder Obergrenze.

| Eigenschaft                   | Einschränkung                                               |
| ----------------------------- | ----------------------------------------------------------- |
| {{cssxref("appearance")}}     | `auto !important`                                           |
| {{cssxref("border-width")}}   | `1em` oder weniger.                                         |
| {{cssxref("box-sizing")}}     | `content-box !important`                                    |
| {{cssxref("cursor")}}         | `not-allowed` wird wie `pointer` behandelt.                 |
| {{cssxref("display")}}        | `none` wird wie `inline-block` behandelt.                   |
| {{cssxref("font-style")}}     | `italic` wird wie `normal` behandelt.                       |
| {{cssxref("font-weight")}}    | `200` oder mehr.                                            |
| {{cssxref("letter-spacing")}} | Zwischen `-0.05em` und `0.2em`, einschließlich der Grenzen. |
| {{cssxref("line-height")}}    | `normal !important`                                         |
| {{cssxref("max-height")}}     | `3em` oder weniger.                                         |
| {{cssxref("min-height")}}     | `1em` oder mehr.                                            |
| {{cssxref("min-width")}}      | Der berechnete Wert von `fit-content` oder weniger.         |
| {{cssxref("opacity")}}        | `1.0`                                                       |
| {{cssxref("outline-offset")}} | `0` oder mehr.                                              |
| {{cssxref("text-emphasis")}}  | `initial !important`                                        |
| {{cssxref("text-shadow")}}    | `initial !important`                                        |
| {{cssxref("user-select")}}    | `none !important`                                           |
| {{cssxref("vertical-align")}} | `middle !important`                                         |
| {{cssxref("white-space")}}    | `nowrap !important`                                         |
| {{cssxref("word-spacing")}}   | Zwischen `0` und `0.5em`, einschließlich der Grenzen.       |

#### Komplexe Einschränkungen

Für Berechtigungselemente gelten außerdem die folgenden komplexen Wertebeschränkungen:

- **Padding in Blockrichtung**
  - : Wenn {{cssxref("block-size")}} auf `auto` gesetzt ist, sind {{cssxref("padding-block-start")}} und {{cssxref("padding-block-end")}} (sowie die entsprechenden physischen Eigenschaften für den aktuellen [Schreibmodus](/de/docs/Web/CSS/Reference/Properties/writing-mode)) auf maximal `1em` begrenzt und müssen gleich groß sein.
- **Padding in Inline-Richtung**
  - : Wenn {{cssxref("inline-size")}} auf `auto` gesetzt ist, sind {{cssxref("padding-inline-start")}} und {{cssxref("padding-inline-end")}} (sowie die entsprechenden physischen Eigenschaften für den aktuellen [Schreibmodus](/de/docs/Web/CSS/Reference/Properties/writing-mode)) auf maximal `5em` begrenzt und müssen gleich groß sein.
- **Beschränkung der maximalen Breite**
  - : Wenn das Element nicht eine `border-width` von mindestens `1`, ein Farbkontrastverhältnis zwischen `color` und `background-color` von mindestens 3:1 sowie einen Alphakanalwert von `1` aufweist, wird seine `max-width` auf höchstens das Dreifache seiner Inhaltsbreite begrenzt.

### Styles, die frei angewendet werden können

Die folgenden CSS-Eigenschaften können wie gewohnt verwendet werden:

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

Berechtigungselemente haben einen zugänglichen Namen in der [für sie festgelegten Sprache](#sprache_der_schaltfläche_festlegen). Außerdem haben sie eine [`role`](/de/docs/Web/Accessibility/ARIA/Reference/Roles) mit dem Wert [`button`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/button_role), damit Screenreader sie als Schaltflächen erkennen.

Darüber hinaus haben Berechtigungselemente standardmäßig einen [`tabindex`](/de/docs/Web/HTML/Reference/Global_attributes/tabindex)-Wert von `0`. Hinsichtlich des Tastaturfokus verhalten sie sich daher wie echte `<button>`-Elemente.

Schließlich führen bestimmte CSS-Gestaltungseinschränkungen dazu, dass Berechtigungselemente ungültig werden, wenn sie nicht eingehalten werden. So werden grundlegende Anforderungen an die Barrierefreiheit durchgesetzt. Siehe [Styles, die das Element ungültig machen](#styles,_die_das_element_ungültig_machen).
