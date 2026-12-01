---
title: <set>
slug: Web/SVG/Reference/Element/set
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<set>`**-Element von [SVG](/de/docs/Web/SVG) bietet eine Möglichkeit, den Wert eines Attributs für eine bestimmte Dauer festzulegen.

Es unterstützt alle Attributtypen, auch solche, deren Werte sich nicht sinnvoll interpolieren lassen, etwa Zeichenfolgen und boolesche Werte. Für Attribute, deren Werte sich sinnvoll interpolieren lassen, wird in der Regel {{SVGElement('animate')}} bevorzugt.

> [!NOTE]
> Das `<set>`-Element ist nicht additiv. Die Attribute {{SVGAttr('additive')}} und {{SVGAttr('accumulate')}} sind nicht zulässig und werden ignoriert, falls sie angegeben werden.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### Spezifische Attribute

- {{SVGAttr("to")}}
  - : Dieses Attribut definiert den Wert, der für die Dauer der Animation auf das Zielattribut angewendet wird. Der Wert muss den Anforderungen des Zielattributs entsprechen.
    _Werttyp_: [**\<anything>**](/de/docs/Web/SVG/Guides/Content_type#anything); _Standardwert_: keiner; _Animierbar_: **nein**

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGSetElement`](/de/docs/Web/API/SVGSetElement).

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
    rect {
      cursor: pointer;
    }
    .round {
      rx: 5px;
      fill: green;
    }
  </style>

  <rect id="me" width="10" height="10">
    <set attributeName="class" to="round" begin="me.click" dur="2s" />
  </rect>
</svg>
```

{{EmbedLiveSample('Example', 150, '100%')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Attribut {{SVGAttr("attributeName")}}
- [Attribute zur Steuerung des Animationsablaufs](/de/docs/Web/SVG/Reference/Attribute#animation_timing_attributes), darunter {{SVGAttr("begin")}}, {{SVGAttr("dur")}}, {{SVGAttr("end")}}, {{SVGAttr("min")}}, {{SVGAttr("max")}}, {{SVGAttr("restart")}}, {{SVGAttr("repeatCount")}}, {{SVGAttr("repeatDur")}} und {{SVGAttr("fill")}}.
- {{SVGElement("animate")}}
