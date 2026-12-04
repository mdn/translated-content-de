---
title: <xsl:text>
slug: Web/XML/XSLT/Reference/Element/text
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:text>` schreibt literalen Text in den Ausgabebaum. Es kann `#PCDATA`, literalen Text und Entity-Referenzen enthalten.

## Syntax

```xml
<xsl:text disable-output-escaping="yes" | "no">
  TEXT
</xsl:text>
```

### Erforderliche Attribute

Keine.

### Optionale Attribute

- `disable-output-escaping`
  - : Gibt an, ob Sonderzeichen bei der Ausgabe maskiert werden. Die möglichen Werte sind `yes` und `no`. Wenn `yes` festgelegt ist, wird beispielsweise das Zeichen `>` als `>` ausgegeben und nicht als `&gt;`.

    > [!NOTE]
    > Ältere Browser serialisieren das Transformationsergebnis (die nachstehend genannte „Ausgabe“) möglicherweise nicht. In solchen Fällen hat dieses Attribut keine Bedeutung. Um HTML-Entities auszugeben, verwenden Sie stattdessen numerische Zeichenreferenzen, z. B. `&#160;` für `&nbsp;`.

### Typ

Anweisung; wird innerhalb eines Templates verwendet.

## Spezifikationen

XSLT, Abschnitt 7.2

## Gecko-Unterstützung

Wird wie angegeben unterstützt.
