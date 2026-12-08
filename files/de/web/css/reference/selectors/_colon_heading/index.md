---
title: "`:heading` CSS-Pseudoklasse"
short-title: :heading
slug: Web/CSS/Reference/Selectors/:heading
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

Die **`:heading`**-[CSS](/de/docs/Web/CSS)-[Pseudoklasse](/de/docs/Web/CSS/Reference/Selectors/Pseudo-classes) erfasst alle [Überschriftenelemente](/de/docs/Web/HTML/Reference/Elements/Heading_Elements) in einem Dokument.

## Syntax

```css
:heading {
  /* ... */
}
```

## Beschreibung

Mit der Pseudoklasse `:heading` können Sie alle Überschriften auf einmal gestalten, statt sie einzeln auszuwählen und zu gestalten.

Diese Pseudoklasse erfasst nur Elemente, die standardmäßig semantisch als Überschriften erkannt werden (`<h1>` bis `<h6>`). Elemente mit [`role="heading"`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/heading_role) werden nicht erfasst; diese können Sie mit dem [Attributselektor](/de/docs/Web/CSS/Reference/Selectors/Attribute_selectors) `[role="heading"]` auswählen.

Die Pseudoklasse `:heading` hat dieselbe [Spezifität](/de/docs/Web/CSS/Guides/Cascade/Specificity#how_is_specificity_calculated) wie ein Klassenselektor, nämlich `0-1-0`. `:heading` hat also eine Spezifität von `0-1-0`, während `h1, h2, h3, h4, h5, h6` eine Spezifität von `0-0-1` und `section:heading` eine Spezifität von `0-1-1` hat.

## Beispiele

### Alle Überschriften gestalten

In diesem Beispiel verwenden wir die Pseudoklasse `:heading`, um Überschriften verschiedener Ebenen zu gestalten.

#### HTML

Das Dokument enthält Überschriften auf drei verschiedenen Ebenen sowie {{htmlelement("p")}}-Absatzelemente.

```html
<h1>Mastering CSS</h1>
<h2>Chapter 1: Selectors</h2>
<p>
  A CSS selector is the part of a CSS rule that describes what elements in a
  document the rule will match.
</p>
<h3>1.1 Pseudo-classes</h3>
<p>
  CSS pseudo-classes enable selecting elements based on information that lies
  outside of the document tree.
</p>
```

#### CSS

Wir stellen die Überschriftenelemente kursiv und tomatenrot dar.

```css
:heading {
  color: tomato;
  font-style: italic;
}
```

#### Ergebnis

{{EmbedLiveSample("styling_all_headings", "", "170")}}

Die Pseudoklasse `:heading` wendet {{cssxref("color")}} und {{cssxref("font-style")}} auf alle Überschriften im Dokument an, nicht jedoch auf die Absätze:

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`:heading()`](/de/docs/Web/CSS/Reference/Selectors/:heading_function)
