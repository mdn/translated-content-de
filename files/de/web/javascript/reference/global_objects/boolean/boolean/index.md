---
title: Boolean()-Konstruktor
short-title: Boolean()
slug: Web/JavaScript/Reference/Global_Objects/Boolean/Boolean
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Der **`Boolean()`**-Konstruktor erstellt {{jsxref("Boolean")}}-Objekte. Wird er als Funktion aufgerufen, gibt er primitive Werte des Typs Boolean zurück.

{{InteractiveExample("JavaScript Demo: Boolean() constructor")}}

```js interactive-example
const flag = new Boolean();
console.log(typeof flag);
// Expected output: "object"
console.log(flag === false);
// Expected output: false

const flag2 = Boolean();
console.log(typeof flag2);
// Expected output: "boolean"
console.log(flag2 === false);
// Expected output: true
```

## Syntax

```js-nolint
new Boolean(value)
Boolean(value)
```

> [!NOTE]
> `Boolean()` kann mit oder ohne [`new`](/de/docs/Web/JavaScript/Reference/Operators/new) aufgerufen werden, allerdings mit unterschiedlicher Wirkung. Siehe [Rückgabewert](#rückgabewert).

### Parameter

- `value`
  - : Der Anfangswert des `Boolean`-Objekts.

### Rückgabewert

Wird `Boolean()` als Funktion aufgerufen (ohne [`new`](/de/docs/Web/JavaScript/Reference/Operators/new)), gibt sie `value` [in einen primitiven booleschen Wert umgewandelt](/de/docs/Web/JavaScript/Reference/Global_Objects/Boolean#boolean_coercion) zurück.

Wird `Boolean()` als Konstruktor aufgerufen (mit `new`), wandelt er `value` in einen primitiven booleschen Wert um und gibt ein umhüllendes {{jsxref("Boolean")}}-Objekt zurück, das **kein** primitiver Wert ist.

> [!WARNING]
> Sie sollten `Boolean` nur selten als Konstruktor verwenden.

## Beschreibung

Der als erster Parameter übergebene Wert wird [in einen booleschen Wert umgewandelt](/de/docs/Web/JavaScript/Reference/Global_Objects/Boolean#boolean_coercion). Wenn der Wert fehlt oder `0`, `-0`, `0n`, [`null`](/de/docs/Web/JavaScript/Reference/Operators/null), `false`, {{jsxref("NaN")}}, {{jsxref("undefined")}} oder die leere Zeichenfolge (`""`) ist, hat das Objekt den Anfangswert `false`. Alle anderen Werte, darunter jedes Objekt, ein leeres Array (`[]`) oder die Zeichenfolge `"false"`, erzeugen ein Objekt mit dem Anfangswert `true`.

> [!NOTE]
> Wenn die nicht standardisierte Eigenschaft [`document.all`](/de/docs/Web/API/Document/all) als Argument für diesen Konstruktor verwendet wird, ist das Ergebnis ein `Boolean`-Objekt mit dem Wert `false`. Diese Eigenschaft ist veraltet und nicht standardisiert und sollte nicht verwendet werden.

## Beispiele

### `Boolean`-Objekte mit dem Anfangswert `false` erstellen

```js
const bZero = new Boolean(0);
const bNull = new Boolean(null);
const bEmptyString = new Boolean("");
const bfalse = new Boolean(false);

typeof bfalse; // "object"
Boolean(bfalse); // true
```

Beachten Sie, dass die Umwandlung eines `Boolean`-Objekts in einen primitiven Wert mit `Boolean()` immer `true` ergibt, selbst wenn das Objekt den Wert `false` enthält. Daher sollten Sie die Erstellung von `Boolean`-Wrapper-Objekten stets vermeiden.

Wenn Sie den primitiven Wert aus dem Wrapper-Objekt entnehmen müssen, verwenden Sie statt der Funktion `Boolean()` die Methode [`valueOf()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Boolean/valueOf) des Objekts.

```js
const bfalse = new Boolean(false);

bfalse.valueOf(); // false
```

### `Boolean`-Objekte mit dem Anfangswert `true` erstellen

```js
const btrue = new Boolean(true);
const btrueString = new Boolean("true");
const bfalseString = new Boolean("false");
const bSuLin = new Boolean("Su Lin");
const bArrayProto = new Boolean([]);
const bObjProto = new Boolean({});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{Glossary("Boolean", "Boolescher Wert")}}
