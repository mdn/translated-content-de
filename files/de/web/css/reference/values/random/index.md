---
title: CSS-Funktion `random()`
short-title: random()
slug: Web/CSS/Reference/Values/random
l10n:
  sourceCommit: 8ccbb2a6a7f6df549f6e594c420051b3caa145e9
---

Die **CSS-Funktion `random()`** erzeugt einen Zufallswert innerhalb eines angegebenen Bereichs. Optional können die möglichen Werte auf Intervalle einer bestimmten Schrittweite beschränkt werden. Sie kann verwendet werden, wenn innerhalb eines Eigenschaftswerts ein {{CSSxRef("&lt;length&gt;")}}, {{CSSxRef("&lt;frequency&gt;")}}, {{cssxref("angle")}}, {{CSSxRef("&lt;time&gt;")}}, {{CSSxRef("&lt;resolution&gt;")}}, {{CSSxRef("&lt;percentage&gt;")}}, {{CSSxRef("&lt;number&gt;")}} oder {{CSSxRef("&lt;integer&gt;")}} angegeben wird.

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
  - : Steuert, welche `random()`-Funktionen im Dokument einen gemeinsamen Zufallsbasiswert, auch _Seed_ genannt, verwenden und welche unterschiedliche Werte erhalten.

- `<calc-sum>, <calc-sum>`
  - : Definieren den Mindest- beziehungsweise Höchstwert. Sie werden als `<number>`-, `<dimension>`- oder `<percentage>`-Werte oder als Berechnungen angegeben, deren Ergebnis einem dieser Typen entspricht. Beide Werte müssen sich zum selben [Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) auflösen lassen. Ist der Höchstwert kleiner als der Mindestwert, gibt die Funktion den ersten `<calc-sum>`-Wert zurück.

- `<calc-sum>` {{optional_inline}}
  - : Gibt eine Schrittweite an. Falls angegeben, ist der zurückgegebene Wert der Mindestwert oder der Mindestwert zuzüglich eines Vielfachen der Schrittweite, höchstens jedoch der Höchstwert. Der Wert muss denselben Datentyp wie der Mindest- und Höchstwert haben.

### Rückgabewert

Gibt einen zufälligen `<number>`-, `<dimension>`- oder `<percentage>`-Wert zwischen dem Mindest- und Höchstwert einschließlich dieser beiden Grenzen zurück. Der Rückgabewert hat denselben Typ wie die `<calc-sum>`-Parameter.

## Beschreibung

Die Funktion `random(SEED, MIN, MAX, STEP)` legt den Mindest- und Höchstwert sowie optional eine Schrittweite fest, ausgehend vom Mindestwert. Sie erzeugt ein zufälliges Ergebnis innerhalb des angegebenen Bereichs. Der Seed, ein [optionaler `<random-key>`-Parameter](#random-key), ermöglicht es, Zufallsbasiswerte zwischen verschiedenen Eigenschaften und Elementen gemeinsam zu verwenden oder voneinander zu unterscheiden.

Damit die Funktion gültig ist, müssen der angegebene Mindestwert, Höchstwert und die Schrittweite denselben Datentyp haben. Die Einheiten der zwei oder drei `<calc-sum>`-Parameter müssen nicht identisch sein. Sie müssen jedoch demselben Datentyp angehören, etwa {{cssxref("number")}}, {{cssxref("percentage")}}, {{cssxref("length")}}, {{cssxref("angle")}}, {{cssxref("time")}} oder {{cssxref("frequency")}}.

### Zufallsbasiswert

Der Zufallsbasiswert funktioniert wie ein {{Glossary("RNG", "Seed für die Zufallserzeugung")}}. Er ist ein Ausgangswert, aus dem das endgültige Zufallsergebnis erzeugt wird. Wenn zwei `random()`-Funktionen denselben Basiswert verwenden, ändern sich ihre Ergebnisse gemeinsam nach einem vorhersagbaren Muster. Bei unterschiedlichen Basiswerten sind ihre Ergebnisse vollständig voneinander unabhängig.

Der optionale erste Parameter `<random-key>` steuert, wie der Zufallsbasiswert gemeinsam verwendet wird. Er kann `auto`, ein Gültigkeitsbereichsschlüsselwort (`element-scoped`, `property-scoped` oder `property-index-scoped`), ein benutzerdefinierter {{cssxref("dashed-ident")}}, `fixed <number>` oder ein `<dashed-ident>` in Kombination mit einem Gültigkeitsbereichsschlüsselwort sein.

- `auto`
  - : Der Standardwert. Bewirkt, dass die Zufallsfunktion unabhängige Zufallswerte erzeugt. Der Name des Zufallscaches und damit das Ergebnis unterscheiden sich zwischen jeder `random()`-Instanz in einem Wert mit mehreren Komponenten, zwischen verschiedenen Eigenschaften und zwischen verschiedenen Elementen. Dies entspricht der Angabe von `element-scoped property-index-scoped`.
- `element-scoped`
  - : Fügt dem Namen des Zufallscaches eine elementspezifische Kennung hinzu. Wird dies auf mehrere Eigenschaften angewendet (z. B. `width` und `height`), verwenden beide Eigenschaften denselben Wert, aber jedes Element (z. B. `<div>`) erhält andere Zufallswerte.
- `property-scoped`
  - : Fügt dem Namen des Zufallscaches den Eigenschaftsnamen hinzu. Wird dies auf mehrere Eigenschaften angewendet (z. B. `width` und `height`), erhalten beide Eigenschaften unterschiedliche Zufallswerte, aber jedes Element (z. B. `<div>`) verwendet dieselben Zufallswerte.
- `property-index-scoped`
  - : Fügt dem Namen des Zufallscaches den Eigenschaftsnamen und den Index der `random()`-Funktion unter allen Zufallsfunktionen hinzu, die im selben Eigenschaftswert verwendet werden. Dadurch erhält jede Instanz innerhalb derselben Deklaration einen anderen Zufallswert.
- {{cssxref("dashed-ident")}}
  - : Ein benutzerdefinierter Name für den Schlüssel des Zufallscaches (z. B. `--my-random-key`). Wird er allein verwendet, nutzen alle Elemente und Eigenschaften mit derselben Kennung denselben Zufallsbasiswert. In Kombination mit einem `*-scoped`-Schlüsselwort bestimmt dieses Schlüsselwort, wie der Wert gemeinsam verwendet wird.
- `fixed <number>`
  - : Umgeht den Namen des Zufallscaches und verwendet `<number>` als Seed-Wert. Dieser liegt zwischen `0` und `1`, wobei 0 eingeschlossen und 1 ausgeschlossen ist.

#### Gültigkeitsbereichsschlüsselwörter

Allein verwendet steuern die Gültigkeitsbereichsschlüsselwörter die gemeinsame Verwendung ohne benutzerdefinierten Namen:

- `property-scoped` verwendet einen gemeinsamen Basiswert für alle Elemente, jeweils pro Eigenschaft.
- `element-scoped` gibt jedem Element einen eigenen Basiswert, jeweils pro Eigenschaft.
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

Mit `element-scoped` hätte jedes Element unabhängig ermittelte `width`- und `height`-Werte.

Das Schlüsselwort `property-index-scoped` ist bei Kurzschreibweisen nützlich, wenn für jede Position ein eigener gemeinsam verwendeter Wert benötigt wird:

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

Alle drei Elemente erhalten denselben oberen Abstand, denselben rechten Abstand und so weiter. Die vier Abstandswerte unterscheiden sich jedoch voneinander.

#### Benutzerdefinierte Namen

Ein allein verwendeter `<dashed-ident>` (z. B. `--custom-name`) teilt seinen Basiswert global: Jeder `random()`-Aufruf im Dokument mit derselben Kennung erhält dasselbe Ergebnis. Dadurch werden `.a`, `.b` und `.c` zu identischen Quadraten, da jeder `width`- und `height`-Wert zum selben Wert aufgelöst wird:

```css
.a,
.b,
.c {
  width: random(--custom-name, 10px, 200px);
  height: random(--custom-name, 10px, 200px);
}
```

Kombinieren Sie einen `<dashed-ident>` mit einem Gültigkeitsbereichsschlüsselwort, um diese gemeinsame Verwendung einzuschränken. Mit `property-scoped` bleibt der Wert elementübergreifend gleich, wird aber nach Eigenschaft unterschieden:

```css
.a,
.b,
.c {
  width: random(--custom-name property-scoped, 10px, 200px);
  height: random(--custom-name property-scoped, 10px, 200px);
}
```

Mit `element-scoped` bleiben dagegen `width` und `height` innerhalb jedes Elements miteinander verknüpft, während jedes Element einen eigenen Wert erhält. So werden `.a`, `.b` und `.c` zu Quadraten unterschiedlicher Größe:

```css
.a,
.b,
.c {
  width: random(--custom-name element-scoped, 10px, 200px);
  height: random(--custom-name element-scoped, 10px, 200px);
}
```

#### Automatisches Verhalten

Wird der erste Parameter weggelassen oder ausdrücklich auf `auto` gesetzt, wird aus dem Eigenschaftsnamen und der Position automatisch eine Kennung erzeugt. Dieses Verhalten kann dazu führen, dass Zufallsbasiswerte unerwartet gemeinsam verwendet werden.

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

Wenn für `<random-key>` der Standardwert gilt oder ausdrücklich `auto` angegeben wird, erzeugt der User Agent nach festen Regeln auf Grundlage des Eigenschaftsnamens und der Reihenfolge automatisch einen Seed-Namen, auch _Kennung für die gemeinsame Verwendung erzeugter Werte_ genannt. Deshalb können `random()`-Funktionen denselben Seed-Namen und damit denselben Zufallsbasiswert erhalten. In diesem Beispiel ist die erzeugte Kennung für die `random()`-Funktion im `width`-Eigenschaftswert bei `.foo` und `.foo:hover` gleich. Der Wert ändert sich daher zwischen den Zuständen nicht. Ebenso haben die jeweils ersten beiden `random()`-Funktionen in beiden `margin`-Deklarationen dieselbe erzeugte Kennung. Das bedeutet, dass sich die ersten beiden Werte der `margin`-Kurzschreibweise beim Darüberfahren mit der Maus nicht ändern: Der obere und rechte Abstand von `bar` bleiben gleich, während der untere und linke Abstand unabhängige Zufallswerte erhalten. Um für jede `random()`-Funktion einen unabhängigen Wert zu erhalten, geben Sie jeweils einen eindeutigen {{cssxref("dashed-ident")}} an.

### Benutzerdefinierte Eigenschaften

Wie bei allen CSS-Funktionen bleibt der Wert eine Funktion, wenn `random()` im Wert einer benutzerdefinierten Eigenschaft enthalten ist. Er verhält sich wie eine Textersetzung und speichert keinen einzelnen Rückgabewert.

```css
--random-size: random(1px, 100px);
```

In diesem Beispiel „speichert“ die benutzerdefinierte Eigenschaft `--random-size` das zufällig erzeugte Ergebnis nicht. Beim Parsen von `var(--random-size)` wird der Ausdruck faktisch durch `random(1px, 100px)` ersetzt. Somit entsteht bei jeder Verwendung ein neuer `random()`-Funktionsaufruf mit einem eigenen Basiswert, der vom jeweiligen Kontext abhängt.

Anders verhält es sich, wenn `random()` bei der Registrierung einer benutzerdefinierten Eigenschaft mit {{cssxref("@property")}} verwendet wird. Registrierte benutzerdefinierte Eigenschaften berechnen Zufallswerte und speichern sie.

Da `--defaultSize` im folgenden Beispiel registriert ist, werden `.a`, `.b` und `.c` zu gleich großen Quadraten. Ihre Farben sind jedoch zufällig, da `--random-angle` nicht registriert wurde:

```css
@property --defaultSize {
  syntax: "<length> | <percentage>";
  inherits: true;
  initial-value: random(100px, 200px);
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

Da `random()` einen unbekannten Wert innerhalb eines Bereichs erzeugen kann, haben Sie keine vollständige Kontrolle über das Ergebnis. Dies kann zu Ergebnissen führen, die nicht barrierefrei sind. Wenn Sie beispielsweise mit `random()` eine Textfarbe erzeugen, kann deren Kontrast zum Hintergrund zu gering sein. Berücksichtigen Sie daher den Kontext, in dem Sie `random()` verwenden, und stellen Sie sicher, dass die Ergebnisse stets barrierefrei sind.

## Beispiele

### Grundlegende Verwendung

In diesem Beispiel erzeugen wir zufällige Farben für einige runde Abzeichen, um die grundlegende Verwendung der Funktion `random()` zu demonstrieren.

#### HTML

Wir fügen fünf Abzeichen ein, eines mit der Klasse `desaturated` und zwei mit der Klasse `unique`.

```html
<div class="badge"></div>
<div class="badge"></div>
<div class="badge desaturated"></div>
<div class="badge unique"></div>
<div class="badge unique"></div>
```

#### CSS

Wir stellen die fünf Abzeichen als Kreise dar. Innerhalb einer {{cssxref("color_value/hsl()")}}-Farbfunktion verwenden wir `random()`, um den {{cssxref("angle")}} des {{cssxref("hue")}} festzulegen. Wir setzen `property-scoped`, damit das Standardabzeichen und das Abzeichen mit `desaturated` denselben Zufallsbasiswert verwenden. Letzteres erhält dadurch eine weniger gesättigte Variante desselben {{cssxref("hue")}}. Für die Abzeichen mit `unique` überschreiben wir diese Einstellung: Indem wir für den Parameter zur gemeinsamen Verwendung des Basiswerts den Standardwert `auto` gelten lassen, erhalten sie jeweils einen unabhängigen zufälligen `hue`.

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

### Gemeinsame Verwendung von Zufallswerten durch verschiedene Eigenschaften

In diesem Beispiel erstellen wir einen sternenübersäten Hintergrund. Damit zeigen wir, wie sich ein `<dashed-ident>` mit `element-scoped` kombinieren lässt, sodass Eigenschaften innerhalb eines einzelnen Elements denselben Zufallsbasiswert verwenden, verschiedene Elemente jedoch nicht.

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

Alle Partikel haben dieselben Stile. Für die Werte von {{cssxref("height")}}, {{cssxref("width")}}, {{cssxref("top")}} und {{cssxref("left")}} verwenden wir `random()`, um Größe und Position jedes Partikels zufällig festzulegen. Für `height` und `width` kombinieren wir einen `<dashed-ident>` mit `element-scoped`. So ist jeder Partikel ein Kreis (seine Höhe entspricht seiner Breite), seine Größe wird jedoch unabhängig von den anderen festgelegt. Bei `top` und `left` bleibt es beim Standardwert `auto`, sodass die Position auf jeder Achse unabhängig bestimmt wird.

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
