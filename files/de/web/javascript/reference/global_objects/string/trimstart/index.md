---
title: String.prototype.trimStart()
short-title: trimStart()
slug: Web/JavaScript/Reference/Global_Objects/String/trimStart
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die Methode **`trimStart()`** von {{jsxref("String")}}-Werten entfernt Leerraum am Anfang dieses Strings und gibt einen neuen String zurück, ohne den ursprünglichen String zu verändern. `trimLeft()` ist ein Alias für diese Methode.

{{InteractiveExample("JavaScript Demo: String.prototype.trimStart()")}}

```js interactive-example
const greeting = "   Hello world!   ";

console.log(greeting);
// Expected output: "   Hello world!   "

console.log(greeting.trimStart());
// Expected output: "Hello world!   "
```

## Syntax

```js-nolint
trimStart()

trimLeft()
```

### Parameter

Keine.

### Rückgabewert

Ein neuer String, der `str` ohne den Leerraum am Anfang (auf der linken Seite) darstellt. Als Leerraum gelten [Leerraumzeichen](/de/docs/Web/JavaScript/Reference/Lexical_grammar#white_space) und [Zeilenabschlusszeichen](/de/docs/Web/JavaScript/Reference/Lexical_grammar#line_terminators).

Wenn `str` am Anfang keinen Leerraum enthält, wird dennoch ein neuer String zurückgegeben (im Wesentlichen eine Kopie von `str`).

### Aliasse

Nachdem {{jsxref("String/trim", "trim()")}} standardisiert worden war, implementierten Engines auch die nicht standardisierte Methode `trimLeft`. Um jedoch mit {{jsxref("String/padStart", "padStart()")}} konsistent zu sein, wurde bei der Standardisierung der Name `trimStart` gewählt. Aus Gründen der Webkompatibilität bleibt `trimLeft` ein Alias für `trimStart`; beide verweisen auf dasselbe Funktionsobjekt. In einigen Engines bedeutet das:

```js
String.prototype.trimLeft.name === "trimStart";
```

## Beispiele

### trimStart() verwenden

Das folgende Beispiel entfernt Leerraum am Anfang von `str`, nicht aber an dessen Ende.

```js
let str = "   foo  ";

console.log(str.length); // 8

str = str.trimStart();
console.log(str.length); // 5
console.log(str); // 'foo  '
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Polyfill für `String.prototype.trimStart` in `core-js`](https://core-js.io/docs/features/ecmascript/string-regexp)
- [Polyfill für `String.prototype.trimStart` von es-shims](https://www.npmjs.com/package/string.prototype.trimstart)
- {{jsxref("String.prototype.trim()")}}
- {{jsxref("String.prototype.trimEnd()")}}
