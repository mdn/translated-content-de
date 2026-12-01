---
title: <style>
slug: Web/SVG/Reference/Element/style
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<style>`**-Element in [SVG](/de/docs/Web/SVG) ermöglicht es, Stylesheets direkt in SVG-Inhalte einzubetten.

> [!NOTE]
> Das `style`-Element in SVG hat dieselben Attribute wie das entsprechende Element in HTML (siehe das HTML-Element {{HTMLElement("style")}}).

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Core-Attribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Event-Attribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### Spezifische Attribute

- {{SVGAttr("type")}}
  - : Dieses Attribut definiert den Typ der zu verwendenden Stylesheet-Sprache als Medientyp-Zeichenfolge.
    _Werttyp_: {{Glossary("MIME_type", "**`<media-type>`**")}}; _Standardwert_: `text/css`; _Animierbar_: **nein**
- {{SVGAttr("media")}}
  - : Dieses Attribut definiert, für welche {{cssxref('@media', 'media')}} der Stil gilt.
    _Werttyp_: [**`<media-query-list>`**](/de/docs/Web/CSS/Reference/At-rules/@media#syntax); _Standardwert_: `all`; _Animierbar_: **nein**
- {{SVGAttr("title")}}
  - : Dieses Attribut enthält den Titel des Stylesheets, der zum Wechseln zwischen [alternativen Stylesheets](/de/docs/Web/HTML/Reference/Attributes/rel/alternate_stylesheet) verwendet werden kann.
    _Werttyp_: [**`<string>`**](/de/docs/Web/CSS/Reference/Values/string); _Standardwert_: _keiner_; _Animierbar_: **nein**

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGStyleElement`](/de/docs/Web/API/SVGStyleElement).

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
  <style>
    circle {
      fill: gold;
      stroke: maroon;
      stroke-width: 2px;
    }
  </style>

  <circle cx="5" cy="5" r="4" />
</svg>
```

{{EmbedLiveSample('Example', 150, '100%')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{HTMLElement("style", "&lt;style&gt; element in HTML")}}
