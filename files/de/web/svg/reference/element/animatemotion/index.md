---
title: <animateMotion>
slug: Web/SVG/Reference/Element/animateMotion
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<animateMotion>`**-Element von [SVG](/de/docs/Web/SVG) ermöglicht es, festzulegen, wie sich ein Element entlang eines Bewegungspfads bewegt.

> [!NOTE]
> Um einen vorhandenen Pfad wiederzuverwenden, müssen Sie innerhalb des `<animateMotion>`-Elements ein {{SVGElement("mpath")}}-Element anstelle des {{SVGAttr("path")}}-Attributs verwenden.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### Spezifische Attribute

- {{SVGAttr("keyPoints")}}
  - : Dieses Attribut gibt für jeden zugehörigen Wert in {{SVGAttr("keyTimes")}} im Bereich \[0,1] an, wie weit sich das Objekt entlang des Pfads befindet.
    _Wertetyp_: [**\<number>**](/de/docs/Web/SVG/Guides/Content_type#number)\*; _Standardwert_: keiner; _Animierbar_: **nein**
- {{SVGAttr("path")}}
  - : Dieses Attribut definiert den Bewegungspfad mit derselben Syntax wie das {{SVGAttr('d')}}-Attribut.
    _Wertetyp_: **\<string>**; _Standardwert_: keiner; _Animierbar_: **nein**
- {{SVGAttr("rotate")}}
  - : Dieses Attribut definiert eine Drehung, die auf das entlang eines Pfads animierte Element angewendet wird, normalerweise damit es in die Bewegungsrichtung zeigt.
    _Wertetyp_: [**\<number>**](/de/docs/Web/SVG/Guides/Content_type#number) | `auto` | `auto-reverse`; _Standardwert_: `0`; _Animierbar_: **nein**

> [!NOTE]
> Für `<animateMotion>` ist der Standardwert des {{SVGAttr("calcMode")}}-Attributs `paced`.

### Animationsattribute

- [Attribute für das Timing von Animationen](/de/docs/Web/SVG/Reference/Attribute#animation_timing_attributes)
  - : {{SVGAttr("begin")}}, {{SVGAttr("dur")}}, {{SVGAttr("end")}}, {{SVGAttr("min")}}, {{SVGAttr("max")}}, {{SVGAttr("restart")}}, {{SVGAttr("repeatCount")}}, {{SVGAttr("repeatDur")}}, {{SVGAttr("fill")}}
- [Attribute für Animationswerte](/de/docs/Web/SVG/Reference/Attribute#animation_value_attributes)
  - : {{SVGAttr("calcMode")}}, {{SVGAttr("values")}}, {{SVGAttr("keyTimes")}}, {{SVGAttr("keySplines")}}, {{SVGAttr("from")}}, {{SVGAttr("to")}}, {{SVGAttr("by")}}
- [Weitere Animationsattribute](/de/docs/Web/SVG/Reference/Attribute#animation_attributes)
  - : Insbesondere: {{SVGAttr("attributeName")}}, {{SVGAttr("additive")}}, {{SVGAttr("accumulate")}}
- [Animationsereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)
  - : Insbesondere: `onbegin`, `onend`, `onrepeat`

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGAnimateMotionElement`](/de/docs/Web/API/SVGAnimateMotionElement).

## Beispiel

```css hidden
html,
body,
svg {
  height: 100%;
  margin: 0;
  padding: 0;
  display: block;
}
```

```html
<svg viewBox="0 0 200 100" xmlns="http://www.w3.org/2000/svg">
  <path
    fill="none"
    stroke="lightgrey"
    d="M20,50 C20,-50 180,150 180,50 C180-50 20,150 20,50 z" />

  <circle r="5" fill="red">
    <animateMotion
      dur="10s"
      repeatCount="indefinite"
      path="M20,50 C20,-50 180,150 180,50 C180-50 20,150 20,50 z" />
  </circle>
</svg>
```

{{EmbedLiveSample('Example', 150, '100%')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{SVGElement("mpath")}}
