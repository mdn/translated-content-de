---
title: <xsl:strip-space>
slug: Web/XML/XSLT/Reference/Element/strip-space
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:strip-space>` legt fest, aus welchen Elementen des Quelldokuments Whitespace entfernt werden soll.

## Syntax

```xml
<xsl:strip-space elements=LIST-OF-ELEMENT-NAMES />
```

### Erforderliche Attribute

- `elements`
  - : Gibt eine durch Leerzeichen getrennte Liste von Elementen im Quelldokument an, deren Textknoten, die ausschließlich Whitespace enthalten, entfernt werden sollen.

### Optionale Attribute

Keine.

### Typ

Element der obersten Ebene; muss ein untergeordnetes Element von `<xsl:stylesheet>` oder `<xsl:transform>` sein.

## Spezifikationen

XSLT, Abschnitt 3.4

## Gecko-Unterstützung

Unterstützt.
