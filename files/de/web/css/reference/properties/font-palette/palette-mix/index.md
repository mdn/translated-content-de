---
title: CSS-Funktion `palette-mix()`
short-title: palette-mix()
slug: Web/CSS/Reference/Properties/font-palette/palette-mix
l10n:
  sourceCommit: 06dfc38cc06d4d3ee2cfec09e16cf453e76e4065
---

{{SeeCompatTable}}

Mit der [CSS](/de/docs/Web/CSS)-[Funktion](/de/docs/Web/CSS/Reference/Values/Functions) **`palette-mix()`** lässt sich ein neuer {{cssxref("font-palette")}}-Wert erzeugen, indem zwei `font-palette`-Werte mit angegebenen Prozentanteilen und Farbin­terpolationsmethoden gemischt werden.

## Syntax

```css
/* Blending font-defined palettes */
font-palette: palette-mix(in lch, normal, dark);

/* Blending author-defined palettes */
font-palette: palette-mix(in lch, --blues, --yellows);

/* Varying percentage of each palette mixed */
font-palette: palette-mix(in lch, --blues 50%, --yellows 50%);
font-palette: palette-mix(in lch, --blues 70%, --yellows 30%);

/* Varying color interpolation method */
font-palette: palette-mix(in srgb, --blues, --yellows);
font-palette: palette-mix(in hsl, --blues, --yellows);
font-palette: palette-mix(in hsl shorter hue, --blues, --yellows);
```

### Werte

Funktionsnotation:

```plain
palette-mix(method, palette1 [p1], palette2 [p2])
```

- `method`
  - : Ein {{cssxref("&lt;color-interpolation-method&gt;")}}, der den Farbraum für die Interpolation angibt.
- `palette1`, `palette2`
  - : Die {{cssxref("font-palette")}}-Werte, die gemischt werden sollen. Dies können _beliebige_ `font-palette`-Werte sein, einschließlich `palette-mix()`-Funktionen sowie `normal`, `dark` und `light`.
- `p1`, `p2` {{optional_inline}}
  - : {{cssxref("&lt;percentage&gt;")}}-Werte zwischen `0%` und `100%`, die den Anteil der jeweiligen Palette an der Mischung angeben. Sie werden wie folgt normalisiert:
    - Wenn sowohl `p1` als auch `p2` weggelassen werden, gilt `p1 = p2 = 50%`.
    - Wenn `p1` weggelassen wird, gilt `p1 = 100% - p2`.
    - Wenn `p2` weggelassen wird, gilt `p2 = 100% - p1`.
    - Wenn `p1 = p2 = 0%`, ist die Funktion ungültig.
    - Wenn `p1 + p2 ≠ 100%`, gilt `p1' = p1 / (p1 + p2)` und `p2' = p2 / (p1 + p2)`, wobei `p1'` und `p2'` die normalisierten Werte sind.

## Formale Syntax

{{CSSSyntax}}

## Beispiele

### Zwei Paletten mit `palette-mix()` mischen

Dieses Beispiel zeigt, wie Sie mit der Funktion `palette-mix()` eine neue Palette erstellen, indem Sie zwei andere Paletten mischen.

#### HTML

Das HTML enthält drei Absätze, auf die die Schriftinformationen angewendet werden:

```html
<p class="yellowPalette">Yellow palette</p>
<p class="bluePalette">Blue palette</p>
<p class="mixedPalette">Mixed palette</p>
```

#### CSS

Im CSS importieren wir eine Farbschrift von Google Fonts und definieren mithilfe der At-Regel {{cssxref("@font-palette-values")}} zwei benutzerdefinierte `font-palette`-Werte. Anschließend wenden wir drei verschiedene `font-palette`-Werte auf die Absätze an: `--yellow`, `--blue` und eine neue grüne Palette, die mit `palette-mix()` durch Mischen der blauen und gelben Palette erstellt wird.

```css
@import "https://fonts.googleapis.com/css2?family=Nabla&display=swap";

@font-palette-values --blue-nabla {
  font-family: "Nabla";
  base-palette: 2; /* this is Nabla's blue palette */
}

@font-palette-values --yellow-nabla {
  font-family: "Nabla";
  base-palette: 7; /* this is Nabla's yellow palette */
}

p {
  font-family: "Nabla", fantasy;
  font-size: 4rem;
  text-align: center;
  margin: 0;
}

.yellowPalette {
  font-palette: --yellow-nabla;
}

.bluePalette {
  font-palette: --blue-nabla;
}

.mixedPalette {
  font-palette: palette-mix(in lch, --blue-nabla 55%, --yellow-nabla 45%);
}
```

#### Ergebnis

Die Ausgabe sieht wie folgt aus:

{{EmbedLiveSample("Using `palette-mix()` to blend two palettes", "100%", 350)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("font-palette")}}
- {{cssxref("@font-palette-values", "@font-palette-values")}}
- {{cssxref("color_value/color-mix", "color-mix()")}}
- Leitfaden zu [CSS-Farbwerten](/de/docs/Web/CSS/Guides/Colors/Color_values)
- {{Glossary("Color_space", "Farbraum")}}
