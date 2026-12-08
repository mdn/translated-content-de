---
title: CSS-Typ `<basic-shape>`
short-title: <basic-shape>
slug: Web/CSS/Reference/Values/basic-shape
l10n:
  sourceCommit: c0a8c118b7568a1287ae9ded602032d602d2359e
---

Der **`<basic-shape>`**-[CSS](/de/docs/Web/CSS)-[Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) repräsentiert eine Form.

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
  - : Ein Kreis, dessen Radius durch `<radial-size>` und dessen Mittelpunkt optional durch `<position>` angegeben wird.

- {{cssxref("basic-shape/ellipse","ellipse()")}}
  - : Eine Ellipse, deren horizontaler und vertikaler Radius durch zwei `<radial-size>`-Werte und deren Mittelpunkt optional durch `<position>` angegeben werden.

- {{cssxref("basic-shape/polygon","polygon()")}}
  - : Ein Polygon, das durch kommagetrennte Koordinatenpaare angegeben wird. Optional kann ein {{SVGAttr("fill-rule")}}, ein Parameter zum Abrunden der Ecken oder beides vorangestellt werden.

- {{cssxref("basic-shape/path","path()")}}
  - : Eine benutzerdefinierte Form, die durch eine SVG-Pfaddefinition als Zeichenfolge in Anführungszeichen angegeben wird. Optional kann ein {{SVGAttr("fill-rule")}} vorangestellt werden.

- {{cssxref("basic-shape/shape","shape()")}}
  - : Eine benutzerdefinierte Form, die `from` einem Koordinatenpaar ausgehend durch eine Folge von Formbefehlen definiert wird. Optional kann ein {{SVGAttr("fill-rule")}} vorangestellt werden.

## Beschreibung

Mit dem Datentyp `<basic-shape>` lassen sich Grundformen erstellen, darunter Rechtecke (durch [Abstände zum Container](#syntax_für_rechtecke_mit_abständen_zum_container), [Koordinatenabstände](#syntax_für_rechtecke_mit_koordinatenabständen) oder [festgelegte Abmessungen](#syntax_für_rechtecke_mit_festgelegten_abmessungen)), [Kreise](#syntax_für_kreise), [Ellipsen](#syntax_für_ellipsen), [Polygone](#syntax_für_polygone), [Pfade](#syntax_für_pfade) und [benutzerdefinierte Formen](#syntax_für_formen). Grundformen werden mit `<basic-shape>`-CSS-Funktionen definiert. Jede Funktion benötigt Parameter gemäß ihrer formspezifischen Syntax.

Bei der Definition von Formen mit diesem Datentyp wird die Referenzbox durch die jeweilige Eigenschaft bestimmt, die `<basic-shape>`-Werte verwendet. Das Koordinatensystem der Form hat seinen Ursprung in der linken oberen Ecke der Referenzbox. Die x-Achse verläuft nach rechts und die y-Achse nach unten. Alle als Prozentwerte angegebenen Längen werden anhand der verwendeten Abmessungen der Referenzbox berechnet.

### Gemeinsame Parameter

Einige Funktionen für Grundformen verwenden die folgenden gemeinsamen Parameter:

- `round <'border-radius'>`
  - : Definiert abgerundete Ecken für [Rechtecke mit Abständen zum Container](#syntax_für_rechtecke_mit_abständen_zum_container), [Rechtecke mit Koordinatenabständen](#syntax_für_rechtecke_mit_koordinatenabständen) und [Rechtecke mit festgelegten Abmessungen](#syntax_für_rechtecke_mit_festgelegten_abmessungen). Dabei gilt dieselbe Syntax wie für die CSS-Kurzschreibweise {{cssxref("border-radius")}}.

- `<shape-radius>`
  - : Definiert den Radius eines [Kreises](#syntax_für_kreise) oder einer [Ellipse](#syntax_für_ellipsen). Gültige Werte sind {{cssxref("length")}}, {{cssxref("percentage")}}, `closest-side` (der Standardwert), `farthest-side`, `closest-corner` und `farthest-corner`. Negative Werte sind ungültig.

    Der Wert `closest-side` verwendet für den Radius den Abstand vom Mittelpunkt der Form zur nächstgelegenen Seite der Referenzbox. Der Wert `farthest-side` verwendet den Abstand vom Mittelpunkt der Form zur am weitesten entfernten Seite der Referenzbox.
    Entsprechend verwenden `closest-corner` und `farthest-corner` den Abstand vom Mittelpunkt der Form zur nächstgelegenen beziehungsweise zur am weitesten entfernten Ecke.

- `<position>`
  - : Definiert die Position {{cssxref("&lt;position&gt;")}} des Mittelpunkts eines [Kreises](#syntax_für_kreise) oder einer [Ellipse](#syntax_für_ellipsen). Ohne Angabe gilt `center`.

- `<fill-rule>`
  - : Legt das {{SVGAttr("fill-rule")}} fest, mit dem bestimmt wird, wie das Innere einer durch die Grundformen [polygon](#syntax_für_polygone), [path](#syntax_für_pfade) oder [shape](#syntax_für_formen) definierten Form gefüllt wird. Mögliche Werte sind `nonzero` (der Standardwert) und `evenodd`.

    > [!NOTE]
    > `<fill-rule>` wird in {{cssxref("offset-path")}} nicht unterstützt. Seine Verwendung macht den Eigenschaftswert ungültig.

### Syntax für Rechtecke: `<basic-shape-rect>`

Der Typ `<basic-shape-rect>` ist eine Teilmenge von `<basic-shape>` und umfasst die auf Rechtecke beschränkten Grundformfunktionen {{cssxref("basic-shape/inset","inset()")}}, {{cssxref("basic-shape/rect","rect()")}} und {{cssxref("basic-shape/xywh","xywh()")}}.

Auch die Funktionen [`polygon()`](/de/docs/Web/CSS/Reference/Values/basic-shape/polygon), [`path()`](/de/docs/Web/CSS/Reference/Values/basic-shape/path) und [`shape()`](/de/docs/Web/CSS/Reference/Values/basic-shape/shape) können Rechtecke erstellen, sind aber nicht auf vierseitige, rechtwinklige Formen beschränkt.

#### Syntax für Rechtecke mit Abständen zum Container

Die Funktion {{cssxref("basic-shape/inset","inset()")}} erstellt ein innen liegendes Rechteck. Seine Größe wird durch den Abstand zu jeder der vier Seiten seines Containers bestimmt; optional können die Ecken abgerundet werden.

```plain
inset( <length-percentage>{1,4} [ round <'border-radius'> ]? )
```

Wenn alle ersten vier Argumente angegeben sind, legen sie die Abstände von der oberen, rechten, unteren und linken Kante der Referenzbox nach innen fest und bestimmen so die Position der Rechteckkanten. Diese Argumente folgen der Syntax der Kurzschreibweise {{cssxref("margin")}}: Sie können alle vier Abstände mit einem, zwei, drei oder vier Werten festlegen.

Ergeben die beiden Abstände einer Dimension zusammen mehr als 100 % dieser Dimension, werden beide Werte proportional verringert, bis ihre Summe 100 % beträgt. Der Wert `inset(90% 10% 60% 10%)` hat beispielsweise einen oberen Abstand von `90%` und einen unteren Abstand von `60%`. Diese Werte werden proportional auf `inset(60% 10% 40% 10%)` reduziert. Solche Formen, die keine Fläche einschließen und kein {{cssxref("shape-margin")}} haben, beeinflussen den Textumfluss nicht.

#### Syntax für Rechtecke mit Koordinatenabständen

Die Funktion {{cssxref("basic-shape/rect","rect()")}} definiert ein Rechteck anhand der angegebenen Abstände von der oberen und linken Kante der Referenzbox. Optional können die Ecken abgerundet werden.

```plain
rect( [ <length-percentage> | auto ]{4} [ round <'border-radius'> ]? )
```

Bei Verwendung der Funktion `rect()` geben Sie Breite und Höhe des Rechtecks nicht direkt an. Stattdessen legen Sie vier Werte fest; die Abmessungen ergeben sich aus der Größe der Referenzbox und diesen vier Abstandswerten. Jeder Wert kann eine {{cssxref("length")}}, eine {{cssxref("percentage")}} oder das Schlüsselwort `auto` sein. Für den oberen und linken Wert wird `auto` als `0%` interpretiert, für den unteren und rechten Wert als `100%`.

#### Syntax für Rechtecke mit festgelegten Abmessungen

Die Funktion {{cssxref("basic-shape/xywh","xywh()")}} definiert ein Rechteck anhand seiner Abstände von der linken (`x`) und oberen (`y`) Kante der Referenzbox sowie seiner Breite (`w`) und Höhe (`h`) – in dieser Reihenfolge. Optional können die Ecken abgerundet werden.

```plain
xywh( <length-percentage>{2} <length-percentage [0,∞]>{2} [ round <'border-radius'> ]? )
```

### Syntax für Kreise

Die Funktion {{cssxref("basic-shape/circle","circle()")}} definiert einen Kreis anhand eines Radius und einer Position.

```plain
circle( <shape-radius>? [ at <position> ]? )
```

Das Argument `<shape-radius>` gibt den Radius des Kreises als {{cssxref("length")}} oder {{cssxref("percentage")}} an. Ein Prozentwert wird anhand der verwendeten Breite und Höhe der Referenzbox nach der Formel `sqrt(width^2+height^2)/sqrt(2)` berechnet. Ohne Angabe wird der Radius durch `closest-side` bestimmt.

### Syntax für Ellipsen

Die Funktion {{cssxref("basic-shape/ellipse","ellipse()")}} definiert eine Ellipse anhand zweier Radien und einer Position.

```plain
ellipse( [ <shape-radius>{2} ]? [ at <position> ]? )
```

Die `<shape-radius>`-Argumente geben _rx_ und _ry_ an, also den Radius entlang der x-Achse beziehungsweise der y-Achse, in dieser Reihenfolge. Die Werte werden als {{cssxref("length")}} oder {{cssxref("percentage")}} angegeben. Prozentwerte werden anhand der verwendeten Breite (für rx) beziehungsweise Höhe (für ry) der Referenzbox berechnet. Wird nur ein Radius angegeben, ist die Formfunktion `ellipse()` ungültig. Werden keine Radien angegeben, gilt `50% 50%`.

### Syntax für Polygone

Die Funktion {{cssxref("basic-shape/polygon","polygon()")}} definiert ein Polygon anhand kommagetrennter Koordinatenpaare. Optional können ein SVG-{{SVGAttr("fill-rule")}}, ein Parameter zum Abrunden der Ecken oder beide vorangestellt werden.

```plain
polygon( <'fill-rule'>? [ round <length> ]? , [ <length-percentage> <length-percentage> ]# )
```

Der optionale erste Parameter kann einen oder beide der folgenden Bestandteile enthalten, getrennt durch ein Leerzeichen:

- Einen SVG-{{SVGAttr("fill-rule")}}-Wert, entweder `nonzero` oder `evenodd`, der den Algorithmus zum Füllen des Polygons festlegt.
- Das Schlüsselwort [`round`](/de/docs/Web/CSS/Reference/Values/basic-shape/polygon#round_length), gefolgt von einem durch ein Leerzeichen getrennten {{cssxref("length")}}-Wert. Damit werden abgerundete Ecken festgelegt; `<length>` gibt den Eckenradius an.

Jedes Koordinatenpaar besteht aus zwei durch ein Leerzeichen getrennten `<length-percentage>`-Werten. Sie geben die x- und y-Koordinate eines Polygon-Eckpunkts an.

### Syntax für Pfade

Die Funktion {{cssxref("basic-shape/path","path()")}} definiert eine Form mithilfe eines SVG-{{SVGAttr("fill-rule")}} und einer SVG-[Pfaddefinition](/de/docs/Web/SVG/Reference/Attribute/d).

```plain
path( <'fill-rule'>? , <string> )
```

Der erforderliche Wert `<string>` ist ein [SVG-Pfad](/de/docs/Web/SVG/Reference/Attribute/d) als Zeichenfolge in Anführungszeichen. Die Funktion `path()` ist kein gültiger Wert für die Eigenschaft {{cssxref("shape-outside")}}.

### Syntax für Formen

Die Funktion {{cssxref("basic-shape/shape","shape()")}} definiert eine Form anhand eines Startpunkts und einer Folge von Formbefehlen.

```plain
shape( <'fill-rule'>? from <coordinate-pair> , <shape-command># )
```

Der Parameter `from <coordinate-pair>` gibt den Startpunkt für den ersten Formbefehl an. `<shape-command>` definiert einen oder mehrere Formbefehle, die den [SVG-Pfadbefehlen](/de/docs/Web/SVG/Reference/Attribute/d#path_commands) ähneln. Die Funktion `shape()` ist kein gültiger Wert für die Eigenschaft {{cssxref("shape-outside")}}.

### Referenzbox

Beim Erstellen einer Form wird die Referenzbox durch die Eigenschaft bestimmt, die `<basic-shape>`-Werte verwendet. Das Koordinatensystem der Form hat seinen Ursprung standardmäßig in der linken oberen Ecke der Margin-Box des Elements. Die x-Achse verläuft nach rechts und die y-Achse nach unten. Alle als Prozentwerte angegebenen Längen werden anhand der Abmessungen der Referenzbox berechnet.

Die standardmäßige Referenzbox ist die [`margin-box`](/de/docs/Web/CSS/Reference/Values/box-edge#margin-box), wie die folgende Abbildung zeigt. Sie zeigt einen mit `shape-outside: circle(50%)` erstellten Kreis und hebt die verschiedenen Bereiche des Box-Modells hervor, wie sie in den Entwicklertools eines Browsers angezeigt werden. Die Form wird hier mit Bezug auf die Margin-Box definiert.

![Ein mit dem Shape Inspector der Firefox-Entwicklertools untersuchter Kreis. Die verschiedenen Bereiche des Box-Modells sind hervorgehoben.](shapes-reference-box.png)

### Berechnete Werte von Grundformen

Die Werte einer `<basic-shape>`-Funktion werden wie angegeben berechnet, wobei zusätzlich Folgendes gilt:

- Für ausgelassene Werte werden die jeweiligen Standardwerte verwendet.
- Ein {{cssxref("position_value", "&lt;position&gt;")}}-Wert in `circle()` oder `ellipse()` wird als Paar von Abständen zur linken oberen Ecke der Referenzbox berechnet: Der erste Abstand ist horizontal, der zweite vertikal. Jeder Abstand wird als {{cssxref("length-percentage")}}-Wert angegeben.
- Ein [`<border-radius>`](/de/docs/Web/CSS/Reference/Properties/border-radius)-Wert in `inset()` wird zu einer Liste mit acht Werten erweitert, die jeweils eine {{cssxref("length")}} oder eine {{cssxref("percentage")}} sind.
- Die Funktionen {{cssxref("basic-shape/inset","inset()")}}, {{cssxref("basic-shape/rect","rect()")}} und {{cssxref("basic-shape/xywh","xywh()")}} werden zur entsprechenden `inset()`-Funktion berechnet.

### Interpolation von Grundformen

Bei einer Animation zwischen zwei `<basic-shape>`-Funktionen gelten die folgenden {{Glossary("interpolation", "Interpolationsregeln")}}. Die Parameterwerte jeder `<basic-shape>`-Funktion bilden eine Liste. Damit zwei Formen interpoliert werden können, müssen sie dieselbe Referenzbox verwenden; außerdem müssen Anzahl und Typ der Werte in beiden `<basic-shape>`-Listen übereinstimmen.

Jeder Wert in den Listen der beiden `<basic-shape>`-Funktionen wird nach Möglichkeit anhand seines berechneten Werts als {{cssxref("number")}}, {{cssxref("length")}}, {{cssxref("percentage")}}, {{cssxref("angle")}} oder {{cssxref("calc()")}} interpoliert. Eine Interpolation ist auch möglich, wenn die Werte keinem dieser Datentypen angehören, aber in beiden Funktionen identisch sind, etwa `nonzero`.

- **Beide Formen sind vom Typ `ellipse()` oder `circle()`**: Die entsprechenden Werte werden interpoliert, wenn ihre Radien als {{cssxref("length")}} oder {{cssxref("percentage")}} angegeben sind und nicht durch Schlüsselwörter wie `closest-side` oder `farthest-side`.

- **Beide Formen sind vom Typ `inset()`**: Die entsprechenden Werte werden interpoliert.

- **Beide Formen sind vom Typ `polygon()`**: Die entsprechenden Werte werden interpoliert, wenn beide Formen dasselbe `<fill-rule>` verwenden und gleich viele kommagetrennte Koordinatenpaare haben.

- **Beide Formen sind vom Typ `path()`**: Jeder Parameter wird als {{cssxref("&lt;number&gt;")}} interpoliert, wenn Anzahl, Typ und Reihenfolge der [Pfaddatenbefehle](/de/docs/Web/SVG/Reference/Attribute/d#path_commands) in den Pfadzeichenfolgen beider Formen übereinstimmen.

- **Beide Formen sind vom Typ `shape()`**: Die entsprechenden Werte werden interpoliert, wenn das Befehlsschlüsselwort identisch ist und dasselbe `<by-to>`-Schlüsselwort verwendet wird. Wird `shape()` in der Eigenschaft {{cssxref("clip-path")}} verwendet, müssen die beiden Formen außerdem dasselbe `<fill-rule>` haben.
  - Wenn sie `<curve-command>` oder `<smooth-command>` verwenden, muss die Anzahl der Kontrollpunkte übereinstimmen.

  - Wenn sie `<arc-command>` mit unterschiedlichen `<arc-sweep>`-Richtungen verwenden, verläuft das interpolierte Ergebnis im Uhrzeigersinn (`cw`). Bei unterschiedlichen `<arc-size>`-Schlüsselwörtern wird die Größe unter Verwendung des Werts `large` interpoliert.

- **Eine Form ist vom Typ `path()`, die andere vom Typ `shape()`**: Die entsprechenden Werte werden interpoliert, wenn die Listen der Pfaddatenbefehle in Anzahl und Reihenfolge identisch sind. Die interpolierte Form ist eine `shape()`-Funktion mit derselben Liste von Pfaddatenbefehlen.

In allen anderen Fällen findet keine Interpolation statt; die Animation verläuft diskret.

## Beispiele

### Animiertes Polygon

In diesem Beispiel verwenden wir die [@keyframes](/de/docs/Web/CSS/Reference/At-rules/@keyframes)-At-Regel, um einen Clipping-Pfad zwischen zwei Polygonen zu animieren. Beide Polygone haben gleich viele Eckpunkte. Das ist erforderlich, damit diese Art der Animation funktioniert.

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
- [Formpfade in den Firefox-Entwicklertools bearbeiten](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/edit_css_shapes/index.html)
