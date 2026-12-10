---
title: CSS-Typ `<angle>`
short-title: <angle>
slug: Web/CSS/Reference/Values/angle
l10n:
  sourceCommit: d5b923bd7b03aedd6a6e980ce8b5c9dd8a6dc712
---

Der **`<angle>`**-[Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) von [CSS](/de/docs/Web/CSS) stellt einen Winkelwert dar, der in Grad, Gon, Radiant oder Umdrehungen angegeben wird.

{{InteractiveExample("CSS Demo: &lt;angle&gt;")}}

```css interactive-example-choice
transform: rotate(45deg);
```

```css interactive-example-choice
transform: rotate(3.1416rad);
```

```css interactive-example-choice
transform: rotate(-50grad);
```

```css interactive-example-choice
transform: rotate(1.75turn);
```

```html interactive-example
<section class="default-example" id="default-example">
  <div class="transition-all" id="example-element">
    This box can rotate to different angles.
  </div>
</section>
```

```css interactive-example
#example-element {
  background-color: #0118f3;
  padding: 0.75em;
  width: 180px;
  height: 120px;
  color: white;
}
```

## Zugehörige Eigenschaften, Funktionen und At-Rule-Deskriptoren

Dieser Datentyp wird für Werte der folgenden CSS-Eigenschaften akzeptiert:

- {{cssxref("font")}}
- {{cssxref("font-style")}}
- {{cssxref("image-orientation")}}
- {{cssxref("offset")}}
- {{cssxref("offset-rotate")}}
- {{cssxref("rotate")}}

Dieser Datentyp wird auch als Parameter für die folgenden CSS-Funktionen akzeptiert:

- {{cssxref("conic-gradient()")}}
- {{cssxref("hsl()")}}
- {{cssxref("hue-rotate()")}}
- {{cssxref("hwb()")}}
- {{cssxref("lch()")}}
- {{cssxref("linear-gradient()")}}
- {{cssxref("oklch()")}}
- {{cssxref("ray()")}}
- {{cssxref("repeating-conic-gradient()")}}
- {{cssxref("repeating-linear-gradient()")}}
- {{cssxref("rotate()")}}
- {{cssxref("rotate3d()")}}
- {{cssxref("rotateX()")}}
- {{cssxref("rotateY()")}}
- {{cssxref("rotateZ()")}}
- {{cssxref("shape()")}}
- {{cssxref("skew()")}}
- {{cssxref("skewX()")}}
- {{cssxref("skewY()")}}

Dieser Datentyp wird auch für Werte des folgenden CSS-At-Rule-Deskriptors akzeptiert:

- {{cssxref("@font-face/font-style", "@font-face { font-style }")}}

## Syntax

Winkelwerte sind `<dimension>`-Werte mit einem der folgenden [Einheitentypen](/de/docs/Web/CSS/Guides/Values_and_units):

- `deg`
  - : Stellt einen Winkel in [Grad](https://en.wikipedia.org/wiki/Degree_%28angle%29) dar. Ein voller Kreis entspricht `360deg`.
- `grad`
  - : Stellt einen Winkel in [Gon](https://en.wikipedia.org/wiki/Gradian) dar. Ein voller Kreis entspricht `400grad`.
- `rad`
  - : Stellt einen Winkel im [Bogenmaß](https://en.wikipedia.org/wiki/Radian) dar. Ein voller Kreis entspricht 2π Radiant, also ungefähr `6.2832rad`. `1rad` entspricht 180/π Grad.
- `turn`
  - : Stellt einen Winkel als Anzahl von Umdrehungen dar. Ein voller Kreis entspricht `1turn`.

## Beschreibung

Der Datentyp `<angle>` besteht aus einem {{cssxref("&lt;number&gt;")}}, gefolgt von einer der unten aufgeführten Einheiten. Wie bei allen Dimensionswerten steht zwischen der Zahl und dem Einheitenkürzel kein Leerzeichen.

```css
/* Degrees */
0deg
14.23deg
360deg

/* Gradians */
0grad
-100grad
38.8grad
400grad

/* Radians */
0rad
1.0708rad
6.2832rad

/* Turns */
0turn
0.25turn
-1.2turn
1turn
```

Auch wenn bei einigen älteren Verwendungen eine `0` ohne Einheit akzeptiert wird, sollten Sie bei Nullwerten immer eine Einheit angeben, beispielsweise `0deg`, `0grad`, `0rad` oder `0turn`.

Optional kann dem Winkel ein einzelnes `+`- oder `-`-Zeichen vorangestellt werden. Positive Zahlen stehen für Winkel im Uhrzeigersinn, negative Zahlen für Winkel gegen den Uhrzeigersinn. Winkel können durch verschiedene, im Allgemeinen gleichwertige Werte dargestellt werden. Beispielsweise entspricht `90deg` dem Wert `-270deg`, und `1turn` entspricht `4turn`. Werden `<angle>`-Werte jedoch animiert oder mit einem Übergang versehen, können im Allgemeinen gleichwertige Werte sehr unterschiedliche Effekte erzeugen. Zwischen zwei Werten von `90deg` findet beispielsweise kein Übergang statt, während eine Animation zwischen den im Allgemeinen gleichwertigen Werten `90deg` und `-270deg` eine vollständige Drehung ausführt.

## Beispiele

### Einen rechten Winkel im Uhrzeigersinn festlegen

<table class="standard-table">
  <tbody>
    <tr>
      <td><img class="default internal" src="angle90.png" alt="Ein Diagramm, das eine Drehung um 90 Grad im Uhrzeigersinn entlang eines Kreises vom obersten zum äußersten rechten Punkt zeigt." /></td>
      <td><code>90deg = 100grad = 0.25turn ≈ 1.5708rad</code></td>
    </tr>
  </tbody>
</table>

### Einen gestreckten Winkel festlegen

<table class="standard-table">
  <tbody>
    <tr>
      <td><img class="default internal" src="angle180.png" alt="Ein Diagramm, das eine Drehung um 180 Grad im Uhrzeigersinn entlang eines Kreises vom obersten zum untersten Punkt zeigt." /></td>
      <td><code>180deg = 200grad = 0.5turn ≈ 3.1416rad</code></td>
    </tr>
  </tbody>
</table>

### Einen rechten Winkel gegen den Uhrzeigersinn festlegen

<table class="standard-table">
  <tbody>
    <tr>
      <td><img class="default internal" src="angleminus90.png" alt="Ein Diagramm, das eine Drehung um 90 Grad gegen den Uhrzeigersinn entlang eines Kreises vom obersten zum äußersten linken Punkt zeigt." /></td>
      <td><code>-90deg = -100grad = -0.25turn ≈ -1.5708rad</code></td>
    </tr>
  </tbody>
</table>

### Einen Nullwinkel festlegen

<table class="standard-table">
  <tbody>
    <tr>
      <td><img class="default internal" src="angle0.png" alt="Ein Diagramm, das eine Drehung um 0 Grad zeigt. Es findet keine Bewegung statt." /></td>
      <td><code>0deg = 0grad = 0turn = 0rad</code></td>
    </tr>
  </tbody>
</table>

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [CSS-Datentypen](/de/docs/Web/CSS/Reference/Values/Data_types)
- Der Typ {{cssxref("gradient")}}
- [CSS-Farbverläufe verwenden](/de/docs/Web/CSS/Guides/Images/Using_gradients)
- CSS-Drehtransformationen: [`rotate()`](/de/docs/Web/CSS/Reference/Values/transform-function/rotate), [`rotate3d()`](/de/docs/Web/CSS/Reference/Values/transform-function/rotate3d), [`rotateX()`](/de/docs/Web/CSS/Reference/Values/transform-function/rotateX), [`rotateY()`](/de/docs/Web/CSS/Reference/Values/transform-function/rotateY) und [`rotateZ()`](/de/docs/Web/CSS/Reference/Values/transform-function/rotateZ)
- [CSS-Transformationen verwenden](/de/docs/Web/CSS/Guides/Transforms/Using)
- Das Modul [CSS-Transformationen](/de/docs/Web/CSS/Guides/Transforms)
- Das Modul [CSS-Werte und -Einheiten](/de/docs/Web/CSS/Guides/Values_and_units)
