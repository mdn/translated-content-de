---
title: <marker>
slug: Web/SVG/Reference/Element/marker
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<marker>`**-Element von [SVG](/de/docs/Web/SVG) definiert eine Grafik, mit der Pfeilspitzen oder Polymarker auf einem {{SVGElement("path")}}-, {{SVGElement("line")}}-, {{SVGElement("polyline")}}- oder {{SVGElement("polygon")}}-Element gezeichnet werden.

Marker können mithilfe der Eigenschaften {{SVGAttr("marker-start")}}, {{SVGAttr("marker-mid")}} und {{SVGAttr("marker-end")}} an Formen angebracht werden.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### Spezifische Attribute

- {{SVGAttr("markerHeight")}}
  - : Dieses Attribut definiert die Höhe des Marker-Viewports.
    _Werttyp_: **[\<length>](/de/docs/Web/SVG/Guides/Content_type#length)**; _Standardwert_: `3`; _Animierbar_: **ja**
- {{SVGAttr("markerUnits")}}
  - : Dieses Attribut definiert das Koordinatensystem für die Attribute `markerWidth` und `markerHeight` sowie für den Inhalt von `<marker>`.
    _Werttyp_: `userSpaceOnUse` | `strokeWidth`; _Standardwert_: `strokeWidth`; _Animierbar_: **ja**
- {{SVGAttr("markerWidth")}}
  - : Dieses Attribut definiert die Breite des Marker-Viewports.
    _Werttyp_: **[\<length>](/de/docs/Web/SVG/Guides/Content_type#length)**; _Standardwert_: `3`; _Animierbar_: **ja**
- {{SVGAttr("orient")}}
  - : Dieses Attribut definiert die Ausrichtung des Markers relativ zu der Form, an der er angebracht ist.
    _Werttyp_: `auto` | `auto-start-reverse` | **[\<angle>](/de/docs/Web/SVG/Guides/Content_type#angle)**; _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("preserveAspectRatio")}}
  - : Dieses Attribut definiert, wie das SVG-Fragment angepasst werden muss, wenn es in einen Container mit einem anderen {{Glossary("aspect_ratio", "Seitenverhältnis")}} eingebettet wird.
    _Werttyp_: (`none` | `xMinYMin` | `xMidYMin` | `xMaxYMin` | `xMinYMid` | `xMidYMid` | `xMaxYMid` | `xMinYMax` | `xMidYMax` | `xMaxYMax`) (`meet` | `slice`)?; _Standardwert_: `xMidYMid meet`; _Animierbar_: **ja**
- {{SVGAttr("refX")}}
  - : Dieses Attribut definiert die x-Koordinate des Referenzpunkts des Markers.
    _Werttyp_: `left` | `center` | `right` | **[\<coordinate>](/de/docs/Web/SVG/Guides/Content_type#coordinate)**; _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("refY")}}
  - : Dieses Attribut definiert die y-Koordinate des Referenzpunkts des Markers.
    _Werttyp_: `top` | `center` | `bottom` | **[\<coordinate>](/de/docs/Web/SVG/Guides/Content_type#coordinate)**; _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("viewBox")}}
  - : Dieses Attribut definiert die Begrenzung des SVG-Viewports für das aktuelle SVG-Fragment.
    _Werttyp_: **[\<list-of-numbers>](/de/docs/Web/SVG/Guides/Content_type#list-of-ts)**; _Standardwert_: keiner; _Animierbar_: **ja**

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGMarkerElement`](/de/docs/Web/API/SVGMarkerElement).

## Beispiele

### Pfeilspitzen zeichnen

Das folgende Beispiel zeigt, wie eine Pfeilspitze auf einer Linie und auf einem gekrümmten Pfad gezeichnet wird.
Auf dem gekrümmten Pfad wird an jedem Punkt mithilfe eines {{SVGAttr("marker-mid")}}-Markers eine Pfeilspitze gezeichnet.

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 300 100" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <!-- A marker to be used as an arrowhead -->
    <marker
      id="arrow"
      viewBox="0 0 10 10"
      refX="5"
      refY="5"
      markerWidth="6"
      markerHeight="6"
      orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" />
    </marker>
  </defs>

  <!-- A line with a marker -->
  <line
    x1="10"
    y1="10"
    x2="90"
    y2="90"
    stroke="black"
    marker-end="url(#arrow)" />

  <!-- A curved path with markers -->
  <path
    d="M 110 10
       C 120 20, 130 20, 140 10
       C 150 0, 160 0, 170 10
       C 180 20, 190 20, 200 10"
    stroke="black"
    fill="none"
    marker-start="url(#arrow)"
    marker-mid="url(#arrow)"
    marker-end="url(#arrow)" />
</svg>
```

{{EmbedLiveSample('Drawing_arrowheads', 200, 200)}}

### Polymarker zeichnen

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <!-- Arrowhead marker definition -->
    <marker
      id="arrow"
      viewBox="0 0 10 10"
      refX="5"
      refY="5"
      markerWidth="6"
      markerHeight="6"
      orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" />
    </marker>

    <!-- Dot marker definition -->
    <marker
      id="dot"
      viewBox="0 0 10 10"
      refX="5"
      refY="5"
      markerWidth="5"
      markerHeight="5">
      <circle cx="5" cy="5" r="5" fill="red" />
    </marker>
  </defs>

  <!-- Coordinate axes with an arrowhead in both directions -->
  <polyline
    points="10,10 10,90 90,90"
    fill="none"
    stroke="black"
    marker-start="url(#arrow)"
    marker-end="url(#arrow)" />

  <!-- Data line with polymarkers -->
  <polyline
    points="15,80 29,50 43,60 57,30 71,40 85,15"
    fill="none"
    stroke="grey"
    marker-start="url(#dot)"
    marker-mid="url(#dot)"
    marker-end="url(#dot)" />
</svg>
```

{{EmbedLiveSample('Drawing_polymarkers', 200, 200)}}

### Kontextbezogene Füllung und Kontur verwenden

Das folgende Beispiel zeigt, wie Sie mit den Werten `context-fill` und `context-stroke` erreichen, dass ein Marker dieselbe Füllung und Kontur wie die Form verwendet, an der er angebracht ist.

```html
<svg viewBox="0 0 50 50" xmlns="http://www.w3.org/2000/svg">
  <marker
    id="circle"
    markerWidth="6"
    markerHeight="6"
    refX="3"
    refY="3"
    markerUnits="strokeWidth">
    <circle cx="3" cy="3" r="2" stroke="context-stroke" fill="context-fill" />
  </marker>

  <style>
    path {
      marker: url("#circle");
    }
  </style>

  <path d="M 10,10 30,10 h 10" stroke="black" />
  <path d="M 10,20 30,20 h 10" stroke="blue" fill="red" />
  <path d="M 10,30 30,30 h 10" stroke="red" fill="none" />
  <path d="M 10,40 30,40 h 10" stroke="gray" fill="blue" stroke-width="1.5" />
</svg>
```

```css hidden
html,
body,
svg {
  height: 100%;
}
```

{{EmbedLiveSample('Using_context_fill_and_stroke', 200, 200)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Verwandte Marker-Eigenschaften: {{SVGAttr("marker-start")}}, {{SVGAttr("marker-mid")}} und {{SVGAttr("marker-end")}}
