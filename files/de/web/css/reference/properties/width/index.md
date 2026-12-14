---
title: "`width` CSS property"
short-title: width
slug: Web/CSS/Reference/Properties/width
l10n:
  sourceCommit: 06dfc38cc06d4d3ee2cfec09e16cf453e76e4065
---

Die [CSS](/de/docs/Web/CSS)-Eigenschaft **`width`** legt die Breite eines Elements fest. Standardmäßig bestimmt sie die Breite des [Inhaltsbereichs](/de/docs/Web/CSS/Guides/Box_model/Introduction#content_area). Wenn {{cssxref("box-sizing")}} jedoch auf `border-box` gesetzt ist, bestimmt sie die Breite des [Rahmenbereichs](/de/docs/Web/CSS/Guides/Box_model/Introduction#border_area).

{{InteractiveExample("CSS Demo: width")}}

```css interactive-example-choice
width: 150px;
```

```css interactive-example-choice
width: 20em;
```

```css interactive-example-choice
width: 75%;
```

```css interactive-example-choice
width: auto;
```

```html interactive-example
<section class="default-example" id="default-example">
  <div class="transition-all" id="example-element">
    This is a box where you can change the width.
  </div>
</section>
```

```css interactive-example
#example-element {
  display: flex;
  flex-direction: column;
  background-color: #5b6dcd;
  height: 80%;
  justify-content: center;
  color: white;
}
```

Der angegebene Wert von `width` gilt für den Inhaltsbereich, solange er innerhalb der durch {{cssxref("min-width")}} und {{cssxref("max-width")}} festgelegten Grenzen liegt.

- Wenn der Wert von `width` kleiner als der Wert von `min-width` ist, hat `min-width` Vorrang vor `width`.
- Wenn der Wert von `width` größer als der Wert von `max-width` ist, hat `max-width` Vorrang vor `width`.

> [!NOTE]
> Als geometrische Eigenschaft gilt `width` auch für die SVG-Elemente {{SVGElement("svg")}}, {{SVGElement("rect")}}, {{SVGElement("image")}} und {{SVGElement("foreignObject")}}. Dabei entspricht `auto` für `<svg>` dem Wert `100%` und für die anderen Elemente dem Wert `0`. Prozentwerte beziehen sich bei `<rect>` auf die Breite des SVG-Viewports. Der Wert der CSS-Eigenschaft `width` hat Vorrang vor einem auf dem SVG-Element festgelegten Wert des SVG-Attributs {{SVGAttr("width")}}.

## Syntax

```css
/* <length> values */
width: 300px;
width: 25em;

/* <percentage> value */
width: 75%;

/* Keyword values */
width: max-content;
width: min-content;
width: fit-content;
width: auto;
width: stretch;

/* function values */
width: fit-content(20em);
width: anchor-size(width);
width: anchor-size(--my-anchor inline, 120%);
width: calc-size(max-content, size / 2);

/* Global values */
width: inherit;
width: initial;
width: revert;
width: revert-layer;
width: unset;
```

### Werte

- {{cssxref("&lt;length&gt;")}}
  - : Definiert die Breite als Längenwert.
- {{cssxref("&lt;percentage&gt;")}}
  - : Definiert die Breite als Prozentsatz der Breite des [Containing Blocks](/de/docs/Web/CSS/Guides/Display/Containing_block).
- `auto`
  - : Der Browser berechnet und wählt eine Breite für das angegebene Element.
- {{cssxref("max-content")}}
  - : Die bevorzugte intrinsische Breite.
- {{cssxref("min-content")}}
  - : Die intrinsische Mindestbreite.
- {{cssxref("fit-content")}}
  - : Nutzt den verfügbaren Platz, jedoch nicht mehr als [max-content](/de/docs/Web/CSS/Reference/Values/max-content), also `min(max-content, max(min-content, stretch))`.
- {{cssxref("anchor-size()")}}
  - : Legt die Breite relativ zu einer Abmessung eines Ankerelements fest. Wird die `width` eines an einem Anker positionierten Elements definiert, ist der erste Parameter standardmäßig die Breite des zugehörigen Ankers. Bei Anwendung auf ein Element, das nicht an einem Anker positioniert ist, wird die Breite auf den Fallback-Wert gesetzt. Ist kein Fallback-Wert definiert, wird die Deklaration ignoriert.
- {{cssxref("calc-size()")}}
  - : Legt die Breite auf eine modifizierte intrinsische Größe fest.
- [`fit-content(<length-percentage>)`](/de/docs/Web/CSS/Reference/Values/fit-content_function)
  - : Verwendet die fit-content-Formel, wobei der verfügbare Platz durch das angegebene Argument ersetzt wird. Die Breite wird gemäß der Formel `min(maximum size, max(minimum size, <length-percentage>))` begrenzt.
- `stretch`
  - : Setzt die Breite der [Margin Box](/de/docs/Learn_web_development/Core/Styling_basics/Box_model#parts_of_a_box) des Elements auf die Breite seines [Containing Blocks](/de/docs/Web/CSS/Guides/Display/Containing_block#identifying_the_containing_block). Der Wert versucht, mit der Margin Box den verfügbaren Platz im Containing Block auszufüllen. Damit verhält er sich ähnlich wie `100%`, wendet die resultierende Größe aber auf die Margin Box an statt auf die durch [box-sizing](/de/docs/Web/CSS/Reference/Properties/box-sizing) bestimmte Box.

## Barrierefreiheit

Stellen Sie sicher, dass Elemente mit festgelegter `width` nicht abgeschnitten werden und keine anderen Inhalte verdecken, wenn die Seite zur Vergrößerung des Textes gezoomt wird.

- [MDN: WCAG verstehen – Erläuterungen zu Richtlinie 1.4](/de/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable#guideline_1.4_make_it_easier_for_users_to_see_and_hear_content_including_separating_foreground_from_background)
- [Erfolgskriterium 1.4.4 verstehen | W3C Understanding WCAG 2.0](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-scale.html)

## Formale Definition

{{CSSInfo}}

## Formale Syntax

{{csssyntax}}

## Beispiele

### Standardbreite

Dieses Beispiel zeigt die grundlegende Verwendung und den Standardwert `auto`.

#### HTML

Wir fügen zwei Absätze ein, von denen einer einen Klassennamen hat.

```html
<p>The MDN community writes really great documentation.</p>
<p class="has-width">The MDN community writes really great documentation.</p>
```

#### CSS

Wir geben allen Absätzen einen goldfarbenen Hintergrund und setzen die `width` des zweiten Absatzes ausdrücklich auf `auto`.

```css
p {
  background: gold;
}
p.has-width {
  width: auto;
}
```

#### Ergebnis

{{EmbedLiveSample("Default width", 600, 100)}}

Da `width` standardmäßig `auto` ist, sind beide Absätze gleich breit.

### Längeneinheiten verwenden

Dieses Beispiel zeigt Breitenwerte mit Längeneinheiten.

#### HTML

Wir fügen zwei {{htmlelement("div")}}-Elemente mit Text ein.

```html
<div class="px_length">Width measured in px</div>
<div class="em_length">Width measured in em</div>
```

#### CSS

Für das Element `px_length` wird `200px` festgelegt, während das Element `em_length` `20em` breit sein soll. Beide Elemente erhalten außerdem unterschiedliche Werte für {{cssxref("background-color")}}, {{cssxref("color")}} und {{cssxref("border")}}, damit sie im gerenderten Ergebnis unterscheidbar sind.

```css
.px_length {
  width: 200px;

  background-color: red;
  color: white;
  border: 1px solid black;
}

.em_length {
  width: 20em;

  background-color: white;
  color: red;
  border: 1px solid black;
}
```

#### Ergebnis

{{EmbedLiveSample("Using length units", 600, 60)}}

Das Element `px_length` ist immer 200px breit. Die gerenderte Breite des Elements `em_length` hängt von der Schriftgröße ab.

### Prozentwerte verwenden

Dieses Beispiel zeigt die Verwendung von Prozentwerten.

#### HTML

Wir fügen ein {{htmlelement("div")}}-Element mit Text ein.

```html
<div class="percent">Width in percentage</div>
```

#### CSS

Wir setzen die `width` des Elements auf `20%` der Breite seines übergeordneten Containers.

```css
.percent {
  width: 20%;

  background-color: silver;
  border: 1px solid red;
}
```

#### Ergebnis

{{EmbedLiveSample("Using percentages", 600, 60)}}

### Intrinsische Größen verwenden

Dieses Beispiel vergleicht `max-content` und `min-content` und führt `calc-size` ein.

#### HTML

Wir fügen drei Absätze mit demselben Inhalt ein, die sich nur in ihren Klassennamen unterscheiden.

```html
<p class="max-green">The MDN community writes really great documentation.</p>
<p class="min-blue">The MDN community writes really great documentation.</p>
<p class="min-pink">The MDN community writes really great documentation.</p>
```

#### CSS

Wir setzen die `width` eines Absatzes auf `max-content`, die des zweiten auf `min-content` und die des dritten mithilfe der Funktion `calc-size()` auf das Doppelte von `min-content`. Jeder Absatz erhält andere Werte für {{cssxref("background-color")}} und {{cssxref("border-style")}}, damit sie sich unterscheiden lassen.

```css
p.max-green {
  width: max-content;

  background-color: lightgreen;
  border-style: dotted;
}

p.min-blue {
  width: min-content;

  background-color: lightblue;
  border-style: dashed;
}

p.min-pink {
  width: calc-size(min-content, size * 2);

  background-color: pink;
  border-style: solid;
}
```

```css hidden
@supports not (width: calc-size(min-content, size * 2)) {
  body::before {
    content: "Your browser doesn't support the calc-size() function yet.";
    background-color: wheat;
    display: block;
    text-align: center;
    padding: 1rem 0;
  }
}
```

#### Ergebnis

{{EmbedLiveSample("Using intrinsic sizes", 600, 230)}}

Das Beispiel mit `max-content` ist so breit wie der Text. Das Beispiel mit `min-content` ist so breit wie das längste Wort. Das Beispiel mit `calc-size()` ist doppelt so breit wie das mit `min-content`.

### Das Schlüsselwort stretch verwenden

Dieses Beispiel zeigt den Wert `stretch` innerhalb eines [Flex](/de/docs/Web/CSS/Guides/Flexible_box_layout)-Containers.

#### HTML

Wir fügen einen übergeordneten Container mit zwei Kindelementen ein.

```html
<div class="parent">
  <div class="child">text</div>
  <div class="child stretch">stretch</div>
</div>
```

#### CSS

Wir verwenden die Eigenschaft {{cssxref("display")}}, um den übergeordneten Container zu einem Flex-Container zu machen, und setzen die `width` des zweiten Kindelements auf `stretch`.

```css
.parent {
  border: solid;
  margin: 1rem;
  display: flex;
}

.child {
  background: #00999999;
  margin: 1rem;
}

.stretch {
  width: stretch;
}
```

```css hidden
@supports not (width: stretch) {
  body::before {
    content: "Your browser doesn't support the stretch value yet.";
    background-color: wheat;
    display: block;
    text-align: center;
    padding: 1rem 0;
  }
}
```

#### Ergebnis

{{EmbedLiveSample("Using the stretch keyword", "auto", 100)}}

Standardmäßig sind Flex-Elemente so breit wie ihr Inhalt. Mit dem Wert `stretch` wird das Element so breit, wie es der verfügbare Platz zulässt. Die Margin Box des Elements bleibt dabei auf die Breite seines Containing Blocks begrenzt.

### Die Funktion anchor-size() verwenden

Dieses Beispiel zeigt, wie mit der Funktion `anchor-size()` die Breite eines an einem Anker positionierten Elements definiert wird. Wir legen seine Breite als Vielfaches der Höhe seines Ankers fest.

#### HTML

Wir definieren zwei {{htmlelement("div")}}-Elemente: ein `anchor`-Element und ein `infobox`-Element, das wir relativ zum Anker positionieren.

```html
<div class="anchor">⚓︎</div>

<div class="infobox">
  <p>Infobox.</p>
</div>
```

#### CSS

Wir deklarieren das `anchor`-`<div>` als Ankerelement, indem wir ihm einen Wert für {{cssxref("anchor-name")}} zuweisen. Beim positionierten Element setzen wir die Eigenschaft {{cssxref("position")}} auf `absolute` und verknüpfen es über die Eigenschaft {{cssxref("position-anchor")}} mit dem Ankerelement. Außerdem legen wir für den Anker feste Abmessungen mit {{cssxref("height")}} und `width` fest und definieren die Breite des am Anker positionierten Elements, indem wir die Funktion `anchor-size()` als Wert der Eigenschaft `width` verwenden. Zusätzlich verwenden wir die Funktion `anchor-size()`, um die {{cssxref("left")}}-Position der Infobox festzulegen. Dadurch beträgt der Abstand zwischen Anker und Infobox ein Viertel der Höhe des Ankers.

```css hidden
.anchor {
  anchor-name: --my-anchor;
  width: 120px;
  height: 60px;

  font-size: 2rem;
  background-color: lightpink;
  text-align: center;
  align-content: center;
  outline: 1px solid black;
}

.infobox {
  position-anchor: --my-anchor;
  position: absolute;
  position-area: right;
  width: anchor-size(width);

  left: calc(anchor-size(height) / 4);

  align-content: center;
  color: darkblue;
  background-color: azure;
  outline: 1px solid #dddddd;
}
```

```css hidden
body {
  padding: 5em;
}

@supports not (width: anchor-size(width)) {
  body::before {
    content: "Your browser doesn't support the anchor-size() function value.";
    background-color: wheat;
    display: block;
    text-align: center;
    padding: 1rem 0;
  }
}
```

#### Ergebnis

{{EmbedLiveSample("Using the anchor-size() function", "auto", 200)}}

Beachten Sie, dass die Infobox immer genauso breit wie das Ankerelement ist.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("height")}}
- {{cssxref("box-sizing")}}
- {{cssxref("min-width")}}, {{cssxref("max-width")}}
- {{cssxref("block-size")}}, {{cssxref("inline-size")}}
- SVG-Attribut {{SVGAttr("width")}}
- Leitfaden [Einführung in das CSS-Box-Modell](/de/docs/Web/CSS/Guides/Box_model/Introduction)
- Modul [CSS-Box-Modell](/de/docs/Web/CSS/Guides/Box_model)
- Modul [CSS-Ankerpositionierung](/de/docs/Web/CSS/Guides/Anchor_positioning)
- Modul [CSS-Werte und -Einheiten](/de/docs/Web/CSS/Guides/Values_and_units)
