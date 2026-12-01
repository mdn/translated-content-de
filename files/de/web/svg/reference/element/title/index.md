---
title: <title> — das Element für den barrierefreien Namen in SVG
slug: Web/SVG/Reference/Element/title
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<title>`**-Element in [SVG](/de/docs/Web/SVG) stellt eine kurze, barrierefreie Textbeschreibung für ein SVG-[Containerelement](/de/docs/Web/SVG/Reference/Element#container_elements) oder [Grafikelement](/de/docs/Web/SVG/Reference/Element#graphics_elements) bereit.

Text in einem `<title>`-Element wird nicht als Teil der Grafik gerendert, aber Browser zeigen ihn üblicherweise als Tooltip an. Wenn ein Element durch sichtbaren Text beschrieben werden kann, empfiehlt es sich, mit dem Attribut [`aria-labelledby`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) auf diesen Text zu verweisen, statt das `<title>`-Element zu verwenden.

> [!NOTE]
> Aus Gründen der Abwärtskompatibilität mit SVG 1.1 sollten `<title>`-Elemente das erste Kindelement ihres Elternelements sein.

## Verwendungskontext

{{svginfo}}

## Attribute

Dieses Element unterstützt nur die folgenden globalen Attribute:

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGTitleElement`](/de/docs/Web/API/SVGTitleElement).

## Beispiel

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 20 10" xmlns="http://www.w3.org/2000/svg">
  <circle cx="5" cy="5" r="4">
    <title>I'm a circle</title>
  </circle>

  <rect x="11" y="1" width="8" height="8">
    <title>I'm a square</title>
  </rect>
</svg>
```

{{EmbedLiveSample('Example', 150, '100%')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{SVGElement("desc")}}
