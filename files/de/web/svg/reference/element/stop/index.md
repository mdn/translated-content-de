---
title: <stop>
slug: Web/SVG/Reference/Element/stop
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<stop>`**-Element von [SVG](/de/docs/Web/SVG) definiert eine Farbe und ihre Position innerhalb eines Farbverlaufs. Dieses Element ist immer ein Kindelement eines {{SVGElement("linearGradient")}}- oder {{SVGElement("radialGradient")}}-Elements.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### Spezifische Attribute

- {{SVGAttr("offset")}}
  - : Dieses Attribut legt fest, wo der Farbstopp entlang des Farbverlaufsvektors liegt.
    _Werttyp_: [**\<number>**](/de/docs/Web/SVG/Guides/Content_type#number) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("stop-color")}}
  - : Dieses Attribut definiert die Farbe des Farbstopps. Es kann als CSS-Eigenschaft verwendet werden.
    _Werttyp_: [**\<color>**](/de/docs/Web/SVG/Guides/Content_type#color); _Standardwert_: `black`; _Animierbar_: **ja**
- {{SVGAttr("stop-opacity")}}
  - : Dieses Attribut definiert die Deckkraft des Farbstopps. Es kann als CSS-Eigenschaft verwendet werden.
    _Werttyp_: [**\<opacity-value>**](/de/docs/Web/SVG/Guides/Content_type#opacity_value); _Standardwert_: `1`; _Animierbar_: **ja**

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGStopElement`](/de/docs/Web/API/SVGStopElement).

## Beispiel

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg
  viewBox="0 0 10 10"
  xmlns="http://www.w3.org/2000/svg"
  xmlns:xlink="http://www.w3.org/1999/xlink">
  <defs>
    <linearGradient id="myGradient" gradientTransform="rotate(90)">
      <stop offset="5%" stop-color="gold" />
      <stop offset="95%" stop-color="red" />
    </linearGradient>
  </defs>

  <!-- using my linear gradient -->
  <circle cx="5" cy="5" r="4" fill="url('#myGradient')" />
</svg>
```

{{EmbedLiveSample('Example', 150, '100%')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
