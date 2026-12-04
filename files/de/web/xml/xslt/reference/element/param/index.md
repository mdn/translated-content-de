---
title: <xsl:param>
slug: Web/XML/XSLT/Reference/Element/param
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:param>` definiert einen Parameter mit einem Namen und optional einem Standardwert. Wird es als Element auf oberster Ebene verwendet, ist der Parameter global. Wird es innerhalb eines `<xsl:template>`-Elements verwendet, ist der Parameter auf dieses Template beschränkt. In diesem Fall muss es das erste Kindelement des Templates sein.

## Syntax

```xml
<xsl:param name=NAME select=EXPRESSION>
  TEMPLATE
</xsl:param>
```

### Erforderliche Attribute

- `name`
  - : Gibt den Namen des Parameters an. Dieser muss ein QName sein.

### Optionale Attribute

- `select`
  - : Verwendet einen XPath-Ausdruck, um einen Standardwert bereitzustellen, falls kein Wert angegeben wird.

### Typ

Anweisung; kann als Element auf oberster Ebene oder innerhalb eines Templates vorkommen.

## Spezifikationen

XSLT, Abschnitt 11.

## Gecko-Unterstützung

Unterstützt.
