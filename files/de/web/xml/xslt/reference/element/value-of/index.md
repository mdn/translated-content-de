---
title: <xsl:value-of>
slug: Web/XML/XSLT/Reference/Element/value-of
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:value-of>` wertet einen XPath-Ausdruck aus, wandelt das Ergebnis in eine Zeichenfolge um und schreibt diese in den Ergebnisbaum.

## Syntax

```xml
<xsl:value-of select=EXPRESSION disable-output-escaping="yes" | "no"  />
```

### Erforderliche Attribute

- `select`
  - : Gibt den XPath-Ausdruck an, der ausgewertet und in den Ergebnisbaum geschrieben wird.

### Optionale Attribute

- `disable-output-escaping` (Netscape serialisiert das Ergebnis der Transformation – die unten erwähnte „Ausgabe“ – nicht. Daher ist dieses Attribut in diesem Zusammenhang praktisch irrelevant. Um HTML-Entities auszugeben, verwenden Sie stattdessen numerische Zeichenreferenzen, z. B. `&#160` für `&nbsp`.)
  - : Gibt an, ob Sonderzeichen bei der Ausgabe maskiert werden. Die möglichen Werte sind `yes` und `no`. Wenn `yes` festgelegt ist, wird beispielsweise das Zeichen > als `>` und nicht als `&gt` ausgegeben.

### Typ

Anweisung; wird innerhalb eines Templates verwendet.

## Spezifikationen

XSLT, Abschnitt 7.6.1.

## Gecko-Unterstützung

Wird mit der oben genannten Einschränkung unterstützt.
