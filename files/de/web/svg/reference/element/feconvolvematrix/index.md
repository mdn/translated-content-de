---
title: <feConvolveMatrix>
slug: Web/SVG/Reference/Element/feConvolveMatrix
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<feConvolveMatrix>`**-[SVG](/de/docs/Web/SVG)-Filterprimitiv wendet einen Matrixfaltungseffekt an. Bei einer Faltung werden Pixel des Eingabebilds mit benachbarten Pixeln kombiniert, um ein Ergebnisbild zu erzeugen. Mit Faltungen lassen sich zahlreiche Bildverarbeitungsoperationen durchführen, darunter Weichzeichnen, Kantenerkennung, Schärfen sowie Relief- und Abschrägungseffekte.

Eine Matrixfaltung basiert auf einer n-mal-m-Matrix (dem Faltungskern), die beschreibt, wie ein Pixelwert im Eingabebild mit den Werten benachbarter Pixel kombiniert wird, um einen resultierenden Pixelwert zu erzeugen. Jeder Ergebnispixel wird bestimmt, indem die Kernelmatrix auf den entsprechenden Quellpixel und seine Nachbarpixel angewendet wird. Die grundlegende Faltungsformel, die auf jeden Farbwert eines Pixels angewendet wird, lautet:

<!-- prettier-ignore-start -->
<math display="block">
  <semantics><mrow><mrow><msub><mi>color</mi><mrow><mi>X</mi><mi>,</mi><mi>Y</mi></mrow></msub><mo stretchy="false">=</mo><mrow><mfrac><mrow><mrow><mrow><munderover><mo stretchy="false">∑</mo><mrow><mrow><mi>i</mi><mo stretchy="false">=</mo><mn>0</mn></mrow></mrow><mrow><mrow><mi>orderY</mi><mo stretchy="false">−</mo><mn>1</mn></mrow></mrow></munderover><mrow><munderover><mo stretchy="false">∑</mo><mrow><mrow><mi>j</mi><mo stretchy="false">=</mo><mn>0</mn></mrow></mrow><mrow><mrow><mi>orderX</mi><mo stretchy="false">−</mo><mn>1</mn></mrow></mrow></munderover><msub><mi>source</mi><mrow><mrow><mrow><mi>x</mi><mo stretchy="false">−</mo><mi>targetX</mi></mrow><mo stretchy="false">+</mo><mi>j</mi></mrow><mi>,</mi><mrow><mrow><mi>y</mi><mo stretchy="false">−</mo><mi mathvariant="italic">targetY</mi></mrow><mo stretchy="false">+</mo><mi>i</mi></mrow></mrow></msub></mrow></mrow><mo stretchy="false">⋅</mo><msub><mi>kernelMatrix</mi><mrow><mrow><mrow><mi>orderX</mi><mo stretchy="false">−</mo><mi>j</mi></mrow><mo stretchy="false">−</mo><mn>1,</mn></mrow><mrow><mrow><mi>orderY</mi><mo stretchy="false">−</mo><mi>i</mi></mrow><mo stretchy="false">−</mo><mn>1</mn></mrow></mrow></msub></mrow></mrow><mrow><mi>divisor</mi></mrow></mfrac><mo stretchy="false">+</mo><mrow><mi>bias</mi><mo stretchy="false">⋅</mo><msub><mi>alpha</mi><mrow><mi>x</mi><mi>,</mi><mi>y</mi></mrow></msub></mrow></mrow></mrow></mrow><annotation encoding="TeX">\left(color\right)_{X , Y} = \frac{\sum_{i = 0}^{orderY - 1} \sum_{j = 0}^{orderX - 1} \left(source\right)_{x - targetX + j , y - \mathit{targetY} + i} \cdot \left(kernelMatrix\right)_{orderX - j - 1, orderY - i - 1}}{divisor} + bias \cdot \left(alpha\right)_{x , y}</annotation></semantics>
</math>
<!-- prettier-ignore-end -->

Dabei stehen „orderX“ und „orderY“ für die X- und Y-Werte des Attributs [`order`](/de/docs/Web/SVG/Reference/Attribute/order). Die übrigen Variablen beziehen sich auf die Attribute [`targetX`](/de/docs/Web/SVG/Reference/Attribute/targetX), [`targetY`](/de/docs/Web/SVG/Reference/Attribute/targetY), [`kernelMatrix`](/de/docs/Web/SVG/Reference/Attribute/kernelMatrix), [`divisor`](/de/docs/Web/SVG/Reference/Attribute/divisor) und [`bias`](/de/docs/Web/SVG/Reference/Attribute/bias).

Beachten Sie, dass die Werte der Kernelmatrix in der obigen Formel so angewendet werden, dass die Kernelmatrix gegenüber dem Quell- und dem Zielbild um 180 Grad gedreht ist. Dies entspricht der Faltungstheorie, wie sie in vielen Lehrbüchern zur Computergrafik beschrieben wird.

Nehmen wir zur Veranschaulichung ein Eingabebild mit 5 mal 5 Pixeln an, dessen Farbwerte für einen der Farbkanäle wie folgt aussehen:

```plain
0    20  40 235 235
100 120 140 235 235
200 220 240 235 235
225 225 255 255 255
225 225 255 255 255
```

Außerdem definieren Sie einen 3-mal-3-Faltungskern wie folgt:

```plain
1 2 3
4 5 6
7 8 9
```

Betrachten wir den Farbwert in der zweiten Zeile und der zweiten Spalte des Bilds (der Wert des Quellpixels beträgt 120). Wenn wir vom einfachsten Fall ausgehen, bei dem das Pixelraster des Eingabebilds genau mit dem Pixelraster des Kernels übereinstimmt, und für die Attribute [`divisor`](/de/docs/Web/SVG/Reference/Attribute/divisor), [`targetX`](/de/docs/Web/SVG/Reference/Attribute/targetX) und [`targetY`](/de/docs/Web/SVG/Reference/Attribute/targetY) die Standardwerte annehmen, ergibt sich folgender Farbwert:

```plain
(9*0   + 8*20  + 7*40 +
 6*100 + 5*120 + 4*140 +
 3*200 + 2*220 + 1*240) / (9+8+7+6+5+4+3+2+1)
```

Wie andere Filterprimitive verarbeitet es Farbkomponenten standardmäßig im {{Glossary("color_space", "Farbraum")}} `linearRGB`. Mit {{svgattr("color-interpolation-filters")}} können Sie stattdessen `sRGB` verwenden.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### Spezifische Attribute

- {{SVGAttr("in")}}
- {{SVGAttr("order")}}
- {{SVGAttr("kernelMatrix")}}
- {{SVGAttr("divisor")}}
- {{SVGAttr("bias")}}
- {{SVGAttr("targetX")}}
- {{SVGAttr("targetY")}}
- {{SVGAttr("edgeMode")}}
- {{SVGAttr("kernelUnitLength")}}
- {{SVGAttr("preserveAlpha")}}
- [Attribute für Filterprimitive](/de/docs/Web/SVG/Reference/Attribute#filter_primitive_attributes_presentation_attributes): {{SVGAttr("x")}}, {{SVGAttr("y")}}, {{SVGAttr("width")}}, {{SVGAttr("height")}}, {{SVGAttr("result")}}

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGFEConvolveMatrixElement`](/de/docs/Web/API/SVGFEConvolveMatrixElement).

## Beispiel

### SVG

```html
<svg
  width="200"
  height="200"
  viewBox="0 0 200 200"
  xmlns="http://www.w3.org/2000/svg"
  xmlns:xlink="http://www.w3.org/1999/xlink">
  <defs>
    <filter id="emboss">
      <feConvolveMatrix
        kernelMatrix="3 0 0
                      0 0 0
                      0 0 -3" />
    </filter>
  </defs>

  <image
    href="mdn.svg"
    x="0"
    y="0"
    height="200"
    width="200"
    filter="url(#emboss)" />
</svg>
```

### Ergebnis

{{EmbedLiveSample("Example", 200, 210)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Attribute für SVG-Filterprimitive](/de/docs/Web/SVG/Reference/Attribute#filter_primitive_attributes_presentation_attributes)
- {{SVGElement("filter")}}
- {{SVGElement("animate")}}
- {{SVGElement("set")}}
- {{SVGElement("feBlend")}}
- {{SVGElement("feColorMatrix")}}
- {{SVGElement("feComponentTransfer")}}
- {{SVGElement("feComposite")}}
- {{SVGElement("feDiffuseLighting")}}
- {{SVGElement("feDisplacementMap")}}
- {{SVGElement("feFlood")}}
- {{SVGElement("feGaussianBlur")}}
- {{SVGElement("feImage")}}
- {{SVGElement("feMerge")}}
- {{SVGElement("feMorphology")}}
- {{SVGElement("feOffset")}}
- {{SVGElement("feSpecularLighting")}}
- {{SVGElement("feTile")}}
- {{SVGElement("feTurbulence")}}
- [SVG-Tutorial: Filtereffekte](/de/docs/Web/SVG/Tutorials/SVG_from_scratch/Filter_effects)
