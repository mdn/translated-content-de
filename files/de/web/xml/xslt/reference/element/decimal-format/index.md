---
title: <xsl:decimal-format>
slug: Web/XML/XSLT/Reference/Element/decimal-format
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:decimal-format>` definiert die Zeichen und Symbole, die bei der Umwandlung von Zahlen in Zeichenfolgen mit der Funktion `format-number( )` verwendet werden.

## Syntax

```xml
<xsl:decimal-format
  name=NAME
  decimal-separator=CHARACTER
  grouping-separator=CHARACTER
  infinity=STRING
  minus-sign=CHARACTER
  NaN=STRING
  percent=CHARACTER
  per-mille=CHARACTER
  zero-digit=CHARACTER
  digit=CHARACTER
  pattern-separator=CHARACTER />
```

### Erforderliche Attribute

Keine.

### Optionale Attribute

- `name`
  - : Gibt einen Namen für dieses Format an.
- `decimal-separator`
  - : Gibt das Dezimaltrennzeichen an. Der Standardwert ist `.`.
- `grouping-separator`
  - : Gibt das Tausendertrennzeichen an. Der Standardwert ist `,`.
- `infinity`
  - : Gibt die Zeichenfolge zur Darstellung von Unendlichkeit an. Der Standardwert ist die Zeichenfolge `Infinity`.
- `minus-sign`
  - : Gibt das Minuszeichen an. Der Standardwert ist der Bindestrich `-`.
- `NaN`
  - : Gibt die Zeichenfolge an, die verwendet wird, wenn der Wert keine Zahl ist. Der Standardwert ist die Zeichenfolge `NaN`.
- `percent`
  - : Gibt das Prozentzeichen an. Der Standardwert ist `%`.
- `per-mille`
  - : Gibt das Promillezeichen an. Der Standardwert ist `‰`.
- `zero-digit`
  - : Gibt das Zeichen für die Ziffer Null an. Der Standardwert ist `0`.
- `digit`
  - : Gibt das Zeichen an, das in einem Formatmuster für eine Ziffer steht. Der Standardwert ist `#`.
- `pattern-separator`
  - : Gibt das Zeichen an, das positive und negative Teilmuster in einem Formatmuster trennt. Der Standardwert ist das Semikolon `;`.

### Typ

Element auf oberster Ebene; muss ein Kindelement von `<xsl:stylesheet>` oder `<xsl:transform>` sein.

## Spezifikationen

XSLT, Abschnitt 12.3.

## Gecko-Unterstützung

Unterstützt seit Version 1.0 (Mozilla 1.0, Netscape 7.0).
