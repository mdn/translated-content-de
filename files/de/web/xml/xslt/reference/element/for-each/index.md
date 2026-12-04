---
title: <xsl:for-each>
slug: Web/XML/XSLT/Reference/Element/for-each
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:for-each>` wählt eine Gruppe von Knoten aus und verarbeitet jeden davon auf die gleiche Weise. Es wird häufig verwendet, um eine Gruppe von Knoten zu durchlaufen oder den aktuellen Knoten zu ändern. Wenn ein oder mehrere `<xsl:sort>`-Elemente als Kindelemente dieses Elements vorkommen, werden die Knoten vor der Verarbeitung sortiert. Andernfalls werden die Knoten in Dokumentreihenfolge verarbeitet.

## Syntax

```xml
<xsl:for-each select=EXPRESSION>
  <xsl:sort> [optional]
  TEMPLATE
</xsl:for-each>
```

### Erforderliche Attribute

- `select`
  - : Verwendet einen XPath-Ausdruck, um die zu verarbeitenden Knoten auszuwählen.

### Optionale Attribute

Keine.

### Typ

Anweisung; kommt innerhalb eines Templates vor.

## Spezifikationen

XSLT, Abschnitt 8.

## Gecko-Unterstützung

Unterstützt.
