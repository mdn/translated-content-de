---
title: <xsl:include>
slug: Web/XML/XSLT/Reference/Element/include
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:include>` führt den Inhalt eines Stylesheets mit dem eines anderen zusammen. Anders als bei `<xsl:import>` hat der Inhalt eines eingebundenen Stylesheets genau dieselbe Priorität wie der Inhalt des einbindenden Stylesheets.

## Syntax

```xml
<xsl:include href=URI />
```

### Erforderliche Attribute

- `href`
  - : Gibt die URI des einzubindenden Stylesheets an.

### Optionale Attribute

Keine.

### Typ

Element auf oberster Ebene; kann als Kind von `<xsl:stylesheet>` oder `<xsl:transform>` in beliebiger Reihenfolge erscheinen.

## Spezifikationen

XSLT, Abschnitt 2.6.1.

## Gecko-Unterstützung

Unterstützt.
