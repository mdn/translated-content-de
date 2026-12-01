---
title: <text>
slug: Web/SVG/Reference/Element/text
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<text>`**-Element von [SVG](/de/docs/Web/SVG) zeichnet ein Grafikelement, das aus Text besteht. Wie auf jedes andere SVG-Grafikelement können auch auf `<text>` ein Verlauf, ein Muster, ein Beschneidungspfad, eine Maske oder ein Filter angewendet werden.

Text in einer SVG-Grafik, der sich nicht innerhalb eines `<text>`-Elements befindet, wird nicht gerendert. Das ist etwas anderes, als wenn er standardmäßig ausgeblendet wäre: Das Festlegen der Eigenschaft {{SVGAttr('display')}} macht den Text nicht sichtbar.

> [!NOTE]
> Das `<text>`-Element führt standardmäßig keinen Zeilenumbruch durch. Damit der Text umgebrochen wird, muss das Element mit der CSS-Eigenschaft {{CSSXRef("white-space")}} formatiert werden.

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
  - : Die x-Koordinate des Anfangspunkts der Textgrundlinie oder die x-Koordinate jedes einzelnen Glyphen, wenn eine Werteliste angegeben wird.
    _Wertetyp_: Liste von ([**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage)); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("y")}}
  - : Die y-Koordinate des Anfangspunkts der Textgrundlinie oder die y-Koordinate jedes einzelnen Glyphen, wenn eine Werteliste angegeben wird.
    _Wertetyp_: Liste von ([**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage)); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("dx")}}
  - : Verschiebt die Textposition gegenüber einem vorherigen Textelement horizontal oder die Position jedes einzelnen Glyphen, wenn eine Werteliste angegeben wird.
    _Wertetyp_: Liste von ([**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage)); _Standardwert_: _keiner_; _Animierbar_: **ja**
- {{SVGAttr("dy")}}
  - : Verschiebt die Textposition gegenüber einem vorherigen Textelement vertikal oder die Position jedes einzelnen Glyphen, wenn eine Werteliste angegeben wird.
    _Wertetyp_: Liste von ([**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage)); _Standardwert_: _keiner_; _Animierbar_: **ja**
- {{SVGAttr("rotate")}}
  - : Dreht die Ausrichtung jedes einzelnen Glyphen. Glyphen können einzeln gedreht werden.
    _Wertetyp_: [**\<list-of-number>**](/de/docs/Web/SVG/Guides/Content_type#list-of-ts); _Standardwert_: keiner; _Animierbar_: **ja**
- {{SVGAttr("lengthAdjust")}}
  - : Legt fest, wie der Text gestreckt oder gestaucht wird, damit er in die durch das Attribut `textLength` definierte Breite passt.
    _Wertetyp_: `spacing` | `spacingAndGlyphs`; _Standardwert_: `spacing`; _Animierbar_: **ja**
- {{SVGAttr("textLength")}}
  - : Eine Breite, an die der Text durch Skalierung angepasst werden soll.
    _Wertetyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: _keiner_; _Animierbar_: **ja**

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGTextElement`](/de/docs/Web/API/SVGTextElement).

## Beispiel

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 240 80" xmlns="http://www.w3.org/2000/svg">
  <style>
    .small {
      font: italic 13px sans-serif;
    }
    .heavy {
      font: bold 30px sans-serif;
    }

    /* Note that the color of the text is set with the    *
     * fill property, the color property is for HTML only */
    .Rrrrr {
      font: italic 40px serif;
      fill: red;
    }
  </style>

  <text x="20" y="35" class="small">My</text>
  <text x="40" y="35" class="heavy">cat</text>
  <text x="55" y="55" class="small">is</text>
  <text x="65" y="55" class="Rrrrr">Grumpy!</text>
</svg>
```

{{EmbedLiveSample('Example', 100, '100%')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{CSSXRef("white-space", "", "#multiple_lines_in_svg_text_element")}}
- {{SVGElement("tspan")}}
