---
title: "XSLT: Extensible Stylesheet Language Transformations"
short-title: XSLT
slug: Web/XML/XSLT
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

**Extensible Stylesheet Language Transformations (XSLT)** ist eine auf [XML](/de/docs/Web/XML/Guides/XML_introduction) basierende Sprache, die zusammen mit spezieller Verarbeitungssoftware zur Transformation von XML-Dokumenten verwendet wird.

Obwohl der Vorgang als „Transformation“ bezeichnet wird, bleibt das ursprüngliche Dokument unverändert. Stattdessen wird anhand seines Inhalts ein neues XML-Dokument erstellt. Der Prozessor kann das neue Dokument anschließend in der standardmäßigen XML-Syntax oder in einem anderen Format wie [HTML](/de/docs/Web/HTML) oder reinem Text serialisieren (ausgeben).

XSLT wird meist verwendet, um Daten zwischen verschiedenen XML-Schemas zu konvertieren oder XML-Daten in Webseiten oder PDF-Dokumente umzuwandeln.

## Referenz

Die [XSLT-Referenz](/de/docs/Web/XML/XSLT/Reference) bietet ausführliche Informationen zu XSLT, einschließlich der verfügbaren Elemente.

- [Referenz der XSLT-Elemente](/de/docs/Web/XML/XSLT/Reference/Element)
  - : Diese Seite beschreibt XSLT-Elemente. Der Schwerpunkt liegt auf Elementen der obersten Ebene, die in `<xsl:stylesheet>` oder `<xsl:transform>` verwendet werden, sowie auf Anweisungen für Templates.
    Außerdem behandelt sie kurz Literal Result Elements (LREs), die Nicht-Anweisungselemente wie `<hr>` direkt in die Ausgabe kopieren, und Attributwert-Templates, die XPath-Ausdrücke zum Festlegen von Attributwerten verwenden.

## Leitfäden

Die [XSLT-Leitfäden](/de/docs/Web/XML/XSLT/Guides) beschreiben, wie XML transformiert wird, wie PI-Parameter verwendet werden und welche XSLT-Fehler häufig auftreten.

- [XML mit XSLT transformieren](/de/docs/Web/XML/XSLT/Guides/Transforming_XML_with_XSLT)
  - : Mit XSLT können Autoren von Stylesheets ein primäres XML-Dokument auf zwei wesentliche Arten transformieren: Sie können dessen Inhalt bearbeiten und sortieren, bei Bedarf auch vollständig neu anordnen, und sie können den Inhalt in ein anderes Format umwandeln.
- [Parameter mithilfe von Verarbeitungsanweisungen festlegen](/de/docs/Web/XML/XSLT/Guides/PI_Parameters)
  - : Firefox ermöglicht es, Stylesheet-Parameter bei Verwendung der Verarbeitungsanweisung `<?xml-stylesheet?>` festzulegen. Dazu dient die in diesem Dokument beschriebene PI `<?xslt-param?>`.
- [Häufige XSLT-Fehler](/de/docs/Web/XML/XSLT/Guides/Common_errors)
  - : Dieser Artikel führt einige häufige Probleme bei der Verwendung von XSLT in Firefox auf.

## Siehe auch

- [XML](/de/docs/Web/XML)
- [XPath](/de/docs/Web/XML/XPath)
- [Einführung in XSLT](https://www.w3schools.com/xml/xsl_intro.asp): Wie Sie mit XSLT XML-Dokumente in andere Formate wie XHTML umwandeln, auf w3schools.com
- [Was ist XSLT?](https://www.xml.com/pub/a/2000/08/holman/): Einführung in XSLT und XPath ohne vorausgesetzte Vorkenntnisse dieser Technologien
