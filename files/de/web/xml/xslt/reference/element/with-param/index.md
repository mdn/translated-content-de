---
title: <xsl:with-param>
slug: Web/XML/XSLT/Reference/Element/with-param
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:with-param>` legt den Wert eines Parameters fest, der an ein Template übergeben wird.

## Syntax

```xml
<xsl:with-param name=NAME select=EXPRESSION>
  TEMPLATE
</xsl:with-param>
```

### Erforderliche Attribute

- `name`
  - : Gibt diesem Parameter einen Namen.

### Optionale Attribute

- `select`
  - : Definiert den Wert des Parameters durch einen XPath-Ausdruck. Wenn das Element ein Template enthält, wird dieses Attribut ignoriert.

### Typ

Unteranweisung; steht immer innerhalb eines `<xsl:apply-templates>`- oder `<xsl:call-template>`-Elements.

## Spezifikationen

XSLT 11.6

## Gecko-Unterstützung

Unterstützt.
