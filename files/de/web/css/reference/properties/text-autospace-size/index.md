---
title: "`text-autospace-size` CSS property"
short-title: text-autospace-size
slug: Web/CSS/Reference/Properties/text-autospace-size
l10n:
  sourceCommit: 62d5bbb71d2ebf5522e48faf469b8fabfc1c1d0d
---

Die [CSS](/de/docs/Web/CSS)-Eigenschaft **`text-autospace-size`** legt die Größe des Abstands fest, den die Eigenschaft {{cssxref("text-autospace")}} zwischen chinesischen, japanischen und koreanischen (CJK) Zeichen und Nicht-CJK-Buchstaben und -Ziffern einfügt.

## Syntax

```css
/* <number> values */
text-autospace-size: 0.125;
text-autospace-size: 0.25;
text-autospace-size: 0;

/* Global values */
text-autospace: inherit;
text-autospace: initial;
text-autospace: revert;
text-autospace: revert-layer;
text-autospace: unset;
```

## Werte

Für diese Eigenschaft wird ein einzelner Wert angegeben:

- {{cssxref("&lt;number&gt;")}}
  - : Gibt die Größe des Abstands als Anteil der Breite eines CJK-Ideogramms an, die durch die Einheit [`ic`](/de/docs/Web/CSS/Guides/Values_and_units/Numeric_data_types#local_font-relative_lengths) repräsentiert wird. Der Anfangswert ist `0.125`. Negative Werte sind ungültig.

## Beschreibung

Die Eigenschaft `text-autospace-size` legt fest, wie groß der Abstand ist, den die Eigenschaft {{cssxref("text-autospace")}} zwischen chinesischen, japanischen und koreanischen (CJK) Zeichen und Nicht-CJK-Buchstaben und -Ziffern einfügt. Sie wirkt sich nur aus, wenn der Browser Abstände zwischen Ideogrammen und nichtideografischen Buchstaben oder Ziffern einfügt. Dies geschieht, solange `text-autospace` nicht auf `no-autospace` gesetzt ist. Der Wert beeinflusst nicht den Abstand, der um Satzzeichen herum eingefügt wird.

Der Wert ist ein nichtnegativer `<number>`, der die Größe des eingefügten Abstands im Verhältnis zur Größe eines Ideogramms angibt. Der Anfangswert `0.125` fügt beispielsweise einen Abstand von `0.125ic` – einem Achtel der Breite eines Ideogramms – zwischen dem Ideogramm und nichtideografischen Buchstaben oder Ziffern ein. Negative Werte sind ungültig; `0` fügt keinen Abstand ein.

## Formale Definition

{{CSSInfo}}

## Formale Syntax

{{csssyntax}}

## Beispiele

### Abstand vergrößern

Dieses Beispiel vergleicht die Standardgröße des Abstands mit einem größeren Wert. In beiden Absätzen ist {{cssxref("text-autospace")}} auf `normal` gesetzt, um Abstände zwischen den chinesischen und lateinischen Zeichen einzufügen. Im zweiten Absatz wird der Abstand mit `text-autospace-size` verdoppelt.

#### HTML

Wir fügen zwei Absätze mit demselben Text ein, der sowohl ideografische als auch nichtideografische Zeichen enthält.

```html
<p lang="zh">HTML超文本标记语言</p>
<p lang="zh" class="wide">HTML超文本标记语言</p>
```

#### CSS

Wir fügen grundlegende Stile für alle Absätze hinzu. Für den Absatz `wide` setzen wir `text-autospace-size` auf `0.25`, also auf das Doppelte des Standardwerts `0.125`.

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
