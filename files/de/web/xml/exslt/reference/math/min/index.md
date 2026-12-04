---
title: math:min()
slug: Web/XML/EXSLT/Reference/math/min
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`math:min()` gibt den kleinsten Wert einer Knotenmenge zurück.

Um den kleinsten Wert zu ermitteln, wird die Knotenmenge aufsteigend sortiert, wie bei Verwendung von [`xsl:sort()`](/de/docs/Web/XML/XSLT/Reference/Element/sort) mit dem Datentyp `number`. Der kleinste Wert ist dann der erste Knoten der sortierten Liste, umgewandelt in eine Zahl.

## Syntax

```plain
math:min(nodeSet)
```

### Parameter

- `nodeSet`
  - : Die Knotenmenge, deren kleinster Wert zurückgegeben werden soll.

### Rückgabewert

Ein Ergebnisbaumfragment, das den numerischen Wert des Knotens mit dem kleinsten Wert als Zeichenfolge darstellt.

## Spezifikationen

[EXSLT - MATH:MIN](https://exslt.github.io/math/functions/min/index.html)
