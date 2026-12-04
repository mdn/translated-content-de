---
title: Häufige XSLT-Fehler
slug: Web/XML/XSLT/Guides/Common_errors
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

## MIME-Typen

Ihr Server muss sowohl das Quelldokument als auch das Stylesheet mit einem XML-MIME-Typ ausliefern: `text/xml` oder `application/xml`. Um den aktuellen Typ herauszufinden, öffnen Sie die Datei in Mozilla und sehen Sie sich die Seiteninformationen an. Alternativ können Sie ein Download-Tool verwenden; solche Tools zeigen den MIME-Typ normalerweise an.

Ab Firefox 6 können Sie auch den offiziellen XSLT-MIME-Typ verwenden: `application/xslt+xml`.

## Namespace

Der Namespace für XSLT 1.0 ist [`http://www.w3.org/1999/XSL/Transform`](https://www.w3.org/1999/XSL/Transform). Ältere IE-Versionen verwendeten einen anderen Namespace. Diese Versionen verwendeten allerdings auch eine Entwurfsversion von XSLT, die nicht mit der später verabschiedeten XSLT-1.0-Spezifikation kompatibel ist. Firefox unterstützt nur die offizielle Version von XSLT 1.0.

## Fehlende Funktionen

Einige Funktionen der XSLT-1.0-Spezifikation werden von Firefox leider noch nicht unterstützt. Dazu gehören:

- Die `namespace::`-Achse in XPath-Ausdrücken. Eine Unterstützung dafür wird hoffentlich in Zukunft verfügbar sein.
- Das Attribut `disable-output-escaping`. Diese Funktion steuert die Serialisierung des erzeugten Ausgabedokuments. Firefox serialisiert das Ausgabedokument jedoch nie, daher ist das Attribut dort nicht wirklich anwendbar. Wir könnten versuchen, mithilfe von Heuristiken nur den Teil des Ausgabedokuments zu serialisieren und erneut zu parsen, auf den `disable-output-escaping` angewendet wird. Heuristiken führen jedoch häufig zu Fehlern und überraschenden Ergebnissen. Deshalb haben wir bislang darauf verzichtet. Stylesheets enthalten oft Code wie `<xsl:text disable-output-escaping="yes">&nbsp;</xsl:text>`. Das entspricht der Verwendung von `&#160;` im Stylesheet, was mit allen XSLT-Engines gut funktioniert. Uns ist bewusst, dass die fehlende Unterstützung für `disable-output-escaping` ein Problem ist, und wir möchten dafür eine Lösung finden. Bisher haben wir jedoch keine gute Lösung gefunden.
- Das Element `<xsl:namespace-alias>`.

Wenn Sie bei einer dieser Funktionen mithelfen möchten, würden wir uns sehr darüber freuen.
