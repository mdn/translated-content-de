---
title: <xsl:attribute>
slug: Web/XML/XSLT/Reference/Element/attribute
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:attribute>` erstellt ein Attribut im Ausgabedokument. Dabei kann es beliebige Werte verwenden, auf die über das Stylesheet zugegriffen werden kann. Das Element muss innerhalb des Ausgabeelements, dessen Attributwerte es festlegt, vor allen anderen Elementen des Ausgabedokuments definiert werden. Es darf jedoch nach oder innerhalb von Elementen stehen, die nicht Teil der Ausgabe werden, etwa `<xsl:choose>` oder `<xsl:apply-templates>`.

## Syntax

```xml
<xsl:attribute name=NAME namespace=URI>
  TEMPLATE
</xsl:attribute>
```

### Erforderliche Attribute

- `name`
  - : Gibt den Namen des Attributs an, das im Ausgabedokument erstellt werden soll. Der Name muss ein gültiger QName sein.

### Optionale Attribute

- `namespace`
  - : Definiert den Namespace-URI für dieses Attribut im Ausgabedokument. Das zugehörige Namespace-Präfix kann mit diesem Element nicht festgelegt werden.

### Typ

Anweisung; erscheint innerhalb eines Templates oder eines `<xsl:attribute-set>`-Elements.

## Spezifikationen

XSLT, Abschnitt 7.1.3.

## Gecko-Unterstützung

Unterstützt.
