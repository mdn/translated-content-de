---
title: "`background-position` CSS property"
short-title: background-position
slug: Web/CSS/Reference/Properties/background-position
l10n:
  sourceCommit: c9bd79b922249ab12372c2aaba4effbe7caf12ad
---

Die [CSS](/de/docs/Web/CSS)-Eigenschaft **`background-position`** legt die Ausgangsposition für jedes Hintergrundbild fest.

{{InteractiveExample("CSS Demo: background-position")}}

```css interactive-example-choice
background-position: top;
```

```css interactive-example-choice
background-position: left;
```

```css interactive-example-choice
background-position: center;
```

```css interactive-example-choice
background-position: 25% 75%;
```

```css interactive-example-choice
background-position: bottom 50px right 100px;
```

```css interactive-example-choice
background-position: right 35% bottom 45%;
```

```html interactive-example
<section class="display-block" id="default-example">
  <div class="transition-all" id="example-element"></div>
</section>
```

```css interactive-example
#example-element {
  background-color: navajowhite;
  background-image: url("/shared-assets/images/examples/star.png");
  background-repeat: no-repeat;
  height: 100%;
}
```

## Syntax

```css
/* Keyword values */
background-position: top;
background-position: bottom;
background-position: left;
background-position: right;
background-position: center;

/* <percentage> values */
background-position: 25% 75%;

/* <length> values */
background-position: 0 0;
background-position: 1cm 2cm;
background-position: 10ch 8em;

/* Multiple images */
background-position:
  0 0,
  center;

/* Edge offsets values */
background-position: bottom 10px right 20px;
background-position: right 3em bottom 10px;
background-position: bottom 10px right;
background-position: top right 10px;

/* Global values */
background-position: inherit;
background-position: initial;
background-position: revert;
background-position: revert-layer;
background-position: unset;
```

### Werte

Diese Eigenschaft wird durch einen oder mehrere durch Kommas getrennte `<position>`-Werte angegeben:

- `<position>`
  - : Ein {{cssxref("&lt;position&gt;")}}. Eine zweidimensionale Koordinate aus einem oder zwei Versatzwerten und optional einer oder zwei Seiten, auf die sich der Versatz bezieht. Sie legt eine Position relativ zu den Kanten der Box eines Elements fest.

## Beschreibung

Die Eigenschaft `background-position` legt die Ausgangsposition für jedes Hintergrundbild fest. Die Position ist relativ zu dem durch {{cssxref("background-origin")}} festgelegten Positionierungsbereich.

Der Wert wird als Liste von durch Kommas getrennten Bildpositionen angegeben. Jede Bildposition wird durch einen bis vier Werte definiert. Werden zwei Werte verwendet, die keine Schlüsselwörter sind, gibt der erste die horizontale und der zweite die vertikale Position an. Wird nur ein Wert angegeben, wird für den zweiten Wert `center` angenommen. Werden drei oder vier Werte verwendet, geben die Längen- oder Prozentwerte den Versatz für die jeweils vorangehenden Schlüsselwörter an.

- Syntax mit einem Wert
  - : Der Wert kann Folgendes sein:
    - Das Schlüsselwort `center`, das das Bild zentriert.
    - Eines der Schlüsselwörter `top`, `left`, `bottom` oder `right`. Es gibt die Kante an, an der das Bild platziert wird. Für die andere Dimension wird 50 % angenommen, sodass das Bild mittig an der angegebenen Kante platziert wird.
    - Ein {{cssxref("&lt;length&gt;")}}- oder {{cssxref("&lt;percentage&gt;")}}-Wert. Er gibt die X-Koordinate relativ zur linken Kante an; die Y-Koordinate wird auf 50 % gesetzt.

- Syntax mit zwei Werten
  - : Ein Wert definiert X, der andere Y. Jeder Wert kann Folgendes sein:
    - Eines der Schlüsselwörter `top`, `left`, `bottom` oder `right`. Wird `left` oder `right` angegeben, definiert dieses Schlüsselwort X und der andere Wert Y. Wird `top` oder `bottom` angegeben, definiert dieses Schlüsselwort Y und der andere Wert X.
    - Ein {{cssxref("&lt;length&gt;")}}- oder {{cssxref("&lt;percentage&gt;")}}-Wert. Ist der andere Wert `left` oder `right`, definiert dieser Wert Y relativ zur oberen Kante. Ist der andere Wert `top` oder `bottom`, definiert dieser Wert X relativ zur linken Kante. Sind beide Werte `<length>`- oder `<percentage>`-Werte, definiert der erste X und der zweite Y.
    - Beachten Sie: Ist ein Wert `top` oder `bottom`, darf der andere nicht ebenfalls `top` oder `bottom` sein. Ist ein Wert `left` oder `right`, darf der andere nicht ebenfalls `left` oder `right` sein. Daher sind beispielsweise `top top` und `left right` ungültig.
    - Reihenfolge: Bei zwei Schlüsselwörtern ist die Reihenfolge unerheblich, da der Browser sie umordnen kann. `top left` und `left top` führen zum selben Ergebnis. Wird ein {{cssxref("&lt;length&gt;")}}- oder {{cssxref("&lt;percentage&gt;")}}-Wert mit einem Schlüsselwort kombiniert, ist die Reihenfolge wichtig: Der Wert für X muss vor dem Wert für Y stehen. Beispielsweise ist `right 20px` gültig, `20px right` dagegen ungültig. `left 20%` und `20% bottom` sind gültig, da die X- und Y-Werte eindeutig bestimmt und korrekt angeordnet sind.
    - Der Standardwert ist `left top` beziehungsweise `0% 0%`.

- Syntax mit drei Werten
  - : Zwei Werte sind Schlüsselwörter; der dritte gibt den Versatz für den vorangehenden Wert an:
    - Der erste Wert ist eines der Schlüsselwörter `top`, `left`, `bottom`, `right` oder `center`. Steht hier `left` oder `right`, definiert es X. Steht hier `top` oder `bottom`, definiert es Y und das andere Schlüsselwort X.
    - Steht der {{cssxref("&lt;length&gt;")}}- oder {{cssxref("&lt;percentage&gt;")}}-Wert an zweiter Stelle, gibt er den Versatz für den ersten Wert an. Steht er an dritter Stelle, gibt er den Versatz für den zweiten Wert an.
    - Der einzige Längen- oder Prozentwert gibt den Versatz für das vorangehende Schlüsselwort an. Die Kombination aus einem Schlüsselwort und zwei {{cssxref("&lt;length&gt;")}}- oder {{cssxref("&lt;percentage&gt;")}}-Werten ist ungültig.

- Syntax mit vier Werten
  - : Der erste und der dritte Wert sind Schlüsselwörter, die X und Y definieren. Der zweite und der vierte Wert geben den Versatz für das jeweils vorangehende Schlüsselwort an:
    - Der erste und der dritte Wert sind jeweils eines der Schlüsselwörter `top`, `left`, `bottom` oder `right`. Ist der erste Wert `left` oder `right`, definiert er X und das andere Schlüsselwort Y. Ist der erste Wert `top` oder `bottom`, definiert er Y und das andere Schlüsselwort X.
    - Der zweite und der vierte Wert sind {{cssxref("&lt;length&gt;")}}- oder {{cssxref("&lt;percentage&gt;")}}-Werte. Der zweite Wert gibt den Versatz für das erste Schlüsselwort an, der vierte den Versatz für das zweite.

### Prozentangaben

Der prozentuale Positionsversatz eines Hintergrundbilds bezieht sich auf den Container. Ein Wert von 0 % bedeutet, dass die linke beziehungsweise obere Kante des Hintergrundbilds an der entsprechenden Kante des Containers ausgerichtet ist: Die 0-%-Markierung des Bilds liegt auf der 0-%-Markierung des Containers. Ein Wert von 100 % bedeutet, dass die _rechte_ beziehungsweise _untere_ Kante des Hintergrundbilds an der entsprechenden Kante des Containers ausgerichtet ist: Die 100-%-Markierung des Bilds liegt auf der 100-%-Markierung des Containers. Ein Wert von 50 % zentriert das Hintergrundbild daher horizontal beziehungsweise vertikal, da die 50-%-Markierung des Bilds auf der 50-%-Markierung des Containers liegt. Entsprechend bedeutet `background-position: 25% 75%`, dass der Punkt im Bild, der 25 % vom linken und 75 % vom oberen Bildrand entfernt ist, an dem Punkt im Container platziert wird, der 25 % vom linken und 75 % vom oberen Containerrand entfernt ist.

Im Wesentlichen wird die Abmessung des Hintergrundbilds von der entsprechenden Abmessung des Containers _abgezogen_. Ein Prozentsatz des Ergebnisses wird dann als direkter Versatz von der linken beziehungsweise oberen Kante verwendet.

```plain
(container width - image width) * (position x%) = (x offset value)
(container height - image height) * (position y%) = (y offset value)
```

Nehmen wir als Beispiel die X-Achse: Ein 300px breites Bild wird in einem 100px breiten Container verwendet, wobei `background-size` auf auto gesetzt ist:

```plain
100px - 300px = -200px (container & image difference)
```

Für Positionswerte von -25 %, 0 %, 50 %, 100 % und 125 % ergeben sich damit folgende Versatzwerte zwischen Bild- und Containerkante:

```plain
-200px * -25% = 50px
-200px * 0% = 0px
-200px * 50% = -100px
-200px * 100% = -200px
-200px * 125% = -250px
```

Mit diesen Werten ist die **linke Kante** des **Bilds** gegenüber der **linken Kante** des **Containers** wie folgt verschoben:

- \+ 50px (die linke Bildkante liegt in der Mitte des 100 Pixel breiten Containers)
- 0px (die linke Bildkante fällt mit der linken Containerkante zusammen)
- \-100px (die linke Bildkante liegt 100px links vom Container; in diesem Beispiel ist dadurch der mittlere, 100px breite Bildbereich im Container zentriert)
- \-200px (die linke Bildkante liegt 200px links vom Container; in diesem Beispiel fällt dadurch die rechte Bildkante mit der rechten Containerkante zusammen)
- \-250px (die linke Bildkante liegt 250px links vom Container; in diesem Beispiel liegt dadurch die rechte Kante des 300px breiten Bilds in der Mitte des Containers)

Wenn `background-size` auf einer Achse der Containergröße entspricht, hat eine _prozentuale_ Positionsangabe für diese Achse keine Wirkung, da die Differenz zwischen Container- und Bildgröße null ist. Verwenden Sie in diesem Fall absolute Werte für den Versatz.

## Formale Definition

{{cssinfo}}

## Formale Syntax

{{csssyntax}}

## Beispiele

### Hintergrundbilder positionieren

In jedem dieser drei Beispiele wird mit der Eigenschaft {{cssxref("background")}} ein gelbes, rechteckiges Element mit einem Sternbild erstellt. Der Stern befindet sich jeweils an einer anderen Position. Das dritte Beispiel zeigt, wie Sie innerhalb eines Elements Positionen für zwei verschiedene Hintergrundbilder angeben.

#### HTML

```html
<div class="example-one">Example One</div>
<div class="example-two">Example Two</div>
<div class="example-three">Example Three</div>
```

#### CSS

```css
/* Shared among all <div>s */
div {
  background-color: #ffee99;
  background-repeat: no-repeat;
  width: 300px;
  height: 80px;
  margin-bottom: 12px;
}

/* These examples use the `background` shorthand property */
.example-one {
  background: url("star-transparent.gif") #ffee99 2.5cm bottom no-repeat;
}
.example-two {
  background: url("star-transparent.gif") #ffee99 left 4em bottom 1em no-repeat;
}

/* Multiple background images: Each image is matched with the
   corresponding position, from first specified to last. */
.example-three {
  background-image: url("star-transparent.gif"), url("cat-front.png");
  background-position:
    0px 0px,
    right 3em bottom 2em;
}
```

#### Ergebnis

{{EmbedLiveSample('Positioning_background_images', 420, 200)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Mehrere Hintergründe verwenden](/de/docs/Web/CSS/Guides/Backgrounds_and_borders/Using_multiple_backgrounds)
- {{cssxref("transform-origin")}}
