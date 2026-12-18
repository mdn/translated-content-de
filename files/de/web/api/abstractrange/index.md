---
title: AbstractRange
slug: Web/API/AbstractRange
l10n:
  sourceCommit: aeb8b2d5bd7da28b36bb337d8fcf87ad6a0466e2
---

{{APIRef("DOM")}}

Die abstrakte Schnittstelle **`AbstractRange`** ist die Basisklasse, auf der alle Bereichstypen des {{Glossary("DOM", "DOM")}} definiert sind. Ein **Bereich** ist ein Objekt, das den Anfangs- und Endpunkt eines Inhaltsabschnitts innerhalb des Dokuments angibt.

> [!NOTE]
> Da `AbstractRange` eine abstrakte Schnittstelle ist, können Sie kein Objekt dieses Typs direkt instanziieren. Verwenden Sie stattdessen die Schnittstelle [`Range`](/de/docs/Web/API/Range) oder [`StaticRange`](/de/docs/Web/API/StaticRange). Welche Unterschiede zwischen den beiden Schnittstellen bestehen und welche für Ihre Zwecke geeignet ist, erfahren Sie in der jeweiligen Dokumentation.

{{InheritanceDiagram}}

## Instanzeigenschaften

- [`collapsed`](/de/docs/Web/API/AbstractRange/collapsed) {{ReadOnlyInline}}
  - : Ein boolescher Wert, der `true` ist, wenn der Bereich _zusammengefallen_ ist. Bei einem zusammengefallenen Bereich sind Anfangs- und Endposition identisch; der Bereich hat somit eine Länge von null Zeichen.
- [`endContainer`](/de/docs/Web/API/AbstractRange/endContainer) {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : Das [`Node`](/de/docs/Web/API/Node)-Objekt, in dem sich das durch die Eigenschaft `endOffset` angegebene Ende des Bereichs befindet.
- [`endOffset`](/de/docs/Web/API/AbstractRange/endOffset) {{ReadOnlyInline}}
  - : Ein ganzzahliger Wert, der den Zeichenabstand vom Anfang des Knoteninhalts bis zum letzten Zeichen des durch das Bereichsobjekt dargestellten Bereichs angibt. Dieser Wert muss kleiner als die Länge des Knotens `endContainer` sein.
- [`startContainer`](/de/docs/Web/API/AbstractRange/startContainer) {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : Der DOM-[`Node`](/de/docs/Web/API/Node), in dem sich der durch die Eigenschaft `startOffset` angegebene Anfang des Bereichs befindet.
- [`startOffset`](/de/docs/Web/API/AbstractRange/startOffset) {{ReadOnlyInline}}
  - : Ein ganzzahliger Wert, der den Zeichenabstand vom Anfang des Knoteninhalts bis zum ersten Zeichen des Inhalts angibt, auf den sich das Bereichsobjekt bezieht. Dieser Wert muss kleiner als die Länge des in `startContainer` angegebenen Knotens sein.

## Instanzmethoden

_Die Schnittstelle `AbstractRange` stellt keine Methoden bereit._

## Beschreibung

Alle Inhaltsbereiche innerhalb eines [`document`](/de/docs/Web/API/Document) werden durch Instanzen von Schnittstellen beschrieben, die auf `AbstractRange` basieren. Es gibt zwei solche Schnittstellen:

- [`Range`](/de/docs/Web/API/Range)
  - : Ein Bereich, den der Browser bei Änderungen am DOM aktualisiert, damit er weiterhin dem Inhalt entspricht. Sie können außerdem den Anfang und das Ende eines `Range` ändern, ihn mit anderen Bereichen vergleichen und den von ihm erfassten Inhalt kopieren, extrahieren oder löschen. Bereiche dieses Typs werden von [`Document.createRange()`](/de/docs/Web/API/Document/createRange) und [`Selection.getRangeAt()`](/de/docs/Web/API/Selection/getRangeAt) zurückgegeben.
- [`StaticRange`](/de/docs/Web/API/StaticRange)
  - : Ein fester Bereich, dessen Anfang und Ende auch dann gleich bleiben, wenn sich das DOM ändert. Statische Bereiche werden von [`InputEvent.getTargetRanges()`](/de/docs/Web/API/InputEvent/getTargetRanges) und [`Selection.getComposedRanges()`](/de/docs/Web/API/Selection/getComposedRanges) zurückgegeben.

Die Verwendung statischer Bereiche anstelle von `Range`-Objekten kann Änderungen am DOM beschleunigen, da der Browser statische Bereiche bei DOM-Änderungen nicht aktualisieren muss.

Beide Bereichstypen können [`Highlight`](/de/docs/Web/API/Highlight)-Objekten der [CSS Custom Highlight API](/de/docs/Web/API/CSS_Custom_Highlight_API) hinzugefügt werden.

### Inhalte von Elementen

Wenn Sie auf den Inhalt eines Elements zugreifen möchten, beachten Sie, dass sowohl das Element selbst als auch jeder darin enthaltene Text ein Knoten ist. Um einen Endpunkt eines Bereichs innerhalb des Textes eines Elements festzulegen, müssen Sie den Textknoten innerhalb des Elements finden:

```js
const startElem = document.querySelector("p");
const endElem = startElem.querySelector("span");
const range = document.createRange();

range.setStart(startElem, 0);
range.setEnd(endElem, endElem.childNodes[0].length / 2);
const contents = range.cloneContents();

document.body.appendChild(contents);
```

Dieses Beispiel erstellt einen neuen Bereich namens `range` und setzt dessen Anfangspunkt auf den dritten Kindknoten des ersten Elements. Der Endpunkt wird auf die Mitte des ersten Kindknotens des span-Elements gesetzt. Anschließend wird der Bereich verwendet, um seinen Inhalt zu kopieren.

### Bereiche und die DOM-Hierarchie

Um einen Zeichenbereich innerhalb eines Dokuments so zu definieren, dass er sich über beliebig viele Knotengrenzen erstrecken kann und möglichst widerstandsfähig gegenüber Änderungen am DOM ist, können Sie nicht einfach den Zeichenabstand zum ersten und letzten Zeichen im {{Glossary("HTML", "HTML")}} angeben. Dafür gibt es mehrere gute Gründe.

Erstens betrachtet der Browser Ihre Seite nach dem Laden nicht mehr als HTML. Nach dem Laden ist die Seite ein Baum aus DOM-[`Node`](/de/docs/Web/API/Node)-Objekten. Daher müssen Sie Anfang und Ende eines Bereichs anhand von Knoten und Positionen innerhalb dieser Knoten angeben.

Zweitens benötigen Sie eine Möglichkeit, Positionen relativ zu Knoten im Baum statt als globale Positionen innerhalb des gesamten Dokuments darzustellen, damit Änderungen am DOM-Baum möglichst gut unterstützt werden. Wenn Sie Punkte innerhalb des Dokuments als Abstände innerhalb eines bestimmten Knotens definieren, bleiben diese Positionen – in gewissen Grenzen – mit dem Inhalt verknüpft, selbst wenn Knoten zum DOM-Baum hinzugefügt, daraus entfernt oder darin verschoben werden. Es gibt recht offensichtliche Einschränkungen, etwa wenn ein Knoten hinter den Endpunkt eines Bereichs verschoben oder sein Inhalt stark verändert wird. Dennoch ist dieser Ansatz deutlich besser als keiner.

Drittens lassen sich Anfangs- und Endpositionen, die relativ zu Knoten definiert sind, in der Regel leichter effizient verarbeiten. Statt das DOM durchsuchen zu müssen, um die Bedeutung eines globalen Abstands zu ermitteln, kann der {{Glossary("user_agent", "User Agent")}} (Browser) direkt zum Knoten an der Anfangsposition wechseln und von dort aus bis zum angegebenen Abstand im Endknoten vorgehen.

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

Nach dem Laden des HTML und dem Aufbau der DOM-Darstellung des Dokuments sieht der resultierende DOM-Baum so aus:

![Diagramm des DOM einer einfachen Webseite](simpledom.svg)

In diesem Diagramm sind Knoten, die HTML-Elemente darstellen, grün markiert. Jede Zeile darunter zeigt die nächste Ebene des DOM-Baums. Blaue Knoten sind Textknoten und enthalten den Text, der auf dem Bildschirm angezeigt wird. Der Inhalt jedes Elements ist im Baum unterhalb des Elements angeordnet. Dabei können weitere Verzweigungen entstehen, wenn Elemente andere Elemente und Textknoten enthalten.

Wenn Sie einen Bereich erstellen möchten, der den Inhalt des {{HTMLElement("p")}}-Elements mit dem Inhalt `"A <em>very</em> interesting thing happened on the way to the forum…"` umfasst, können Sie dies folgendermaßen tun:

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

Hier stellt sich eine interessante Frage: Wir erfassen Inhalte aus mehreren Knoten auf unterschiedlichen Ebenen der DOM-Hierarchie und von einem dieser Knoten nur einen Teil. Wie soll das Ergebnis aussehen?

Glücklicherweise behandelt die DOM-Spezifikation genau diesen Fall. In diesem Beispiel rufen wir [`cloneContents()`](/de/docs/Web/API/Range/cloneContents) für den Bereich auf, um ein neues [`DocumentFragment`](/de/docs/Web/API/DocumentFragment)-Objekt zu erstellen. Dieses enthält einen DOM-Teilbaum, der den Inhalt des angegebenen Bereichs nachbildet. Dazu erstellt `cloneContents()` alle Knoten, die erforderlich sind, um die Struktur des angegebenen Bereichs zu erhalten – aber keine darüber hinaus.

In diesem Beispiel liegt der Anfang des angegebenen Bereichs innerhalb des Textknotens unter der Überschrift des Abschnitts. Das neue `DocumentFragment` muss daher ein {{HTMLElement("Heading_Elements", "h2")}}-Element und darunter einen Textknoten enthalten.

Das Ende des Bereichs liegt unter dem {{HTMLElement("p")}}-Element, sodass auch dieses im neuen Fragment benötigt wird. Ebenso wird der Textknoten mit dem Wort „A“ benötigt, da er zum Bereich gehört. Schließlich werden unter dem `<p>`-Element auch ein `<em>`-Element und darunter ein Textknoten eingefügt.

Der Inhalt der Textknoten wird anschließend anhand der Abstände innerhalb dieser Knoten bestimmt, die beim Aufruf von [`setStart()`](/de/docs/Web/API/Range/setStart) und [`setEnd()`](/de/docs/Web/API/Range/setEnd) angegeben wurden. Bei einem Abstand von 11 Zeichen innerhalb des Überschriftentextes enthält der entsprechende Knoten „An interesting thing…“. Entsprechend enthält der letzte Textknoten „ve“, da die ersten beiden Zeichen des Endknotens angefordert wurden.

Das resultierende Dokumentfragment sieht so aus:

![Ein DocumentFragment, das den geklonten Inhalt darstellt](dom-fragment.svg)

Beachten Sie insbesondere, dass der gesamte Inhalt dieses Fragments _unterhalb_ des gemeinsamen übergeordneten Knotens seiner obersten Knoten liegt. Das übergeordnete `<section>`-Element ist nicht erforderlich, um den geklonten Inhalt nachzubilden, und wird daher nicht eingefügt.

## Beispiele

### Ein Wort aus einem Absatz klonen

Betrachten Sie dieses einfache HTML-Fragment.

```html
<p><strong>This</strong> is a paragraph.</p>
```

Angenommen, Sie möchten mit einem [`Range`](/de/docs/Web/API/Range) das Wort „paragraph“ daraus extrahieren. Der dafür erforderliche Code sieht folgendermaßen aus:

```js
const paraNode = document.querySelector("p");
const paraTextNode = paraNode.childNodes[1];

const range = document.createRange();
range.setStart(paraTextNode, 6);
range.setEnd(paraTextNode, paraTextNode.length - 1);

const fragment = range.cloneContents();
document.body.appendChild(fragment);
```

Zunächst holen wir Referenzen auf den Absatzknoten selbst sowie auf den _zweiten_ Kindknoten innerhalb des Absatzes. Der erste Kindknoten ist das {{HTMLElement("strong")}}-Element. Der zweite ist der Textknoten „ is a paragraph.“.

Mit der Referenz auf den Textknoten erstellen wir ein neues `Range`-Objekt, indem wir [`createRange()`](/de/docs/Web/API/Document/createRange) für das `Document` selbst aufrufen. Wir setzen die Anfangsposition des Bereichs auf das sechste Zeichen der Zeichenfolge des Textknotens und die Endposition auf die Länge dieser Zeichenfolge minus eins. Damit umfasst der Bereich das Wort „paragraph“.

Anschließend rufen wir [`cloneContents()`](/de/docs/Web/API/Range/cloneContents) für den `Range` auf. Dadurch entsteht ein neues [`DocumentFragment`](/de/docs/Web/API/DocumentFragment)-Objekt, das den vom Bereich erfassten Teil des Dokuments enthält. Danach fügen wir dieses Fragment mit [`appendChild()`](/de/docs/Web/API/Node/appendChild) am Ende des über [`document.body`](/de/docs/Web/API/Document/body) abgerufenen Dokumentkörpers ein.

Das Ergebnis sieht so aus:

{{EmbedLiveSample("Cloning a word from a paragraph", 600, 80)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Range`](/de/docs/Web/API/Range)
- [`StaticRange`](/de/docs/Web/API/StaticRange)
- [CSS Custom Highlight API](/de/docs/Web/API/CSS_Custom_Highlight_API)
