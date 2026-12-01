---
title: <polyline>
slug: Web/SVG/Reference/Element/polyline
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<polyline>`**-Element von [SVG](/de/docs/Web/SVG) ist eine SVG-Grundform, die mehrere Punkte durch gerade Linien verbindet. Eine `polyline` wird üblicherweise für offene Formen verwendet, da der letzte Punkt nicht mit dem ersten verbunden sein muss. Für geschlossene Formen verwenden Sie das Element {{SVGElement("polygon")}}.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Core-Attribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Event-Attribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### ARIA-Attribute

- [ARIA-Attribute](/de/docs/Web/SVG/Reference/Attribute#aria_attributes)

### Spezifische Attribute

- {{SVGAttr('points')}}
  - : Dieses Attribut definiert die Liste der Punkte (Paare absoluter x- und y-Koordinaten), die zum Zeichnen der Polylinie erforderlich sind.
    _Wertetyp_: [**\<number>**](/de/docs/Web/SVG/Guides/Content_type#number)+; _Standardwert_: `""`; _Animierbar_: **ja**
- {{SVGAttr("pathLength")}}
  - : Mit diesem Attribut lässt sich die Gesamtlänge des Pfads in Benutzereinheiten angeben.
    _Wertetyp_: [**\<number>**](/de/docs/Web/SVG/Guides/Content_type#number); _Standardwert_: _keiner_; _Animierbar_: **ja**

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGPolylineElement`](/de/docs/Web/API/SVGPolylineElement).

## Beispiel

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 200 100" xmlns="http://www.w3.org/2000/svg">
  <!-- Example of a polyline with the default fill -->
  <polyline points="0,100 50,25 50,75 100,0" />

  <!-- Example of the same polyline shape with stroke and no fill -->
  <polyline points="100,100 150,25 150,75 200,0" fill="none" stroke="black" />
</svg>
```

{{EmbedLiveSample('Example', 100, 100)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [SVG-Präsentationsattribute](/de/docs/Web/SVG/Reference/Attribute#presentation_attributes), darunter {{SVGAttr("fill")}} und {{SVGAttr("stroke")}}
- Weitere SVG-Grundformen: {{ SVGElement('circle') }}, {{ SVGElement('ellipse') }}, **{{ SVGElement('line') }}**, **{{ SVGElement('polygon') }}**, {{ SVGElement('rect') }}
