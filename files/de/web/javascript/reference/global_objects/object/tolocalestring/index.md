---
title: Object.prototype.toLocaleString()
short-title: toLocaleString()
slug: Web/JavaScript/Reference/Global_Objects/Object/toLocaleString
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die Methode **`toLocaleString()`** von {{jsxref("Object")}}-Instanzen gibt einen String zurück, der dieses Objekt repräsentiert. Abgeleitete Objekte sollen diese Methode überschreiben, um eine gebietsschemaspezifische Darstellung bereitzustellen.

{{InteractiveExample("JavaScript Demo: Object.prototype.toLocaleString()")}}

```js interactive-example
const date = new Date(Date.UTC(2012, 11, 20, 3, 0, 0));

console.log(date.toLocaleString("ar-EG"));
// Expected output (in UTC): "٢٠‏/١٢‏/٢٠١٢، ٣:٠٠:٠٠ ص"

const number = 123456.789;

console.log(number.toLocaleString("de-DE"));
// Expected output: "123.456,789"
```

## Syntax

```js-nolint
toLocaleString()
```

### Parameter

Keine. Von allen Objekten, die diese Methode überschreiben, wird jedoch erwartet, dass sie höchstens zwei Parameter akzeptieren, die `locales` und `options` entsprechen, wie etwa bei {{jsxref("Number.prototype.toLocaleString")}}. Die Parameterpositionen sollten nicht für andere Zwecke verwendet werden.

### Rückgabewert

Der Rückgabewert des Aufrufs von `this.toString()`.

## Beschreibung

Alle Objekte, die von `Object.prototype` erben (also alle außer [Objekten mit `null` als Prototyp](/de/docs/Web/JavaScript/Reference/Global_Objects/Object#null-prototype_objects)), erben die Methode `toLocaleString()`. Die Methode `toLocaleString` von {{jsxref("Object")}} gibt das Ergebnis des Aufrufs von {{jsxref("Object/toString", "this.toString()")}} zurück.

Diese Funktion stellt Objekten eine allgemeine Methode `toLocaleString` zur Verfügung, auch wenn nicht alle sie verwenden. In der Kernsprache überschreiben die folgenden integrierten Objekte `toLocaleString`, um eine gebietsschemaspezifische Formatierung bereitzustellen:

- {{jsxref("Array")}}: {{jsxref("Array.prototype.toLocaleString()")}}
- {{jsxref("Number")}}: {{jsxref("Number.prototype.toLocaleString()")}}
- {{jsxref("Date")}}: {{jsxref("Date.prototype.toLocaleString()")}}
- {{jsxref("TypedArray")}}: {{jsxref("TypedArray.prototype.toLocaleString()")}}
- {{jsxref("BigInt")}}: {{jsxref("BigInt.prototype.toLocaleString()")}}

## Beispiele

### Verwendung der grundlegenden Methode toLocaleString()

Die grundlegende Methode `toLocaleString()` ruft lediglich `toString()` auf.

```js
const obj = {
  toString() {
    return "My Object";
  },
};
console.log(obj.toLocaleString()); // "My Object"
```

### Überschreibung von toLocaleString() bei Array

{{jsxref("Array.prototype.toLocaleString()")}} wird verwendet, um die Werte eines Arrays als String auszugeben. Dazu wird für jedes Element dessen Methode `toLocaleString()` aufgerufen und die Ergebnisse werden mit einem gebietsschemaspezifischen Trennzeichen verbunden. Zum Beispiel:

```js
const testArray = [4, 7, 10];

const euroPrices = testArray.toLocaleString("fr", {
  style: "currency",
  currency: "EUR",
});
// "4,00 €,7,00 €,10,00 €"
```

### Überschreibung von toLocaleString() bei Date

{{jsxref("Date.prototype.toLocaleString()")}} wird verwendet, um Datumsangaben in einer für bestimmte Gebietsschemas geeigneteren Form auszugeben. Zum Beispiel:

```js
const testDate = new Date();
// "Fri May 29 2020 18:04:24 GMT+0100 (British Summer Time)"

const deDate = testDate.toLocaleString("de");
// "29.5.2020, 18:04:24"

const frDate = testDate.toLocaleString("fr");
// "29/05/2020, 18:04:24"
```

### Überschreibung von toLocaleString() bei Number

{{jsxref("Number.prototype.toLocaleString()")}} wird verwendet, um Zahlen in einer für bestimmte Gebietsschemas geeigneteren Form auszugeben, beispielsweise mit den richtigen Trennzeichen. Zum Beispiel:

```js
const testNumber = 2901234564;
// "2901234564"

const deNumber = testNumber.toLocaleString("de");
// "2.901.234.564"

const frNumber = testNumber.toLocaleString("fr");
// "2 901 234 564"
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("Object.prototype.toString()")}}
