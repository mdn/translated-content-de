---
title: <xsl:key>
slug: Web/XML/XSLT/Reference/Element/key
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:key>` deklariert einen benannten Schlüssel, der an anderer Stelle im Stylesheet mit der Funktion `key( )` verwendet werden kann.

## Syntax

```xml
<xsl:key name=NAME match=EXPRESSION
  use=EXPRESSION />
```

### Erforderliche Attribute

- `name`
  - : Gibt einen Namen für diesen Schlüssel an. Er muss ein QName sein.
- `match`
  - : Definiert die Knoten, für die dieser Schlüssel gilt.
- `use`
  - : Gibt einen XPath-Ausdruck an, mit dem der Wert des Schlüssels für jeden der entsprechenden Knoten bestimmt wird.

### Optionale Attribute

Keine.

### Typ

Top-Level-Element; muss ein Kindelement von `<xsl:stylesheet>` oder `<xsl:transform>` sein.

## Spezifikationen

XSLT, Abschnitt 12.2.

## Gecko-Unterstützung

Unterstützt.
