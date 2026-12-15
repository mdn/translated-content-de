---
title: String.prototype.trim()
short-title: trim()
slug: Web/JavaScript/Reference/Global_Objects/String/trim
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die Methode **`trim()`** von {{jsxref("String")}}-Werten entfernt Leerraumzeichen an beiden Enden der Zeichenfolge und gibt eine neue Zeichenfolge zurück, ohne die ursprüngliche Zeichenfolge zu verändern.

Um eine neue Zeichenfolge zurückzugeben, bei der Leerraumzeichen nur an einem Ende entfernt wurden, verwenden Sie {{jsxref("String/trimStart", "trimStart()")}} oder {{jsxref("String/trimEnd", "trimEnd()")}}.

{{InteractiveExample("JavaScript Demo: String.prototype.trim()")}}

```js interactive-example
const greeting = "   Hello world!   ";

console.log(greeting);
// Expected output: "   Hello world!   "

console.log(greeting.trim());
// Expected output: "Hello world!"
```

## Syntax

```js-nolint
trim()
```

### Parameter

Keine.

### Rückgabewert

Eine neue Zeichenfolge, die `str` ohne Leerraumzeichen am Anfang und Ende enthält. Zu Leerraumzeichen zählen [White-Space-Zeichen](/de/docs/Web/JavaScript/Reference/Lexical_grammar#white_space) und [Zeilenabschlusszeichen](/de/docs/Web/JavaScript/Reference/Lexical_grammar#line_terminators).

Auch wenn `str` weder am Anfang noch am Ende Leerraumzeichen enthält, wird eine neue Zeichenfolge zurückgegeben (im Wesentlichen eine Kopie von `str`).

## Beispiele

### trim() verwenden

Das folgende Beispiel entfernt Leerraumzeichen an beiden Enden von `str`.

```js
const str = "   foo  ";
console.log(str.trim()); // 'foo'
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("String.prototype.trimStart()")}}
- {{jsxref("String.prototype.trimEnd()")}}
