---
title: "`<basic-shape>` CSS-Typ"
short-title: <basic-shape>
slug: Web/CSS/Reference/Values/basic-shape
l10n:
  sourceCommit: 80519fd50bee50a8d043706712c0b124e951384a
---

Der **`<basic-shape>`**-[CSS](/de/docs/Web/CSS)-[Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) stellt eine Form dar.

{{InteractiveExample("CSS Demo: &lt;basic-shape&gt;")}}

```css interactive-example-choice
clip-path: inset(22% 12% 15px 35px);
```

```css interactive-example-choice
clip-path: circle(6rem at 12rem 8rem);
```

```css interactive-example-choice
clip-path: ellipse(115px 55px at 50% 40%);
```

```css interactive-example-choice
clip-path: polygon(
  50% 2.4%,
  34.5% 33.8%,
  0% 38.8%,
  25% 63.1%,
  19.1% 97.6%,
  50% 81.3%,
  80.9% 97.6%,
  75% 63.1%,
  100% 38.8%,
  65.5% 33.8%
);
```

```css interactive-example-choice
clip-path: path("M 50,245 A 160,160 0,0,1 360,120 z");
```

```html interactive-example
<section class="default-example" id="default-example">
  <div class="transition-all" id="example-element"></div>
</section>
```

```css interactive-example
#default-example {
  background: #ffee99;
}

#example-element {
  background: linear-gradient(to bottom right, #ff5522, #0055ff);
  width: 100%;
  height: 100%;
}
```

## Zugehörige Eigenschaften

Dieser Datentyp wird als Wert der folgenden CSS-Eigenschaften akzeptiert:

- {{cssxref("border-shape")}}
- {{cssxref("clip-path")}}
- {{cssxref("offset")}}
- {{cssxref("offset-path")}}
- {{cssxref("shape-outside")}}

## Syntax

```plain
<basic-shape> = <basic-shape-rect> | <circle()> | <ellipse()> |  <polygon()> | <path()> | <shape()>
```

### Werte

Der Datentyp `<basic-shape>` wird durch einen Datentyp oder eine Funktion aus der folgenden Liste definiert:

- `<basic-shape-rect>`
  - : Eine von drei Rechteckfunktionen: {{cssxref("basic-shape/inset","inset()")}}, {{cssxref("basic-shape/rect","rect()")}} oder {{cssxref("basic-shape/xywh","xywh()")}}.

- {{cssxref("basic-shape/circle","circle()")}}
  - : Ein Kreis, der durch einen `<radial-size>`-Wert für seinen Radius und einen optionalen `<position>`-Wert für seinen Mittelpunkt festgelegt wird.

- {{cssxref("basic-shape/ellipse","ellipse()")}}
  - : Eine Ellipse, die durch zwei `<radial-size>`-Werte für ihren horizontalen und vertikalen Radius sowie einen optionalen `<position>`-Wert für ihren Mittelpunkt festgelegt wird.

- {{cssxref("basic-shape/polygon","polygon()")}}
  - : Ein Polygon, das durch kommagetrennte Koordinatenpaare festgelegt wird. Optional können eine {{SVGAttr("fill-rule")}}, ein Parameter zum Abrunden der Ecken oder beides vorangestellt werden.

- {{cssxref("basic-shape/path","path()")}}
  - : Eine benutzerdefinierte Form, die durch eine SVG-Pfaddefinition in Anführungszeichen festgelegt wird. Optional kann eine {{SVGAttr("fill-rule")}} vorangestellt werden.

- {{cssxref("basic-shape/shape","shape()")}}
  - : Eine benutzerdefinierte Form, die mit `from` und einem Koordinatenpaar beginnt, gefolgt von einer Reihe von Formbefehlen. Optional kann eine {{SVGAttr("fill-rule")}} vorangestellt werden.

## Beschreibung

Der Datentyp `<basic-shape>` wird verwendet, um einfache Formen zu erstellen, darunter Rechtecke (durch [Abstände zum Container](#syntax_für_rechtecke_mit_abständen_zum_container), [Koordinatenabstände](#syntax_für_rechtecke_mit_koordinatenabständen) oder [festgelegte Abmessungen](#syntax_für_rechtecke_mit_festgelegten_abmessungen)), [Kreise](#syntax_für_kreise), [Ellipsen](#syntax_für_ellipsen), [Polygone](#syntax_für_polygone), [Pfade](#syntax_für_pfade) und [benutzerdefinierte Formen](#syntax_für_formen). Diese einfachen Formen werden mit `<basic-shape>`-CSS-Funktionen definiert. Jede Funktion benötigt Parameter gemäß ihrer formspezifischen Syntax.

Wenn Sie mit diesem Datentyp Formen definieren, wird die Referenzbox durch die jeweilige Eigenschaft festgelegt, die `<basic-shape>`-Werte verwendet. Der Ursprung des Koordinatensystems der Form liegt in der oberen linken Ecke der Referenzbox. Die x-Achse verläuft nach rechts und die y-Achse nach unten. Alle als Prozentwerte angegebenen Längen werden anhand der verwendeten Abmessungen der Referenzbox aufgelöst.

### Gemeinsame Parameter

Zu den Parametern, die in der Syntax einiger Funktionen für einfache Formen verwendet werden, gehören:

- `round <'border-radius'>`
  - : Definiert abgerundete Ecken für [Rechtecke mit Abständen zum Container](#syntax_für_rechtecke_mit_abständen_zum_container), [Rechtecke mit Koordinatenabständen](#syntax_für_rechtecke_mit_koordinatenabständen) und [Rechtecke mit festgelegten Abmessungen](#syntax_für_rechtecke_mit_festgelegten_abmessungen). Dabei wird dieselbe Syntax wie bei der CSS-Kurzschreibweise {{cssxref("border-radius")}} verwendet.

- `<shape-radius>`
  - : Definiert den Radius eines [Kreises](#syntax_für_kreise) oder einer [Ellipse](#syntax_für_ellipsen). Gültige Werte sind {{cssxref("length")}}, {{cssxref("percentage")}}, `closest-side` (der Standardwert), `farthest-side`, `closest-corner` und `farthest-corner`. Negative Werte sind ungültig.

    Der Schlüsselwortwert `closest-side` verwendet den Abstand vom Mittelpunkt der Form zur nächstgelegenen Seite der Referenzbox als Radius. Der Schlüsselwortwert `farthest-side` verwendet den Abstand vom Mittelpunkt der Form zur am weitesten entfernten Seite der Referenzbox.
    Entsprechend verwenden `closest-corner` und `farthest-corner` den Abstand vom Mittelpunkt der Form zur nächstgelegenen beziehungsweise am weitesten entfernten Ecke.

- `<position>`
  - : Definiert den Mittelpunkt eines [Kreises](#syntax_für_kreise) oder einer [Ellipse](#syntax_für_ellipsen) als {{cssxref("&lt;position&gt;")}}. Wenn der Wert weggelassen wird, gilt `center`.

- `<fill-rule>`
  - : Legt die {{SVGAttr("fill-rule")}} fest, anhand derer bestimmt wird, wie das Innere einer durch [polygon](#syntax_für_polygone), [path](#syntax_für_pfade) oder [shape](#syntax_für_formen) definierten Form gefüllt wird. Mögliche Werte sind `nonzero` (der Standardwert) und `evenodd`.

    > [!NOTE]
    > `<fill-rule>` wird in {{cssxref("offset-path")}} nicht unterstützt. Seine Verwendung macht den Eigenschaftswert ungültig.

### Syntax für Rechtecke: `<basic-shape-rect>`

Der Typ `<basic-shape-rect>` ist eine Untermenge des Typs `<basic-shape>` und umfasst die auf Rechtecke beschränkten Funktionen {{cssxref("basic-shape/inset","inset()")}}, {{cssxref("basic-shape/rect","rect()")}} und {{cssxref("basic-shape/xywh","xywh()")}}.

Auch mit den Funktionen [`polygon()`](/de/docs/Web/CSS/Reference/Values/basic-shape/polygon), [`path()`](/de/docs/Web/CSS/Reference/Values/basic-shape/path) und [`shape()`](/de/docs/Web/CSS/Reference/Values/basic-shape/shape) lassen sich Rechtecke erstellen. Diese Funktionen sind jedoch nicht auf vierseitige, rechtwinklige Formen beschränkt.

#### Syntax für Rechtecke mit Abständen zum Container

Die Funktion {{cssxref("basic-shape/inset","inset()")}} erstellt ein eingerücktes Rechteck. Seine Größe wird durch die Abstände zu den vier Seiten seines Containers und optional durch abgerundete Ecken bestimmt.

```plain
inset( <length-percentage>{1,4} [ round <'border-radius'> ]? )
```

Wenn alle ersten vier Argumente angegeben werden, stehen sie für die nach innen gemessenen Abstände vom oberen, rechten, unteren und linken Rand der Referenzbox. Diese Abstände bestimmen die Lage der Kanten des eingerückten Rechtecks. Die Argumente folgen der Syntax der Kurzschreibweise {{cssxref("margin")}}: Mit einem, zwei, drei oder vier Werten können Sie alle vier Abstände festlegen.

Wenn die Summe zweier gegenüberliegender Abstände mehr als 100 % der jeweiligen Abmessung beträgt, werden beide Werte proportional reduziert, sodass ihre Summe 100 % ergibt. Beispielsweise hat `inset(90% 10% 60% 10%)` einen oberen Abstand von `90%` und einen unteren Abstand von `60%`. Diese Werte werden proportional auf `inset(60% 10% 40% 10%)` reduziert. Formen wie diese, die keine Fläche einschließen und kein {{cssxref("shape-margin")}} haben, beeinflussen den Textumfluss nicht.

#### Syntax für Rechtecke mit Koordinatenabständen

Die Funktion {{cssxref("basic-shape/rect","rect()")}} definiert ein Rechteck anhand der angegebenen Abstände von der oberen und linken Kante der Referenzbox. Optional können die Ecken abgerundet werden.

```plain
rect( [ <length-percentage> | auto ]{4} [ round <'border-radius'> ]? )
```

Bei Verwendung der Funktion `rect()` legen Sie Breite und Höhe des Rechtecks nicht direkt fest. Stattdessen geben Sie vier Werte an. Die Abmessungen des Rechtecks ergeben sich aus der Größe der Referenzbox und diesen vier Abständen. Jeder Wert kann eine {{cssxref("length")}}, ein {{cssxref("percentage")}} oder das Schlüsselwort `auto` sein. Für den oberen und linken Wert wird `auto` als `0%` interpretiert, für den unteren und rechten Wert als `100%`.

#### Syntax für Rechtecke mit festgelegten Abmessungen

Die Funktion {{cssxref("basic-shape/xywh","xywh()")}} definiert ein Rechteck anhand der angegebenen Abstände von der linken (`x`) und oberen (`y`) Kante der Referenzbox sowie der angegebenen Breite (`w`) und Höhe (`h`) des Rechtecks – in dieser Reihenfolge. Optional können die Ecken abgerundet werden.

```plain
xywh( <length-percentage>{2} <length-percentage [0,∞]>{2} [ round <'border-radius'> ]? )
```

### Syntax für Kreise

Die Funktion {{cssxref("basic-shape/circle","circle()")}} definiert einen Kreis anhand eines Radius und einer Position.

```plain
circle( <shape-radius>? [ at <position> ]? )
```

Das Argument `<shape-radius>` gibt den Radius des Kreises als {{cssxref("length")}} oder {{cssxref("percentage")}} an. Ein Prozentwert wird hier anhand der verwendeten Breite und Höhe der Referenzbox gemäß `sqrt(width^2+height^2)/sqrt(2)` aufgelöst. Wird das Argument weggelassen, wird der Radius durch `closest-side` bestimmt.

### Syntax für Ellipsen

Die Funktion {{cssxref("basic-shape/ellipse","ellipse()")}} definiert eine Ellipse anhand zweier Radien und einer Position.

```plain
ellipse( [ <shape-radius>{2} ]? [ at <position> ]? )
```

Die Argumente `<shape-radius>` stehen für _rx_ und _ry_, also die Radien der Ellipse entlang der x- und y-Achse – in dieser Reihenfolge. Diese Werte werden als {{cssxref("length")}} oder {{cssxref("percentage")}} angegeben. Prozentwerte werden hier anhand der verwendeten Breite der Referenzbox (für rx) beziehungsweise ihrer verwendeten Höhe (für ry) aufgelöst. Wird nur ein Radius angegeben, ist die Formfunktion `ellipse()` ungültig. Werden keine Radien angegeben, wird `50% 50%` verwendet.

### Syntax für Polygone

Die Funktion {{cssxref("basic-shape/polygon","polygon()")}} definiert ein Polygon anhand kommagetrennter Koordinatenpaare. Optional können eine SVG-{{SVGAttr("fill-rule")}}, ein Parameter zum Abrunden der Ecken oder beides vorangestellt werden.

```plain
polygon( <'fill-rule'>? [ round <length> ]? , [ <length-percentage> <length-percentage> ]# )
```

Der optionale erste Parameter kann einen oder beide der folgenden Bestandteile enthalten, die durch ein Leerzeichen getrennt werden:

- Einen SVG-{{SVGAttr("fill-rule")}}-Wert, entweder `nonzero` oder `evenodd`, der den Algorithmus zum Füllen des Polygons festlegt.
- Das Schlüsselwort [`round`](/de/docs/Web/CSS/Reference/Values/basic-shape/polygon#round_length), gefolgt von einem durch ein Leerzeichen getrennten {{cssxref("length")}}-Wert. Damit werden abgerundete Ecken für das Polygon festgelegt; `<length>` gibt den Eckenradius an.

Jedes Koordinatenpaar besteht aus zwei durch ein Leerzeichen getrennten `<length-percentage>`-Werten. Sie geben die x- und y-Koordinaten eines Eckpunkts des Polygons an.

### Syntax für Pfade

Die Funktion {{cssxref("basic-shape/path","path()")}} definiert eine Form anhand einer SVG-{{SVGAttr("fill-rule")}} und einer SVG-[Pfaddefinition](/de/docs/Web/SVG/Reference/Attribute/d).

```plain
path( <'fill-rule'>? , <string> )
```

Der erforderliche `<string>` ist ein [SVG-Pfad](/de/docs/Web/SVG/Reference/Attribute/d) als Zeichenfolge in Anführungszeichen. Die Funktion `path()` ist kein gültiger Wert für die Eigenschaft {{cssxref("shape-outside")}}.

### Syntax für Formen

Die Funktion {{cssxref("basic-shape/shape","shape()")}} definiert eine Form anhand eines Ausgangspunkts und einer Reihe von Formbefehlen.

```plain
shape( <'fill-rule'>? from <coordinate-pair> , <shape-command># )
```

Der Parameter `from <coordinate-pair>` gibt den Ausgangspunkt für den ersten Formbefehl an. `<shape-command>` definiert einen oder mehrere Formbefehle, die den [SVG-Pfadbefehlen](/de/docs/Web/SVG/Reference/Attribute/d#path_commands) ähneln. Die Funktion `shape()` ist kein gültiger Wert für die Eigenschaft {{cssxref("shape-outside")}}.

### Referenzbox

Beim Erstellen einer Form wird die Referenzbox durch die Eigenschaft festgelegt, die `<basic-shape>`-Werte verwendet. Standardmäßig liegt der Ursprung des Koordinatensystems der Form in der oberen linken Ecke der Margin-Box des Elements. Die x-Achse verläuft nach rechts und die y-Achse nach unten. Alle als Prozentwerte angegebenen Längen werden anhand der Abmessungen der Referenzbox aufgelöst.

Die standardmäßige Referenzbox ist die [`margin-box`](/de/docs/Web/CSS/Reference/Values/box-edge#margin-box), wie die folgende Abbildung zeigt. Sie zeigt einen mit `shape-outside: circle(50%)` erstellten Kreis und hebt die verschiedenen Teile des Box-Modells hervor, wie sie in den Entwicklerwerkzeugen eines Browsers angezeigt werden. Die Form ist hier relativ zur Margin-Box definiert.

![Ein mit dem Shape Inspector der Firefox-Entwicklerwerkzeuge untersuchter Kreis. Die verschiedenen Teile des Box-Modells sind hervorgehoben.](shapes-reference-box.png)

### Berechnete Werte einfacher Formen

Die Werte einer `<basic-shape>`-Funktion werden wie angegeben berechnet, mit folgenden zusätzlichen Regeln:

- Für weggelassene Werte werden die jeweiligen Standardwerte verwendet.
- Ein {{cssxref("position_value", "&lt;position&gt;")}}-Wert in `circle()` oder `ellipse()` wird als Paar von Abständen zur oberen linken Ecke der Referenzbox berechnet: Der erste Abstand ist horizontal, der zweite vertikal. Jeder Abstand wird als {{cssxref("length-percentage")}}-Wert angegeben.
- Ein [`<border-radius>`](/de/docs/Web/CSS/Reference/Properties/border-radius)-Wert in `inset()` wird zu einer Liste mit acht Werten erweitert, die jeweils eine {{cssxref("length")}} oder ein {{cssxref("percentage")}} sind.
- Die Funktionen {{cssxref("basic-shape/inset","inset()")}}, {{cssxref("basic-shape/rect","rect()")}} und {{cssxref("basic-shape/xywh","xywh()")}} werden zu einer entsprechenden `inset()`-Funktion berechnet.

### Interpolation einfacher Formen

Bei einer Animation zwischen zwei `<basic-shape>`-Funktionen gelten die folgenden {{Glossary("interpolation", "Interpolationsregeln")}}. Die Parameterwerte jeder `<basic-shape>`-Funktion bilden eine Liste. Damit zwei Formen interpoliert werden können, müssen sie dieselbe Referenzbox verwenden. Außerdem müssen Anzahl und Typ der Werte in beiden `<basic-shape>`-Listen übereinstimmen.

Jeder Wert in den Listen der beiden `<basic-shape>`-Funktionen wird, soweit möglich, anhand seines berechneten Werts als {{cssxref("number")}}, {{cssxref("length")}}, {{cssxref("percentage")}}, {{cssxref("angle")}} oder {{cssxref("calc()")}} interpoliert. Eine Interpolation ist auch möglich, wenn die Werte keinem dieser Datentypen angehören, aber in beiden zu interpolierenden Funktionen für einfache Formen identisch sind, etwa `nonzero`.

- **Beide Formen sind vom Typ `ellipse()` oder `circle()`**: Die entsprechenden Werte werden interpoliert, wenn ihre Radien als {{cssxref("length")}} oder {{cssxref("percentage")}} angegeben sind und nicht durch Schlüsselwörter wie `closest-side` oder `farthest-side`.

- **Beide Formen sind vom Typ `inset()`**: Die entsprechenden Werte werden interpoliert.

- **Beide Formen sind vom Typ `polygon()`**: Die entsprechenden Werte werden interpoliert, wenn beide Formen dieselbe `<fill-rule>` verwenden und gleich viele kommagetrennte Koordinatenpaare aufweisen.

- **Beide Formen sind vom Typ `path()`**: Jeder Parameter wird als {{cssxref("&lt;number&gt;")}} interpoliert, wenn die Pfadzeichenfolgen beider Formen hinsichtlich Anzahl, Typ und Reihenfolge der [Pfaddatenbefehle](/de/docs/Web/SVG/Reference/Attribute/d#path_commands) übereinstimmen.

- **Beide Formen sind vom Typ `shape()`**: Die entsprechenden Werte werden interpoliert, wenn die Befehle dieselben Schlüsselwörter und dasselbe `<by-to>`-Schlüsselwort verwenden. Wird `shape()` in der Eigenschaft {{cssxref("clip-path")}} verwendet, werden die beiden Formen nur dann interpoliert, wenn sie außerdem dieselbe `<fill-rule>` verwenden.
  - Wenn sie `<curve-command>` oder `<smooth-command>` verwenden, muss die Anzahl der Kontrollpunkte für eine Interpolation übereinstimmen.

  - Wenn sie `<arc-command>` mit unterschiedlichen `<arc-sweep>`-Richtungen verwenden, verläuft das interpolierte Ergebnis im Uhrzeigersinn (`cw`). Bei unterschiedlichen `<arc-size>`-Schlüsselwörtern wird die Größe anhand des Werts `large` interpoliert.

- **Eine Form ist vom Typ `path()`, die andere vom Typ `shape()`**: Die entsprechenden Werte werden interpoliert, wenn die Listen der Pfaddatenbefehle hinsichtlich Anzahl und Reihenfolge identisch sind. Die interpolierte Form ist eine `shape()`-Funktion, deren Liste der Pfaddatenbefehle erhalten bleibt.

In allen anderen Fällen findet keine Interpolation statt; die Animation erfolgt diskret.

## Beispiele

### Animiertes Polygon

In diesem Beispiel verwenden wir die [@keyframes](/de/docs/Web/CSS/Reference/At-rules/@keyframes)-At-Regel, um einen Clip-Pfad zwischen zwei Polygonen zu animieren. Beide Polygone haben dieselbe Anzahl an Eckpunkten. Dies ist erforderlich, damit diese Art der Animation funktioniert.

#### HTML

```html
<div></div>
```

#### CSS

```css
div {
  width: 300px;
  height: 300px;
  background: repeating-linear-gradient(red, orange 50px);
  clip-path: polygon(
    50% 0%,
    60% 40%,
    100% 50%,
    60% 60%,
    50% 100%,
    40% 60%,
    0% 50%,
    40% 40%
  );
  animation: 4s poly infinite alternate ease-in-out;
  margin: 10px auto;
}

@keyframes poly {
  from {
    clip-path: polygon(
      50% 0%,
      60% 40%,
      100% 50%,
      60% 60%,
      50% 100%,
      40% 60%,
      0% 50%,
      40% 40%
    );
  }

  to {
    clip-path: polygon(
      50% 30%,
      100% 0%,
      70% 50%,
      100% 100%,
      50% 70%,
      0% 100%,
      30% 50%,
      0% 0%
    );
  }
}
```

#### Ergebnis

{{EmbedLiveSample('Animated_polygon','340', '340')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Eigenschaften, die diesen Datentyp verwenden: {{cssxref("border-shape")}}, {{cssxref("clip-path")}}, {{cssxref("offset-path")}}, {{cssxref("shape-outside")}}
- SVG-Formelemente: {{SVGElement("circle")}}, {{SVGElement("ellipse")}}, {{SVGElement("line")}}, {{SVGElement("polygon")}}, {{SVGElement("polyline")}}, {{SVGElement("rect")}}
- [Überblick über CSS-Formen](/de/docs/Web/CSS/Guides/Shapes/Overview)
- Modul [CSS-Formen](/de/docs/Web/CSS/Guides/Shapes)
- [Einführung in CSS-Maskierung](/de/docs/Web/CSS/Guides/Masking/Introduction)
- Modul [CSS-Maskierung](/de/docs/Web/CSS/Guides/Masking)
- [Formpfade in den Firefox-Entwicklerwerkzeugen bearbeiten](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/edit_css_shapes/index.html)
