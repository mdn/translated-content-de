---
title: set:leading()
slug: Web/XML/EXSLT/Reference/set/leading
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`set:leading()` gibt die Knoten einer Knotenmenge zurück, die vor dem ersten Knoten einer anderen Knotenmenge stehen.

## Syntax

```js-nolint
set:leading(nodeSet1, nodeSet2)
```

### Parameter

- `nodeSet1`
  - : Die Knotenmenge, in der nach Knoten gesucht wird, die vor dem ersten Knoten der zweiten Knotenmenge stehen.
- `nodeSet2`
  - : Die Knotenmenge, mit der verglichen wird.

### Rückgabewert

Eine Knotenmenge mit den Knoten aus `nodeSet1`, deren Werte vor dem ersten Knoten in `nodeSet2` stehen.

> [!NOTE]
> Wenn der erste Knoten in `nodeSet2` nicht in `nodeSet1` enthalten ist, wird eine leere Menge zurückgegeben. Wenn `nodeSet2` leer ist, ist das Ergebnis `nodeSet1`.

## Spezifikationen

[EXSLT - SET:LEADING](https://exslt.github.io/set/functions/leading/index.html)
