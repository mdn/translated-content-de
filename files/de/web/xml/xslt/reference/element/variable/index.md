---
title: <xsl:variable>
slug: Web/XML/XSLT/Reference/Element/variable
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:variable>` deklariert eine globale oder lokale Variable in einem Stylesheet und weist ihr einen Wert zu. Da XSLT keine Seiteneffekte zulässt, bleibt der Wert der Variable nach seiner Festlegung unverändert, bis die Variable ihren Gültigkeitsbereich verlässt.

## Syntax

```xml
<xsl:variable name=NAME select=EXPRESSION >
  TEMPLATE
</xsl:variable>
```

### Erforderliche Attribute

- `name`
  - : Gibt der Variable einen Namen.

### Optionale Attribute

- `select`
  - : Definiert den Wert der Variable durch einen XPath-Ausdruck. Wenn das Element ein Template enthält, wird dieses Attribut ignoriert.

### Typ

Top-Level-Element oder Anweisung. Wenn das Element auf der obersten Ebene steht, ist der Gültigkeitsbereich der Variable global und sie kann im gesamten Dokument verwendet werden. Wenn es innerhalb eines Templates steht, ist der Gültigkeitsbereich der Variable lokal und sie kann nur innerhalb dieses Templates verwendet werden.

## Spezifikationen

XSLT, Abschnitt 11.

## Gecko-Unterstützung

Unterstützt.
