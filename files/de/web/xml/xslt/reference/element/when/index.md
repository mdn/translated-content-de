---
title: <xsl:when>
slug: Web/XML/XSLT/Reference/Element/when
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:when>` steht immer innerhalb eines `<xsl:choose>`-Elements und entspricht einem Fall in einer Fallunterscheidung.

## Syntax

```xml
<xsl:when test=EXPRESSION>
  TEMPLATE
</xsl:when>
```

### Erforderliche Attribute

- `test`
  - : Gibt einen booleschen Ausdruck an, der ausgewertet wird. Ergibt er `true`, wird der Inhalt des Elements verarbeitet; andernfalls wird er ignoriert.

### Optionale Attribute

Keine.

### Typ

Unteranweisung; steht immer innerhalb eines `<xsl:choose>`-Elements.

## Spezifikationen

XSLT, Abschnitt 9.2.

## Gecko-Unterstützung

Unterstützt.
