---
title: CSS-Typ `<random-key>`
short-title: <random-key>
slug: Web/CSS/Reference/Values/random-key
l10n:
  sourceCommit: 8ccbb2a6a7f6df549f6e594c420051b3caa145e9
---

Der **`<random-key>`**-[CSS-Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) stellt einen Seed-Wert dar, der steuert, welche Funktionen innerhalb eines Dokuments zufällige Basiswerte, auch _Seeds_ genannt, gemeinsam nutzen.

## Zugehörige Funktionen

Dieser Datentyp wird von den folgenden CSS-Funktionen als Parameter akzeptiert:

- {{cssxref("random()")}}
- {{cssxref("random-item()")}}

## Syntax

```css
/* Keyword values */
auto
element-scoped
property-scoped
property-index-scoped

/* fixed values */
--my-random-key
fixed 0.123

/* Scoped keywords with <dashed-ident> */
--random-key element-scoped
--some-random-key property-scoped
--another-random-key property-index-scoped
```

### Werte

Dieser Datentyp wird durch einen der folgenden Werte angegeben:

- `auto`
  - : Gibt an, dass ein unabhängiger Zufallswert erzeugt werden soll. Dies ist der Standardwert und entspricht der Angabe von `element-scoped property-index-scoped`.

- `element-scoped`
  - : Gibt an, dass dem Namen des Zufallswert-Caches eine elementspezifische Kennung hinzugefügt wird.

- `property-scoped`
  - : Gibt an, dass dem Namen des Zufallswert-Caches eine eigenschaftsspezifische Kennung hinzugefügt wird.

- `property-index-scoped`
  - : Gibt an, dass der Name der Eigenschaft und der Index der betreffenden Funktion dem Namen des Zufallswert-Caches hinzugefügt werden.

- {{cssxref("dashed-ident")}}
  - : Gibt einen benutzerdefinierten Namen für den Schlüssel des Zufallswert-Caches an. Er wird von allen Elementen und Eigenschaften mit derselben Kennung gemeinsam genutzt. In Kombination mit einem `*-scoped`-Schlüsselwort bestimmt das Schlüsselwort, wie Werte gemeinsam genutzt werden.

- `fixed <number>`
  - : Gibt den Seed-Wert als Zahl zwischen `0` (einschließlich) und `1` (ausschließlich) an.

## Beschreibung

Der Datentyp `<random-key>` stellt einen Seed-Wert bereit, der steuert, welche Zufallsfunktionen in einem Dokument einen Seed-Wert gemeinsam nutzen und welche unterschiedliche Werte erhalten.

Zufällige Basiswerte funktionieren wie {{Glossary("RNG", "Seeds für Zufallszahlen")}}. Sie sind Ausgangszahlen, aus denen zufällige Ergebnisse erzeugt werden. Wenn mehrere Funktionen denselben Seed verwenden, verändern sich ihre Ergebnisse gemeinsam nach einem vorhersagbaren Muster. Bei unterschiedlichen Basiswerten sind ihre Ergebnisse vollständig voneinander unabhängig.

Der Datentyp `<random-key>` wird als Parameter in Zufallsfunktionen verwendet, um zu steuern, wie zufällige Basiswerte gemeinsam genutzt werden. Er kann `auto`, ein Schlüsselwort für den Geltungsbereich (`element-scoped`, `property-scoped` oder `property-index-scoped`), ein benutzerdefinierter {{cssxref("dashed-ident")}}, `fixed <number>` oder ein `<dashed-ident>` in Kombination mit einem Schlüsselwort für den Geltungsbereich sein.

### Das Schlüsselwort `auto`

Der Wert `auto` ist der Standardwert. Er bewirkt, dass sich die Namen des Zufallswert-Caches und die Ergebnisse zwischen einzelnen `random()`-Aufrufen in einem Wert mit mehreren Bestandteilen sowie zwischen verschiedenen Eigenschaften und Elementen unterscheiden. Dies entspricht der Angabe von `element-scoped property-index-scoped`.

Wenn `<random-key>` auf `auto` gesetzt oder weggelassen wird (wodurch standardmäßig `auto` gilt), erzeugt der User Agent anhand fester Regeln, die auf dem Eigenschaftsnamen und der Reihenfolge beruhen, automatisch einen Seed-Namen, auch _Kennung für gemeinsam genutzte erzeugte Werte_ genannt. Dadurch können zufällige Basiswerte gemeinsam genutzt werden: Mehrere Zufallsfunktionen können denselben Seed-Namen und damit denselben zufälligen Basiswert erhalten.

```css live-sample___auto
.a,
.b,
.c {
  width: random(auto, 10px, 200px);
  height: random(auto, 10px, 200px);
  border-color: random-item(auto, red, pink, coral, maroon, magenta);
  color: random-item(auto, red, pink, coral, maroon, magenta);
}
```

In diesem Beispiel erhalten die Elemente `.a`, `.b` und `.c` für jede Eigenschaft jeweils unabhängige Werte. Auch die Eigenschaften sind voneinander unabhängig.

{{EmbedLiveSample("Auto", "100%", 300)}}

### Das Schlüsselwort `element-scoped`

Das Schlüsselwort `element-scoped` gibt jedem Element einen eigenen Basiswert. Dieser Parameter fügt dem Namen des Zufallswert-Caches eine elementspezifische Kennung hinzu. Wird er für mehrere Eigenschaften verwendet (z. B. `width` und `height`), nutzen diese Eigenschaften denselben Wert, während jedes Element (z. B. `<div>`) andere Zufallswerte erhält.

```html hidden live-sample___auto live-sample___element live-sample___property live-sample___both live-sample___custom
<div class="container">
  <div class="a">A</div>
  <div class="b">B</div>
  <div class="c">C</div>
</div>
```

```css live-sample___element
.a,
.b,
.c {
  width: random(element-scoped, 10px, 200px);
  height: random(element-scoped, 10px, 200px);
  border-color: random-item(element-scoped, red, pink, coral, maroon, magenta);
  color: random-item(element-scoped, red, pink, coral, maroon, magenta);
}
```

In diesem Beispiel erhält jedes der Elemente `.a`, `.b` und `.c` jeweils denselben Wert für `width` und `height`; zwischen den Elementen unterscheiden sich die Werte jedoch. Auch Rahmen und Text haben innerhalb jedes Elements dieselbe Farbe, während sich die Farben der einzelnen Kästen unterscheiden.

{{EmbedLiveSample("Element", "100%", 300)}}

### Das Schlüsselwort `property-scoped`

Das Schlüsselwort `property-scoped` fügt dem Namen des Zufallswert-Caches den Eigenschaftsnamen hinzu. Wird es für mehrere Eigenschaften verwendet (z. B. `width` und `height`), erhält jede Eigenschaft einen anderen Zufallswert, aber jedes Element (z. B. `<div>`) verwendet dieselben Zufallswerte.

```css live-sample___property
.a,
.b,
.c {
  border: solid 10px;
  width: random(property-scoped, 10px, 200px);
  height: random(property-scoped, 10px, 200px);
  border-color: random-item(property-scoped, red, pink, coral, maroon, magenta);
  color: random-item(property-scoped, red, pink, coral, maroon, magenta);
}
```

In diesem Beispiel macht das Schlüsselwort `property-scoped` `.a`, `.b` und `.c` zu identischen Rechtecken: Jedes Element erhält dieselben Werte für `width`, `height`, `border-color` und `color`, während die Abmessungen und Farbwerte voneinander unabhängig sind.

{{EmbedLiveSample("Property", "100%", 300)}}

### Das Schlüsselwort `property-index-scoped`

Das Schlüsselwort `property-index-scoped` fügt dem Namen des Zufallswert-Caches den Eigenschaftsnamen und den Index der `random()`-Funktion unter allen Zufallsfunktionen im selben Eigenschaftswert hinzu. So erhalten mehrere Aufrufe innerhalb derselben Deklaration jeweils unterschiedliche Zufallswerte. `property-index-scoped` funktioniert wie `property-scoped`, stellt aber für jede Position innerhalb einer Kurzschreibweise einen anderen Seed bereit.

Das Schlüsselwort `property-index-scoped` ist bei Kurzschreibweisen nützlich, wenn jede Position einen eigenen gemeinsam genutzten Wert benötigt:

```css live-sample___both
.a,
.b,
.c {
  border-width: random(property-index-scoped, 5px, 40px)
    random(property-index-scoped, 5px, 40px)
    random(property-index-scoped, 5px, 40px)
    random(property-index-scoped, 5px, 40px);
  border-style: random-item(
      property-index-scoped,
      dotted,
      dashed,
      solid,
      double
    )
    random-item(property-index-scoped, dotted, dashed, solid, double)
    random-item(property-index-scoped, dotted, dashed, solid, double)
    random-item(property-index-scoped, dotted, dashed, solid, double);
  border-color: random-item(
      property-index-scoped,
      red,
      pink,
      coral,
      maroon,
      magenta
    )
    random-item(property-index-scoped, red, pink, coral, maroon, magenta)
    random-item(property-index-scoped, red, pink, coral, maroon, magenta)
    random-item(property-index-scoped, red, pink, coral, maroon, magenta);
}
```

```css hidden live-sample___auto live-sample___element live-sample___property live-sample___both live-sample___custom
.container {
  display: flex;
  gap: 1em;
}
div div {
  background-color: white;
  color: black;
  font-size: 3rem;
  padding: 1em;
  border: 5px solid green;
}

@layer no-support {
  @supports not (border-color: random-item(auto, red, blue)) {
    body::before {
      content: "Your browser doesn't support the random-item() function";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
      margin-bottom: 1rem;
    }
  }
}
```

Alle drei Elemente erhalten denselben oberen Rahmen, denselben rechten Rahmen und so weiter. Die vier Rahmen sind jedoch voneinander unabhängig.

{{EmbedLiveSample("both", "100%", 300)}}

### Benutzerdefinierte Kennungen

Der Seed kann auch ein {{cssxref("dashed-ident")}} sein. Damit wird ein benutzerdefinierter Name für den Schlüssel des Zufallswert-Caches festgelegt (z. B. `--my-random-key`). Wird die Kennung allein verwendet, nutzen alle Elemente und Eigenschaften mit derselben Kennung denselben zufälligen Basiswert. In Kombination mit einem `*-scoped`-Schlüsselwort bestimmt das Schlüsselwort, wie Werte gemeinsam genutzt werden.

Ein allein verwendetes `<dashed-ident>` stellt seinen Basiswert dokumentweit zur Verfügung: Jeder Aufruf einer Zufallsfunktion mit derselben Kennung erhält überall im Dokument dasselbe Ergebnis. Wenn Sie beispielsweise identische `random()`-Funktionen – mit demselben `--custom-name` sowie denselben Mindest- und Höchstwerten – für verschiedene Eigenschaften verwenden, geben alle Funktionen denselben Wert zurück. Verwenden Sie dasselbe `<dashed-ident>` in `random-item()`-Funktionen mit derselben Liste von Optionen, geben alle Funktionen dasselbe Element zurück.

```css live-sample___custom
.a,
.b,
.c {
  border-style: solid;
  width: random(--custom-name, 50px, 200px);
  height: random(--custom-name, 50px, 200px);
  border-width: calc(random(--custom-name, 50px, 200px) / 10);
  padding: calc(random(--custom-name, 50px, 200px) / 10);
  border-color: random-item(--custom-name, red, pink, coral, maroon, magenta);
  color: random-item(--custom-name, red, pink, coral, maroon, magenta);
}
```

Dadurch werden `.a`, `.b` und `.c` zu identischen Quadraten: Jeder Wert für `width` und `height` ergibt denselben Wert, Padding und Rahmen betragen jeweils `10%` dieses Werts, und {{cssxref("color")}} hat denselben Wert wie {{cssxref("border-color")}}.

{{EmbedLiveSample("Custom", "100%", 300)}}

## Formale Syntax

{{csssyntax}}

## Spezifikationen

{{Specifications}}

## Siehe auch

- {{cssxref("random()")}}
- {{cssxref("random-item()")}}
- Modul [CSS-Einheiten und -Werte](/de/docs/Web/CSS/Guides/Values_and_units)
- {{jsxref("Math.random()")}}
