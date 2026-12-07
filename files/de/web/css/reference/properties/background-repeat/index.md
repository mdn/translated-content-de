---
title: "`background-repeat` CSS property"
short-title: background-repeat
slug: Web/CSS/Reference/Properties/background-repeat
l10n:
  sourceCommit: c9bd79b922249ab12372c2aaba4effbe7caf12ad
---

Die [CSS](/de/docs/Web/CSS)-Eigenschaft **`background-repeat`** legt fest, wie Hintergrundbilder wiederholt werden. Ein Hintergrundbild kann entlang der horizontalen und vertikalen Achse oder gar nicht wiederholt werden.

{{InteractiveExample("CSS Demo: background-repeat")}}

```css interactive-example-choice
background-repeat: repeat-x;
```

```css interactive-example-choice
background-repeat: repeat;
```

```css interactive-example-choice
background-repeat: space;
```

```css interactive-example-choice
background-repeat: round;
```

```css interactive-example-choice
background-repeat: no-repeat;
```

```css interactive-example-choice
background-repeat: space repeat;
```

```html interactive-example
<section id="default-example">
  <div id="example-element"></div>
</section>
```

```css interactive-example
#example-element {
  background: #cccccc url("/shared-assets/images/examples/moon.jpg") center /
    120px;
  min-width: 100%;
  min-height: 100%;
}
```

## Syntax

```css
/* Keyword values */
background-repeat: repeat;
background-repeat: repeat-x;
background-repeat: repeat-y;
background-repeat: space;
background-repeat: round;
background-repeat: no-repeat;

/* Two-value syntax: horizontal | vertical */
background-repeat: repeat space;
background-repeat: repeat repeat;
background-repeat: round space;
background-repeat: no-repeat round;

/* Global values */
background-repeat: inherit;
background-repeat: initial;
background-repeat: revert;
background-repeat: revert-layer;
background-repeat: unset;
```

### Werte

Die Eigenschaft akzeptiert eine durch Kommas getrennte Liste aus jeweils zwei `<repeat-style>`-Schlüsselwörtern oder einem Schlüsselwort als Kurzform für zwei Werte. Der erste Wert bestimmt die horizontale Wiederholung, der zweite das vertikale Verhalten. Wird nur ein einzelner Wert angegeben, der nicht `repeat-x` oder `repeat-y` ist, gilt er für beide Achsen. Folgende Werte sind möglich:

- `repeat`
  - : Der Standardwert. Das Bild wird so oft wiederholt, wie nötig ist, um den gesamten Hintergrund-Zeichenbereich abzudecken. Bilder am Rand werden abgeschnitten, wenn die Abmessungen des Zeichenbereichs keine Vielfachen der Abmessungen des Hintergrundbilds sind.

- `no-repeat`
  - : Das Bild wird nicht wiederholt. Daher wird der Hintergrund-Zeichenbereich möglicherweise nicht vollständig abgedeckt. Die Position des nicht wiederholten Hintergrundbilds wird durch die CSS-Eigenschaft {{cssxref("background-position")}} festgelegt.

- `space`
  - : Das Bild wird so oft wie möglich wiederholt, ohne abgeschnitten zu werden. Das erste und das letzte Bild liegen jeweils an einem Rand des Elements; der freie Platz wird gleichmäßig zwischen den Bildern verteilt. Die Eigenschaft {{cssxref("background-position")}} wird ignoriert, es sei denn, nur ein Bild kann ohne Abschneiden dargestellt werden. Bei `space` wird ein Bild nur dann abgeschnitten, wenn nicht genügend Platz für ein einziges Bild vorhanden ist.

- `round`
  - : Wenn der verfügbare Platz zunimmt, werden die wiederholten Bilder gestreckt, ohne Lücken zu lassen, bis Platz für ein weiteres Bild vorhanden ist. Dies ist der einzige `<repeat-style>`-Wert, der das {{Glossary("aspect_ratio", "Seitenverhältnis")}} des Hintergrundbilds verzerren kann. Das geschieht, wenn sich das Seitenverhältnis des Hintergrundbilds von dem des Hintergrund-Zeichenbereichs unterscheidet.

- `repeat-x`
  - : Kurzform für `repeat no-repeat`. Das Hintergrundbild wird nur horizontal wiederholt. Ein Bild am Rand wird abgeschnitten, wenn die Breite des Zeichenbereichs kein Vielfaches der Breite des Hintergrundbilds ist.

- `repeat-y`
  - : Kurzform für `no-repeat repeat`. Das Hintergrundbild wird nur vertikal wiederholt. Ein Bild am Rand wird abgeschnitten, wenn die Höhe des Zeichenbereichs kein Vielfaches der Höhe des Hintergrundbilds ist.

Wenn ein einzelnes `<repeat-style>`-Schlüsselwort angegeben wird, ist der Wert eine Kurzform für die folgende Syntax mit zwei Werten:

| Einzelner Wert | Entsprechung mit zwei Werten |
| -------------- | ---------------------------- |
| `repeat-x`     | `repeat no-repeat`           |
| `repeat-y`     | `no-repeat repeat`           |
| `repeat`       | `repeat repeat`              |
| `space`        | `space space`                |
| `round`        | `round round`                |
| `no-repeat`    | `no-repeat no-repeat`        |

## Beschreibung

Die Eigenschaft akzeptiert eine durch Kommas getrennte Liste aus jeweils zwei [`<repeat-style>`](#werte)-Schlüsselwörtern oder einem Schlüsselwort als Kurzform für zwei Werte. Werden zwei Werte angegeben, bestimmt der erste das horizontale und der zweite das vertikale Wiederholungsverhalten. Mit den Eigenschaftswerten lässt sich festlegen, dass ein Bild nur horizontal, nur vertikal oder gar nicht wiederholt wird.

Der Standardwert ist `repeat repeat`. Dabei behält das Hintergrundbild sein ursprüngliches {{Glossary("aspect_ratio", "Seitenverhältnis")}} bei und wird horizontal und vertikal wiederholt, bis der gesamte Hintergrund-Zeichenbereich abgedeckt ist. Bilder an den Rändern werden auf die Größe des Elements zugeschnitten. Welche Ränder betroffen sind, hängt vom Wert der entsprechenden Eigenschaft {{cssxref("background-position")}} ab. Wie oft das Bild wiederholt und wie stark es an den Rändern abgeschnitten wird, hängt von der Größe des Hintergrund-Zeichenbereichs und dem entsprechenden Wert von {{cssxref("background-size")}} ab.

Die wiederholten Bilder können in gleichmäßigen Abständen angeordnet werden, sodass sie ihr Seitenverhältnis beibehalten und nicht abgeschnitten werden. Bei `space` bleiben Bereiche ohne Hintergrundbild, wenn der Hintergrund-Zeichenbereich ein anderes Seitenverhältnis als das Bild hat oder seine Abmessungen in einer der beiden Richtungen kein Vielfaches der jeweiligen Hintergrundbildgröße sind.

Alternativ kann das wiederholte Hintergrundbild gestreckt werden, um den gesamten Bereich ohne Abschneiden abzudecken. Bei `round` wird das wiederholte Bild gestreckt, um den verfügbaren Platz auszufüllen, bis Platz für eine weitere Wiederholung vorhanden ist, sofern sich das Seitenverhältnis des Hintergrundbilds von dem des Zeichenbereichs unterscheidet. Angenommen, das Hintergrundbild ist 100px × 100px groß und der Hintergrund-Zeichenbereich 1099px × 750px: Das Bild wird horizontal 10-mal und vertikal 7-mal wiederholt, insgesamt also 70-mal. Jedes Bild wird dabei in beide Richtungen auf 109,9px × 105px gestreckt. Dadurch ändert sich sein Seitenverhältnis, und es kann verzerrt werden. Erhöht sich die Breite des Zeichenbereichs um 1px auf 1100px, passt horizontal ein elftes Bild hinein. Insgesamt ergeben sich dann 77 Wiederholungen; jedes Bild wird mit einer Breite von 100px und einer Höhe von 105px gezeichnet und somit nur vertikal gestreckt.

## Formale Definition

{{cssinfo}}

## Formale Syntax

{{csssyntax}}

## Beispiele

### `background-repeat` festlegen

#### HTML

```html
<ol>
  <li>
    no-repeat
    <div class="one"></div>
  </li>
  <li>
    repeat
    <div class="two"></div>
  </li>
  <li>
    repeat-x
    <div class="three"></div>
  </li>
  <li>
    repeat-y
    <div class="four"></div>
  </li>
  <li>
    space
    <div class="five"></div>
  </li>
  <li>
    round
    <div class="six"></div>
  </li>
  <li>
    repeat-x, repeat-y (multiple images)
    <div class="seven"></div>
  </li>
</ol>
```

#### CSS

```css
/* Shared for all DIVS in example */
ol,
li {
  margin: 0;
  padding: 0;
}
li {
  margin-bottom: 12px;
}
div {
  background-image: url("star-solid.gif");
  width: 160px;
  height: 70px;
}

/* Background repeats */
.one {
  background-repeat: no-repeat;
}
.two {
  background-repeat: repeat;
}
.three {
  background-repeat: repeat-x;
}
.four {
  background-repeat: repeat-y;
}
.five {
  background-repeat: space;
}
.six {
  background-repeat: round;
}

/* Multiple images */
.seven {
  background-image:
    url("star-solid.gif"), url("/shared-assets/images/examples/favicon32.png");
  background-repeat: repeat-x, repeat-y;
  height: 144px;
}
```

#### Ergebnis

In diesem Beispiel wird jedem Listenelement ein anderer Wert für `background-repeat` zugewiesen.

{{EmbedLiveSample('Setting_background-repeat', 240, 560)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Die anderen Komponenten der Kurzform-Eigenschaft {{cssxref("background")}}: {{cssxref("background-attachment")}}, {{cssxref("background-clip")}}, {{cssxref("background-color")}}, {{cssxref("background-image")}}, {{cssxref("background-origin")}}, {{cssxref("background-position")}} ({{cssxref("background-position-x")}} und {{cssxref("background-position-y")}}) sowie {{cssxref("background-size")}}
- [Mehrere Hintergründe verwenden](/de/docs/Web/CSS/Guides/Backgrounds_and_borders/Using_multiple_backgrounds)
- Das Modul [CSS-Hintergründe und -Rahmen](/de/docs/Web/CSS/Guides/Backgrounds_and_borders)
- [Seitenverhältnisse verstehen](/de/docs/Web/CSS/Guides/Box_sizing/Aspect_ratios)
