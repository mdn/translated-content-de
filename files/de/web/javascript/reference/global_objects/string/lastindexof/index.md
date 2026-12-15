---
title: String.prototype.lastIndexOf()
short-title: lastIndexOf()
slug: Web/JavaScript/Reference/Global_Objects/String/lastIndexOf
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die Methode **`lastIndexOf()`** von {{jsxref("String")}}-Werten durchsucht diesen String und gibt den Index des letzten Vorkommens des angegebenen Teilstrings zurück. Sie akzeptiert eine optionale Startposition und gibt den Index des letzten Vorkommens zurück, der kleiner oder gleich der angegebenen Zahl ist.

{{InteractiveExample("JavaScript Demo: String.prototype.lastIndexOf()")}}

```js interactive-example
const paragraph = "I think Ruth's dog is cuter than your dog!";

const searchTerm = "dog";

console.log(
  `Index of the last "${searchTerm}" is ${paragraph.lastIndexOf(searchTerm)}`,
);
// Expected output: 'Index of the last "dog" is 38'
```

## Syntax

```js-nolint
lastIndexOf(searchString)
lastIndexOf(searchString, position)
```

### Parameter

- `searchString`
  - : Der zu suchende Teilstring. Alle Werte werden [in Strings umgewandelt](/de/docs/Web/JavaScript/Reference/Global_Objects/String#string_coercion). Wenn Sie den Parameter weglassen oder `undefined` übergeben, sucht `lastIndexOf()` daher nach dem String `"undefined"`, was selten beabsichtigt ist.

- `position` {{optional_inline}}
  - : Die Methode gibt den Index des letzten Vorkommens des angegebenen Teilstrings an einer Position zurück, die kleiner oder gleich `position` ist. Der Standardwert für `position` ist `Infinity`. Ist `position` größer als die Länge des aufrufenden Strings, durchsucht die Methode den gesamten String. Ist `position` kleiner als `0`, verhält sich die Methode wie bei `0`: Sie sucht den angegebenen Teilstring nur an Index `0`.
    - `'hello world hello'.lastIndexOf('world', 4)` gibt `-1` zurück: Der Teilstring `world` kommt zwar an Index `6` vor, diese Position ist aber nicht kleiner oder gleich `4`.

    - `'hello world hello'.lastIndexOf('hello', 99)` gibt `12` zurück: Das letzte Vorkommen von `hello` an einer Position kleiner oder gleich `99` befindet sich an Position `12`.

    - `'hello world hello'.lastIndexOf('hello', 0)` und `'hello world hello'.lastIndexOf('hello', -5)` geben beide `0` zurück: In beiden Fällen sucht die Methode nur an Index `0` nach `hello`.

### Rückgabewert

Der Index des letzten gefundenen Vorkommens von `searchString` oder `-1`, wenn kein Vorkommen gefunden wurde.

## Beschreibung

Strings sind nullindiziert: Der Index des ersten Zeichens eines Strings ist `0`, der Index des letzten Zeichens entspricht der Länge des Strings minus 1.

```js
"canal".lastIndexOf("a"); // returns 3
"canal".lastIndexOf("a", 2); // returns 1
"canal".lastIndexOf("a", 0); // returns -1
"canal".lastIndexOf("x"); // returns -1
"canal".lastIndexOf("c", -5); // returns 0
"canal".lastIndexOf("c", 0); // returns 0
"canal".lastIndexOf(""); // returns 5
"canal".lastIndexOf("", 2); // returns 2
```

### Groß- und Kleinschreibung

Die Methode `lastIndexOf()` unterscheidet zwischen Groß- und Kleinschreibung. Der folgende Ausdruck gibt beispielsweise `-1` zurück:

```js
"Blue Whale, Killer Whale".lastIndexOf("blue"); // returns -1
```

## Beispiele

### indexOf() und lastIndexOf() verwenden

Das folgende Beispiel verwendet {{jsxref("String/indexOf", "indexOf()")}} und `lastIndexOf()`, um Werte im String `"Brave, Brave New World"` zu finden.

```js
const anyString = "Brave, Brave New World";

console.log(anyString.indexOf("Brave")); // 0
console.log(anyString.lastIndexOf("Brave")); // 7
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("String.prototype.charAt()")}}
- {{jsxref("String.prototype.indexOf()")}}
- {{jsxref("String.prototype.split()")}}
- {{jsxref("Array.prototype.indexOf()")}}
- {{jsxref("Array.prototype.lastIndexOf()")}}
