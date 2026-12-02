---
title: Keyframe-Selektoren
slug: Web/CSS/Reference/Selectors/Keyframe_selectors
l10n:
  sourceCommit: 72aed6ccb177c3121f9895079173a7be7d8977f0
---

CSS-**Keyframe-Selektoren** kennzeichnen bestimmte Punkte auf einer Animationszeitleiste, an denen Keyframe-Stile angewendet werden sollen. Diese Selektoren werden ausschließlich innerhalb der At-Regel {{cssxref("@keyframes")}} verwendet.

## Syntax

```css
/* Keywords */
from {
}
to {
}

/* <percentage> values */
0% {
}
50% {
}
100% {
}

/* With <timeline-range-name> */
entry 20% {
}
exit 80% {
}

/* Selector lists */
0%,
50%,
100% {
}
from,
to {
}
```

### Werte

- `from`
  - : Kennzeichnet den Beginn der Animationssequenz. Entspricht `0%`.
- `to`
  - : Kennzeichnet das Ende der Animationssequenz. Entspricht `100%`.
- `<percentage>`
  - : Ein {{cssxref("percentage")}}-Wert zwischen `0%` und `100%` einschließlich, der den Fortschritt innerhalb der gesamten Animationssequenz angibt.
- `<timeline-range-name> <percentage>`
  - : Ein {{cssxref("timeline-range-name")}} vor einer `<percentage>`-Komponente kennzeichnet einen bestimmten Fortschrittspunkt innerhalb des benannten Zeitleistenbereichs.

## Beschreibung

Ein `<keyframe-selector>` kann das Schlüsselwort `to` oder `from`, ein Prozentwert zwischen `0%` und `100%` einschließlich oder eine durch Kommas getrennte Liste dieser Schlüsselwörter und/oder Prozentwerte sein. Steht vor dem Prozentwert ein {{cssxref("timeline-range-name")}}, definiert er einen Zeitleistenbereich, sofern die Animationszeitleiste eine View-Progress-Zeitleiste ist; andernfalls wird der Selektor ignoriert. Bei einer durch Kommas getrennten Liste von `<keyframe-selector>`-Werten gilt der nachfolgende Stilblock für alle angegebenen Fortschrittspunkte.

### Gültige Prozentwerte

Prozentwerte müssen das Prozentzeichen (`%`) enthalten. Werte ohne Einheit (wie `0` und `20`) sowie Werte außerhalb des Bereichs von `0%` bis `100%` (wie `-10%` oder `110%`) sind ungültig und führen dazu, dass der Keyframe-Block ignoriert wird.

### Kaskade, Reihenfolge, Vorrang und Wichtigkeit

Eigenschaftswerte, die durch Animations-`@keyframes` festgelegt werden, haben Vorrang vor allen normalen Stilen. Das bedeutet, dass ein animierter Wert unabhängig von der [Spezifität](/de/docs/Web/CSS/Guides/Cascade/Specificity) Werte überschreibt, die nicht mit {{cssxref("important", "!important")}} gekennzeichnet sind. Nur als wichtig gekennzeichnete Eigenschaftswerte und Werte, für die gerade eine Transition läuft, haben Vorrang vor animierten Eigenschaftswerten.

Alle Keyframe-Selektoren haben dieselbe Spezifität. Die Reihenfolge der Keyframe-Selektoren innerhalb der Selektorliste spielt keine Rolle. Die Reihenfolge im Quelltext ist nur dann relevant, wenn ein erneut verwendeter Keyframe-Selektor für eine bereits mit demselben Selektor deklarierte Eigenschaft einen anderen Wert festlegt.

Die Kennzeichnung `!important` ist innerhalb einer `@keyframes`-Definition nicht gültig.

### Fehlende Start- und Endselektoren

Wenn kein Keyframe für `0%` (oder `from`) beziehungsweise `100%` (oder `to`) angegeben ist, verwendet der Browser für diese Zustände die berechneten Stile des Elements. So kann die Animation nahtlos von den nicht animierten Eigenschaftswerten des Elements ausgehen oder zu ihnen zurückkehren. Anders ausgedrückt: Wird eine Eigenschaft in einem Keyframe in der Mitte der Zeitleiste angegeben, ohne dass sie in einem Start- oder End-Keyframe-Block festgelegt ist, wird sie von ihrem ursprünglichen Wert zu diesem Wert animiert.

Wenn ein Element beispielsweise eine `red`-Hintergrundfarbe hat und die folgende Animation angewendet wird:

```css
@keyframes changeToPurple {
  25%,
  75% {
    background-color: purple;
  }
}
```

Die Hintergrundfarbe ist zu Beginn der Animation `red`, geht nach einem Viertel der Animation in `purple` über, bleibt für die Hälfte der Animation `purple` und geht ab `75%` der [Animationszeitleiste](/de/docs/Web/CSS/Reference/Properties/animation-timeline) wieder in die ursprüngliche Hintergrundfarbe `red` über. Sehen Sie sich das Beispiel an, in dem [`to` und `from` fehlen](#omitting_to_and_from).

#### Fehlende Eigenschaftsdeklarationen

Wenn Sie eine `@keyframes`-Animation für mehrere Eigenschaften erstellen, müssen Sie nicht jede Eigenschaft in jedem Keyframe-Selektorblock deklarieren.

Im Beispiel zur [grundlegenden Verwendung](#grundlegende_verwendung) wird `opacity` in allen Keyframe-Selektorblöcken deklariert, für `transform` werden jedoch nur Start- und Endwerte festgelegt. In diesem Fall ist das Element bei `50%` der Animationszeitleiste vollständig deckend. Der Zeitpunkt, zu dem das Element um `25vw` nach rechts verschoben ist, hängt jedoch von der {{cssxref("animation-timing-function")}} ab: Bei `linear` liegt er bei `50%`, bei `ease-in` dagegen nicht (das in diesem Beispiel verwendet wird).

### Kaskadenreihenfolge

Wenn mehrere Keyframe-Blöcke denselben `<keyframe-selector>` verwenden, unterliegen sie der [Kaskade](/de/docs/Web/CSS/Guides/Cascade/Introduction). Wird dieselbe Eigenschaft in mehreren Blöcken mit demselben Selektor definiert, hat die letzte Deklaration innerhalb der Regel Vorrang. Definieren die Blöcke unterschiedliche Eigenschaften, werden sie zusammengeführt.

Die folgende Animation wiederholt unveränderte Werte in mehreren Selektorblöcken, obwohl dies nicht erforderlich ist:

```css
@keyframes uglyAnimation {
  0% {
    transform: translateX(0);
    opacity: 0;
    background-color: purple;
  }
  50% {
    transform: translateX(0);
    opacity: 1;
    background-color: purple;
  }
  75% {
    transform: translateX(0);
    opacity: 0;
    background-color: green;
  }
  100% {
    transform: translateX(50vw);
    opacity: 0;
    background-color: purple;
  }
}
```

Mithilfe der Kaskade können wir Werte in einem Selektorblock zusammenfassen und sie bei Bedarf überschreiben. Die folgende Animation entspricht der vorherigen, benötigt aber weniger CSS-Zeilen:

```css
@keyframes uglyAnimation {
  0%,
  50%,
  75%,
  100% {
    transform: translateX(0);
    opacity: 0;
    background-color: purple;
  }
  50% {
    opacity: 1;
  }
  75% {
    background-color: green;
  }
  100% {
    transform: translateX(50vw);
  }
}
```

Die Reihenfolge ist wichtig! Wir dürfen die Kaskade nicht außer Acht lassen. Wenn wir die obigen Blöcke falsch umsortieren, gehen die Übergänge verloren. Im folgenden Beispiel ist das Element während der gesamten Anwendungsdauer der Animation violett und vollständig deckend; außerdem werden alle Transformationen zurückgesetzt. Die Eigenschaftswerte werden angewendet und bleiben unverändert, weil die letzte Deklaration die Deklarationen aus den vorherigen Keyframe-Selektorblöcken überschreibt.

```css
@keyframes makeItPurpleOnly {
  0% {
    background-color: yellow;
  }
  50% {
    opacity: 0;
  }
  75% {
    background-color: green;
  }
  100% {
    transform: translateX(50vw);
  }
  0%,
  50%,
  75%,
  100% {
    transform: translateX(0);
    opacity: 1;
    background-color: purple;
  }
}
```

### Mit benannten Zeitleistenbereichen

Keyframe-Selektoren wurden ursprünglich im [Modul für CSS-Animationen](/de/docs/Web/CSS/Guides/Animations) definiert. Das Modul für [scrollgesteuerte CSS-Animationen](/de/docs/Web/CSS/Guides/Scroll-driven_animations) hat sie erweitert, sodass Informationen zu View-Progress-Zeitleistenbereichen direkt in die `@keyframes`-Animationsdefinition aufgenommen werden können. Ein {{cssxref("timeline-range-name")}} kann vor der `<percentage>`-Komponente des Selektors stehen, um Keyframes bestimmten Fortschrittspunkten innerhalb des benannten Zeitleistenbereichs zuzuordnen. `<timeline-range-name>` bezeichnet den ausgewählten vordefinierten benannten Zeitleistenbereich; der darauf folgende `<percentage>`-Wert gibt den prozentualen Fortschritt zwischen dessen Anfang und Ende an.

```css
@keyframes in-and-out {
  entry 0% {
    opacity: 0;
    transform: translateX(100%);
  }
  entry 100% {
    opacity: 1;
    transform: translateX(0);
  }
  exit 0% {
    opacity: 1;
    transform: translateX(0);
  }
  exit 100% {
    opacity: 0;
    transform: translateX(-100%);
  }
}
```

Wenn die Animationszeitleiste des Elements keinen entsprechenden benannten View-Zeitleistenbereich hat, werden alle Keyframes ignoriert, die Punkten in diesem benannten Zeitleistenbereich zugeordnet sind. Diese Zuordnungspunkte können außerhalb des aktiven Intervalls der Animation liegen. In diesem Fall werden automatische `from`- (`0%`) und `to`-Keyframes (`100%`) nur für Eigenschaften erzeugt, für die es keine Keyframes bei oder vor `0%` beziehungsweise bei oder nach `100%` gibt. Weitere Informationen finden Sie im [Leitfaden zu Namen von Zeitleistenbereichen](/de/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names).

## Beispiele

### Grundlegende Verwendung

Dieses Beispiel zeigt die Verwendung von Schlüsselwörtern und Prozentwerten anhand einer Keyframe-Animation, die beide Arten von Keyframe-Selektoren nutzt.

#### HTML

Wir fügen ein Element ein, das animiert werden soll.

```html
<div>I am animated</div>
```

#### CSS

Wir versehen unsere Box mit einigen grundlegenden Stilen:

```css
div {
  background-color: rebeccapurple;
  color: white;
  width: min-content;
  padding: 10px;
  font: 2rem sans-serif;
}
```

Wir erstellen eine {{cssxref("@keyframes")}}-Animation und wenden Stile auf die Schlüsselwörter `from` und `to` sowie auf einen dazwischenliegenden Prozentwert an. Wir animieren die Eigenschaften {{cssxref("opacity")}} und {{cssxref("transform")}}.

```css
@keyframes slide-and-fade {
  from {
    transform: translateX(0);
    opacity: 0;
  }
  50% {
    opacity: 1;
  }
  to {
    transform: translateX(50vw);
    opacity: 0;
  }
}
```

Mit der Kurzschreibweise {{cssxref("animation")}} wenden wir die Animation auf das Element an:

```css
div {
  animation: slide-and-fade 4s ease-in infinite;
}
```

#### Ergebnis

{{EmbedLiveSample("Basic usage","100%","200")}}

### Selektorlisten

Dieses Beispiel verwendet dasselbe HTML und dieselben grundlegenden Stile wie das vorherige. Es zeigt, wie sich Keyframes mit durch Kommas getrennten Selektoren gruppieren lassen, um dieselben Stile an mehreren Stellen einer Animation anzuwenden.

```html hidden
<div>I am animated</div>
```

#### CSS

Wir erstellen eine `pulse`-Animation, die die Größe unseres Elements verändert.

```css
div {
  animation: pulse 4s linear infinite;
}

@keyframes pulse {
  0%,
  75% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.2);
  }
  25%,
  100% {
    transform: scale(0.8);
  }
}
```

```css hidden
div {
  background-color: rebeccapurple;
  color: white;
  width: min-content;
  padding: 10px;
  font: 2rem sans-serif;
}
```

#### Ergebnis

{{EmbedLiveSample("selector_lists","100%","125")}}

Durch die Selektorliste mit mehreren durch Kommas getrennten Keyframe-Selektoren „pausiert“ die Animation zwischen dem `25%`- und dem `75%`-Keyframe.

### `to` und `from` weglassen

Dieses Beispiel zeigt, wie animierte Eigenschaften zwischen ihren ursprünglichen, nicht animierten Werten und den angegebenen Werten wechseln, wenn die Keyframe-Selektoren `to` oder `from` in einer `@keyframes`-Animationsdefinition fehlen.

#### HTML

Wir fügen einige Elemente ein. Alle werden animiert.

```html
<div>I am animated</div>
<div>I am animated</div>
<div>I am animated</div>
```

#### CSS

Wir versehen die Elemente mit grundlegenden Stilen und geben jedem einen anderen Wert für {{cssxref("outline-width")}} und {{cssxref("background-color")}}. Diese beiden Eigenschaften werden animiert.

```css
div {
  background-color: magenta;
  outline: 10px dashed black;
  color: white;
  width: min-content;
  padding: 10px;
  font: 2rem sans-serif;
  margin: 35px auto;

  animation: changes 5s linear infinite;
}
div:first-of-type {
  background-color: blue;
  outline-width: 0;
}
div:last-of-type {
  background-color: green;
  outline-width: 20px;
}
```

Wir erstellen eine Animation, die `background-color` und `outline-width` eines Elements bei den Keyframes `30%` und `40%` festlegt.

```css
@keyframes changes {
  30%,
  40% {
    background-color: black;
    outline-width: 15px;
  }
}
```

#### Ergebnis

{{EmbedLiveSample("Omitting to and from","100%","420")}}

Die Eigenschaften `background-color` und `outline-width` werden in den Keyframes `30%` und `40%` festgelegt. Dadurch werden die `background-color`-Werte der Elemente von `green`, `magenta` und `blue` zu `black` animiert, während ihre `outline-width`-Werte von `0px`, `10px` und `20px` zu `15px` animiert werden. Dieser Zustand bleibt für ein Zehntel der Animationsdauer bestehen – zwischen `30%` und `40%`. Nach `40%` werden diese Eigenschaften wieder zu ihren Ausgangswerten animiert.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("@keyframes")}}
- {{cssxref("animation")}}
- {{cssxref("animation-range")}}
- [Namen von Zeitleistenbereichen verstehen](/de/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names)
- [CSS-Animationen verwenden](/de/docs/Web/CSS/Guides/Animations/Using)
- Modul für [CSS-Animationen](/de/docs/Web/CSS/Guides/Animations)
- [Scrollgesteuerte CSS-Animationen](/de/docs/Web/CSS/Guides/Scroll-driven_animations)
