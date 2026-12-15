---
title: JSON.stringify()
short-title: stringify()
slug: Web/JavaScript/Reference/Global_Objects/JSON/stringify
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die statische Methode **`JSON.stringify()`** wandelt einen JavaScript-Wert in einen JSON-String um. Optional können Werte ersetzt werden, wenn eine `replacer`-Funktion angegeben ist, oder es können nur bestimmte Eigenschaften einbezogen werden, wenn ein `replacer`-Array angegeben ist.

{{InteractiveExample("JavaScript Demo: JSON.stringify()", "taller")}}

```js interactive-example
console.log(JSON.stringify({ x: 5, y: 6 }));
// Expected output: '{"x":5,"y":6}'

console.log(
  JSON.stringify([new Number(3), new String("false"), new Boolean(false)]),
);
// Expected output: '[3,"false",false]'

console.log(JSON.stringify({ x: [10, undefined, function () {}, Symbol("")] }));
// Expected output: '{"x":[10,null,null,null]}'

console.log(JSON.stringify(new Date(2006, 0, 2, 15, 4, 5)));
// Expected output (in UTC): '"2006-01-02T15:04:05.000Z"'
```

## Syntax

```js-nolint
JSON.stringify(value)
JSON.stringify(value, replacer)
JSON.stringify(value, replacer, space)
```

### Parameter

- `value`
  - : Der Wert, der in einen JSON-String umgewandelt werden soll.
- `replacer` {{optional_inline}}
  - : Eine Funktion, die das Verhalten bei der Umwandlung in einen String verändert, oder ein Array aus Strings und Zahlen, das festlegt, welche Eigenschaften von `value` in die Ausgabe aufgenommen werden. Wenn `replacer` ein Array ist, werden alle Elemente dieses Arrays, die weder Strings noch Zahlen sind (als primitive Werte oder Wrapper-Objekte), vollständig ignoriert. Dazu gehören auch {{jsxref("Symbol")}}-Werte. Wenn `replacer` weder eine Funktion noch ein Array ist (beispielsweise [`null`](/de/docs/Web/JavaScript/Reference/Operators/null) oder nicht angegeben), werden alle Eigenschaften des Objekts mit String-Schlüsseln in den resultierenden JSON-String aufgenommen.
- `space` {{optional_inline}}
  - : Ein String oder eine Zahl, mit dem beziehungsweise der zur besseren Lesbarkeit Whitespace (einschließlich Einrückungen, Zeilenumbrüchen usw.) in den ausgegebenen JSON-String eingefügt wird.

    Ist dies eine Zahl, gibt sie die Anzahl der Leerzeichen für die Einrückung an, begrenzt auf 10. Jede Zahl größer als `10` wird also wie `10` behandelt. Werte kleiner als 1 bedeuten, dass keine Leerzeichen verwendet werden.

    Ist dies ein String, wird der String vor jedem verschachtelten Objekt oder Array eingefügt. Ist er länger als 10 Zeichen, werden nur seine ersten 10 Zeichen verwendet.

    Wenn `space` weder ein String noch eine Zahl ist (jeweils als primitiver Wert oder Wrapper-Objekt) – beispielsweise [`null`](/de/docs/Web/JavaScript/Reference/Operators/null) oder nicht angegeben –, wird kein Whitespace verwendet.

### Rückgabewert

Ein JSON-String, der den angegebenen Wert darstellt, oder `undefined`.

### Ausnahmen

- {{jsxref("TypeError")}}
  - : Wird in einem der folgenden Fälle ausgelöst:
    - `value` enthält eine zirkuläre Referenz.
    - Ein {{jsxref("BigInt")}}-Wert wird angetroffen.

## Beschreibung

`JSON.stringify()` wandelt einen Wert in seine JSON-Darstellung um. Werte werden folgendermaßen in Strings umgewandelt:

- {{jsxref("Boolean")}}-, {{jsxref("Number")}}-, {{jsxref("String")}}- und {{jsxref("BigInt")}}-Objekte (erzeugbar mit [`Object()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Object/Object)) werden bei der Umwandlung gemäß der üblichen Konvertierungssemantik in die entsprechenden primitiven Werte umgewandelt. {{jsxref("Symbol")}}-Objekte (erzeugbar mit [`Object()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Object/Object)) werden wie gewöhnliche Objekte behandelt.
- Der Versuch, {{jsxref("BigInt")}}-Werte zu serialisieren, löst eine Ausnahme aus. Wenn der BigInt-Wert jedoch über eine `toJSON()`-Methode verfügt (durch Monkey-Patching: `BigInt.prototype.toJSON = ...`), kann diese Methode das Serialisierungsergebnis liefern. Diese Einschränkung stellt sicher, dass das Verhalten bei der Serialisierung (und höchstwahrscheinlich auch bei der zugehörigen Deserialisierung) stets ausdrücklich vom Benutzer festgelegt wird.
- {{jsxref("undefined")}}-, {{jsxref("Function")}}- und {{jsxref("Symbol")}}-Werte sind keine gültigen JSON-Werte. Werden solche Werte bei der Umwandlung angetroffen, werden sie entweder ausgelassen (wenn sie sich in einem Objekt befinden) oder durch [`null`](/de/docs/Web/JavaScript/Reference/Operators/null) ersetzt (wenn sie sich in einem Array befinden). `JSON.stringify()` kann `undefined` zurückgeben, wenn ein „reiner“ Wert übergeben wird, etwa bei `JSON.stringify(() => {})` oder `JSON.stringify(undefined)`.
- Die Zahlen {{jsxref("Infinity")}} und {{jsxref("NaN")}} sowie der Wert [`null`](/de/docs/Web/JavaScript/Reference/Operators/null) werden alle als `null` behandelt. (Anders als die im vorherigen Punkt genannten Werte werden sie jedoch niemals ausgelassen.)
- Arrays werden als Arrays serialisiert (in eckige Klammern eingeschlossen). Nur Array-Indizes von 0 bis einschließlich `length - 1` werden serialisiert; andere Eigenschaften werden ignoriert.
- Das spezielle, mit {{jsxref("JSON.rawJSON()")}} erstellte Raw-JSON-Objekt wird als der darin enthaltene unverarbeitete JSON-Text serialisiert (über seine `rawJSON`-Eigenschaft).
- Für andere Objekte gilt:
  - Alle Eigenschaften mit {{jsxref("Symbol")}}-Schlüsseln werden vollständig ignoriert, auch wenn der Parameter [`replacer`](#der_parameter_replacer) verwendet wird.

  - Wenn der Wert eine `toJSON()`-Methode besitzt, bestimmt diese, welche Daten serialisiert werden. Statt des Objekts wird der Wert serialisiert, den die aufgerufene `toJSON()`-Methode zurückgibt. `JSON.stringify()` ruft `toJSON` mit einem Parameter auf, `key`. Dieser hat dieselbe Bedeutung wie der Parameter `key` der Funktion [`replacer`](#der_parameter_replacer):
    - wenn dieses Objekt der Wert einer Eigenschaft ist: der Name der Eigenschaft
    - wenn es sich in einem Array befindet: der Index im Array als String
    - wenn `JSON.stringify()` direkt mit diesem Objekt aufgerufen wurde: ein leerer String

    Alle {{jsxref("Temporal")}}-Objekte implementieren die Methode `toJSON()`, die einen String zurückgibt (denselben wie ein Aufruf von `toString()`). Sie werden daher als Strings serialisiert. Ebenso implementieren {{jsxref("Date")}}-Objekte `toJSON()`, das dasselbe Ergebnis wie [`toISOString()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Date/toISOString) zurückgibt.

  - Nur [eigene aufzählbare Eigenschaften](/de/docs/Web/JavaScript/Guide/Enumerability_and_ownership_of_properties) werden berücksichtigt. Das bedeutet, dass {{jsxref("Map")}}, {{jsxref("Set")}} usw. zu `"{}"` werden. Sie können den Parameter [`replacer`](#der_parameter_replacer) verwenden, um sie in eine nützlichere Darstellung zu serialisieren.

    Die Eigenschaften werden mit demselben Algorithmus wie bei [`Object.keys()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Object/keys) durchlaufen. Dessen Reihenfolge ist klar definiert und über Implementierungen hinweg stabil. Beispielsweise erzeugt `JSON.stringify` für dasselbe Objekt immer denselben String. `JSON.parse(JSON.stringify(obj))` würde ein Objekt mit derselben Schlüsselreihenfolge wie das ursprüngliche Objekt erzeugen (vorausgesetzt, das Objekt lässt sich vollständig als JSON serialisieren).

### Der Parameter replacer

Der Parameter `replacer` kann entweder eine Funktion oder ein Array sein.

Als Array geben seine Elemente die Namen der Eigenschaften des Objekts an, die in den resultierenden JSON-String aufgenommen werden sollen. Nur String- und Zahlenwerte werden berücksichtigt; Symbol-Schlüssel werden ignoriert.

Als Funktion erhält `replacer` zwei Parameter: `key` und den umzuwandelnden `value`. Das Objekt, in dem der Schlüssel gefunden wurde, wird als `this`-Kontext von `replacer` bereitgestellt.

Die Funktion `replacer` wird auch für das ursprüngliche Objekt aufgerufen, das in einen String umgewandelt wird. In diesem Fall ist `key` ein leerer String (`""`). Anschließend wird sie für jede Eigenschaft des umzuwandelnden Objekts oder Arrays aufgerufen. Array-Indizes werden als Strings für `key` übergeben. Für die Umwandlung in einen String wird der aktuelle Eigenschaftswert durch den Rückgabewert von `replacer` ersetzt. Das bedeutet:

- Wenn Sie eine Zahl, einen String, einen booleschen Wert oder `null` zurückgeben, wird dieser Wert direkt serialisiert und als Eigenschaftswert verwendet. (Die Rückgabe eines BigInt-Werts löst ebenfalls eine Ausnahme aus.)
- Wenn Sie eine {{jsxref("Function")}}, ein {{jsxref("Symbol")}} oder {{jsxref("undefined")}} zurückgeben, wird die Eigenschaft nicht in die Ausgabe aufgenommen.
- Wenn Sie ein anderes Objekt zurückgeben, wird dieses rekursiv in einen String umgewandelt. Dabei wird die Funktion `replacer` für jede seiner Eigenschaften aufgerufen.

> [!NOTE]
> Beim Parsen von JSON, das mit `replacer`-Funktionen erzeugt wurde, bietet es sich an, den Parameter [`reviver`](/de/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse#using_the_reviver_parameter) zu verwenden, um die Umwandlung rückgängig zu machen.

Normalerweise verschieben sich die Indizes von Array-Elementen nie (selbst wenn ein Element ein ungültiger Wert wie eine Funktion ist, wird es zu `null`, statt ausgelassen zu werden). Mit der Funktion `replacer` können Sie die Reihenfolge der Array-Elemente steuern, indem Sie ein anderes Array zurückgeben.

### Der Parameter space

Mit dem Parameter `space` lässt sich der Abstand im fertigen String steuern.

- Ist er eine Zahl, wird jede weitere Verschachtelungsebene bei der Umwandlung um entsprechend viele Leerzeichen eingerückt.
- Ist er ein String, wird jede weitere Verschachtelungsebene um diesen String eingerückt.

Die Einrückung pro Ebene ist nie länger als 10 Zeichen. Zahlenwerte für `space` werden auf 10 begrenzt, String-Werte auf 10 Zeichen gekürzt.

## Beispiele

### JSON.stringify verwenden

```js
JSON.stringify({}); // '{}'
JSON.stringify(true); // 'true'
JSON.stringify("foo"); // '"foo"'
JSON.stringify([1, "false", false]); // '[1,"false",false]'
JSON.stringify([NaN, null, Infinity]); // '[null,null,null]'
JSON.stringify({ x: 5 }); // '{"x":5}'

JSON.stringify(new Date(1906, 0, 2, 15, 4, 5));
// '"1906-01-02T15:04:05.000Z"'

JSON.stringify({ x: 5, y: 6 });
// '{"x":5,"y":6}'
JSON.stringify([new Number(3), new String("false"), new Boolean(false)]);
// '[3,"false",false]'

// String-keyed array elements are not enumerable and make no sense in JSON
const a = ["foo", "bar"];
a["baz"] = "quux"; // a: [ 0: 'foo', 1: 'bar', baz: 'quux' ]
JSON.stringify(a);
// '["foo","bar"]'

JSON.stringify({ x: [10, undefined, function () {}, Symbol("")] });
// '{"x":[10,null,null,null]}'

// Standard data structures
JSON.stringify([
  new Set([1]),
  new Map([[1, 2]]),
  new WeakSet([{ a: 1 }]),
  new WeakMap([[{ a: 1 }, 2]]),
]);
// '[{},{},{},{}]'

// TypedArray
JSON.stringify([new Int8Array([1]), new Int16Array([1]), new Int32Array([1])]);
// '[{"0":1},{"0":1},{"0":1}]'
JSON.stringify([
  new Uint8Array([1]),
  new Uint8ClampedArray([1]),
  new Uint16Array([1]),
  new Uint32Array([1]),
]);
// '[{"0":1},{"0":1},{"0":1},{"0":1}]'
JSON.stringify([new Float32Array([1]), new Float64Array([1])]);
// '[{"0":1},{"0":1}]'

// toJSON()
JSON.stringify({
  x: 5,
  y: 6,
  toJSON() {
    return this.x + this.y;
  },
});
// '11'

// Symbols:
JSON.stringify({ x: undefined, y: Object, z: Symbol("") });
// '{}'
JSON.stringify({ [Symbol("foo")]: "foo" });
// '{}'
JSON.stringify({ [Symbol.for("foo")]: "foo" }, [Symbol.for("foo")]);
// '{}'
JSON.stringify({ [Symbol.for("foo")]: "foo" }, (k, v) => {
  if (typeof k === "symbol") {
    return "a symbol";
  }
});
// undefined

// Non-enumerable properties:
JSON.stringify(
  Object.create(null, {
    x: { value: "x", enumerable: false },
    y: { value: "y", enumerable: true },
  }),
);
// '{"y":"y"}'

// BigInt values throw
JSON.stringify({ x: 2n });
// TypeError: BigInt value can't be serialized in JSON
```

### Eine Funktion als replacer verwenden

```js
function replacer(key, value) {
  // Filtering out properties
  if (typeof value === "string") {
    return undefined;
  }
  return value;
}

const foo = {
  foundation: "Mozilla",
  model: "box",
  week: 45,
  transport: "car",
  month: 7,
};
JSON.stringify(foo, replacer);
// '{"week":45,"month":7}'
```

Wenn `replacer` zwischen dem ursprünglichen Objekt und einer Eigenschaft mit einem leeren String als Schlüssel unterscheiden soll (da in beiden Fällen der Schlüssel ein leerer String und der Wert möglicherweise ein Objekt ist), müssen Sie die Anzahl der Aufrufe mitverfolgen. Nach dem ersten Aufruf handelt es sich tatsächlich um eine Eigenschaft mit einem leeren String als Schlüssel.

```js
function makeReplacer() {
  let isInitial = true;

  return (key, value) => {
    if (isInitial) {
      isInitial = false;
      return value;
    }
    if (key === "") {
      // Omit all properties with name "" (except the initial object)
      return undefined;
    }
    return value;
  };
}

const replacer = makeReplacer();
console.log(JSON.stringify({ "": 1, b: 2 }, replacer)); // "{"b":2}"
```

### Ein Array als replacer verwenden

```js
const foo = {
  foundation: "Mozilla",
  model: "box",
  week: 45,
  transport: "car",
  month: 7,
};

JSON.stringify(foo, ["week", "month"]);
// '{"week":45,"month":7}', only keep "week" and "month" properties
```

### Den Parameter space verwenden

Die Ausgabe mit einem Leerzeichen einrücken:

```js
console.log(JSON.stringify({ a: 2 }, null, " "));
/*
{
 "a": 2
}
*/
```

Die Verwendung eines Tabulatorzeichens ahmt das übliche Erscheinungsbild einer formatierten Ausgabe nach:

<!-- markdownlint-disable MD010 -->

```js
console.log(JSON.stringify({ uno: 1, dos: 2 }, null, "\t"));
/*
{
	"uno": 1,
	"dos": 2
}
*/
```

<!-- markdownlint-enable MD010 -->

### Verhalten von toJSON()

Indem Sie `toJSON()` für ein Objekt definieren, können Sie dessen Serialisierungsverhalten überschreiben.

```js
const obj = {
  data: "data",

  toJSON(key) {
    return key ? `Now I am a nested object under key '${key}'` : this;
  },
};

JSON.stringify(obj);
// '{"data":"data"}'

JSON.stringify({ obj });
// '{"obj":"Now I am a nested object under key 'obj'"}'

JSON.stringify([obj]);
// '["Now I am a nested object under key '0'"]'
```

### Problem bei der Serialisierung zirkulärer Referenzen

Da das [JSON-Format](https://www.json.org/) keine Objektreferenzen unterstützt (obwohl es einen [IETF-Entwurf dazu gibt](https://datatracker.ietf.org/doc/html/draft-pbryan-zyp-json-ref-03)), wird ein {{jsxref("TypeError")}} ausgelöst, wenn Sie versuchen, ein Objekt mit zirkulären Referenzen zu kodieren.

```js example-bad
const circularReference = {};
circularReference.myself = circularReference;

// Serializing circular references throws "TypeError: cyclic object value"
JSON.stringify(circularReference);
```

Um zirkuläre Referenzen zu serialisieren, können Sie eine Bibliothek verwenden, die sie unterstützt (beispielsweise [cycle.js](https://github.com/douglascrockford/JSON-js/blob/master/cycle.js) von Douglas Crockford), oder selbst eine Lösung implementieren. Dafür müssen Sie die zirkulären Referenzen finden und durch serialisierbare Werte ersetzen (oder entfernen).

Wenn Sie `JSON.stringify()` verwenden, um eine tiefe Kopie eines Objekts zu erstellen, sollten Sie stattdessen möglicherweise [`structuredClone()`](/de/docs/Web/API/Window/structuredClone) verwenden. Diese Methode unterstützt zirkuläre Referenzen. APIs von JavaScript-Engines für die binäre Serialisierung, etwa [`v8.serialize()`](https://nodejs.org/api/v8.html#v8serializevalue), unterstützen ebenfalls zirkuläre Referenzen.

### JSON.stringify() mit localStorage verwenden

Wenn Sie ein von einem Benutzer erstelltes Objekt speichern und auch nach dem Schließen des Browsers wiederherstellen möchten, zeigt das folgende Beispiel eine mögliche Verwendung von `JSON.stringify()`:

```js
// Creating an example of JSON
const session = {
  screens: [],
  state: true,
};
session.screens.push({ name: "screenA", width: 450, height: 250 });
session.screens.push({ name: "screenB", width: 650, height: 350 });
session.screens.push({ name: "screenC", width: 750, height: 120 });
session.screens.push({ name: "screenD", width: 250, height: 60 });
session.screens.push({ name: "screenE", width: 390, height: 120 });
session.screens.push({ name: "screenF", width: 1240, height: 650 });

// Converting the JSON string with JSON.stringify()
// then saving with localStorage in the name of session
localStorage.setItem("session", JSON.stringify(session));

// Example of how to transform the String generated through
// JSON.stringify() and saved in localStorage in JSON object again
const restoredSession = JSON.parse(localStorage.getItem("session"));

// Now restoredSession variable contains the object that was saved
// in localStorage
console.log(restoredSession);
```

### Wohlgeformtes JSON.stringify()

Engines, die die [Spezifikation für wohlgeformtes JSON.stringify](https://github.com/tc39/proposal-well-formed-stringify) implementieren, wandeln einzelne Surrogate (Codepunkte von U+D800 bis U+DFFF) mithilfe von Unicode-Escape-Sequenzen statt als Literalzeichen in Strings um. Vor dieser Änderung konnten solche Strings nicht als gültiges UTF-8 oder UTF-16 kodiert werden:

```js
JSON.stringify("\uD800"); // '"�"'
```

Mit dieser Änderung stellt `JSON.stringify()` einzelne Surrogate jedoch durch JSON-Escape-Sequenzen dar, die sich als gültiges UTF-8 oder UTF-16 kodieren lassen:

```js
JSON.stringify("\uD800"); // '"\\ud800"'
```

Diese Änderung sollte abwärtskompatibel sein, solange Sie das Ergebnis von `JSON.stringify()` an APIs wie `JSON.parse()` übergeben, die jeden gültigen JSON-Text akzeptieren. Diese behandeln Unicode-Escape-Sequenzen für einzelne Surrogate genauso wie die einzelnen Surrogate selbst. _Nur_ wenn Sie das Ergebnis von `JSON.stringify()` direkt auswerten, müssen Sie die beiden möglichen Kodierungen dieser Codepunkte durch `JSON.stringify()` sorgfältig berücksichtigen.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Polyfill für das moderne Verhalten von `JSON.stringify` (Symbole, wohlgeformtes Unicode, Raw JSON) in `core-js`](https://core-js.io/docs/features/ecmascript/json)
- {{jsxref("JSON.parse()")}}
- {{jsxref("JSON.rawJSON()")}}
