---
title: "`:heading()` CSS-Pseudoklasse"
short-title: :heading()
slug: Web/CSS/Reference/Selectors/:heading_function
l10n:
  sourceCommit: 5ddc5e59411055f915a53fe524059a29a979d2f6
---

{{SeeCompatTable}}

Die **`:heading()`**-[CSS](/de/docs/Web/CSS)-[Pseudoklassenfunktion](/de/docs/Web/CSS/Reference/Selectors/Pseudo-classes) erfasst alle [Überschriftenelemente](/de/docs/Web/HTML/Reference/Elements/Heading_Elements), deren Ebenen mit einer durch Kommas getrennten Liste von Ganzzahlen übereinstimmen. So können Sie Elemente bestimmter Überschriftenebenen gemeinsam gestalten, statt sie einzeln auszuwählen und zu gestalten.

> [!NOTE]
> Die funktionale Pseudoklasse `:heading()` hat dieselbe [Spezifität](/de/docs/Web/CSS/Guides/Cascade/Specificity#how_is_specificity_calculated) wie ein Klassenselektor, nämlich `0-1-0`. Beispielsweise hat `section:heading()` eine Spezifität von `0-1-1`.

## Syntax

```css-nolint
:heading( <integer># ) {
  /* ... */
}
```

### Parameter

- `<integer>#`
  - : Ein oder mehrere durch Kommas getrennte {{cssxref("&lt;integer&gt;")}}-Werte, die die auszuwählenden Überschriftenebenen von `1` bis `9` angeben.

## Beschreibung

Die funktionale Pseudoklasse `:heading()` erfasst nur Überschriftenelemente von `<h1>` bis `<h6>`. Sie erfasst jede Überschrift anhand ihrer berechneten Überschriftenebene. Diese Ebene ergibt sich aus der Zahl im Elementnamen zuzüglich aller [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset)-Werte am Element selbst und an seinen Vorfahren, bis einschließlich des nächstgelegenen Elements mit dem Attribut [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset). Daher erfassen der [Typselektor](/de/docs/Web/CSS/Reference/Selectors/Type_selectors) `h1` und `:heading(1)` nicht immer dieselben Elemente. Beispielsweise erfasst `h1:heading(3)` ein `<h1>`-Element innerhalb eines Elements mit `headingoffset="2"`. Die Ebenen 7 bis 9 können nur durch Offsets entstehen, da HTML kein Überschriftenelement oberhalb von `<h6>` hat.

Elemente mit [`role="heading"`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/heading_role) werden nicht erfasst, und das Attribut [`aria-level`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-level) ändert nicht die Ebene, anhand derer `:heading()` Elemente erfasst.

## Beispiele

### Bestimmte Überschriftenebenen auswählen

In diesem Beispiel wird eine durch Kommas getrennte Werteliste verwendet, um Überschriften auf ungeradzahligen Ebenen (`<h1>` und `<h3>`) sowie auf geradzahligen Ebenen (`<h2>` und `<h4>`) auszuwählen.

```html
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
```

```css
:heading(1, 3) {
  color: tomato;
}
:heading(2, 4) {
  color: slateblue;
}
```

{{EmbedLiveSample("selecting_specific_heading_levels", "", "215")}}

### Überschriften mit verschobener Ebene erfassen

In diesem Beispiel kommt dasselbe `<h1>`-Markup zweimal vor. Das zweite `<h1>` befindet sich innerhalb eines {{htmlelement("section")}}-Elements mit `headingoffset="1"`. Daher ist seine berechnete Überschriftenebene 2, und es wird von `:heading(2)` statt von `:heading(1)` erfasst.

```html
<h1>Page title</h1>
<section headingoffset="1">
  <h1>Section title</h1>
</section>
```

```css
:heading(1) {
  color: tomato;
}
:heading(2) {
  color: slateblue;
}
```

{{EmbedLiveSample("matching_headings_whose_level_is_offset", "", "170")}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref(":heading")}}
- Globales HTML-Attribut [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset)
- Globales HTML-Attribut [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset)
