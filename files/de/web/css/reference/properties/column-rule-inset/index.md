---
title: "`column-rule-inset` CSS property"
short-title: column-rule-inset
slug: Web/CSS/Reference/Properties/column-rule-inset
l10n:
  sourceCommit: aff0d69102197844c3ea2ce6c40b379aa89c76d9
---

{{SeeCompatTable}}

Die [CSS](/de/docs/Web/CSS)-[Kurzschreibweise](/de/docs/Web/CSS/Guides/Cascade/Shorthand_properties) **`column-rule-inset`** kann verwendet werden, um alle Endpunkte von Abschluss- und Verbindungssegmenten der Spaltenlinien um denselben oder um unterschiedliche Werte zu verschieben.

{{InteractiveExample("CSS Demo: column-rule-inset")}}

```css interactive-example-choice
column-rule-inset: -20px / 20px;
```

```css interactive-example-choice
column-rule-inset: 5px 10px / -5px -10px;
```

```css interactive-example-choice
column-rule-inset: 1em;
```

```css interactive-example-choice
column-rule-inset: 0.5em / 25%;
```

```css interactive-example-choice
column-rule-inset: 1em / overlap-join;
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

    <i id="y">Y</i>
    <i id="z">Z</i>
    <i id="bang">!</i>
  </div>
</section>
```

```css interactive-example
#example-element {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  rule: solid thick rebeccapurple;
  column-rule-color: magenta;
  gap: 1em;
  rule-overlap: column-over-row;
  rule-visibility-items: between;
  border: 1px solid rebeccapurple;
  overflow: visible;
  margin: 1em;
}
#example-element i {
  padding: 8px;
  border: 1px dashed;
}
#y {
  grid-column: 4 / 5;
  grid-row: 4 / 5;
}
#z {
  grid-column: 5 / 6;
  grid-row: 4 / 5;
}
#bang {
  grid-column: 6 / 7;
  grid-row: 4 / 5;
}
```

## Zugehörige Eigenschaften

Diese Eigenschaft ist eine Kurzschreibweise für die folgenden CSS-Eigenschaften:

- {{cssxref("column-rule-inset-cap-end")}}
- {{cssxref("column-rule-inset-cap-start")}}
- {{cssxref("column-rule-inset-junction-end")}}
- {{cssxref("column-rule-inset-junction-start")}}

## Syntax

```css
/* One value */
column-rule-inset: overlap-join;
column-rule-inset: 0;
column-rule-inset: 1em;
column-rule-inset: -5px;
column-rule-inset: -25%;

/* Start and end values */
column-rule-inset: overlap-join 1em;
column-rule-inset: -5px -25%;

/* Cap and junction values */
column-rule-inset: 0 / 1em;
column-rule-inset: -5px / -25%;

/* cap-start cap-end / junction-start junction-end */
column-rule-inset: 0 1em / -5px -25%;
column-rule-inset: -1em 1em / overlap-join 5%;

/* Global values */
column-rule-inset: inherit;
column-rule-inset: initial;
column-rule-inset: revert;
column-rule-inset: revert-layer;
column-rule-inset: unset;
```

### Werte

Für diese Eigenschaft können ein bis vier Werte aus der folgenden Liste angegeben werden:

- `overlap-join`
  - : Gibt an, dass sich das Verbindungssegment über die Zeilenlinie erstrecken soll. Der Wert wird als die Hälfte des Werts von {{cssxref("row-gap")}} plus die Hälfte des verwendeten Werts von {{cssxref("row-rule-width")}} berechnet. Für Abschlussendpunkte ergibt sich `0`.
- {{cssxref("length-percentage")}}
  - : Gibt die Größe des Einzugs an. [Prozentwerte](#understanding_percentage_values) beziehen sich auf die Breite des kreuzenden Abstands: Bei Segmentendpunkten an Abstandsverbindungen ist dies die Breite von `row-gap`, bei Endpunkten am Containerrand `0`.

## Beschreibung

Mit der Kurzschreibweise `column-rule-inset` können die Eigenschaften {{cssxref("column-rule-inset-cap-start")}}, {{cssxref("column-rule-inset-cap-end")}}, {{cssxref("column-rule-inset-junction-start")}} und {{cssxref("column-rule-inset-junction-end")}} festgelegt werden. So lassen sich alle [Endpunkte von Abschluss- und Verbindungssegmenten](/de/docs/Web/CSS/Guides/Gaps/Rule_insets#junction_and_cap_edges) der Spaltenlinien mit einer einzigen Deklaration nach innen oder außen verschieben. Positive Werte verkürzen die Segmente, negative Werte verlängern sie. Der Standardwert ist `0`.

Wird ein Wert angegeben, werden alle vier Eigenschaften auf diesen Wert gesetzt.

Werden zwei Werte angegeben, erhalten `column-rule-inset-cap-start` und `column-rule-inset-junction-start` den ersten Wert und `column-rule-inset-cap-end` und `column-rule-inset-junction-end` den zweiten.

Steht zwischen den beiden Werten ein Schrägstrich, erhalten `column-rule-inset-cap-start` und `column-rule-inset-cap-end` den ersten Wert, während `column-rule-inset-junction-start` und `column-rule-inset-junction-end` den zweiten erhalten.

```css
column-rule-inset: cap / junction;
```

Wenn Sie vier Werte angeben, setzen Sie zwischen die Werte für Abschluss- und Verbindungsendpunkte einen Schrägstrich:

```css
column-rule-inset: cap-start cap-end / junction-start junction-end;
```

Die Eigenschaft `column-rule-inset` kann zusammen mit {{cssxref("row-rule-inset")}} auch über die Kurzschreibweise {{cssxref("rule-inset")}} festgelegt werden.

### Prozentwerte

Worauf sich ein Prozentwert bezieht, hängt von der Position des Endpunkts ab. Bei innenliegenden Endpunkten beziehen sich Prozentwerte auf die Breite des Abstands, an den der Endpunkt grenzt – im Allgemeinen also auf {{cssxref("row-gap")}} zuzüglich eines etwaigen zusätzlichen Abstands durch Werte von {{cssxref("align-content")}}. Bei Endpunkten am Containerrand beziehen sich Prozentwerte auf `0`. Beispielsweise ergibt `column-rule-inset: 50%` an innenliegenden Verbindungen die Hälfte des Zeilenabstands und an den Containerrändern `0`.

## Formale Definition

{{cssinfo}}

## Formale Syntax

{{csssyntax}}

## Beispiele

### Grundlegende Verwendung

Dieses Beispiel zeigt, wie Sie mit `column-rule-inset` alle Endpunkte der Spaltenliniensegmente in Flex-Containern um denselben Wert nach innen verschieben.

#### HTML

Das Markup enthält zwei {{htmlelement("div")}}-Elemente mit jeweils sieben Kindelementen. Der einzige Unterschied zwischen den beiden Containern besteht darin, dass der zweite zusätzlich die Klasse `column` hat.

```html
<h1>Insetting column rule endpoints</h1>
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
    <input type="range" min="-40" max="16" value="12" id="inset"
  /></label>
  <output id="o">12px</output>
</p>
```

#### CSS

Mit der Eigenschaft {{cssxref("display")}} machen wir die `.flexbox`-Elemente zu Flex-Containern. Mithilfe von {{cssxref("flex-wrap")}} und {{cssxref("flex-line-count")}} verteilen wir die Elemente auf drei Flex-Zeilen. Wir definieren eine `lightblue`-{{cssxref("rule")}}, um sowohl Zeilen- als auch Spaltenabstände mit Linien zu versehen. Anschließend überschreiben wir {{cssxref("column-rule-color")}}, sodass die Linien in den Spaltenabständen im dunkleren `blue` erscheinen. Zum Schluss setzen wir `column-rule-inset` auf einen einzelnen Wert: `12px`.

```css
.flexbox {
  display: flex;
  flex-wrap: balance;
  flex-line-count: 3;
  gap: 20px;
  rule: 5px solid lightblue;
  column-rule-color: blue;

  column-rule-inset: 12px;
}
```

Außerdem setzen wir {{cssxref("flex-direction")}} für den `.column`-Container. Dadurch ändern wir die Hauptachse des Flex-Containers, sodass die Elemente in Spalten statt in Zeilen angeordnet werden.

```css
.column {
  flex-direction: column;
}
```

Der übrige CSS-Code ist der Kürze halber ausgeblendet.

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
  @supports not (column-rule-inset: 12px) {
    body::before {
      content: "Your browser doesn't support the column-rule-inset property";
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
  containers[0].style.columnRuleInset = val;
  containers[1].style.columnRuleInset = val;
  output.innerText = val;
});
```

#### Ergebnis

{{EmbedLiveSample("Basic usage", "", "350")}}

Ändern Sie die Größe des Einzugs. Beachten Sie, dass alle Spaltensegmente gleichermaßen länger oder kürzer werden.

### Syntax mit zwei Werten

Dieses Beispiel zeigt, wie sich das Einfügen oder Weglassen eines Schrägstrichs (`/`) bei zwei Längenwerten auswirkt.

#### HTML

```html hidden
<code>column-rule-inset: 12px / 32px;</code>
```

Wir fügen eine Liste mit 16 Elementen ein:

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
</ul>
```

```html hidden
<p>
  <label><input type="checkbox" id="slash" /> Remove the slash </label>
</p>

<p>
  <label
    >Change the size of the first value.
    <input type="range" min="-40" max="40" value="12" id="inset1"
  /></label>
  <output id="o1">12px</output>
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

Wir erstellen einen Grid-Container mit sechs Spalten und einem {{cssxref("gap")}} von `20px` zwischen benachbarten Elementen. Mit den Eigenschaften {{cssxref("column-rule")}} und {{cssxref("row-rule")}} fügen wir Linien in den Spalten- und Zeilenabständen hinzu. Über {{cssxref("rule-overlap")}} legen wir fest, dass die Spaltenlinien über den Zeilenlinien gezeichnet werden. Mit {{cssxref("rule-break")}} unterbrechen wir die Linien an jeder `intersection`. Außerdem fügen wir einen {{cssxref("border")}} hinzu, um die Containerränder sichtbar zu machen. Zum Schluss setzen wir `column-rule-inset` auf `12px / 32px`: Alle Abschlussendpunkte werden um `12px` und alle Verbindungsendpunkte um `32px` nach innen verschoben.

```css
ul {
  display: grid;
  grid-template-columns: repeat(6, auto);
  list-style-type: none;
  gap: 20px;
  column-rule: 10px solid olive;
  row-rule: 10px solid palegoldenrod;
  rule-overlap: column-over-row;
  rule-break: intersection;
  border: 1px solid;

  column-rule-inset: 12px / 32px;
}
```

Der übrige CSS-Code ist der Kürze halber ausgeblendet.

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
  @supports not (column-rule-inset: 12px / 32px) {
    body::before {
      content: "Your browser doesn't support the column-rule-inset property";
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
  const txt = (ul.style.columnRuleInset = `${one} ${s} ${two}`);
  title.innerText = `column-rule-inset: ${txt};`;
}
```

{{EmbedLiveSample("Two-value syntax", "", "420")}}

Schalten Sie den Schrägstrich ein oder aus. Ist er vorhanden, bestimmt der erste Wert die Abschlussendpunkte an den Containerrändern und der zweite die Verbindungsendpunkte. Ohne Schrägstrich bestimmt der erste Wert die Einzüge am Anfang beziehungsweise oben an den Spaltenlinien und der zweite die Einzüge am Ende beziehungsweise unten. Mit den Schiebereglern können Sie auch einen oder beide Werte ändern.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("column-rule-inset-end")}}
- {{cssxref("column-rule-inset-start")}}
- {{cssxref("row-rule-inset")}}-Kurzschreibweise
- {{cssxref("rule-inset")}}-Kurzschreibweise
- {{cssxref("column-rule-break")}}
- {{cssxref("rule-break")}}-Kurzschreibweise
- {{cssxref("rule-overlap")}}
- {{cssxref("rule-visibility-items")}}
- {{cssxref("rule")}}-Kurzschreibweise
- [Einzüge von Linien definieren](/de/docs/Web/CSS/Guides/Gaps/Rule_insets)
- Modul [CSS-Abstände](/de/docs/Web/CSS/Guides/Gaps)
