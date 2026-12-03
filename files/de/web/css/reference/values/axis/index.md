---
title: CSS-Typ `<axis>`
short-title: <axis>
slug: Web/CSS/Reference/Values/axis
l10n:
  sourceCommit: 64a068c0ea4aa7ae56c85a213d59925c2142c178
---

Der {{Glossary("enumerated", "aufzählbare")}} Datentyp **`<axis>`** gibt die Scrollrichtung des {{Glossary("scroll_container", "Scroll-Containers")}} an, der eine [Scroll-Timeline](/de/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines) steuert.

## Zugehörige Eigenschaften und Funktionen

Dieser Datentyp wird als Wert der folgenden CSS-Eigenschaften akzeptiert:

- {{cssxref("scroll-timeline-axis")}}
- {{cssxref("scroll-timeline")}}-Kurzschreibweise
- {{cssxref("view-timeline-axis")}}
- {{cssxref("view-timeline")}}-Kurzschreibweise

Dieser Datentyp wird außerdem als Argument der folgenden [CSS-Funktionen](/de/docs/Web/CSS/Reference/Values/Functions) akzeptiert:

- {{cssxref("animation-timeline/scroll", "scroll()")}}
- {{cssxref("animation-timeline/view", "view()")}}

## Syntax

Der Datentyp `<axis>` wird durch einen Schlüsselwortwert aus der folgenden Liste definiert:

- `block`
  - : Die Blockachse des scrollenden Elements. Sie verläuft senkrecht zur Richtung, in der der Text innerhalb einer Zeile fließt. Bei horizontalen Schreibrichtungen, wie sie beispielsweise im Englischen üblich sind, entspricht sie `y`; bei vertikalen Schreibrichtungen entspricht sie `x`.
- `inline`
  - : Die Inline-Achse des scrollenden Elements. Sie verläuft parallel zur Richtung, in der der Text innerhalb einer Zeile fließt. Bei horizontalen Schreibrichtungen entspricht sie `x`; bei vertikalen Schreibrichtungen entspricht sie `y`.
- `x`
  - : Die horizontale Achse des scrollenden Elements.
- `y`
  - : Die vertikale Achse des scrollenden Elements.

## Formale Syntax

{{CSSSyntaxRaw(`<axis> = block | inline | x | y`)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("animation-timeline")}}
- Leitfaden zu [Timelines für scrollgesteuerte Animationen](/de/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines)
- Modul [Scrollgesteuerte CSS-Animationen](/de/docs/Web/CSS/Guides/Scroll-driven_animations)
- Modul [Auslöser für CSS-Animationen](/de/docs/Web/CSS/Guides/Animation_triggers)
