---
title: <g>
slug: Web/SVG/Reference/Element/g
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<g>`**-Element von [SVG](/de/docs/Web/SVG) ist ein Container zum Gruppieren anderer SVG-Elemente.

Transformationen, die auf das `<g>`-Element angewendet werden, wirken sich auf seine Kindelemente aus. Die meisten seiner Darstellungsattribute werden an seine Kindelemente vererbt. Außerdem können damit mehrere Elemente gruppiert werden, um später mit dem {{SVGElement("use")}}-Element auf sie zu verweisen.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### ARIA-Attribute

- [ARIA-Attribute](/de/docs/Web/SVG/Reference/Attribute#aria_attributes)

### Spezifische Attribute

- [Darstellungsattribute](/de/docs/Web/SVG/Reference/Attribute#presentation_attributes)

Die meisten [Darstellungsattribute](/de/docs/Web/SVG/Reference/Attribute#presentation_attributes), die auf das Element angewendet werden, werden an seine Kindelemente vererbt.
[Geometrieeigenschaften](/de/docs/Web/SVG/Reference/Attribute#geometry_properties) sind als Darstellungsattribute jedoch nur für die jeweils vorgesehenen Elemente gültig – sie haben keine Wirkung auf ein `<g>`-Element und werden nicht an seine Kindelemente weitergegeben.

Zu diesen nicht vererbten Attributen gehören:

- {{SVGAttr("cx")}}, {{SVGAttr("cy")}}, {{SVGAttr("r")}}: {{SVGElement("circle")}}, {{SVGElement("ellipse")}}
- {{SVGAttr("rx")}}, {{SVGAttr("ry")}}: {{SVGElement("ellipse")}}, {{SVGElement("rect")}}
- {{SVGAttr("d")}}: {{SVGElement("path")}}
- {{SVGAttr("x")}}, {{SVGAttr("y")}}, {{SVGAttr("width")}}, {{SVGAttr("height")}}: {{SVGElement("foreignObject")}}, {{SVGElement("image")}}, {{SVGElement("rect")}}, {{SVGElement("svg")}}, {{SVGElement("symbol")}}, {{SVGElement("use")}}

Attribute, die keine Darstellungsattribute sind, werden ebenfalls nicht vererbt – selbst wenn sie für `<g>` gültig sind (wie {{SVGAttr("id")}} oder {{SVGAttr("class")}}).

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGGElement`](/de/docs/Web/API/SVGGElement).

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
  <!-- Using g to inherit presentation attributes -->
  <g fill="white" stroke="green" stroke-width="5">
    <circle cx="40" cy="40" r="25" />
    <circle cx="60" cy="60" r="25" />
  </g>
</svg>
```

{{EmbedLiveSample('Example', 100, '100%')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
