---
title: "CSSMathMax: CSSMathMax()-Konstruktor"
short-title: CSSMathMax()
slug: Web/API/CSSMathMax/CSSMathMax
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

Der **`CSSMathMax()`**-Konstruktor erstellt ein neues [`CSSMathMax`](/de/docs/Web/API/CSSMathMax)-Objekt, das die CSS-Funktion {{CSSXref('max', 'max()')}} repräsentiert.

## Syntax

```js-nolint
new CSSMathMax(arg1)
new CSSMathMax(arg1, arg2)
new CSSMathMax(arg1, arg2, /* …, */ argN)
```

### Parameter

- `arg1`, …, `argN`
  - : Eine Liste von Zahlen oder [`CSSNumericValue`](/de/docs/Web/API/CSSNumericValue)-Objekten.

### Ausnahmen

- `SyntaxError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn keine Argumente übergeben werden.
- {{jsxref("TypeError")}}
  - : Wird ausgelöst, wenn `arg1`, …, `argN` inkompatible Typen haben (beispielsweise wenn ein {{cssxref('length')}}-Wert mit einem {{cssxref('angle')}}-Wert kombiniert wird), sodass kein gemeinsamer Typ für den Vergleich bestimmt werden kann.

## Beispiele

### Grundlegende Verwendung

Der folgende Code erstellt eine `CSSMathMax`-Instanz aus drei Werten und liest anschließend ihre Eigenschaften `operator` und `values` aus.

```js
const max = new CSSMathMax(CSS.px(10), CSS.em(5), CSS.percent(50));

console.log(max.constructor.name); // "CSSMathMax"
console.log(max.operator); // 'max'
console.log(max.values); // CSSNumericArray {0: CSSUnitValue, 1: CSSUnitValue, 2: CSSUnitValue, length: 3}
console.log(max.values[0]); // CSSUnitValue {value: 10, unit: "px"}
```

### Umgang mit inkompatiblen Typen

Der Konstruktor löst einen `TypeError` aus, wenn die Werte nicht in einen kompatiblen Typ aufgelöst werden können.
Im folgenden Code kombinieren wir einen Längenwert mit einem Zeitwert und protokollieren den Fehler.

```js
try {
  // Mixes a length (px) with a time (s): incompatible types
  new CSSMathMax(CSS.px(10), CSS.s(2));
} catch (e) {
  console.log(e instanceof TypeError); // true
  console.log(e.message);
}
```

### Keine Argumente

Der Konstruktor löst einen `SyntaxError` aus, wenn er ohne Argumente aufgerufen wird.

```js
try {
  new CSSMathMax();
} catch (e) {
  console.log(e instanceof DOMException); // true
  console.log(e.name); // "SyntaxError"
}
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
