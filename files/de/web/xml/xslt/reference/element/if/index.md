---
title: <xsl:if>
slug: Web/XML/XSLT/Reference/Element/if
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:if>` enthält ein `test`-Attribut und ein Template. Wenn der Test „true“ ergibt, wird das Template verarbeitet. Damit ähnelt es einer if-Anweisung in anderen Sprachen. Für die Funktionalität einer if-then-else-Anweisung verwenden Sie jedoch das Element `<xsl:choose>` mit je einem `<xsl:when>`- und `<xsl:otherwise>`-Kindelement.

## Syntax

```xml
<xsl:if test=EXPRESSION>
  TEMPLATE
</xsl:if>
```

### Erforderliche Attribute

- `test`
  - : Enthält einen XPath-Ausdruck, der zu einem booleschen Wert ausgewertet werden kann (bei Bedarf nach den für `boolean( )` definierten Regeln). Wenn der Wert „true“ ist, wird das Template verarbeitet; andernfalls erfolgt keine Aktion.

### Optionale Attribute

Keine.

### Typ

Anweisung, die innerhalb eines Templates vorkommt.

## Spezifikationen

XSL-Abschnitt 9.1.

## Gecko-Unterstützung

Unterstützt
