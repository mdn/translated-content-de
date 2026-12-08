---
title: CSS-Funktion `random()`
short-title: random()
slug: Web/CSS/Reference/Values/random
l10n:
  sourceCommit: 06a95119a227e3359291881df04b52fe97774f75
---

Die [CSS](/de/docs/Web/CSS)-[Funktion](/de/docs/Web/CSS/Reference/Values/Functions) **`random()`** erzeugt einen zufälligen Wert innerhalb eines angegebenen Bereichs. Optional können die möglichen Werte auf Intervalle einer bestimmten Schrittweite innerhalb dieses Bereichs begrenzt werden. Sie kann verwendet werden, wenn innerhalb eines Eigenschaftswerts ein {{CSSxRef("&lt;length&gt;")}}, {{CSSxRef("&lt;frequency&gt;")}}, {{cssxref("angle")}}, {{CSSxRef("&lt;time&gt;")}}, {{CSSxRef("&lt;resolution&gt;")}}, {{CSSxRef("&lt;percentage&gt;")}}, {{CSSxRef("&lt;number&gt;")}} oder {{CSSxRef("&lt;integer&gt;")}} angegeben wird.

{{InteractiveExample("CSS Demo: random()")}}

```html interactive-example
<div class="box"></div>
```

```css interactive-example
.box {
  rotate: random(property-scoped, 0deg, 360deg);
  width: random(property-scoped, 50px, 300px);
  background-color: hsl(random(property-scoped, 0, 360) 50% 50%);
  height: random(property-scoped, 50px, 300px);
}

@supports not (order: random(1, 2)) {
  body::before {
    content: "Your browser doesn't support the random() function.";
  }
}
```

## Syntax

```css
/* Basic usage */
random(0, 100)
random(10px, 500px)
random(0deg, 360deg)

/* With step interval */
random(0, 100, 10)
random(0rad, 1turn, 30deg)

/* With <random-key> */
random(auto, 0, 360)
random(element-scoped, 0s, 5s)
random(property-scoped, 0s, 5s)
random(property-index-scoped, 0s, 5s)
random(--unique-base, 400px, 100px)
random(fixed 0.5, 1em, 40vw)
random(--unique-base property-scoped, 100dpi, 300dpi)

/* With <random-key> and step interval */
random(property-scoped, 0deg, 360deg, 45deg)
random(--my-base, 1em, 3rem, 2px)
```

### Parameter

Die Funktion `random(seed, min, max, step)` akzeptiert zwei bis vier durch Kommas getrennte Ausdrücke als Parameter.

- {{cssxref("random-key")}} {{optional_inline}}
  - : Steuert, welche `random()`-Funktionen im Dokument einen gemeinsamen zufälligen Ausgangswert, einen _Seed_, verwenden und welche unterschiedliche Werte erhalten.

- `<calc-sum>, <calc-sum>`
  - : Definiert den Mindest- beziehungsweise Höchstwert. Diese werden als Werte vom Typ `<number>`, `<dimension>` oder `<percentage>` oder als Berechnungen angegeben, deren Ergebnis einem dieser Typen entspricht. Beide Werte müssen sich zu demselben [Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) auflösen lassen. Ist der Höchstwert kleiner als der Mindestwert, gibt die Funktion den ersten `<calc-sum>`-Wert zurück.

- `<calc-sum>` {{optional_inline}}
  - : Gibt eine Schrittweite an. Wenn sie angegeben ist, entspricht der zurückgegebene Wert entweder dem Mindestwert oder dem Mindestwert zuzüglich eines Vielfachen der Schrittweite, ohne den Höchstwert zu überschreiten. Der Datentyp muss mit dem des Mindest- und Höchstwerts übereinstimmen.

### Rückgabewert

Gibt einen zufälligen Wert vom Typ `<number>`, `<dimension>` oder `<percentage>` zwischen dem Mindest- und Höchstwert einschließlich dieser Grenzen zurück. Der Typ entspricht dem der `<calc-sum>`-Parameter.

## Beschreibung

Die Funktion `random(SEED, MIN, MAX, STEP)` legt den Mindest- und Höchstwert sowie optional eine Schrittweite fest, ausgehend vom Mindestwert. Sie erzeugt ein zufälliges Ergebnis innerhalb des angegebenen Bereichs. Mit dem Seed, einem [optionalen `<random-key>`-Parameter](#random-key), lässt sich steuern, ob verschiedene Eigenschaften und Elemente gemeinsame oder unterschiedliche zufällige Ausgangswerte verwenden.

Damit die Funktion gültig ist, müssen Mindestwert, Höchstwert und Schrittweite denselben Datentyp haben. Die Einheiten der zwei oder drei `<calc-sum>`-Parameter müssen nicht identisch sein. Sie müssen jedoch zum selben Datentyp gehören, beispielsweise {{cssxref("number")}}, {{cssxref("percentage")}}, {{cssxref("length")}}, {{cssxref("angle")}}, {{cssxref("time")}} oder {{cssxref("frequency")}}.

### Zufälliger Ausgangswert

Der zufällige Ausgangswert funktioniert wie ein {{Glossary("RNG", "Seed für die Zufallszahlengenerierung")}}. Er ist ein Startwert, aus dem das endgültige zufällige Ergebnis erzeugt wird. Wenn zwei `random()`-Funktionen denselben Ausgangswert verwenden, variieren ihre Ergebnisse gemeinsam nach einem vorhersehbaren Muster. Bei unterschiedlichen Ausgangswerten sind ihre Ergebnisse vollständig unabhängig voneinander.

Der optionale erste Parameter `<random-key>` steuert, wie der zufällige Ausgangswert gemeinsam verwendet wird. Er kann `auto`, ein Schlüsselwort für den Geltungsbereich (`element-scoped`, `property-scoped` oder `property-index-scoped`), ein benutzerdefiniertes {{cssxref("dashed-ident")}}, `fixed <number>` oder ein `<dashed-ident>` in Kombination mit einem Schlüsselwort für den Geltungsbereich sein.

- `auto`
  - : Der Standardwert. Bewirkt, dass die Zufallsfunktion unabhängige zufällige Werte erzeugt. Der Name des Zufallswert-Caches und damit das Ergebnis unterscheidet sich zwischen jeder `random()`-Instanz in einem Wert mit mehreren Komponenten, zwischen verschiedenen Eigenschaften und zwischen verschiedenen Elementen. Dies entspricht der Angabe von `element-scoped property-index-scoped`.
- `element-scoped`
  - : Fügt dem Namen des Zufallswert-Caches eine elementspezifische Kennung hinzu. Wird es auf mehrere Eigenschaften angewendet (z. B. `width` und `height`), verwenden beide Eigenschaften denselben Wert, aber jedes Element (z. B. `<div>`) erhält andere zufällige Werte.
- `property-scoped`
  - : Fügt dem Namen des Zufallswert-Caches den Eigenschaftsnamen hinzu. Wird es auf mehrere Eigenschaften angewendet (z. B. `width` und `height`), erhalten beide Eigenschaften unterschiedliche zufällige Werte, während jedes Element (z. B. `<div>`) dieselben zufälligen Werte verwendet.
- `property-index-scoped`
  - : Fügt dem Namen des Zufallswert-Caches den Eigenschaftsnamen und den Index der `random()`-Funktion unter allen Zufallsfunktionen hinzu, die im selben Eigenschaftswert verwendet werden. Dadurch erhält jede Instanz in derselben Deklaration einen anderen zufälligen Wert.
- {{cssxref("dashed-ident")}}
  - : Ein benutzerdefinierter Name für den Schlüssel des Zufallswert-Caches (z. B. `--my-random-key`). Alle Elemente und Eigenschaften, die dieselbe Kennung verwenden, teilen sich denselben zufälligen Ausgangswert, wenn der Name allein verwendet wird. In Kombination mit einem `*-scoped`-Schlüsselwort bestimmt dieses Schlüsselwort, wie der Wert gemeinsam verwendet wird.
- `fixed <number>`
  - : Umgeht den Namen des Zufallswert-Caches und verwendet `<number>` als Seed-Wert. Dieser liegt zwischen `0` und `1`, wobei 0 eingeschlossen und 1 ausgeschlossen ist.

#### Schlüsselwörter für den Geltungsbereich

Allein verwendet steuern die Schlüsselwörter für den Geltungsbereich, welche Werte ohne benutzerdefinierten Namen gemeinsam verwendet werden:

- `property-scoped` verwendet pro Eigenschaft denselben Ausgangswert für alle Elemente.
- `element-scoped` gibt jedem Element pro Eigenschaft einen eigenen Ausgangswert.
- `property-index-scoped` funktioniert wie `property-scoped`, unterscheidet `random()`-Aufrufe aber zusätzlich anhand ihrer Position innerhalb einer Kurzschreibweise.

Das Schlüsselwort `property-scoped` macht `.a`, `.b` und `.c` zu identischen Rechtecken, da jedes Element denselben `width`-Wert und denselben `height`-Wert erhält:

```css
.a,
.b,
.c {
  width: random(property-scoped, 10px, 200px);
  height: random(property-scoped, 10px, 200px);
}
```

Mit `element-scoped` erhielte jedes Element eigene, unabhängig bestimmte Werte für `width` und `height`.

Das Schlüsselwort `property-index-scoped` ist bei Kurzschreibweisen nützlich, wenn jede Position einen eigenen gemeinsam verwendeten Wert benötigt:

```css
.a,
.b,
.c {
  margin: random(property-index-scoped, 5px, 40px)
    random(property-index-scoped, 5px, 40px)
    random(property-index-scoped, 5px, 40px)
    random(property-index-scoped, 5px, 40px);
}
```

Alle drei Elemente erhalten denselben oberen Außenabstand, denselben rechten Außenabstand und so weiter. Die vier Außenabstandswerte unterscheiden sich jedoch voneinander.

#### Benutzerdefinierte Namen

Ein allein verwendetes `<dashed-ident>` (z. B. `--custom-name`) gibt seinen Ausgangswert global weiter: Jeder `random()`-Aufruf im Dokument mit derselben Kennung erhält dasselbe Ergebnis. Dadurch werden `.a`, `.b` und `.c` zu identischen Quadraten, da jeder Wert für `width` und `height` zum selben Wert aufgelöst wird:

```css
.a,
.b,
.c {
  width: random(--custom-name, 10px, 200px);
  height: random(--custom-name, 10px, 200px);
}
```

Kombinieren Sie ein `<dashed-ident>` mit einem Schlüsselwort für den Geltungsbereich, um diese gemeinsame Verwendung einzuschränken. `property-scoped` behält die globale Verwendung über alle Elemente hinweg bei, unterscheidet aber nach Eigenschaft:

```css
.a,
.b,
.c {
  width: random(--custom-name property-scoped, 10px, 200px);
  height: random(--custom-name property-scoped, 10px, 200px);
}
```

`element-scoped` verknüpft dagegen `width` und `height` innerhalb jedes Elements, gibt aber jedem Element einen eigenen Wert. So werden `.a`, `.b` und `.c` zu Quadraten unterschiedlicher Größe:

```css
.a,
.b,
.c {
  width: random(--custom-name element-scoped, 10px, 200px);
  height: random(--custom-name element-scoped, 10px, 200px);
}
```

#### Automatisches Verhalten

Wenn der erste Parameter weggelassen oder ausdrücklich auf `auto` gesetzt wird, wird automatisch eine Kennung aus dem Eigenschaftsnamen und der Position erzeugt. Dieses Verhalten kann dazu führen, dass zufällige Ausgangswerte unerwartet gemeinsam verwendet werden.

```css
.foo {
  width: random(100px, 200px);
}
.foo:hover {
  width: random(100px, 200px);
}
.bar {
  margin: random(1px, 100px) random(1px, 100px);
}
.bar:hover {
  margin: random(1px, 100px) random(1px, 100px) random(1px, 100px)
    random(1px, 100px);
}
```

Wenn `<random-key>` den Standardwert hat oder ausdrücklich auf `auto` gesetzt wird, erzeugt der User Agent nach einheitlichen Regeln anhand des Eigenschaftsnamens und der Reihenfolge automatisch einen Seed-Namen, auch _Kennung für die gemeinsame Verwendung erzeugter Werte_ genannt. Deshalb können `random()`-Funktionen denselben Seed-Namen und somit denselben zufälligen Ausgangswert erhalten. In diesem Beispiel ist die Kennung für die `random()`-Funktion im Wert der Eigenschaft `width` bei `.foo` und `.foo:hover` identisch. Der Wert ändert sich daher zwischen diesen Zuständen nicht. Ebenso haben die ersten beiden `random()`-Funktionen in beiden `margin`-Deklarationen jeweils dieselbe Kennung. Das bedeutet, dass die ersten beiden Werte der Kurzschreibweise `margin` beim Darüberfahren mit der Maus unverändert bleiben: Bei `bar` bleiben der obere und rechte Außenabstand gleich, während der untere und linke Außenabstand unabhängige zufällige Werte erhalten. Um für jede `random()`-Funktion einen unabhängigen Wert zu erhalten, geben Sie jeweils ein eindeutiges {{cssxref("dashed-ident")}} an.

### Benutzerdefinierte Eigenschaften

Wie bei allen CSS-Funktionen bleibt der Wert einer benutzerdefinierten Eigenschaft, die eine `random()`-Funktion enthält, eine Funktion. Er verhält sich wie eine Textersetzung und speichert keinen einzelnen Rückgabewert.

```css
--random-size: random(1px, 100px);
```

In diesem Beispiel „speichert“ die benutzerdefinierte Eigenschaft `--random-size` das zufällig erzeugte Ergebnis nicht. Beim Parsen von `var(--random-size)` wird der Ausdruck praktisch durch `random(1px, 100px)` ersetzt. Jede Verwendung erzeugt somit einen neuen `random()`-Funktionsaufruf mit einem eigenen Ausgangswert, der vom jeweiligen Kontext abhängt.

Anders verhält es sich, wenn `random()` beim Registrieren einer benutzerdefinierten Eigenschaft mit {{cssxref("@property")}} verwendet wird. Registrierte benutzerdefinierte Eigenschaften berechnen zufällige Werte und speichern sie.

> [!NOTE]
> Da der Deskriptor [`initial-value`](/de/docs/Web/CSS/Reference/At-rules/@property/initial-value) einen {{Glossary("computationally_independent", "rechnerisch unabhängigen")}} Wert enthalten muss, muss eine darin verwendete `random()`-Funktion entweder ein {{cssxref("dashed-ident")}} oder `fixed <number>` als `<random-key>` verwenden. Ein Beispiel finden Sie unter [Einen Anfangswert mit `random()` festlegen](/de/docs/Web/CSS/Reference/At-rules/@property/initial-value#setting_an_initial_value_using_random).

Da `--defaultSize` in diesem Beispiel registriert ist, werden `.a`, `.b` und `.c` zu gleich großen Quadraten. Ihre Farben sind jedoch zufällig, da `--random-angle` nicht registriert wurde:

```css
@property --defaultSize {
  syntax: "<length> | <percentage>";
  inherits: true;
  initial-value: random(--my-key, 100px, 200px);
}
:root {
  --random-angle: random(0deg, 360deg);
}
.a,
.b,
.c {
  background-color: hsl(var(--random-angle) 100% 50%);
  height: var(--defaultSize);
  width: var(--defaultSize);
}
```

## Formale Syntax

{{CSSSyntax}}

## Barrierefreiheit

Da `random()` einen unbekannten Wert innerhalb eines Bereichs erzeugen kann, haben Sie keine vollständige Kontrolle über das Ergebnis. Das kann zu nicht barrierefreien Ergebnissen führen. Wenn Sie beispielsweise mit `random()` eine Textfarbe erzeugen, könnte deren Kontrast zum Hintergrund zu gering sein. Berücksichtigen Sie daher den Kontext, in dem `random()` verwendet wird, und stellen Sie sicher, dass die Ergebnisse immer barrierefrei sind.

## Beispiele

### Grundlegende Verwendung

In diesem Beispiel erzeugen wir zufällige Farben für einige runde Abzeichen, um die grundlegende Verwendung der Funktion `random()` zu demonstrieren.

#### HTML

Wir fügen fünf Abzeichen ein: eines mit der Klasse `desaturated` und zwei mit der Klasse `unique`.

```html
<div class="badge"></div>
<div class="badge"></div>
<div class="badge desaturated"></div>
<div class="badge unique"></div>
<div class="badge unique"></div>
```

#### CSS

Wir stellen die fünf Abzeichen als Kreise dar. Innerhalb der Farbfunktion {{cssxref("color_value/hsl()")}} verwenden wir `random()`, um den {{cssxref("angle")}} des {{cssxref("hue")}} festzulegen. Mit `property-scoped` sorgen wir dafür, dass das standardmäßige `badge` und das Abzeichen mit `desaturated` denselben zufälligen Ausgangswert verwenden. Letzteres ist dadurch eine weniger gesättigte Variante desselben {{cssxref("hue")}}. Anschließend überschreiben wir dies für die Abzeichen mit `unique`: Indem wir für den Parameter zur gemeinsamen Verwendung des Ausgangswerts den Standardwert `auto` beibehalten, erhalten sie einen wirklich zufälligen `hue`.

```css
.badge {
  display: inline-block;
  width: 5em;
  aspect-ratio: 1/1;
  border-radius: 50%;
  background: hsl(random(property-scoped, 0, 360) 50% 50%);
}
.badge.desaturated {
  background: hsl(random(property-scoped, 0, 360) 10% 50%);
}
.badge.unique {
  background: hsl(random(0, 360) 50% 50%);
}
```

```css hidden
@supports not (order: random(1, 2)) {
  body::before {
    content: "Your browser doesn't support the random() function.";
    background-color: wheat;
    display: block;
    text-align: center;
    padding: 1rem 0;
  }
}
```

#### Ergebnis

{{EmbedLiveSample('basic_usage', '100%', '300px')}}

### Gemeinsame Verwendung zufälliger Werte zwischen Eigenschaften

In diesem Beispiel erstellen wir einen sternenartigen Hintergrund. Daran zeigen wir, wie sich ein `<dashed-ident>` mit `element-scoped` kombinieren lässt, um innerhalb jedes einzelnen Elements einen zufälligen Ausgangswert für mehrere Eigenschaften zu verwenden, ohne ihn zwischen Elementen zu teilen.

#### HTML

Wir fügen fünf Partikel ein, die alle denselben Klassennamen haben.

```html
<div class="particle"></div>
<div class="particle"></div>
<div class="particle"></div>
<div class="particle"></div>
<div class="particle"></div>
```

#### CSS

Alle Partikel haben dieselben Styles. Wir verwenden `random()` für die Werte der Eigenschaften {{cssxref("height")}}, {{cssxref("width")}}, {{cssxref("top")}} und {{cssxref("left")}}, um Größe und Position jedes Partikels zufällig festzulegen. Für `height` und `width` kombinieren wir ein `<dashed-ident>` mit `element-scoped`. Dadurch ist jedes Partikel ein Kreis (seine Höhe entspricht seiner Breite), dessen Größe unabhängig von den anderen bestimmt wird. Für `top` und `left` bleibt der Standardwert `auto` bestehen, sodass jede Achse unabhängig positioniert wird.

```css
body {
  background: black;
}

.particle {
  border-radius: 50%;
  background: white;
  position: fixed;
  width: random(--particle-size element-scoped, 0.25em, 1em);
  height: random(--particle-size element-scoped, 0.25em, 1em);
  top: random(0%, 100%);
  left: random(0%, 100%);
  animation: move 1s alternate-reverse infinite;
}
```

```css hidden
@supports not (order: random(1, 2)) {
  body::before {
    content: "Your browser doesn't support the random() function.";
    color: white;
    display: block;
    text-align: center;
    padding: 1rem 0;
  }
}
```

#### Ergebnis

{{EmbedLiveSample('Random value sharing between properties', '100%', '300px')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("random-item()")}}
- {{cssxref("random-key")}}
- {{cssxref("calc()")}}
- Modul [CSS-Einheiten und -Werte](/de/docs/Web/CSS/Guides/Values_and_units)
- {{jsxref("Math.random()")}}
- [Rolling the Dice with CSS random()](https://webkit.org/blog/17285/rolling-the-dice-with-css-random/) auf webkit.org (2025)
- [CSS Almanac: random()](https://css-tricks.com/almanac/functions/r/random/) auf CSS-Tricks.com
