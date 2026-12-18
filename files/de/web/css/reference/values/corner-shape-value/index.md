---
title: CSS-Typ `<corner-shape-value>`
short-title: <corner-shape-value>
slug: Web/CSS/Reference/Values/corner-shape-value
l10n:
  sourceCommit: 54134480731aef3ceae9145dc52010ec6007704e
---

Der [CSS](/de/docs/Web/CSS)-[Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) **`<corner-shape-value>`** beschreibt die Form einer Containerecke. Er wird von der Kurzschreibweise {{cssxref("corner-shape")}} und ihren [zugehörigen Eigenschaften](/de/docs/Web/CSS/Reference/Properties/corner-shape#constituent_properties) verwendet, um die Form der betroffenen Containerecken festzulegen.

## Syntax

Der Datentyp `<corner-shape-value>` kann eine {{cssxref("superellipse()")}}-Funktion annehmen, die eine benutzerdefinierte Form definiert, oder einen von sechs Schlüsselwortwerten, die häufig verwendete `superellipse()`-Werte beschreiben.

### Werte

- {{cssxref("superellipse()")}}
  - : Definiert eine benutzerdefinierte Superellipsenform für eine Ecke. Ein negativer Parameter erzeugt eine nach innen gewölbte, konkave Kurve, während ein positiver Parameter eine nach außen gewölbte, konvexe Kurve erzeugt.
- Schlüsselwörter
  - : Die folgenden Schlüsselwortwerte sind verfügbar:
    - `bevel`
      - : Definiert eine gerade, diagonale Ecke, die weder konvex noch konkav ist. Das Schlüsselwort `bevel` entspricht `superellipse(0)`.
    - `notch`
      - : Definiert eine konkave, rechtwinklige Ecke. Das Schlüsselwort `notch` entspricht `superellipse(-infinity)`.
    - `round`
      - : Definiert eine gewöhnliche konvexe Ellipse. Dies ist die standardmäßige abgerundete Ecke, die {{cssxref("border-radius")}} ohne angewendetes `corner-shape` erzeugt. Das Schlüsselwort `round` entspricht `superellipse(1)`. Dies ist der Standardwert (Initialwert) für alle `corner-shape`-Eigenschaften.
    - `scoop`
      - : Definiert eine gewöhnliche konkave Ellipse. Das Schlüsselwort `scoop` entspricht `superellipse(-1)`.
    - `square`
      - : Definiert eine konvexe, rechtwinklige Ecke. Dies ist die standardmäßige Eckenform, wenn kein `border-radius` angewendet wird (oder `border-radius: 0` festgelegt ist). Das Schlüsselwort `square` entspricht `superellipse(infinity)`.
    - `squircle`
      - : Definiert ein „Squircle“, eine konvexe Kurve zwischen `round` und `square`. Das Schlüsselwort `squircle` entspricht `superellipse(2)`.

> [!NOTE]
> Sie können fließend zwischen verschiedenen `superellipse()`-Werten und zwischen verschiedenen Schlüsselwörtern für Eckenformen animieren, da die Animation zwischen ihren jeweiligen `superellipse()`-Entsprechungen interpoliert.

## Formale Syntax

{{csssyntax}}

## Beispiele

### Vergleich von `<corner-shape-value>`-Werten

In diesem Beispiel gibt es ein Dropdown-Menü, mit dem Sie verschiedene `<corner-shape-value>`-Werte auswählen können, sowie einen Schieberegler, der den {{cssxref("border-radius")}} des Containers aktualisiert. So lassen sich die Auswirkungen der verschiedenen Schlüsselwörter und `superellipse()`-Parameterwerte veranschaulichen.

Die Eigenschaft `corner-shape` definiert die Form der Ecken der Box, während die Eigenschaft `border-radius` den Bereich festlegt, auf den die Form angewendet wird. Der Code ist der Kürze halber ausgeblendet. Eine [ausführliche Erläuterung der `corner-shape`-Werte](/de/docs/Web/CSS/Reference/Properties/corner-shape#comparing_corner-shape_values) und weitere Beispiele finden Sie auf der Referenzseite zu {{cssxref("corner-shape")}}.

```html hidden live-sample___value-comparison
<form>
  <div>
    <label for="corner-shape-choice">Choose a corner-shape value:</label>
    <select id="corner-shape-choice">
      <optgroup label="Keywords">
        <option value="square">square | superellipse(infinity)</option>
        <option selected value="squircle">squircle | superellipse(2)</option>
        <option value="round">round | superellipse(1)</option>
        <option value="bevel">bevel | superellipse(0)</option>
        <option value="scoop">scoop | superellipse(-1)</option>
        <option value="notch">notch | superellipse(-infinity)</option>
      </optgroup>
      <optgroup label="Functions">
        <option>superellipse(3)</option>
        <option>superellipse(1.5)</option>
        <option>superellipse(0.5)</option>
        <option>superellipse(-0.5)</option>
        <option>superellipse(-1.5)</option>
        <option>superellipse(-3)</option>
      </optgroup>
    </select>
  </div>
  <div>
    <label for="radius-slider">Choose a border-radius value:</label>
    <input
      type="range"
      id="radius-slider"
      min="0"
      value="45"
      max="90"
      step="1" />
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
  margin-top: 20px;
}

select {
  padding: 3px 5px;
}

form div:nth-of-type(2) {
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
const select = document.querySelector("select");
const range = document.getElementById("radius-slider");

function setCorners() {
  rectangle.style.cornerShape = select.value;
  const brValue = `${range.value}px`;
  rectangle.style.borderRadius = brValue;
  rectangle.innerHTML = `<div><code>corner-shape: ${select.value};</code><br><code>border-radius: ${brValue};</code></div>`;
}

select.addEventListener("change", setCorners);
range.addEventListener("input", setCorners);
setCorners();
```

{{EmbedLiveSample("value-comparison", "100%", "300")}}

> [!NOTE]
> Siehe auch das Beispiel zum [Vergleich von `superellipse()`-Funktionswerten](/de/docs/Web/CSS/Reference/Values/superellipse#superellipse_value_comparison).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("corner-shape")}}
- {{cssxref("border-radius")}}
- {{cssxref("superellipse()")}}
- Modul [CSS-Rahmen und Box-Dekorationen](/de/docs/Web/CSS/Guides/Borders_and_box_decorations)
