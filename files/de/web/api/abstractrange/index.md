---
title: AbstractRange
slug: Web/API/AbstractRange
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("DOM")}}

Die abstrakte Schnittstelle **`AbstractRange`** ist die Basisklasse, auf der alle Bereichstypen des {{Glossary("DOM", "DOM")}} definiert sind. Ein **Bereich** ist ein Objekt, das den Anfangs- und Endpunkt eines Inhaltsabschnitts innerhalb des Dokuments angibt.

> [!NOTE]
> Da `AbstractRange` eine abstrakte Schnittstelle ist, erstellen Sie kein Objekt dieses Typs direkt. Verwenden Sie stattdessen die Schnittstellen [`Range`](/de/docs/Web/API/Range) oder [`StaticRange`](/de/docs/Web/API/StaticRange). Welche Unterschiede zwischen diesen beiden Schnittstellen bestehen und welche für Ihre Zwecke geeignet ist, erfahren Sie in der jeweiligen Dokumentation.

{{InheritanceDiagram}}

## Instanzeigenschaften

- [`collapsed`](/de/docs/Web/API/AbstractRange/collapsed) {{ReadOnlyInline}}
  - : Ein boolescher Wert, der `true` ist, wenn der Bereich _zusammengefallen_ ist. Bei einem zusammengefallenen Bereich sind Anfangs- und Endposition identisch; der Bereich umfasst somit null Zeichen.
- [`endContainer`](/de/docs/Web/API/AbstractRange/endContainer) {{ReadOnlyInline}} {{deprecated_inline}}
  - : Das [`Node`](/de/docs/Web/API/Node)-Objekt, in dem sich das durch die Eigenschaft `endOffset` angegebene Ende des Bereichs befindet.
- [`endOffset`](/de/docs/Web/API/AbstractRange/endOffset) {{ReadOnlyInline}}
  - : Ein ganzzahliger Wert, der den Versatz in Zeichen vom Anfang des Knoten­inhalts bis zum letzten Zeichen des durch das Bereichsobjekt dargestellten Bereichs angibt. Dieser Wert muss kleiner als die Länge des Knotens `endContainer` sein.
- [`startContainer`](/de/docs/Web/API/AbstractRange/startContainer) {{ReadOnlyInline}} {{deprecated_inline}}
  - : Der DOM-[`Node`](/de/docs/Web/API/Node), in dem sich der durch die Eigenschaft `startOffset` angegebene Anfang des Bereichs befindet.
- [`startOffset`](/de/docs/Web/API/AbstractRange/startOffset) {{ReadOnlyInline}}
  - : Ein ganzzahliger Wert, der den Versatz in Zeichen vom Anfang des Knoteninhalts bis zum ersten Zeichen des Inhalts angibt, auf den sich das Bereichsobjekt bezieht. Dieser Wert muss kleiner als die Länge des in `startContainer` angegebenen Knotens sein.

## Instanzmethoden

_Die Schnittstelle `AbstractRange` stellt keine Methoden bereit._

## Verwendungshinweise

### Bereichstypen

Alle Inhaltsbereiche innerhalb eines [`document`](/de/docs/Web/API/Document) werden durch Instanzen von Schnittstellen beschrieben, die auf `AbstractRange` basieren. Es gibt zwei solche Schnittstellen:

- [`Range`](/de/docs/Web/API/Range)
  - : Die Schnittstelle `Range` existiert schon lange. Erst vor Kurzem wurde sie so neu definiert, dass sie auf `AbstractRange` basiert, als weitere Formen von Bereichsdaten benötigt wurden. `Range` stellt Methoden bereit, mit denen Sie die Endpunkte eines Bereichs ändern, Bereiche vergleichen, Überschneidungen zwischen Bereichen erkennen und weitere Aufgaben ausführen können.
- [`StaticRange`](/de/docs/Web/API/StaticRange)
  - : Ein `StaticRange` ist ein einfacher Bereich, der nach seiner Erstellung nicht mehr geändert werden kann. Insbesondere ändert sich der Bereich nicht, wenn sich der Knotenbaum verändert. Das ist nützlich, wenn Sie einen Bereich festlegen müssen, der nur einmal verwendet wird: So vermeiden Sie den Leistungs- und Ressourcenaufwand der komplexeren Schnittstelle [`Range`](/de/docs/Web/API/Range).

### Inhalt von Elementen

Wenn Sie auf den Inhalt eines Elements zugreifen möchten, denken Sie daran, dass sowohl das Element selbst als auch der darin enthaltene Text jeweils Knoten sind. Um einen Endpunkt eines Bereichs innerhalb des Textes eines Elements festzulegen, suchen Sie den Textknoten innerhalb des Elements:

```js
const startElem = document.querySelector("p");
const endElem = startElem.querySelector("span");
const range = document.createRange();

range.setStart(startElem, 0);
range.setEnd(endElem, endElem.childNodes[0].length / 2);
const contents = range.cloneContents();

document.body.appendChild(contents);
```

Dieses Beispiel erstellt einen neuen Bereich namens `range` und setzt seinen Anfangspunkt auf den dritten Kindknoten des ersten Elements. Der Endpunkt wird auf die Mitte des ersten Kindknotens des Span-Elements gesetzt. Anschließend wird der Bereich verwendet, um seinen Inhalt zu kopieren.

### Bereiche und die Hierarchie des DOM

Um einen Zeichenbereich innerhalb eines Dokuments so festzulegen, dass er sich über beliebig viele Knotengrenzen erstrecken kann und möglichst widerstandsfähig gegenüber Änderungen am DOM ist, können Sie nicht einfach die Positionen des ersten und letzten Zeichens im {{Glossary("HTML", "HTML")}} angeben. Dafür gibt es mehrere gute Gründe.

Erstens betrachtet der Browser Ihre Seite nach dem Laden nicht mehr als HTML. Die geladene Seite ist ein Baum aus DOM-[`Node`](/de/docs/Web/API/Node)-Objekten. Daher müssen Sie Anfang und Ende eines Bereichs anhand von Knoten und Positionen innerhalb dieser Knoten angeben.

Zweitens benötigen Sie eine Möglichkeit, Positionen relativ zu Knoten im Baum darzustellen, statt sie als globale Positionen im gesamten Dokument anzugeben. So lassen sich Änderungen am DOM-Baum bestmöglich berücksichtigen. Wenn Sie Stellen im Dokument als Versatz innerhalb eines bestimmten Knotens definieren, bleiben diese Positionen bis zu einem gewissen Grad auch dann mit dem Inhalt verknüpft, wenn Knoten im DOM-Baum hinzugefügt, entfernt oder verschoben werden. Es gibt offensichtliche Grenzen – etwa wenn ein Knoten hinter den Endpunkt eines Bereichs verschoben oder sein Inhalt stark verändert wird –, doch dieser Ansatz ist weit besser als keiner.

Drittens lassen sich Anfangs- und Endpositionen, die relativ zu Knoten definiert sind, im Allgemeinen effizienter verarbeiten. Statt den DOM-Baum durchsuchen zu müssen, um herauszufinden, worauf sich ein globaler Versatz bezieht, kann der {{Glossary("user_agent", "User Agent")}} (Browser) direkt zum Knoten der Anfangsposition springen und von dort bis zum angegebenen Versatz im Endknoten vorgehen.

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

Nachdem das HTML geladen und die DOM-Darstellung des Dokuments erstellt wurde, sieht der entstandene DOM-Baum so aus:

![Diagramm des DOM einer einfachen Webseite](simpledom.svg)

In diesem Diagramm sind die Knoten, die HTML-Elemente darstellen, grün dargestellt. Jede Zeile darunter zeigt die nächste Ebene des DOM-Baums. Blaue Knoten sind Textknoten; sie enthalten den Text, der auf dem Bildschirm angezeigt wird. Der Inhalt jedes Elements ist im Baum unterhalb des Elements angeordnet. Dabei können weitere Verzweigungen entstehen, wenn Elemente andere Elemente und Textknoten enthalten.

Wenn Sie einen Bereich erstellen möchten, der den Inhalt des {{HTMLElement("p")}}-Elements mit dem Inhalt `"A <em>very</em> interesting thing happened on the way to the forum…"` umfasst, können Sie dies wie folgt tun:

```js
const pRange = document.createRange();
pRange.selectNodeContents(document.querySelector("#entry1 p"));
```

Da wir den gesamten Inhalt des `<p>`-Elements einschließlich seiner Nachkommen auswählen möchten, funktioniert das genau wie gewünscht.

Wenn wir stattdessen den Text „An interesting thing…“ aus der Überschrift des {{HTMLElement("section")}}-Elements (einem {{HTMLElement("Heading_Elements", "h2")}}-Element) bis einschließlich der Buchstaben „ve“ im {{HTMLElement("em")}}-Element des darunterliegenden Absatzes kopieren möchten, funktioniert der folgende Code:

```js
const range = document.createRange();
const startNode = document.querySelector("section h2").childNodes[0];
range.setStart(startNode, 11);

const endNode = document.querySelector("#entry1 p em").childNodes[0];
range.setEnd(endNode, 2);

const fragment = range.cloneContents();
```

Hier ergibt sich eine interessante Frage: Wir erfassen Inhalt aus mehreren Knoten auf unterschiedlichen Ebenen der DOM-Hierarchie und von einem dieser Knoten nur einen Teil. Wie sollte das Ergebnis aussehen?

Die DOM-Spezifikation behandelt genau diesen Fall. In diesem Beispiel rufen wir [`cloneContents()`](/de/docs/Web/API/Range/cloneContents) für den Bereich auf, um ein neues [`DocumentFragment`](/de/docs/Web/API/DocumentFragment)-Objekt zu erstellen. Es enthält einen DOM-Teilbaum, der den Inhalt des angegebenen Bereichs nachbildet. Dazu erstellt `cloneContents()` alle Knoten, die nötig sind, um die Struktur des Bereichs zu erhalten – aber keine weiteren.

In diesem Beispiel liegt der Anfang des Bereichs im Textknoten unterhalb der Überschrift des Abschnitts. Das neue `DocumentFragment` muss daher ein {{HTMLElement("Heading_Elements", "h2")}}-Element und darunter einen Textknoten enthalten.

Das Ende des Bereichs liegt unterhalb des {{HTMLElement("p")}}-Elements, weshalb auch dieses Element im neuen Fragment benötigt wird. Gleiches gilt für den Textknoten mit dem Wort „A“, da er zum Bereich gehört. Schließlich werden unterhalb des `<p>`-Elements auch ein `<em>`-Element und darunter ein Textknoten hinzugefügt.

Der Inhalt der Textknoten ergibt sich aus den Versatzwerten, die beim Aufrufen von [`setStart()`](/de/docs/Web/API/Range/setStart) und [`setEnd()`](/de/docs/Web/API/Range/setEnd) angegeben wurden. Bei einem Versatz von 11 im Text der Überschrift enthält dieser Knoten „An interesting thing…“. Der letzte Textknoten enthält entsprechend „ve“, da die ersten beiden Zeichen des Endknotens angefordert wurden.

Das resultierende Dokumentfragment sieht so aus:

![Ein DocumentFragment, das den geklonten Inhalt darstellt](dom-fragment.svg)

Beachten Sie insbesondere, dass der gesamte Inhalt dieses Fragments _unterhalb_ des gemeinsamen übergeordneten Knotens seiner obersten Knoten liegt. Das übergeordnete `<section>`-Element wird zur Nachbildung des geklonten Inhalts nicht benötigt und ist daher nicht enthalten.

## Beispiel

Betrachten Sie dieses einfache HTML-Fragment.

```html
<p><strong>This</strong> is a paragraph.</p>
```

Angenommen, Sie möchten daraus mit einem [`Range`](/de/docs/Web/API/Range) das Wort „paragraph“ extrahieren. Der dafür nötige Code sieht so aus:

```js
const paraNode = document.querySelector("p");
const paraTextNode = paraNode.childNodes[1];

const range = document.createRange();
range.setStart(paraTextNode, 6);
range.setEnd(paraTextNode, paraTextNode.length - 1);

const fragment = range.cloneContents();
document.body.appendChild(fragment);
```

Zunächst ermitteln wir Referenzen auf den Absatzknoten selbst sowie auf den _zweiten_ Kindknoten des Absatzes. Der erste Kindknoten ist das {{HTMLElement("strong")}}-Element. Der zweite ist der Textknoten „ is a paragraph.“.

Mit der Referenz auf den Textknoten erstellen wir ein neues `Range`-Objekt, indem wir [`createRange()`](/de/docs/Web/API/Document/createRange) für das `Document` selbst aufrufen. Wir setzen die Anfangsposition des Bereichs auf das sechste Zeichen der Zeichenfolge des Textknotens und die Endposition auf die Länge dieser Zeichenfolge minus eins. Dadurch umfasst der Bereich das Wort „paragraph“.

Abschließend rufen wir [`cloneContents()`](/de/docs/Web/API/Range/cloneContents) für den `Range` auf. Dadurch entsteht ein neues [`DocumentFragment`](/de/docs/Web/API/DocumentFragment)-Objekt, das den vom Bereich umfassten Teil des Dokuments enthält. Anschließend fügen wir dieses Fragment mit [`appendChild()`](/de/docs/Web/API/Node/appendChild) am Ende des über [`document.body`](/de/docs/Web/API/Document/body) abgerufenen Dokumentkörpers hinzu.

Das Ergebnis sieht so aus:

{{EmbedLiveSample("Example", 600, 80)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
