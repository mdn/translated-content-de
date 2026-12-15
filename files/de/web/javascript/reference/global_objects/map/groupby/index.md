---
title: Map.groupBy()
short-title: groupBy()
slug: Web/JavaScript/Reference/Global_Objects/Map/groupBy
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

> [!NOTE]
> In einigen Versionen mancher Browser war diese Methode als `Array.prototype.groupToMap()` implementiert. Aufgrund von Problemen mit der Webkompatibilität ist sie jetzt als statische Methode implementiert. Weitere Informationen finden Sie in der [Tabelle zur Browser-Kompatibilität](#browser-kompatibilität).

Die statische Methode **`Map.groupBy()`** gruppiert die Elemente eines übergebenen iterierbaren Objekts anhand der Werte, die eine bereitgestellte Callback-Funktion zurückgibt. Die zurückgegebene {{jsxref("Map")}} verwendet die eindeutigen Rückgabewerte dieser Funktion als Schlüssel. Mit diesen Schlüsseln können Sie das Array der Elemente in der jeweiligen Gruppe abrufen.

Die Methode ist vor allem nützlich, wenn Elemente anhand eines zugehörigen Objekts gruppiert werden sollen, insbesondere wenn sich dieses Objekt im Laufe der Zeit ändern kann. Wenn das Objekt unveränderlich ist, können Sie es stattdessen durch einen String darstellen und die Elemente mit {{jsxref("Object.groupBy()")}} gruppieren.

{{InteractiveExample("JavaScript Demo: Map.groupBy()", "taller")}}

```js interactive-example
const inventory = [
  { name: "asparagus", type: "vegetables", quantity: 9 },
  { name: "bananas", type: "fruit", quantity: 5 },
  { name: "goat", type: "meat", quantity: 23 },
  { name: "cherries", type: "fruit", quantity: 12 },
  { name: "fish", type: "meat", quantity: 22 },
];

const restock = { restock: true };
const sufficient = { restock: false };
const result = Map.groupBy(inventory, ({ quantity }) =>
  quantity < 6 ? restock : sufficient,
);
console.log(result.get(restock));
// Expected output: Array [Object { name: "bananas", type: "fruit", quantity: 5 }]
```

## Syntax

```js-nolint
Map.groupBy(items, callbackFn)
```

### Parameter

- `items`
  - : Ein [iterierbares Objekt](/de/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol) (beispielsweise ein {{jsxref("Array")}}), dessen Elemente gruppiert werden.
- `callbackFn`
  - : Eine Funktion, die für jedes Element des iterierbaren Objekts ausgeführt wird. Sie sollte einen Wert ({{Glossary("object", "Objekt")}} oder {{Glossary("primitive", "primitiven Wert")}}) zurückgeben, der die Gruppe des aktuellen Elements angibt. Die Funktion wird mit den folgenden Argumenten aufgerufen:
    - `element`
      - : Das aktuell verarbeitete Element.
    - `index`
      - : Der Index des aktuell verarbeiteten Elements.

### Rückgabewert

Ein {{jsxref("Map")}}-Objekt mit einem Schlüssel für jede Gruppe. Jedem Schlüssel ist ein Array zugeordnet, das die Elemente der jeweiligen Gruppe enthält.

## Beschreibung

`Map.groupBy()` ruft die bereitgestellte Funktion `callbackFn` einmal für jedes Element eines iterierbaren Objekts auf. Die Callback-Funktion sollte einen Wert zurückgeben, der die Gruppe des jeweiligen Elements angibt. Die von `callbackFn` zurückgegebenen Werte werden als Schlüssel für die von `Map.groupBy()` zurückgegebene {{jsxref("Map")}} verwendet. Jedem Schlüssel ist ein Array zugeordnet, das alle Elemente enthält, für die die Callback-Funktion denselben Wert zurückgegeben hat.

Die Elemente in der zurückgegebenen {{jsxref("Map")}} und im ursprünglichen iterierbaren Objekt sind dieselben (keine {{Glossary("deep_copy", "tiefen Kopien")}}). Änderungen an der internen Struktur der Elemente sind daher sowohl im ursprünglichen iterierbaren Objekt als auch in der zurückgegebenen {{jsxref("Map")}} sichtbar.

Diese Methode ist nützlich, wenn Sie Informationen gruppieren müssen, die sich auf ein bestimmtes Objekt beziehen, das sich im Laufe der Zeit ändern kann. Auch wenn das Objekt verändert wird, kann es weiterhin als Schlüssel in der zurückgegebenen `Map` verwendet werden. Wenn Sie stattdessen eine String-Darstellung des Objekts erstellen und diese als Gruppierungsschlüssel in {{jsxref("Object.groupBy()")}} verwenden, müssen Sie die Zuordnung zwischen dem ursprünglichen Objekt und seiner Darstellung bei Änderungen am Objekt aufrechterhalten.

> [!NOTE]
> Um auf die Gruppen in der zurückgegebenen `Map` zuzugreifen, müssen Sie dasselbe Objekt verwenden, das ursprünglich als Schlüssel in der `Map` verwendet wurde (seine Eigenschaften dürfen Sie jedoch ändern). Ein anderes Objekt mit demselben Namen und denselben Eigenschaften kann nicht dafür verwendet werden.

`Map.groupBy` liest den Wert von `this` nicht. Die Methode kann auf einem beliebigen Objekt aufgerufen werden und gibt eine neue {{jsxref("Map")}}-Instanz zurück.

## Beispiele

### Map.groupBy() verwenden

Zunächst definieren wir ein Array mit Objekten, die einen Vorrat verschiedener Lebensmittel darstellen. Jedes Lebensmittel hat einen `type` und eine `quantity`.

```js
const inventory = [
  { name: "asparagus", type: "vegetables", quantity: 9 },
  { name: "bananas", type: "fruit", quantity: 5 },
  { name: "goat", type: "meat", quantity: 23 },
  { name: "cherries", type: "fruit", quantity: 12 },
  { name: "fish", type: "meat", quantity: 22 },
];
```

Der folgende Code verwendet `Map.groupBy()` mit einer Pfeilfunktion, die je nachdem, ob für das Element `quantity < 6` gilt, den Objektschlüssel `restock` oder `sufficient` zurückgibt. Das zurückgegebene Objekt `result` ist eine `Map`. Um das Array abzurufen, müssen wir daher `get()` mit dem entsprechenden Schlüssel aufrufen.

```js
const restock = { restock: true };
const sufficient = { restock: false };
const result = Map.groupBy(inventory, ({ quantity }) =>
  quantity < 6 ? restock : sufficient,
);
console.log(result.get(restock));
// [{ name: "bananas", type: "fruit", quantity: 5 }]
```

Beachten Sie, dass das Funktionsargument `{ quantity }` ein einfaches Beispiel für die [Destrukturierung eines Objekts in Funktionsargumenten](/de/docs/Web/JavaScript/Reference/Operators/Destructuring#unpacking_properties_from_objects_passed_as_a_function_parameter) ist. Dabei wird die Eigenschaft `quantity` eines als Parameter übergebenen Objekts entnommen und einer Variablen namens `quantity` im Funktionskörper zugewiesen. So lässt sich innerhalb einer Funktion sehr knapp auf die relevanten Werte der Elemente zugreifen.

Ein Schlüssel einer `Map` kann verändert und weiterhin verwendet werden. Wird der Schlüssel jedoch als neues Objekt erstellt, kann dieses nicht an seiner Stelle verwendet werden. Deshalb ist es wichtig, dass alle Stellen, die die Map verwenden müssen, eine Referenz auf ihre Schlüssel behalten.

```js
// The key can be modified and still used
restock["fast"] = true;
console.log(result.get(restock));
// [{ name: "bananas", type: "fruit", quantity: 5 }]

// A new key can't be used, even if it has the same structure!
const restock2 = { restock: true };
console.log(result.get(restock2)); // undefined
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Polyfill für `Map.groupBy` in `core-js`](https://core-js.io/docs/features/ecmascript/collections#h-map)
- [Polyfill für `Map.groupBy` von es-shims](https://www.npmjs.com/package/map.groupby)
- Leitfaden zu [indizierten Collections](/de/docs/Web/JavaScript/Guide/Indexed_collections)
- {{jsxref("Array.prototype.reduce()")}}
- {{jsxref("Map/Map", "Map()")}}
- {{jsxref("Object.groupBy()")}}
