---
title: CSS-Eigenschaft `flex-flow`
short-title: flex-flow
slug: Web/CSS/Reference/Properties/flex-flow
l10n:
  sourceCommit: 06dfc38cc06d4d3ee2cfec09e16cf453e76e4065
---

Die **`flex-flow`**-[CSS](/de/docs/Web/CSS)-[Kurzschreibweise](/de/docs/Web/CSS/Guides/Cascade/Shorthand_properties) legt die Richtung eines Flex-Containers und sein Umbruchverhalten fest.

{{InteractiveExample("CSS Demo: flex-flow")}}

```css interactive-example-choice
flex-flow: row wrap;
```

```css interactive-example-choice
flex-flow: row-reverse nowrap;
```

```css interactive-example-choice
flex-flow: row wrap balance;
```

```css interactive-example-choice
flex-flow: column wrap-reverse;
```

```css interactive-example-choice
flex-flow: column wrap;
```

```css interactive-example-choice
flex-flow: column balance wrap;
```

```html interactive-example
<section class="default-example" id="default-example">
  <div class="transition-all" id="example-element">
    <div>Item One</div>
    <div>Item Two</div>
    <div>Item Three</div>
    <div>Item Four</div>
    <div>Item Five</div>
    <div>Item Six</div>
    <div>Item Seven</div>
  </div>
</section>
```

```css interactive-example
#example-element {
  border: 1px solid #c5c5c5;
  width: 80%;
  max-height: 300px;
  display: flex;
}

#example-element > div {
  background-color: rgb(0 0 255 / 0.2);
  border: 3px solid blue;
  width: 60px;
  margin: 5px 10px;
}
```

## Zusammengefasste Eigenschaften

Diese Eigenschaft ist eine Kurzschreibweise für die folgenden CSS-Eigenschaften:

- {{cssxref("flex-direction")}}
- {{cssxref("flex-wrap")}}

## Syntax

```css
/* flex-flow: <'flex-direction'> */
flex-flow: row;
flex-flow: row-reverse;
flex-flow: column;
flex-flow: column-reverse;

/* flex-flow: <'flex-wrap'> */
flex-flow: nowrap;
flex-flow: wrap;
flex-flow: wrap-reverse;
flex-flow: wrap balance;
flex-flow: balance wrap-reverse;

/* flex-flow: <'flex-direction'> and <'flex-wrap'> */
flex-flow: row nowrap;
flex-flow: column wrap;
flex-flow: column-reverse wrap-reverse;
flex-flow: row-reverse balance wrap;

/* Global values */
flex-flow: inherit;
flex-flow: initial;
flex-flow: revert;
flex-flow: revert-layer;
flex-flow: unset;
```

### Werte

Diese Eigenschaft wird als durch Leerzeichen getrennte Liste von Schlüsselwörtern der folgenden Typen angegeben:

- {{cssxref("flex-direction")}}
  - : Ein Schlüsselwort, das die Hauptachse und die Richtung festlegt, in der Flex-Elemente im Flex-Container angeordnet werden.
- {{cssxref("flex-wrap")}}
  - : Ein oder zwei Schlüsselwörter, die festlegen, ob Flex-Elemente auf mehrere Zeilen umgebrochen werden können. Wenn ein Umbruch erlaubt ist, legen sie außerdem fest, in welcher Richtung die Zeilen gestapelt werden und ob sie ausgeglichen werden.

## Beschreibung

Die Kurzschreibweise `flex-flow` legt die Eigenschaften {{cssxref("flex-direction")}} und {{cssxref("flex-wrap")}} fest und bestimmt damit die Richtung eines Flex-Containers und sein Umbruchverhalten. Sie kann außerdem festlegen, dass Flex-Elemente bei erlaubtem Umbruch ausgeglichen auf die Zeilen verteilt werden.

Beispielsweise setzt `column-reverse wrap` die Hauptachse auf die Blockrichtung, wobei main-start und main-end vertauscht werden. Die Flex-Elemente dürfen dabei umgebrochen werden, sodass bei Bedarf neue Zeilen entstehen.

```css
.container {
  flex-flow: column-reverse wrap;
}
```

Um die Flex-Elemente gleichmäßig auf die Flex-Zeilen zu verteilen, können Sie zusätzlich zu `wrap` das `flex-wrap`-Schlüsselwort [`balance`](/de/docs/Web/CSS/Reference/Properties/flex-wrap#balance) angeben:

```css
.container {
  flex-flow: column-reverse wrap balance;
}
```

## Formale Definition

{{cssinfo}}

## Formale Syntax

{{csssyntax}}

## Beispiele

### Grundlegende Verwendung

Dieses Beispiel zeigt, wie Sie die Kurzschreibweise `flex-flow` auf einem Flex-Container verwenden, damit die Elemente in umgekehrter Reihenfolge über mehrere Zeilen angeordnet werden.

#### HTML

Wir fügen eine Liste von Wörtern in alphabetischer Reihenfolge ein:

```html
<ul>
  <li>Alphabet</li>
  <li>Banana</li>
  <li>Crayons</li>
  <li>Dinosaurs</li>
  <li>Eggplant</li>
  <li>Foundation</li>
  <li>Ghosts</li>
  <li>Happy</li>
  <li>Igloo</li>
  <li>Janitors</li>
  <li>Kittens</li>
  <li>Lasso</li>
  <li>Magic 8-ball</li>
  <li>Nincompoop</li>
  <li>Orange</li>
  <li>Petunia</li>
  <li>Quality</li>
  <li>Rancid</li>
  <li>Shoelace</li>
  <li>Terydactyl</li>
  <li>Umbrella</li>
  <li>Valentine</li>
  <li>Westward</li>
  <li>Xylophone</li>
</ul>
```

#### CSS

Wir machen das {{HTMLElement("ul")}} mit der Eigenschaft {{cssxref("display")}} zu einem Flex-Container, legen eine {{cssxref("width")}} fest und fügen mit {{cssxref("gap")}} Abstände zwischen den Flex-Elementen und Flex-Zeilen hinzu. Anschließend setzen wir `flex-flow` so, dass die Elemente in umgekehrter Reihenfolge umgebrochen werden. Weiterer CSS-Code wurde der Kürze halber ausgeblendet.

```css
ul {
  display: flex;
  width: 31em;
  gap: 1em;

  flex-flow: row-reverse wrap-reverse;
}
```

```css hidden
ul {
  list-style: none;
  border: 1px solid;
  font-family: sans-serif;
}
li {
  font-size: 1.25rem;
  padding: 5px;
  border: 1px solid;
  background-color: lightpink;
}
li:nth-of-type(even) {
  background-color: lightgreen;
}
```

#### Ergebnis

{{EmbedLiveSample("Basic usage","",310)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Grundkonzepte von Flexbox](/de/docs/Web/CSS/Guides/Flexible_box_layout/Basic_concepts)
- [Flex-Elemente anordnen](/de/docs/Web/CSS/Guides/Flexible_box_layout/Ordering_items)
