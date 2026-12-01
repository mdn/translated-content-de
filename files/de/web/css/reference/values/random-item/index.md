---
title: CSS-Funktion `random-item()`
short-title: random-item()
slug: Web/CSS/Reference/Values/random-item
l10n:
  sourceCommit: 8ccbb2a6a7f6df549f6e594c420051b3caa145e9
---

Die [CSS](/de/docs/Web/CSS)-[Funktion](/de/docs/Web/CSS/Reference/Values/Functions) **`random-item()`** wählt zufällig einen Wert aus einer Liste aus und verwendet ihn als Eigenschaftswert.

{{InteractiveExample("CSS Demo: random-item()")}}

```html interactive-example
<div class="box"></div>
<div class="box"></div>
<div class="box"></div>
<div class="box"></div>
```

```css interactive-example
body {
  display: flex;
  gap: 1rem;
}

.box {
  width: 60px;
  height: 60px;
  background-color: random-item(
    auto,
    tomato,
    gold,
    mediumseagreen,
    royalblue,
    orchid
  );
}

@supports not (color: random-item(auto, red, blue)) {
  body::before {
    content: "Your browser doesn't support the random-item() function.";
  }
}
```

## Syntax

```css
/* Basic usage */
random-item(auto, red, green, blue)
random-item(auto, 1px, 5px, 10px)
random-item(auto, 1px solid black, 3px dashed red)

/* With a custom <random-key> */
random-item(--my-key, red, green, blue)
random-item(fixed 0.5, red, green, blue)

/* With scoping */
random-item(element-scoped, red, green, blue)
random-item(property-scoped, red, green, blue)
random-item(property-index-scoped, red, green, blue)
random-item(--my-key element-scoped, red, green, blue)
```

### Parameter

Die Funktion `random-item(<random-key>, <items>)` akzeptiert die folgenden Parameter:

- {{cssxref("random-key")}}
  - : Steuert, welche Funktionen im Dokument einen gemeinsamen zufälligen Basiswert verwenden. Angegeben als `auto`, als {{cssxref("dashed-ident")}}, als eines der Schlüsselwörter für den Geltungsbereich `element-scoped`, `property-scoped` oder `property-index-scoped`, optional kombiniert mit einem `<dashed-ident>`, oder als `fixed <number>`.
- `<items>`
  - : Eine durch Kommas getrennte Liste mit einem oder mehreren Werten, aus denen ausgewählt wird. Jeder Eintrag sollte an der Stelle, an der die Funktion verwendet wird, ein gültiger Wert sein.

### Rückgabewert

Ein zufällig aus der Liste ausgewählter Eintrag.

## Beschreibung

Mit der Funktion `random-item()` können Sie einer Seite ohne JavaScript Abwechslung verleihen. Dazu geben Sie eine Liste gültiger Werte an, aus der der Browser zufällig einen auswählt. Wenn Sie beispielsweise eine Liste von Farbwerten angeben, können Sie jeder Karte in einer Kartengruppe eine zufällig ausgewählte Akzentfarbe zuweisen. Ebenso können Sie eine Liste von Animationsnamen angeben, sodass jeder Karte eine zufällig ausgewählte Animation zugewiesen wird.

Der erste Parameter ist der `<random-key>`. Er legt fest, welche Zufallsfunktionen im Dokument denselben zufälligen Basiswert verwenden. Der `<random-key>` ist erforderlich und muss der erste Parameter sein. Das unterscheidet die Funktion von {{cssxref("random()")}}, bei der der `<random-key>` optional ist (falls vorhanden, aber ebenfalls an erster Stelle stehen muss). Der Grund dafür ist, dass die Einträge beliebige Werte sein können, auch Werte, die wie ein `<random-key>` aussehen, beispielsweise ein {{cssxref("dashed-ident")}}. Ohne einen erforderlichen `<random-key>` könnte der Browser nicht erkennen, ob das erste Argument ein `<random-key>` oder ein Eintrag ist.

Der zweite Parameter ist eine durch Kommas getrennte Liste von Einträgen (Werten), aus denen ausgewählt wird. Jeder Eintrag sollte für die Verwendung der Funktion einen gültigen Wert des passenden Datentyps darstellen. Je nach Kontext kann ein gültiger Wert eine {{cssxref("var()")}}-Funktion, eine durch Leerzeichen getrennte Werteliste oder sogar leer sein. Die Funktion gibt einen zufällig ausgewählten Eintrag aus der durch Kommas getrennten Liste zurück. Jeder Eintrag hat die gleiche Auswahlwahrscheinlichkeit.

### Ersetzung

Die Funktion `random-item()` funktioniert wie {{cssxref("var()")}}: Sie wird durch den ausgewählten Eintrag ersetzt, bevor der Eigenschaftswert überprüft wird. Das hat folgende Auswirkungen:

- Eine Deklaration, die `random-item()` verwendet, ist gültig, solange die Funktion `random-item()` selbst korrekt geschrieben ist. Der Browser prüft nicht, ob die Einträge gültige Werte für die Eigenschaft sind oder ob das erste Argument ein gültiger `<random-key>` ist.
- Der Eintrag wird ausgewählt, wenn der [berechnete Wert](/de/docs/Web/CSS/Guides/Cascade/Property_value_processing#computed_value) des Elements bestimmt wird. Der ausgewählte Eintrag wird vererbt, nicht die Funktion `random-item()`. Kindelemente, die die Eigenschaft erben, erhalten daher denselben Wert wie ihr Elternelement.
- Wenn der ausgewählte Eintrag kein gültiger Wert für die Eigenschaft ist oder das erste Argument kein gültiger `<random-key>` ist, ist die Deklaration [zum Zeitpunkt der Berechnung des Werts ungültig](/de/docs/Web/CSS/Guides/Syntax/Error_handling#invalid_custom_properties). Anders als eine ungültige Deklaration wird sie nicht zugunsten anderer Deklarationen ignoriert: Bei einer vererbten Eigenschaft wird die Eigenschaft auf ihren [geerbten](/de/docs/Web/CSS/Guides/Cascade/Inheritance) Wert gesetzt, andernfalls auf ihren [Anfangswert](/de/docs/Web/CSS/Guides/Cascade/Property_value_processing#initial_value).

### Zufällige Auswahl gemeinsam verwenden

Der {{cssxref("random-key")}} bestimmt, welche Zufallsfunktionen einen gemeinsamen zufälligen Basiswert verwenden. Wenn zwei `random-item()`-Funktionen denselben zufälligen Basiswert verwenden und gleich viele Einträge haben, wählen sie immer den Eintrag an derselben Position aus. So können Sie mehrere zufällige Auswahlen aufeinander abstimmen, wie im Beispiel [Zufällige Auswahlen über Eigenschaften hinweg aufeinander abstimmen](#zufällige_auswahlen_über_eigenschaften_hinweg_aufeinander_abstimmen) gezeigt.

Auch eine `random-item()`-Funktion und eine `random()`-Funktion mit demselben `<random-key>` verwenden einen gemeinsamen zufälligen Basiswert.

## Formale Syntax

{{csssyntax}}

## Beispiele

### Für jedes Element eine zufällige Farbe auswählen

In diesem Beispiel erhält jede Karte eine zufällige Hintergrundfarbe aus einer Farbliste.

#### HTML

```html
<ul>
  <li>Apples</li>
  <li>Bananas</li>
  <li>Cherries</li>
  <li>Dates</li>
  <li>Elderberries</li>
  <li>Figs</li>
</ul>
```

#### CSS

Das Schlüsselwort `auto` sorgt dafür, dass jedes `<li>`-Element seine eigene Farbe auswählt.

```css
ul {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  padding: 0;
  list-style: none;
}

li {
  padding: 1rem;
  font-size: 1.25rem;
  background-color: random-item(auto, lightpink, khaki, lightgreen, lightblue);
}
```

```css hidden
@layer no-support {
  @supports not (color: random-item(auto, red, blue)) {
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

#### Ergebnis

{{EmbedLiveSample("Choosing a random color for each element", "", 200)}}

Jede Karte hat eine der vier Hintergrundfarben. Laden Sie die Seite neu, um eine andere Kombination zu sehen.

### Zufällige Auswahlen über Eigenschaften hinweg aufeinander abstimmen

Dieses Beispiel zeigt, wie Sie `<random-key>` über mehrere `random-item()`-Funktionen hinweg verwenden, um Designs mit aufeinander abgestimmten Hintergrund- und Rahmenfarben zu erstellen, die einer Reihe von Karten zufällig zugewiesen werden.

#### HTML

```html
<ul>
  <li>Apples</li>
  <li>Bananas</li>
  <li>Cherries</li>
  <li>Dates</li>
  <li>Elderberries</li>
  <li>Figs</li>
</ul>
```

#### CSS

Beide `random-item()`-Funktionen verwenden denselben `<random-key>`, `--theme element-scoped`. Der Name `--theme` sorgt dafür, dass die beiden Eigenschaften einen gemeinsamen zufälligen Basiswert verwenden, und `element-scoped` gibt jedem Element einen eigenen zufälligen Basiswert. Da beide `random-item()`-Funktionen gleich viele Einträge haben, werden Hintergrund- und Rahmenfarbe immer an derselben Position in ihren jeweiligen Listen ausgewählt.

```css
ul {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  padding: 0;
  list-style: none;
}

li {
  padding: 1rem;
  font-size: 1.25rem;
  border: 4px solid;
  background-color: random-item(
    --theme element-scoped,
    lightpink,
    khaki,
    lightblue
  );
  border-color: random-item(
    --theme element-scoped,
    deeppink,
    goldenrod,
    royalblue
  );
}
```

```css hidden
@layer no-support {
  @supports not (color: random-item(auto, red, blue)) {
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

#### Ergebnis

{{EmbedLiveSample("Matching random choices across properties", "", 200)}}

Jede Karte hat ein zufälliges Design, aber die Rahmenfarbe passt immer zur Hintergrundfarbe: Rosa Karten haben einen kräftig rosafarbenen Rahmen, gelbe Karten einen goldgelben Rahmen und blaue Karten einen königsblauen Rahmen.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("random()")}}
- {{cssxref("random-key")}}
- {{cssxref("var()")}}
- Modul [CSS-Werte und -Einheiten](/de/docs/Web/CSS/Guides/Values_and_units)
