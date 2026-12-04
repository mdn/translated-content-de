---
title: PI-Parameter
slug: Web/XML/XSLT/Guides/PI_Parameters
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

XSLT unterstützt die Übergabe von Parametern an ein Stylesheet bei dessen Ausführung. Bei Verwendung des [`XSLTProcessor`](/de/docs/Web/API/XSLTProcessor) in JavaScript ist dies schon seit einiger Zeit möglich. Bei Verwendung einer `<?xml-stylesheet?>`-Verarbeitungsanweisung (Processing Instruction, PI) gab es jedoch bisher keine Möglichkeit, Parameter zu übergeben.

Um dies zu ermöglichen, wurden in [Firefox 2](/de/docs/Mozilla/Firefox/Releases/2) zwei neue PIs implementiert (Einzelheiten finden Sie unten unter [Unterstützte Versionen](#unterstützte_versionen)): `<?xslt-param?>` und `<?xslt-param-namespace?>`. Beide PIs können „Pseudoattribute“ enthalten, genau wie die `xml-stylesheet`-PI.

Das folgende Dokument übergibt die beiden Parameter „color“ und „size“ an das Stylesheet „style.xsl“.

```xml
<?xslt-param name="color" value="blue"?>
<?xslt-param name="size" select="2"?>
<?xml-stylesheet type="text/xsl" href="style.xsl"?>
```

Beachten Sie, dass diese PIs keine Wirkung haben, wenn die Transformation mit dem `XSLTProcessor`-Objekt in JavaScript durchgeführt wird.

## Verarbeitungsanweisungen

Die Attribute in den PIs `xslt-param` und `xslt-param-namespace` werden nach den in [xml-stylesheet](https://www.w3.org/TR/xml-stylesheet/) festgelegten Regeln geparst. Unbekannte Attribute müssen ignoriert werden. Das Parsen eines Attributs darf nicht daran scheitern, dass ein unbekanntes Attribut vorhanden ist, solange dieses der Syntax von `xml-stylesheet` entspricht.

Sowohl die `xslt-param`- als auch die `xslt-param-namespace`-PIs müssen im Prolog des Dokuments stehen, also vor dem ersten Element-Tag. Alle PIs im Prolog müssen berücksichtigt werden, unabhängig davon, ob sie vor oder nach einer `xml-stylesheet`-PI stehen.

Wenn mehrere `xml-stylesheet`-PIs vorhanden sind, gelten die Parameter für alle Stylesheets, da gemäß der XSLT-Spezifikation alle Stylesheets in ein einziges Stylesheet importiert werden. Quellenangabe? Beachten Sie, dass mehrere `xml-stylesheet`-XSLT-PIs in Firefox derzeit nicht unterstützt werden.

### xslt-param

Die `xslt-param`-PI unterstützt vier Attribute:

- `name`
  - : Der Teil des Parameternamens, der dem lokalen Namen entspricht. Das Attribut wird nicht auf seine Syntax geprüft. Wenn es jedoch kein gültiger [NCName](https://www.w3.org/TR/xml-names/#NT-NCName) ist, stimmt es mit keinem Parameter im Stylesheet überein.
- `namespace`
  - : Der Namensraum des Parameternamens. Das Attribut wird nicht auf seine Syntax geprüft.
- `value`
  - : Enthält den Zeichenfolgenwert für den Parameter. Der Attributwert wird als Parameterwert verwendet. Der Datentyp ist immer _string_.
- `select`
  - : Ein [XPath](/de/docs/Web/XML/XPath)-Ausdruck für den Parameter. Der Attributwert wird als XPath-Ausdruck geparst. Das Ergebnis der Auswertung des Ausdrucks wird als Parameterwert verwendet.

Wenn das Attribut `name` fehlt oder leer ist, wird die PI ignoriert.

Wenn das Attribut `namespace` fehlt oder leer ist, wird der leere Namensraum verwendet.

Es ist kein Fehler, einen Parameternamen anzugeben, der im Stylesheet nicht existiert (oder der dort eine Variable bezeichnet). Die PI wird ignoriert.

Wenn sowohl `value` als auch `select` vorhanden sind oder wenn weder `value` noch `select` vorhanden ist, wird die PI ignoriert.

Beachten Sie, dass `value="..."` nicht exakt `select="'...'"` entspricht, da der Wert sowohl Apostrophe als auch Anführungszeichen enthalten kann.

#### Beispiele

Den Parameter „color“ auf die Zeichenfolge „red“ setzen:

```xml
<?xslt-param name="color" value="red"?>
```

Den Parameter „columns“ auf die Zahl 2 setzen:

```xml
<?xslt-param name="columns" select="2"?>
```

Den Parameter „books“ auf eine Knotenmenge setzen, die alle `<book>`-Elemente im leeren Namensraum enthält:

```xml
<?xslt-param name="books" select="//book"?>
```

Den Parameter „show-toc“ auf den booleschen Wert `true` setzen:

```xml
<?xslt-param name="show-toc" select="true()"?>
```

#### Der Kontext des select-Attributs

Zum Parsen und Auswerten des Ausdrucks im Attribut **select** wird der folgende Kontext verwendet:

- Der Kontextknoten ist der Knoten, der bei der Ausführung des Stylesheets als anfänglicher aktueller Knoten verwendet wird.
- Die Kontextposition ist die Position des Kontextknotens in der anfänglichen Liste aktueller Knoten, die bei der Ausführung des Stylesheets verwendet wird.
- Die Kontextgröße ist die Größe dieser anfänglichen Liste aktueller Knoten.
- Es sind keine Variablen verfügbar.
- Als Funktionsbibliothek wird die Standardfunktionsbibliothek von XPath verwendet.
- Die Namensraumdeklarationen werden durch die `xslt-param-namespace`-PIs bestimmt, siehe unten.

Wenn das Attribut **select** nicht geparst oder ausgeführt werden kann, wird die PI ignoriert (insbesondere erfolgt kein Rückgriff auf das Attribut **value**).

### xslt-param-namespace

Die `xslt-param-namespace`-PI verwendet zwei Attribute:

- prefix
  - : Das Präfix, dem ein Namensraum zugeordnet wird.
- namespace
  - : Der Namensraum, der dem Präfix zugeordnet wird.

Eine `xslt-param-namespace`-PI beeinflusst den Ausdruck im Attribut **select** aller `xslt-param`-PIs, die auf sie folgen. Dies gilt auch dann, wenn zwischen der `xslt-param-namespace`-PI und den `xslt-param`-PIs andere Knoten wie Kommentare oder weitere PIs stehen.

Es ist kein Fehler, wenn mehrere PIs dasselbe Präfix verwenden. Jede neue PI ändert lediglich den Namensraum, dem das Präfix zugeordnet ist.

Wenn **prefix** fehlt, leer ist oder kein gültiger NCName ist, wird die PI ignoriert.

Wenn **namespace** fehlt, wird die PI ignoriert. Wenn **namespace** leer ist, wird die Zuordnung des Präfixes aufgehoben.

#### Beispiele

Den Parameter „books“ auf eine Knotenmenge setzen, die alle `<book>`-Elemente im Namensraum `http://www.example.org/myNamespace` enthält:

```xml
<?xslt-param-namespace prefix="my" namespace="http://www.example.org/myNamespace"?>
<?xslt-param name="books" select="//my:book"?>
```

## Unterstützte Versionen

Unterstützt ab Firefox 2.0.0.1. Das Attribut **value** wird in Firefox 2 unterstützt, aber das Attribut **select** führt in Version 2.0 bei einigen Ausdrücken zum Absturz.

## Mögliche zukünftige Entwicklungen

Sollten beliebige XSLT-Funktionen im Ausdruck erlaubt sein? `document()` scheint nützlich, aber es scheint schwierig, die Invariante aufrechtzuerhalten, dass `generate-id()` für dasselbe Dokument dieselbe Zeichenfolge erzeugt.

Wie wäre es mit der Abfrage von URL-Parametern im XSLT-Stylesheet? Beispielsweise, um sie an bestimmte \<xsl:param>-Parameter zu übergeben.
