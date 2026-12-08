---
title: CSSMathMax
slug: Web/API/CSSMathMax
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

Die **`CSSMathMax`**-Schnittstelle der [CSS Typed Object Model API](/de/docs/Web/API/CSS_Object_Model) repräsentiert die CSS-Funktion {{CSSXref('max','max()')}}.

{{InheritanceDiagram}}

## Konstruktor

- [`CSSMathMax()`](/de/docs/Web/API/CSSMathMax/CSSMathMax)
  - : Erstellt ein neues `CSSMathMax`-Objekt.

## Instanzeigenschaften

_Erbt außerdem Eigenschaften von der übergeordneten Schnittstelle [`CSSMathValue`](/de/docs/Web/API/CSSMathValue)._

- [`CSSMathMax.values`](/de/docs/Web/API/CSSMathMax/values) {{ReadOnlyInline}}
  - : Gibt ein [`CSSNumericArray`](/de/docs/Web/API/CSSNumericArray)-Objekt zurück, das ein oder mehrere [`CSSNumericValue`](/de/docs/Web/API/CSSNumericValue)-Objekte enthält.

## Statische Methoden

_Erbt außerdem Methoden von der übergeordneten Schnittstelle [`CSSMathValue`](/de/docs/Web/API/CSSMathValue)._

## Instanzmethoden

_Erbt außerdem Methoden von der übergeordneten Schnittstelle [`CSSMathValue`](/de/docs/Web/API/CSSMathValue)._

## Beschreibung

Die CSS-Funktion {{cssxref("max", "max()")}} nimmt einen oder mehrere durch Kommas getrennte Werte als Argumente entgegen und gibt den größten davon zurück.

Wenn alle Argumente absolute Werte sind, etwa Längenangaben in Pixeln, wird `max()` beim Parsen zu einem einzelnen Wert aufgelöst, der im CSS Typed Object Model durch einen [`CSSUnitValue`](/de/docs/Web/API/CSSUnitValue) repräsentiert wird.
Wenn sich der `max()`-Ausdruck beim Parsen nicht zu einem einzelnen Wert auflösen lässt (beispielsweise, weil eines seiner Argumente eine relative Einheit wie `vw` oder `%` verwendet), wird die Funktion als `CSSMathMax`-Objekt repräsentiert. Die an `max()` (oder an den `CSSMathMax()`-Konstruktor) übergebenen Argumente sind dann über die Eigenschaft `values` zugänglich.

Beachten Sie, dass `CSSMathMax` die Funktion `max()` repräsentiert, nicht ihren aufgelösten Wert.
Um den Wert einer Eigenschaft zu ermitteln, die `max()` verwendet, müssen Sie ihren berechneten Stil auslesen (beispielsweise mit [`getComputedStyle()`](/de/docs/Web/API/Window/getComputedStyle)).

## Beispiele

### Grundlegende Verwendung

Der folgende Code erstellt aus drei Werten eine `CSSMathMax`-Instanz und liest anschließend ihre Eigenschaften `operator` und `values` aus.

```js
const max = new CSSMathMax(CSS.px(10), CSS.em(5), CSS.percent(50));

console.log(max.constructor.name); // "CSSMathMax"
console.log(max.operator); // 'max'
console.log(max.values); // CSSNumericArray {0: CSSUnitValue, 1: CSSUnitValue, 2: CSSUnitValue, length: 3}
console.log(max.values[0]); // CSSUnitValue {value: 10, unit: "px"}
```

### Repräsentationen von `max()`

Dieses Beispiel zeigt, wie {{cssxref("max", "max()")}} durch einen [`CSSUnitValue`](/de/docs/Web/API/CSSUnitValue) oder einen `CSSMathMax` repräsentiert wird – je nachdem, ob alle Argumente absolute Werte sind.

#### HTML

```html
<div id="demoBox">Text</div>
```

```html hidden
<pre id="log"></pre>
```

#### CSS

`width` wird mit einem `max()` festgelegt, dessen Argumente ausschließlich absolute Längenangaben sind. Daher kann der Browser den Ausdruck sofort zu einem einzelnen festen Wert auflösen.
`font-size` wird mit einem `max()` festgelegt, bei dem ein Argument die relative Einheit `vw` verwendet. Daher kann der Browser den Ausdruck erst beim Layout auflösen (er wird als `CSSMathMax` repräsentiert).

```css
#demoBox {
  width: max(10px, 50px);
  font-size: max(1rem, 5vw);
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

Zunächst suchen wir die Stilregel der Demo-Box und lesen ihre Werte für `width` und `font-size` mithilfe von [`styleMap`](/de/docs/Web/API/CSSStyleRule/styleMap) aus.

```js
const demoBox = document.querySelector("#demoBox");

const rules = document.getElementById("css-output").sheet.cssRules;
const rule = [...rules].find((r) => r.selectorText === "#demoBox");
const styleMap = rule.styleMap;
const width = styleMap.get("width");
const fontSize = styleMap.get("font-size");
```

Anschließend geben wir den Typ und den Wert der Repräsentationen im CSS Typed OM aus, gefolgt von den berechneten (aufgelösten) Werten.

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
`font-size` wird durch ein `CSSMathMax`-Objekt repräsentiert, das die ursprünglichen Operanden der Funktion `max()` zugänglich macht.

{{EmbedLiveSample("`max()` representations", 300, 300)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
