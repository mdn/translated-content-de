---
title: TypedArray.from()
short-title: from()
slug: Web/JavaScript/Reference/Global_Objects/TypedArray/from
l10n:
  sourceCommit: 6ab716ab935140cbe2c71c5dbc2d1641e6cb6707
---

Die statische Methode **`TypedArray.from()`** erstellt ein neues [Typed Array](/de/docs/Web/JavaScript/Reference/Global_Objects/TypedArray#typedarray_objects) aus einem arrayähnlichen oder iterierbaren Objekt. Diese Methode ist nahezu identisch mit {{jsxref("Array.from()")}}.

{{InteractiveExample("JavaScript Demo: TypedArray.from()", "shorter")}}

```js interactive-example
const int16 = Int16Array.from("12345");

console.log(int16);
// Expected output: Int16Array [1, 2, 3, 4, 5]
```

## Syntax

```js-nolint
TypedArray.from(arrayLike, mapFn)
TypedArray.from(arrayLike, mapFn, thisArg)
```

Dabei ist `TypedArray` eines der folgenden:

- {{jsxref("Int8Array")}}
- {{jsxref("Uint8Array")}}
- {{jsxref("Uint8ClampedArray")}}
- {{jsxref("Int16Array")}}
- {{jsxref("Uint16Array")}}
- {{jsxref("Int32Array")}}
- {{jsxref("Uint32Array")}}
- {{jsxref("Float16Array")}}
- {{jsxref("Float32Array")}}
- {{jsxref("Float64Array")}}
- {{jsxref("BigInt64Array")}}
- {{jsxref("BigUint64Array")}}

### Parameter

- `arrayLike`
  - : Ein iterierbares oder arrayähnliches Objekt, das in ein Typed Array umgewandelt werden soll.
- `mapFn` {{optional_inline}}
  - : Eine Funktion, die für jedes Element des Typed Arrays aufgerufen wird. Falls angegeben, wird jeder Wert vor dem Hinzufügen zum Array zunächst an diese Funktion übergeben. Statt des ursprünglichen Werts wird der Rückgabewert von `mapFn` zum Typed Array hinzugefügt. Die Funktion wird mit den folgenden Argumenten aufgerufen:
    - `element`
      - : Das aktuelle Element, das im Typed Array verarbeitet wird.
    - `index`
      - : Der Index des aktuellen Elements, das im Typed Array verarbeitet wird.
- `thisArg` {{optional_inline}}
  - : Der Wert, der bei der Ausführung von `mapFn` als `this` verwendet wird.

### Rückgabewert

Eine neue {{jsxref("TypedArray")}}-Instanz.

## Beschreibung

Weitere Informationen finden Sie unter {{jsxref("Array.from()")}}.

Zwischen {{jsxref("Array.from()")}} und `TypedArray.from()` gibt es einige feine Unterschiede (Hinweis: Der im Folgenden erwähnte `this`-Wert ist der Wert, mit dem `TypedArray.from()` aufgerufen wurde, nicht das zum Aufrufen von `mapFn` verwendete Argument `thisArg`):

- Wenn der `this`-Wert von `TypedArray.from()` kein Konstruktor ist, löst `TypedArray.from()` einen {{jsxref("TypeError")}} aus. `Array.from()` erstellt in diesem Fall standardmäßig ein neues {{jsxref("Array")}}.
- Das durch `this` erzeugte Objekt muss eine `TypedArray`-Instanz sein. Bei `Array.from()` darf der `this`-Wert dagegen ein beliebiges Objekt erzeugen.
- Wenn der Parameter `source` ein Iterator ist, sammelt `TypedArray.from()` zunächst alle Werte aus dem Iterator, erstellt dann anhand ihrer Anzahl eine Instanz von `this` und setzt schließlich die Werte in dieser Instanz. `Array.from()` setzt jeden Wert, sobald er vom Iterator empfangen wird, und setzt am Ende die Eigenschaft `length`.
- `TypedArray.from()` verwendet `[[Set]]`, während `Array.from()` `[[DefineOwnProperty]]` verwendet. Bei {{jsxref("Proxy")}}-Objekten wird daher [`handler.set()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Proxy/Proxy/set) statt [`handler.defineProperty()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Proxy/Proxy/defineProperty) aufgerufen, um neue Elemente zu erstellen.
- Wenn `Array.from()` ein arrayähnliches Objekt erhält, das kein Iterator ist, behält es Lücken bei. `TypedArray.from()` stellt sicher, dass das Ergebnis keine Lücken enthält.

## Beispiele

### Aus einem iterierbaren Objekt (Set)

```js
const s = new Set([1, 2, 3]);
Uint8Array.from(s);
// Uint8Array [ 1, 2, 3 ]
```

### Aus einem String

```js
Int16Array.from("123");
// Int16Array [ 1, 2, 3 ]
```

### Verwendung mit einer Pfeilfunktion und map

Eine Pfeilfunktion als map-Funktion verwenden, um die Elemente zu verändern:

```js
Float32Array.from([1, 2, 3], (x) => x + x);
// Float32Array [ 2, 4, 6 ]
```

### Eine Zahlenfolge erzeugen

```js
Uint8Array.from({ length: 5 }, (v, k) => k);
// Uint8Array [ 0, 1, 2, 3, 4 ]
```

### from() mit Konstruktoren aufrufen, die keine TypedArray-Konstruktoren sind

Der `this`-Wert von `from()` muss ein Konstruktor sein, der eine `TypedArray`-Instanz zurückgibt.

```js
function NotArray(len) {
  console.log("NotArray called with length", len);
}

Int8Array.from.call({}, []); // TypeError: #<Object> is not a constructor
Int8Array.from.call(NotArray, []);
// NotArray called with length 0
// TypeError: Method %TypedArray%.from called on incompatible receiver #<NotArray>
```

```js
function NotArray2(len) {
  console.log("NotArray2 called with length", len);
  return new Uint8Array(len);
}
console.log(Int8Array.from.call(NotArray2, [1, 2, 3]));
// NotArray2 called with length 3
// Uint8Array(3) [ 1, 2, 3 ]
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Polyfill für `TypedArray.from` in `core-js`](https://core-js.io/docs/features/ecmascript/typed-arrays)
- [Leitfaden zu JavaScript Typed Arrays](/de/docs/Web/JavaScript/Guide/Typed_arrays)
- {{jsxref("TypedArray")}}
- {{jsxref("TypedArray.of()")}}
- {{jsxref("TypedArray.prototype.map()")}}
- {{jsxref("Array.from()")}}
