---
title: <pattern>
slug: Web/SVG/Reference/Element/pattern
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<pattern>`**-Element von [SVG](/de/docs/Web/SVG) definiert ein Grafikobjekt, das in regelmäßigen Abständen entlang der x- und y-Koordinaten wiederholt gezeichnet werden kann, um eine Fläche zu bedecken.

Andere [Grafikelemente](/de/docs/Web/SVG/Tutorials/SVG_from_scratch/Basic_shapes) verweisen über die Attribute {{SVGAttr("fill")}} und/oder {{SVGAttr("stroke")}} auf `<pattern>`, um mit dem referenzierten Muster gefüllt oder umrandet zu werden.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### Spezifische Attribute

- {{SVGAttr("height")}}
  - : Dieses Attribut bestimmt die Höhe der Musterkachel.
    _Werttyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("href")}}
  - : Dieses Attribut verweist auf eine Mustervorlage, die Standardwerte für die Attribute von `<pattern>` bereitstellt.
    _Werttyp_: [**\<URL>**](/de/docs/Web/SVG/Guides/Content_type#url); _Standardwert_: _keiner_; _Animierbar_: **ja**
- {{SVGAttr("patternContentUnits")}}
  - : Dieses Attribut definiert das Koordinatensystem für den Inhalt von `<pattern>`.
    _Werttyp_: `userSpaceOnUse` | `objectBoundingBox`; _Standardwert_: `userSpaceOnUse`; _Animierbar_: **ja**

    > [!NOTE]
    > Dieses Attribut hat keine Wirkung, wenn für das `<pattern>`-Element ein `viewBox`-Attribut angegeben ist.

- {{SVGAttr("patternTransform")}}
  - : Dieses Attribut definiert eine optionale zusätzliche Transformation vom Koordinatensystem des Musters in das Zielkoordinatensystem.
    _Werttyp_: **[\<transform-list>](/de/docs/Web/SVG/Guides/Content_type#transform-list)**; _Standardwert_: _Identitätstransformation_; _Animierbar_: **ja**
- {{SVGAttr("patternUnits")}}
  - : Dieses Attribut definiert das Koordinatensystem für die Attribute `x`, `y`, `width` und `height`.
    _Werttyp_: `userSpaceOnUse` | `objectBoundingBox`; _Standardwert_: `objectBoundingBox`; _Animierbar_: **ja**
- {{SVGAttr("preserveAspectRatio")}}
  - : Dieses Attribut definiert, wie das SVG-Fragment angepasst werden muss, wenn es in einen Container mit einem anderen {{Glossary("aspect_ratio", "Seitenverhältnis")}} eingebettet ist.
    _Werttyp_: (`none` | `xMinYMin` | `xMidYMin` | `xMaxYMin` | `xMinYMid` | `xMidYMid` | `xMaxYMid` | `xMinYMax` | `xMidYMax` | `xMaxYMax`) (`meet` | `slice`)?; _Standardwert_: `xMidYMid meet`; _Animierbar_: **ja**
- {{SVGAttr("viewBox")}}
  - : Dieses Attribut definiert die Begrenzung des SVG-Viewports für das Musterfragment.
    _Werttyp_: **[\<list-of-numbers>](/de/docs/Web/SVG/Guides/Content_type#list-of-ts)**; _Standardwert_: keiner; _Animierbar_: **ja**
- {{SVGAttr("width")}}
  - : Dieses Attribut bestimmt die Breite der Musterkachel.
    _Werttyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("x")}}
  - : Dieses Attribut bestimmt die Verschiebung der Musterkachel entlang der x-Achse.
    _Werttyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("xlink:href")}} {{deprecated_inline}}
  - : Dieses Attribut verweist auf eine Mustervorlage, die Standardwerte für die Attribute von `<pattern>` bereitstellt.
    _Werttyp_: [**\<URL>**](/de/docs/Web/SVG/Guides/Content_type#url); _Standardwert_: _keiner_; _Animierbar_: **ja**

    > [!NOTE]
    > In Browsern, die `href` unterstützen, wird `xlink:href` ignoriert, wenn sowohl `href` als auch `xlink:href` gesetzt sind. Es wird nur `href` verwendet.

- {{SVGAttr("y")}}
  - : Dieses Attribut bestimmt die Verschiebung der Musterkachel entlang der y-Achse.
    _Werttyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length); _Standardwert_: `0`; _Animierbar_: **ja**

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGPatternElement`](/de/docs/Web/API/SVGPatternElement).

## Beispiele

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 230 100" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <pattern id="star" viewBox="0,0,10,10" width="10%" height="10%">
      <polygon points="0,0 2,5 0,10 5,8 10,10 8,5 10,0 5,2" />
    </pattern>
  </defs>

  <circle cx="50" cy="50" r="50" fill="url(#star)" />
  <circle
    cx="180"
    cy="50"
    r="40"
    fill="none"
    stroke-width="20"
    stroke="url(#star)" />
</svg>
```

{{EmbedLiveSample('Examples', 150, '100%')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
