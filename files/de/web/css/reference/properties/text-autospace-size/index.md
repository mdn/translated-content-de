---
title: "`text-autospace-size` CSS property"
short-title: text-autospace-size
slug: Web/CSS/Reference/Properties/text-autospace-size
l10n:
  sourceCommit: 36c66c79b219d5bbca136c1a82a88ce444f15ddf
---

{{SeeCompatTable}}

Die **[CSS](/de/docs/Web/CSS)-Eigenschaft `text-autospace-size`** legt die Größe des Abstands fest, den die Eigenschaft {{cssxref("text-autospace")}} zwischen chinesischen, japanischen oder koreanischen (CJK-)Zeichen und Nicht-CJK-Buchstaben und -Ziffern einfügt.

## Syntax

```css
/* <number> values */
text-autospace-size: 0.125;
text-autospace-size: 0.25;
text-autospace-size: 0;

/* Global values */
text-autospace-size: inherit;
text-autospace-size: initial;
text-autospace-size: revert;
text-autospace-size: revert-layer;
text-autospace-size: unset;
```

## Werte

Diese Eigenschaft wird mit einem Wert angegeben:

- {{cssxref("&lt;number&gt;")}}
  - : Gibt die Größe des Abstands als Anteil an der Breite eines CJK-Ideogramms an, dargestellt durch die Einheit [`ic`](/de/docs/Web/CSS/Guides/Values_and_units/Numeric_data_types#local_font-relative_lengths). Der Anfangswert ist `0.125`. Negative Werte sind ungültig.

## Beschreibung

Die Eigenschaft `text-autospace-size` legt die Größe des Abstands fest, den die Eigenschaft {{cssxref("text-autospace")}} zwischen chinesischen, japanischen oder koreanischen (CJK-)Zeichen und Nicht-CJK-Buchstaben und -Ziffern einfügt. Sie wirkt sich nur aus, wenn der Browser Abstand zwischen Ideogrammen und nicht-ideografischen Buchstaben oder Ziffern einfügt. Das ist der Fall, solange `text-autospace` nicht auf `no-autospace` gesetzt ist. Der Wert beeinflusst nicht den Abstand, der um Satzzeichen eingefügt wird.

Der Wert ist eine nicht negative Zahl vom Typ `<number>`, die die Größe des eingefügten Abstands im Verhältnis zur Größe eines Ideogramms angibt. Der Anfangswert `0.125` fügt beispielsweise `0.125ic` ein – ein Achtel der Breite eines Ideogramms – zwischen dem Ideogramm und nicht-ideografischen Buchstaben oder Ziffern. Negative Werte sind ungültig; `0` fügt keinen Abstand ein.

## Formale Definition

{{CSSInfo}}

## Formale Syntax

{{csssyntax}}

## Beispiele

### Abstand vergrößern

Dieses Beispiel vergleicht die standardmäßige Größe des Abstands mit einer größeren. In beiden Absätzen ist {{cssxref("text-autospace")}} auf `normal` gesetzt, um zwischen den chinesischen und lateinischen Zeichen Abstand einzufügen. Im zweiten Absatz wird dieser Abstand mit `text-autospace-size` verdoppelt.

#### HTML

Wir verwenden zwei Absätze mit demselben Text, der sowohl ideografische als auch nicht-ideografische Zeichen enthält.

```html
<p lang="zh">HTML超文本标记语言</p>
<p lang="zh" class="wide">HTML超文本标记语言</p>
```

#### CSS

Wir legen grundlegende Stile für alle Absätze fest. Für den Absatz `wide` setzen wir `text-autospace-size` auf `0.25` – das Doppelte des Standardwerts `0.125`.

```css
p {
  margin: 0;
  text-autospace: normal;
  font: 2rem sans-serif;
}
.wide {
  text-autospace-size: 0.25;
}
```

```css hidden
@supports not (text-autospace-size: 0.25) {
  body::before {
    content: "Your browser does not support the text-autospace-size property.";
    font-family: sans-serif;
    background-color: wheat;
    padding: 1rem 0;
    text-align: center;
  }
}
```

#### Ergebnis

{{EmbedLiveSample("increasing_the_spacing", "100%", 120)}}

Der Abstand zwischen „HTML“ und den chinesischen Zeichen ist im zweiten Absatz doppelt so groß.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("text-autospace")}}
- {{cssxref("text-spacing-trim")}}
- Einheit [`ic`](/de/docs/Web/CSS/Guides/Values_and_units/Numeric_data_types#local_font-relative_lengths)
- Modul [CSS Text](/de/docs/Web/CSS/Guides/Text)
