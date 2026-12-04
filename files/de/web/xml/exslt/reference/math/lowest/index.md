---
title: math:lowest()
slug: Web/XML/EXSLT/Reference/math/lowest
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`math:lowest()` gibt den Knoten aus der angegebenen Knotenmenge zurück, der den niedrigsten Wert hat (wobei der niedrigste Wert mit [`math:min()`](/de/docs/Web/XML/EXSLT/Reference/math/min) berechnet wird).

Ein Knoten hat diesen Mindestwert, wenn die Umwandlung seines Zeichenfolgenwerts in eine Zahl den Mindestwert ergibt.

## Syntax

```plain
math:lowest(nodeSet)
```

### Parameter

- `nodeSet`
  - : Die Knotenmenge, aus der der Knoten mit dem niedrigsten Wert zurückgegeben werden soll.

### Rückgabewert

Ein Ergebnisbaumfragment, das aus Kopien der von [`math:min()`](/de/docs/Web/XML/EXSLT/Reference/math/min) zurückgegebenen Knoten besteht.

## Spezifikationen

[EXSLT - MATH:LOWEST](https://exslt.github.io/math/functions/lowest/index.html)
