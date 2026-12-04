---
title: <xsl:apply-imports>
slug: Web/XML/XSLT/Reference/Element/apply-imports
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:apply-imports>` wird hauptsächlich in komplexen Stylesheets verwendet. Nach den Regeln für die Importpriorität haben Template-Regeln im Haupt-Stylesheet eine höhere Priorität als Template-Regeln in importierten Stylesheets. Manchmal ist es jedoch nützlich, den Prozessor anzuweisen, eine Template-Regel aus dem importierten Stylesheet mit niedrigerer Priorität anstelle einer entsprechenden Regel im Haupt-Stylesheet zu verwenden.

## Syntax

```xml
<xsl:apply-imports/>
```

### Erforderliche Attribute

Keine.

### Optionale Attribute

Keine.

### Typ

Anweisung; kommt innerhalb eines Templates vor.

## Spezifikationen

XSLT, Abschnitt 5.6.

## Gecko-Unterstützung

Unterstützt.
