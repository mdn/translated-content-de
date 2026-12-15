---
title: Symbol.unscopables
short-title: unscopables
slug: Web/JavaScript/Reference/Global_Objects/Symbol/unscopables
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die statische Dateneigenschaft **`Symbol.unscopables`** repräsentiert das [bekannte Symbol](/de/docs/Web/JavaScript/Reference/Global_Objects/Symbol#well-known_symbols) `Symbol.unscopables`. Die {{jsxref("Statements/with", "with")}}-Anweisung sucht auf dem Scope-Objekt nach diesem Symbol. Die zugehörige Eigenschaft enthält eine Sammlung von Eigenschaften, die innerhalb der `with`-Umgebung nicht zu Bindungen werden sollen.

{{InteractiveExample("JavaScript Demo: Symbol.unscopables")}}

```js interactive-example
const object = {
  foo: 42,
};

object[Symbol.unscopables] = {
  foo: true,
};

with (object) {
  console.log(foo);
  // Expected output: ReferenceError: foo is not defined
}
```

## Wert

Das bekannte Symbol `Symbol.unscopables`.

{{js_property_attributes(0, 0, 0)}}

## Beschreibung

Das Symbol `[Symbol.unscopables]` (zugänglich über `Symbol.unscopables`) kann auf jedem Objekt definiert werden, um zu verhindern, dass Eigenschaftsnamen als lexikalische Variablen in Bindungen einer [`with`](/de/docs/Web/JavaScript/Reference/Statements/with)-Umgebung verfügbar werden. Beachten Sie, dass `with`-Anweisungen im [Strict Mode](/de/docs/Web/JavaScript/Reference/Strict_mode) nicht verfügbar sind und dieses Symbol dort wahrscheinlich nicht benötigt wird.

Wenn Sie eine Eigenschaft des `[Symbol.unscopables]`-Objekts auf `true` (oder einen anderen {{Glossary("Truthy", "Truthy-Wert")}}) setzen, wird die entsprechende Eigenschaft des `with`-Scope-Objekts vom Scope ausgeschlossen und somit nicht in den Scope des `with`-Anweisungsblocks aufgenommen. Wenn Sie eine Eigenschaft auf `false` (oder einen anderen {{Glossary("Falsy", "Falsy-Wert")}}) setzen, bleibt sie im Scope verfügbar und erscheint als lexikalische Variable.

Bei der Entscheidung, ob `x` vom Scope ausgeschlossen ist, wird die gesamte Prototypkette der Eigenschaft `[Symbol.unscopables]` nach einer Eigenschaft namens `x` durchsucht. Wenn Sie `[Symbol.unscopables]` als einfaches Objekt deklarieren, würden daher auch Eigenschaften von `Object.prototype` wie [`toString`](/de/docs/Web/JavaScript/Reference/Global_Objects/Object/toString) vom Scope ausgeschlossen. Das kann zu Abwärtsinkompatibilität mit älterem Code führen, der davon ausgeht, dass diese Eigenschaften normalerweise im Scope verfügbar sind (siehe [das folgende Beispiel](#avoid_using_a_non-null-prototype_object_as_symbol.unscopables)). Es empfiehlt sich, für Ihre eigene `[Symbol.unscopables]`-Eigenschaft `null` als Prototyp zu verwenden, wie es bei [`Array.prototype[Symbol.unscopables]`](/de/docs/Web/JavaScript/Reference/Global_Objects/Array/Symbol.unscopables) der Fall ist.

Dieses Protokoll wird auch von DOM-APIs wie [`Element.prototype.append()`](/de/docs/Web/API/Element/append) verwendet.

## Beispiele

### Scope in `with`-Anweisungen

Der folgende Code funktioniert in ES5 und älteren Versionen problemlos. In ECMAScript 2015 wurde jedoch die Methode {{jsxref("Array.prototype.values()")}} eingeführt. Dadurch würde „values“ innerhalb einer `with`-Umgebung nun auf die Methode `Array.prototype.values()` verweisen und nicht mehr auf die Variable außerhalb der `with`-Anweisung.

```js
var values = [];

with (values) {
  // If [Symbol.unscopables] did not exist, values would become
  // Array.prototype.values starting with ECMAScript 2015.
  // And an error would have occurred.
  values.push("something");
}
```

Als `Array.prototype.values()` hinzugefügt wurde, führte Code mit `with (values)` auf einigen Websites in Firefox zu Fehlfunktionen ([Firefox-Bug 883914](https://bugzil.la/883914)). Daraus folgt außerdem, dass jede künftig hinzugefügte Array-Methode bestehenden Code beeinträchtigen könnte, wenn sie den `with`-Scope implizit verändert. Deshalb wurde das Symbol `[Symbol.unscopables]` eingeführt und auf `Array` als [`Array.prototype[Symbol.unscopables]`](/de/docs/Web/JavaScript/Reference/Global_Objects/Array/Symbol.unscopables) implementiert. Es verhindert, dass bestimmte Array-Methoden in den Scope der `with`-Anweisung aufgenommen werden.

### Vom Scope ausgeschlossene Eigenschaften in Objekten

Sie können `[Symbol.unscopables]` auch für Ihre eigenen Objekte festlegen.

```js
const obj = {
  foo: 1,
  bar: 2,
  baz: 3,
};

obj[Symbol.unscopables] = {
  // Make the object have `null` prototype to prevent
  // `Object.prototype` methods from being unscopable
  __proto__: null,
  // `foo` will be scopable
  foo: false,
  // `bar` will be unscopable
  bar: true,
  // `baz` is omitted; because `undefined` is falsy, it is also scopable (default)
};

with (obj) {
  console.log(foo); // 1
  console.log(bar); // ReferenceError: bar is not defined
  console.log(baz); // 3
}
```

### Vermeiden Sie Objekte mit einem Prototyp ungleich `null` als `[Symbol.unscopables]`

Wenn Sie `[Symbol.unscopables]` als einfaches Objekt deklarieren, ohne dessen Prototyp zu entfernen, kann dies zu schwer erkennbaren Fehlern führen. Betrachten Sie den folgenden Code, der vor der Einführung von `[Symbol.unscopables]` funktionierte:

```js
const character = {
  name: "Yoda",
  toString: function () {
    return "Use with statements, you must not";
  },
};

with (character) {
  console.log(name + ' says: "' + toString() + '"'); // Yoda says: "Use with statements, you must not"
}
```

Um die Abwärtskompatibilität zu erhalten, fügen Sie beim Hinzufügen weiterer Eigenschaften zu `character` eine `[Symbol.unscopables]`-Eigenschaft hinzu. Naheliegend wäre folgende Vorgehensweise:

```js example-bad
const character = {
  name: "Yoda",
  toString: function () {
    return "Use with statements, you must not";
  },
  student: "Luke",
  [Symbol.unscopables]: {
    // Make `student` unscopable
    student: true,
  },
};
```

Dadurch funktioniert der obige Code jedoch nicht mehr:

```js
with (character) {
  console.log(name + ' says: "' + toString() + '"'); // Yoda says: "[object Undefined]"
}
```

Der Grund: Die Suche nach `character[Symbol.unscopables].toString` liefert [`Object.prototype.toString()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Object/toString) zurück. Dies ist ein Truthy-Wert, sodass der Aufruf von `toString()` in der `with()`-Anweisung stattdessen auf `globalThis.toString()` verweist. Da der Aufruf ohne ein [`this`](/de/docs/Web/JavaScript/Reference/Operators/this) erfolgt, ist `this` gleich `undefined`, und der Aufruf gibt `[object Undefined]` zurück.

Selbst wenn `character` die Methode nicht überschreibt, ändert ihr Ausschluss aus dem Scope den Wert von `this`.

```js
const proto = {};
const obj = { __proto__: proto };

with (proto) {
  console.log(isPrototypeOf(obj)); // true; `isPrototypeOf` is scoped and `this` is `proto`
}

proto[Symbol.unscopables] = {};

with (proto) {
  console.log(isPrototypeOf(obj)); // TypeError: Cannot convert undefined or null to object
  // `isPrototypeOf` is unscoped and `this` is undefined
}
```

Stellen Sie daher stets sicher, dass `[Symbol.unscopables]` nur die Eigenschaften enthält, die Sie vom Scope ausschließen möchten, und keine Eigenschaften von `Object.prototype`.

```js example-good
const character = {
  name: "Yoda",
  toString: function () {
    return "Use with statements, you must not";
  },
  student: "Luke",
  [Symbol.unscopables]: {
    // Make the object have `null` prototype to prevent
    // `Object.prototype` methods from being unscopable
    __proto__: null,
    // Make `student` unscopable
    student: true,
  },
};
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Array.prototype[Symbol.unscopables]`](/de/docs/Web/JavaScript/Reference/Global_Objects/Array/Symbol.unscopables)
- [`with`](/de/docs/Web/JavaScript/Reference/Statements/with)
- [`Element.prototype.append()`](/de/docs/Web/API/Element/append)
