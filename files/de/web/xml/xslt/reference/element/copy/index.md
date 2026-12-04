---
title: <xsl:copy>
slug: Web/XML/XSLT/Reference/Element/copy
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:copy>` überträgt eine flache Kopie des aktuellen Knotens (den Knoten und alle zugehörigen Namespace-Knoten) in das Ausgabedokument. Untergeordnete Knoten oder Attribute des aktuellen Knotens werden nicht kopiert.

## Syntax

```xml
<xsl:copy use-attribute-sets=LIST-OF-NAMES>
  TEMPLATE
</xsl:copy>
```

### Erforderliche Attribute

Keine.

### Optionale Attribute

- `use-attribute-sets`
  - : Listet die Attributsätze auf, die auf den Ausgabeknoten angewendet werden sollen, sofern dieser ein Element ist. Die Namen der Attributsätze müssen durch Leerraumzeichen getrennt sein.

### Typ

Anweisung, die innerhalb eines Templates vorkommt.

## Spezifikationen

XSLT, Abschnitt 7.5.

## Gecko-Unterstützung

Unterstützt.
