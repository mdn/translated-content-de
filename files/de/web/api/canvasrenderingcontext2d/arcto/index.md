---
title: "CanvasRenderingContext2D: Methode arcTo()"
short-title: arcTo()
slug: Web/API/CanvasRenderingContext2D/arcTo
l10n:
  sourceCommit: c44d376888d316adba45f7129f824ce25d39cbd9
---

{{APIRef("Canvas API")}}

Die Methode **`CanvasRenderingContext2D.arcTo()`** der Canvas 2D API fügt dem aktuellen Teilpfad einen Kreisbogen hinzu. Dazu verwendet sie die angegebenen Kontrollpunkte und den Radius.
Falls erforderlich, wird der Bogen automatisch durch eine gerade Linie mit dem letzten Punkt des Pfads verbunden, beispielsweise wenn der Startpunkt und die Kontrollpunkte auf einer Geraden liegen.

Diese Methode wird häufig verwendet, um abgerundete Ecken zu erzeugen.

> [!NOTE]
> Bei einem relativ großen Radius können unerwartete Ergebnisse auftreten: Die Verbindungslinie des Bogens verläuft in die Richtung, die erforderlich ist, um den angegebenen Radius einzuhalten.

## Syntax

```js-nolint
arcTo(x1, y1, x2, y2, radius)
```

### Parameter

- `x1`
  - : Die x-Koordinate des ersten Kontrollpunkts.
- `y1`
  - : Die y-Koordinate des ersten Kontrollpunkts.
- `x2`
  - : Die x-Koordinate des zweiten Kontrollpunkts.
- `y2`
  - : Die y-Koordinate des zweiten Kontrollpunkts.
- `radius`
  - : Der Radius des Bogens. Muss nicht negativ sein.

#### Hinweise zur Verwendung

Angenommen, <em>P<sub>0</sub></em> ist der Punkt auf dem Pfad, an dem `arcTo()` aufgerufen wird, <em>P<sub>1</sub></em> = (`x1`, `y1`) und <em>P<sub>2</sub></em> = (`x2`, `y2`) sind der erste beziehungsweise zweite Kontrollpunkt, und _r_ ist der beim Aufruf angegebene `radius`:

- Wenn _r_ negativ ist, wird eine [Ausnahme](#ausnahmen) vom Typ `IndexSizeError` ausgelöst.
- Wenn _r_ 0 ist, verhält sich `arcTo()` so, als lägen <em>P<sub>0</sub></em>, <em>P<sub>1</sub></em> und <em>P<sub>2</sub></em> auf einer Geraden.
- Wenn alle Punkte auf einer Geraden liegen, wird eine Linie von <em>P<sub>0</sub></em> nach <em>P<sub>1</sub></em> gezeichnet. Fallen <em>P<sub>0</sub></em> und <em>P<sub>1</sub></em> jedoch zusammen (haben sie also dieselben Koordinaten), wird nichts gezeichnet.

Diese Bedingungen können Sie im folgenden Beispiel [Einen arcTo()-Pfad konstruieren](#constructing_an_arcto_path) herstellen und die Ergebnisse beobachten.

### Rückgabewert

Keiner ({{jsxref("undefined")}}).

### Ausnahmen

- `IndexSizeError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn `radius` einen negativen Wert hat.

## Beispiele

### Wie `arcTo()` funktioniert

Eine Möglichkeit, sich `arcTo()` vorzustellen, sind zwei gerade Liniensegmente: eines vom Startpunkt zum ersten Kontrollpunkt und ein weiteres von dort zum zweiten Kontrollpunkt. Ohne `arcTo()` würden diese Segmente eine scharfe Ecke bilden. `arcTo()` erzeugt an dieser Ecke einen Kreisbogen und rundet sie dadurch ab. Anders ausgedrückt: Der Bogen verläuft tangential zu beiden Segmenten.

#### HTML

```html
<canvas id="canvas"></canvas>
```

#### JavaScript

```js
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

// Tangential lines
ctx.beginPath();
ctx.strokeStyle = "gray";
ctx.moveTo(200, 20);
ctx.lineTo(200, 130);
ctx.lineTo(50, 20);
ctx.stroke();

// Arc
ctx.beginPath();
ctx.strokeStyle = "black";
ctx.lineWidth = 5;
ctx.moveTo(200, 20);
ctx.arcTo(200, 130, 50, 20, 40);
ctx.stroke();

// Start point
ctx.beginPath();
ctx.fillStyle = "blue";
ctx.arc(200, 20, 5, 0, 2 * Math.PI);
ctx.fill();

// Control points
ctx.beginPath();
ctx.fillStyle = "red";
ctx.arc(200, 130, 5, 0, 2 * Math.PI); // Control point one
ctx.arc(50, 20, 5, 0, 2 * Math.PI); // Control point two
ctx.fill();
```

#### Ergebnis

In diesem Beispiel ist der von `arcTo()` erzeugte Pfad **dick und schwarz**. Die Tangenten sind grau, die Kontrollpunkte rot und der Startpunkt blau.

{{ EmbedLiveSample('How_arcTo_works', 315, 170) }}

### Eine abgerundete Ecke erstellen

Dieses Beispiel erstellt mit `arcTo()` eine abgerundete Ecke. Das ist eine der häufigsten Verwendungen der Methode.

#### HTML

```html
<canvas id="canvas"></canvas>
```

#### JavaScript

Der Bogen beginnt an dem durch `moveTo()` angegebenen Punkt (230, 20). Sein Verlauf wird durch die Kontrollpunkte (90, 130) und (20, 20) bestimmt; sein Radius beträgt 50. Die Methode `lineTo()` verbindet den Bogen durch eine gerade Linie mit (20, 20). Beachten Sie, dass der zweite Kontrollpunkt des Bogens und der durch `lineTo()` angegebene Punkt identisch sind. Dadurch entsteht ein vollkommen glatter Übergang.

```js
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");
const p0 = { x: 230, y: 20 };
const p1 = { x: 90, y: 130 };
const p2 = { x: 20, y: 20 };

const labelPoint = (p) => {
  const offset = 10;
  ctx.fillText(`(${p.x},${p.y})`, p.x + offset, p.y + offset);
};

ctx.beginPath();
ctx.lineWidth = 4;
ctx.font = "1em sans-serif";
ctx.moveTo(p0.x, p0.y);
ctx.arcTo(p1.x, p1.y, p2.x, p2.y, 50);
ctx.lineTo(p2.x, p2.y);

labelPoint(p0);
labelPoint(p1);
labelPoint(p2);

ctx.stroke();
```

#### Ergebnis

{{ EmbedLiveSample('Creating_a_rounded_corner', 315, 165) }}

### Ergebnis bei einem großen Radius

Wenn Sie einen relativ großen Radius verwenden, kann der Bogen an einer unerwarteten Stelle erscheinen. In diesem Beispiel verläuft die Verbindungslinie des Bogens oberhalb statt unterhalb der durch `moveTo()` angegebenen Koordinate. Das liegt daran, dass der Radius zu groß ist, als dass der Bogen vollständig unterhalb des Startpunkts Platz hätte.

#### HTML

```html
<canvas id="canvas"></canvas>
```

#### JavaScript

```js
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

ctx.beginPath();
ctx.moveTo(180, 90);
ctx.arcTo(180, 130, 110, 130, 130);
ctx.lineTo(110, 130);
ctx.stroke();
```

#### Ergebnis

{{ EmbedLiveSample('Result_of_a_large_radius', 315, 165) }}

### Einen arcTo()-Pfad konstruieren

Die Demo zeigt die Halbgeraden und den Kreis mit dem Mittelpunkt _C_, der die Geraden an <em>T<sub>1</sub></em> und <em>T<sub>2</sub></em> berührt. Damit wird der von `arcTo()` gezeichnete Pfad bestimmt.

Beachten Sie, dass `arcTo` eine gerade Linie von <em>P<sub>0</sub></em> nach <em>P<sub>1</sub></em> erzeugt, wenn alle Punkte auf einer Geraden liegen. Haben <em>P<sub>0</sub></em> und <em>P<sub>1</sub></em> dieselben Koordinaten, zeichnet `arcTo` hingegen nichts.

Sie können den Radius des Bogens mit dem Schieberegler einstellen. Den Startpunkt <em>P<sub>0</sub></em> und die Kontrollpunkte <em>P<sub>1</sub></em> und <em>P<sub>2</sub></em> können Sie verschieben, indem Sie sie bei gedrückter linker Maustaste ziehen. Die Zahlenwerte können Sie ebenfalls bearbeiten. Mit den Pfeiltasten können Sie ein fokussiertes, unterstrichenes Element ändern.

```html hidden
<div>
  <label for="arc-radius">arc radius <em>r</em></label>
  <input name="arc-radius" type="range" id="radius-slider" min="0" />
  <label
    for="arc-radius"
    id="value-r"
    class="input"
    contenteditable="true"></label>
</div>
<div>
  <span id="value-P0" class="input" tabindex="0">
    <em>P<sub>0</sub></em>
  </span>
  = (<span id="value-P0x" class="input" contenteditable="true"></span>,
  <span id="value-P0y" class="input" contenteditable="true"></span>)
  &nbsp;&nbsp;
  <span id="value-P1" class="input" tabindex="0">
    <em>P<sub>1</sub></em>
  </span>
  = (<span id="value-P1x" class="input" contenteditable="true"></span>,
  <span id="value-P1y" class="input" contenteditable="true"></span>)
  &nbsp;&nbsp;
  <span id="value-P2" class="input" tabindex="0">
    <em>P<sub>2</sub></em>
  </span>
  = (<span id="value-P2x" class="input" contenteditable="true"></span>,
  <span id="value-P2y" class="input" contenteditable="true"></span>)
</div>
<canvas id="canvas"></canvas>
<div>
  <em>T<sub>1</sub></em> = <span id="value-T1"></span>
</div>
<div>
  <em>T<sub>2</sub></em> = <span id="value-T2"></span>
</div>
<div><em>C</em> = <span id="value-C"></span></div>
```

```css hidden
label {
  margin: 10px;
}
.input {
  color: blue;
  text-decoration: underline;
}
#canvas {
  border: 1px solid black;
}
```

```js hidden
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");
canvas.width = canvas.height = 300;

const points = [
  [50, 50],
  [275, 150],
  [50, 275],
];
const state = { radius: 75 };
const slider = document.getElementById("radius-slider");
slider.max = 250;

const clamp = (value, max) => Math.max(0, Math.min(value, max));
const subtract = (a, b) => a.map((value, i) => value - b[i]);
const along = (point, distance, direction) =>
  point.map((value, i) => value + distance * direction[i]);

function findConstruction() {
  const directions = [points[0], points[2]].map((p) => subtract(p, points[1]));
  const lengths = directions.map((d) => Math.hypot(...d));
  if (lengths.includes(0)) return null; // Coincident points

  const [u, v] = directions.map((d, i) => d.map((value) => value / lengths[i]));
  const cosine = u[0] * v[0] + u[1] * v[1];
  if (Math.abs(cosine) > 0.999999) return null; // Collinear, or nearly so

  // Each tangent point and the center form a right triangle with P1.
  const distance = state.radius / Math.tan(Math.acos(cosine) / 2);
  const T1 = along(points[1], distance, u);
  const T2 = along(points[1], distance, v);
  const side = Math.sign(u[0] * v[1] - u[1] * v[0]);
  const C = along(T1, side * state.radius, [-u[1], u[0]]);
  const ends = [u, v].map((d) =>
    along(points[1], canvas.width + canvas.height, d),
  );
  return { T1, T2, C, ends };
}

function circle(point, radius) {
  ctx.beginPath();
  ctx.arc(...point, radius, 0, 2 * Math.PI);
}

function line(points) {
  ctx.beginPath();
  ctx.moveTo(...points[0]);
  points.slice(1).forEach((point) => ctx.lineTo(...point));
  ctx.stroke();
}

function dots(points, color) {
  ctx.fillStyle = color;
  points.forEach((point) => {
    circle(point, 4);
    ctx.fill();
  });
}

function labels(points, names) {
  ctx.fillStyle = "black";
  points.forEach(([x, y], i) => ctx.fillText(names[i], x, y - 15));
}

function draw(construction) {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.font = "italic 14pt sans-serif";
  ctx.lineWidth = 1;
  ctx.strokeStyle = "green";
  ctx.setLineDash(construction ? [4, 6] : [2, 6]);

  if (construction) {
    const { T1, T2, C, ends } = construction;
    dots([C, T1, T2], "green");
    line([ends[0], points[1], ends[1]]);
    line([C, T1]);
    circle(C, state.radius);
    ctx.stroke();
    labels([C, T1, T2], ["C", "T₁", "T₂"]);
    ctx.fillText(" r", (T1[0] + C[0]) / 2, (T1[1] + C[1]) / 2);
  } else {
    line(points);
  }

  dots(points, "blue");
  labels(points, ["P₀", "P₁", "P₂"]);

  // Draw the actual arcTo() path over the construction.
  ctx.beginPath();
  ctx.moveTo(...points[0]);
  ctx.arcTo(...points[1], ...points[2], state.radius);
  ctx.lineWidth = 3;
  ctx.strokeStyle = "black";
  ctx.setLineDash([]);
  ctx.stroke();
}

function update() {
  inputs.forEach(({ element, object, key }) => {
    const text = String(object[key]);
    // Avoid replacing unchanged text, which would move the editing caret.
    if (element.textContent !== text) element.textContent = text;
  });
  slider.value = state.radius;
  const construction = findConstruction();
  for (const name of ["T1", "T2", "C"]) {
    document.getElementById(`value-${name}`).textContent = construction
      ? `(${construction[name].join(", ")})`
      : "undefined";
  }
  draw(construction);
}

function bindInput(id, object, key, max) {
  const element = document.getElementById(id);
  const set = (value) => {
    object[key] = clamp(value, max);
    update();
  };
  element.addEventListener("input", () => {
    set(parseInt(element.textContent, 10) || 0);
  });
  element.addEventListener("keydown", (event) => {
    if (event.code === "Enter") {
      event.preventDefault(); // Keep the editable value on one line.
    } else if (["ArrowUp", "ArrowDown"].includes(event.code)) {
      event.preventDefault();
      set(Number(element.textContent) + (event.code === "ArrowUp" ? 1 : -1));
    }
  });
  return { element, object, key, set };
}

const radiusInput = bindInput("value-r", state, "radius", Number(slider.max));
const pointInputs = points.map((point, i) =>
  ["x", "y"].map((axis, key) =>
    bindInput(
      `value-P${i}${axis}`,
      point,
      key,
      key === 0 ? canvas.width : canvas.height,
    ),
  ),
);
const inputs = [radiusInput, ...pointInputs.flat()];
slider.addEventListener("input", () => radiusInput.set(slider.valueAsNumber));

// Arrow keys on a point label move that point in either direction.
const arrows = {
  ArrowLeft: [0, -1],
  ArrowRight: [0, 1],
  ArrowUp: [1, -1],
  ArrowDown: [1, 1],
};
points.forEach((point, i) => {
  document
    .getElementById(`value-P${i}`)
    .addEventListener("keydown", (event) => {
      const arrow = arrows[event.code];
      if (!arrow) return;
      event.preventDefault();
      const [axis, step] = arrow;
      pointInputs[i][axis].set(point[axis] + step);
    });
});

const mousePoint = (event) => [event.offsetX, event.offsetY];
const hitTest = (position) =>
  points.findIndex((point) => Math.hypot(...subtract(position, point)) <= 5);
let dragging = -1;
let mouseDelta;

function mouseMove(event) {
  const position = mousePoint(event);
  if (dragging >= 0 && event.buttons & 1) {
    // Preserve the grab offset and keep the point within the canvas.
    subtract(position, mouseDelta).forEach((value, axis) => {
      points[dragging][axis] = clamp(
        value,
        axis === 0 ? canvas.width : canvas.height,
      );
    });
    update();
  } else {
    dragging = -1;
    canvas.style.cursor = hitTest(position) < 0 ? "auto" : "pointer";
  }
}

canvas.addEventListener("mousedown", (event) => {
  if (event.button !== 0) return;
  const position = mousePoint(event);
  dragging = hitTest(position);
  if (dragging < 0) return;
  mouseDelta = subtract(position, points[dragging]);
  canvas.style.cursor = "move";
});
canvas.addEventListener("mouseup", (event) => {
  if (event.button === 0 && dragging >= 0) {
    dragging = -1;
    canvas.style.cursor = "pointer";
  }
});
canvas.addEventListener("mousemove", mouseMove);
// Resume dragging on reentry only if the left button is still down.
canvas.addEventListener("mouseenter", mouseMove);

update();
```

{{ EmbedLiveSample("constructing_an_arcto_path", 350, 450) }}

### Das Zeichnen mit `arcTo()` animieren

In diesem Beispiel können Sie den Radius des Bogens verändern und beobachten, wie sich der Pfad ändert. Der Pfad wird vom Startpunkt _p0_ aus mit `arcTo()` gezeichnet. Dabei werden die Kontrollpunkte _p1_ und _p2_ sowie ein Radius verwendet, der von 0 bis zu dem mit dem Schieberegler gewählten Höchstwert variiert. Anschließend vervollständigt ein Aufruf von `lineTo()` den Pfad bis _p2_.

#### HTML

```html
<div>
  <label for="radius">Radius: </label>
  <input name="radius" type="range" id="radius" min="0" max="100" value="50" />
  <label for="radius" id="radius-output">50</label>
</div>
<canvas id="canvas"></canvas>
```

#### JavaScript

```js
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");
const controlOut = document.getElementById("radius-output");
const control = document.getElementById("radius");
let radius = control.value; // match with init control value
control.oninput = () => {
  controlOut.textContent = radius = control.value;
};

const p1 = { x: 100, y: 100 };
const p2 = { x: 150, y: 50 };
const p3 = { x: 200, y: 100 };

function labelPoint(p, offset, i = 0) {
  const { x, y } = offset;
  ctx.beginPath();
  ctx.arc(p.x, p.y, 2, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillText(`${i}:(${p.x}, ${p.y})`, p.x + x, p.y + y);
}

function drawPoints(points) {
  points.forEach((p, i) => {
    labelPoint(p, { x: 0, y: -20 }, `p${i}`);
  });
}

// Draw arc
function drawArc([p0, p1, p2], r) {
  ctx.beginPath();
  ctx.moveTo(p0.x, p0.y);
  ctx.arcTo(p1.x, p1.y, p2.x, p2.y, r);
  ctx.lineTo(p2.x, p2.y);
  ctx.stroke();
}

function loop(t) {
  const angle = (t / 1000) % (2 * Math.PI);
  const rr = Math.abs(Math.cos(angle) * radius);

  ctx.clearRect(0, 0, canvas.width, canvas.height);

  drawArc([p1, p2, p3], rr);
  drawPoints([p1, p2, p3]);
  requestAnimationFrame(loop);
}

loop(0);
```

#### Ergebnis

{{EmbedLiveSample('animating_arcto_drawing', 315, 200) }}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Das Interface, das diese Methode definiert: [`CanvasRenderingContext2D`](/de/docs/Web/API/CanvasRenderingContext2D)
