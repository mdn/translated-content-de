---
title: "AbstractRange: endContainer-Eigenschaft"
short-title: endContainer
slug: Web/API/AbstractRange/endContainer
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("DOM")}}{{non-standard_header}}

Die schreibgeschützte Eigenschaft **`endContainer`** der Schnittstelle [`AbstractRange`](/de/docs/Web/API/AbstractRange) gibt den [`Node`](/de/docs/Web/API/Node) zurück, in dem sich das Ende des Bereichs befindet.

Um die Endposition zu ändern, verwenden Sie die Methode [`Range.setEnd()`](/de/docs/Web/API/Range/setEnd) oder eine ähnliche Methode.

## Wert

Der [`Node`](/de/docs/Web/API/Node), der das letzte Zeichen des Bereichs enthält.

## Beispiel

```js
const range = document.createRange();
range.setStart(startNode, startOffset);
range.setEnd(endNode, endOffset);

const endRangeNode = range.endContainer;
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
