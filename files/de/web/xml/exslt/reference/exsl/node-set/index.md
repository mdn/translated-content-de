---
title: exsl:node-set()
slug: Web/XML/EXSLT/Reference/exsl/node-set
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`exsl:node-set()` gibt aus einem Ergebnisbaumfragment ein Node-Set zurück. Ein solches Fragment erhalten Sie, wenn Sie auf den Inhalt von `xsl:variable` statt auf dessen select-Attribut zugreifen, um den Wert einer Variablen abzurufen. So können Sie das innerhalb einer Variablen erzeugte XML in mehreren Schritten verarbeiten.

Mit `exsl:node-set()` können Sie auch Zeichenfolgen in Textknoten umwandeln.

## Syntax

```plain
exsl:node-set(object)
```

### Parameter

- `object`
  - : Das Objekt, für das das entsprechende Node-Set zurückgegeben werden soll.

### Rückgabewert

Das Node-Set, das dem angegebenen `object` entspricht.

## Spezifikationen

[EXSLT – EXSL:NODE-SET](https://exslt.github.io/exsl/functions/node-set/index.html)
