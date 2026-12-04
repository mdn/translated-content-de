---
title: set:difference()
slug: Web/XML/EXSLT/Reference/set/difference
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`set:difference()` gibt die Differenz zwischen zwei Knotenmengen zurück. Das Ergebnis ist eine Knotenmenge, deren Knoten in der einen, aber nicht in der anderen Knotenmenge enthalten sind.

Die Template-Version von `set:difference` wendet Templates im Modus `set:difference` auf diese Knoten an und kopiert sie. Dadurch wird ein Ergebnisbaumfragment zurückgegeben, das aus diesen Knoten besteht.

## Syntax

```plain
set:difference(nodeSet1, nodeSet2)
```

### Parameter

- `nodeSet1`
  - : Die Knotenmenge, von der Knoten abgezogen werden.
- `nodeSet2`
  - : Die Knotenmenge, die von `nodeSet1` abgezogen wird.

### Rückgabewert

Eine Knotenmenge mit den Knoten, die in `nodeSet1`, aber nicht in `nodeSet2` enthalten sind.

## Spezifikationen

[EXSLT – SET:DIFFERENCE](https://exslt.github.io/set/functions/difference/index.html)
