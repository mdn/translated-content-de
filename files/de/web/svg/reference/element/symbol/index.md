---
title: <symbol>
slug: Web/SVG/Reference/Element/symbol
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<symbol>`**-Element von [SVG](/de/docs/Web/SVG) wird verwendet, um grafische Vorlagenobjekte zu definieren, die mit einem {{SVGElement("use")}}-Element instanziiert werden können.

Die Verwendung von `<symbol>`-Elementen für Grafiken, die innerhalb desselben Dokuments mehrfach verwendet werden, verleiht dem Dokument Struktur und Semantik. Strukturreiche Dokumente können grafisch, als Sprache oder in Brailleschrift ausgegeben werden und fördern so die Barrierefreiheit.

> [!NOTE]
> Ein `<symbol>`-Element selbst ist nicht zur Darstellung vorgesehen. Dargestellt werden nur Instanzen eines `<symbol>`-Elements (d.h. Verweise auf ein `<symbol>` durch ein {{SVGElement("use")}}-Element). Das bedeutet, dass manche Browser die direkte Darstellung eines `<symbol>`-Elements verweigern könnten, selbst wenn die CSS-Eigenschaft {{cssxref('display')}} etwas anderes vorgibt.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### ARIA-Attribute

- [ARIA-Attribute](/de/docs/Web/SVG/Reference/Attribute#aria_attributes)

### Spezifische Attribute

- {{SVGAttr("height")}}
  - : Dieses Attribut bestimmt die Höhe des Symbols.
    _Wertetyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: `auto`; _Animierbar_: **ja**
- {{SVGAttr("preserveAspectRatio")}}
  - : Dieses Attribut legt fest, wie das SVG-Fragment verzerrt werden muss, wenn es in einen Container mit einem anderen {{Glossary("aspect_ratio", "Seitenverhältnis")}} eingebettet wird.
    _Wertetyp_: (`none` | `xMinYMin` | `xMidYMin` | `xMaxYMin` | `xMinYMid` | `xMidYMid` | `xMaxYMid` | `xMinYMax` | `xMidYMax` | `xMaxYMax`) (`meet` | `slice`)?; _Standardwert_: `xMidYMid meet`; _Animierbar_: **ja**
- {{SVGAttr("refX")}}
  - : Dieses Attribut bestimmt die x-Koordinate des Referenzpunkts des Symbols.
    _Wertetyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage) | `left` | `center` | `right`; _Standardwert_: Keiner; _Animierbar_: **ja**
- {{SVGAttr("refY")}}
  - : Dieses Attribut bestimmt die y-Koordinate des Referenzpunkts des Symbols.
    _Wertetyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage) | `top` | `center` | `bottom`; _Standardwert_: Keiner; _Animierbar_: **ja**
- {{SVGAttr("viewBox")}}
  - : Dieses Attribut definiert die Begrenzung des SVG-Viewports für das aktuelle Symbol.
    _Wertetyp_: **[\<list-of-numbers>](/de/docs/Web/SVG/Guides/Content_type#list-of-ts)**; _Standardwert_: keiner; _Animierbar_: **ja**
- {{SVGAttr("width")}}
  - : Dieses Attribut bestimmt die Breite des Symbols.
    _Wertetyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: `auto`; _Animierbar_: **ja**
- {{SVGAttr("x")}}
  - : Dieses Attribut bestimmt die x-Koordinate des Symbols.
    _Wertetyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("y")}}
  - : Dieses Attribut bestimmt die y-Koordinate des Symbols.
    _Wertetyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: `0`; _Animierbar_: **ja**

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGSymbolElement`](/de/docs/Web/API/SVGSymbolElement).

## Beispiel

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 80 20" xmlns="http://www.w3.org/2000/svg">
  <!-- Our symbol in its own coordinate system -->
  <symbol id="myDot" width="10" height="10" viewBox="0 0 2 2">
    <circle cx="1" cy="1" r="1" />
  </symbol>

  <!-- A grid to materialize our symbol positioning -->
  <path
    d="M0,10 h80 M10,0 v20 M25,0 v20 M40,0 v20 M55,0 v20 M70,0 v20"
    fill="none"
    stroke="pink" />

  <!-- All instances of our symbol -->
  <use href="#myDot" x="5" y="5" opacity="1.0" />
  <use href="#myDot" x="20" y="5" opacity="0.8" />
  <use href="#myDot" x="35" y="5" opacity="0.6" />
  <use href="#myDot" x="50" y="5" opacity="0.4" />
  <use href="#myDot" x="65" y="5" opacity="0.2" />
</svg>
```

{{EmbedLiveSample('Example', 150, '100%')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
