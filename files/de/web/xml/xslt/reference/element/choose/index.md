---
title: <xsl:choose>
slug: Web/XML/XSLT/Reference/Element/choose
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:choose>` ermöglicht die Auswahl zwischen mehreren Alternativen. Es verhält sich wie eine switch-Anweisung in prozeduralen Programmiersprachen.

## Syntax

```xml
<xsl:choose>
  <xsl:when test="[whatever to test1]"></xsl:when>
  <xsl:when test="[whatever to test2]"></xsl:when>
  <xsl:otherwise></xsl:otherwise> [optional]
</xsl:choose>
```

### Erforderliche Attribute

Keine.

### Optionale Attribute

Keine.

### Typ

Anweisung, die innerhalb eines Templates vorkommt. Sie enthält ein oder mehrere `<xsl:when>`-Elemente und optional ein abschließendes `<xsl:otherwise>`-Element.

## Spezifikationen

XSLT, Abschnitt 9.2.

## Gecko-Unterstützung

Unterstützt.
