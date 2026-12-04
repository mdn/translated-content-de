---
title: <xsl:stylesheet>
slug: Web/XML/XSLT/Reference/Element/stylesheet
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:stylesheet>` (oder das gleichwertige Element `<xsl:transform>`) ist das äußerste Element eines Stylesheets.

## Namespace-Deklaration

Ein Pseudoattribut, das erforderlich ist, um das Dokument als XSLT-Stylesheet zu kennzeichnen. Üblicherweise lautet es `xmlns:xsl="http://www.w3.org/1999/XSL/Transform"`.

## Syntax

```xml
<xsl:stylesheet
  version="NUMBER"
  xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
  id="NAME"
  extension-element-prefixes="LIST-OF-NAMES"
  exclude-result-prefixes="LIST-OF-NAMES">
    ENTIRE STYLESHEET
</xsl:stylesheet>
```

### Erforderliche Attribute

- `version`
  - : Gibt die XSLT-Version an, die dieses Stylesheet benötigt.

### Optionale Attribute

- `exclude-result-prefixes`
  - : Gibt Namespaces an, die in diesem Dokument verwendet werden, aber nicht in das Ausgabedokument übernommen werden sollen. Die Liste ist durch Leerzeichen getrennt.
- `extension-element-prefixes`
  - : Gibt eine durch Leerzeichen getrennte Liste der Namespace-Präfixe für Erweiterungselemente in diesem Dokument an.
- `default-collation`
  - : Gibt die Standardsortierreihenfolge für alle {{Glossary("XPath", "XPath")}}-Ausdrücke in Attributen oder Textwert-Templates an, für die das Element ein Vorfahr ist, sofern sie nicht durch ein anderes `default-collation`-Attribut auf einem inneren Element überschrieben wird. Sie bestimmt außerdem die Sortierreihenfolge für bestimmte XSLT-Konstrukte (wie [`<xsl:key>`](/de/docs/Web/XML/XSLT/Reference/Element/key) und `<xsl:for-each-group>`) innerhalb ihres Geltungsbereichs.
- `default-mode`
  - : Definiert den Standardwert für das Attribut `mode` aller Elemente [`<xsl:template>`](/de/docs/Web/XML/XSLT/Reference/Element/template) und [`<xsl:apply-templates>`](/de/docs/Web/XML/XSLT/Reference/Element/apply-templates) innerhalb seines Geltungsbereichs.
- `default-validation`
  - : Definiert den Standardwert des Attributs `validation` für alle relevanten Anweisungen innerhalb seines Geltungsbereichs.
- `expand-text`
  - : Legt fest, ob untergeordnete Textknoten des Elements als Textwert-Templates behandelt werden.
- `id`
  - : Gibt eine `id` für dieses Stylesheet an. Dies wird meist verwendet, wenn das Stylesheet in ein anderes XML-Dokument eingebettet ist.
- `input-type-annotations`
  - : Gibt an, ob Typannotationen aus dem Element entfernt werden, sodass dieselben Ergebnisse entstehen, unabhängig davon, ob die Quelldokumente anhand eines Schemas validiert wurden oder nicht.
- `use-when`
  - : Legt fest, ob das Element und alle Knoten, für die es ein Vorfahr ist, aus dem Stylesheet ausgeschlossen werden.
- `xpath-default-namespace`
  - : Gibt den Namespace an, der verwendet wird, wenn ein Elementname oder ein Typname innerhalb eines XPath-Ausdrucks kein Präfix hat.

### Typ

Erforderliches äußerstes Element eines Stylesheets.

## Spezifikationen

{{Specifications}}
