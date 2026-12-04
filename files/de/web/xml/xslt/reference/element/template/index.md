---
title: <xsl:template>
slug: Web/XML/XSLT/Reference/Element/template
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:template>` definiert ein Template, das eine Ausgabe erzeugt. Für dieses Element muss entweder das Attribut `match` oder das Attribut `name` festgelegt sein.

## Syntax

```xml
<xsl:template
  match=PATTERN
  name=NAME
  mode=NAME
  priority=NUMBER>
  <xsl:param> [optional]
  TEMPLATE
</xsl:template>
```

### Erforderliche Attribute

Keine.

### Optionale Attribute

- `match`
  - : Gibt ein Muster an, das bestimmt, für welche Elemente dieses Template verwendet wird. Dieses Attribut ist erforderlich, wenn kein `name`-Attribut vorhanden ist.
- `name`
  - : Gibt einen Namen für dieses Template an, über den es mit dem Element `<xsl:call-template>` aufgerufen werden kann.
- `mode`
  - : Gibt einen bestimmten Modus für dieses Template an, der mit einem Attribut des Elements `<xsl:apply-templates>` abgeglichen werden kann. Dies ist nützlich, um dieselben Informationen auf unterschiedliche Weise zu verarbeiten.
- `priority`
  - : Gibt eine numerische Priorität für dieses Template an. Dies kann eine beliebige Zahl außer `Infinity` sein. Der Prozessor verwendet diesen Wert, wenn mehrere Templates auf denselben Knoten zutreffen.

### Typ

Element auf oberster Ebene; muss ein Kindelement von `<xsl:stylesheet>` oder `<xsl:transform>` sein.

## Spezifikationen

XSLT, Abschnitt 5.3.

## Gecko-Unterstützung

Unterstützt.
