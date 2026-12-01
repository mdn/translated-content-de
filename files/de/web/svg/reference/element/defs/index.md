---
title: <defs>
slug: Web/SVG/Reference/Element/defs
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<defs>`**-[SVG](/de/docs/Web/SVG)-Element dient dazu, grafische Objekte zu speichern, die später verwendet werden. Objekte, die innerhalb eines `<defs>`-Elements erstellt werden, werden nicht direkt dargestellt. Um sie anzuzeigen, müssen Sie auf sie verweisen, beispielsweise mit einem {{SVGElement("use")}}-Element.

Auf grafische Objekte kann von überall aus verwiesen werden. Werden diese Objekte jedoch innerhalb eines `<defs>`-Elements definiert, ist der SVG-Inhalt leichter verständlich und das Dokument insgesamt besser zugänglich.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### Spezifische Attribute

- [Präsentationsattribute](/de/docs/Web/SVG/Reference/Attribute#presentation_attributes)

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGDefsElement`](/de/docs/Web/API/SVGDefsElement).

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
  <!-- Some graphical objects to use -->
  <defs>
    <circle id="myCircle" cx="0" cy="0" r="5" />

    <linearGradient id="myGradient" gradientTransform="rotate(90)">
      <stop offset="20%" stop-color="gold" />
      <stop offset="90%" stop-color="red" />
    </linearGradient>
  </defs>

  <!-- using my graphical objects -->
  <use x="5" y="5" href="#myCircle" fill="url('#myGradient')" />
</svg>
```

{{EmbedLiveSample('Example', 150, '100%')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
