---
title: EXSLT
slug: Web/XML/EXSLT
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

EXSLT ist eine Sammlung von Erweiterungen für [XSLT](/de/docs/Web/XML/XSLT). Sie ist in Module gegliedert, die Funktionen zum Transformieren eines XML-Dokuments bereitstellen.
Um eine EXSLT-Funktion zu verwenden, müssen Sie den Namespace deklarieren, zu dem die Funktion gehört, und beim Aufruf der Funktion das entsprechende Präfix verwenden.

So verwenden Sie beispielsweise das Paket für reguläre Ausdrücke:

```xml
<xsl:stylesheet version="1.0"
                xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
                xmlns:regexp="http://exslt.org/regular-expressions">
  <xsl:template match="/">
    <!-- … -->
    <xsl:value-of select="regexp:replace(/root/@value, 'before', 'gi', 'AFTER')"/>
    <!-- … -->
  </xsl:template>
</xsl:stylesheet>
```

## Referenz

Die [EXSLT-Referenz](/de/docs/Web/XML/EXSLT/Reference) beschreibt Namespaces und Funktionen für allgemeine Operationen, mathematische Berechnungen, reguläre Ausdrücke sowie die Verarbeitung von Mengen und Zeichenfolgen.

### Allgemein

Das EXSLT-Common-Paket bietet grundlegende Funktionen, die die Möglichkeiten von XSLT erweitern. Der Namespace des Common-Pakets lautet `http://exslt.org/common`.

- [`exsl:node-set()`](/de/docs/Web/XML/EXSLT/Reference/exsl/node-set)
- [`exsl:object-type()`](/de/docs/Web/XML/EXSLT/Reference/exsl/object-type)

### Mathematik

Das EXSLT-Math-Paket bietet Funktionen zum Arbeiten mit numerischen Werten und zum Vergleichen von Knoten. Der Namespace des Math-Pakets lautet `http://exslt.org/math`.

- [`math:highest()`](/de/docs/Web/XML/EXSLT/Reference/math/highest)
- [`math:lowest()`](/de/docs/Web/XML/EXSLT/Reference/math/lowest)
- [`math:max()`](/de/docs/Web/XML/EXSLT/Reference/math/max)
- [`math:min()`](/de/docs/Web/XML/EXSLT/Reference/math/min)

### Reguläre Ausdrücke

Das EXSLT-Regular-Expressions-Paket bietet Funktionen, mit denen Sie Text mithilfe regulärer Ausdrücke im JavaScript-Stil prüfen, abgleichen und ersetzen können.
Der Namespace des EXSLT-Regular-Expressions-Pakets lautet `http://exslt.org/regular-expressions`.

- [`regexp:match()`](/de/docs/Web/XML/EXSLT/Reference/regexp/match)
- [`regexp:replace()`](/de/docs/Web/XML/EXSLT/Reference/regexp/replace)
- [`regexp:test()`](/de/docs/Web/XML/EXSLT/Reference/regexp/test)

### Mengen

Das EXSLT-Sets-Paket bietet Funktionen zur Verarbeitung von Mengen. Der Namespace dieser Funktionen lautet `http://exslt.org/sets`.

- [`set:difference()`](/de/docs/Web/XML/EXSLT/Reference/set/difference)
- [`set:distinct()`](/de/docs/Web/XML/EXSLT/Reference/set/distinct)
- [`set:intersection()`](/de/docs/Web/XML/EXSLT/Reference/set/intersection)
- [`set:has-same-node()`](/de/docs/Web/XML/EXSLT/Reference/set/has-same-node)
- [`set:leading()`](/de/docs/Web/XML/EXSLT/Reference/set/leading)
- [`set:trailing()`](/de/docs/Web/XML/EXSLT/Reference/set/trailing)

### Zeichenfolgen

Das EXSLT-Strings-Paket bietet Funktionen zur Verarbeitung von Zeichenfolgen. Der Namespace des Strings-Pakets lautet `http://exslt.org/strings`.

- [`str:concat()`](/de/docs/Web/XML/EXSLT/Reference/str/concat)
- [`str:split()`](/de/docs/Web/XML/EXSLT/Reference/str/split)
- [`str:tokenize()`](/de/docs/Web/XML/EXSLT/Reference/str/tokenize)

## Siehe auch

- [EXSLT-Website](https://exslt.github.io/)
