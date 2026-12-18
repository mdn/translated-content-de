---
title: "Highlight: forEach()-Methode"
short-title: forEach()
slug: Web/API/Highlight/forEach
l10n:
  sourceCommit: ff0e04fa1189a516b026ef4856d0e636868543d2
---

{{APIRef("CSS Custom Highlight API")}}

Die **`forEach()`**-Methode der [`Highlight`](/de/docs/Web/API/Highlight)-Schnittstelle führt für jedes [`AbstractRange`](/de/docs/Web/API/AbstractRange)-Objekt im `Highlight`-Objekt einmal eine bereitgestellte Funktion aus, und zwar in der Reihenfolge, in der die Objekte eingefügt wurden.

`Highlight` ist ein {{jsxref("Set")}}-ähnliches Objekt. Die Verwendung ist daher mit {{jsxref("Set.forEach()")}} vergleichbar.

## Syntax

```js-nolint
forEach(callbackFn)
forEach(callbackFn, thisArg)
```

### Parameter

- `callbackFn`
  - : Funktion, die für jedes `AbstractRange`-Objekt ausgeführt wird und drei Argumente erhält:
    - `range`, `key`
      - : Das aktuelle `AbstractRange`-Objekt, das im `Highlight` verarbeitet wird. Da `Highlight` keine Schlüssel hat, wird `range` für beide Argumente übergeben.
    - `highlight`
      - : Das `Highlight`-Objekt, für das `forEach()` aufgerufen wurde.

- `thisArg`
  - : Wert, der bei der Ausführung von `callbackFn` als `this` verwendet wird.

### Rückgabewert

Keiner ({{jsxref("undefined")}}).

## Beispiele

Der folgende Codeausschnitt zeigt, wie Sie ein neues Highlight mit zwei Ranges erstellen und anschließend die Ranges mit der Methode `forEach()` protokollieren:

```js
function logRanges(range, key, highlight) {
  console.log(`Highlight object ${highlight} contains range ${range}`);
}

const text = new Text("Time is an illusion. Lunchtime doubly so.");

const range1 = document.createRange();
range1.setStart(text, 0);
range1.setEnd(text, 4);

const range2 = document.createRange();
range2.setStart(text, 21);
range2.setEnd(text, 30);

const myHighlight = new Highlight();
myHighlight.add(range1);
myHighlight.add(range2);

myHighlight.forEach(logRanges);
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Die CSS Custom Highlight API](/de/docs/Web/API/CSS_Custom_Highlight_API)
- [CSS Custom Highlight API: Die Zukunft der Hervorhebung von Textbereichen im Web](https://css-tricks.com/css-custom-highlight-api-early-look/)
