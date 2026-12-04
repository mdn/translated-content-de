---
title: Referenz der XSLT-Elemente
short-title: Elements
slug: Web/XML/XSLT/Reference/Element
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Hier werden zwei Arten von Elementen behandelt: Elemente auf oberster Ebene und Anweisungen. Ein Element auf oberster Ebene muss ein Kindelement von `<xsl:stylesheet>` oder `<xsl:transform>` sein. Eine Anweisung hingegen ist einem Template zugeordnet. Ein Stylesheet kann mehrere Templates enthalten. Eine dritte Art von Element, die hier nicht behandelt wird, ist das Literal Result Element (LRE). Ein LRE steht ebenfalls in einem Template. Es ist ein beliebiges Element, das keine Anweisung ist und unverändert in das Ergebnisdokument kopiert werden soll, beispielsweise ein `<hr>`-Element in einem Stylesheet zur HTML-Konvertierung.

In diesem Zusammenhang können jedes Attribut eines LRE und einige Attribute einer begrenzten Anzahl von XSLT-Elementen auch ein sogenanntes Attributwert-Template enthalten. Ein Attributwert-Template ist eine Zeichenfolge mit einem eingebetteten XPath-Ausdruck, mit dem der Wert eines Attributs festgelegt wird. Zur Laufzeit wird der Ausdruck ausgewertet und durch das Ergebnis der Auswertung ersetzt. Nehmen wir beispielsweise an, dass eine Variable `image-dir` wie folgt definiert ist:

```xml
<xsl:variable name="image-dir">/images</xsl:variable>
```

Der auszuwertende Ausdruck steht in geschweiften Klammern:

```xml
<img src="{$image-dir}/mygraphic.jpg"/>
```

Daraus würde Folgendes resultieren:

```xml
<img src="/images/mygraphic.jpg"/>
```

Die folgenden Beschreibungen der Elemente enthalten jeweils eine Beschreibung, eine Syntaxübersicht, eine Liste der erforderlichen und optionalen Attribute, Angaben zu Typ und Position, einen Verweis auf die W3C-Empfehlung sowie eine Erläuterung zum aktuellen Grad der Unterstützung durch Gecko.

- [`<xsl:apply-imports>`](/de/docs/Web/XML/XSLT/Reference/Element/apply-imports)
- [`<xsl:apply-templates>`](/de/docs/Web/XML/XSLT/Reference/Element/apply-templates)
- [`<xsl:attribute>`](/de/docs/Web/XML/XSLT/Reference/Element/attribute)
- [`<xsl:attribute-set>`](/de/docs/Web/XML/XSLT/Reference/Element/attribute-set)
- [`<xsl:call-template>`](/de/docs/Web/XML/XSLT/Reference/Element/call-template)
- [`<xsl:choose>`](/de/docs/Web/XML/XSLT/Reference/Element/choose)
- [`<xsl:comment>`](/de/docs/Web/XML/XSLT/Reference/Element/comment)
- [`<xsl:copy>`](/de/docs/Web/XML/XSLT/Reference/Element/copy)
- [`<xsl:copy-of>`](/de/docs/Web/XML/XSLT/Reference/Element/copy-of)
- [`<xsl:decimal-format>`](/de/docs/Web/XML/XSLT/Reference/Element/decimal-format)
- [`<xsl:element>`](/de/docs/Web/XML/XSLT/Reference/Element/element)
- [`<xsl:fallback>`](/de/docs/Web/XML/XSLT/Reference/Element/fallback) _(nicht unterstützt)_
- [`<xsl:for-each>`](/de/docs/Web/XML/XSLT/Reference/Element/for-each)
- [`<xsl:if>`](/de/docs/Web/XML/XSLT/Reference/Element/if)
- [`<xsl:import>`](/de/docs/Web/XML/XSLT/Reference/Element/import) _(größtenteils unterstützt)_
- [`<xsl:include>`](/de/docs/Web/XML/XSLT/Reference/Element/include)
- [`<xsl:key>`](/de/docs/Web/XML/XSLT/Reference/Element/key)
- [`<xsl:message>`](/de/docs/Web/XML/XSLT/Reference/Element/message)
- [`<xsl:namespace-alias>`](/de/docs/Web/XML/XSLT/Reference/Element/namespace-alias) _(nicht unterstützt)_
- [`<xsl:number>`](/de/docs/Web/XML/XSLT/Reference/Element/number) _(teilweise unterstützt)_
- [`<xsl:otherwise>`](/de/docs/Web/XML/XSLT/Reference/Element/otherwise)
- [`<xsl:output>`](/de/docs/Web/XML/XSLT/Reference/Element/output) _(teilweise unterstützt)_
- [`<xsl:param>`](/de/docs/Web/XML/XSLT/Reference/Element/param)
- [`<xsl:preserve-space>`](/de/docs/Web/XML/XSLT/Reference/Element/preserve-space)
- [`<xsl:processing-instruction>`](/de/docs/Web/XML/XSLT/Reference/Element/processing-instruction)
- [`<xsl:sort>`](/de/docs/Web/XML/XSLT/Reference/Element/sort)
- [`<xsl:strip-space>`](/de/docs/Web/XML/XSLT/Reference/Element/strip-space)
- [`<xsl:stylesheet>`](/de/docs/Web/XML/XSLT/Reference/Element/stylesheet) _(teilweise unterstützt)_
- [`<xsl:template>`](/de/docs/Web/XML/XSLT/Reference/Element/template)
- [`<xsl:text>`](/de/docs/Web/XML/XSLT/Reference/Element/text) _(teilweise unterstützt)_
- [`<xsl:transform>`](/de/docs/Web/XML/XSLT/Reference/Element/transform)
- [`<xsl:value-of>`](/de/docs/Web/XML/XSLT/Reference/Element/value-of) _(teilweise unterstützt)_
- [`<xsl:variable>`](/de/docs/Web/XML/XSLT/Reference/Element/variable)
- [`<xsl:when>`](/de/docs/Web/XML/XSLT/Reference/Element/when)
- [`<xsl:with-param>`](/de/docs/Web/XML/XSLT/Reference/Element/with-param)
