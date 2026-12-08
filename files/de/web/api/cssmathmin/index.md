---
title: CSSMathMin
slug: Web/API/CSSMathMin
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

Das **`CSSMathMin`**-Interface der [CSS Typed Object Model API](/de/docs/Web/API/CSS_Object_Model) repräsentiert die CSS-Funktion {{CSSXref('min','min()')}}.

{{InheritanceDiagram}}

## Konstruktor

- [`CSSMathMin()`](/de/docs/Web/API/CSSMathMin/CSSMathMin)
  - : Erstellt ein neues `CSSMathMin`-Objekt.

## Instanzeigenschaften

_Erbt außerdem Eigenschaften von seinem übergeordneten Interface [`CSSMathValue`](/de/docs/Web/API/CSSMathValue)._

- [`CSSMathMin.values`](/de/docs/Web/API/CSSMathMin/values) {{ReadOnlyInline}}
  - : Gibt ein [`CSSNumericArray`](/de/docs/Web/API/CSSNumericArray)-Objekt zurück, das ein oder mehrere [`CSSNumericValue`](/de/docs/Web/API/CSSNumericValue)-Objekte enthält.

## Statische Methoden

_Erbt außerdem Methoden von seinem übergeordneten Interface [`CSSMathValue`](/de/docs/Web/API/CSSMathValue)._

## Instanzmethoden

_Erbt außerdem Methoden von seinem übergeordneten Interface [`CSSMathValue`](/de/docs/Web/API/CSSMathValue)._

## Beschreibung

Die CSS-Funktion {{cssxref("min", "min()")}} nimmt einen oder mehrere durch Kommas getrennte Werte als Argumente entgegen und gibt den kleinsten davon zurück.

Wenn alle Argumente absolute Werte sind, beispielsweise Längenangaben in Pixeln, wird `min()` beim Parsen zu einem einzelnen Wert aufgelöst, den das CSS Typed Object Model als [`CSSUnitValue`](/de/docs/Web/API/CSSUnitValue) repräsentiert.
Wenn sich der `min()`-Ausdruck beim Parsen nicht zu einem einzelnen Wert auflösen lässt (etwa weil eines seiner Argumente eine relative Einheit wie `vw` oder `%` verwendet), wird die Funktion als `CSSMathMin`-Objekt repräsentiert. Die an `min()` (oder an den `CSSMathMin()`-Konstruktor) übergebenen Argumente sind dann über die `values`-Eigenschaft zugänglich.

Beachten Sie, dass `CSSMathMin` die Funktion `min()` repräsentiert, nicht ihren aufgelösten Wert.
Um den Wert einer Eigenschaft zu ermitteln, die `min()` verwendet, müssen Sie ihren berechneten Stil auslesen (beispielsweise mit [`getComputedStyle()`](/de/docs/Web/API/Window/getComputedStyle)).

## Beispiele

### Grundlegende Verwendung

Der folgende Code erstellt aus drei Werten eine `CSSMathMin`-Instanz und liest anschließend ihre Eigenschaften `operator` und `values` aus.

```js
const min = new CSSMathMin(CSS.px(10), CSS.em(5), CSS.percent(50));

console.log(min.constructor.name); // "CSSMathMin"
console.log(min.operator); // 'min'
console.log(min.values);
// CSSNumericArray {0: CSSUnitValue, 1: CSSUnitValue, 2: CSSUnitValue, length: 3}
console.log(min.values[0]); // CSSUnitValue {value: 10, unit: "px"}
```

### Repräsentationen von `min()`

Dieses Beispiel zeigt, wie {{cssxref("min", "min()")}} als [`CSSUnitValue`](/de/docs/Web/API/CSSUnitValue) oder als `CSSMathMin` repräsentiert wird – je nachdem, ob alle Argumente absolute Werte sind.

#### HTML

```html
<div id="demoBox">Text</div>
```

```html hidden
<pre id="log"></pre>
```

#### CSS

`width` wird mit einer `min()`-Funktion festgelegt, deren Argumente ausschließlich absolute Längenangaben sind. Daher kann der Browser sie sofort zu einem einzelnen festen Wert auflösen.
`font-size` wird mit einer `min()`-Funktion festgelegt, bei der ein Argument die relative Einheit `vw` verwendet. Daher kann der Browser sie erst beim Layout auflösen (sie wird als `CSSMathMin` repräsentiert).

```css
#demoBox {
  width: min(10px, 50px);
  font-size: min(1rem, 5vw);
}
```

```css hidden
#log {
  height: 200px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

#### JavaScript

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText += `${text}\n`;
}
```

Zuerst ermitteln wir die Stilregel der Demo-Box und lesen mithilfe von [`styleMap`](/de/docs/Web/API/CSSStyleRule/styleMap) ihre Werte für `width` und `font-size` aus.

```js
const demoBox = document.querySelector("#demoBox");

const rules = document.getElementById("css-output").sheet.cssRules;
const rule = [...rules].find((r) => r.selectorText === "#demoBox");
const styleMap = rule.styleMap;
const width = styleMap.get("width");
const fontSize = styleMap.get("font-size");
```

Anschließend geben wir Typ und Wert der Repräsentationen im CSS Typed OM aus, gefolgt von den berechneten (aufgelösten) Werten.

```js
log("width");
log(` type: ${width.constructor.name}`);
log(` value: ${width}`);
log(` resolved: ${getComputedStyle(demoBox).width}`);

log("\nfont-size");
log(` type: ${fontSize.constructor.name}`);
log(` values: [${[...fontSize.values].join(", ")}]`);
log(` resolved: ${getComputedStyle(demoBox).fontSize}`);
```

#### Ergebnis

`width` wird durch ein `CSSUnitValue`-Objekt repräsentiert, dessen Wert der aufgelösten Breite entspricht.
`font-size` wird durch ein `CSSMathMin`-Objekt repräsentiert, das die ursprünglichen Operanden der `min()`-Funktion zugänglich macht.

{{EmbedLiveSample("`min()` representations", 300, 300)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
