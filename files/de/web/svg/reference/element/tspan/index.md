---
title: <tspan>
slug: Web/SVG/Reference/Element/tspan
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<tspan>`**-[SVG](/de/docs/Web/SVG)-Element definiert einen Textabschnitt innerhalb eines {{SVGElement('text')}}-Elements oder eines anderen `<tspan>`-Elements. Damit lassen sich Stil und/oder Position dieses Textabschnitts nach Bedarf anpassen.

> [!NOTE]
> Das `<tspan>`-Element bricht Text standardmäßig nicht um. Damit ein Umbruch erfolgt, muss es mit der CSS-Eigenschaft {{CSSXRef("white-space")}} formatiert werden.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### ARIA-Attribute

- [ARIA-Attribute](/de/docs/Web/SVG/Reference/Attribute#aria_attributes)

### Spezifische Attribute

- {{SVGAttr("x")}}
  - : Die x-Koordinate des Anfangspunkts der Textgrundlinie oder, wenn eine Werteliste angegeben wird, die x-Koordinate jedes einzelnen Glyphen.
    _Wertetyp_: Liste von ([**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage)); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("y")}}
  - : Die y-Koordinate des Anfangspunkts der Textgrundlinie oder, wenn eine Werteliste angegeben wird, die y-Koordinate jedes einzelnen Glyphen.
    _Wertetyp_: Liste von ([**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage)); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("dx")}}
  - : Verschiebt die Textposition horizontal relativ zu einem vorherigen Textelement oder, wenn eine Werteliste angegeben wird, die Position jedes einzelnen Glyphen.
    _Wertetyp_: Liste von ([**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage)); _Standardwert_: _keiner_; _Animierbar_: **ja**
- {{SVGAttr("dy")}}
  - : Verschiebt die Textposition vertikal relativ zu einem vorherigen Textelement oder, wenn eine Werteliste angegeben wird, die Position jedes einzelnen Glyphen.
    _Wertetyp_: Liste von ([**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage)); _Standardwert_: _keiner_; _Animierbar_: **ja**
- {{SVGAttr("rotate")}}
  - : Dreht die Ausrichtung jedes einzelnen Glyphen. Glyphen können einzeln gedreht werden.
    _Wertetyp_: [**\<list-of-number>**](/de/docs/Web/SVG/Guides/Content_type#list-of-ts); _Standardwert_: keiner; _Animierbar_: **ja**
- {{SVGAttr("lengthAdjust")}}
  - : Legt fest, wie der Text gestreckt oder gestaucht wird, damit er in die durch das Attribut `textLength` festgelegte Breite passt.
    _Wertetyp_: `spacing` | `spacingAndGlyphs`; _Standardwert_: `spacing`; _Animierbar_: **ja**
- {{SVGAttr("textLength")}}
  - : Eine Breite, auf die der Text skaliert werden soll.
    _Wertetyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: _keiner_; _Animierbar_: **ja**

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGTSpanElement`](/de/docs/Web/API/SVGTSpanElement).

## Beispiel

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 240 40" xmlns="http://www.w3.org/2000/svg">
  <style>
    text {
      font: italic 12px serif;
    }
    tspan {
      font: bold 10px sans-serif;
      fill: red;
    }
  </style>

  <text x="10" y="30" class="small">
    You are
    <tspan>not</tspan>
    a banana!
  </text>
</svg>
```

{{EmbedLiveSample('Example', 100, '100%')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{CSSXRef("white-space", "", "#multiple_lines_in_svg_text_element")}}
