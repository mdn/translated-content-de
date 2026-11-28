---
title: CSS-Typ `<random-key>`
short-title: <random-key>
slug: Web/CSS/Reference/Values/random-key
l10n:
  sourceCommit: bbbce8b9761fb821c0688f0e40a4673b52bc3648
---

Der **`<random-key>`**-[CSS](/de/docs/Web/CSS)-[Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) repräsentiert einen Seed-Wert, der steuert, welche Zufallsbasiswerte oder _Seeds_ innerhalb eines Dokuments gemeinsam verwendet werden.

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
  - : Gibt an, dass dem Namen des Zufallscaches ein elementspezifischer Bezeichner hinzugefügt wird.

- `property-scoped`
  - : Gibt an, dass dem Namen des Zufallscaches ein eigenschaftsspezifischer Bezeichner hinzugefügt wird.

- `property-index-scoped`
  - : Gibt an, dass dem Namen des Zufallscaches der Eigenschaftsname und der Index der enthaltenden Funktion hinzugefügt werden.

- {{cssxref("dashed-ident")}}
  - : Gibt einen benutzerdefinierten Namen für den Schlüssel des Zufallscaches an, der von allen Elementen und Eigenschaften mit demselben Bezeichner gemeinsam verwendet wird. Wird er mit einem `*-scoped`-Schlüsselwort kombiniert, bestimmt das Schlüsselwort, wie die Werte gemeinsam verwendet werden.

- `fixed <number>`
  - : Gibt den Wert des Seeds als Zahl zwischen `0` und `1` an, wobei `0` eingeschlossen und `1` ausgeschlossen ist.

## Beschreibung

Der Datentyp `<random-key>` stellt einen Seed-Wert bereit, der steuert, welche Zufallsfunktionen in einem Dokument einen Seed-Wert gemeinsam verwenden und welche unterschiedliche Werte erhalten.

Zufallsbasiswerte funktionieren wie {{Glossary("RNG", "Seeds für Zufallszahlen")}}. Sie sind Ausgangszahlen, mit denen zufällige Ergebnisse erzeugt werden. Wenn mehrere Funktionen denselben Seed verwenden, variieren ihre Ergebnisse gemeinsam nach einem vorhersehbaren Muster. Haben sie unterschiedliche Basiswerte, sind ihre Ergebnisse vollständig voneinander unabhängig.

Der Datentyp `<random-key>` wird als Parameter in Zufallsfunktionen verwendet, um zu steuern, wie Zufallsbasiswerte gemeinsam verwendet werden. Als Wert sind `auto`, ein Schlüsselwort für den Geltungsbereich (`element-scoped`, `property-scoped` oder `property-index-scoped`), ein benutzerdefinierter {{cssxref("dashed-ident")}}, `fixed <number>` oder ein `<dashed-ident>` in Kombination mit einem Schlüsselwort für den Geltungsbereich möglich.

### Das Schlüsselwort `auto`

Der Wert `auto` ist der Standardwert. Er bewirkt, dass sich die Namen und Ergebnisse des Zufallscaches zwischen allen `random()`-Instanzen in einem Wert mit mehreren Komponenten, zwischen verschiedenen Eigenschaften und zwischen verschiedenen Elementen unterscheiden. Dies entspricht der Angabe von `element-scoped property-index-scoped`.

Wenn `<random-key>` auf `auto` gesetzt oder weggelassen wird (wodurch standardmäßig `auto` gilt), erzeugt der User Agent nach festen Regeln anhand des Eigenschaftsnamens und der Reihenfolge automatisch einen Seed-Namen, auch _generierter Bezeichner für gemeinsam verwendete Werte_ genannt. Dadurch können Zufallsbasiswerte gemeinsam verwendet werden. Mehrere Zufallsfunktionen können denselben Seed-Namen und damit denselben Zufallsbasiswert erhalten.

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

In diesem Beispiel erhalten die Elemente `.a`, `.b` und `.c` jeweils unabhängige Werte für jede Eigenschaft. Auch die Eigenschaften sind voneinander unabhängig.

{{EmbedLiveSample("Auto", "100%", 300)}}

### Das Schlüsselwort `element-scoped`

Das Schlüsselwort `element-scoped` gibt jedem Element pro Eigenschaft einen eigenen Basiswert. Dieser Parameter fügt dem Namen des Zufallscaches einen elementspezifischen Bezeichner hinzu. Wird er auf mehrere Eigenschaften angewendet (z. B. `width` und `height`), verwenden beide Eigenschaften denselben Wert, während jedes Element (z. B. `<div>`) andere Zufallswerte erhält.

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

In diesem Beispiel erhält jedes der Elemente `.a`, `.b` und `.c` für `width` und `height` denselben Wert; zwischen den Elementen unterscheiden sich die Werte jedoch. Der Rahmen hat jeweils dieselbe Farbe wie der Text, aber die Farben unterscheiden sich von Box zu Box.

{{EmbedLiveSample("Element", "100%", 300)}}

### Das Schlüsselwort `property-scoped`

Das Schlüsselwort `property-scoped` fügt dem Namen des Zufallscaches den Eigenschaftsnamen hinzu. Wird es auf mehrere Eigenschaften angewendet (z. B. `width` und `height`), erhält jede Eigenschaft einen anderen Zufallswert, aber jedes Element (z. B. `<div>`) verwendet dieselben Zufallswerte.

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

In diesem Beispiel macht das Schlüsselwort `property-scoped` `.a`, `.b` und `.c` zu identischen Rechtecken: Jedes Element erhält dieselben Werte für `width`, `height`, `border-color` und `color`, während die Werte für Abmessungen und Farben voneinander unabhängig sind.

{{EmbedLiveSample("Property", "100%", 300)}}

### Das Schlüsselwort `property-index-scoped`

Das Schlüsselwort `property-index-scoped` fügt dem Namen des Zufallscaches den Eigenschaftsnamen und den Index der `random()`-Funktion unter allen Zufallsfunktionen hinzu, die im selben Eigenschaftswert verwendet werden. So erhält jede Instanz innerhalb derselben Deklaration einen anderen Zufallswert. Das Schlüsselwort `property-index-scoped` funktioniert wie `property-scoped`, stellt aber für jede Position innerhalb einer Kurzschreibweise-Eigenschaft einen anderen Seed bereit.

Das Schlüsselwort `property-index-scoped` ist bei Kurzschreibweisen nützlich, wenn jede Position einen eigenen gemeinsam verwendeten Wert benötigt:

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

### Benutzerdefinierte Bezeichner

Der Seed kann auch ein {{cssxref("dashed-ident")}} sein. Damit wird ein benutzerdefinierter Name für den Schlüssel des Zufallscaches angegeben (z. B. `--my-random-key`). Wird er allein verwendet, nutzen alle Elemente und Eigenschaften mit demselben Bezeichner denselben Zufallsbasiswert. In Kombination mit einem `*-scoped`-Schlüsselwort bestimmt das Schlüsselwort, wie die Werte gemeinsam verwendet werden.

Allein verwendet, stellt `<dashed-ident>` seinen Basiswert global bereit: Jeder Aufruf einer Zufallsfunktion mit demselben Bezeichner an beliebiger Stelle im Dokument erhält dasselbe Ergebnis. Wenn Sie beispielsweise identische `random()`-Funktionen – mit demselben `--custom-name` sowie denselben Minimal- und Maximalwerten – für verschiedene Eigenschaften verwenden, geben alle Funktionen dieselben Werte zurück. Ebenso geben alle `random-item()`-Funktionen dasselbe Element zurück, wenn sie denselben `<dashed-ident>` und dieselbe Optionsliste verwenden.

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

Dadurch werden `.a`, `.b` und `.c` zu identischen Quadraten: Jeder Wert für `width` und `height` wird zum selben Wert aufgelöst, Padding und Rahmen betragen jeweils `10%` dieses Werts, und {{cssxref("color")}} hat denselben Wert wie {{cssxref("border-color")}}.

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
