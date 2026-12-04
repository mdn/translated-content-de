---
title: <xsl:copy-of>
slug: Web/XML/XSLT/Reference/Element/copy-of
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:copy-of>` erstellt im Ausgabedokument eine tiefe Kopie (einschließlich untergeordneter Knoten) dessen, was das Attribut `select` angibt.

## Syntax

```xml
<xsl:copy-of select=EXPRESSION />
```

### Erforderliche Attribute

- `select`
  - : Verwendet einen XPath-Ausdruck, der angibt, was kopiert werden soll.

### Optionale Attribute

Keine.

### Typ

Anweisung; wird innerhalb eines Templates verwendet.

## Spezifikationen

XSLT, Abschnitt 11.3.

## Gecko-Unterstützung

Unterstützt.
