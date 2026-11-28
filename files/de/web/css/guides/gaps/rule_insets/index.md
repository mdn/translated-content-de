---
title: Abstände an den Enden von Linien festlegen
short-title: Abstände an den Enden von Linien festlegen
slug: Web/CSS/Guides/Gaps/Rule_insets
l10n:
  sourceCommit: 19fbab455d3289be83e951798d5da060711a7291
---

Wenn Sie [Grid-](/de/docs/Web/CSS/Guides/Grid_layout), [Flexbox-](/de/docs/Web/CSS/Guides/Flexible_box_layout) oder [mehrspaltige Layouts](/de/docs/Web/CSS/Guides/Multicol_layout) mit [CSS-Gap-Eigenschaften](/de/docs/Web/CSS/Guides/Gaps#properties) erstellen, können Sie die Abstände zwischen Spalten und Zeilen sowie die darin verlaufenden Trennlinien (_rules_) festlegen und steuern. Die Enden dieser Linien lassen sich nach innen oder außen versetzen. Linien, die Zwischenräume kreuzen, können zudem an jeder Kreuzung in Segmente unterteilt werden. Auch die Enden dieser Segmente lassen sich nach innen oder außen versetzen. Dieser Leitfaden erklärt, wie Sie die Endpunkte von Linien und Liniensegmenten versetzen.

## Überblick

Standardmäßig gibt es zwischen Grid-Zeilen, Grid-Spalten, Flex-Zeilen und Flex-Elementen keine Abstände. In mehrspaltigen Layouts beträgt der Abstand zwischen Spalten dagegen `1em`. Mit der Kurzschreibweise {{cssxref("gap")}} und ihren Einzel-Eigenschaften können Sie den Abstand zwischen benachbarten Spalten und Zeilen sowie zwischen Flex-Elementen innerhalb eines Layouts steuern. Unter [CSS-Abstände festlegen](/de/docs/Web/CSS/Guides/Gaps/Defining_gaps) erfahren Sie, wie Sie Abstände in Grid-, Flexbox- und mehrspaltigen Layouts definieren.

Standardmäßig wird zwischen Zeilen und Spalten nur Leerraum eingefügt. Mit der Kurzschreibweise {{cssxref("rule")}} und ihren Einzel-Eigenschaften können Sie innerhalb der Abstände eine Trennlinie hinzufügen und deren Farbe, Breite und Stil festlegen. Damit die Linie dargestellt wird, muss ihr Stil sichtbar sein. Weitere Informationen finden Sie unter [CSS-Trennlinien in Abständen definieren](/de/docs/Web/CSS/Guides/Gaps/Defining_rules).

In Grid- und mehrspaltigen Layouts erstrecken sich Zeilen- und Spaltentrennlinien standardmäßig über die gesamte Breite der Zeile beziehungsweise die gesamte Höhe der Spalte. In Flexbox erstrecken sich die Trennlinien zwischen Flex-Zeilen über den gesamten Container. Standardmäßig beginnen und enden diese Linien am Rand der [Content-Box](/de/docs/Web/CSS/Reference/Values/box-edge#content-box) des Containers. Mit den Eigenschaften `*-rule-inset-cap-*` des CSS-Gap-Moduls können Sie den Anfang und das Ende dieser ununterbrochenen Linien nach innen oder außen versetzen.

Trennlinien zwischen Flex-Elementen in mehrzeiligen Flex-Containern erstrecken sich nicht über den gesamten Container. Stattdessen reichen die Liniensegmente zwischen den Flex-Elementen über die Querachse der jeweiligen Flex-Zeile. Wenn sowohl horizontale als auch vertikale Trennlinien festgelegt sind und sich kreuzen, werden die Linien in **Segmente** unterteilt. Auch Liniensegmente können an einer oder beiden Seiten nach innen oder außen versetzt werden. Mit den Eigenschaften `*-rule-inset-junction-*` des CSS-Gap-Moduls können Sie den Anfang und das Ende solcher Segmente an inneren Kreuzungspunkten versetzen, an denen ein Segment auf ein anderes trifft oder es kreuzt. Die Eigenschaften `*-rule-inset-cap-*` dienen dagegen zum Versetzen der Enden am Containerrand und an Kreuzungspunkten, an denen kein anderes Liniensegment auf das Segment trifft oder es kreuzt.

## Linien in Segmente unterteilen

Mit den Eigenschaften `*-rule-break` können Sie Linien, die sich über mehrere Zeilen oder Spalten erstrecken, in mehrere Segmente unterteilen. Das Verhalten an jeder Kreuzung legen Sie mit den folgenden Eigenschaften fest:

- {{cssxref("column-rule-break")}}: Die Schlüsselwörter `none`, `normal` und `intersection` bestimmen, ob Spaltentrennlinien an Zeilenabständen unterbrochen werden oder durchgehend verlaufen.
- {{cssxref("row-rule-break")}}: Bestimmt, ob Zeilentrennlinien an Spaltenabständen unterbrochen werden oder durchgehend verlaufen; akzeptiert dieselben Werte wie `column-rule-break`.
- {{cssxref("rule-break")}}: Setzt `column-rule-break` und `row-rule-break` auf denselben Wert.

In dieser Demonstration können Sie Zeilen- oder Spaltentrennlinien – oder beide – an den Kreuzungen von Zeilen- und Spaltenabständen in einzelne Segmente unterteilen oder durchgehend lassen.

```css hidden live-sample___overlap live-sample___breaking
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

```css hidden live-sample___overlap live-sample___breaking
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
```

```html hidden live-sample___overlap live-sample___breaking
<div class="grid">
  <div>1</div>
  <div>2</div>
  <div>3</div>
  <div>4</div>
  <div>5</div>
  <div>6</div>
</div>
```

```html hidden live-sample___breaking
<fieldset>
  <legend>Change the rule-break values</legend>
  <label for="crb">column-rule-break</label>
  <select id="crb">
    <option selected>none</option>
    <option>normal</option>
    <option>intersection</option>
  </select>
  <label for="rrb">row-rule-break</label>
  <select id="rrb">
    <option>none</option>
    <option>normal</option>
    <option selected>intersection</option>
  </select>
</fieldset>
```

```css live-sample___breaking
.grid {
  column-rule-break: none;
  row-rule-break: intersection;
}
```

```css hidden live-sample___breaking
body:has(#crb option:nth-of-type(2):checked) .grid {
  column-rule-break: normal;
}
body:has(#crb option:nth-of-type(3):checked) .grid {
  column-rule-break: intersection;
}
body:has(#rrb option:nth-of-type(1):checked) .grid {
  row-rule-break: none;
}
body:has(#rrb option:nth-of-type(2):checked) .grid {
  row-rule-break: normal;
}
fieldset {
  margin: calc(1em - 1px);
}
label,
option {
  font-family: monospace;
}
```

```css hidden live-sample___breaking
@supports not (rule-break: intersection) {
  body::before {
    content: "Your browser doesn't support the rule-break properties ";
  }
}
```

{{EmbedLiveSample("Breaking", "", "280")}}

Ändern Sie die Eigenschaften `column-rule-break` und `row-rule-break`. Die Kästen in der Demonstration sind mit CSS Grid angeordnet. Hier verhält sich das standardmäßige Schlüsselwort `normal` wie `none`, wodurch sich die Trennlinien in den Abständen überlagern. Mit `intersection` werden die Linien in Segmente unterteilt.

Auch bei Abständen in Flex-Containern verhält sich `normal` wie `none`. In mehrspaltigen Layouts verhält es sich dagegen wie `intersection`.

Die Enden jeder Linie und jedes Liniensegments lassen sich nach innen oder außen versetzen. Im weiteren Verlauf dieses Leitfadens werden die verschiedenen Endpunkte und ihre Steuerung beschrieben.

## Endpunkte von Liniensegmenten

Wenn ein Segment an einen Abstand angrenzt, endet es standardmäßig am Rand dieses Abstands, ohne in ihn hineinzuragen. Segmente, die an den Containerrand angrenzen, werden bis zum Rand der [Content-Box](/de/docs/Web/CSS/Reference/Values/box-edge#content-box) des Containers gezeichnet. Sie können die Enden jedes Liniensegments nach innen oder außen versetzen.

### Junction- und Cap-Endpunkte

Es gibt zwei Arten von Segmentendpunkten: **Junction** und **Cap**. Wenn eine Linie in Segmente unterteilt wird, hängt die Art des Endpunkts davon ab, ob an dem Rand des Abstands, an dem das Segment endet, weitere Liniensegmente auf ihn treffen. Trennlinien kreuzen sich an inneren _Junctions_.

Segmentendpunkte an Kreuzungen von Abständen, an denen weitere Segmente vorhanden sind, sind _Junction_-Endpunkte.

```html hidden live-sample___cap live-sample___junction live-sample___start live-sample___end live-sample___length live-sample___percent
<div id="container">
  <i>A</i>
  <i>B</i>
  <i>C</i>
  <i>D</i>
  <i>E</i>
  <i>F</i>
  <i>G</i>
  <i>H</i>
  <i>I</i>
  <i>J</i>
  <i>K</i>
  <i>L</i>
  <i>M</i>
  <i>N</i>
  <i>O</i>
  <i>P</i>
  <i>Q</i>

  <i id="x">X</i>
  <i id="y">Y</i>
  <i id="z">Z</i>
  <i id="bang">!</i>
</div>
```

```css hidden live-sample___cap live-sample___junction live-sample___start live-sample___end live-sample___length live-sample___percent
#container {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  rule: solid thick magenta;
  column-rule-color: rebeccapurple;
  gap: 1em;
  rule-break: intersection;
  rule-overlap: column-over-row;
  rule-visibility-items: between;
  border: 1px solid rebeccapurple;
  overflow: visible;
  margin: 1em;
}
#container i {
  padding: 8px;
  border: 1px dashed;
}
#x {
  grid-column: 3 / 4;
  grid-row: 4 / 5;
}
#y {
  grid-column: 4 / 5;
  grid-row: 4 / 5;
}
#z {
  grid-column: 5 / 6;
  grid-row: 4 / 5;
}
#bang {
  grid-column: 6 / 7;
  grid-row: 4 / 5;
}

@supports not (rule-inset: 10px) {
  body::before {
    content: "Your browser doesn't support the rule-inset properties ";
  }
}
```

```html hidden live-sample___junction
<p>
  <label
    >Change the <code>rule-inset-junction</code> value:
    <input type="range" min="-20" max="20" id="v" data-unit="px"
  /></label>
  <output></output>
</p>
```

```html hidden live-sample___cap
<p>
  <label
    >Change the <code>rule-inset-cap</code> value:
    <input type="range" min="-20" max="20" id="v" data-unit="px"
  /></label>
  <output></output>
</p>
```

```html hidden live-sample___start
<p>
  <label
    >Change the <code>rule-inset-start</code> value:
    <input type="range" min="-20" max="20" id="v" data-unit="px"
  /></label>
  <output></output>
</p>
```

```html hidden live-sample___end
<p>
  <label
    >Change the <code>rule-inset-end</code> value:
    <input type="range" min="-20" max="20" id="v" data-unit="px"
  /></label>
  <output></output>
</p>
```

```html hidden live-sample___length
<p>
  <label
    >Change the <code>rule-inset</code> value:
    <input type="range" min="-20" max="20" id="v" data-unit="px"
  /></label>
  <output></output>
</p>
```

```html hidden live-sample___percent
<p>
  <label
    >Change the <code>rule-inset</code> value:
    <input type="range" min="-50" max="50" step="5" id="v" data-unit="%"
  /></label>
  <output></output>
</p>
```

```js hidden live-sample___cap live-sample___junction live-sample___start live-sample___end live-sample___length live-sample___percent
const inset = document.getElementById("v");
const container = document.getElementById("container");
const o = document.querySelector("output");

function magic() {
  const val = `${inset.value}${inset.dataset["unit"]}`;
  o.innerText = val;
  return val;
}
```

```js hidden live-sample___junction
inset.addEventListener("input", () => {
  container.style.ruleInsetJunction = magic();
});
```

```js hidden live-sample___cap
inset.addEventListener("input", () => {
  container.style.ruleInsetCap = magic();
});
```

```js hidden live-sample___start
inset.addEventListener("input", () => {
  container.style.ruleInsetStart = magic();
});
```

```js hidden live-sample___end
inset.addEventListener("input", () => {
  container.style.ruleInsetEnd = magic();
});
```

```js hidden live-sample___length live-sample___percent
inset.addEventListener("input", () => {
  container.style.ruleInset = magic();
});
```

Ändern Sie den Wert der Kurzschreibweise {{cssxref("rule-inset-junction")}}, um die Junction-Endpunkte der Segmente sichtbar zu machen:

{{EmbedLiveSample("junction", "", "280")}}

Segmentendpunkte, die keine Junction-Endpunkte sind, heißen _Cap_-Endpunkte. Dazu gehören Endpunkte an den Inline- und Blockrändern des Containers sowie an Kreuzungen, an denen die Eigenschaft {{cssxref("rule-visibility-items")}} verhindert, dass weitere Segmente gezeichnet werden. Wenn sich eine Linie ohne Unterbrechung über die gesamte Breite oder Höhe des Containers erstreckt, sind beide Endpunkte Cap-Endpunkte.

Ein Endpunkt am Containerrand ist immer ein Cap-Endpunkt. Alle Endpunkte an inneren Kreuzungen von Abständen sind Junction-Endpunkte, sofern dort weitere Segmente vorhanden sind. Weitere Segmente fehlen dort nur, wenn Trennlinien aufgrund der Kurzschreibweise [`rule-visibility-items`](#controlling-rule-visibility) oder ihrer Einzel-Eigenschaften nicht gezeichnet werden.

Ändern Sie den Wert der Kurzschreibweise {{cssxref("rule-inset-cap")}}, um die Cap-Endpunkte der Segmente sichtbar zu machen:

{{EmbedLiveSample("cap", "", "280")}}

### Start- und Endpunkte

Jede Linie und jedes Liniensegment hat zwei Endpunkte: einen **Start** und ein **Ende**.

Bei Spaltentrennlinien und ihren Segmenten liegt der _Start_ am oberen Rand und das _Ende_ am unteren Rand. Bei durchgehenden Spaltentrennlinien liegt der _Cap-Start_-Endpunkt am oberen Containerrand und der _Cap-End_-Endpunkt am unteren. Liegt der obere oder untere Endpunkt eines Spaltentrennliniensegments an einer inneren Kreuzung, an der weitere Liniensegmente vorhanden sind, handelt es sich entsprechend um einen _Junction-Start_- oder _Junction-End_-Endpunkt. Ist an der inneren Kreuzung keine weitere Trennlinie vorhanden, handelt es sich um einen _Cap-Start_- oder _Cap-End_-Endpunkt, nicht um einen Junction-Endpunkt.

Bei Zeilentrennlinien und ihren Segmenten hängt es vom Schreibmodus ab, ob der _Start_-Endpunkt links oder rechts liegt. In von links nach rechts geschriebenen Sprachen wie Englisch liegt der _Start_ links und das _Ende_ rechts. In von rechts nach links geschriebenen Sprachen wie Arabisch und Hebräisch liegt der _Start_ rechts und das _Ende_ links. Wenn ein Zeilentrennliniensegment an einer inneren Kreuzung mit weiteren Liniensegmenten beginnt oder endet, sind diese Endpunkte entsprechend _Cap-Start_ und _Cap-End_. Endpunkte von Spaltentrennliniensegmenten an inneren Kreuzungen ohne weitere Liniensegmente sind entweder _Cap-Start_ oder _Cap-End_.

Ändern Sie den Wert der Kurzschreibweise {{cssxref("rule-inset-start")}}, um die Start-Endpunkte der Segmente sichtbar zu machen:

{{EmbedLiveSample("start", "", "280")}}

Ändern Sie den Wert der Kurzschreibweise {{cssxref("rule-inset-end")}}, um die End-Endpunkte der Segmente sichtbar zu machen:

{{EmbedLiveSample("end", "", "280")}}

An den Start- und Endrändern des Containers befinden sich niemals Junction-Endpunkte; dort handelt es sich immer um Cap-Endpunkte.

## Segmentendpunkte versetzen

Standardmäßig werden durchgehende Trennlinien von einem Ende des Containers zum anderen gezeichnet. Liniensegmente verlaufen vom Rand eines Abstands zum nächsten oder bis zum Containerrand. Mit einzelnen `*-rule-inset-*`-CSS-Eigenschaften wie `row-rule-inset-cap-end` können Sie die `-start`- und `-end`-Endpunkte sowie die `-cap`- und `-junction`-Endpunkte sowohl von `column-`- als auch von `row-`-Trennlinien versetzen. Daneben gibt es mehrere Kurzschreibweisen für Kombinationen dieser acht einzelnen Eigenschaften.

### Die Einzel-Eigenschaften von `rule-inset`

Die Einzel-Eigenschaften folgen dem Muster `[ column | row ]-rule-inset-[ cap | junction ]-[start | end ]`.

Mit den `column-rule-inset-*`-Eigenschaften, darunter {{cssxref("column-rule-inset-cap-end")}}, {{cssxref("column-rule-inset-cap-start")}}, {{cssxref("column-rule-inset-junction-end")}} und {{cssxref("column-rule-inset-junction-start")}}, können Sie Cap- oder Junction-Endpunkte von Spaltensegmenten versetzen. Jede Einzel-Eigenschaft steuert entweder deren Start- oder deren Endpunkte.

Entsprechend können Sie mit den `row-rule-inset-*`-Eigenschaften, darunter {{cssxref("row-rule-inset-cap-end")}}, {{cssxref("row-rule-inset-cap-start")}}, {{cssxref("row-rule-inset-junction-end")}} und {{cssxref("row-rule-inset-junction-start")}}, die Cap- oder Junction-Endpunkte von Zeilensegmenten versetzen und dabei deren Start- oder Endpunkte steuern.

Jede Einzel-Eigenschaft akzeptiert einen `<inset-value>`: entweder einen {{cssxref("length-percentage")}}-Wert oder das Schlüsselwort `overlap-join`. Längenwerte verhalten sich bei Cap- und Junction-Endpunkten gleich. Prozentwerte und das Schlüsselwort `overlap-join` versetzen Junction-Endpunkte, ergeben für Cap-Endpunkte jedoch `0`.

### Längenwerte für den Versatz

Längenwerte versetzen Segmente um den angegebenen Betrag. Positive `<length>`-Werte verkürzen das Segment um diesen Betrag. Negative Werte bewirken einen Versatz nach außen: Junction-Segmente werden in den an ihren Endpunkt angrenzenden Abstand verlängert, während Cap-Segmente am Containerrand über die Content-Box des Elements hinausreichen.

{{EmbedLiveSample("length", "", "280")}}

### Prozentwerte für den Versatz

Die Wirkung von Prozentwerten hängt davon ab, ob der Segmentendpunkt an den Containerrand oder an einen Abstand angrenzt. Am Containerrand beziehen sich Prozentwerte auf 0. Daher können sie Cap-Endpunkte niemals über die Content-Box des Containers hinausragen lassen.

Bei inneren Segmentendpunkten beziehen sich Prozentwerte auf den Abstand an der jeweiligen Seite: für innere Endpunkte von Spaltensegmenten auf die Größe von {{cssxref("row-gap")}} und für innere Endpunkte von Zeilensegmenten auf die Größe von {{cssxref("column-gap")}}.

Mit `column-rule-inset-end: -50%` wird das untere Ende eines Junction-Segments um die Hälfte des darunterliegenden Zeilenabstands versetzt – unabhängig davon, wie groß dieser Abstand ist.

{{EmbedLiveSample("percent", "", "280")}}

### Das Schlüsselwort `overlap-join`

Wenn Zeilen- und Spaltentrennlinien nicht unterbrochen werden, überlagern sie sich an ihren Kreuzungen. Unterbrochene Linien mit Junction-Endpunkten, für die `overlap-join` festgelegt ist, überlagern sich ebenfalls, sofern an der inneren Kreuzung ein senkrecht verlaufendes Segment auf den Segmentendpunkt trifft.

Der Wert `overlap-join` versetzt das Ende innerer Segmente so, dass es mit der gegenüberliegenden Kante der senkrecht zum Segment verlaufenden Trennlinie abschließt. Der Wert entspricht der Hälfte der Abstandsgröße – wodurch das Segment bis zur Mitte des Abstands reicht – zuzüglich der Hälfte der Linienbreite.

Wenn beispielsweise `column-rule-inset-start` auf `overlap-join` gesetzt ist, reichen die Start-Endpunkte der Junction-Segmente nach oben in den Zeilenabstand hinein. Dort treffen sie auf die obere Kante der in diesem Abstand gezeichneten Zeilentrennlinie und schließen an sie an.

Bei einem Cap-Endpunkt ergibt das Schlüsselwort `overlap-join` den Wert `0`. Am Containerrand ist das zu erwarten. Auch bei inneren Cap-Segmenten ist dies sinnvoll, da an der inneren Kreuzung keine senkrechte Trennlinie vorhanden ist, mit der sich das Segment überlagern könnte.

```html hidden live-sample___overlap
<p>
  <label
    ><input type="checkbox" id="v" /> Set the
    <code>rule-inset-start</code> value to <code>overlap-join</code></label
  >
</p>
```

```css hidden live-sample___overlap
.grid {
  column-rule-break: intersection;
  rule-width: 10px;
  rule-overlap: column-over-row;
}
:has(#v:checked) .grid {
  rule-inset-start: overlap-join;
}
p {
  margin-left: 1em;
}
```

Setzen Sie in dieser Demonstration die Kurzschreibweise `rule-inset-start` auf `overlap-join`, um die Wirkung zu sehen.

{{EmbedLiveSample("overlap", "", "240")}}

## Kurzschreibweisen

Neben den acht Einzel-Eigenschaften gibt es 15 Kurzschreibweisen.

### Einen Wert für Start- _oder_ Endpunkte, Zeilen- _oder_ Spaltensegmente sowie Cap- _und_ Junction-Endpunkte festlegen

Die folgenden Kurzschreibweisen akzeptieren einen einzelnen `<inset-value>`. Sie setzen den Versatz sowohl für Cap- als auch für Junction-Endpunkte am Start oder Ende von Spalten- oder Zeilensegmenten auf denselben Wert:

- {{cssxref("column-rule-inset-end")}}: Setzt `column-rule-inset-cap-end` und `column-rule-inset-junction-end` auf denselben Wert und legt damit den Versatz der unteren Endpunkte aller Spaltensegmente fest.

- {{cssxref("column-rule-inset-start")}}: Setzt `column-rule-inset-cap-start` und `column-rule-inset-junction-start` auf denselben Wert und legt damit den Versatz der oberen Endpunkte aller Spaltensegmente fest.

- {{cssxref("row-rule-inset-end")}}: Legt den Versatz der Endpunkte aller Zeilensegmente fest, indem `row-rule-inset-cap-end` und `row-rule-inset-junction-end` auf denselben Wert gesetzt werden.

- {{cssxref("row-rule-inset-start")}}: Legt den Versatz der Startpunkte aller Zeilensegmente fest, indem `row-rule-inset-cap-start` und `row-rule-inset-junction-start` auf denselben Wert gesetzt werden.

### Einen Wert für Cap- _oder_ Junction-Endpunkte, Zeilen- _oder_ Spaltensegmente sowie Start- _und_ Endpunkte festlegen

Mit den folgenden Kurzschreibweisen können Sie die Start- und Endpunkte eines bestimmten Typs bei Zeilen- oder Spaltensegmenten versetzen. Für Start- und Endpunkte können Sie denselben oder zwei unterschiedliche Werte festlegen:

- {{cssxref("column-rule-inset-cap")}}: Legt die Eigenschaften `column-rule-inset-cap-start` und `column-rule-inset-cap-end` fest. Geben Sie nur einen Wert an, werden beide Eigenschaften auf diesen Wert gesetzt. Bei zwei Werten legt der erste `column-rule-inset-cap-start` und der zweite `column-rule-inset-cap-end` fest.

- {{cssxref("column-rule-inset-junction")}}: Legt die Eigenschaften `column-rule-inset-junction-start` und `column-rule-inset-junction-end` fest. Geben Sie nur einen Wert an, werden beide Eigenschaften auf diesen Wert gesetzt. Bei zwei Werten legt der erste `column-rule-inset-junction-start` und der zweite `column-rule-inset-junction-end` fest.

- {{cssxref("row-rule-inset-cap")}}: Legt die Werte für `row-rule-inset-cap-start` und `row-rule-inset-cap-end` fest. Geben Sie nur einen Wert an, werden beide Eigenschaften auf diesen Wert gesetzt. Bei zwei Werten erhält `row-rule-inset-cap-start` den ersten und `row-rule-inset-cap-end` den zweiten Wert.

- {{cssxref("row-rule-inset-junction")}}: Legt die Werte für `row-rule-inset-junction-start` und `row-rule-inset-junction-end` fest. Geben Sie nur einen Wert an, werden beide Eigenschaften auf diesen Wert gesetzt. Bei zwei Werten legt der erste `row-rule-inset-junction-start` und der zweite `row-rule-inset-junction-end` fest.

### Kurzschreibweisen für Spalten und Zeilen

Mit den folgenden Kurzschreibweisen können Sie jeweils zwei der zuvor beschriebenen Kurzschreibweisen gleichzeitig festlegen: entweder für alle Endpunkte eines bestimmten Typs oder für alle Start- beziehungsweise Endpunkte. Auch diese Kurzschreibweisen akzeptieren einen oder zwei Werte:

- {{cssxref("rule-inset-cap")}}: Setzt `column-rule-inset-cap` und `row-rule-inset-cap` auf denselben Wert.

- {{cssxref("rule-inset-junction")}}: Setzt `column-rule-inset-junction` und `row-rule-inset-junction` auf denselben Wert.

- {{cssxref("rule-inset-end")}}: Setzt `column-rule-inset-end` und `row-rule-inset-end` auf denselben Wert.

- {{cssxref("rule-inset-start")}}: Setzt `column-rule-inset-start` und `row-rule-inset-start` auf denselben Wert.

### Die `rule-inset`-Kurzschreibweisen

Drei Kurzschreibweisen versetzen alle Endpunkte von Spaltensegmenten, Zeilensegmenten oder beiden. Sie bieten mehr Kontrolle als die Kurzschreibweisen für Ende, Start, Cap oder Junction, da Sie für vier Endpunkttypen unterschiedliche Werte festlegen können.

- {{cssxref("row-rule-inset")}}: Legt die Eigenschaften `row-rule-inset-cap-start`, `row-rule-inset-cap-end`, `row-rule-inset-junction-start` und `row-rule-inset-junction-end` mit einem bis vier `<inset-value>`-Werten fest. Wenn Sie für Cap- und Junction-Endpunkte unterschiedliche Versatzwerte festlegen, trennen Sie diese durch einen Schrägstrich (`/`).

- {{cssxref("column-rule-inset")}}: Legt die Eigenschaften `column-rule-inset-cap-start`, `column-rule-inset-cap-end`, `column-rule-inset-junction-start` und `column-rule-inset-junction-end` mit einem bis vier `<inset-value>`-Werten fest. Wenn Sie für Cap- und Junction-Endpunkte unterschiedliche Versatzwerte festlegen, trennen Sie diese durch einen Schrägstrich (`/`).

- {{cssxref("rule-inset")}}: Setzt die Eigenschaften `column-rule-inset` und `row-rule-inset` auf dieselben Werte. Legt die Eigenschaften `rule-inset-cap-start`, `rule-inset-cap-end`, `rule-inset-junction-start` und `rule-inset-junction-end` mit einem bis vier `<inset-value>`-Werten fest. Wenn Sie für Cap- und Junction-Endpunkte unterschiedliche Versatzwerte festlegen, trennen Sie diese durch einen Schrägstrich (`/`).

Angesichts von 23 Eigenschaften ist es überraschend, dass es keine Kurzschreibweise gibt, mit der sich acht verschiedene Werte festlegen lassen.

## Siehe auch

- [CSS-Abstände festlegen](/de/docs/Web/CSS/Guides/Gaps/Defining_gaps)
- [CSS-Trennlinien definieren](/de/docs/Web/CSS/Guides/Gaps/Defining_rules)
- Modul [CSS-Abstände](/de/docs/Web/CSS/Guides/Gaps)
