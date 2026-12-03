---
title: CSS-Typ `<baseline-position>`
short-title: <baseline-position>
slug: Web/CSS/Reference/Values/baseline-position
l10n:
  sourceCommit: aa92eb0b957d1e2a477faa21add93a5eb8c0ddc4
---

Der {{Glossary("enumerated", "Aufzählungswerttyp")}} **`<baseline-position>`** beschreibt eine `baseline`-Ausrichtung mit dem Modifikator `first` oder `last`.

## Zugehörige Eigenschaften

Dieser Datentyp wird in den Werten der folgenden CSS-Eigenschaften akzeptiert:

- {{cssxref("align-content")}}
- {{cssxref("align-items")}}
- {{cssxref("align-self")}}
- {{cssxref("justify-items")}}
- {{cssxref("justify-self")}}
- {{cssxref("place-content")}}
- {{cssxref("place-items")}}
- {{cssxref("place-self")}}

## Syntax

```plain
<baseline-position> = [ first | last ]? && baseline
```

## Werte

Der Datentyp `<baseline-position>` wird durch einen Schlüsselwortwert aus der folgenden Liste definiert:

- `baseline`
  - : Wird zu `first baseline` berechnet.

- `first baseline`
  - : Richtet die Ausrichtungsgrundlinie des ersten Grundliniensatzes einer Box an der entsprechenden Grundlinie ihrer Gruppe mit gemeinsamer Grundlinie aus.

- `last baseline`
  - : Richtet die Ausrichtungsgrundlinie des letzten Grundliniensatzes einer Box an der entsprechenden Grundlinie ihrer Gruppe mit gemeinsamer Grundlinie aus.

## Beschreibung

Der Aufzählungswerttyp `<baseline-position>` wird durch den Wert `baseline` mit einem optionalen Modifikator `first` oder `last` angegeben. Die Werte `first` und `last` legen fest, welche Grundlinie einer Box bevorzugt für die Ausrichtung verwendet wird. Wird der Modifikator weggelassen, gilt `first`.

Die Grundlinienausrichtung ist eine Positionsausrichtung, bei der ausrichtbare Merkmale innerhalb eines gemeinsamen Ausrichtungskontexts (etwa Zellen innerhalb einer Zeile) anhand ihrer Ausrichtungsgrundlinien aufeinander ausgerichtet werden. Bei `justify-self` und `align-self` ist das ausgerichtete Merkmal die Margin-Box des Elements. Bei `justify-content` und `align-content` hängt das Inhaltsmerkmal, das die Ausrichtung bestimmt, vom Layoutmodus ab.

Wenn die Position der Elemente innerhalb einer Gruppe mit gemeinsamer Grundlinie durch die Grundlinienausrichtung nicht vollständig festgelegt ist (sie also innerhalb ihrer jeweiligen Ausrichtungscontainer verschoben werden könnten, ohne die Grundlinienausrichtung aufzuheben), wird eine Ersatzausrichtung verwendet. Diese dient auch dazu, die Gruppe mit gemeinsamer Grundlinie innerhalb ihres {{Glossary("alignment_container", "Ausrichtungscontainers")}} auszurichten:

- Die Ersatzausrichtung für `baseline` und `first baseline` ist `safe self-start` bei der Selbstausrichtung oder `safe start` bei der Verteilung des Inhalts.
- Die Ersatzausrichtung für `last baseline` ist `safe self-end` bei der Selbstausrichtung oder `safe end` bei der Verteilung des Inhalts.

## Spezifikationen

{{Specifications}}

## Siehe auch

- Eigenschaften, die diesen Datentyp verwenden: {{cssxref("align-content")}}, {{cssxref("align-items")}}, {{cssxref("align-self")}}, {{cssxref("justify-items")}}, {{cssxref("justify-self")}}, {{cssxref("place-content")}}, {{cssxref("place-items")}} und {{cssxref("place-self")}}
- Weitere Datentypen für die Box-Ausrichtung: {{cssxref("content-distribution")}}, {{cssxref("content-position")}}, {{cssxref("overflow-position")}} und {{cssxref("self-position")}}
- Modul [CSS-Box-Ausrichtung](/de/docs/Web/CSS/Guides/Box_alignment)
- Modul [CSS-Flexbox-Layout](/de/docs/Web/CSS/Guides/Flexible_box_layout)
- Modul [CSS-Grid-Layout](/de/docs/Web/CSS/Guides/Grid_layout)
