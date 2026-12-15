---
title: Symbol.prototype.toString()
short-title: toString()
slug: Web/JavaScript/Reference/Global_Objects/Symbol/toString
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die Methode **`toString()`** von {{jsxref("Symbol")}}-Werten gibt eine Zeichenfolge zurück, die den Symbolwert darstellt.

{{InteractiveExample("JavaScript Demo: Symbol.prototype.toString()")}}

```js interactive-example
console.log(Symbol("desc").toString());
// Expected output: "Symbol(desc)"

console.log(Symbol.iterator.toString());
// Expected output: "Symbol(Symbol.iterator)"

console.log(Symbol.for("foo").toString());
// Expected output: "Symbol(foo)"

console.log(Symbol("foo") + "bar");
// Expected output (Firefox): TypeError: can't convert symbol to string
```

## Syntax

```js-nolint
toString()
```

### Parameter

Keine.

### Rückgabewert

Eine Zeichenfolge, die den angegebenen Symbolwert darstellt.

## Beschreibung

Das {{jsxref("Symbol")}}-Objekt überschreibt die Methode `toString` von {{jsxref("Object")}}; es erbt {{jsxref("Object.prototype.toString()")}} nicht. Für `Symbol`-Werte gibt die Methode `toString` eine beschreibende Zeichenfolge in der Form `"Symbol(description)"` zurück, wobei `description` die [Beschreibung](/de/docs/Web/JavaScript/Reference/Global_Objects/Symbol/description) des Symbols ist.

Die Methode `toString()` erfordert, dass ihr `this`-Wert ein `Symbol`-Primitivwert oder ein `Symbol`-Wrapper-Objekt ist. Bei anderen `this`-Werten löst sie einen {{jsxref("TypeError")}} aus, ohne zu versuchen, diese in Symbolwerte umzuwandeln.

Da `Symbol` über eine Methode [`[Symbol.toPrimitive]()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Symbol/Symbol.toPrimitive) verfügt, hat diese bei der [Umwandlung eines `Symbol`-Objekts in eine Zeichenfolge](/de/docs/Web/JavaScript/Reference/Global_Objects/String#string_coercion) immer Vorrang vor `toString()`. Da `Symbol.prototype[Symbol.toPrimitive]()` jedoch einen Symbol-Primitivwert zurückgibt und Symbol-Primitivwerte bei einer impliziten Umwandlung in eine Zeichenfolge einen {{jsxref("TypeError")}} auslösen, wird die Methode `toString()` von der Sprache niemals implizit aufgerufen. Um ein Symbol als Zeichenfolge darzustellen, müssen Sie dessen Methode `toString()` ausdrücklich aufrufen oder die Funktion [`String()`](/de/docs/Web/JavaScript/Reference/Global_Objects/String/String#using_string_to_stringify_a_symbol) verwenden.

## Beispiele

### Verwendung von toString()

```js
Symbol("desc").toString(); // "Symbol(desc)"

// well-known symbols
Symbol.iterator.toString(); // "Symbol(Symbol.iterator)"

// global symbols
Symbol.for("foo").toString(); // "Symbol(foo)"
```

### Impliziter Aufruf von toString()

Die einzige Möglichkeit, JavaScript dazu zu bringen, bei einem Symbol-Wrapper-Objekt implizit `toString()` statt [`[Symbol.toPrimitive]()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Symbol/Symbol.toPrimitive) aufzurufen, besteht darin, zuvor die Methode `[Symbol.toPrimitive]()` zu [löschen](/de/docs/Web/JavaScript/Reference/Operators/delete).

> [!WARNING]
> Sie sollten dies in der Praxis nicht tun. Verändern Sie integrierte Objekte niemals, es sei denn, Sie wissen genau, was Sie tun.

```js
delete Symbol.prototype[Symbol.toPrimitive];
console.log(`${Object(Symbol("foo"))}`); // "Symbol(foo)"
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("Object.prototype.toString()")}}
