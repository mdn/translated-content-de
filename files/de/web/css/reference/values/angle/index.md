---
title: CSS-Typ `<angle>`
short-title: <angle>
slug: Web/CSS/Reference/Values/angle
l10n:
  sourceCommit: dbcc29355d6ccaeeb387f70408ab77526a372877
---

Der **`<angle>`**-[CSS](/de/docs/Web/CSS)-[Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) repräsentiert einen Winkelwert in Grad, Neugrad, Radiant oder Umdrehungen.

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

## Zugehörige Eigenschaften, Funktionen und At-Regel-Deskriptoren

Dieser Datentyp wird in Werten der folgenden CSS-Eigenschaften akzeptiert:

- {{cssxref("font")}}
- {{cssxref("font-style")}}
- {{cssxref("image-orientation")}}
- {{cssxref("offset")}}
- {{cssxref("offset-rotate")}}
- {{cssxref("rotate")}}

Dieser Datentyp wird auch als Parameter der folgenden CSS-Funktionen akzeptiert:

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

Dieser Datentyp wird auch in den Werten des folgenden CSS-At-Regel-Deskriptors akzeptiert:

- {{cssxref("@font-face/font-style", "@font-face { font-style }")}}

## Syntax

Winkelwerte sind `<dimension>`-Werte, die durch einen der folgenden [Einheitentypen](/de/docs/Web/CSS/Guides/Values_and_units) gekennzeichnet sind:

- `deg`
  - : Repräsentiert einen Winkel in [Grad](https://en.wikipedia.org/wiki/Degree_%28angle%29). Ein Vollkreis entspricht `360deg`.
- `grad`
  - : Repräsentiert einen Winkel in [Neugrad](https://en.wikipedia.org/wiki/Gradian). Ein Vollkreis entspricht `400grad`.
- `rad`
  - : Repräsentiert einen Winkel im [Bogenmaß](https://en.wikipedia.org/wiki/Radian). Ein Vollkreis entspricht 2π Radiant, also ungefähr `6.2832rad`. Dabei entspricht `1rad` einem Winkel von 180/π Grad.
- `turn`
  - : Repräsentiert einen Winkel als Anzahl von Umdrehungen. Ein Vollkreis entspricht `1turn`.

## Beschreibung

Der Datentyp `<angle>` besteht aus einem {{cssxref("&lt;number&gt;")}}, gefolgt von einer der unten aufgeführten Einheiten. Wie bei allen Dimensionswerten steht zwischen der Einheit und der Zahl kein Leerzeichen.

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

Auch wenn bei einigen älteren Verwendungen eine einheitslose `0` akzeptiert wird, sollten Sie bei Nullwerten immer eine Einheit angeben, beispielsweise `0deg`, `0grad`, `0rad` oder `0turn`.

Optional kann dem Winkel ein einzelnes `+`- oder `-`-Zeichen vorangestellt werden. Positive Zahlen repräsentieren Winkel im Uhrzeigersinn, negative Zahlen Winkel gegen den Uhrzeigersinn. Winkel können durch verschiedene Werte dargestellt werden, die im Allgemeinen gleichwertig sind. Beispielsweise entspricht `90deg` dem Wert `-270deg`, und `1turn` entspricht `4turn`. Bei Animationen oder Übergängen von `<angle>`-Werten können solche Werte jedoch sehr unterschiedliche Effekte erzeugen. Zwischen zwei Werten von `90deg` findet beispielsweise kein Übergang statt, während eine Animation zwischen den im Allgemeinen gleichwertigen Werten `90deg` und `-270deg` eine vollständige Umdrehung erzeugt.

## Beispiele

### Einen rechten Winkel im Uhrzeigersinn festlegen

<table class="standard-table">
  <tbody>
    <tr>
      <td><img class="default internal" src="angle90.png" alt="Ein Diagramm, das eine Drehung um 90 Grad im Uhrzeigersinn entlang eines Kreises zeigt, vom obersten zum äußersten rechten Punkt." /></td>
      <td><code>90deg = 100grad = 0.25turn ≈ 1.5708rad</code></td>
    </tr>
  </tbody>
</table>

### Einen gestreckten Winkel festlegen

<table class="standard-table">
  <tbody>
    <tr>
      <td><img class="default internal" src="angle180.png" alt="Ein Diagramm, das eine Drehung um 180 Grad im Uhrzeigersinn entlang eines Kreises zeigt, vom obersten zum untersten Punkt." /></td>
      <td><code>180deg = 200grad = 0.5turn ≈ 3.1416rad</code></td>
    </tr>
  </tbody>
</table>

### Einen rechten Winkel gegen den Uhrzeigersinn festlegen

<table class="standard-table">
  <tbody>
    <tr>
      <td><img class="default internal" src="angleminus90.png" alt="Ein Diagramm, das eine Drehung um 90 Grad gegen den Uhrzeigersinn entlang eines Kreises zeigt, vom obersten zum äußersten linken Punkt." /></td>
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
- [CSS-Verläufe verwenden](/de/docs/Web/CSS/Guides/Images/Using_gradients)
- CSS-Rotationstransformationen: [`rotate()`](/de/docs/Web/CSS/Reference/Values/transform-function/rotate), [`rotate3d()`](/de/docs/Web/CSS/Reference/Values/transform-function/rotate3d), [`rotateX()`](/de/docs/Web/CSS/Reference/Values/transform-function/rotateX), [`rotateY()`](/de/docs/Web/CSS/Reference/Values/transform-function/rotateY) und [`rotateZ()`](/de/docs/Web/CSS/Reference/Values/transform-function/rotateZ)
- [CSS-Transformationen verwenden](/de/docs/Web/CSS/Guides/Transforms/Using)
- Das Modul [CSS-Transformationen](/de/docs/Web/CSS/Guides/Transforms)
- Das Modul [CSS-Werte und -Einheiten](/de/docs/Web/CSS/Guides/Values_and_units)
