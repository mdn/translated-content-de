---
title: <switch>
slug: Web/SVG/Reference/Element/switch
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das **`<switch>`**-Element von [SVG](/de/docs/Web/SVG) wertet die Attribute {{SVGAttr("requiredExtensions")}} und {{SVGAttr("systemLanguage")}} seiner direkten Kindelemente der Reihe nach aus und rendert das erste Kindelement, bei dem diese Attribute als wahr ausgewertet werden.

Die übrigen direkten Kindelemente werden übersprungen und daher nicht gerendert. Ist ein Kindelement ein Containerelement wie {{SVGElement("g")}}, wird auch dessen Unterbaum verarbeitet und gerendert beziehungsweise übersprungen und nicht gerendert.

> [!NOTE]
> Die Eigenschaften `display` und `visibility` haben keinen Einfluss auf die Verarbeitung des `<switch>`-Elements. Insbesondere wirkt sich `display:none` bei einem Kindelement nicht darauf aus, ob es bei der Verarbeitung von `<switch>` als wahr oder falsch bewertet wird.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### ARIA-Attribute

- [ARIA-Attribute](/de/docs/Web/SVG/Reference/Attribute#aria_attributes)

Das Attribut `role` kann für dieses Element nicht verwendet werden.

### Spezifische Attribute

- {{SVGAttr("requiredExtensions")}}
  - : Eine durch Leerzeichen getrennte Liste von URL-Werten, die auf Spracherweiterungen verweisen, welche der User Agent unterstützen muss, damit das Element gerendert wird.

- {{SVGAttr("systemLanguage")}}
  - : Eine durch Kommas getrennte Liste unterstützter {{Glossary("BCP_47_language_tag", "Sprachtags")}}.

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGSwitchElement`](/de/docs/Web/API/SVGSwitchElement).

## Beispiele

Dieses Beispiel zeigt, wie abhängig von den Spracheinstellungen des Browsers unterschiedliche Textinhalte angezeigt werden. Das `<switch>`-Element zeigt das erste seiner Kindelemente an, dessen Attribut {{SVGAttr("systemLanguage")}} mit der Sprache der nutzenden Person übereinstimmt. Wenn keines übereinstimmt, zeigt es das Ersatzelement ohne `systemLanguage`-Attribut an.

```html
<svg viewBox="0 -20 100 50">
  <switch>
    <text systemLanguage="ar">مرحبا</text>
    <text systemLanguage="de,nl">Hallo!</text>
    <text systemLanguage="en-us">Howdy!</text>
    <text systemLanguage="en-gb">Wotcha!</text>
    <text systemLanguage="en-au">G'day!</text>
    <text systemLanguage="en">Hello!</text>
    <text systemLanguage="es">Hola!</text>
    <text systemLanguage="fr">Bonjour!</text>
    <text systemLanguage="ja">こんにちは</text>
    <text systemLanguage="ru">Привет!</text>
    <text requiredExtensions="http://example.org/lang/ext/emoji">☺</text>
  </switch>
</svg>
```

{{ EmbedLiveSample('examples') }}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{SVGAttr("requiredExtensions")}}
- {{SVGAttr("systemLanguage")}}
