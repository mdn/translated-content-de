---
title: CSS-Funktion `superellipse()`
short-title: superellipse()
slug: Web/CSS/Reference/Values/superellipse
l10n:
  sourceCommit: 54134480731aef3ceae9145dc52010ec6007704e
---

Die [CSS](/de/docs/Web/CSS)-[Funktion](/de/docs/Web/CSS/Reference/Values/Functions) **`superellipse()`** definiert die Krümmung einer Ellipse. Sie wird verwendet, um [Eckenformen](/de/docs/Web/CSS/Reference/Properties/corner-shape) entweder direkt oder über Schlüsselwörter von {{cssxref("&lt;corner-shape-value>")}} anzugeben.

## Syntax

```css
superellipse(infinity)
superellipse(4)
superellipse(1.7)
superellipse(0)
superellipse(-2.8)
superellipse(-3)
superellipse(-infinity)
```

### Parameter

- {{cssxref("&lt;number>")}}
  - : Eine Zahl im Bereich von `-infinity` bis `infinity`, einschließlich der Grenzen.

### Rückgabewert

Eine Superellipsenform.

## Beschreibung

Die Funktion `superellipse()` gibt eine Superellipsenform zurück, die zur Angabe von {{cssxref("corner-shape")}}-Werten verwendet wird. Eine Superellipse ist eine geschlossene, symmetrische Kurvenform zwischen einem Rechteck und einer Ellipse. Sie ähnelt einer Ellipse, bei der die geometrischen Eigenschaften ihrer beiden Achsen erhalten bleiben.

Die Superellipsenform wird anhand einer abgewandelten Ellipsengleichung berechnet. Die folgende Gleichung definiert eine Ellipse mit Mittelpunkt im Ursprung:

<math display="block">
  <mfrac>
    <msup>
      <mi>x</mi>
      <mn>2</mn>
    </msup>
    <msup>
      <mi>a</mi>
      <mn>2</mn>
    </msup>
  </mfrac>
  <mo>+</mo>
  <mfrac>
    <msup>
      <mi>y</mi>
      <mn>2</mn>
    </msup>
    <msup>
      <mi>b</mi>
      <mn>2</mn>
    </msup>
  </mfrac>
    <mo>=</mo>
    <mn>1</mn>
  </math>

Die Variablen `a` und `b` bezeichnen die Radien der Ellipse, während die Koordinaten `x` und `y` Punkte auf dem Umfang der Ellipse beschreiben.

Ein Kreis ist eine Ellipse, deren Radien – `a` und `b` in der vorherigen Gleichung – gleich lang sind. Wenn sowohl `a` als auch `b` gleich `r` sind, lässt sich die Gleichung für einen Kreis wie folgt schreiben:

<math display="block">
  <mrow>
    <msup>
      <mi>x</mi>
      <mn>2</mn>
    </msup>
    <mo>+</mo>
    <msup>
      <mi>y</mi>
      <mn>2</mn>
    </msup>
    <mo>=</mo>
    <msup>
      <mi>r</mi>
      <mn>2</mn>
    </msup>
  </mrow>
</math>

In dieser Gleichung sind `x` und `y` die Koordinaten von Punkten auf dem Kreisumfang, und `r` ist der Radius des Kreises, dessen Mittelpunkt bei `(0, 0)` liegt. Eine Ellipse entsteht, indem eine Kreisform entlang der `x`- und/oder `y`-Achse skaliert wird.

Eine Superellipsenform entsteht, indem der Exponent `2` jeweils durch 2<sup>K</sup> ersetzt wird. Dabei ist `K` das an die Funktion `superellipse()` übergebene Argument, das die Krümmung der Ellipse verändert:

<math display="block">
  <mrow>
    <msup>
      <mi>x</mi>
      <msup>
        <mn>2</mn>
        <mi>K</mi>
      </msup>
    </msup>
    <mo>+</mo>
    <msup>
      <mi>y</mi>
      <msup>
        <mn>2</mn>
        <mi>K</mi>
      </msup>
    </msup>
    <mo>=</mo>
    <mn>1</mn>
  </mrow>
</math>

Das folgende Diagramm veranschaulicht verschiedene `superellipse()`-Werte für die obere rechte Ecke eines Containers: `infinity`, `1`, `0`, `-1` und `-infinity`:

![Liniendiagramm der Ellipsen, die mit den nachfolgend beschriebenen unterschiedlichen K-Werten entstehen](superellipse-param.svg)

- Ein `K`-Wert von `0` erzeugt eine gerade Linie. Mit diesem Wert lassen sich abgeschrägte Ecken erstellen. Er entspricht dem Schlüsselwort `bevel` von {{cssxref("&lt;corner-shape-value>")}}.
- Ein `K`-Wert von `1` erzeugt eine gewöhnliche Ellipse und entspricht dem Schlüsselwort `round`.
- Ein `K`-Wert von `>1` lässt die Ellipsenform rechteckiger werden; `2` entspricht dem Schlüsselwort `squircle`.
- Ein `K`-Wert von `infinity` erzeugt ein perfektes Quadrat und entspricht dem Schlüsselwort `square`. Allerdings sind `K`-Werte ab `10` visuell praktisch nicht mehr von einem Quadrat zu unterscheiden.
- Negative `K`-Werte erzeugen eine konkave Kurve und damit nach innen gekrümmte oder „ausgehöhlte“ Eckenformen. Ein `K`-Wert von `-1` entspricht dem Schlüsselwort `scoop`, `-infinity` dem Schlüsselwort `notch`.

Eine Superellipse mit einem negativen oder positiven Wert erscheint symmetrisch zu einer Superellipse mit dem jeweils entgegengesetzten Wert.

> [!NOTE]
> Für einen bestimmten übergebenen `K`-Parameterwert liefert die Funktion `superellipse()` immer denselben Rückgabewert. Wird dieser Wert auf zwei Elemente angewendet, kann die Eckenform dennoch unterschiedlich aussehen, wenn sich die Größe der Box oder die {{cssxref("border-radius")}}-Werte unterscheiden.

## Formale Syntax

{{CSSSyntax}}

## Beispiele

### Vergleich von `superellipse()`-Werten

In diesem Beispiel können Sie mit zwei [`<input type="range">`](/de/docs/Web/HTML/Reference/Elements/input/range)-Schiebereglern verschiedene `superellipse()`-Werte für `corner-shape` und verschiedene {{cssxref("border-radius")}}-Werte durchlaufen und deren Auswirkungen auf einen Container vergleichen. Der Code ist der Kürze halber ausgeblendet. Eine vollständige Erklärung zum [Vergleich von Superellipsenwerten](/de/docs/Web/CSS/Reference/Properties/corner-shape#superellipse_value_comparison) finden Sie auf der Referenzseite zu {{cssxref("corner-shape")}}.

```html hidden live-sample___value-comparison
<form>
  <div>
    <label for="superellipse-slider">Choose a superellipse() value:</label>
    <input
      type="range"
      id="superellipse-slider"
      min="-5"
      value="0"
      max="5"
      step="0.1" />
  </div>
  <div>
    <label for="radius-slider">Choose a border-radius value:</label>
    <input type="range" id="radius-slider" min="0" value="45" max="90" />
  </div>
</form>
<section></section>
```

```css hidden live-sample___value-comparison
html {
  font-family: "Helvetica", "Arial", sans-serif;
}

body {
  width: fit-content;
  margin: 20px auto;
}

section {
  display: flex;
  justify-content: center;
  align-items: center;
  flex: 100%;
  margin-top: 20px;
}

form div {
  margin-top: 5px;
  display: flex;
}

section {
  width: 100%;
  height: 180px;
  background-color: orange;
  background-image: linear-gradient(
    to bottom,
    rgb(255 255 255 / 0),
    rgb(255 255 255 / 0.5)
  );
}

section {
  box-shadow: 1px 1px 3px gray;
}
```

```js hidden live-sample___value-comparison
const rectangle = document.querySelector("section");
const superEllipseRange = document.getElementById("superellipse-slider");
const borderRadiusRange = document.getElementById("radius-slider");

function setCorners() {
  const seValue = `superellipse(${superEllipseRange.value})`;
  rectangle.style.cornerShape = seValue;
  const brValue = `${borderRadiusRange.value}px`;
  rectangle.style.borderRadius = brValue;
  rectangle.innerHTML = `<div><code>corner-shape: ${seValue};</code><br><code>border-radius: ${brValue};</code></div>`;
}

superEllipseRange.addEventListener("input", setCorners);
borderRadiusRange.addEventListener("input", setCorners);
setCorners();
```

{{EmbedLiveSample("value-comparison", "100%", "300")}}

> [!NOTE]
> Siehe auch das Beispiel zum [Vergleich von `<corner-shape-value>`-Werten](/de/docs/Web/CSS/Reference/Values/corner-shape-value#corner-shape-value_value_comparison).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("corner-shape")}}
- {{cssxref("&lt;corner-shape-value>")}}
- Modul [CSS-Rahmen und Box-Dekorationen](/de/docs/Web/CSS/Guides/Borders_and_box_decorations)
