---
title: "`initial-value`-Deskriptor der CSS-At-Regel"
short-title: initial-value
slug: Web/CSS/Reference/At-rules/@property/initial-value
l10n:
  sourceCommit: 06a95119a227e3359291881df04b52fe97774f75
---

Der Deskriptor **`initial-value`** der [At-Regel](/de/docs/Web/CSS/Guides/Syntax/At-rules) {{cssxref("@property")}} legt den Anfangswert für die registrierte [benutzerdefinierte CSS-Eigenschaft](/de/docs/Web/CSS/Reference/Properties/--*) fest.
Er ist erforderlich, es sei denn, der Deskriptor {{cssxref("@property/syntax", "syntax")}} hat als Wert die universelle Syntax (`*`).
Wenn `initial-value` erforderlich ist, aber fehlt oder ungültig ist, ist die gesamte `@property`-Regel ungültig und wird ignoriert.

## Syntax

```css
/* Set initial color value */
initial-value: rebeccapurple;

/* Set initial length value */
initial-value: 16px;
```

### Werte

Ein Wert, der dem im Deskriptor {{cssxref("@property/syntax", "syntax")}} angegebenen Typ entspricht.
Wenn `syntax` beispielsweise `<color>` ist, muss `initial-value` ein gültiger {{cssxref("color")}}-Wert sein.

Wenn der Wert des Deskriptors `syntax` nicht die universelle Syntaxdefinition ist, muss der Wert des Deskriptors `initial-value` {{Glossary("computationally_independent", "berechnungstechnisch unabhängig")}} sein. Das bedeutet, dass sich der Wert ohne Abhängigkeit von anderen Werten in einen berechneten Wert umwandeln lässt – mit Ausnahme von „globalen“ Definitionen, die unabhängig von CSS sind. Beispielsweise ist `10px` berechnungstechnisch unabhängig: Der Wert ändert sich bei der Umwandlung in einen berechneten Wert nicht. Auch `2in` ist gültig, da `1in` immer `96px` entspricht. `3em` ist dagegen ungültig, weil der Wert eines `em` von der {{cssxref("font-size")}} des Elternelements abhängt.

## Formale Definition

{{cssinfo}}

## Formale Syntax

{{csssyntax}}

## Beispiele

### Einen Anfangswert für eine benutzerdefinierte Eigenschaft festlegen

Dieses Beispiel zeigt, wie Sie eine benutzerdefinierte Eigenschaft `--my-color` mit dem anfänglichen Farbwert `#c0ffee` definieren. Dieser Anfangswert wird verwendet, wenn die Eigenschaft nicht vererbt wird (`inherits: false`) und für das Element kein anderer Wert festgelegt ist.

```css
@property --my-color {
  syntax: "<color>";
  inherits: false;
  initial-value: #c0ffee;
}
```

Mit [JavaScript](/de/docs/Web/JavaScript) [`CSS.registerProperty()`](/de/docs/Web/API/CSS/registerProperty_static):

```js
window.CSS.registerProperty({
  name: "--my-color",
  syntax: "<color>",
  inherits: false,
  initialValue: "#c0ffee",
});
```

### Einen Anfangswert mit `random()` festlegen

In diesem Beispiel wird die CSS-Funktion {{cssxref("random()")}} so eingerichtet, dass sie einen zufälligen Winkel zwischen `-12deg` und `12deg` auswählt. Ohne [`fixed <number>`](/de/docs/Web/CSS/Reference/Values/random-key#fixed_number) oder {{cssxref("dashed-ident")}} verwendet die CSS-Funktion `random()` standardmäßig [`auto`](/de/docs/Web/CSS/Reference/Values/random-key#the_auto_keyword). Dies entspricht der Angabe `element-scoped property-index-scoped`. Damit wäre `random()` nicht berechnungstechnisch unabhängig.

```html hidden
<div></div>
```

```css hidden
div {
  width: 100px;
  aspect-ratio: 1 / 1;
  margin: 10px;
  background-color: tomato;
}
```

```css
@property --my-angle {
  syntax: "<angle>";
  inherits: false;
  initial-value: random(--my-key, -12deg, 12deg);
}
div {
  rotate: var(--my-angle);
}
```

{{EmbedLiveSample('setting_an_initial_value_using_random', '100%', '120px')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Weitere Deskriptoren von {{cssxref("@property")}}: {{cssxref("@property/inherits","inherits")}} und {{cssxref("@property/syntax", "syntax")}}
- [Benutzerdefinierte CSS-Eigenschaften registrieren](/de/docs/Web/CSS/Guides/Properties_and_values_API/Registering_properties)
- [CSS Properties and Values API](/de/docs/Web/API/CSS_Properties_and_Values_API)
- [CSS Painting API](/de/docs/Web/API/CSS_Painting_API)
- [CSS Typed Object Model](/de/docs/Web/API/CSS_Typed_OM_API)
- [Houdini APIs](/de/docs/Web/API/Houdini_APIs)
