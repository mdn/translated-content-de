---
title: Array.prototype.toLocaleString()
short-title: toLocaleString()
slug: Web/JavaScript/Reference/Global_Objects/Array/toLocaleString
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die Methode **`toLocaleString()`** von {{jsxref("Array")}}-Instanzen gibt einen String zurück, der die Elemente des Arrays darstellt. Die Elemente werden mithilfe ihrer `toLocaleString`-Methoden in Strings umgewandelt. Diese Strings werden durch ein gebietsschemaspezifisches Trennzeichen (etwa ein Komma „,“) voneinander getrennt.

{{InteractiveExample("JavaScript Demo: Array.prototype.toLocaleString()", "shorter")}}

```js interactive-example
const array = [1, "a", new Date("21 Dec 1997 14:12:00 UTC")];
const localeString = array.toLocaleString("en", { timeZone: "UTC" });

console.log(localeString);
// Expected output: "1,a,12/21/1997, 2:12:00 PM"
// This assumes "en" locale and UTC timezone - your results may vary
```

## Syntax

```js-nolint
toLocaleString()
toLocaleString(locales)
toLocaleString(locales, options)
```

### Parameter

- `locales` {{optional_inline}}
  - : Ein String mit einem {{Glossary("BCP_47_language_tag", "BCP-47-Sprachtag")}} oder ein Array solcher Strings. Informationen zur allgemeinen Form und Interpretation des Arguments `locales` finden Sie in der [Parameterbeschreibung auf der Hauptseite zu `Intl`](/de/docs/Web/JavaScript/Reference/Global_Objects/Intl#locales_argument).
- `options` {{optional_inline}}
  - : Ein Objekt mit Konfigurationseigenschaften. Welche Eigenschaften Sie hier angeben können, hängt von den Elementen ab, die umgewandelt werden. Für Zahlen siehe beispielsweise {{jsxref("Number.prototype.toLocaleString()")}}.

### Rückgabewert

Ein String, der die Elemente des Arrays darstellt.

## Beschreibung

Die Methode `Array.prototype.toLocaleString` durchläuft die Elemente des Arrays, ruft für jedes Element dessen `toLocaleString`-Methode mit den angegebenen Parametern `locales` und `options` auf und fügt die Ergebnisse mit einem implementierungsabhängigen Trennzeichen (etwa einem Komma „,“) zusammen.

> [!NOTE]
> Die Argumente `locales` und `options` bestimmen nicht das Trennzeichen zwischen den Array-Elementen; sie werden lediglich an die `toLocaleString()`-Methode jedes Elements übergeben. Das tatsächliche Trennzeichen (üblicherweise ein Komma) hängt allein vom aktuellen Gebietsschema der Host-Umgebung ab. Wenn Sie eine gebietsschemaspezifische Formatierung von Listen benötigen, verwenden Sie stattdessen {{jsxref("Intl.ListFormat")}}.

Ist ein Element `undefined` oder `null`, wird es in einen leeren String umgewandelt statt in den String `"null"` oder `"undefined"`.

Bei [Arrays mit Lücken](/de/docs/Web/JavaScript/Guide/Indexed_collections#sparse_arrays) behandelt die Methode `toLocaleString()` leere Positionen so, als hätten sie den Wert `undefined`.

Die Methode `toLocaleString()` ist [generisch](/de/docs/Web/JavaScript/Reference/Global_Objects/Array#generic_array_methods). Sie erwartet lediglich, dass der Wert von `this` eine `length`-Eigenschaft und Eigenschaften mit ganzzahligen Schlüsseln besitzt.

## Beispiele

### Verwendung von locales und options

Die Elemente des Arrays werden mithilfe ihrer `toLocaleString`-Methoden in Strings umgewandelt. Beispielsweise ruft der folgende Code implizit die Methode {{jsxref("Number.prototype.toLocaleString()")}} auf, um für die Strings und Zahlen im Array `prices` Währungsangaben darzustellen:

```js
const prices = ["￥7", 500, 8123, 12];
prices.toLocaleString("ja-JP", { style: "currency", currency: "JPY" });

// "￥7,￥500,￥8,123,￥12"
```

### Listentrennzeichen

Der Parameter `locales` hat keinen Einfluss auf das Listentrennzeichen. Um die Listenformatierung festzulegen, verwenden Sie stattdessen {{jsxref("Intl.ListFormat")}}.

```js
const nums = [8888, 9999];
console.log(nums.toLocaleString("zh")); // "8,888,9,999"

const formatter = new Intl.ListFormat("zh", {
  type: "conjunction",
  style: "narrow",
});
console.log(formatter.format(nums.map((x) => x.toLocaleString("zh"))));
// "8,888、9,999"
```

### Verwendung von toLocaleString() bei Arrays mit Lücken

`toLocaleString()` behandelt leere Positionen wie `undefined` und erzeugt ein zusätzliches Trennzeichen:

```js
console.log([1, , 3].toLocaleString()); // '1,,3'
```

### Aufruf von toLocaleString() bei Objekten, die keine Arrays sind

Die Methode `toLocaleString()` liest die `length`-Eigenschaft von `this` und greift dann auf jede Eigenschaft zu, deren Schlüssel eine nichtnegative ganze Zahl kleiner als `length` ist.

```js
const arrayLike = {
  length: 3,
  0: 1,
  1: 2,
  2: 3,
  3: 4, // ignored by toLocaleString() since length is 3
};
console.log(Array.prototype.toLocaleString.call(arrayLike));
// 1,2,3
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Leitfaden zu [indizierten Sammlungen](/de/docs/Web/JavaScript/Guide/Indexed_collections)
- {{jsxref("Array")}}
- {{jsxref("Array.prototype.toString()")}}
- {{jsxref("TypedArray.prototype.toLocaleString()")}}
- {{jsxref("Intl")}}
- {{jsxref("Intl.ListFormat")}}
- {{jsxref("Object.prototype.toLocaleString()")}}
- {{jsxref("Number.prototype.toLocaleString()")}}
- {{jsxref("Temporal/PlainDate/toLocaleString", "Temporal.PlainDate.prototype.toLocaleString()")}}
