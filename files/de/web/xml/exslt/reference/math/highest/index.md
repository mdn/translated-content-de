---
title: math:highest()
slug: Web/XML/EXSLT/Reference/math/highest
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`math:highest()` gibt die Knoten aus dem angegebenen Knotensatz zurück, die den höchsten Wert haben. Dieser höchste Wert wird mit [`math:max()`](/de/docs/Web/XML/EXSLT/Reference/math/max) berechnet.

Ein Knoten hat diesen Höchstwert, wenn die Umwandlung seines Zeichenfolgenwerts in eine Zahl den Höchstwert ergibt.

## Syntax

```plain
math:highest(nodeSet)
```

### Parameter

- `nodeSet`
  - : Der Knotensatz, dessen Knoten mit dem höchsten Wert zurückgegeben werden sollen.

### Rückgabewert

Ein Ergebnisbaumfragment, das aus Kopien der von [`math:max()`](/de/docs/Web/XML/EXSLT/Reference/math/max) zurückgegebenen Knoten besteht.

## Spezifikationen

[EXSLT - MATH:HIGHEST](https://exslt.github.io/math/functions/highest/index.html)
