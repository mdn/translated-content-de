---
title: <desc>
slug: Web/SVG/Reference/Element/desc
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<desc>`**-Element von [SVG](/de/docs/Web/SVG) stellt eine barrierefrei zugängliche, ausführliche Textbeschreibung für ein beliebiges SVG-[Containerelement](/de/docs/Web/SVG/Reference/Element#container_elements) oder [Grafikelement](/de/docs/Web/SVG/Reference/Element#graphics_elements) bereit.

Text in einem `<desc>`-Element wird nicht als Teil der Grafik dargestellt. Wenn sich das Element durch sichtbaren Text beschreiben lässt, kann mit dem Attribut [`aria-describedby`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby) auf diesen Text verwiesen werden. Wenn `aria-describedby` verwendet wird, hat es Vorrang vor `<desc>`.

Der verborgene Text eines `<desc>`-Elements kann mithilfe mehrerer IDs im Wert von `aria-describedby` auch mit dem sichtbaren Text anderer Elemente kombiniert werden. In diesem Fall muss das `<desc>`-Element eine ID bereitstellen, über die darauf verwiesen werden kann.

## Verwendungskontext

{{svginfo}}

## Attribute

Dieses Element unterstützt nur die folgenden globalen Attribute:

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGDescElement`](/de/docs/Web/API/SVGDescElement).

## Beispiel

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 10 10" xmlns="http://www.w3.org/2000/svg">
  <circle cx="5" cy="5" r="4">
    <desc>
      I'm a circle and that description is here to demonstrate how I can be
      described, but is it really necessary to describe a simple circle like me?
    </desc>
  </circle>
</svg>
```

{{EmbedLiveSample('Example', 150, '100%')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{SVGElement("title")}}
