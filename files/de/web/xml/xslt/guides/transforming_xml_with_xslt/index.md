---
title: XML mit XSLT transformieren
slug: Web/XML/XSLT/Guides/Transforming_XML_with_XSLT
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Die Trennung von Inhalt und Darstellung ist ein wesentliches Gestaltungsprinzip von [XML](/de/docs/Web/XML). Die Struktur eines XML-Dokuments soll wichtige Beziehungen zwischen den einzelnen Aspekten des Inhalts selbst abbilden und verdeutlichen, ohne durch Anforderungen an die spätere Darstellung der Daten eingeschränkt zu sein. Diese durchdachte Strukturierung ist besonders wichtig, da immer mehr Datenübertragungen automatisiert zwischen sehr unterschiedlichen, über ein Netzwerk verbundenen Rechnern stattfinden.

Letztlich muss jedoch ein großer Teil der in XML-Dokumenten gespeicherten Inhalte für Menschen dargestellt werden. Da ein Browser eine vertraute und sehr flexible Oberfläche bietet, eignet er sich hervorragend, um solche Darstellungsformen von XML-Inhalten bereitzustellen. Firefox nutzt eine Vielzahl von XML-Technologien und verfügt über alle Mechanismen, die nötig sind, um sowohl die ursprünglichen XML-Dokumente als auch die speziellen Stylesheets für ihre Gestaltung und Darstellung als HTML zu verarbeiten. Durch diese Verarbeitung auf Client-Seite wird der Server entlastet.

Gecko, die Layout-Engine von Firefox, unterstützt derzeit zwei Arten von XML-Stylesheets. Für die grundlegende Steuerung des Erscheinungsbilds – etwa Schriftarten, Farben und Positionen – verwendet Gecko [CSS](/de/docs/Web/CSS).

Hier befassen wir uns mit der zweiten Art von Stylesheet, die Gecko unterstützt: dem XSLT-Stylesheet. XSLT steht für „eXtensible Stylesheet Language/Transform“, und der Name ist treffend. Mit XSLT können Autorinnen und Autoren eines Stylesheets ein XML-Ausgangsdokument auf zwei wesentliche Arten transformieren: Sie können dessen Inhalt bearbeiten und sortieren, bei Bedarf auch vollständig neu anordnen, und sie können ihn in ein anderes Format umwandeln. Bei Firefox steht dabei die unmittelbare Umwandlung in HTML im Vordergrund, das der Browser anschließend anzeigen kann.

## Was ist XSLT?

Die eXtensible Stylesheet Language/Transform ist eine sehr leistungsfähige Sprache. Eine vollständige Erläuterung würde den Rahmen dieses Artikels bei Weitem sprengen. Ein kurzer Überblick über einige grundlegende Konzepte hilft jedoch dabei, die nachfolgende Beschreibung der Möglichkeiten von Netscape zu verstehen.

Ein XSLT-Stylesheet ist ein XML-Dokument. Anders als CSS, das eine eigene Syntax besitzt, muss ein XSLT-Stylesheet daher sämtliche XML-Regeln erfüllen und insbesondere wohlgeformt sein. Das Transformationsmodell besteht also darin, dass ein XML-Dokument zur Transformation eines anderen XML-Dokuments verwendet wird.

Ein XSLT-Stylesheet wird durch einen standardisierten XSLT-Kopf als solches gekennzeichnet. Das äußerste Element eines XSLT-Stylesheets muss das Element `<xsl:stylesheet>` sein; alternativ ist `<xsl:transform>` zulässig. Dieses Element enthält mindestens eine Namespace-Deklaration und das obligatorische Attribut `version`. Weitere Namespaces und drei optionale Attribute können ebenfalls enthalten sein.

## Der XSLT-Namespace

Der obligatorische Namespace für XSLT lautet `"http://www.w3.org/1999/XSL/Transform"`. Namespaces sorgen in XML häufig für Verwirrung. Obwohl sie oft wie URIs aussehen, verweisen sie nicht auf eine Ressource unter der angegebenen Adresse. Stattdessen dienen sie als eindeutige Kennung für eine bekannte Gruppe von Elementen. Die Zeichenfolge `"http://www.w3.org/1999/XSL/Transform"` ist eine Konstante, die entsprechend gekennzeichnete Elemente der Gruppe von Tags zuordnet, die das W3C in seiner XSLT-Empfehlung von 1999 festgelegt hat. Eine weitere Zeichenfolge, die gelegentlich in Stylesheets vorkommt, ist `"http://www.w3.org/TR/WD-xsl"`. Sie kennzeichnet die Übereinstimmung mit einem früheren Arbeitsentwurf des W3C-Dokuments – daher „WD“ für „Working Draft“. Dieser ältere Namespace ist mit dem später vom W3C verabschiedeten Namespace nicht kompatibel und wird von Netscape nicht unterstützt.

Da es mühsam wäre, `"http://www.w3.org/1999/XSL/Transform"` wiederholt einzugeben, und das Markup dadurch schwer lesbar würde, gibt es einen standardisierten Mechanismus, um dem Namespace im Kopf des Stylesheets einen Kurznamen zuzuweisen. Ein vollständiges Beispiel für das öffnende Stylesheet-Element könnte so aussehen:

```xml
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0">
```

Das Pseudoattribut `xmlns` ordnet den Kurznamen `xsl` dem vollständigen Namespace zu, sodass er im restlichen Dokument verwendet werden kann. Deshalb trägt das obige Stylesheet-Element das Präfix `xsl:`. `xsl` ist zwar das übliche Präfix, aber nicht vorgeschrieben; Sie können auch ein anderes wählen. Alle Beispiele in diesem Artikel setzen das Präfix `xsl` voraus.

## Wie XSLT XML-Bäume verarbeitet

Die XSLT-Transformations-Engine, auch Prozessor genannt, arbeitet nicht direkt mit Dokumenten. Bevor die Transformation stattfinden kann, müssen die XML-Ausgangsdokumente und die Stylesheet-Dokumente von einem Parser verarbeitet werden. Dieser erstellt im Arbeitsspeicher eine abstrakte Darstellung der Dokumentstruktur. Diese Darstellung wird als Baum bezeichnet und vom Prozessor tatsächlich verarbeitet. Der Baum ist ein abstrakter Datentyp: ein konzeptionelles Modell, das je nach Parser und Prozessor unterschiedlich implementiert werden kann. Netscape verwendet dafür eine Struktur, die dem W3C-DOM ähnelt; andere Implementierungen sind jedoch möglich. Die einzigen Anforderungen betreffen die Anordnung der Objekte im Baum, ihre Eigenschaften und ihre Beziehungen zueinander.

Der Baum besteht aus einer hierarchischen Struktur von Knoten. Er kann sieben verschiedene Knotentypen enthalten: einen einzigen Wurzelknoten sowie Elementknoten, Textknoten, Attributknoten, Kommentarknoten, Knoten für Verarbeitungsanweisungen und Namespace-Knoten.

An der Spitze des Baums steht der Wurzelknoten. Er entspricht keinem einzelnen Bestandteil des XML-Dokuments, sondern stellt das gesamte Dokument dar. Unterhalb des Wurzelknotens befinden sich seine Kindknoten. Das können Elemente, Kommentare, Verarbeitungsanweisungen und weitere Knotentypen sein. Einige dieser Kindknoten können ihrerseits Kindknoten besitzen. So kann sich die Hierarchie über mehrere Ebenen fortsetzen. Dabei gelten bestimmte Einschränkungen dafür, welche Knotentypen wo vorkommen dürfen: Textknoten beispielsweise können keine Kindknoten haben.

Auch das Ergebnis der Verarbeitung durch den Prozessor ist ein Baum. Netscape verwendet diesen Baum, um den Inhalt im Browserfenster darzustellen.

## XPath und die Auswahl von Knoten

Im Wesentlichen besteht ein XSLT-Stylesheet aus einer Reihe von Regeln, sogenannten Templates. Sie legen fest, dass ein Knoten, der einem bestimmten Muster entspricht, auf eine bestimmte Weise verarbeitet und an einer bestimmten Stelle im Ergebnisbaum eingefügt werden soll. Wie das im Einzelnen geschieht, bleibt dem Prozessor überlassen. Da die Ausführungsreihenfolge des Stylesheets nicht garantiert ist, unterstützt XSLT keine Funktionen, die Seiteneffekte erzeugen. Darin ähnelt es Lisp oder Scheme.

Transformationen setzen voraus, dass der Prozessor einzelne Knoten im Baum gezielt finden kann. Dafür verwendet das W3C eine eigenständige Sprache: XPath. Sie wird auch außerhalb von XSLT eingesetzt. Wie der Name andeutet, beschreibt XPath einen „Pfad“, dem der Prozessor durch den Baum folgen muss, um den gewünschten Knoten zu erreichen. Dieser Pfad besteht aus XPath-spezifischen Ausdrücken, die ausgewertet werden. Sie können Bedingungen für die Auswahl, Angaben zu Beziehungen zwischen Knoten und/oder Richtungsangaben innerhalb des Baums enthalten. Eine ausführlichere Beschreibung der in XSLT am häufigsten verwendeten Bestandteile von XPath finden Sie im Referenzabschnitt.

Mögliche Konflikte bei der Zuordnung von Templates werden anhand abgestufter Vorrangregeln gelöst. Im Allgemeinen hat eine spezifischere Template-Regel Vorrang vor einer weniger spezifischen. Sind die Regeln ansonsten gleichrangig, hat die Regel Vorrang, die später im Dokument steht.

Stylesheets können über eine Verarbeitungsanweisung mit einem XML-Dokument verknüpft werden. Um festzulegen, welches XSLT-Stylesheet ein bestimmtes XML-Dokument verarbeiten soll, fügen Sie die Verarbeitungsanweisung in das XML-Dokument selbst ein. Wenn das Stylesheet beispielsweise `inventory.xsl` heißt und sich im selben Verzeichnis wie das XML-Dokument befindet, sieht die Verarbeitungsanweisung im XML-Dokument so aus:

```xml
<?xml-stylesheet type="text/xml" href="inventory.xsl"?>
```

Sie muss im Prolog des XML-Dokuments stehen.

## Einfaches Beispiel

Dieses erste Beispiel zeigt die Grundlagen einer XSLT-Transformation im Browser. Es verwendet ein XML-Dokument mit Informationen zu einem Artikel – Titel, Autorenliste und Fließtext – und stellt diese in einer für Menschen lesbaren Form dar.

Das XML-Dokument (**example.xml**) ist unten dargestellt.

```xml
<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="example.xsl"?>
<Article>
  <Title>My Article</Title>
  <Authors>
    <Author>Mr. Foo</Author>
    <Author>Mr. Bar</Author>
  </Authors>
  <Body>This is my article text.</Body>
</Article>
```

Die Verarbeitungsanweisung `?xml-stylesheet` in der XML-Datei gibt über ihr Attribut `href` an, welches XSLT-Stylesheet angewendet werden soll.

Die XSL-Stylesheet-Datei (**example.xsl**) ist unten dargestellt:

```xml
<?xml version="1.0"?>
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">

  <xsl:output method="text"/>

  <xsl:template match="/">
    Article - <xsl:value-of select="/Article/Title"/>
    Authors: <xsl:apply-templates select="/Article/Authors/Author"/>
  </xsl:template>

  <xsl:template match="Author">
    - <xsl:value-of select="." />
  </xsl:template>

</xsl:stylesheet>
```

Ein XSLT-Stylesheet beginnt mit dem Element `xsl:stylesheet`, das alle _Templates_ enthält, aus denen die endgültige Ausgabe erzeugt wird. Das obige Beispiel enthält zwei Templates: eines für den Wurzelknoten und eines für `Author`-Knoten. Das Template für den Wurzelknoten gibt zunächst den Titel des Artikels aus. Anschließend veranlasst es über `apply-templates` die Verarbeitung aller Templates für `Author`-Knoten, die Kindknoten des `Authors`-Knotens sind.

So probieren Sie das Beispiel aus:

1. Erstellen Sie ein Verzeichnis in Ihrem Dateisystem und legen Sie darin die oben aufgeführten Dateien `example.xml` und `example.xsl` an.
2. [Starten Sie einen lokalen Server](/de/docs/Learn_web_development/Howto/Tools_and_setup/set_up_a_local_testing_server#running_a_local_http_server) in dem Verzeichnis, das die Dateien enthält. So können Sie die Dateien im Browser aufrufen, als würden sie im Internet bereitgestellt.

   > [!WARNING]
   > Wenn Sie die XML-Datei direkt aus dem Dateisystem öffnen, funktioniert das Beispiel nicht. Das Laden des Stylesheets aus dem Dateisystem gilt als [Cross-Origin-Anfrage](/de/docs/Web/HTTP/Guides/CORS) und wird standardmäßig blockiert.
   > Wenn Sie XML-Datei und Stylesheet über denselben lokalen Server bereitstellen, haben sie denselben Origin.

3. Öffnen Sie **example.xml** im Browser.
4. Die Ausgabe im Browser sieht dann wie folgt aus:

   ```plain
   Browser Output :

       Article - My Article
       Authors:
       - Mr. Foo
       - Mr. Bar
   ```

## HTML erzeugen

Eine häufige Anwendung von XSLT im Browser ist die clientseitige Umwandlung von XML in HTML. In diesem Beispiel wird das Eingabedokument `example2.xml`, das Informationen zu einem Artikel enthält, in ein HTML-Dokument transformiert.

Das Element `<body>` des Artikels enthält nun HTML-Elemente (ein `<b>`- und ein `<u>`-Tag). Das XML-Dokument enthält sowohl HTML- als auch XML-Elemente, benötigt aber nur einen Namespace, nämlich für die XML-Elemente. Da kein HTML-Namespace verwendet wird und die Verwendung des XHTML-Namespace XSL dazu zwingen würde, ein XML-Dokument zu erzeugen, das sich nicht wie ein HTML-Dokument verhält, sorgt `xsl:output` im XSL-Stylesheet dafür, dass das Ergebnisdokument als HTML behandelt wird. Für die XML-Elemente wird ein eigener Namespace benötigt: `http://devedge.netscape.com/2002/de`. Ihm wird das Präfix myNS zugewiesen: `(xmlns:myNS="http://devedge.netscape.com/2002/de")`.

### XML-Datei

```xml
<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="example2.xsl"?>
  <myNS:Article xmlns:myNS="http://devedge.netscape.com/2002/de">
    <myNS:Title>My Article</myNS:Title>
    <myNS:Authors>
      <myNS:Author company="Foopy Corp.">Mr. Foo</myNS:Author>
      <myNS:Author>Mr. Bar</myNS:Author>
    </myNS:Authors>
    <myNS:Body>
      The <b>rain</b> in <u>Spain</u> stays mainly in the plains.
    </myNS:Body>
  </myNS:Article>
```

Das verwendete XSL-Stylesheet benötigt zwei Namespaces: einen für die XSLT-Elemente und einen für die eigenen XML-Elemente im XML-Dokument. Die Ausgabe des XSL-Stylesheets wird mithilfe des Elements `xsl:output` auf `HTML` festgelegt. Da die Ausgabe als HTML festgelegt ist und die resultierenden Elemente (blau markiert) keinen Namespace besitzen, werden sie als HTML-Elemente behandelt.

### XSL-Stylesheet mit zwei Namespaces

```xml
<?xml version="1.0"?>
<xsl:stylesheet version="1.0"
                xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
                xmlns:myNS="http://devedge.netscape.com/2002/de">

  <xsl:output method="html"/>
  …
</xsl:stylesheet version="1.0">
```

Ein Template für den Wurzelknoten des XML-Dokuments wird erstellt und verwendet, um die Grundstruktur der HTML-Seite zu erzeugen.

### Das grundlegende HTML-Dokument erstellen

```xml
…
<xsl:template match="/">
<html>

  <head>

    <title>
      <xsl:value-of select="/myNS:Article/myNS:Title"/>
    </title>

    <style>
      .myBox {margin:10px 155px 0 50px; border: 1px dotted #639ACE; padding:0 5px 0 5px;}
    </style>

  </head>

  <body>
    <p class="myBox">
      <span class="title">
        <xsl:value-of select="/myNS:Article/myNS:Title"/>
      </span> </br>

      Authors:   <br />
        <xsl:apply-templates select="/myNS:Article/myNS:Authors/myNS:Author"/>
    </p>

    <p class="myBox">
      <xsl:apply-templates select="//myNS:Body"/>
    </p>

  </body>

</html>
</xsl:template>
…
```

Um das Beispiel zu vervollständigen, werden drei weitere `xsl:template`-Elemente benötigt. Das erste verarbeitet die Knoten der Autoren, das zweite den Knoten für den Artikeltext. Das dritte Template besitzt eine allgemeine Regel, die auf jeden Knoten und jedes Attribut passt. Es ist erforderlich, um die HTML-Elemente im XML-Dokument zu erhalten: Es erfasst sie alle und kopiert sie in das HTML-Dokument, das durch die Transformation entsteht.

### Die letzten drei Templates

```xml
…
<xsl:template match="myNS:Author">
    --   <xsl:value-of select="." />

  <xsl:if test="@company">
    ::   <b>  <xsl:value-of select="@company" />  </b>
  </xsl:if>

  <br />
</xsl:template>
```

```xml
<xsl:template match="myNS:Body">
  <xsl:copy>
    <xsl:apply-templates select="@*|node()"/>
  </xsl:copy>
</xsl:template>

<xsl:template match="@*|node()">
  <xsl:copy>
    <xsl:apply-templates select="@*|node()"/>
  </xsl:copy>
</xsl:template>
…
```

Das fertige XSLT-Stylesheet sieht wie folgt aus:

### Fertiges XSLT-Stylesheet

```xml
<?xml version="1.0"?>
<xsl:stylesheet version="1.0"
                xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
                xmlns:myNS="http://devedge.netscape.com/2002/de">

  <xsl:output method="html" />

  <xsl:template match="/">
    <html>

      <head>

        <title>
          <xsl:value-of select="/myNS:Article/myNS:Title"/>
        </title>

        <style>
          .myBox {margin:10px 155px 0 50px; border: 1px dotted #639ACE; padding:0 5px 0 5px;}
        </style>

      </head>

      <body>
        <p class="myBox">
          <span class="title">
            <xsl:value-of select="/myNS:Article/myNS:Title"/>
          </span> <br />

          Authors:   <br />
            <xsl:apply-templates select="/myNS:Article/myNS:Authors/myNS:Author"/>
          </p>

        <p class="myBox">
          <xsl:apply-templates select="//myNS:Body"/>
        </p>

      </body>

    </html>
  </xsl:template>

  <xsl:template match="myNS:Author">
      --   <xsl:value-of select="." />

    <xsl:if test="@company">
      ::   <b>  <xsl:value-of select="@company" />  </b>
    </xsl:if>

    <br />
  </xsl:template>

  <xsl:template match="myNS:Body">
    <xsl:copy>
      <xsl:apply-templates select="@*|node()"/>
    </xsl:copy>
  </xsl:template>

  <xsl:template match="@*|node()">
      <xsl:copy>
        <xsl:apply-templates select="@*|node()"/>
      </xsl:copy>
  </xsl:template>
</xsl:stylesheet>
```

## XSLT-/XPath-Referenz

- [Elemente](/de/docs/Web/XML/XSLT/Reference/Element)
- [Achsen](/de/docs/Web/XML/XPath/Reference/Axes)
- [Funktionen](/de/docs/Web/XML/XPath/Reference/Functions)

## Weiterführende Informationen

### Bücher

- **XSLT: Programmer's Reference, Second Edition**
  - **Autor**: Michael H. Kay
  - **Umfang**: 992 Seiten
  - **Verlag**: Wrox; 2. Auflage (3. Mai 2001)
  - **ISBN**: 0764543814
    - Michael Kay ist Mitglied der W3C XSL Working Group und Entwickler des Open-Source-XSLT-Prozessors Saxon. Er ist außerdem Autor des einzigen Buchs zu diesem Thema, das eine zweite Auflage erreicht hat. Das Buch ist sehr umfangreich, gut strukturiert und behandelt XSLT bis ins Detail – mitunter in ermüdender Ausführlichkeit.

<https://www.amazon.com/XSLT-Programmers-Reference-Programmer/dp/0764543814>

- **XSLT**
  - **Autor**: Doug Tidwell
  - **Umfang**: 473 Seiten
  - **Verlag**: O'Reilly Media; 1. Auflage (15. August 2001)
  - **ISBN**: 0596000537
    - Doug Tidwell ist leitender Entwickler bei IBM und ein bekannter Fürsprecher von XML-Technologien. Er hat auf der umfangreichen XML-Entwicklerseite von IBM mehrere Artikel und Tutorials zu verschiedenen Aspekten von XML veröffentlicht. Dieses Buch ist etwas weniger umfassend als das von Michael Kay, vermittelt die Grundlagen aber gut und bietet einige interessante Beispiele.

<https://www.amazon.com/Xslt-Doug-Tidwell/dp/0596000537>

- **Learning XML, Second Edition**
  - **Autor**: Erik T. Ray
  - **Umfang**: 432 Seiten
  - **Verlag**: O'Reilly Media; 2. Auflage (22. September 2003)
  - **ISBN**: 0596004206
    - Wie der Titel andeutet, bietet dieses Buch einen allgemeinen Überblick über XML. Kapitel 6 widmet sich speziell XSLT.

<https://www.amazon.com/gp/product/0596004206>

### Spezifikationen

- **Die XSL-Hauptseite**: <https://www.w3.org/Style/XSL/>
- **Überblick über die XSLT-Spezifikationen**: <https://www.w3.org/TR/xslt/>
- **Archiv öffentlicher Diskussionen zu Styles (CSS und XSLT)**: [https://lists.w3.org/Archives/Public/www-style/](https://lists.w3.org/Archives/Public/www-style/)
- **Überblick über die XPath-Spezifikationen**: <https://www.w3.org/TR/xpath/>

### Artikel

- [XSL-Transformationen](https://www.ibiblio.org/xml/books/bible3/chapters/ch15.html) von Elliotte Rusty Harold
- [Was ist XSLT?](https://www.xml.com/pub/a/2000/08/holman/index.html) von G. Ken Holman

### Tutorials und Beispiele

- [Jenis XSLT-Seiten](https://www.jenitennison.com/xslt/)
- [XMLPitstop.com](https://web.archive.org/web/20211209064736/https://www.xmlpitstop.com/default_datatype_SSC.html)
- [XPath-Tutorial](https://zvon.org/xxl/XPathTutorial/General/examples.html) von Miloslav Nic und Jiri Jirat
- [XSL-Tutorial](https://nwalsh.com/docs/tutorials/xsl/) von Paul Grosso und Norman Walsh
- [XSLT-Tutorial](https://zvon.org/xxl/XSLTutorial/Books/Book1/index.html) von Miloslav Nic
