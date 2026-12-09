---
title: "`ruby-overhang` CSS property"
short-title: ruby-overhang
slug: Web/CSS/Reference/Properties/ruby-overhang
l10n:
  sourceCommit: b297ba85a56e97216e42a1b39068239e21408f79
---

Die [CSS](/de/docs/Web/CSS)-Eigenschaft **`ruby-overhang`** legt fest, ob eine Annotation in einem {{htmlelement("ruby")}}-Element über den umgebenden Text hinausragen darf.

{{InteractiveExample("CSS Demo: ruby-overhang")}}

```css interactive-example-choice
ruby-overhang: auto;
```

```css interactive-example-choice
ruby-overhang: spaces;
```

```css interactive-example-choice
ruby-overhang: none;
```

```html interactive-example
<section id="default-example">
  <p id="example-element">
    あの<ruby>表<rp>(</rp><rt>ひょう</rt><rp>)</rp></ruby
    ><ruby>現<rp>(</rp><rt>げん</rt><rp>)</rp></ruby>は面白い。
  </p>
</section>
```

```css interactive-example
#default-example {
  font-size: 2em;
}

rt {
  font-size: 0.8em;
}
```

## Syntax

```css
/* Keyword values */
ruby-overhang: auto;
ruby-overhang: spaces;
ruby-overhang: none;

/* Global values */
ruby-overhang: inherit;
ruby-overhang: initial;
ruby-overhang: revert;
ruby-overhang: revert-layer;
ruby-overhang: unset;
```

### Werte

Diese Eigenschaft wird mit einem der folgenden Schlüsselwortwerte angegeben:

- `auto`
  - : Der Standardwert. Wenn ein Ruby-Annotationscontainer länger ist als der zugehörige Basiscontainer, darf die Annotation benachbarten Text teilweise überlagern. Der Browser bestimmt, ob und wie weit sie hinausragt.
- `spaces`
  - : Der Ruby-Annotationstext ragt nicht über benachbarte Basiscontainer hinaus, mit Ausnahme angrenzender Leerzeichen.
- `none`
  - : Verhält sich wie `spaces`; ein älterer Alias, der aus Gründen der Abwärtskompatibilität beibehalten wird.

## Beschreibung

Die Eigenschaft `ruby-overhang` steuert, ob Textboxen von Ruby-Annotationen ({{htmlelement("rt")}}) benachbarten Text außerhalb ihrer {{htmlelement("ruby")}}-Containerboxen überlagern dürfen.

Wenn Ruby-Annotationstext aufgrund des Werts `spaces` für `ruby-overhang` nicht hinausragen darf, verhält sich das `<ruby>`-Element wie eine Inline-Box, als wäre seine {{cssxref("display")}}-Eigenschaft auf `inline` gesetzt: Nur sein eigener Inhalt wird innerhalb seiner Grenzen dargestellt, und der Inhalt benachbarter Container überschreitet die Begrenzung der Box nicht. Die einzige Ausnahme sind [Leerzeichen](https://drafts.csswg.org/css-ruby-1/#ruby-overhang:~:text=For%20this%20purpose%2C%20spaces%20are%20any%20of%20the%20following) an den Rändern benachbarter Container – diese darf der Ruby-Text weiterhin überlagern. Wenn der hinausragende Ruby-Text (`<rt>`) breiter ist als der Ruby-Inhalt, den er annotiert, wird auf beiden Seiten des `<ruby>`-Inhalts gleich viel Platz hinzugefügt, um den hinausragenden Text zu berücksichtigen.

Beim Standardwert `auto` darf der Inhalt des `<rt>`-Elements hinausragen und damit einen Teil der `<ruby>`-Containerbox überragen. Er kann dabei teilweise über oder unter umgebendem Inhalt auf Inline-Ebene dargestellt werden. Der `<rt>`-Inhalt ragt nicht hinaus, wenn er dadurch benachbarte `<rt>`-Elemente oder Elemente überlagern würde, deren `display`-Wert zu `ruby-base` oder `ruby-text` aufgelöst wird.

## Formale Definition

{{cssinfo}}

## Formale Syntax

{{csssyntax}}

## Beispiele

### Ruby-Annotation, die über den Basistext hinausragt

Dieses Beispiel zeigt die Auswirkung des Werts `spaces` für `ruby-overhang`.

#### HTML

Wir verwenden zwei Absätze mit identischem `<ruby>`-Inhalt und identischer Struktur, aber unterschiedlichen Klassennamen.

```html
<h2><code>ruby-overhang: auto</code></h2>

<p class="auto">
  あの<ruby>表<rp>(</rp><rt>ひょう</rt><rp>)</rp></ruby
  ><ruby>現<rp>(</rp><rt>げん</rt><rp>)</rp></ruby>は面白い。
</p>

<h2><code>ruby-overhang: spaces</code></h2>

<p class="spaces">
  あの<ruby>表<rp>(</rp><rt>ひょう</rt><rp>)</rp></ruby
  ><ruby>現<rp>(</rp><rt>げん</rt><rp>)</rp></ruby>は面白い。
</p>
```

#### CSS

Für den ersten Absatz setzen wir ausdrücklich den Standardwert `ruby-overhang: auto`. Für den zweiten Absatz setzen wir `ruby-overhang: spaces`, davor `ruby-overhang: none` als Fallback für Browser, die `spaces` nicht unterstützen:

```css hidden
p {
  font-size: 40px;
  display: block;
  margin: 0.5rem;
}

h2 {
  margin-left: 0.5rem;
}

rt {
  font-size: 28px;
}

h2 {
  margin-bottom: 40px;
}
```

```css
.auto {
  ruby-overhang: auto;
}
.spaces {
  ruby-overhang: none;
  ruby-overhang: spaces;
}
```

Wir versehen die {{htmlelement("rt")}}-Elemente mit einer roten `2px outline`, um die Textannotation hervorzuheben. Außerdem erhalten die {{htmlelement("p")}}- und {{htmlelement("ruby")}}-Elemente Umrisse und Hintergrundfarben. So sind ihre Grenzen und die durch die `ruby-overhang`-Werte verursachten Unterschiede beim Abstand genau zu erkennen:

```css
rt {
  outline: 2px solid red;
}

p {
  background: cornsilk;
  outline: 1px solid lightcoral;
}

ruby {
  background: aliceblue;
  outline: royalblue 1px solid;
}
```

#### Ergebnis

{{EmbedLiveSample("ruby_overhanging_base_text", "100%", "350")}}

Im zweiten Absatz, in dem `ruby-overhang` auf `spaces` gesetzt ist, überlagert der Annotationstext keine Boxen, die an den Ruby-Basistext angrenzen.

Im ersten Absatz hingegen, in dem `ruby-overhang` auf den Standardwert `auto` gesetzt ist, überlagert die rote Box um den Ruby-Text den Inhalt außerhalb des `<ruby>`-Elements.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("ruby-align")}}
- {{CSSxRef("text-transform")}}: full-size-kana
- {{HTMLElement("ruby")}}
- {{HTMLElement("rt")}}
- {{HTMLElement("rp")}}
