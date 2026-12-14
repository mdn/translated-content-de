---
title: "`text-transform` CSS property"
short-title: text-transform
slug: Web/CSS/Reference/Properties/text-transform
l10n:
  sourceCommit: 7e96a92b2cc0e21df7df4e8b76d2fcffed9f98bf
---

Die [CSS](/de/docs/Web/CSS)-Eigenschaft **`text-transform`** legt fest, wie die Groß- und Kleinschreibung des Textes eines Elements geändert wird. Mit ihr lässt sich Text vollständig in Groß- oder Kleinbuchstaben darstellen oder der erste Buchstabe jedes Wortes großschreiben. Sie kann außerdem die Lesbarkeit von Ruby-Annotationen verbessern.

{{InteractiveExample("CSS Demo: text-transform")}}

```css interactive-example-choice
text-transform: capitalize;
```

```css interactive-example-choice
text-transform: uppercase;
```

```css interactive-example-choice
text-transform: lowercase;
```

```css interactive-example-choice
text-transform: none;
```

```css interactive-example-choice
text-transform: full-width;
```

```css interactive-example-choice
text-transform: full-size-kana;
```

```css interactive-example-choice
text-transform: math-auto;
```

```html interactive-example
<section id="default-example">
  <div class="transition-all" id="example-element">
    <p>
      LONDON. Michaelmas term lately over, and the Lord Chancellor sitting in
      Lincoln's Inn Hall.
    </p>
    <p lang="el">
      Σ is a Greek letter and appears in ΟΔΥΣΣΕΥΣ. Θα πάμε στο "Θεϊκό φαΐ" ή στη
      "Νεράιδα"
    </p>
    <p lang="ja">ァィゥェ ォヵㇰヶ</p>
  </div>
</section>
```

```css interactive-example
#example-element {
  font-size: 1.2em;
}
```

Die Eigenschaft `text-transform` berücksichtigt sprachspezifische Regeln für die Groß- und Kleinschreibung, darunter die folgenden:

- In Turksprachen wie Türkisch (`tr`), Aserbaidschanisch (`az`), Krimtatarisch (`crh`), Wolgatatarisch (`tt`) und Baschkirisch (`ba`) gibt es zwei Formen des `i`, mit und ohne Punkt, sowie zwei zugehörige Paare aus Klein- und Großbuchstaben: `i`/`İ` und `ı`/`I`.
- Im Deutschen (`de`) wird aus `ß` bei der Umwandlung in Großbuchstaben `SS`.
- Im Niederländischen (`nl`) wird der Digraph `ij` zu `IJ`, auch bei `text-transform: capitalize`, das nur den ersten Buchstaben eines Wortes großschreibt.
- Im Griechischen (`el`) verlieren Vokale ihren Akzent, wenn das gesamte Wort in Großbuchstaben geschrieben wird (`ά`/`Α`). Eine Ausnahme bildet das disjunktive Eta (`ή`/`Ή`). Außerdem verlieren Diphthonge mit einem Akzent auf dem ersten Vokal diesen Akzent; stattdessen erhält der zweite Vokal ein Trema (`άι`/`ΑΪ`).
- Im Griechischen (`el`) hat das kleingeschriebene Sigma zwei Formen: `σ` und `ς`. `ς` wird nur am Ende eines Wortes verwendet. Wenn `text-transform: lowercase` auf ein großgeschriebenes Sigma (`Σ`) angewendet wird, muss der Browser anhand des Kontexts die richtige Kleinbuchstabenform wählen.
- Im Irischen (`ga`) bleiben bestimmte vorangestellte Buchstaben klein, wenn der Anfangsbuchstabe des Stammworts großgeschrieben wird. Beispielsweise wandelt `text-transform: uppercase` `ar aon tslí` in `AR AON tSLÍ` um und nicht, wie vielleicht zu erwarten wäre, in `AR AON TSLÍ` (nur Firefox). In einigen Fällen wird bei der Umwandlung in Großbuchstaben auch ein Bindestrich entfernt: Aus `an t-uisce` wird `AN tUISCE` (bei `text-transform: lowercase` wird der Bindestrich korrekt wieder eingefügt).

Die Sprache wird durch das HTML-Attribut [`lang`](/de/docs/Web/HTML/Reference/Global_attributes/lang) oder das XML-Attribut [`xml:lang`](/de/docs/Web/SVG/Reference/Attribute/xml:lang) festgelegt.

Eine Änderung der Groß- und Kleinschreibung kann die Bedeutung eines Wortes verändern. Im Englischen kann `eta` beispielsweise den siebten Buchstaben des griechischen Alphabets bezeichnen, während `ETA` für _estimated time of arrival_ (voraussichtliche Ankunftszeit) stehen kann. Ein Text kann auch mehrere Schriftsysteme kombinieren. Daher können `uppercase` und `lowercase` Zeichen mit Groß- und Kleinschreibung in einem Text verändern, der überwiegend eine Schrift ohne diese Unterscheidung verwendet. Berücksichtigen Sie die Konventionen der jeweiligen Sprache, bevor Sie eines der beiden Schlüsselwörter auf lokalisierte Inhalte anwenden.

> [!NOTE]
> Die Unterstützung sprachspezifischer Regeln unterscheidet sich je nach Browser. Prüfen Sie daher die [Tabelle zur Browser-Kompatibilität](#browser-kompatibilität).

## Syntax

```css
/* Keyword values */
text-transform: none;
text-transform: capitalize;
text-transform: uppercase;
text-transform: lowercase;
text-transform: full-width;
text-transform: full-size-kana;
text-transform: math-auto;

/* Global values */
text-transform: inherit;
text-transform: initial;
text-transform: revert;
text-transform: revert-layer;
text-transform: unset;
```

- `capitalize`
  - : Ein Schlüsselwort, das den ersten _Buchstaben_ jedes Wortes in einen Großbuchstaben umwandelt. Andere Zeichen bleiben unverändert (ihre ursprüngliche Groß- oder Kleinschreibung im Text des Elements bleibt erhalten). Als Buchstabe gilt hier ein Zeichen, das zu den allgemeinen Unicode-Kategorien für Buchstaben oder Zahlen gehört. Satzzeichen und Symbole am Anfang eines Wortes werden daher ignoriert.

    > [!WARNING]
    > In vielen Sprachen gilt es als falsch, jedes Wort eines Satzes großzuschreiben, selbst in Titeln und Namen. Wenn Sie die Sprache des Textes nicht kennen, auf den der Stil angewendet wird, sollten Sie `capitalize` nicht verwenden. Außerdem erzeugt `capitalize` keine sprachgerechte Schreibung von Titeln, da sprachspezifische Regeln – etwa das Auslassen von Artikeln im Englischen – nicht berücksichtigt werden.

    > [!NOTE]
    > Das Schlüsselwort `capitalize` war in CSS 1 und CSS 2.1 nicht genau genug spezifiziert. Dadurch unterschieden sich Browser bei der Bestimmung des ersten Buchstabens: Firefox betrachtete `-` und `_` als Buchstaben, andere Browser hingegen nicht. Sowohl WebKit als auch Gecko betrachteten buchstabenähnliche Symbole wie `ⓐ` fälschlicherweise als Buchstaben. CSS Text Level 3 legt das korrekte Verhalten genau fest und beseitigt damit diese Unklarheiten. Die Zeile zu `capitalize` in der Tabelle zur Browser-Kompatibilität zeigt, ab welcher Version die verschiedenen Engines dieses nun genau definierte Verhalten unterstützen.

- `uppercase`
  - : Ein Schlüsselwort, das alle Zeichen in Großbuchstaben umwandelt.
- `lowercase`
  - : Ein Schlüsselwort, das alle Zeichen in Kleinbuchstaben umwandelt.
- `none`
  - : Ein Schlüsselwort, das Änderungen an der Groß- und Kleinschreibung aller Zeichen verhindert.
- `full-width`
  - : Ein Schlüsselwort, das Zeichen – hauptsächlich Ideogramme und Zeichen lateinischer Schriften – in einem quadratischen Zeichenfeld darstellt, sodass sie sich an die in ostasiatischen Schriften wie Chinesisch oder Japanisch übliche Ausrichtung anpassen.
- `full-size-kana`
  - : Dieses Schlüsselwort wird üblicherweise für den Text von {{htmlelement("ruby")}}-Annotationen verwendet. Es wandelt alle kleinen Kana-Zeichen in die entsprechenden Kana-Zeichen normaler Größe um, um die Lesbarkeit bei den für Ruby typischen kleinen Schriftgrößen zu verbessern.
- `math-auto`
  - : Dient dazu, Text bei Bedarf automatisch in mathematischer Kursivschrift darzustellen. Es wandelt lateinische und griechische Buchstaben sowie einige andere mathematische Symbole in [kursive mathematische Symbole](https://www.unicode.org/charts/PDF/U1D400.pdf) um, allerdings nur, wenn es auf einen Textknoten angewendet wird, der genau ein Zeichen enthält. Beispielsweise wird aus „x“ „𝑥“ (U+1D465), während „exp“ unverändert bleibt.
    Es wird hauptsächlich verwendet, um das Verhalten von {{mathmlelement("mi")}}-Elementen in MathML festzulegen. Im Allgemeinen sollten Sie MathML-Markup verwenden, das die passende Darstellung automatisch anwendet.

## Barrierefreiheit

Längere Textabschnitte, die mit dem Wert `uppercase` für `text-transform` dargestellt werden, können für Menschen mit kognitiven Beeinträchtigungen wie Legasthenie schwer lesbar sein.

- [MDN: WCAG verstehen – Erläuterungen zu Richtlinie 1.4](/de/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable#guideline_1.4_make_it_easier_for_users_to_see_and_hear_content_including_separating_foreground_from_background)
- [W3C: WCAG 2.2 verstehen](https://w3c.github.io/wcag/guidelines/22/#visual-presentation)

## Formale Definition

{{CSSInfo}}

## Formale Syntax

{{csssyntax}}

## Beispiele

### Beispiel mit „none“

```html
<p>
  Initial String
  <strong>Lorem ipsum dolor sit amet, consectetur adipisicing elit…</strong>
</p>
<p>
  text-transform: none
  <strong
    ><span
      >Lorem ipsum dolor sit amet, consectetur adipisicing elit…</span
    ></strong
  >
</p>
```

```css
span {
  text-transform: none;
}
strong {
  float: right;
}
```

Dieses Beispiel zeigt Text ohne Änderung der Groß- und Kleinschreibung.

{{ EmbedLiveSample('Example using "none"', '100%', '100px') }}

### Beispiel mit „capitalize“ (allgemein)

```html
<p>
  Initial String
  <strong>Lorem ipsum dolor sit amet, consectetur adipisicing elit…</strong>
</p>
<p>
  text-transform: capitalize
  <strong
    ><span
      >Lorem ipsum dolor sit amet, consectetur adipisicing elit…</span
    ></strong
  >
</p>
```

```css
span {
  text-transform: capitalize;
}
strong {
  float: right;
}
```

Dieses Beispiel zeigt, wie die Anfangsbuchstaben von Wörtern großgeschrieben werden.

{{ EmbedLiveSample('Example using "capitalize" (general)', '100%', '100px') }}

### Beispiel mit „capitalize“ (Satzzeichen)

```html
<p>
  Initial String
  <strong
    >(this) "is" [a] –short– -test- «for» *the* _css_ ¿capitalize?
    ?¡transform!</strong
  >
</p>
<p>
  text-transform: capitalize
  <strong
    ><span
      >(this) "is" [a] –short– -test- «for» *the* _css_ ¿capitalize?
      ?¡transform!</span
    ></strong
  >
</p>
```

```css
span {
  text-transform: capitalize;
}
strong {
  float: right;
}
```

Dieses Beispiel zeigt, dass Satzzeichen am Anfang eines Wortes ignoriert werden. Das Schlüsselwort wirkt auf den ersten Buchstaben, also das erste Unicode-Zeichen, das zu einer der allgemeinen Kategorien für Buchstaben oder Zahlen gehört.

{{ EmbedLiveSample('Example using "capitalize" (punctuation)', '100%', '100px') }}

### Beispiel mit „capitalize“ (Symbole)

```html
<p>
  Initial String
  <strong>ⓐⓑⓒ (ⓓⓔⓕ) —ⓖⓗⓘ— ⓙkl</strong>
</p>
<p>
  text-transform: capitalize
  <strong><span>ⓐⓑⓒ (ⓓⓔⓕ) —ⓖⓗⓘ— ⓙkl</span></strong>
</p>
```

```css
span {
  text-transform: capitalize;
}
strong {
  float: right;
}
```

Dieses Beispiel zeigt, dass Symbole am Anfang eines Wortes ignoriert werden. Das Schlüsselwort wirkt auf den ersten Buchstaben, also das erste Unicode-Zeichen, das zu einer der allgemeinen Kategorien für Buchstaben oder Zahlen gehört.

{{ EmbedLiveSample('Example using "capitalize" (symbols)', '100%', '100px') }}

### Beispiel mit „capitalize“ (niederländischer Digraph ij)

```html
<p>
  Initial String
  <strong lang="nl">The Dutch word: "ijsland" starts with a digraph.</strong>
</p>
<p>
  text-transform: capitalize
  <strong
    ><span lang="nl"
      >The Dutch word: "ijsland" starts with a digraph.</span
    ></strong
  >
</p>
```

```css
span {
  text-transform: capitalize;
}
strong {
  float: right;
}
```

Dieses Beispiel zeigt, dass der niederländische Digraph _ij_ wie ein einzelner Buchstabe behandelt werden muss.

{{ EmbedLiveSample('Example using "capitalize" (Dutch ij digraph)', '100%', '100px') }}

### Beispiel mit „uppercase“ (allgemein)

```html
<p>
  Initial String
  <strong>Lorem ipsum dolor sit amet, consectetur adipisicing elit…</strong>
</p>
<p>
  text-transform: uppercase
  <strong
    ><span
      >Lorem ipsum dolor sit amet, consectetur adipisicing elit…</span
    ></strong
  >
</p>
```

```css
span {
  text-transform: uppercase;
}
strong {
  float: right;
}
```

Dieses Beispiel zeigt die Umwandlung von Text in Großbuchstaben.

{{ EmbedLiveSample('Example using "uppercase" (general)', '100%', '100px') }}

### Beispiel mit „uppercase“ (griechische Vokale)

```html
<p>
  Initial String
  <strong>Θα πάμε στο "Θεϊκό φαΐ" ή στη "Νεράιδα"</strong>
</p>
<p>
  text-transform: uppercase
  <strong
    ><span lang="el">Θα πάμε στο "Θεϊκό φαΐ" ή στη "Νεράιδα"</span></strong
  >
</p>
```

```css
span {
  text-transform: uppercase;
}
strong {
  float: right;
}
```

Dieses Beispiel zeigt, dass griechische Vokale mit Ausnahme des disjunktiven _Eta_ ihren Akzent verlieren und dass der Akzent auf dem ersten Vokal eines Vokalpaars zu einem Trema auf dem zweiten Vokal wird.

{{ EmbedLiveSample('Example using "uppercase" (Greek vowels)', '100%', '100px') }}

### Beispiel mit „lowercase“ (allgemein)

```html
<p>
  Initial String
  <strong>Lorem ipsum dolor sit amet, consectetur adipisicing elit…</strong>
</p>
<p>
  text-transform: lowercase
  <strong
    ><span
      >Lorem ipsum dolor sit amet, consectetur adipisicing elit…</span
    ></strong
  >
</p>
```

```css
span {
  text-transform: lowercase;
}
strong {
  float: right;
}
```

Dieses Beispiel zeigt die Umwandlung von Text in Kleinbuchstaben.

{{ EmbedLiveSample('Example using "lowercase" (general)', '100%', '100px') }}

### Beispiel mit „lowercase“ (griechisches Σ)

```html
<p>
  Initial String
  <strong>Σ IS A greek LETTER that appears SEVERAL TIMES IN ΟΔΥΣΣΕΥΣ.</strong>
</p>
<p>
  text-transform: lowercase
  <strong
    ><span
      >Σ IS A greek LETTER that appears SEVERAL TIMES IN ΟΔΥΣΣΕΥΣ.</span
    ></strong
  >
</p>
```

```css
span {
  text-transform: lowercase;
}
strong {
  float: right;
}
```

Dieses Beispiel zeigt, wie das griechische Sigma (`Σ`) je nach Kontext in das reguläre kleingeschriebene Sigma (`σ`) oder die Form am Wortende (`ς`) umgewandelt wird.

{{ EmbedLiveSample('Example using "lowercase" (Greek Σ)', '100%', '100px') }}

### Beispiel mit „lowercase“ (Litauisch)

```html
<p>
  Initial String
  <strong>Ĩ is a Lithuanian LETTER as is J́</strong>
</p>
<p>
  text-transform: lowercase
  <strong><span lang="lt">Ĩ is a Lithuanian LETTER as is J́</span></strong>
</p>
```

```css
span {
  text-transform: lowercase;
}
strong {
  float: right;
}
```

Dieses Beispiel zeigt, dass die litauischen Buchstaben `Ĩ` und `J́` bei der Umwandlung in Kleinbuchstaben ihren Punkt behalten.

{{ EmbedLiveSample('Example using "lowercase" (Lithuanian)', '100%', '100px') }}

### Beispiel mit „full-width“ (allgemein)

```html
<p>
  Initial String
  <strong
    >0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ!"#$%&()*+,-./:;&lt;=&gt;?@{|}~</strong
  >
</p>
<p>
  text-transform: full-width
  <strong
    ><span
      >0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ!"#$%&()*+,-./:;&lt;=&gt;?@{|}~</span
    ></strong
  >
</p>
```

```css
span {
  text-transform: full-width;
}
strong {
  width: 100%;
  float: right;
}
```

Einige Zeichen gibt es in zwei Formen mit unterschiedlichen Unicode-Codepunkten: mit normaler Breite und in voller Breite. Die Form in voller Breite ermöglicht eine harmonische Darstellung zusammen mit asiatischen Ideogrammen.

{{ EmbedLiveSample('Example using "full-width" (general)', '100%', '175px') }}

### Beispiel mit „full-width“ (japanisches Katakana in halber Breite)

```html
<p>
  Initial String
  <strong>ｳｪﾌﾞﾌﾟﾛｸﾞﾗﾐﾝｸﾞの勉強</strong>
</p>
<p>
  text-transform: full-width
  <strong><span>ｳｪﾌﾞﾌﾟﾛｸﾞﾗﾐﾝｸﾞの勉強</span></strong>
</p>
```

```css
span {
  text-transform: full-width;
}
strong {
  width: 100%;
  float: right;
}
```

Japanisches Katakana in halber Breite wurde verwendet, um Katakana in 8-Bit-Zeichencodierungen darzustellen. Anders als bei regulären Katakana-Zeichen in voller Breite wird ein Zeichen mit Dakuten (Stimmhaftigkeitszeichen) durch zwei Codepunkte dargestellt: das Grundzeichen und das Dakuten. `full-width` kombiniert diese bei der Umwandlung in Zeichen voller Breite zu einem einzigen Codepunkt.

{{ EmbedLiveSample('Example using "full-width" (Japanese half-width katakana)', '100%', '175px') }}

### Beispiel mit „full-size-kana“

```html
<p>ァィゥェ ォヵㇰヶ ㇱㇲッㇳ ㇴㇵㇶㇷ ㇸㇹㇺャ ュョㇻㇼ ㇽㇾㇿヮ</p>
<p>ァィゥェ ォヵㇰヶ ㇱㇲッㇳ ㇴㇵㇶㇷ ㇸㇹㇺャ ュョㇻㇼ ㇽㇾㇿヮ</p>
```

```css
p:nth-of-type(2) {
  text-transform: full-size-kana;
}
```

{{ EmbedLiveSample('Example using "full-size-kana"', '100%', '175px') }}

### Beispiel mit „math-auto“

In diesem Beispiel erstellen wir eine mathematische Formel ausschließlich mit HTML-Markup:

```html
<div>
  (<span class="math-id">sin</span>&#8198;<span class="math-id">x</span>)<sup
    >2</sup
  >
  + (<span class="math-id">cos</span>&#8198;<span class="math-id">x</span>)<sup
    >2</sup
  >
  = 1
</div>
```

Wir weisen jedem `.math-id`-Element `text-transform: math-auto` zu. Beachten Sie jedoch, dass nur die `x`-Zeichen kursiv werden, während `sin` und `cos` unverändert bleiben.

```css
.math-id {
  text-transform: math-auto;
}
```

{{ EmbedLiveSample('Example using "math-auto"', '', '100px') }}

Für mathematische Formeln empfiehlt sich jedoch [MathML](/de/docs/Web/MathML), da es eine robustere und barrierefreiere Darstellung mathematischer Inhalte ermöglicht. Hier ist dieselbe Formel mit MathML:

```xml
<math xmlns="http://www.w3.org/1998/Math/MathML" display="block">
  <semantics>
    <mrow>
      <mo stretchy="false">(</mo>
      <mo lspace="0em" rspace="0em">sin</mo>
      <mspace width="0.16666666666666666em"></mspace>
      <mi>x</mi>
      <msup>
        <mo stretchy="false">)</mo>
        <mn>2</mn>
      </msup>
      <mo>+</mo>
      <mo stretchy="false">(</mo>
      <mo lspace="0em" rspace="0em">cos</mo>
      <mspace width="0.16666666666666666em"></mspace>
      <mi>x</mi>
      <msup>
        <mo stretchy="false">)</mo>
        <mn>2</mn>
      </msup>
      <mo>=</mo>
      <mn>1</mn>
    </mrow>
    <annotation encoding="TeX">(\sin\,x)^2+(\cos\,x)^2=1</annotation>
  </semantics>
</math>
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("font-variant")}}
