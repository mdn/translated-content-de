---
title: StaticRange
slug: Web/API/StaticRange
l10n:
  sourceCommit: aeb8b2d5bd7da28b36bb337d8fcf87ad6a0466e2
---

{{APIRef("DOM")}}

Die **`StaticRange`**-Schnittstelle des [DOM](/de/docs/Web/API/Document_Object_Model) stellt einen festen Inhaltsbereich in einem Dokument dar: Sein Anfang und sein Ende bleiben unverändert, auch wenn sich das Dokument ändert.

`AbstractRange` und `StaticRange` sind in [Web-Workern](/de/docs/Web/API/Web_Workers_API) nicht verfügbar.

{{InheritanceDiagram}}

## Konstruktor

- [`StaticRange()`](/de/docs/Web/API/StaticRange/StaticRange)
  - : Erstellt ein neues `StaticRange`-Objekt anhand von Optionen, die die Standardwerte seiner Eigenschaften festlegen.

## Instanzeigenschaften

_Erbt Eigenschaften von der übergeordneten Schnittstelle [`AbstractRange`](/de/docs/Web/API/AbstractRange)._

## Beschreibung

Da sich Anfang und Ende eines statischen Bereichs nicht verschieben, kann er nach einer Änderung des DOM andere Inhalte als zuvor umfassen (etwa wenn weiter vorne im selben Textknoten Text eingefügt wird) oder nicht mehr gültig sein.

Ein statischer Bereich ist nur gültig, wenn alle folgenden Bedingungen erfüllt sind:

- Sein Anfang und sein Ende befinden sich im selben Knotenbaum.
- Keiner der Offsets ist größer als die Länge des zugehörigen Knotens. Bei Text- und Kommentarknoten entspricht die Länge der Anzahl der Zeichen ihres Textes; bei anderen Knoten, etwa Elementen, entspricht sie der Anzahl der Kindknoten.
- Sein Anfang liegt nicht hinter seinem Ende.

Der Konstruktor [`StaticRange()`](/de/docs/Web/API/StaticRange/StaticRange) prüft dies nicht. Sie können daher einen ungültigen statischen Bereich erstellen, ohne dass ein Fehler ausgegeben wird.

Wenn sich das DOM ändern kann, während Sie statische Bereiche verwenden, überwachen Sie Änderungen (beispielsweise mit einem [`MutationObserver`](/de/docs/Web/API/MutationObserver)) und ersetzen Sie die Bereiche nach jeder Änderung.

Die Verwendung statischer Bereiche anstelle von [`Range`](/de/docs/Web/API/Range)-Objekten kann Änderungen am DOM beschleunigen, da der Browser statische Bereiche bei DOM-Änderungen nicht aktualisieren muss.

Statische Bereiche werden von [`InputEvent.getTargetRanges()`](/de/docs/Web/API/InputEvent/getTargetRanges) und [`Selection.getComposedRanges()`](/de/docs/Web/API/Selection/getComposedRanges) zurückgegeben. Sie können sie auch zu [`Highlight`](/de/docs/Web/API/Highlight)-Objekten in der [CSS Custom Highlight API](/de/docs/Web/API/CSS_Custom_Highlight_API) hinzufügen. Ein `Highlight` ignoriert ungültige statische Bereiche.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Dynamisch aktualisierter Inhaltsbereich innerhalb des DOM: [`Range`](/de/docs/Web/API/Range)
- [`AbstractRange`](/de/docs/Web/API/AbstractRange), die abstrakte Schnittstelle, von der alle Bereiche abgeleitet sind
- [CSS Custom Highlight API](/de/docs/Web/API/CSS_Custom_Highlight_API)
