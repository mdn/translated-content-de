---
title: <xsl:element>
slug: Web/XML/XSLT/Reference/Element/element
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:element>` erstellt ein Element im Ausgabedokument.

## Syntax

```xml
<xsl:element name=NAME namespace=URI use-attribute-sets=LIST-OF-NAMES >
  TEMPLATE
</xsl:element>
```

### Erforderliche Attribute

- `name`
  - : Gibt den gewünschten Namen des Ausgabeelements an. Der Name muss ein gültiger QName sein.

### Optionale Attribute

- `namespace`
  - : Gibt den Namensraum des Ausgabeelements an.
- `use-attribute-sets`
  - : Eine durch Leerzeichen getrennte Liste von Namen von [`attribute-set`-Elementen](/de/docs/Web/XML/XSLT/Reference/Element/attribute-set), die auf das vom `element`-Element erzeugte Ausgabeelement angewendet werden. Die angewendeten Attribute können durch verschachtelte `attribute`-Elemente überschrieben werden.

### Typ

Anweisung; erscheint innerhalb eines Templates.

## Spezifikationen

XSLT, Abschnitt 7.1.2.

## Gecko-Unterstützung

Unterstützt.
