---
title: String.prototype.indexOf()
short-title: indexOf()
slug: Web/JavaScript/Reference/Global_Objects/String/indexOf
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die Methode **`indexOf()`** von {{jsxref("String")}}-Werten durchsucht diesen String und gibt den Index des ersten Vorkommens des angegebenen Teilstrings zurück. Sie akzeptiert optional eine Startposition und gibt dann den Index des ersten Vorkommens zurück, dessen Position größer oder gleich der angegebenen Zahl ist.

{{InteractiveExample("JavaScript Demo: String.prototype.indexOf()", "taller")}}

```js interactive-example
const paragraph = "I think Ruth's dog is cuter than your dog!";

const searchTerm = "dog";
const indexOfFirst = paragraph.indexOf(searchTerm);

console.log(`The index of the first "${searchTerm}" is ${indexOfFirst}`);
// Expected output: 'The index of the first "dog" is 15'

console.log(
  `The index of the second "${searchTerm}" is ${paragraph.indexOf(
    searchTerm,
    indexOfFirst + 1,
  )}`,
);
// Expected output: 'The index of the second "dog" is 38'
```

## Syntax

```js-nolint
indexOf(searchString)
indexOf(searchString, position)
```

### Parameter

- `searchString`
  - : Der Teilstring, nach dem gesucht werden soll. Alle Werte werden [in Strings umgewandelt](/de/docs/Web/JavaScript/Reference/Global_Objects/String#string_coercion). Wenn Sie den Parameter weglassen oder `undefined` übergeben, sucht `indexOf()` daher nach dem String `"undefined"` – was selten beabsichtigt ist.

- `position` {{optional_inline}}
  - : Die Methode gibt den Index des ersten Vorkommens des angegebenen Teilstrings an einer Position zurück, die größer oder gleich `position` ist. Der Standardwert für `position` ist `0`. Wenn `position` größer als die Länge des aufrufenden Strings ist, durchsucht die Methode den String überhaupt nicht. Ist `position` kleiner als null, verhält sich die Methode so, als wäre `position` gleich `0`.
    - `'hello world hello'.indexOf('o', -5)` gibt `4` zurück – denn die Methode verhält sich so, als wäre das zweite Argument `0`, und das erste Vorkommen von `o` an einer Position größer oder gleich `0` befindet sich an Position `4`.

    - `'hello world hello'.indexOf('world', 12)` gibt `-1` zurück – denn obwohl der Teilstring `world` bei Index `6` vorkommt, ist diese Position nicht größer oder gleich `12`.

    - `'hello world hello'.indexOf('o', 99)` gibt `-1` zurück – denn `99` ist größer als die Länge von `hello world hello`, sodass die Methode den String überhaupt nicht durchsucht.

### Rückgabewert

Der Index des ersten gefundenen Vorkommens von `searchString` oder `-1`, wenn kein Vorkommen gefunden wird.

#### Rückgabewert bei einem leeren Suchstring

Die Suche nach einem leeren Suchstring führt zu ungewöhnlichen Ergebnissen. Ohne zweites Argument oder wenn dessen Wert kleiner als die Länge des aufrufenden Strings ist, entspricht der Rückgabewert dem Wert des zweiten Arguments:

```js
"hello world".indexOf(""); // returns 0
"hello world".indexOf("", 0); // returns 0
"hello world".indexOf("", 3); // returns 3
"hello world".indexOf("", 8); // returns 8
```

Wenn der Wert des zweiten Arguments jedoch größer oder gleich der Länge des Strings ist, gibt die Methode die Länge des Strings zurück:

```js
"hello world".indexOf("", 11); // returns 11
"hello world".indexOf("", 13); // returns 11
"hello world".indexOf("", 22); // returns 11
```

Im ersten Fall verhält sich die Methode so, als hätte sie einen leeren String direkt nach der durch das zweite Argument angegebenen Position gefunden. Im zweiten Fall verhält sie sich so, als hätte sie einen leeren String am Ende des aufrufenden Strings gefunden.

## Beschreibung

Strings sind nullbasiert indiziert: Der Index des ersten Zeichens eines Strings ist `0`, und der Index des letzten Zeichens entspricht der Länge des Strings minus 1.

```js
"Blue Whale".indexOf("Blue"); // returns  0
"Blue Whale".indexOf("Wale"); // returns -1
"Blue Whale".indexOf("Whale", 0); // returns  5
"Blue Whale".indexOf("Whale", 5); // returns  5
"Blue Whale".indexOf("Whale", 7); // returns -1
"Blue Whale".indexOf(""); // returns  0
"Blue Whale".indexOf("", 9); // returns  9
"Blue Whale".indexOf("", 10); // returns 10
"Blue Whale".indexOf("", 11); // returns 10
```

Die Methode `indexOf()` unterscheidet zwischen Groß- und Kleinschreibung. Der folgende Ausdruck gibt beispielsweise `-1` zurück:

```js
"Blue Whale".indexOf("blue"); // returns -1
```

### Vorkommen prüfen

Um zu prüfen, ob ein bestimmter Teilstring in einem String vorkommt, testen Sie, ob der Rückgabewert ungleich `-1` ist:

```js
"Blue Whale".indexOf("Blue") !== -1; // true; found 'Blue' in 'Blue Whale'
"Blue Whale".indexOf("Wale") !== -1; // false; no 'Wale' in 'Blue Whale'
```

## Beispiele

### indexOf() verwenden

Das folgende Beispiel verwendet `indexOf()`, um Teilstrings im String `"Brave new world"` zu finden.

```js
const str = "Brave new world";

console.log(str.indexOf("w")); // 8
console.log(str.indexOf("new")); // 6
```

### indexOf() und Groß-/Kleinschreibung

Das folgende Beispiel definiert zwei String-Variablen.

Die Variablen enthalten denselben String, allerdings enthält der zweite String Großbuchstaben. Der erste Aufruf von [`console.log()`](/de/docs/Web/API/console/log_static) gibt `19` aus. Da `indexOf()` jedoch zwischen Groß- und Kleinschreibung unterscheidet, wird der String `"cheddar"` in `myCapString` nicht gefunden. Der zweite Aufruf von `console.log()` gibt daher `-1` aus.

```js
const myString = "brie, pepper jack, cheddar";
const myCapString = "Brie, Pepper Jack, Cheddar";

console.log(myString.indexOf("cheddar")); // 19
console.log(myCapString.indexOf("cheddar")); // -1
```

### Mit indexOf() die Vorkommen eines Buchstabens in einem String zählen

Das folgende Beispiel setzt `count` auf die Anzahl der Vorkommen des Buchstabens `e` im String `str`:

```js
const str = "To be, or not to be, that is the question.";
let count = 0;
let position = str.indexOf("e");

while (position !== -1) {
  count++;
  position = str.indexOf("e", position + 1);
}

console.log(count); // 4
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("String.prototype.charAt()")}}
- {{jsxref("String.prototype.lastIndexOf()")}}
- {{jsxref("String.prototype.includes()")}}
- {{jsxref("String.prototype.split()")}}
- {{jsxref("Array.prototype.indexOf()")}}
