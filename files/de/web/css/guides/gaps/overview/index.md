---
title: Überblick über CSS-Abstände und Eigenschaften für Abstandsdekorationen
short-title: Abstände und Abstandsdekorationen
slug: Web/CSS/Guides/Gaps/Overview
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

Das Modul [CSS-Abstände](/de/docs/Web/CSS/Guides/Gaps) definiert Eigenschaften, mit denen Sie den Abstand zwischen Zeilen und Spalten in CSS-[Grid-](/de/docs/Web/CSS/Guides/Grid_layout), [Flexbox-](/de/docs/Web/CSS/Guides/Flexible_box_layout) und [mehrspaltigen Layouts](/de/docs/Web/CSS/Guides/Multicol_layout) steuern können. Das Modul definiert außerdem Eigenschaften zum Zeichnen dekorativer Linien innerhalb dieser Abstände. Diese Linien werden als _Trennlinien_ oder _Abstandsdekorationen_ bezeichnet.

Dieser Leitfaden stellt Abstandsdekorationen und die Eigenschaften vor, mit denen sich ihr Erscheinungsbild steuern lässt.

## Einführung in Trennlinien innerhalb von Abständen

Mit den [CSS-Eigenschaften für Abstände](/de/docs/Web/CSS/Guides/Gaps#properties) lassen sich Linien in der Mitte jedes {{Glossary("gutters", "Zwischenraums")}} (oder _Abstands_) in mehrspaltigen, Grid- und Flexbox-Layouts zeichnen. Während {{cssxref("margin")}} und {{cssxref("padding")}} den sichtbaren Abstand um einzelne Boxen festlegen, bestimmen die Eigenschaften des Moduls für CSS-Abstände den Abstand zwischen benachbarten Boxen innerhalb eines Layouts. Sie können in jedem Abstand oder nur in ausgewählten Abständen Trennlinien hinzufügen, deren Breite, Farbe und Einzüge steuern und diese Eigenschaften animieren.

Ursprünglich waren Spaltenabstände und ihre Dekorationen auf [mehrspaltige CSS-Layouts](/de/docs/Web/CSS/Guides/Multicol_layout) beschränkt. Sie konnten Breite, Farbe und Stil der Spaltentrennlinien festlegen, aber alle Trennlinien hatten dasselbe Erscheinungsbild und erstreckten sich über die gesamte Blockdimension.

Grid-Layouts unterstützen seit jeher Abstände zwischen Zeilen und Spalten, zunächst jedoch keine Dekorationen in diesen Abständen. Bevor Trennlinien für alle Layouts mit Abständen verfügbar wurden, waren zum Zeichnen von Linien zwischen Zeilen und Spalten in Grid- und Flexbox-Layouts Behelfslösungen erforderlich, etwa Hintergrundbilder, Rahmen um alle Elemente oder sogar absolut positionierte Overlays.

Mit dem Modul für CSS-Abstände können Sie Spalten- und Zeilenabstände für alle Layout-Container definieren, die Abstände unterstützen, und Trennlinien in der Mitte sowohl horizontaler als auch vertikaler Abstände zeichnen. Diese Trennlinien beeinflussen das Box-Modell nicht.

Dieses Beispiel zeigt die grundlegenden Funktionen für Abstandsdekorationen: Zwischen den Grid-Zeilen und -Spalten verlaufen Trennlinien in `lime` beziehungsweise `darkviolet`.

```css live-sample___basic live-sample___overlap live-sample___breaking live-sample___ends live-sample___visibility
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 60px;
  padding: 1rem;

  gap: 1.5rem;
  column-rule: thick solid darkviolet;
  row-rule: thick solid lime;
}
```

```css hidden live-sample___basic live-sample___overlap live-sample___breaking live-sample___ends live-sample___visibility
.grid {
  outline: 2px solid;
  margin: 1rem;
  font-family: monospace;
  font-size: 1.5em;
  background: #efefef;
}
.grid > div {
  outline: 1px solid;
  align-items: center;
  justify-content: center;
  display: flex;
  background: #e0e0e0;
}

@supports not (row-rule: solid thin darkviolet) {
  body::before {
    content: "Your browser doesn't support the row-rule property ";
    background-color: wheat;
    display: block;
    text-align: center;
    padding: 1rem 0;
  }
}
```

```html hidden live-sample___basic live-sample___overlap live-sample___breaking
<div class="grid">
  <div>1</div>
  <div>2</div>
  <div>3</div>
  <div>4</div>
  <div>5</div>
  <div>6</div>
</div>
```

{{EmbedLiveSample("Basic", "", "210")}}

## Größe von Abständen festlegen

Mit der Kurzschreibweise {{cssxref("gap")}} und ihren zugehörigen Eigenschaften ({{cssxref("column-gap")}} und {{cssxref("row-gap")}}) können Sie den Abstand zwischen benachbarten Spalten und Zeilen innerhalb eines Layouts festlegen. Dadurch entstehen die Abstände, in denen Trennlinien gezeichnet werden können.

- {{cssxref("column-gap")}}: Ein {{cssxref("&lt;line-width&gt;")}}- oder {{cssxref("&lt;length-percentage&gt;")}}-Wert. Dies kann eines der Schlüsselwörter `thin`, `medium` oder `thick` oder ein positiver {{cssxref("length")}}- beziehungsweise {{cssxref("percentage")}}-Wert sein. Die Eigenschaft legt die Breite des Abstands zwischen Spalten fest. Der Standardwert ist `0` in Flexbox- und Grid-Layouts und `1em` in mehrspaltigen Layouts.
- {{cssxref("row-gap")}}: Verwendet dieselben Werte wie `column-gap` und legt die Breite des Abstands zwischen Zeilen fest.
- {{cssxref("gap")}}: Legt mit einem oder zwei Werten gleichzeitig `row-gap` und `column-gap` fest, und zwar in dieser Reihenfolge.

Auch wenn diese Eigenschaften zunächst einfach erscheinen, unterscheiden sich die Standardgröße und die Behandlung von [Prozentwerten für Abstände](/de/docs/Web/CSS/Guides/Gaps/Defining_gaps#specifying_gap_values_as_percentages) je nach Layouttyp und danach, ob der Container eine feste Größe hat. Im Leitfaden [CSS-Abstände definieren](/de/docs/Web/CSS/Guides/Gaps/Defining_gaps) erfahren Sie, wie Sie Abstände in Grid-, Flexbox- und mehrspaltigen Layouts festlegen und wie Prozentwerte aufgelöst werden.

## Erscheinungsbild von Trennlinien festlegen

Die Eigenschaften `column-rule-*` und `row-rule-*` steuern Breite, Farbe und Stil von Trennlinien in Spalten- beziehungsweise Zeilenabständen. Die Kurzschreibweisen `rule-*` wenden dieselben Werte auf Spalten- und Zeilentrennlinien an.

Alle Eigenschaften in diesem Abschnitt akzeptieren eine durch Kommas getrennte Werteliste. So können die Abstandsdekorationen innerhalb eines Containers unterschiedlich aussehen. Mit der Funktion {{cssxref("repeat()")}} können Sie innerhalb der Liste Werte eine bestimmte Anzahl von Malen oder so oft wie nötig wiederholen, um alle Trennlinien zu gestalten.

Zu den Eigenschaften `column-rule-*` gehören:

- {{cssxref("column-rule")}}: Kurzschreibweise zum Festlegen von {{cssxref("line-width")}}, {{cssxref("line-style")}} und {{cssxref("&lt;color&gt;")}} der Spaltentrennlinien.
- {{cssxref("column-rule-color")}}: Legt die Farben der Spaltentrennlinien fest. Der Standardwert ist `currentcolor`.
- {{cssxref("column-rule-style")}}: Legt die Linienstile der Spaltentrennlinien fest. Mögliche Werte sind `solid`, `dashed`, `dotted`, `double`, `groove`, `ridge`, `inset`, `outset`, `none` und `hidden`.
- {{cssxref("column-rule-width")}}: Legt die Breiten der Spaltentrennlinien fest. Mögliche Werte sind `thin`, `medium` oder `thick` sowie ein positiver {{cssxref("length")}}-Wert.

Die folgenden Eigenschaften `row-rule-*` verwenden dieselbe Syntax wie ihre entsprechenden `column-rule-*`-Eigenschaften:

- {{cssxref("row-rule")}}: Kurzschreibweise zum Festlegen von `<line-width>`, `<line-style>` und `<color>` der Zeilentrennlinie.
- {{cssxref("row-rule-color")}}: Die Farben der Trennlinien in Zeilenabständen. Der Standardwert ist `currentcolor`.
- {{cssxref("row-rule-style")}}: Die Linienstile der Trennlinien in Zeilenabständen.
- {{cssxref("row-rule-width")}}: Die Breiten der Trennlinien in Zeilenabständen.

Die folgenden Kurzschreibweisen `rule-*` akzeptieren dieselben Werte wie ihre zugehörigen `column-*`-Eigenschaften und wenden dieselbe Werteliste auf beide Achsen an:

- {{cssxref("rule")}}: Setzt `column-rule` und `row-rule` auf denselben Wert.
- {{cssxref("rule-color")}}: Setzt `column-rule-color` und `row-rule-color` auf denselben Wert.
- {{cssxref("rule-style")}}: Setzt `column-rule-style` und `row-rule-style` auf denselben Wert.
- {{cssxref("rule-width")}}: Setzt `column-rule-width` und `row-rule-width` auf denselben Wert.

Weitere Informationen zum Festlegen von Farben, Breiten und Stilen der Trennlinien sowie zur Verwendung der Funktion `repeat()` finden Sie unter [CSS-Trennlinien in Abständen definieren](/de/docs/Web/CSS/Guides/Gaps/Defining_rules).

## Trennlinien in Segmente aufteilen

In Grid- und mehrspaltigen Layouts erstrecken sich Trennlinien standardmäßig über die gesamte Block- und Inline-Dimension des Containers. Mit den Eigenschaften `*-rule-break` können Linien, die sich über mehrere Zeilen oder Spalten erstrecken, in mehrere Segmente aufgeteilt werden. Mit den folgenden Eigenschaften legen Sie fest, ob Trennlinien an Schnittpunkten unterbrochen werden:

- {{cssxref("column-rule-break")}}: Die Schlüsselwörter `none`, `normal` und `intersection` legen fest, ob Spaltentrennlinien an Zeilenabständen unterbrochen werden oder durchgehend verlaufen.
- {{cssxref("row-rule-break")}}: Die Schlüsselwörter `none`, `normal` und `intersection` legen fest, ob Zeilentrennlinien an Spaltenabständen unterbrochen werden oder durchgehend verlaufen.
- {{cssxref("rule-break")}}: Setzt `column-rule-break` und `row-rule-break` auf denselben Wert.

Aufbauend auf dem ersten Beispiel haben wir hier die Zeilentrennlinien an den Spaltenabständen in separate Segmente aufgeteilt, während die Spaltentrennlinien durchgehend bleiben:

```css live-sample___breaking
.grid {
  column-rule-break: none;
  row-rule-break: intersection;
}
```

```css hidden live-sample___breaking
@supports not (rule-break: intersection) {
  body::before {
    content: "Your browser doesn't support the rule-break properties ";
  }
}
```

{{EmbedLiveSample("Breaking", "", "210")}}

Wenn Trennlinien unterbrochen werden, enden innere Segmente standardmäßig am Rand des Abstands, ohne in ihn hineinzuragen. Segmente, die an den Containerrand angrenzen, werden dagegen bis zum Rand der [Content-Box](/de/docs/Web/CSS/Reference/Values/box-edge#content-box) des Containers gezeichnet.

## Länge von Trennliniensegmenten steuern

Mit den Eigenschaften `*-rule-inset-*` können Sie Trennliniensegmente verkürzen oder verlängern. Sie verschieben die Segmentenden relativ zu den Positionen, an denen die Segmente normalerweise beginnen oder enden würden.

Standardmäßig werden durchgehende Trennlinien von einem Ende des Containers bis zum anderen gezeichnet. Wo keine weiteren Trennliniensegmente vorhanden sind, enden sie am Containerrand; diese Trennlinien haben zwei Segmentenden vom Typ _cap_. Der Anfang ist die _cap-start_-Kante, das Ende die _cap-end_-Kante.

Wird eine Trennlinie in Segmente aufgeteilt, hängt der Kantentyp davon ab, ob an der jeweiligen Kante weitere Trennliniensegmente zusammentreffen. Spaltentrennlinien schneiden Zeilentrennlinien an inneren _Verbindungsstellen_. Beginnt oder endet ein Trennliniensegment an einer inneren Verbindungsstelle mit weiteren Segmenten, handelt es sich bei diesen Kanten um _junction-start_- beziehungsweise _junction-end_-Kanten.

Die Eigenschaften `*-rule-inset-junction-*` legen die Endpunkte an Verbindungsstellen innerhalb von Abständen fest, an denen weitere Segmente vorhanden sind. Die Eigenschaften `*-rule-inset-cap-*` passen dagegen Endpunkte an, an denen keine weiteren Trennliniensegmente vorhanden sind. Dazu gehören Endpunkte an den Inline- und Blockkanten des Containers sowie an Schnittpunkten, an denen die Eigenschaft {{cssxref("rule-visibility-items")}} das Zeichnen weiterer Segmente verhindert.

Im folgenden Beispiel verlaufen die Spaltentrennlinien durchgehend, werden aber mithilfe der Kurzschreibweise {{cssxref("column-rule-inset-cap")}} oben und unten jeweils um `10px` verkürzt. Die Zeilentrennlinien werden durch die Eigenschaft `row-rule-break` an den Rändern der Spaltenabstände in Segmente aufgeteilt. Wir haben `row-rule-inset-cap` auf `-20px` gesetzt, um ihre Enden vom Typ _cap_ um `20px` nach außen zu verlängern. Außerdem haben wir {{cssxref("row-rule-inset-junction")}} auf `10px` gesetzt, um die Segmente an ihren Verbindungsstellen um `10px` zu verkürzen. Alternativ hätten wir die Kurzschreibweise {{cssxref("row-rule-inset")}} auf `-20px / 10px` setzen können. Damit werden die Einzüge für _cap_-Enden und Verbindungsstellen in dieser Reihenfolge festgelegt.

```css live-sample___ends
.grid {
  row-rule-break: intersection;
  column-rule-inset-cap: 10px;
  row-rule-inset-cap: -20px;
  row-rule-inset-junction: 10px;
}
```

```css hidden live-sample___ends
.grid {
  row-rule-style: solid;
}

@supports not (row-rule-inset-cap: -20px) {
  body::before {
    content: "Your browser doesn't support all the gap decoration properties.";
  }
}
```

```html hidden live-sample___ends
<div class="grid">
  <div>1</div>
  <div>2</div>
  <div>3</div>
  <div>4</div>
  <div>5</div>
  <div>6</div>
  <div>7</div>
  <div>8</div>
  <div>9</div>
</div>
```

{{EmbedLiveSample("ends", "", "320")}}

### Eigenschaften für Einzüge von Spaltentrennlinien

Mit den Eigenschaften `column-rule-inset-*` können Sie die Kanten vom Typ _cap_ und an Verbindungsstellen von Spaltensegmenten einrücken und so den Anfang, das Ende oder beides steuern.

#### Eigenschaften für Einzüge an _cap_-Enden von Spaltentrennlinien

Die Eigenschaften `column-rule-inset-cap-*` legen den Abstand zwischen einem Segmentende und dem Containerrand oder einer Verbindungsstelle innerhalb eines Abstands fest, an der keine weiteren Abstandsdekorationssegmente vorhanden sind. Positive Werte verkürzen das Segment, negative Werte verlängern es. Die Eigenschaften akzeptieren `<inset-value>`-Werte: entweder einen `<length-percentage>`-Wert oder das Schlüsselwort `overlap-join`. Ein `<length-percentage>`-Wert legt den Abstand zwischen der Ober- oder Unterkante des Spaltensegments und dem benachbarten Zeilenabstand beziehungsweise Containerrand fest. Das Schlüsselwort `overlap-join` wird für _cap_-Kanten zu `0` aufgelöst. Endet das Segment am Containerrand, werden Prozentwerte zu `0` aufgelöst. Andernfalls beziehen sich Prozentwerte auf die Größe des Zeilenabstands zuzüglich eines durch die Eigenschaft {{cssxref("align-content")}} hinzugefügten Abstands.

- {{cssxref("column-rule-inset-cap-end")}}: Legt den Abstand zwischen dem Ende des Spaltentrennliniensegments und – je nachdem, ob das Segment am oberen Containerrand oder an einer inneren Verbindungsstelle beginnt – der Anfangskante des Containers beziehungsweise der Unterkante des Zeilenzwischenraums fest.

- {{cssxref("column-rule-inset-cap-start")}}: Legt den Abstand zwischen dem Anfang beziehungsweise der Oberkante des Spaltentrennliniensegments und – je nachdem, ob das Segment am oberen Containerrand oder an einer inneren Verbindungsstelle beginnt – der Anfangskante des Containers beziehungsweise der Unterkante des Zeilenzwischenraums fest.

- {{cssxref("column-rule-inset-cap")}} als Kurzschreibweise: Legt sowohl `column-rule-inset-cap-start` als auch `column-rule-inset-cap-end` mit einem oder zwei `<inset-value>`-Werten fest. Wenn Sie nur einen Wert angeben, erhalten beide Eigenschaften diesen Wert. Bei zwei Werten legt der erste `column-rule-inset-cap-start` und der zweite `column-rule-inset-cap-end` fest.

#### Eigenschaften für Einzüge an Verbindungsstellen von Spaltentrennlinien

Die Eigenschaften `column-rule-inset-junction-*` legen den Abstand zwischen dem Segment und dem Rand des Zeilenzwischenraums an Verbindungsstellen mit anderen Trennliniensegmenten fest. Positive Werte verkürzen das Segment, während negative Werte und das Schlüsselwort `overlap-join` es verlängern. Prozentwerte beziehen sich auf die Größe des Zeilenabstands zuzüglich eines durch die Eigenschaft {{cssxref("align-content")}} hinzugefügten Abstands.

- {{cssxref("column-rule-inset-junction-end")}}: Legt den Abstand zwischen dem Ende beziehungsweise der Unterkante des Spaltentrennliniensegments und der Oberkante des Zeilenzwischenraums unterhalb des Segments fest.

- {{cssxref("column-rule-inset-junction-start")}}: Legt den Abstand zwischen dem Anfang beziehungsweise der Oberkante des Spaltentrennliniensegments und der Unterkante des Zeilenzwischenraums oberhalb des Segments fest.

- {{cssxref("column-rule-inset-junction")}} als Kurzschreibweise: Legt `column-rule-inset-junction-start` und `column-rule-inset-junction-end` mit einem oder zwei Werten fest. Wenn Sie nur einen Wert angeben, erhalten beide Eigenschaften diesen Wert. Bei zwei Werten legt der erste `column-rule-inset-junction-start` und der zweite `column-rule-inset-junction-end` fest.

#### Kurzschreibweisen für _cap_-Enden und Verbindungsstellen von Spaltentrennlinien

Mit den Eigenschaften `column-rule-inset-*` können Sie Einzüge an _cap_-Enden und Verbindungsstellen auf denselben Wert setzen. Mit der Kurzschreibweise `column-rule-inset` lassen sich für die Kanten dagegen unabhängige Werte festlegen:

- {{cssxref("column-rule-inset-end")}}: Ein einzelner `<inset-value>`-Wert setzt `column-rule-inset-cap-end` und `column-rule-inset-junction-end` auf denselben Wert.

- {{cssxref("column-rule-inset-start")}}: Ein einzelner `<inset-value>`-Wert setzt `column-rule-inset-cap-start` und `column-rule-inset-junction-start` auf denselben Wert.

- {{cssxref("column-rule-inset")}} als Kurzschreibweise: Legt `column-rule-inset-cap-start`, `column-rule-inset-cap-end`, `column-rule-inset-junction-start` und `column-rule-inset-junction-end` mit einem bis vier `<inset-value>`-Werten fest. Wenn sich die Einzüge an _cap_-Enden von denen an Verbindungsstellen unterscheiden sollen, trennen Sie die Werte mit einem Schrägstrich (`/`). Diese Eigenschaft bietet mehr Kontrolle als die Kurzschreibweisen `column-rule-inset-end` und `column-rule-inset-start`, da Sie für _cap_-Kanten und Kanten an Verbindungsstellen unterschiedliche Werte festlegen können.

### Eigenschaften für Einzüge von Zeilentrennlinien

Mit den Eigenschaften `row-rule-inset-*` können Sie Zeilensegmente verkürzen oder verlängern. Sie verschieben die Enden der Zeilensegmente relativ zu den Positionen, an denen die Segmente normalerweise beginnen oder enden würden. Ob die linke oder die rechte Kante die Anfangskante ist, hängt vom Schreibmodus ab: In von links nach rechts geschriebenen Sprachen wie Englisch ist die linke Kante der Anfang und die rechte Kante das Ende.

#### Eigenschaften für Einzüge an _cap_-Enden von Zeilentrennlinien

Wie die Eigenschaften `column-rule-inset-cap-*` legen auch die Eigenschaften `row-rule-inset-cap-*` den Abstand zwischen einer Segmentkante vom Typ _cap_ und dem Container oder einer Verbindungsstelle innerhalb eines Abstands fest, an der keine weiteren Segmente vorhanden sind. `<length-percentage>`-Werte legen den Abstand zwischen der linken oder rechten Kante des Segments und der rechten oder linken Kante des Spaltenzwischenraums an inneren Verbindungsstellen ohne weiteres Abstandsdekorationssegment beziehungsweise dem linken oder rechten Containerrand fest. Prozentwerte beziehen sich auf die Größe des angrenzenden Spaltenabstands zuzüglich eines durch die Eigenschaft {{cssxref("justify-content")}} hinzugefügten Abstands. Liegt das Segmentende am Containerrand, werden Prozentwerte zu `0` aufgelöst. Auch der Wert `overlap-join` wird zu `0` aufgelöst.

- {{cssxref("row-rule-inset-cap-end")}}: Legt den Abstand zwischen dem Ende des Zeilensegments und dem Containerrand oder dem Rand eines Spaltenabstands fest, an dem kein weiteres Abstandsdekorationssegment vorhanden ist. Ob es sich dabei um die linke oder rechte Kante des Segments handelt, hängt vom Schreibmodus ab.

- {{cssxref("row-rule-inset-cap-start")}}: Entspricht `row-rule-inset-cap-end`, gilt jedoch für die Anfangs- statt für die Endkante des Segments.

- {{cssxref("row-rule-inset-cap")}} als Kurzschreibweise: Ein oder zwei `<inset-value>`-Werte legen `row-rule-inset-cap-start` und `row-rule-inset-cap-end` fest. Wenn Sie nur einen Wert angeben, erhalten beide Eigenschaften diesen Wert. Bei zwei Werten wird `row-rule-inset-cap-start` auf den ersten und `row-rule-inset-cap-end` auf den zweiten Wert gesetzt.

#### Eigenschaften für Einzüge an Verbindungsstellen von Zeilentrennlinien

Die Eigenschaften `row-rule-inset-junction-*` legen den Abstand zwischen dem Segment und dem Rand des Spaltenzwischenraums an Verbindungsstellen mit anderen Trennliniensegmenten fest. Positive Werte verkürzen die Segmente, während negative Werte und das Schlüsselwort `overlap-join` sie verlängern. Prozentwerte beziehen sich auf die Größe des Spaltenabstands zuzüglich eines durch die Eigenschaft {{cssxref("justify-content")}} hinzugefügten Abstands.

- {{cssxref("row-rule-inset-junction-end")}}: Legt den Abstand zwischen dem Ende des Segments und dem Anfang des Spaltenabstands fest. Ob `end` die linke oder rechte Seite des Segments bezeichnet, hängt vom Schreibmodus ab.

- {{cssxref("row-rule-inset-junction-start")}}: Legt den Abstand zwischen dem Anfang des Segments und dem Ende des Spaltenabstands fest.

- {{cssxref("row-rule-inset-junction")}} als Kurzschreibweise: Ein oder zwei `<inset-value>`-Werte legen `row-rule-inset-junction-start` und `row-rule-inset-junction-end` fest. Wenn Sie nur einen Wert angeben, erhalten beide Eigenschaften diesen Wert. Bei zwei Werten legt der erste `row-rule-inset-junction-start` und der zweite `row-rule-inset-junction-end` fest.

#### Kurzschreibweisen für _cap_-Enden und Verbindungsstellen von Zeilentrennlinien

Mit den Eigenschaften `row-rule-inset-*` können Sie Einzüge an _cap_-Enden und Verbindungsstellen auf denselben Wert setzen. Mit der Kurzschreibweise `row-rule-inset` lassen sich für die Kanten von Zeilensegmenten dagegen unabhängige Werte festlegen:

- {{cssxref("row-rule-inset-end")}}: Setzt `row-rule-inset-cap-end` und `row-rule-inset-junction-end` auf denselben `<inset-value>`-Wert.

- {{cssxref("row-rule-inset-start")}}: Setzt `row-rule-inset-cap-start` und `row-rule-inset-junction-start` auf denselben `<inset-value>`-Wert.

- {{cssxref("row-rule-inset")}} als Kurzschreibweise: Legt `row-rule-inset-cap-start`, `row-rule-inset-cap-end`, `row-rule-inset-junction-start` und `row-rule-inset-junction-end` mit einem bis vier `<inset-value>`-Werten fest. Wenn sich die Einzüge an _cap_-Enden von denen an Verbindungsstellen unterscheiden sollen, trennen Sie die Werte mit einem Schrägstrich (`/`). Diese Eigenschaft bietet mehr Kontrolle als die Kurzschreibweisen `row-rule-inset-end` und `row-rule-inset-start`, da Sie für die Anfangs- und Endkanten an _cap_-Enden und Verbindungsstellen unterschiedliche Werte festlegen können.

### Kurzschreibweisen für Spalten und Zeilen

Wenn Sie Einzüge für Spalten und Zeilen auf dieselben Werte setzen möchten, können Sie eine `rule-inset-*`-Kurzschreibweise verwenden. Dazu gehören:

- {{cssxref("rule-inset-cap")}}: Setzt `column-rule-inset-cap` und `row-rule-inset-cap` auf denselben Wert.

- {{cssxref("rule-inset-junction")}}: Setzt `column-rule-inset-junction` und `row-rule-inset-junction` auf denselben Wert.

- {{cssxref("rule-inset-end")}}: Setzt `column-rule-inset-end` und `row-rule-inset-end` auf denselben Wert.

- {{cssxref("rule-inset-start")}}: Setzt `column-rule-inset-start` und `row-rule-inset-start` auf denselben Wert.

- {{cssxref("rule-inset")}}: Setzt `column-rule-inset` und `row-rule-inset` auf dieselben Werte. Die Eigenschaft legt `rule-inset-cap-start`, `rule-inset-cap-end`, `rule-inset-junction-start` und `rule-inset-junction-end` mit einem bis vier `<inset-value>`-Werten fest. Wenn sich die Einzüge an _cap_-Enden von denen an Verbindungsstellen unterscheiden sollen, trennen Sie die Werte mit einem Schrägstrich (`/`).

Weitere Informationen zu Einzügen von CSS-Trennlinien innerhalb von Abständen, einschließlich der Aufteilung von Trennlinien in Segmente und der Steuerung von Einzügen an _cap_-Enden und Verbindungsstellen, finden Sie unter [Einzüge von Trennlinien definieren](/de/docs/Web/CSS/Guides/Gaps/Rule_insets).

## Sichtbarkeit von Trennlinien steuern

Sie können festlegen, ob Trennliniensegmente in Bereichen von Abständen gezeichnet werden, die an leere Flächen angrenzen.

Beachten Sie in diesem Beispiel, dass neben den leeren Grid-Bereichen keine Trennliniensegmente gezeichnet werden.

```css live-sample___visibility
.grid {
  rule-visibility-items: between;
}
```

```css hidden live-sample___visibility
@supports not (rule-visibility-items: between) {
  body::before {
    content: "Your browser doesn't support the rule-visibility-items property.";
  }
}
```

```html hidden live-sample___visibility
<div class="grid">
  <div>1</div>
  <div>2</div>
  <div>3</div>
  <div>4</div>
  <div>5</div>
  <div>6</div>
  <div>7</div>
</div>
```

{{EmbedLiveSample("visibility", "", "340")}}

Die folgenden Eigenschaften steuern, ob Trennliniensegmente neben leeren Bereichen gezeichnet werden:

- {{cssxref("column-rule-visibility-items")}}: Legt fest, wo unterbrochene Spaltentrennliniensegmente gezeichnet werden: in allen Spaltenabständen, nur wenn mindestens einer der beiden angrenzenden Spaltenbereiche ein Element enthält, oder nur wenn beide angrenzenden Spaltenbereiche ein Element enthalten. Gültige Werte sind die Schlüsselwörter `all`, `around`, `between` und `normal`.
- {{cssxref("row-rule-visibility-items")}}: Entspricht `column-rule-visibility-items`, gilt jedoch für Zeilentrennliniensegmente.
- {{cssxref("rule-visibility-items")}}: Setzt `column-rule-visibility-items` und `row-rule-visibility-items` auf denselben Wert.

## Überlappung von Trennlinien steuern

Wenn Zeilen- und Spaltentrennlinien durchgehend verlaufen, überlappen sie sich an ihren Schnittpunkten. In Segmente aufgeteilte Trennlinien überlappen sich ebenfalls, wenn ihre Einzüge an Verbindungsstellen auf `overlap-join` gesetzt sind. Abhängig von der Größe des Abstands, der Breite der Trennlinie und dem Einzugswert können auch negative Einzüge dazu führen, dass sich Trennliniensegmente überlappen. Mit der Eigenschaft {{cssxref("rule-overlap")}} können Sie festlegen, ob Zeilentrennlinien über Spaltentrennlinien gezeichnet werden oder umgekehrt.

Aufbauend auf dem ersten Beispiel auf dieser Seite haben wir festgelegt, dass Spaltentrennlinien an Schnittpunkten über den Zeilentrennlinien gezeichnet werden.

```css live-sample___overlap
.grid {
  rule-overlap: column-over-row;
}
```

```css hidden live-sample___overlap
@supports not (rule-overlap: row-over-column) {
  body::before {
    content: "Your browser doesn't support the rule-overlap property ";
  }
}
```

{{EmbedLiveSample("overlap", "", "210")}}

- {{cssxref("rule-overlap")}}: Legt mit dem Schlüsselwort `row-over-column` oder `column-over-row` die Zeichenreihenfolge an Stellen fest, an denen sich Zeilen- und Spaltentrennlinien überlappen.

## Siehe auch

- [CSS-Abstände definieren](/de/docs/Web/CSS/Guides/Gaps/Defining_gaps)
- [CSS-Trennlinien definieren](/de/docs/Web/CSS/Guides/Gaps/Defining_rules)
- Modul [CSS-Abstände](/de/docs/Web/CSS/Guides/Gaps)
- [Elemente in einem Flex-Container ausrichten](/de/docs/Web/CSS/Guides/Flexible_box_layout/Aligning_items)
- [Box-Ausrichtung im Grid-Layout](/de/docs/Web/CSS/Guides/Box_alignment/In_grid_layout)
