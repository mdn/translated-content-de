---
title: <image>
slug: Web/SVG/Reference/Element/image
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<image>`**-Element von [SVG](/de/docs/Web/SVG) bindet Bilder in SVG-Dokumente ein. Es kann {{Glossary("raster_image", "Rasterbilddateien")}} oder andere SVG-Dateien anzeigen.

SVG-Software muss nur die Bildformate {{Glossary("JPEG", "JPEG")}}, {{Glossary("PNG", "PNG")}} und andere SVG-Dateien unterstützen. Das Verhalten animierter {{Glossary("GIF", "GIFs")}} ist nicht definiert.

SVG-Dateien, die mit `<image>` angezeigt werden, werden [als Bild behandelt](/de/docs/Web/SVG/Guides/SVG_as_an_image): Externe Ressourcen werden nicht geladen, {{cssxref(":visited")}}-Stile werden [nicht angewendet](/de/docs/Web/CSS/Guides/Selectors/Privacy_and_:visited), und die Dateien können nicht interaktiv sein. Um dynamische SVG-Elemente einzubinden, können Sie {{SVGElement("use")}} mit einer externen URL verwenden. Um SVG-Dateien einzubinden und darin enthaltene Skripte auszuführen, können Sie {{HTMLElement("object")}} innerhalb von {{SVGElement("foreignObject")}} verwenden.

> [!NOTE]
> Die HTML-Spezifikation definiert `<image>` beim Parsen von HTML als Synonym für {{HTMLElement("img")}}. Dieses spezifische Element und sein Verhalten gelten nur innerhalb von SVG-Dokumenten oder Inline-SVGs.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### ARIA-Attribute

- [ARIA-Attribute](/de/docs/Web/SVG/Reference/Attribute#aria_attributes)

### Spezifische Attribute

- {{SVGAttr("x")}}
  - : Positioniert das Bild horizontal relativ zum Ursprung.
    _Wertetyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("y")}}
  - : Positioniert das Bild vertikal relativ zum Ursprung.
    _Wertetyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("width")}}
  - : Die Breite, mit der das Bild dargestellt wird. Anders als beim HTML-Element `<img>` ist dieses Attribut erforderlich.
    _Wertetyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: `auto`; _Animierbar_: **ja**
- {{SVGAttr("height")}}
  - : Die Höhe, mit der das Bild dargestellt wird. Anders als beim HTML-Element `<img>` ist dieses Attribut erforderlich.
    _Wertetyp_: [**\<length>**](/de/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/de/docs/Web/SVG/Guides/Content_type#percentage); _Standardwert_: `auto`; _Animierbar_: **ja**
- {{SVGAttr("href")}}
  - : Verweist auf eine URL der Bilddatei.
    _Wertetyp_: **[\<URL>](/de/docs/Web/SVG/Guides/Content_type#url)**; _Standardwert_: _keiner_; _Animierbar_: **nein**
- {{SVGAttr("preserveAspectRatio")}}
  - : Steuert, wie das Bild skaliert wird.
    _Wertetyp_: (`none` | `xMinYMin` | `xMidYMin` | `xMaxYMin` | `xMinYMid` | `xMidYMid` | `xMaxYMid` | `xMinYMax` | `xMidYMax` | `xMaxYMax`) (`meet` | `slice`)?; _Standardwert_: `xMidYMid meet`; _Animierbar_: **ja**
- {{SVGAttr("crossorigin")}}
  - : Legt den Wert des Credentials-Flags für CORS-Anfragen fest.
    _Wertetyp_: [ `anonymous` | `use-credentials` ]?; _Standardwert_: keiner; _Animierbar_: **ja**
- {{SVGAttr("decoding")}}
  - : Gibt dem Browser einen Hinweis, ob er die Bilddekodierung synchron oder asynchron durchführen soll.
    _Wertetyp_: `async | sync | auto`; _Standardwert_: `auto`; _Animierbar_: **ja**
- {{SVGAttr("fetchpriority")}} {{experimental_inline}} {{non-standard_inline}}
  - : Gibt einen Hinweis auf die relative Priorität beim Abrufen eines externen Bildes.
    Zulässige Werte:
    - `high`
      - : Ruft das externe Bild mit hoher Priorität im Verhältnis zu anderen externen Ressourcen ab.
    - `low`
      - : Ruft das externe Bild mit niedriger Priorität im Verhältnis zu anderen externen Ressourcen ab.
    - `auto`
      - : Legt keine bevorzugte Abrufpriorität fest.
        Dieser Wert wird verwendet, wenn kein Wert oder ein ungültiger Wert angegeben ist.
        Er ist der Standardwert.
- {{SVGAttr("xlink:href")}} {{deprecated_inline}}
  - : Verweist auf eine URL der Bilddatei.
    _Wertetyp_: **[\<URL>](/de/docs/Web/SVG/Guides/Content_type#url)**; _Standardwert_: _keiner_; _Animierbar_: **nein**

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGImageElement`](/de/docs/Web/API/SVGImageElement).

## Beispiel

Einfache Darstellung eines PNG-Bildes in SVG:

### SVG

```html
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
  <image href="mdn_logo_only_color.png" height="200" width="200" />
</svg>
```

### Ergebnis

{{EmbedLiveSample("Example", 250, 260)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Attribut {{SVGAttr("fetchpriority")}}
