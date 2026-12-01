---
title: <circle>
slug: Web/SVG/Reference/Element/circle
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<circle>`**-Element von [SVG](/de/docs/Web/SVG) ist eine [SVG-Grundform](/de/docs/Web/SVG/Tutorials/SVG_from_scratch/Basic_shapes), mit der Kreise anhand eines Mittelpunkts und eines Radius gezeichnet werden.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### ARIA-Attribute

- [ARIA-Attribute](/de/docs/Web/SVG/Reference/Attribute#aria_attributes)

### Spezifische Attribute

- {{SVGAttr("cx")}}
  - : Die x-Koordinate des Kreismittelpunkts.
    _Wertetyp_: **[\<length>](/de/docs/Web/SVG/Guides/Content_type#length)** | **[\<percentage>](/de/docs/Web/SVG/Guides/Content_type#percentage)**; _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("cy")}}
  - : Die y-Koordinate des Kreismittelpunkts.
    _Wertetyp_: **[\<length>](/de/docs/Web/SVG/Guides/Content_type#length)** | **[\<percentage>](/de/docs/Web/SVG/Guides/Content_type#percentage)**; _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("r")}}
  - : Der Radius des Kreises. Ein Wert kleiner oder gleich null verhindert, dass der Kreis gerendert wird.
    _Wertetyp_: **[\<length>](/de/docs/Web/SVG/Guides/Content_type#length)** | **[\<percentage>](/de/docs/Web/SVG/Guides/Content_type#percentage)**; _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("pathLength")}}
  - : Die Gesamtlänge des Kreisumfangs in Benutzereinheiten.
    _Wertetyp_: [**\<number>**](/de/docs/Web/SVG/Guides/Content_type#number); _Standardwert_: _keiner_; _Animierbar_: **ja**

> [!NOTE]
> Seit SVG2 sind `cx`, `cy` und `r` _Geometrieeigenschaften_. Das bedeutet, dass diese Attribute für dieses Element auch als CSS-Eigenschaften verwendet werden können.

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGCircleElement`](/de/docs/Web/API/SVGCircleElement).

## Beispiel

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50" cy="50" r="50" />
</svg>
```

{{EmbedLiveSample('Example', 100, 100)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Weitere SVG-Grundformen: **{{ SVGElement('ellipse') }}**, {{ SVGElement('line') }}, {{ SVGElement('polygon') }}, {{ SVGElement('polyline') }}, {{ SVGElement('rect') }}
