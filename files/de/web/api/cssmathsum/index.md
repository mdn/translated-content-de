---
title: CSSMathSum
slug: Web/API/CSSMathSum
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("CSS Typed Object Model API")}}{{AvailableInWorkers}}

Die Schnittstelle **`CSSMathSum`** der [CSS Typed Object Model API](/de/docs/Web/API/CSS_Object_Model) stellt die Summe von zwei oder mehr [`CSSNumericValue`](/de/docs/Web/API/CSSNumericValue)-Werten dar, wenn sich das Ergebnis nicht als einzelner Wert darstellen lässt.

{{InheritanceDiagram}}

## Konstruktor

- [`CSSMathSum()`](/de/docs/Web/API/CSSMathSum/CSSMathSum)
  - : Erstellt ein neues `CSSMathSum`-Objekt.

## Instanzeigenschaften

_Erbt außerdem Eigenschaften von der übergeordneten Schnittstelle [`CSSMathValue`](/de/docs/Web/API/CSSMathValue)._

- [`CSSMathSum.values`](/de/docs/Web/API/CSSMathSum/values) {{ReadOnlyInline}}
  - : Gibt ein [`CSSNumericArray`](/de/docs/Web/API/CSSNumericArray)-Objekt zurück, das ein oder mehrere [`CSSNumericValue`](/de/docs/Web/API/CSSNumericValue)-Objekte enthält.

## Statische Methoden

_Erbt außerdem Methoden von der übergeordneten Schnittstelle [`CSSMathValue`](/de/docs/Web/API/CSSMathValue)._

## Instanzmethoden

_Erbt außerdem Methoden von der übergeordneten Schnittstelle [`CSSMathValue`](/de/docs/Web/API/CSSMathValue)._

## Beschreibung

Ein `CSSMathSum` entsteht, wenn sich eine Addition oder Subtraktion nicht zu einem einzelnen Wert auflösen lässt – beispielsweise wenn die Operanden unterschiedliche Einheiten verwenden, etwa eine Länge und einen Prozentwert.

Ein Aufruf von [`add()`](/de/docs/Web/API/CSSNumericValue/add) oder [`sub()`](/de/docs/Web/API/CSSNumericValue/sub) mit Operanden, die sich nicht zusammenfassen lassen, gibt ein `CSSMathSum` zurück. Haben dagegen alle Operanden dieselbe Einheit, werden sie unmittelbar zu einem einzelnen [`CSSUnitValue`](/de/docs/Web/API/CSSUnitValue) aufgelöst.
[`toSum()`](/de/docs/Web/API/CSSNumericValue/toSum) gibt hingegen immer ein `CSSMathSum` zurück, selbst wenn sich seine Terme zu einem einzelnen Wert zusammenfassen ließen.

[`StylePropertyMapReadOnly.get()`](/de/docs/Web/API/StylePropertyMapReadOnly/get) gibt ebenfalls ein `CSSMathSum` zurück, wenn ein {{cssxref("calc()")}}-Wert eine Addition oder Subtraktion ergibt, deren Terme sich nicht zu einem Wert zusammenfassen lassen.

`CSSMathSum` stellt den Summenausdruck selbst dar, nicht einen aufgelösten Wert.
Um den aufgelösten Wert zu erhalten, verwenden Sie [`getComputedStyle()`](/de/docs/Web/API/Window/getComputedStyle).

## Beispiele

### Grundlegende Verwendung

Der folgende Code erstellt aus drei Werten eine `CSSMathSum`-Instanz und liest anschließend deren Eigenschaften `operator` und `values` aus.

```js
const sum = new CSSMathSum(CSS.px(10), CSS.em(5), CSS.percent(50));

console.log(sum.constructor.name); // "CSSMathSum"
console.log(sum.operator); // 'sum'

console.log(sum.values); // CSSNumericArray {0: CSSUnitValue, 1: CSSUnitValue, 2: CSSUnitValue, length: 3}
console.log(sum.values[0]); // CSSUnitValue {value: 10, unit: "px"}
```

### Darstellung von `calc()`

Dieses Beispiel zeigt, wie eine Addition mit {{cssxref("calc()")}} als [`CSSUnitValue`](/de/docs/Web/API/CSSUnitValue) oder als `CSSMathSum` dargestellt wird – je nachdem, ob ihre Terme dieselbe Einheit verwenden.

#### HTML

```html
<div id="demoBox">Text</div>
```

```html hidden
<pre id="log"></pre>
```

#### CSS

`width` wird mit einer `calc()`-Summe festgelegt, deren Terme beide Längen in `px` sind. Der Browser kann sie daher sofort zu einem einzelnen festen Wert auflösen.
`font-size` wird mit einer `calc()`-Summe festgelegt, die `rem` und `vw` kombiniert. Der Browser kann die Terme daher erst während des Layouts zusammenfassen (dies wird durch ein `CSSMathSum` dargestellt).

```css
#demoBox {
  width: calc(10px + 5px);
  font-size: calc(1rem + 5vw);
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

Zunächst suchen wir die Stilregel für das Demo-Element und lesen ihre Werte für `width` und `font-size` mithilfe von [`styleMap`](/de/docs/Web/API/CSSStyleRule/styleMap) aus.

```js
const demoBox = document.querySelector("#demoBox");

const rules = document.getElementById("css-output").sheet.cssRules;
const rule = [...rules].find((r) => r.selectorText === "#demoBox");
const styleMap = rule.styleMap;
const width = styleMap.get("width");
const fontSize = styleMap.get("font-size");
```

Anschließend geben wir den Typ und den Wert der CSS-Typed-OM-Darstellungen aus, gefolgt von den berechneten (aufgelösten) Werten.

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

`width` wird durch ein `CSSUnitValue`-Objekt dargestellt, dessen Wert mit der aufgelösten Breite übereinstimmt.
`font-size` wird durch ein `CSSMathSum`-Objekt dargestellt, das die ursprünglichen Terme der `calc()`-Summe zugänglich macht.

{{EmbedLiveSample("`calc()` representations", 300, 300)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`add()`](/de/docs/Web/API/CSSNumericValue/add)
- [`sub()`](/de/docs/Web/API/CSSNumericValue/sub)
- [`toSum()`](/de/docs/Web/API/CSSNumericValue/toSum)
- [`CSSMathValue.operator`](/de/docs/Web/API/CSSMathValue/operator)
- [`CSSMathNegate`](/de/docs/Web/API/CSSMathNegate)
- [`CSSMathProduct`](/de/docs/Web/API/CSSMathProduct)
