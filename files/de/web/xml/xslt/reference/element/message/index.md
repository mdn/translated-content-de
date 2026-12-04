---
title: <xsl:message>
slug: Web/XML/XSLT/Reference/Element/message
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:message>` gibt eine Meldung aus (im Browser in der JavaScript-Konsole) und beendet optional die Ausführung des Stylesheets. Es kann bei der Fehlersuche hilfreich sein.

## Syntax

```xml
<xsl:message terminate="yes" | "no" >
  TEMPLATE
</xsl:message>
```

### Erforderliche Attribute

Keine.

### Optionale Attribute

- `terminate`
  - : Wenn es auf `yes` gesetzt ist, wird die Ausführung beendet. Der Standardwert ist `no`. In diesem Fall wird die Meldung ausgegeben und die Ausführung fortgesetzt.

### Typ

Anweisung; erscheint innerhalb eines Templates.

## Spezifikationen

XSLT, Abschnitt 13.

## Gecko-Unterstützung

Unterstützt.
