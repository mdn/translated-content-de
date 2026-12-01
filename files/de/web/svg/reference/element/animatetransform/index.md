---
title: <animateTransform>
slug: Web/SVG/Reference/Element/animateTransform
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<animateTransform>`**-Element von [SVG](/de/docs/Web/SVG) animiert ein Transformationsattribut seines Zielelements. Dadurch können Animationen Verschiebung, Skalierung, Drehung und/oder Scherung steuern.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### Spezifische Attribute

- {{ SVGAttr("by") }}
- {{ SVGAttr("from") }}
- {{ SVGAttr("to") }}
- {{ SVGAttr("type") }}

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGAnimateTransformElement`](/de/docs/Web/API/SVGAnimateTransformElement).

## Beispiel

```html
<svg
  width="120"
  height="120"
  viewBox="0 0 120 120"
  xmlns="http://www.w3.org/2000/svg">
  <polygon points="60,30 90,90 30,90">
    <animateTransform
      attributeName="transform"
      attributeType="XML"
      type="rotate"
      from="0 60 70"
      to="360 60 70"
      dur="10s"
      repeatCount="indefinite" />
  </polygon>
</svg>
```

{{ EmbedLiveSample('Example','120','120') }}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
