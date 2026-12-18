---
title: Range
slug: Web/API/Range
l10n:
  sourceCommit: aeb8b2d5bd7da28b36bb337d8fcf87ad6a0466e2
---

{{APIRef("DOM")}}

Die **`Range`**-Schnittstelle des [DOM](/de/docs/Web/API/Document_Object_Model) repräsentiert einen Inhaltsbereich in einem Dokument. Der Browser passt Anfang und Ende eines Bereichs an, wenn sich das DOM ändert, sodass der Bereich weiterhin dem Inhalt entspricht.

{{InheritanceDiagram}}

## Konstruktor

- [`Range()`](/de/docs/Web/API/Range/Range)
  - : Gibt ein `Range`-Objekt zurück, dessen Anfang und Ende das globale [`Document`](/de/docs/Web/API/Document) sind.

## Instanzeigenschaften

_Erbt außerdem Eigenschaften von der übergeordneten Schnittstelle [`AbstractRange`](/de/docs/Web/API/AbstractRange)._

- [`Range.commonAncestorContainer`](/de/docs/Web/API/Range/commonAncestorContainer) {{ReadOnlyInline}}
  - : Gibt den tiefsten [`Node`](/de/docs/Web/API/Node) zurück, der die Knoten `startContainer` und `endContainer` enthält.

## Instanzmethoden

_Es gibt keine geerbten Methoden._

- [`Range.collapse()`](/de/docs/Web/API/Range/collapse)
  - : Reduziert den `Range` auf einen seiner Grenzpunkte.
- [`Range.compareBoundaryPoints()`](/de/docs/Web/API/Range/compareBoundaryPoints)
  - : Vergleicht die Grenzpunkte des `Range` mit denen eines anderen `Range`.
- [`Range.compareNode()`](/de/docs/Web/API/Range/compareNode) {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : Gibt eine Konstante zurück, die angibt, ob sich der [`Node`](/de/docs/Web/API/Node) vor, nach oder innerhalb des Bereichs befindet oder ihn umschließt.
- [`Range.comparePoint()`](/de/docs/Web/API/Range/comparePoint)
  - : Gibt -1, 0 oder 1 zurück, je nachdem, ob der Punkt vor, innerhalb oder nach dem `Range` liegt.
- [`Range.cloneContents()`](/de/docs/Web/API/Range/cloneContents)
  - : Gibt ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) zurück, das Kopien der Knoten eines `Range` enthält.
- [`Range.cloneRange()`](/de/docs/Web/API/Range/cloneRange)
  - : Gibt ein `Range`-Objekt zurück, dessen Grenzpunkte mit denen des geklonten `Range` identisch sind.
- [`Range.createContextualFragment()`](/de/docs/Web/API/Range/createContextualFragment)
  - : Gibt ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) zurück, das aus einer übergebenen Codezeichenfolge erstellt wurde.
- [`Range.deleteContents()`](/de/docs/Web/API/Range/deleteContents)
  - : Entfernt den Inhalt eines `Range` aus dem [`Document`](/de/docs/Web/API/Document).
- [`Range.detach()`](/de/docs/Web/API/Range/detach) {{deprecated_inline}}
  - : Hat keine Wirkung. Wird aus Kompatibilitätsgründen beibehalten.
- [`Range.extractContents()`](/de/docs/Web/API/Range/extractContents)
  - : Verschiebt den Inhalt eines `Range` aus dem Dokumentbaum in ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment).
- [`Range.getBoundingClientRect()`](/de/docs/Web/API/Range/getBoundingClientRect)
  - : Gibt ein [`DOMRect`](/de/docs/Web/API/DOMRect)-Objekt zurück, das den gesamten Inhalt des `Range` umschließt. Es entspricht der Vereinigung aller Rechtecke, die [`range.getClientRects()`](/de/docs/Web/API/Range/getClientRects) zurückgibt.
- [`Range.getClientRects()`](/de/docs/Web/API/Range/getClientRects)
  - : Gibt eine Liste von [`DOMRect`](/de/docs/Web/API/DOMRect)-Objekten zurück, die die Ergebnisse von [`Element.getClientRects()`](/de/docs/Web/API/Element/getClientRects) für alle Elemente im `Range` zusammenfasst.
- [`Range.isPointInRange()`](/de/docs/Web/API/Range/isPointInRange)
  - : Gibt einen `boolean` zurück, der angibt, ob der übergebene Punkt im `Range` liegt.
- [`Range.insertNode()`](/de/docs/Web/API/Range/insertNode)
  - : Fügt am Anfang eines `Range` einen [`Node`](/de/docs/Web/API/Node) ein.
- [`Range.intersectsNode()`](/de/docs/Web/API/Range/intersectsNode)
  - : Gibt einen `boolean` zurück, der angibt, ob der übergebene Knoten den `Range` schneidet.
- [`Range.selectNode()`](/de/docs/Web/API/Range/selectNode)
  - : Legt den `Range` so fest, dass er den [`Node`](/de/docs/Web/API/Node) und dessen Inhalt umfasst.
- [`Range.selectNodeContents()`](/de/docs/Web/API/Range/selectNodeContents)
  - : Legt den `Range` so fest, dass er den Inhalt eines [`Node`](/de/docs/Web/API/Node) umfasst.
- [`Range.setEnd()`](/de/docs/Web/API/Range/setEnd)
  - : Legt die Endposition eines `Range` fest.
- [`Range.setStart()`](/de/docs/Web/API/Range/setStart)
  - : Legt die Startposition eines `Range` fest.
- [`Range.setEndAfter()`](/de/docs/Web/API/Range/setEndAfter)
  - : Legt die Endposition eines `Range` relativ zu einem anderen [`Node`](/de/docs/Web/API/Node) fest.
- [`Range.setEndBefore()`](/de/docs/Web/API/Range/setEndBefore)
  - : Legt die Endposition eines `Range` relativ zu einem anderen [`Node`](/de/docs/Web/API/Node) fest.
- [`Range.setStartAfter()`](/de/docs/Web/API/Range/setStartAfter)
  - : Legt die Startposition eines `Range` relativ zu einem anderen [`Node`](/de/docs/Web/API/Node) fest.
- [`Range.setStartBefore()`](/de/docs/Web/API/Range/setStartBefore)
  - : Legt die Startposition eines `Range` relativ zu einem anderen [`Node`](/de/docs/Web/API/Node) fest.
- [`Range.surroundContents()`](/de/docs/Web/API/Range/surroundContents)
  - : Verschiebt den Inhalt eines `Range` in einen neuen [`Node`](/de/docs/Web/API/Node).
- [`Range.toString()`](/de/docs/Web/API/Range/toString)
  - : Gibt den Text des `Range` zurück.

## Beschreibung

Ein Bereich kann innerhalb von Textknoten beginnen und enden. Er kann daher sowohl Teile von Textknoten als auch ganze Knoten enthalten.

Sie können einen Bereich mit dem Konstruktor [`Range()`](/de/docs/Web/API/Range/Range) oder der Methode [`Document.createRange()`](/de/docs/Web/API/Document/createRange) erstellen. Bereiche erhalten Sie auch über die Methode [`getRangeAt()`](/de/docs/Web/API/Selection/getRangeAt) des [`Selection`](/de/docs/Web/API/Selection)-Objekts oder über die Methode [`caretRangeFromPoint()`](/de/docs/Web/API/Document/caretRangeFromPoint) des [`Document`](/de/docs/Web/API/Document)-Objekts.

Die Aktualisierung von Bereichen bei Änderungen am DOM kostet Rechenleistung. Wenn Sie nur markieren müssen, wo ein Inhalt beginnt und endet (beispielsweise für eine Hervorhebung), und der Bereich nicht weiterhin dem Inhalt entsprechen muss, verwenden Sie stattdessen einen [`StaticRange`](/de/docs/Web/API/StaticRange). Ein `StaticRange` verfügt über keine der Methoden von `Range` und kann nicht an Methoden übergeben werden, die einen `Range` erwarten, etwa [`Selection.addRange()`](/de/docs/Web/API/Selection/addRange).

Bereiche können mit der [CSS Custom Highlight API](/de/docs/Web/API/CSS_Custom_Highlight_API) gestaltet werden.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`AbstractRange`](/de/docs/Web/API/AbstractRange)
- [`StaticRange`](/de/docs/Web/API/StaticRange)
- [CSS Custom Highlight API](/de/docs/Web/API/CSS_Custom_Highlight_API)
