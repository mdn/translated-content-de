---
title: math:max()
slug: Web/XML/EXSLT/Reference/math/max
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`math:max()` gibt den höchsten Wert einer Knotenmenge zurück.

Um den höchsten Wert der Knotenmenge zu ermitteln, wird sie absteigend sortiert, wie bei der Verwendung von [`xsl:sort()`](/de/docs/Web/XML/XSLT/Reference/Element/sort) mit dem Datentyp `number`. Der höchste Wert ist dann der erste Knoten in der sortierten Liste, in eine Zahl umgewandelt.

## Syntax

```plain
math:max(nodeSet)
```

### Parameter

- `nodeSet`
  - : Die Knotenmenge, deren höchster Wert zurückgegeben werden soll.

### Rückgabewert

Ein Ergebnisbaumfragment, das den numerischen Wert des Knotens mit dem höchsten Wert als Zeichenfolge darstellt.

## Spezifikationen

[EXSLT – MATH:MAX](https://exslt.github.io/math/functions/max/index.html)
