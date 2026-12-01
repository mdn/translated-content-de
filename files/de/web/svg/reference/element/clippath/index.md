---
title: <clipPath>
slug: Web/SVG/Reference/Element/clipPath
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<clipPath>`**-Element von [SVG](/de/docs/Web/SVG) definiert einen Beschneidungspfad, der von der Eigenschaft {{SVGAttr("clip-path")}} verwendet wird.

Ein Beschneidungspfad begrenzt den Bereich, auf den Farbe aufgetragen werden kann. Anschaulich gesprochen werden Teile der Zeichnung, die außerhalb des vom Beschneidungspfad begrenzten Bereichs liegen, nicht gezeichnet.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### Spezifische Attribute

- {{SVGAttr("clipPathUnits")}}
  - : Definiert das Koordinatensystem für den Inhalt des `<clipPath>`-Elements.
    _Wertetyp_: `userSpaceOnUse` | `objectBoundingBox`; _Standardwert_: `userSpaceOnUse`; _Animierbar_: **ja**

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGClipPathElement`](/de/docs/Web/API/SVGClipPathElement).

## Beispiel

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 100 100">
  <clipPath id="myClip">
    <!--
      Everything outside the circle will be
      clipped and therefore invisible.
    -->
    <circle cx="40" cy="35" r="35" />
  </clipPath>

  <!-- The original black heart, for reference -->
  <path
    id="heart"
    d="M10,30 A20,20,0,0,1,50,30 A20,20,0,0,1,90,30 Q90,60,50,90 Q10,60,10,30 Z" />

  <!--
    Only the portion of the red heart
    inside the clip circle is visible.
  -->
  <use clip-path="url(#myClip)" href="#heart" fill="red" />
</svg>
```

```css
/* With a touch of CSS for browsers who *
 * implemented the r Geometry Property. */

@keyframes openYourHeart {
  from {
    r: 0;
  }
  to {
    r: 60px;
  }
}

#myClip circle {
  animation: openYourHeart 15s infinite;
}
```

{{EmbedLiveSample('Example', 100, 100)}}

Ein Beschneidungspfad entspricht konzeptionell einem benutzerdefinierten Viewport für das Element, das auf ihn verweist. Er beeinflusst somit das _Rendering_ eines Elements, nicht aber dessen _inhärente Geometrie_. Die Bounding Box eines beschnittenen Elements (also eines Elements, das über eine {{SVGAttr("clip-path")}}-Eigenschaft auf ein `<clipPath>`-Element verweist, oder eines untergeordneten Elements dieses Elements) muss dieselbe bleiben, als wäre das Element nicht beschnitten.

Standardmäßig werden {{cssxref("pointer-events")}} in beschnittenen Bereichen nicht ausgelöst. Ein Kreis mit einem Radius von `10`, der auf einen Kreis mit einem Radius von `5` beschnitten wird, empfängt beispielsweise außerhalb des kleineren Radius keine „click“-Ereignisse.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{SVGElement("mask")}}
- CSS-Eigenschaft {{cssxref("clip-path")}}
- [Einführung in CSS-Clipping](/de/docs/Web/CSS/Guides/Masking/Clipping)
- [CSS-Masking](/de/docs/Web/CSS/Guides/Masking/Clipping)-Modul
