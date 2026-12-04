---
title: <xsl:attribute-set>
slug: Web/XML/XSLT/Reference/Element/attribute-set
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:attribute-set>` erstellt eine benannte Gruppe von Attributen, die anschließend als Ganzes auf das Ausgabedokument angewendet werden kann, ähnlich wie benannte Stile in CSS.

## Syntax

```xml
<xsl:attribute-set name=NAME use-attribute-sets=LIST-OF-NAMES>
  <xsl:attribute>
</xsl:attribute-set>
```

### Erforderliche Attribute

- `name`
  - : Gibt den Namen der Attributgruppe an. Der Name muss ein gültiger QName sein.

### Optionale Attribute

- `use-attribute-sets`
  - : Erstellt eine Attributgruppe aus anderen Attributgruppen. Die Namen der verwendeten Gruppen müssen durch Leerraumzeichen getrennt sein. Eine Gruppe darf sich weder direkt noch indirekt selbst einbinden.

### Typ

Element auf oberster Ebene; muss ein Kindelement von `<xsl:stylesheet>` oder `<xsl:transform>` sein.

## Spezifikationen

XSLT, Abschnitt 7.1.4.

## Gecko-Unterstützung

Unterstützt.
