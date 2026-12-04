---
title: <xsl:preserve-space>
slug: Web/XML/XSLT/Reference/Element/preserve-space
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:preserve-space>` legt fest, für welche Elemente im Quelldokument Whitespace erhalten bleiben soll. Wenn mehrere Elemente angegeben werden, trennen Sie deren Namen durch ein Whitespace-Zeichen. Das Beibehalten von Whitespace ist die Standardeinstellung. Dieses Element ist daher nur erforderlich, um die Wirkung eines `<xsl:strip-space>`-Elements aufzuheben.

## Syntax

```xml
<xsl:preserve-space elements=LIST-OF-ELEMENT-NAMES />
```

### Erforderliche Attribute

- `elements`
  - : Gibt die Elemente an, für die Whitespace erhalten bleiben soll.

### Optionale Attribute

Keine.

### Typ

Element auf oberster Ebene; muss ein Kindelement von `<xsl:stylesheet>` oder `<xsl:transform>` sein.

## Spezifikationen

XSLT, Abschnitt 3.4

## Gecko-Unterstützung

Unterstützt.
