---
title: set:trailing()
slug: Web/XML/EXSLT/Reference/set/trailing
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`set:trailing()` gibt die Knoten einer Knotenmenge zurück, die auf den ersten Knoten einer anderen Knotenmenge folgen.

## Syntax

```plain
set:trailing(nodeSet1, nodeSet2)
```

### Parameter

- `nodeSet1`
  - : Die Knotenmenge, in der nach Knoten gesucht wird, die auf den ersten Knoten der zweiten Knotenmenge folgen.
- `nodeSet2`
  - : Die Knotenmenge, mit der verglichen wird.

### Rückgabewert

Eine Knotenmenge mit den Knoten aus `nodeSet1`, die auf den ersten Knoten in `nodeSet2` folgen.

> [!NOTE]
> Wenn der erste Knoten in `nodeSet2` nicht in `nodeSet1` enthalten ist, wird eine leere Menge zurückgegeben. Wenn `nodeSet2` leer ist, ist das Ergebnis `nodeSet1`.

## Spezifikationen

[EXSLT - SET:TRAILING](https://exslt.github.io/set/functions/trailing/index.html)
