---
title: <svg>
slug: Web/SVG/Reference/Element/svg
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<svg>`**-[SVG](/de/docs/Web/SVG)-Element ist ein Container, der ein neues Koordinatensystem und einen [Viewport](/de/docs/Web/SVG/Reference/Attribute/viewBox) definiert. Es wird als äußerstes Element von SVG-Dokumenten verwendet, kann aber auch dazu dienen, ein SVG-Fragment in ein SVG- oder HTML-Dokument einzubetten.

Dieses Element dient zum Erstellen _neuer_ SVG-Dokumente. Wenn Sie ein vorhandenes SVG-Dokument über eine URL in ein anderes Dokument einbetten möchten, verwenden Sie {{HTMLElement("img")}}, {{HTMLElement("object")}} oder {{SVGElement("image")}}.

> [!NOTE]
> Das Attribut `xmlns` ist nur für das äußerste `svg`-Element von _SVG-Dokumenten_ oder innerhalb von HTML-Dokumenten mit XML-Serialisierung erforderlich. Für innere `svg`-Elemente oder innerhalb von HTML-Dokumenten mit HTML-Serialisierung ist es nicht erforderlich.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### ARIA-Attribute

- [ARIA-Attribute](/de/docs/Web/SVG/Reference/Attribute#aria_attributes)

### Spezifische Attribute

- {{SVGAttr("baseProfile")}} {{deprecated_inline}}
  - : Das mindestens erforderliche SVG-Sprachprofil für das Dokument.
    _Werttyp_: **\<string>**; _Standardwert_: keiner; _Animierbar_: **nein**
- {{SVGAttr("height")}}
  - : Die angezeigte Höhe des rechteckigen Viewports. (Nicht die Höhe seines Koordinatensystems.)
    _Werttyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: `auto`; _Animierbar_: **ja**
- {{SVGAttr("preserveAspectRatio")}}
  - : Wie das `svg`-Fragment angepasst werden muss, wenn es mit einem anderen {{Glossary("aspect_ratio", "Seitenverhältnis")}} angezeigt wird.
    _Werttyp_: (`none` | `xMinYMin` | `xMidYMin` | `xMaxYMin` | `xMinYMid` | `xMidYMid` | `xMaxYMid` | `xMinYMax` | `xMidYMax` | `xMaxYMax`) (`meet` | `slice`)?; _Standardwert_: `xMidYMid meet`; _Animierbar_: **ja**
- {{SVGAttr("version")}} {{deprecated_inline}}
  - : Die SVG-Version, die für den Inhalt des Elements verwendet wird.
    _Werttyp_: **[\<number>](/de/docs/Web/SVG/Guides/Content_type#number)**; _Standardwert_: keiner; _Animierbar_: **nein**
- {{SVGAttr("viewBox")}}
  - : Die SVG-Viewport-Koordinaten für das aktuelle SVG-Fragment.
    _Werttyp_: **[\<list-of-numbers>](/de/docs/Web/SVG/Guides/Content_type#list-of-ts)**; _Standardwert_: keiner; _Animierbar_: **ja**
- {{SVGAttr("width")}}
  - : Die angezeigte Breite des rechteckigen Viewports. (Nicht die Breite seines Koordinatensystems.)
    _Werttyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: `auto`; _Animierbar_: **ja**
- {{SVGAttr("x")}}
  - : Die angezeigte x-Koordinate des SVG-Containers. Hat keine Auswirkung auf äußerste `svg`-Elemente.
    _Werttyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("y")}}
  - : Die angezeigte y-Koordinate des SVG-Containers. Hat keine Auswirkung auf äußerste `svg`-Elemente.
    _Werttyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: `0`; _Animierbar_: **ja**

> [!NOTE]
> Seit SVG2 sind `x`, `y`, `width` und `height` _Geometrieeigenschaften_. Das bedeutet, dass diese Attribute auch als CSS-Eigenschaften verwendet werden können.

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGSVGElement`](/de/docs/Web/API/SVGSVGElement).

## Beispiele

### Verschachteltes `svg`-Element

Dieses Beispiel zeigt, dass verschachtelte `svg`-Elemente das Attribut `xmlns` nicht benötigen.

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg
  viewBox="0 0 300 100"
  xmlns="http://www.w3.org/2000/svg"
  stroke="red"
  fill="grey">
  <circle cx="50" cy="50" r="40" />
  <circle cx="150" cy="50" r="4" />

  <svg viewBox="0 0 10 10" x="200" width="100">
    <circle cx="5" cy="5" r="4" />
  </svg>
</svg>
```

{{EmbedLiveSample('nested_svg_element', 300, 100)}}

### Dynamische Viewport-Einheiten verwenden

In diesem Beispiel werden die Attribute `height` und `width` des `svg`-Elements auf den dynamischen Viewport-Wert `60vmin` gesetzt. Das entspricht 60 % der Breite oder Höhe des Viewports, je nachdem, welcher Wert kleiner ist.

```html hidden
<div class="resizer">
  <iframe
    class="resized"
    srcdoc='
```

```html
<svg
  viewBox="0 0 400 400"
  xmlns="http://www.w3.org/2000/svg"
  height="60vmin"
  width="60vmin">
  <rect x="0" y="0" width="50%" height="50%" fill="tomato" opacity="0.75" />
  <rect
    x="25%"
    y="25%"
    width="50%"
    height="50%"
    fill="slategrey"
    opacity="0.75" />
  <rect x="50%" y="50%" width="50%" height="50%" fill="olive" opacity="0.75" />
  <rect
    x="0"
    y="0"
    width="100%"
    height="100%"
    stroke="cadetblue"
    stroke-width="0.5%"
    fill="none" />
</svg>
```

```html hidden
  '></iframe>
</div>
```

```css hidden
.resizer {
  display: flex;
  margin: 1rem;
  padding: 0;
  resize: both;
  overflow: hidden;
  border: 5px dotted red;
  height: 400px;
}
.resizer > .resized {
  flex-grow: 1;
  margin: 0;
  padding: 0;
  border: 0;
}
```

{{EmbedLiveSample('using_dynamic_viewport_units', '100%', 500)}}

Um die Abmessungen des iframes zu ändern, ziehen Sie den gepunkteten roten Rahmen an der unteren rechten Ecke.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
