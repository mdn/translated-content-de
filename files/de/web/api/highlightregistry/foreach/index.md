---
title: "HighlightRegistry: forEach()-Methode"
short-title: forEach()
slug: Web/API/HighlightRegistry/forEach
l10n:
  sourceCommit: ff0e04fa1189a516b026ef4856d0e636868543d2
---

{{APIRef("CSS Custom Highlight API")}}

Die Methode **`forEach()`** der Schnittstelle [`HighlightRegistry`](/de/docs/Web/API/HighlightRegistry) führt für jedes [`Highlight`](/de/docs/Web/API/Highlight)-Objekt im Registry-Objekt eine bereitgestellte Funktion aus, und zwar in der Reihenfolge, in der die Objekte eingefügt wurden.

`HighlightRegistry` ist ein {{jsxref("Map")}}-ähnliches Objekt. Die Verwendung der Methode entspricht daher der von {{jsxref("Map.forEach()")}}.

## Syntax

```js-nolint
forEach(callbackFn)
forEach(callbackFn, thisArg)
```

### Parameter

- `callbackFn`
  - : Eine Funktion, die für jedes `Highlight`-Objekt ausgeführt wird und drei Argumente erhält:
    - `highlight`
      - : Das aktuelle Highlight.
    - `name`
      - : Der Name des Highlights.
    - `registry`
      - : Das Registry-Objekt, für das `forEach()` aufgerufen wurde.

- `thisArg`
  - : Der Wert, der bei der Ausführung von `callbackFn` als `this` verwendet wird.

### Rückgabewert

Keiner ({{jsxref("undefined")}}).

## Beispiele

Der folgende Codeausschnitt zeigt, wie Sie ein neues Highlight mit zwei Ranges erstellen und anschließend die Ranges mithilfe der Methode `forEach()` protokollieren:

```js
function logAllHighlights(highlight, name) {
  console.log(`Highlight ${name} exists in the registry`, highlight);
}

const customHighlight1 = new Highlight();
const customHighlight2 = new Highlight();
const customHighlight3 = new Highlight();

CSS.highlights.set("custom-highlight-1", customHighlight1);
CSS.highlights.set("custom-highlight-2", customHighlight2);
CSS.highlights.set("custom-highlight-3", customHighlight3);

CSS.highlights.forEach(logAllHighlights);
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Die CSS Custom Highlight API](/de/docs/Web/API/CSS_Custom_Highlight_API)
- [CSS Custom Highlight API: Die Zukunft der Hervorhebung von Textbereichen im Web](https://css-tricks.com/css-custom-highlight-api-early-look/)
