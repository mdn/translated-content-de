---
title: CSS-Typ `<dashed-function>`
short-title: <dashed-function>
slug: Web/CSS/Reference/Values/dashed-function
l10n:
  sourceCommit: 54134480731aef3ceae9145dc52010ec6007704e
---

Der [CSS](/de/docs/Web/CSS)-[Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) **`<dashed-function>`** beschreibt die Syntax zum Aufrufen von [benutzerdefinierten CSS-Funktionen](/de/docs/Web/CSS/Guides/Custom_functions_and_mixins/Using_custom_functions), die mit der {{cssxref("@function")}}-At-Regel definiert werden.

## Syntax

Ein `<dashed-function>`-Wert besteht aus dem [`--function-name`](/de/docs/Web/CSS/Reference/At-rules/@function#--function-name), gefolgt von Klammern mit den Argumenten der Funktion (zum Beispiel `--my-function(30px, 3)`).

Sie können `<dashed-function>`-Werte anstelle regulärer CSS-Eigenschaftswerte oder Komponenten von Eigenschaftswerten verwenden, wenn die Werte anhand der Funktionslogik dynamisch berechnet werden sollen, statt statische Werte anzugeben.

Wenn Sie [Werte mit Kommas als Argumente übergeben](/de/docs/Web/CSS/Reference/At-rules/@function#passing_comma-containing_values_as_arguments) möchten, können Sie diese in geschweifte Klammern (`{ }`) einschließen.

## Beispiele

Weitere Beispiele finden Sie im Leitfaden [Benutzerdefinierte CSS-Funktionen verwenden](/de/docs/Web/CSS/Guides/Custom_functions_and_mixins/Using_custom_functions).

### Grundlegende Verwendung von `<dashed-function>`

Dieses Beispiel zeigt eine einfache Funktion, die eine halbtransparente Version der übergebenen Farbe zurückgibt.

#### HTML

Das Markup enthält ein {{htmlelement("p")}}-Element mit Textinhalt:

```html live-sample___basic-example
<p>Some content</p>
```

#### CSS

In den Styles definieren wir zunächst die benutzerdefinierte CSS-Funktion. Die Funktion heißt `--transparent` und akzeptiert zwei Parameter: eine Farbe und einen numerischen Wert für den Alphakanal. Im Funktionskörper verwenden wir die [relative Farbsyntax](/de/docs/Web/CSS/Guides/Colors/Using_relative_colors), um die übergebene Farbe in eine [`oklch()`](/de/docs/Web/CSS/Reference/Values/color_value/oklch)-Farbe umzuwandeln, deren Alphakanal dem übergebenen Alphawert entspricht. Diese Farbe wird zum `result` der Funktion:

```css live-sample___basic-example
@function --transparent(--color <color>, --alpha <number>) {
  result: oklch(from var(--color) l c h / var(--alpha));
}
```

Als Nächstes definieren wir auf dem `:root`-Element eine benutzerdefinierte Eigenschaft `--base-color` mit dem Wert `#faa6ff`. Wir verwenden diese Eigenschaft als Wert für die {{cssxref("border")}}-Farbe des `<p>`-Elements und setzen anschließend dessen {{cssxref("background-color")}}-Wert auf eine transparente Version derselben Farbe. Dazu verwenden wir als Wert die `<dashed-function>`-Syntax: Wir rufen die Funktion `--transparent()` auf und übergeben ihr `var(--base-color)` und `0.8` als Argumente.

```css hidden live-sample___basic-example
html,
body {
  height: 100%;
}

body {
  margin: 0;
  display: grid;
  place-items: center;
  font-family: system-ui;
  background-image: repeating-linear-gradient(
    -45deg,
    transparent 0 20px,
    lightgrey 20px 40px
  );
}
```

```css live-sample___basic-example
:root {
  --base-color: #faa6ff;
}

p {
  width: 50%;
  padding: 30px;
  border-radius: 20px;
  border: 3px solid var(--base-color);
  background-color: --transparent(var(--base-color), 0.8);
}
```

#### Ergebnis

{{ EmbedLiveSample('basic-example', '100%', '150px') }}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Benutzerdefinierte CSS-Eigenschaften](/de/docs/Web/CSS/Reference/Properties/--*)
- {{cssxref("@function")}}-At-Regel
- [`type()`](/de/docs/Web/CSS/Reference/Values/type)-Funktion
- [Benutzerdefinierte CSS-Funktionen verwenden](/de/docs/Web/CSS/Guides/Custom_functions_and_mixins/Using_custom_functions)
- Modul [Benutzerdefinierte CSS-Funktionen und Mixins](/de/docs/Web/CSS/Guides/Custom_functions_and_mixins)
