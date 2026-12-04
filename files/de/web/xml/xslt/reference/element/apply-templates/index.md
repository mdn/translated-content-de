---
title: <xsl:apply-templates>
slug: Web/XML/XSLT/Reference/Element/apply-templates
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:apply-templates>` wählt eine Menge von Knoten im Eingabebaum aus und weist den Prozessor an, die passenden Templates auf sie anzuwenden.

## Syntax

```xml
<xsl:apply-templates select=EXPRESSION mode=NAME>
  <xsl:with-param> [optional]
  <xsl:sort> [optional]
</xsl:apply-templates>
```

### Erforderliche Attribute

Keine.

### Optionale Attribute

- `select`
  - : Verwendet einen XPath-Ausdruck, der die zu verarbeitenden Knoten angibt. Ein Sternchen (`*`) wählt die gesamte Knotenmenge aus. Wenn dieses Attribut nicht gesetzt ist, werden alle Kindknoten des aktuellen Knotens ausgewählt.
- `mode`
  - : Unterscheidet zwischen mehreren definierten Verarbeitungsweisen für denselben Knoten.

### Typ

Anweisung; erscheint innerhalb eines Templates.

## Spezifikationen

XSLT-Abschnitt 5.4.

## Gecko-Unterstützung

Unterstützt.
