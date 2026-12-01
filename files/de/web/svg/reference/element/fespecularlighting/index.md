---
title: <feSpecularLighting>
slug: Web/SVG/Reference/Element/feSpecularLighting
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das [SVG](/de/docs/Web/SVG)-Filterprimitiv **`<feSpecularLighting>`** beleuchtet eine Quellgrafik und verwendet dabei den Alphakanal als Bump-Map. Das resultierende Bild ist ein RGBA-Bild, das auf der Lichtfarbe basiert. Die Beleuchtungsberechnung folgt der spiegelnden Komponente des [Phong-Beleuchtungsmodells](https://en.wikipedia.org/wiki/Phong_reflection_model). Das resultierende Bild hängt von der Lichtfarbe, der Lichtposition und der Oberflächengeometrie der eingegebenen Bump-Map ab. Das Ergebnis der Beleuchtungsberechnung wird addiert. Das Filterprimitiv geht davon aus, dass sich der Betrachter in z-Richtung im Unendlichen befindet.

Dieses Filterprimitiv erzeugt ein Bild, das den spiegelnden Reflexionsanteil der Beleuchtungsberechnung enthält. Eine solche Map ist dafür vorgesehen, mithilfe des Terms `add` der arithmetischen {{SVGElement("feComposite")}}-Methode mit einer Textur kombiniert zu werden. Mehrere Lichtquellen lassen sich simulieren, indem mehrere dieser Licht-Maps addiert werden, bevor das Ergebnis auf das Texturbild angewendet wird.

Wie andere Filterprimitive verarbeitet es Farbkomponenten standardmäßig im {{Glossary("color_space", "Farbraum")}} `linearRGB`. Mit {{svgattr("color-interpolation-filters")}} können Sie stattdessen `sRGB` verwenden.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### Spezifische Attribute

- {{SVGAttr("in")}}
- {{SVGAttr("surfaceScale")}}
- {{SVGAttr("specularConstant")}}
- {{SVGAttr("specularExponent")}}
- {{SVGAttr("kernelUnitLength")}}
- [Attribute für Filterprimitive](/de/docs/Web/SVG/Reference/Attribute#filter_primitive_attributes_presentation_attributes): {{SVGAttr("x")}}, {{SVGAttr("y")}}, {{SVGAttr("width")}}, {{SVGAttr("height")}}, {{SVGAttr("result")}}

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGFESpecularLightingElement`](/de/docs/Web/API/SVGFESpecularLightingElement).

## Beispiel

```html
<svg
  height="200"
  width="200"
  viewBox="0 0 220 220"
  xmlns="http://www.w3.org/2000/svg">
  <filter id="filter">
    <feSpecularLighting
      result="specOut"
      specularExponent="20"
      lighting-color="#bbbbbb">
      <fePointLight x="50" y="75" z="200" />
    </feSpecularLighting>
    <feComposite
      in="SourceGraphic"
      in2="specOut"
      operator="arithmetic"
      k1="0"
      k2="1"
      k3="1"
      k4="0" />
  </filter>
  <circle cx="110" cy="110" r="100" filter="url(#filter)" />
</svg>
```

### Ergebnis

{{EmbedLiveSample("Example", 220, 220)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{SVGElement("filter")}}
- {{SVGElement("feBlend")}}
- {{SVGElement("feColorMatrix")}}
- {{SVGElement("feComponentTransfer")}}
- {{SVGElement("feComposite")}}
- {{SVGElement("feConvolveMatrix")}}
- {{SVGElement("feDiffuseLighting")}}
- {{SVGElement("feDisplacementMap")}}
- {{SVGElement("feDistantLight")}}
- {{SVGElement("feFlood")}}
- {{SVGElement("feGaussianBlur")}}
- {{SVGElement("feImage")}}
- {{SVGElement("feMerge")}}
- {{SVGElement("feMorphology")}}
- {{SVGElement("feOffset")}}
- {{SVGElement("fePointLight")}}
- {{SVGElement("feSpotLight")}}
- {{SVGElement("feTile")}}
- {{SVGElement("feTurbulence")}}
- [SVG-Tutorial: Filtereffekte](/de/docs/Web/SVG/Tutorials/SVG_from_scratch/Filter_effects)
