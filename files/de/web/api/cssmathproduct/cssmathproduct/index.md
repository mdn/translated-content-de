---
title: "CSSMathProduct: CSSMathProduct()-Konstruktor"
short-title: CSSMathProduct()
slug: Web/API/CSSMathProduct/CSSMathProduct
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("CSS Typed Object Model API")}}{{AvailableInWorkers}}

Der **`CSSMathProduct()`**-Konstruktor erstellt ein neues [`CSSMathProduct`](/de/docs/Web/API/CSSMathProduct)-Objekt, das das Produkt der übergebenen Argumente darstellt.

Numerische Argumente werden in [`CSSUnitValue`](/de/docs/Web/API/CSSUnitValue)-Objekte mit der Einheit `"number"` umgewandelt.
Alle Argumente werden als einzelne Einträge in der Eigenschaft [`values`](/de/docs/Web/API/CSSMathProduct/values) gespeichert.

## Syntax

```js-nolint
new CSSMathProduct(arg1)
new CSSMathProduct(arg1, arg2)
new CSSMathProduct(arg1, arg2, /* …, */ argN)
```

### Parameter

- `arg1`, …, `argN`
  - : Eine oder mehrere Zahlen oder [`CSSNumericValue`](/de/docs/Web/API/CSSNumericValue)-Objekte.

### Ausnahmen

- `SyntaxError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn keine Argumente übergeben werden.
- {{jsxref("TypeError")}}
  - : Wird ausgelöst, wenn die Typen von `arg1`, …, `argN` nicht zu einem Produkt kombiniert werden können.
    Dies kommt selten vor: Die Multiplikation von Werten mit unterschiedlichen Einheiten (beispielsweise einer Länge mit einer Zeit) ist zulässig und ergibt einen zusammengesetzten Typ.

## Beispiele

### Grundlegende Verwendung

Der folgende Code erstellt aus zwei Werten eine `CSSMathProduct`-Instanz und liest anschließend ihre Eigenschaften `operator` und `values` aus.

```js
const product = new CSSMathProduct(CSS.px(10), CSS.percent(50));

console.log(product.constructor.name); // "CSSMathProduct"
console.log(product.operator); // 'product'
console.log(product.values); // CSSNumericArray {0: CSSUnitValue, 1: CSSUnitValue, length: 2}
console.log(product.values[0]); // CSSUnitValue {value: 10, unit: "px"}
```

### Keine Argumente

Der Konstruktor löst einen `SyntaxError` aus, wenn er ohne Argumente aufgerufen wird.

```js
try {
  new CSSMathProduct();
} catch (e) {
  console.log(e instanceof DOMException); // true
  console.log(e.name); // "SyntaxError"
}
```

### Umgang mit inkompatiblen Prozentwerten

Die Multiplikation einer Länge mit einer Zeit ergibt einen gültigen (wenn auch ungewöhnlichen) zusammengesetzten Typ. Anders als bei der Addition müssen die Argumente bei der Multiplikation nicht dieselbe Dimension haben.

```js
const compound = new CSSMathProduct(CSS.px(10), CSS.s(2));

console.log(compound.constructor.name); // "CSSMathProduct"
console.log(compound.toString()); // "calc(10px * 2s)"
```

Ein `TypeError` kann in dem eher konstruierten Fall auftreten, dass zwei oder mehr Argumente selbst zusammengesetzte Werte sind, die jeweils einen Prozentwert mit einer anderen Einheit kombinieren, und ihre Prozentwerte im Produkt nicht zu einem kompatiblen Typ aufgelöst werden können.
Im folgenden Code kombiniert `percentageLength` einen Prozentwert mit einer Länge (sodass sein Prozentwert als `"length"` aufgelöst wird), und `percentageAngle` kombiniert einen Prozentwert mit einem Winkel (sodass sein Prozentwert als `"angle"` aufgelöst wird).
Ihre Multiplikation schlägt fehl, weil ihre Prozentwerte nicht zu einem gemeinsamen Typ aufgelöst werden können.

```js
const percentageLength = CSS.percent(50).add(CSS.px(10)); // percentage resolves to "length"
const percentageAngle = CSS.percent(50).add(CSS.deg(10)); // percentage resolves to "angle"

try {
  new CSSMathProduct(percentageLength, percentageAngle);
} catch (e) {
  console.log(e instanceof TypeError); // true
  console.log(e.message);
}
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
