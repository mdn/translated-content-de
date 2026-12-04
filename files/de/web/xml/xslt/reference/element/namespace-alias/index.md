---
title: <xsl:namespace-alias>
slug: Web/XML/XSLT/Reference/Element/namespace-alias
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:namespace-alias>` wird selten verwendet. Es ordnet einen Namespace im Stylesheet einem anderen Namespace im Ausgabebaum zu. Am häufigsten wird es verwendet, um aus einem Stylesheet ein weiteres Stylesheet zu erzeugen. Damit der Prozessor ein literales Ergebniselement mit dem Präfix `xsl:`, das unverändert in den Ausgabebaum kopiert werden soll, nicht falsch interpretiert, erhält es vorübergehend einen anderen Namespace. Dieser wird im Ausgabebaum wieder in den XSLT-Namespace umgewandelt.

## Syntax

```xml
<xsl:namespace-alias stylesheet-prefix=NAME result-prefix=NAME />
```

### Erforderliche Attribute

- `stylesheet-prefix`
  - : Gibt den temporären Namespace an.
- `result-prefix`
  - : Gibt den gewünschten Namespace für den Ausgabebaum an.

### Optionale Attribute

Keine.

### Typ

Element auf oberster Ebene; muss ein Kindelement von `<xsl:stylesheet>` oder `<xsl:transform>` sein.

## Spezifikationen

XSLT, Abschnitt 7.1.1

## Gecko-Unterstützung

Derzeit nicht unterstützt.
