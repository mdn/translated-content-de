---
title: <xsl:sort>
slug: Web/XML/XSLT/Reference/Element/sort
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:sort>` definiert einen Sortierschlüssel für Knoten, die durch `<xsl:apply-templates>` oder `<xsl:for-each>` ausgewählt wurden, und bestimmt die Reihenfolge, in der sie verarbeitet werden.

## Syntax

```xml
<xsl:sort
  select=EXPRESSION
  order="ascending" | "descending"
  case-order="upper-first" | "lower-first"
  lang=XML:LANG-CODE
  data-type="text" | "number" />
```

### Erforderliche Attribute

Keine.

### Optionale Attribute

- `select`
  - : Verwendet einen XPath-Ausdruck, um die zu sortierenden Knoten anzugeben.
- `order`
  - : Gibt an, ob die Knoten in `ascending`- oder `descending`-Reihenfolge verarbeitet werden sollen. Der Standardwert ist `ascending`.
- `case-order`
  - : Gibt an, ob Groß- oder Kleinbuchstaben zuerst eingeordnet werden sollen. Zulässige Werte sind `upper-first` und `lower-first`.
- `lang`
  - : Gibt an, welche Sprache für die Sortierung verwendet werden soll.
- `data-type`
  - : Legt fest, ob die Elemente alphabetisch oder numerisch sortiert werden sollen. Zulässige Werte sind `text` und `number`; der Standardwert ist `text`.

### Typ

Unteranweisung, die immer als Kindelement von \<xsl:for-each> oder \<xsl:apply-templates> erscheint. Innerhalb von \<xsl:for-each> muss sie vor dem eigentlichen Template stehen.

## Spezifikationen

XSLT, Abschnitt 10.

## Gecko-Unterstützung

Unterstützt.
