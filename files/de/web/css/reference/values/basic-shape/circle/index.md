---
title: "`circle()`-CSS-Funktion"
short-title: circle()
slug: Web/CSS/Reference/Values/basic-shape/circle
l10n:
  sourceCommit: fd1c7246843187a9f7c126991d18be6feb829267
---

Die **`circle()`**-[CSS](/de/docs/Web/CSS)-[Funktion](/de/docs/Web/CSS/Reference/Values/Functions) definiert einen Kreis anhand eines Radius und einer Position. Sie gehört zu den {{cssxref("basic-shape")}}-Datentypen.

{{InteractiveExample("CSS Demo: circle()")}}

```css interactive-example-choice
clip-path: circle(50px);
```

```css interactive-example-choice
clip-path: circle(6rem at right center);
```

```css interactive-example-choice
clip-path: circle(10% at 2rem 90%);
```

```css interactive-example-choice
clip-path: circle(closest-side at 5rem 6rem);
```

```css interactive-example-choice
clip-path: circle(farthest-side);
```

```css interactive-example-choice
clip-path: circle(closest-corner at 70% 70%);
```

```html interactive-example
<section class="default-example" id="default-example">
  <div class="transition-all" id="example-element"></div>
</section>
```

```css interactive-example
#default-example {
  background: #ffee99;
}

#example-element {
  background: linear-gradient(to bottom right, #ff5522, #0055ff);
  width: 100%;
  height: 100%;
}
```

## Zugehörige Eigenschaften

Diese Funktion kann als Wert für die folgenden CSS-Eigenschaften verwendet werden:

- {{cssxref("border-shape")}}
- {{cssxref("clip-path")}}
- {{cssxref("offset")}}
- {{cssxref("offset-path")}}
- {{cssxref("shape-outside")}}

## Syntax

```css
shape-outside: circle(50%);
clip-path: circle(6rem at 12rem 8rem);
border-shape: circle(60%);
```

### Werte

- `<shape-radius>`
  - : Dies kann ein {{cssxref("length")}}-Wert, ein {{cssxref("percentage")}}-Wert oder einer der folgenden Schlüsselwortwerte sein:
    - `closest-side`
      - : Der Radius entspricht dem Abstand vom Mittelpunkt des Kreises zur nächstgelegenen Seite der Referenzbox, sodass der Kreisrand diese Seite gerade berührt.
    - `farthest-side`
      - : Der Radius entspricht dem Abstand vom Mittelpunkt des Kreises zur am weitesten entfernten Seite der Referenzbox, sodass der Kreisrand diese Seite gerade berührt.
    - `closest-corner`
      - : Der Radius entspricht dem Abstand vom Mittelpunkt des Kreises zur nächstgelegenen Ecke der Referenzbox, sodass der Kreisrand durch diese Ecke verläuft.
    - `farthest-corner`
      - : Der Radius entspricht dem Abstand vom Mittelpunkt des Kreises zur am weitesten entfernten Ecke der Referenzbox, sodass der Kreisrand durch diese Ecke verläuft.

- `<position>`
  - : Verschiebt den Mittelpunkt des Kreises. Dies kann ein {{cssxref("length")}}-Wert, ein {{cssxref("percentage")}}-Wert oder ein Wert wie `left` sein. Wird `<position>` weggelassen, ist der Standardwert `center`.

## Formale Syntax

{{csssyntax}}

## Beispiele

### Einfacher Kreis

Im folgenden Beispiel hat die Eigenschaft {{cssxref("shape-outside")}} den Wert `circle(50%)`. Dadurch wird auf einem gefloateten Element ein Kreis definiert, um den der Text fließt.

```html live-sample___circle
<div class="box">
  <img
    alt="A hot air balloon"
    src="https://mdn.github.io/shared-assets/images/examples/round-balloon.png" />
  <p>
    One November night in the year 1782, so the story runs, two brothers sat
    over their winter fire in the little French town of Annonay, watching the
    grey smoke-wreaths from the hearth curl up the wide chimney. Their names
    were Stephen and Joseph Montgolfier, they were papermakers by trade, and
    were noted as possessing thoughtful minds and a deep interest in all
    scientific knowledge and new discovery. Before that night—a memorable night,
    as it was to prove—hundreds of millions of people had watched the rising
    smoke-wreaths of their fires without drawing any special inspiration from
    the fact.
  </p>
</div>
```

```css live-sample___circle
body {
  font: 1.2em / 1.5 sans-serif;
}
img {
  float: left;
  shape-outside: circle(50%);
}
```

{{EmbedLiveSample("circle", "", "300px")}}

### Interaktives Beispiel zu Radius-Schlüsselwörtern

In diesem Beispiel können Sie testen, wie sich eine Verschiebung des Kreismittelpunkts bei jedem der vier `<shape-radius>`-Schlüsselwörter auswirkt.

#### HTML

Das HTML definiert zunächst Steuerelemente zum Auswählen eines Radius-Schlüsselworts und zum Festlegen der Position, an der der Kreis angezeigt werden soll. Darauf folgt ein {{htmlelement("pre")}}-Element, das den durch die Steuerelemente ausgewählten Wert von {{cssxref("clip-path")}} anzeigt.
Anschließend wird ein `#support-note`-Element bereitgestellt, das darauf hinweist, wenn bestimmte Radius-Schlüsselwörter nicht unterstützt werden.

```html live-sample___circle-keywords-interactive
<div class="controls">
  <div class="controls-row">
    <label>
      Shape radius:
      <select id="radius-keyword">
        <option value="closest-side">closest-side</option>
        <option value="closest-corner">closest-corner</option>
        <option value="farthest-side">farthest-side</option>
        <option value="farthest-corner" selected>farthest-corner</option>
      </select>
    </label>
  </div>
  <div class="controls-row">
    <label>
      Position X:
      <input type="range" id="pos-x" min="0" max="200" value="120" />
    </label>
    <label>
      Position Y:
      <input type="range" id="pos-y" min="0" max="120" value="40" />
    </label>
  </div>
</div>

<pre id="declaration"></pre>

<p id="support-note"></p>
```

Danach definiert das HTML mehrere {{htmlelement("div")}}-Elemente, mit denen der Kreis, die Referenzbox und die Markierung des Mittelpunkts dargestellt werden.
Die wichtigsten Elemente sind die Referenzbox (`#refbox`) und das darin enthaltene `.fill`-Element. Sie definieren den gezeichneten Verlauf (wie im folgenden CSS-Abschnitt beschrieben).
JavaScript setzt `clipPath` auf der Referenzbox, um den Verlauf auf eine Kreisform zuzuschneiden.

```html live-sample___circle-keywords-interactive
<div class="canvas">
  <div class="refbox" id="refbox">
    <div class="fill"></div>
  </div>
  <div class="outline"></div>
  <div class="center-marker" id="center-marker"></div>
</div>
```

Beachten Sie, dass `.outline` und `.center-marker` dazu dienen, die Referenzbox und den Mittelpunkt des zugeschnittenen Kreises besser sichtbar zu machen. Andernfalls wären sie nicht zu erkennen.
Das `.outline`-Element muss im Markup nach `#refbox` stehen: Da es selbst nicht zugeschnitten wird, sorgt die Darstellung nach der Referenzbox dafür, dass sein gestrichelter Rahmen immer über dem `.fill`-Verlauf liegt – auch wenn der zugeschnittene Kreis über die Referenzbox hinausragt.

#### CSS

Das CSS für die Zeichenfläche, die Referenzbox und die Füllelemente ist unten dargestellt.
Beachten Sie, dass `.fill` einen Verlauf definiert, der über die Referenzbox hinausragt und den Großteil der Zeichenfläche ausfüllt.
Diesen Verlauf schneiden wir mit `circle()` zu. Dazu setzen wir den CSS-Clip-Pfad dynamisch in unserem JavaScript-Code.

```css live-sample___circle-keywords-interactive
.canvas {
  position: relative;
  width: 640px;
  height: 480px;
  overflow: hidden;
  border: 1px solid #888888;
}

.refbox {
  position: absolute;
  top: 180px;
  left: 220px;
  width: 200px;
  height: 120px;
  box-sizing: border-box;
}

.fill {
  position: absolute;
  inset: -240px;
  background: linear-gradient(to bottom right, #ff5522, #0055ff);
}
```

Das CSS für die Steuerelemente und andere Elemente wird nicht gezeigt, da es zum Verständnis von `circle()` nicht erforderlich ist.
Bei Interesse können Sie es im Beispiel-Playground ansehen.

```css live-sample___circle-keywords-interactive hidden
body {
  display: flex;
  flex-direction: column;
  gap: 20px;
  align-items: flex-start;
}

.controls {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.controls-row {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  align-items: center;
}
```

```css live-sample___circle-keywords-interactive hidden
.outline {
  position: absolute;
  top: 180px;
  left: 220px;
  width: 200px;
  height: 120px;
  box-sizing: border-box;
}

.outline {
  border: 3px dashed #e6007a;
  pointer-events: none;
}

.center-marker {
  position: absolute;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: white;
  border: 2px solid black;
  transform: translate(-50%, -50%);
  pointer-events: none;
}

#declaration {
  margin: 0;
}

#support-note {
  margin: 0;
  color: #b3001b;
}
```

#### JavaScript

Zunächst rufen wir Referenzen auf alle im Beispiel verwendeten Elemente ab.

```js live-sample___circle-keywords-interactive
const select = document.getElementById("radius-keyword");
const posX = document.getElementById("pos-x");
const posY = document.getElementById("pos-y");
const refbox = document.getElementById("refbox");
const declaration = document.getElementById("declaration");
const marker = document.getElementById("center-marker");
const supportNote = document.getElementById("support-note");
```

Dann definieren wir die Funktion `checkSupport()`. Sie prüft mit der Methode [`CSS.supports()`](/de/docs/Web/API/CSS/supports_static), ob die einzelnen Radius-Schlüsselwörter unterstützt werden, und deaktiviert die Optionen für nicht unterstützte Funktionen.

```js live-sample___circle-keywords-interactive
function checkSupport() {
  const unsupported = [];
  for (const option of select.options) {
    if (!CSS.supports("clip-path", `circle(${option.value} at 0px 0px)`)) {
      option.disabled = true;
      option.textContent += " (not supported)";
      unsupported.push(option.value);
    }
  }
  if (unsupported.length > 0) {
    supportNote.textContent = `Your browser doesn't support: ${unsupported.join(", ")}.`;
  }
  if (select.selectedOptions[0]?.disabled) {
    const firstSupported = [...select.options].find(
      (option) => !option.disabled,
    );
    if (firstSupported) {
      select.value = firstSupported.value;
    }
  }
}
```

Als Nächstes definieren wir die Funktion `update()`, die bei Änderungen an den Steuerelementen aufgerufen wird.
Sie setzt den Clip-Pfad der Referenzbox anhand des ausgewählten Schlüsselworts und der Position und verschiebt die Markierung des Mittelpunkts entsprechend.

```js live-sample___circle-keywords-interactive
function update() {
  const keyword = select.value;
  const x = Number(posX.value);
  const y = Number(posY.value);

  // Build the clip-path value and apply it to the reference box
  const value = `circle(${keyword} at ${x}px ${y}px)`;
  refbox.style.clipPath = value;

  // Update the displayed declaration text and marker position
  declaration.textContent = `clip-path: ${value};`;
  marker.style.left = `${refbox.offsetLeft + x}px`;
  marker.style.top = `${refbox.offsetTop + y}px`;
}

select.addEventListener("change", update);
posX.addEventListener("input", update);
posY.addEventListener("input", update);
checkSupport();
update();
```

#### Ergebnis

{{EmbedLiveSample("circle-keywords-interactive", "", "640px")}}

Ändern Sie die Position des Kreismittelpunkts und das Radius-Schlüsselwort, um zu sehen, wie sich beides auf den Kreis auswirkt.
Aus der Referenzbox, dem ausgewählten Radius-Schlüsselwort und der Position wird der Kreis berechnet, auf den zugeschnitten wird.
Dieser Kreis kann über die Referenzbox hinausragen (beispielsweise bei `closest-corner` oder `farthest-corner`). Der `.fill`-Verlauf ist größer als die Referenzbox, sodass er den zugeschnittenen Kreis unabhängig von dessen Ausdehnung immer vollständig ausfüllt.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("basic-shape/ellipse", "ellipse()")}}
- {{cssxref("basic-shape")}}-Datentyp
- [Leitfaden zu Grundformen](/de/docs/Web/CSS/Guides/Shapes/Using_shape-outside)
- [CSS-Formen](/de/docs/Web/CSS/Guides/Shapes)-Modul
