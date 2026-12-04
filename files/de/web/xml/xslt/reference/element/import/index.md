---
title: <xsl:import>
slug: Web/XML/XSLT/Reference/Element/import
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:import>` ist ein Element auf oberster Ebene, mit dem der Inhalt eines Stylesheets in ein anderes Stylesheet importiert wird. Im Allgemeinen hat der Inhalt des importierten Stylesheets eine niedrigere Importpriorität als der Inhalt des importierenden Stylesheets. Im Gegensatz dazu hat der Inhalt eines mit `<xsl:include>` eingebundenen Stylesheets genau dieselbe Priorität wie der Inhalt des einbindenden Stylesheets.

## Syntax

```xml
<xsl:import href=URI />
```

### Erforderliche Attribute

- `href`
  - : Gibt den URI des zu importierenden Stylesheets an.

### Optionale Attribute

Keine.

### Typ

Element auf oberster Ebene; muss im importierenden Stylesheet vor allen anderen Kindelementen von `<xsl:stylesheet>` oder `<xsl:transform>` stehen.

## Spezifikationen

XSLT, Abschnitt 2.6.2.

## Gecko-Unterstützung

Größtenteils unterstützt, allerdings gibt es seit Mozilla 1.0 einige Probleme mit Variablen und Parametern auf oberster Ebene.
