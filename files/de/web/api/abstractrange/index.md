---
title: AbstractRange
slug: Web/API/AbstractRange
l10n:
  sourceCommit: 832482e02d94d0a0fa864620c922366c09522ae1
---

{{APIRef("DOM")}}

Das abstrakte Interface **`AbstractRange`** ist die Basisklasse, auf der alle {{Glossary("DOM", "DOM")}}-Bereichstypen definiert sind. Ein **Bereich** ist ein Objekt, das den Anfangs- und Endpunkt eines Inhaltsabschnitts innerhalb des Dokuments angibt.

> [!NOTE]
> Da `AbstractRange` ein abstraktes Interface ist, können Sie kein Objekt dieses Typs direkt instanziieren. Verwenden Sie stattdessen die Interfaces [`Range`](/de/docs/Web/API/Range) oder [`StaticRange`](/de/docs/Web/API/StaticRange). Was diese beiden Interfaces unterscheidet und welches für Ihre Zwecke geeignet ist, erfahren Sie in der jeweiligen Dokumentation.

{{InheritanceDiagram}}

## Instanzeigenschaften

- [`collapsed`](/de/docs/Web/API/AbstractRange/collapsed) {{ReadOnlyInline}}
  - : Ein boolescher Wert, der `true` ist, wenn der Bereich _zusammengefallen_ ist. Bei einem zusammengefallenen Bereich sind Anfangs- und Endposition identisch; der Bereich hat somit eine Länge von null Zeichen.
- [`endContainer`](/de/docs/Web/API/AbstractRange/endContainer) {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : Das [`Node`](/de/docs/Web/API/Node)-Objekt, in dem sich das durch die Eigenschaft `endOffset` angegebene Ende des Bereichs befindet.
- [`endOffset`](/de/docs/Web/API/AbstractRange/endOffset) {{ReadOnlyInline}}
  - : Ein ganzzahliger Wert, der den Offset in Zeichen vom Anfang des Knoteninhalts bis zum letzten Zeichen des durch das Bereichsobjekt dargestellten Bereichs angibt. Dieser Wert muss kleiner als die Länge des Knotens `endContainer` sein.
- [`startContainer`](/de/docs/Web/API/AbstractRange/startContainer) {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : Der DOM-[`Node`](/de/docs/Web/API/Node), in dem sich der durch die Eigenschaft `startOffset` angegebene Anfang des Bereichs befindet.
- [`startOffset`](/de/docs/Web/API/AbstractRange/startOffset) {{ReadOnlyInline}}
  - : Ein ganzzahliger Wert, der den Offset in Zeichen vom Anfang des Knoteninhalts bis zum ersten Zeichen des Inhalts angibt, auf den sich das Bereichsobjekt bezieht. Dieser Wert muss kleiner als die Länge des durch `startContainer` angegebenen Knotens sein.

## Instanzmethoden

_Das Interface `AbstractRange` stellt keine Methoden bereit._

## Hinweise zur Verwendung

### Bereichstypen

Alle Inhaltsbereiche innerhalb eines [`document`](/de/docs/Web/API/Document) werden durch Instanzen von Interfaces beschrieben, die auf `AbstractRange` basieren. Es gibt zwei solche Interfaces:

- [`Range`](/de/docs/Web/API/Range)
  - : Das Interface `Range` gibt es schon seit Langem. Erst vor Kurzem wurde es neu definiert, sodass es auf `AbstractRange` basiert, als die Definition weiterer Formen von Bereichsdaten erforderlich wurde. `Range` stellt Methoden bereit, mit denen Sie die Endpunkte eines Bereichs ändern, Bereiche vergleichen, Überschneidungen zwischen Bereichen erkennen und weitere Aufgaben ausführen können.
- [`StaticRange`](/de/docs/Web/API/StaticRange)
  - : Ein `StaticRange` ist ein einfacher Bereich, der nach seiner Erstellung nicht mehr geändert werden kann. Insbesondere ändert sich der Bereich nicht, wenn der Knotenbaum verändert wird. Das ist nützlich, wenn Sie einen Bereich angeben müssen, der nur einmal verwendet wird, da so der Leistungs- und Ressourcenaufwand des komplexeren Interfaces [`Range`](/de/docs/Web/API/Range) vermieden wird.

### Inhalt von Elementen

Wenn Sie auf den Inhalt eines Elements zugreifen möchten, beachten Sie, dass sowohl das Element selbst als auch der darin enthaltene Text jeweils ein Knoten sind. Um einen Endpunkt des Bereichs innerhalb des Textes eines Elements festzulegen, suchen Sie den Textknoten innerhalb des Elements:

```js
const startElem = document.querySelector("p");
const endElem = startElem.querySelector("span");
const range = document.createRange();

range.setStart(startElem, 0);
range.setEnd(endElem, endElem.childNodes[0].length / 2);
const contents = range.cloneContents();

document.body.appendChild(contents);
```

Dieses Beispiel erstellt einen neuen Bereich namens `range` und setzt dessen Anfangspunkt auf den dritten Kindknoten des ersten Elements. Der Endpunkt wird auf die Mitte des ersten Kindknotens des `span`-Elements gesetzt. Anschließend wird der Bereich verwendet, um seinen Inhalt zu kopieren.

### Bereiche und die Hierarchie des DOM

Um einen Zeichenbereich innerhalb eines Dokuments so zu definieren, dass er sich über beliebig viele Knotengrenzen erstrecken kann und möglichst unempfindlich gegenüber Änderungen am DOM ist, können Sie nicht einfach den Offset des ersten und letzten Zeichens im {{Glossary("HTML", "HTML")}} angeben. Dafür gibt es mehrere gute Gründe.

Erstens betrachtet der Browser Ihre Seite nach dem Laden nicht mehr als HTML. Die geladene Seite ist ein Baum aus DOM-[`Node`](/de/docs/Web/API/Node)-Objekten. Deshalb müssen Sie Anfang und Ende eines Bereichs anhand von Knoten und Positionen innerhalb dieser Knoten angeben.

Zweitens benötigen Sie eine Möglichkeit, Positionen relativ zu Knoten im Baum statt als globale Positionen im gesamten Dokument darzustellen, um Änderungen am DOM-Baum so gut wie möglich zu unterstützen. Wenn Sie Stellen innerhalb des Dokuments als Offsets innerhalb eines bestimmten Knotens definieren, bleiben diese Positionen in einem gewissen Rahmen mit dem Inhalt verknüpft, auch wenn Knoten dem DOM-Baum hinzugefügt, daraus entfernt oder darin verschoben werden. Es gibt offensichtliche Grenzen – etwa wenn ein Knoten hinter den Endpunkt eines Bereichs verschoben oder sein Inhalt stark verändert wird –, aber diese Vorgehensweise ist deutlich besser als keine.

Drittens lassen sich Anfangs- und Endpositionen, die relativ zu Knoten definiert sind, im Allgemeinen leichter effizient verarbeiten. Statt das DOM durchlaufen zu müssen, um zu ermitteln, worauf sich ein globaler Offset bezieht, kann der {{Glossary("user_agent", "User Agent")}} (Browser) direkt zum Knoten der Anfangsposition gehen und sich von dort bis zum angegebenen Offset im Endknoten vorarbeiten.

Betrachten Sie zur Veranschaulichung das folgende HTML:

```html
<div class="container">
  <div class="header">
    <img src="..." alt="" class="sitelogo" />
    <h1>The Ultimate Website</h1>
  </div>
  <article>
    <section class="entry" id="entry1">
      <h2>Section 1: An interesting thing…</h2>
      <p>A <em>very</em> interesting thing happened on the way to the forum…</p>
      <aside class="callout">
        <h2>Aside</h2>
        <p>An interesting aside to share with you…</p>
      </aside>
    </section>
  </article>
  <pre id="log"></pre>
</div>
```

Nach dem Laden des HTML und dem Aufbau der DOM-Darstellung des Dokuments sieht der entstandene DOM-Baum so aus:

![Diagramm des DOM einer einfachen Webseite](simpledom.svg)

In diesem Diagramm sind die Knoten, die HTML-Elemente darstellen, grün dargestellt. Jede darunterliegende Zeile zeigt die nächste Ebene des DOM-Baums. Die blauen Knoten sind Textknoten und enthalten den Text, der auf dem Bildschirm angezeigt wird. Der Inhalt jedes Elements ist im Baum darunter angeordnet. Dabei können weitere Verzweigungen entstehen, wenn Elemente andere Elemente und Textknoten enthalten.

Wenn Sie einen Bereich erstellen möchten, der den Inhalt des Elements {{HTMLElement("p")}} mit dem Inhalt `"A <em>very</em> interesting thing happened on the way to the forum…"` umfasst, können Sie dies so tun:

```js
const pRange = document.createRange();
pRange.selectNodeContents(document.querySelector("#entry1 p"));
```

Da wir den gesamten Inhalt des `<p>`-Elements einschließlich seiner Nachkommen auswählen möchten, funktioniert dies wie gewünscht.

Wenn wir stattdessen den Text „An interesting thing…“ von der Überschrift des {{HTMLElement("section")}}-Elements (einem {{HTMLElement("Heading_Elements", "h2")}}-Element) bis einschließlich der Buchstaben „ve“ im darunterliegenden {{HTMLElement("em")}}-Element des Absatzes kopieren möchten, funktioniert der folgende Code:

```js
const range = document.createRange();
const startNode = document.querySelector("section h2").childNodes[0];
range.setStart(startNode, 11);

const endNode = document.querySelector("#entry1 p em").childNodes[0];
range.setEnd(endNode, 2);

const fragment = range.cloneContents();
```

Hier ergibt sich eine interessante Frage: Wir erfassen Inhalte aus mehreren Knoten auf unterschiedlichen Ebenen der DOM-Hierarchie und von einem dieser Knoten nur einen Teil. Wie sollte das Ergebnis aussehen?

Glücklicherweise behandelt die DOM-Spezifikation genau diesen Fall. In diesem Beispiel rufen wir [`cloneContents()`](/de/docs/Web/API/Range/cloneContents) für den Bereich auf, um ein neues [`DocumentFragment`](/de/docs/Web/API/DocumentFragment)-Objekt zu erstellen. Dieses enthält einen DOM-Teilbaum, der den Inhalt des angegebenen Bereichs nachbildet. Dazu erstellt `cloneContents()` alle Knoten, die nötig sind, um die Struktur des Bereichs zu erhalten – aber keine weiteren.

In diesem Beispiel liegt der Anfang des angegebenen Bereichs innerhalb des Textknotens unter der Überschrift des Abschnitts. Das neue `DocumentFragment` muss daher ein {{HTMLElement("Heading_Elements", "h2")}}-Element und darunter einen Textknoten enthalten.

Das Ende des Bereichs liegt unter dem {{HTMLElement("p")}}-Element, weshalb auch dieses im neuen Fragment benötigt wird. Gleiches gilt für den Textknoten mit dem Wort „A“, da er im Bereich enthalten ist. Schließlich werden unter dem `<p>`-Element auch ein `<em>`-Element und ein darunterliegender Textknoten hinzugefügt.

Der Inhalt der Textknoten ergibt sich aus den Offsets, die beim Aufruf von [`setStart()`](/de/docs/Web/API/Range/setStart) und [`setEnd()`](/de/docs/Web/API/Range/setEnd) für diese Textknoten angegeben wurden. Bei einem Offset von 11 im Text der Überschrift enthält dieser Knoten „An interesting thing…“. Entsprechend enthält der letzte Textknoten „ve“, da die ersten beiden Zeichen des Endknotens angefordert wurden.

Das resultierende Dokumentfragment sieht so aus:

![Ein DocumentFragment, das den geklonten Inhalt darstellt](dom-fragment.svg)

Beachten Sie insbesondere, dass der gesamte Inhalt dieses Fragments _unterhalb_ des gemeinsamen Vorfahren seiner obersten Knoten liegt. Das übergeordnete `<section>`-Element wird nicht benötigt, um den geklonten Inhalt nachzubilden, und ist daher nicht enthalten.

## Beispiel

Betrachten Sie dieses einfache HTML-Fragment.

```html
<p><strong>This</strong> is a paragraph.</p>
```

Angenommen, Sie möchten mit einem [`Range`](/de/docs/Web/API/Range) das Wort „paragraph“ daraus extrahieren. Der dazugehörige Code sieht so aus:

```js
const paraNode = document.querySelector("p");
const paraTextNode = paraNode.childNodes[1];

const range = document.createRange();
range.setStart(paraTextNode, 6);
range.setEnd(paraTextNode, paraTextNode.length - 1);

const fragment = range.cloneContents();
document.body.appendChild(fragment);
```

Zunächst rufen wir Referenzen auf den Absatzknoten selbst und auf den _zweiten_ Kindknoten des Absatzes ab. Der erste Kindknoten ist das {{HTMLElement("strong")}}-Element. Der zweite Kindknoten ist der Textknoten „ is a paragraph.“.

Mit der Referenz auf den Textknoten erstellen wir ein neues `Range`-Objekt, indem wir [`createRange()`](/de/docs/Web/API/Document/createRange) auf dem `Document` selbst aufrufen. Wir setzen die Anfangsposition des Bereichs auf das sechste Zeichen der Zeichenfolge des Textknotens und die Endposition auf die Länge dieser Zeichenfolge minus eins. Dadurch umfasst der Bereich das Wort „paragraph“.

Zum Schluss rufen wir [`cloneContents()`](/de/docs/Web/API/Range/cloneContents) für den `Range` auf. Dadurch entsteht ein neues [`DocumentFragment`](/de/docs/Web/API/DocumentFragment)-Objekt, das den vom Bereich erfassten Teil des Dokuments enthält. Anschließend fügen wir dieses Fragment mit [`appendChild()`](/de/docs/Web/API/Node/appendChild) am Ende des über [`document.body`](/de/docs/Web/API/Document/body) abgerufenen Dokumentkörpers hinzu.

Das Ergebnis sieht so aus:

{{EmbedLiveSample("Example", 600, 80)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
