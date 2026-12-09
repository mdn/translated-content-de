---
title: "`row-rule-inset` CSS property"
short-title: row-rule-inset
slug: Web/CSS/Reference/Properties/row-rule-inset
l10n:
  sourceCommit: aff0d69102197844c3ea2ce6c40b379aa89c76d9
---

{{SeeCompatTable}}

Die [CSS](/de/docs/Web/CSS)-[Kurzschreibweise](/de/docs/Web/CSS/Guides/Cascade/Shorthand_properties) **`row-rule-inset`** kann verwendet werden, um die Endpunkte aller Abschluss- und Verbindungsliniensegmente zwischen Zeilen um denselben oder um unterschiedliche Werte zu versetzen.

{{InteractiveExample("CSS Demo: row-rule-inset")}}

```css interactive-example-choice
row-rule-inset: -10px / 10px;
```

```css interactive-example-choice
row-rule-inset: 2px 5px / -2px -5px;
```

```css interactive-example-choice
row-rule-inset: 0.5em;
```

```css interactive-example-choice
row-rule-inset: 0.25em / 25%;
```

```css interactive-example-choice
row-rule-inset: 0.1em / overlap-join;
```

```html interactive-example
<section id="default-example">
  <div id="example-element">
    <i>A</i>
    <i>B</i>
    <i>C</i>
    <i>D</i>
    <i>E</i>
    <i>F</i>
    <i>G</i>
    <i>H</i>
    <i>I</i>
    <i>J</i>
    <i>K</i>
    <i>L</i>
    <i>M</i>
    <i>N</i>
    <i>O</i>
    <i>P</i>
    <i>Q</i>

    <i id="x">X</i>
    <i id="y">Y</i>
    <i id="z">Z</i>
  </div>
</section>
```

```css interactive-example
#example-element {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  rule: solid thick rebeccapurple;
  row-rule-color: magenta;
  gap: 1em;
  rule-overlap: row-over-column;
  rule-visibility-items: between;
  border: 1px solid rebeccapurple;
  rule-break: intersection;
  overflow: visible;
  margin: 1em;
}
#example-element i {
  padding: 8px;
  border: 1px dashed;
}
#x {
  grid-column: 3 / 4;
  grid-row: 4 / 5;
}
#y {
  grid-column: 4 / 5;
  grid-row: 4 / 5;
}
#z {
  grid-column: 5 / 6;
  grid-row: 4 / 5;
}
```

## Zugehörige Eigenschaften

Diese Eigenschaft ist eine Kurzschreibweise für die folgenden CSS-Eigenschaften:

- {{cssxref("row-rule-inset-cap-end")}}
- {{cssxref("row-rule-inset-cap-start")}}
- {{cssxref("row-rule-inset-junction-end")}}
- {{cssxref("row-rule-inset-junction-start")}}

## Syntax

```css
/* One value */
row-rule-inset: overlap-join;
row-rule-inset: 0;
row-rule-inset: 1em;
row-rule-inset: -5px;
row-rule-inset: -25%;

/* Start and end values */
row-rule-inset: overlap-join 1em;
row-rule-inset: -5px -25%;

/* Cap and junction values */
row-rule-inset: 0 / 1em;
row-rule-inset: -5px / -25%;

/* cap-start cap-end / junction-start junction-end */
row-rule-inset: 0 1em / -5px -25%;
row-rule-inset: -1em 1em / overlap-join 5%;

/* Global values */
row-rule-inset: inherit;
row-rule-inset: initial;
row-rule-inset: revert;
row-rule-inset: revert-layer;
row-rule-inset: unset;
```

### Werte

Für diese Eigenschaft werden ein bis vier Werte aus der folgenden Liste angegeben:

- `overlap-join`
  - : Gibt an, dass sich das Verbindungssegment über die Spaltenlinie erstrecken soll. Der Wert wird zu der Hälfte des Werts von {{cssxref("column-gap")}} zuzüglich der Hälfte des verwendeten Werts von {{cssxref("column-rule-width")}} aufgelöst. Für Abschlussendpunkte wird er zu `0` aufgelöst.
- {{cssxref("length-percentage")}}
  - : Gibt die Größe des Versatzes an. [Prozentwerte](#prozentwerte) beziehen sich auf die Breite des kreuzenden Zwischenraums: bei Segmentendpunkten an Verbindungen zwischen Zwischenräumen ist dies die Breite von `column-gap`, an Endpunkten am Rand des Containers ist sie `0`.

## Beschreibung

Mit der Kurzschreibweise `row-rule-inset` lassen sich die Eigenschaften {{cssxref("row-rule-inset-cap-start")}}, {{cssxref("row-rule-inset-cap-end")}}, {{cssxref("row-rule-inset-junction-start")}} und {{cssxref("row-rule-inset-junction-end")}} festlegen. So können alle [Abschluss- und Verbindungsendpunkte der Liniensegmente zwischen Zeilen](/de/docs/Web/CSS/Guides/Gaps/Rule_insets#junction_and_cap_edges) in einer einzigen Deklaration nach innen oder außen versetzt werden. Positive Werte verkürzen die Segmente durch einen Versatz nach innen, negative Werte verlängern sie durch einen Versatz nach außen. Der Standardwert ist `0`.

Wird ein Wert angegeben, werden alle vier Eigenschaften auf diesen Wert gesetzt.

Werden zwei Werte angegeben, werden `row-rule-inset-cap-start` und `row-rule-inset-junction-start` auf den ersten Wert gesetzt, `row-rule-inset-cap-end` und `row-rule-inset-junction-end` auf den zweiten.

Steht zwischen den beiden Werten ein Schrägstrich, werden `row-rule-inset-cap-start` und `row-rule-inset-cap-end` auf den ersten Wert gesetzt, `row-rule-inset-junction-start` und `row-rule-inset-junction-end` auf den zweiten.

```css
row-rule-inset: cap / junction;
```

Wenn Sie vier Werte angeben, setzen Sie einen Schrägstrich zwischen die Werte für Abschlüsse und Verbindungen:

```css
row-rule-inset: cap-start cap-end / junction-start junction-end;
```

Die Eigenschaft `row-rule-inset` kann zusammen mit {{cssxref("column-rule-inset")}} auch über die Kurzschreibweise {{cssxref("rule-inset")}} festgelegt werden.

### Prozentwerte

Worauf sich ein Prozentwert bezieht, hängt von der Position des Endpunkts ab. Bei innen liegenden Endpunkten beziehen sich Prozentwerte auf die Breite des Zwischenraums, an den der Endpunkt angrenzt – in der Regel also auf {{cssxref("column-gap")}} zuzüglich etwaiger Abstände durch Werte von {{cssxref("align-content")}}. Bei Endpunkten am Containerrand beziehen sich Prozentwerte auf `0`. Beispielsweise wird `row-rule-inset: 50%` an innen liegenden Verbindungen zu der Hälfte des Spaltenzwischenraums und an den Containerrändern zu `0` aufgelöst.

## Formale Definition

{{cssinfo}}

## Formale Syntax

{{csssyntax}}

## Beispiele

### Grundlegende Verwendung

Dieses Beispiel zeigt, wie Sie mit `row-rule-inset` alle Endpunkte der Liniensegmente zwischen Zeilen in Flex-Containern um denselben Wert nach innen versetzen.

#### HTML

Das Markup enthält zwei {{htmlelement("div")}}-Elemente mit jeweils sieben Kindelementen. Der einzige Unterschied zwischen den beiden Containern besteht darin, dass der zweite zusätzlich die Klasse `column` hat.

```html
<h1>Insetting cap row rule endpoints</h1>
<article>
  <section>
    <h2>flex-direction: row</h2>
    <div class="flexbox">
      <div></div>
      <div></div>
      <div></div>
      <div></div>
      <div></div>
      <div></div>
      <div></div>
    </div>
  </section>
  <section>
    <h2>flex-direction: column</h2>
    <div class="flexbox column">
      <div></div>
      <div></div>
      <div></div>
      <div></div>
      <div></div>
      <div></div>
      <div></div>
    </div>
  </section>
</article>
```

```html hidden
<p>
  <label
    >Change the size of the inset.
    <input type="range" min="-40" max="16" value="16" id="inset"
  /></label>
  <output id="o">16px</output>
</p>
```

#### CSS

Mit der Eigenschaft {{cssxref("display")}} machen wir die `.flexbox`-Elemente zu Flex-Containern. Mithilfe von {{cssxref("flex-wrap")}} und {{cssxref("flex-line-count")}} verteilen wir die Elemente auf drei Flex-Zeilen. Wir definieren mit {{cssxref("rule")}} eine `lightblue`-Linie für Zeilen- und Spaltenzwischenräume und überschreiben anschließend {{cssxref("row-rule-color")}}, sodass die Linien in den Zeilenzwischenräumen in einem dunkleren `blue` erscheinen. Zum Schluss setzen wir `row-rule-inset` auf den einzelnen Wert `16px`.

```css
.flexbox {
  display: flex;
  flex-wrap: balance;
  flex-line-count: 3;
  gap: 20px;
  rule: 5px solid lightblue;
  row-rule-color: blue;

  row-rule-inset: 16px;
}
```

Außerdem setzen wir {{cssxref("flex-direction")}} für den Container `.column`, um die Hauptachse des Flex-Containers zu ändern. Dadurch werden die Elemente in Spalten statt in Zeilen angeordnet.

```css
.column {
  flex-direction: column;
}
```

Das übrige CSS ist der Kürze halber ausgeblendet.

```css hidden
body {
  font-family: sans-serif;
  text-align: center;
  line-height: 2rem;
}
h1 {
  font-size: 1.25em;
}
h2 {
  font-size: 1em;
}
article {
  display: flex;
  gap: 5vw;
  rule: 1px solid black;
  width: 100vw;
}
section {
  flex-basis: 45vw;
}
.flexbox > div {
  border: 1px solid green;
  background-color: lime;
  flex: 1 1 auto;
  height: 30px;
}
output {
  display: inline-block;
  width: 2em;
}
p {
  margin-top: 2.5em;
}
@layer no-support {
  @supports not (row-rule-inset: 16px) {
    body::before {
      content: "Your browser doesn't support the row-rule-inset property";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
    }
  }
}
```

```js hidden live-sample___basic
const inset = document.getElementById("inset");
const containers = document.querySelectorAll(".flexbox");
const output = document.getElementById("o");

inset.addEventListener("input", () => {
  const val = `${inset.value}px`;
  containers[0].style.rowRuleInset = val;
  containers[1].style.rowRuleInset = val;
  output.innerText = val;
});
```

#### Ergebnis

{{EmbedLiveSample("Basic usage", "", "350")}}

Ändern Sie die Größe des Versatzes. Beachten Sie, dass alle Liniensegmente zwischen Zeilen gleichermaßen länger oder kürzer werden.

### Syntax mit zwei Werten

Dieses Beispiel zeigt, welche Wirkung ein Schrägstrich (`/`) zwischen zwei Längenwerten hat.

#### HTML

```html hidden
<code>row-rule-inset: 16px / 32px;</code>
```

Wir fügen eine Liste mit 25 Einträgen hinzu:

```html
<ul id="ul">
  <li>1</li>
  <li>2</li>
  <li>3</li>
  <li>4</li>
  <li>5</li>
  <li>6</li>
  <li>7</li>
  <li>8</li>
  <li>9</li>
  <li>10</li>
  <li>11</li>
  <li>12</li>
  <li>13</li>
  <li>15</li>
  <li>16</li>
  <li>17</li>
  <li>18</li>
  <li>19</li>
  <li>20</li>
  <li>21</li>
  <li>22</li>
  <li>23</li>
  <li>25</li>
</ul>
```

```html hidden
<p>
  <label><input type="checkbox" id="slash" /> Remove the slash </label>
</p>

<p>
  <label
    >Change the size of the first value.
    <input type="range" min="-40" max="40" value="16" id="inset1"
  /></label>
  <output id="o1">16px</output>
</p>
<p>
  <label
    >Change the size of the second value.
    <input type="range" min="-40" max="40" value="32" id="inset2"
  /></label>
  <output id="o2">32px</output>
</p>
```

#### CSS

Wir erstellen einen Grid-Container mit sechs Spalten und einem {{cssxref("gap")}} von `20px` zwischen benachbarten Elementen. Mit den Eigenschaften {{cssxref("row-rule")}} und {{cssxref("column-rule")}} fügen wir Linien in den Zeilen- und Spaltenzwischenräumen hinzu. Über die Eigenschaft {{cssxref("rule-overlap")}} legen wir fest, dass die Linien zwischen Zeilen über denen zwischen Spalten gezeichnet werden. Mit {{cssxref("rule-break")}} legen wir fest, dass die Linien an jeder `intersection` unterbrochen werden. Außerdem fügen wir einen {{cssxref("border")}} hinzu, um die Containerränder zu kennzeichnen. Schließlich setzen wir `row-rule-inset` auf `16px / 32px`. Dadurch werden alle Abschlussendpunkte um `16px` und alle Verbindungsendpunkte um `32px` nach innen versetzt.

```css
ul {
  display: grid;
  grid-template-columns: repeat(6, auto);
  list-style-type: none;
  gap: 20px;
  row-rule: 10px solid olive;
  column-rule: 10px solid palegoldenrod;
  rule-overlap: row-over-column;
  rule-break: intersection;
  border: 1px solid;

  row-rule-inset: 16px / 32px;
}
```

Das übrige CSS ist der Kürze halber ausgeblendet.

```css hidden
body {
  padding: 10px 20px;
}
ul {
  place-items: center;
  width: 95vw;
  padding: 0;
  line-height: 2rem;
}
li {
  text-align: center;
  font-family: sans-serif;
  background-color: #ededed;
  padding: 1em;
  width: 100%;
  box-sizing: border-box;
}
@layer no-support {
  @supports not (row-rule-inset: 16px / 32px) {
    body::before {
      content: "Your browser doesn't support the row-rule-inset property";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
    }
  }
}
```

```js hidden live-sample___caps live-sample___percents
const title = document.querySelector("code");
const slash = document.getElementById("slash");
const inset1 = document.getElementById("inset1");
const inset2 = document.getElementById("inset2");
const ul = document.getElementById("ul");
const output1 = document.getElementById("o1");
const output2 = document.getElementById("o2");

slash.addEventListener("input", () => {
  doEverything();
});

inset1.addEventListener("input", () => {
  doEverything();
});

inset2.addEventListener("input", () => {
  doEverything();
});

function doEverything() {
  const s = slash.checked ? " " : " / ";
  const one = (output1.innerText = `${inset1.value}px`);
  const two = (output2.innerText = `${inset2.value}px`);
  const txt = (ul.style.rowRuleInset = `${one} ${s} ${two}`);
  title.innerText = `row-rule-inset: ${txt};`;
}
```

{{EmbedLiveSample("Two-value syntax", "", "500")}}

Schalten Sie den Schrägstrich ein und aus. Ist er vorhanden, bestimmt der erste Wert die Abschlussendpunkte am Containerrand und der zweite die Verbindungsendpunkte. Ohne Schrägstrich bestimmt der erste Wert den Versatz am Anfang und der zweite den Versatz am Ende der Linien zwischen Zeilen. Mit den Schiebereglern können Sie außerdem einen oder beide Werte ändern.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("row-rule-inset-end")}}
- {{cssxref("row-rule-inset-start")}}
- Kurzschreibweise {{cssxref("column-rule-inset")}}
- Kurzschreibweise {{cssxref("rule-inset")}}
- {{cssxref("row-rule-break")}}
- Kurzschreibweise {{cssxref("rule-break")}}
- {{cssxref("rule-overlap")}}
- {{cssxref("rule-visibility-items")}}
- Kurzschreibweise {{cssxref("rule")}}
- [Linienversätze definieren](/de/docs/Web/CSS/Guides/Gaps/Rule_insets)
- Modul [CSS-Zwischenräume](/de/docs/Web/CSS/Guides/Gaps)
