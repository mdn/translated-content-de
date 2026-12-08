---
title: "AbstractRange: startContainer-Eigenschaft"
short-title: startContainer
slug: Web/API/AbstractRange/startContainer
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("DOM")}}{{non-standard_header}}

Die schreibgeschützte Eigenschaft **`startContainer`** der Schnittstelle [`AbstractRange`](/de/docs/Web/API/AbstractRange) gibt den [`Node`](/de/docs/Web/API/Node) zurück, in dem sich der Anfang des Bereichs befindet.

Um die Startposition zu ändern, verwenden Sie die Methode [`Range.setStart()`](/de/docs/Web/API/Range/setStart) oder eine ähnliche Methode.

## Wert

Der [`Node`](/de/docs/Web/API/Node), in dem sich die Startposition des Bereichs befindet.

## Beispiel

```js
const range = document.createRange();
range.setStart(startNode, startOffset);
range.setEnd(endNode, endOffset);

const startRangeNode = range.startContainer;
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
