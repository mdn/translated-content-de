---
title: "`outline-offset` CSS property"
short-title: outline-offset
slug: Web/CSS/Reference/Properties/outline-offset
l10n:
  sourceCommit: 8e384c737e5c3e7424d364b7fd1f75f7c72b20d9
---

Die [CSS](/de/docs/Web/CSS)-Eigenschaft **`outline-offset`** legt den Abstand zwischen einer [Kontur](/de/docs/Web/CSS/Reference/Properties/outline) und dem Rand oder der Rahmenkante eines Elements fest.

{{InteractiveExample("CSS Demo: outline-offset")}}

```css interactive-example-choice
outline-offset: 4px;
```

```css interactive-example-choice
outline-offset: 0.6rem;
```

```css interactive-example-choice
outline-offset: 12px;
outline: 5px dashed blue;
```

```css interactive-example-choice
outline-offset: inset;
```

```html interactive-example
<section class="default-example" id="default-example">
  <div class="transition-all" id="example-element">
    This is a box with an outline around it.
  </div>
</section>
```

```css interactive-example
#example-element {
  border: 4px dashed crimson;
  outline: 0.75em solid rgb(65 105 225 / 50%);
  padding: 0.75em;
  width: 80%;
  height: 100px;
}
```

## Syntax

```css
/* <length> values */
outline-offset: 3px;
outline-offset: 0.2em;

/* Keyword value */
outline-offset: inset;

/* Global values */
outline-offset: inherit;
outline-offset: initial;
outline-offset: revert;
outline-offset: revert-layer;
outline-offset: unset;
```

### Werte

Diese Eigenschaft wird als einzelner Wert aus der folgenden Liste angegeben:

- {{cssxref("&lt;length&gt;")}}
  - : Gibt die Breite des Abstands zwischen dem Element und seiner Kontur an. Ein negativer Wert platziert die Kontur innerhalb des Elements. Bei einem Wert von `0` gibt es keinen Abstand zwischen der Kontur und dem Element.
- `inset`
  - : Gibt an, dass die Kontur innerhalb der Rahmenkante des Elements platziert wird, um ihre eigene Breite nach innen versetzt.

## Beschreibung

Eine Kontur ist eine Linie, die außerhalb der Rahmenkante um ein Element gezeichnet wird.

Negative Werte und das Schlüsselwort `inset` verkleinern die Kontur, sodass sie innerhalb der Rahmenbox des Elements gezeichnet wird. Unabhängig davon, wie groß der negative Versatz ist, wird die Kontur nicht so weit verkleinert, dass der Abstand zwischen ihren Außenkanten weniger als das Doppelte ihrer Breite beträgt. So kann sie immer gezeichnet werden.

Das Schlüsselwort `inset` platziert die Kontur innerhalb der Rahmenkante des Elements, um ihre eigene Breite nach innen versetzt. Damit können Sie unabhängig von der Breite der Kontur eine Kontur innerhalb der Rahmenbox des Elements zeichnen. Das gilt auch, wenn der Browser die Breite seiner standardmäßigen Fokus-Kontur bestimmt, wie es bei {{cssxref("outline-style", "outline-style: auto")}} der Fall ist. Die Verwendung von `inset` entspricht einem `outline-offset`, dessen Wert die negative Breite der Kontur ist. Beispielsweise versetzt `outline-offset: -4px` eine `4px` breite Kontur auf dieselbe Weise nach innen. Allerdings müssten Sie für jede Konturbreite eine andere Deklaration verwenden und diese bei jeder Änderung der Konturbreite aktualisieren.

Damit Websites die Breite der Standardkontur nicht zur Identifizierung von Nutzern verwenden können (eine als {{Glossary("fingerprinting", "Fingerprinting")}} bekannte Technik), wird `inset` bei der Berechnung immer als Schlüsselwort beibehalten und nicht in einen Längenwert umgewandelt.

## Barrierefreiheit

Wenn eine Kontur als Fokusindikator verwendet wird, muss das Kontrastverhältnis von 3:1 gemäß [Erfolgskriterium 1.4.11 Kontrast von Nicht-Text-Inhalten](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast) zwischen {{cssxref("outline-color")}} und der Hintergrundfarbe gemessen werden. `outline-offset` erzeugt einen transparenten Abstand zwischen dem Rand des Elements und seiner Kontur, durch den der Hintergrund des übergeordneten Elements sichtbar ist. Die versetzte Kontur wird entweder über dem gezeichnet, was sich hinter dem Element befindet, oder – bei einem negativen Versatz oder `inset` – über dem Hintergrund des Elements selbst. Dadurch kann sich die Farbe ändern, anhand derer das Kontrastverhältnis gemessen wird.

Wenn Sie eine Kontur als Fokusindikator verwenden, testen Sie sie im fokussierten Zustand innerhalb eines Containers, der überstehende Inhalte abschneidet, sowie innerhalb eines {{Glossary("scroll_container", "Scroll-Containers")}}. Ein positiver Versatz kann die Kontur aus einem solchen übergeordneten Element herausbewegen, sodass ein Teil des Indikators abgeschnitten wird. [Erfolgskriterium 2.4.11 Fokus nicht verdeckt (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum) verlangt, dass die fokussierte Komponente nicht vollständig verdeckt ist. [Erfolgskriterium 2.4.13 Fokusdarstellung](https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance) legt eine Mindestfläche für den Indikator selbst fest.

## Formale Definition

{{cssinfo}}

## Formale Syntax

{{csssyntax}}

## Beispiele

### Konturabstand in Pixeln festlegen

#### HTML

```html
<p>Gallia est omnis divisa in partes tres.</p>
```

#### CSS

```css
p {
  outline: 1px dashed red;
  outline-offset: 10px;
  background: yellow;
  border: 1px solid blue;
  margin: 15px;
}
```

#### Ergebnis

{{EmbedLiveSample('Setting_outline_offset_in_pixels')}}

### Kontur innerhalb des Elements zeichnen

Dieses Beispiel zeigt, wie Sie mit `inset` eine Kontur innerhalb eines Elements zeichnen.

#### HTML

Wir fügen zwei {{htmlelement("button")}}-Elemente ein. Der zweite Button hat eine Klasse, mit der wir `outline-offset: inset` anwenden.

```html
<button>Default offset</button> <button class="inset">Inset offset</button>
```

#### CSS

Wir geben beiden Buttons einen `8px` breiten, gestrichelten {{cssxref("border")}} und einen `4px` breiten, halbtransparenten {{cssxref("outline")}}, damit Sie sehen können, wo sie sich überlagern. Da der Standardwert von `outline-offset` `0` ist, werden die Konturen standardmäßig außerhalb der Rahmen gezeichnet. Anschließend setzen wir für den `inset`-Button `outline-offset: inset`, um seine Kontur innerhalb der Rahmenkante zu zeichnen, um die Breite der Kontur nach innen versetzt. Die übrigen Stile sind der Kürze halber ausgeblendet.

```css
button {
  border: 8px dashed crimson;
  outline: 4px solid rgb(65 105 225 / 50%);
}

.inset {
  outline-offset: inset;
}
```

```css hidden
button {
  margin: 1rem;
  padding: 1rem 1.5rem;
  background-color: wheat;
  font-size: 1.25rem;
}

@layer no-support {
  @supports not (outline-offset: inset) {
    body::before {
      content: "Your browser doesn't support the inset value for outline-offset";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
      margin-bottom: 1rem;
    }
  }
}
```

#### Ergebnis

{{EmbedLiveSample('Drawing the outline inside the element', "", 150)}}

Die Kontur wird außerhalb des Rahmens des ersten Buttons gezeichnet. Dies ist die Standardposition der Kontur. Wenn `inset` angegeben ist, wird die `4px` breite Kontur des zweiten Buttons innerhalb seiner Rahmenkante über der äußeren Hälfte seines `8px` breiten Rahmens gezeichnet.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("outline")}}
- {{cssxref("outline-width")}}
- {{cssxref("outline-style")}}
- {{cssxref("outline-color")}}
