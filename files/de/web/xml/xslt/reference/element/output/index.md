---
title: <xsl:output>
slug: Web/XML/XSLT/Reference/Element/output
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:output>` steuert die Eigenschaften des Ausgabedokuments. Damit es in Netscape korrekt funktioniert, muss dieses Element mit dem Attribut `method` verwendet werden. Seit Version 7.0 funktioniert `method="text"` wie erwartet.

## Syntax

```xml
<xsl:output
  method="xml" | "html" | "text"
  version=STRING
  encoding=STRING
  omit-xml-declaration="yes" | "no"
  standalone="yes" | "no"
  doctype-public=STRING
  doctype-system=STRING
  cdata-section-elements=LIST-OF-NAMES
  indent="yes" | "no"
  media-type=STRING />
```

### Erforderliche Attribute

Keine.

### Optionale Attribute

- `method`
  - : Gibt das Ausgabeformat an.
- `version`
  - : Gibt den Wert des Attributs `version` der XML- oder HTML-Deklaration im Ausgabedokument an. Dieses Attribut wird nur verwendet, wenn `method="html"` oder `method="xml"` angegeben ist.
- `encoding`
  - : Gibt den Wert des Attributs `encoding` im Ausgabedokument an.
- `omit-xml-declaration`
  - : Legt fest, ob die Ausgabe eine XML-Deklaration enthält. Zulässige Werte sind `yes` und `no`.
- `standalone` (Nicht unterstützt.)
  - : Gibt, falls vorhanden, an, dass das Ausgabedokument eine Standalone-Deklaration enthalten soll, und legt deren Wert fest. Zulässige Werte sind `yes` und `no`.
- `doctype-public`
  - : Gibt den Wert des Attributs `PUBLIC` der `DOCTYPE`-Deklaration im Ausgabedokument an.
- `doctype-system`
  - : Gibt den Wert des Attributs `SYSTEM` der `DOCTYPE`-Deklaration im Ausgabedokument an.
- `cdata-section-elements`
  - : Listet Elemente auf, deren Textinhalt als `CDATA`-Abschnitte ausgegeben werden soll. Die Elemente müssen durch Leerraum getrennt sein.
- `indent` (Nicht unterstützt.)
  - : Legt fest, ob die Ausgabe eingerückt wird, um ihre hierarchische Struktur zu verdeutlichen.
- `media-type` (Nicht unterstützt.)
  - : Gibt den MIME-Typ des Ausgabedokuments an.

### Typ

Element auf oberster Ebene; muss ein Kindelement von `<xsl:stylesheet>` oder `<xsl:transform>` sein.

## Spezifikationen

XSLT, Abschnitt 16.

## Gecko-Unterstützung

Teilweise unterstützt. Siehe die Hinweise oben.
