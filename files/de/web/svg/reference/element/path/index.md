---
title: <path>
slug: Web/SVG/Reference/Element/path
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<path>`**-Element von [SVG](/de/docs/Web/SVG) ist das allgemeine Element zum Definieren einer Form. Alle Grundformen können mit einem path-Element erstellt werden.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### ARIA-Attribute

- [ARIA-Attribute](/de/docs/Web/SVG/Reference/Attribute#aria_attributes)

### Spezifische Attribute

- {{SVGAttr("d")}}
  - : Dieses Attribut definiert die Form des Pfads.
    _Wertetyp_: **\<string>**; _Standardwert_: `''`; _Animierbar_: **ja**
- {{SVGAttr("pathLength")}}
  - : Mit diesem Attribut können Autoren die Gesamtlänge des Pfads in Benutzereinheiten angeben.
    _Wertetyp_: [**\<number>**](/de/docs/Web/SVG/Guides/Content_type#number); _Standardwert_: _keiner_; _Animierbar_: **ja**

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGPathElement`](/de/docs/Web/API/SVGPathElement).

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
  <path
    d="M 10,30
           A 20,20 0,0,1 50,30
           A 20,20 0,0,1 90,30
           Q 90,60 50,90
           Q 10,60 10,30 z" />
</svg>
```

{{EmbedLiveSample('Example', 100, 100)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- SVG-Grundformen: {{ SVGElement('circle') }}, {{ SVGElement('ellipse') }}, {{ SVGElement('line') }}, {{ SVGElement('polygon') }}, {{ SVGElement('polyline') }}, {{ SVGElement('rect') }}
- [Das MDN-SVG-Tutorial „Erste Schritte“: Pfade](/de/docs/Web/SVG/Tutorials/SVG_from_scratch/Paths)
