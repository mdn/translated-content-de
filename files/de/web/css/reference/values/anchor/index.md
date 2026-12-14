---
title: CSS-Funktion `anchor()`
short-title: anchor()
slug: Web/CSS/Reference/Values/anchor
l10n:
  sourceCommit: 06dfc38cc06d4d3ee2cfec09e16cf453e76e4065
---

Die [CSS](/de/docs/Web/CSS)-[Funktion](/de/docs/Web/CSS/Reference/Values/Functions) **`anchor()`** kann in den Werten der [Inset-Eigenschaften](#eigenschaften_die_anchor-funktionswerte_akzeptieren) eines **relativ zu einem Anker positionierten** Elements verwendet werden. Sie gibt einen Längenwert zurück, der sich auf die Position der Kanten des zugehörigen Ankerelements bezieht.

## Syntax

```css
/* side or percentage */
top: anchor(bottom);
top: anchor(50%);
top: calc(anchor(bottom) + 10px);
inset-block-end: anchor(start);

/* side of named anchor */
top: anchor(--my-anchor bottom);
inset-block-end: anchor(--my-anchor start);

/* side of named anchor with fallback */
top: anchor(--my-anchor bottom, 50%);
inset-block-end: anchor(--my-anchor start, 200px);
left: calc(anchor(--my-anchor right, 0%) + 10px);
```

### Parameter

Die Syntax der Funktion `anchor()` lautet:

```plain
anchor(<anchor-name> <anchor-side>, <length-percentage>)
```

Die Parameter sind:

- `<anchor-name>` {{optional_inline}}
  - : Der Wert der Eigenschaft {{cssxref("anchor-name")}} eines Ankerelements, relativ zu dem Sie eine Seite des Elements positionieren möchten. Dies ist ein `<dashed-ident>`-Wert. Wird er weggelassen, wird der **Standardanker** des Elements verwendet, auf den seine Eigenschaft {{cssxref("position-anchor")}} verweist oder der dem Element über das HTML-Attribut [`anchor`](/de/docs/Web/HTML/Reference/Global_attributes/anchor) zugeordnet ist.

    > [!NOTE]
    > Die Angabe eines `<anchor-name>` innerhalb einer `anchor()`-Funktion ordnet einem Element keinen Anker zu; sie positioniert das Element lediglich relativ zu diesem Anker. Für die Zuordnung ist weiterhin die CSS-Eigenschaft {{cssxref("position-anchor")}} oder das HTML-Attribut [`anchor`](/de/docs/Web/HTML/Reference/Global_attributes/anchor) erforderlich.

- `<anchor-side>`
  - : Gibt die Seite des Ankers oder den relativen Abstand von der `start`-Seite an, auf die sich die Positionierung des Elements bezieht. Wird ein physischer oder logischer Wert verwendet, der mit der Inset-Eigenschaft, für die `anchor()` angegeben ist, nicht [kompatibel](#kompatibilität_von_inset-eigenschaften_und_anchor-side-werten) ist, wird der Fallback-Wert verwendet. Gültige Werte sind:
    - `top`
      - : Die obere Kante des Ankerelements.
    - `right`
      - : Die rechte Kante des Ankerelements.
    - `bottom`
      - : Die untere Kante des Ankerelements.
    - `left`
      - : Die linke Kante des Ankerelements.
    - `inside`
      - : Dieselbe Seite wie die Inset-Eigenschaft.
    - `outside`
      - : Die gegenüberliegende Seite der Inset-Eigenschaft.
    - `start`
      - : Der logische Anfang des [umschließenden Blocks](/de/docs/Web/CSS/Guides/Display/Containing_block) des Ankerelements entlang der Achse der Inset-Eigenschaft, für die die Funktion `anchor()` angegeben ist.
    - `end`
      - : Das logische Ende des umschließenden Blocks des Ankerelements entlang der Achse der Inset-Eigenschaft, für die die Funktion `anchor()` angegeben ist.
    - `self-start`
      - : Der logische Anfang des Inhalts des Ankerelements entlang der Achse der Inset-Eigenschaft, für die die Funktion `anchor()` angegeben ist.
    - `self-end`
      - : Das logische Ende des Inhalts des Ankerelements entlang der Achse der Inset-Eigenschaft, für die die Funktion `anchor()` angegeben ist.
    - `center`
      - : Die Mitte der Achse der Inset-Eigenschaft, für die die Funktion `anchor()` angegeben ist.
    - {{cssxref("percentage")}}
      - : Gibt den Abstand vom Anfang des Elementinhalts entlang der Achse der Inset-Eigenschaft, für die die Funktion `anchor()` angegeben ist, als Prozentsatz an.

- {{cssxref("length-percentage")}} {{optional_inline}}
  - : Gibt einen Fallback-Wert an, zu dem die Funktion aufgelöst werden soll, wenn `anchor()` andernfalls ungültig wäre.

### Rückgabewert

Gibt einen {{cssxref("length")}}-Wert zurück.

## Beschreibung

Mit der Funktion `anchor()` können Sie ein Element relativ zu den Kanten eines Ankerelements positionieren. Sie ist nur in Werten von {{Glossary("inset_properties", "Inset-Eigenschaften")}} für absolut oder fest positionierte Elemente gültig.

Sie gibt einen `<length>`-Wert zurück, der den Abstand zwischen der Kante des umschließenden Blocks, die der Inset-Eigenschaft entspricht, und der durch `<anchor-side>` angegebenen Kante des Ankerelements angibt. Da sie einen `<length>`-Wert zurückgibt, kann sie innerhalb [anderer CSS-Funktionen](/de/docs/Web/CSS/Reference/Values/Functions) verwendet werden, die Längenwerte akzeptieren, darunter {{cssxref("calc()")}}, {{cssxref("clamp()")}} usw.

Wenn kein Anker mit dem durch `<anchor-name>` angegebenen Namen vorhanden ist oder dem positionierten Element kein Anker zugeordnet ist (z. B. über die Eigenschaft {{cssxref("position-anchor")}}), gilt der erste Parameter als ungültig. Falls vorhanden, wird dann der Fallback-Wert `<length-percentage>` verwendet. Wäre beispielsweise für das positionierte Element `top: anchor(bottom, 50px)` angegeben, ohne dass ihm ein Anker zugeordnet ist, würde der Fallback-Wert verwendet: Der berechnete Wert von `top` wäre `50px`.

Ausführliche Informationen zu Ankerfunktionen und ihrer Verwendung finden Sie im Modul [CSS-Ankerpositionierung](/de/docs/Web/CSS/Guides/Anchor_positioning) und im Leitfaden [CSS-Ankerpositionierung verwenden](/de/docs/Web/CSS/Guides/Anchor_positioning/Using).

### Eigenschaften, die `anchor()`-Funktionswerte akzeptieren

Die folgenden CSS-{{Glossary("inset_properties", "Inset-Eigenschaften")}} akzeptieren eine `anchor()`-Funktion als Bestandteil ihres Werts:

- {{cssxref("top")}}
- {{cssxref("left")}}
- {{cssxref("bottom")}}
- {{cssxref("right")}}
- {{cssxref("inset")}}-Kurzschreibweise
- {{cssxref("inset-block-start")}}
- {{cssxref("inset-block-end")}}
- {{cssxref("inset-block")}}-Kurzschreibweise
- {{cssxref("inset-inline-start")}}
- {{cssxref("inset-inline-end")}}
- {{cssxref("inset-inline")}}-Kurzschreibweise

### Kompatibilität von Inset-Eigenschaften und `<anchor-side>`-Werten

Wenn Sie eine `anchor()`-Funktion im Wert einer Inset-Eigenschaft verwenden, muss der darin angegebene Parameter `<anchor-side>` mit der Achse der Inset-Eigenschaft kompatibel sein.

Physische `<anchor-side>`-Werte können innerhalb der Werte physischer Inset-Eigenschaften verwendet werden, wenn die Eigenschaft und `<anchor-side>` dieselbe Achsenrichtung haben. Anders ausgedrückt: Die Seiten `top` und `bottom` sind in den Werten der Eigenschaften `left` und `right` nicht gültig; ebenso sind `left` und `right` in den Werten von `top` und `bottom` nicht gültig. Beispielsweise ist `top: anchor(bottom)` gültig, da beide Werte vertikal sind. `top: anchor(left)` ist dagegen ungültig, da `left` ein horizontaler Wert ist. Bei `top: anchor(left, 50px)` würde der Fallback-Wert verwendet; der berechnete Wert von `top` wäre also `50px`. Ist kein Fallback-Wert angegeben, verhält sich die Inset-Eigenschaft so, als wäre sie auf `auto` gesetzt.

Logische `<anchor-side>`-Werte können Sie sowohl mit logischen als auch mit physischen Inset-Eigenschaften verwenden, da sie sich auf die jeweilige Achse der Inset-Eigenschaft beziehen. Beispielsweise sind `top: anchor(start)`, `top: anchor(self-end)`, `inset-block-start: anchor(end)` und `inset-inline-end: anchor(self-start)` alle gültig.

Komplizierter wird es, wenn Sie physische `<anchor-side>`-Parameter in den Werten logischer Inset-Eigenschaften verwenden: Die physische Seite muss zur Achse passen, auf die sich die Inset-Eigenschaft im aktuellen Schreibmodus bezieht. Zum Beispiel:

- In einem horizontalen Schreibmodus verläuft die Blockrichtung von oben nach unten. Daher funktioniert `inset-block-end: anchor(bottom)`, während `inset-block-end: anchor(left)` inkompatibel ist. Bei `inset-block-end: anchor(left, 50px)` wäre der berechnete Wert `50px`. Das positionierte Element läge dann – abhängig vom festgelegten `position`-Wert – `50px` vom Blockende (unten) seines nächsten positionierten Vorgängerelements oder des Viewports entfernt.
- In einem vertikalen Schreibmodus verläuft die Blockrichtung von rechts nach links oder von links nach rechts. Daher funktioniert `inset-block-end: anchor(left)`, während `inset-block-end: anchor(top)` inkompatibel ist. Bei `inset-block-end: anchor(top, 50px)` wäre der berechnete Wert `50px`. Das positionierte Element läge dann – abhängig vom festgelegten `position`-Wert – `50px` vom Blockende (je nach Schreibmodus links oder rechts) seines nächsten positionierten Vorgängerelements oder des Viewports entfernt.

Um Verwechslungen bei diesen Werten zu vermeiden, sollten Sie logische Inset-Eigenschaften mit logischen `<anchor-side>`-Werten und physische Inset-Eigenschaften mit physischen `<anchor-side>`-Werten verwenden. Bevorzugen Sie nach Möglichkeit logische Werte, da sie sich besser für die {{Glossary("Internationalization", "Internationalisierung")}} eignen.

Die Werte `center` und `<percentage>` sind innerhalb der Funktion `anchor()` für alle logischen und physischen Inset-Eigenschaften gültig.

Die folgende Tabelle zeigt die Inset-Eigenschaften und die jeweils kompatiblen `<anchor-side>`-Parameterwerte. Aufgeführt sind nur die einzelnen Inset-Eigenschaften; ihre Werte bilden die Werte der Inset-Kurzschreibweisen.

| Inset-Eigenschaft                           | Kompatible `<anchor-side>`-Werte                                                                                                              |
| ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Alle                                        | `center`                                                                                                                                      |
| Alle                                        | `<percentage>`                                                                                                                                |
| `top` und `bottom`                          | `top`, `bottom`, `start`, `end`, `self-start`, `self-end`                                                                                     |
| `left` und `right`                          | `left`, `right`, `start`, `end`, `self-start`, `self-end`                                                                                     |
| `inset-block-start` und `inset-block-end`   | `start`, `end`, `self-start` und `self-end`<br>`top` und `bottom` in horizontalen Schreibmodi<br>`left` und `right` in vertikalen Schreibmodi |
| `inset-inline-start` und `inset-inline-end` | `start`, `end`, `self-start` und `self-end`<br>`left` und `right` in horizontalen Schreibmodi<br>`top` und `bottom` in vertikalen Schreibmodi |

### Popovers mit `anchor()` positionieren

Wenn Sie [Popovers](/de/docs/Web/HTML/Reference/Global_attributes/popover) mit `anchor()` positionieren, beachten Sie, dass [deren Standardstile](https://html.spec.whatwg.org/multipage/rendering.html#flow-content-3:~:text=%5Bpopover%5D%20%7B) mit der gewünschten Positionierung in Konflikt geraten können. Häufig sind die Standardwerte für `margin` und `inset` die Ursache. Es empfiehlt sich daher, sie zurückzusetzen:

```css
.positionedPopover {
  margin: 0;
  inset: auto;
}
```

### `anchor()` innerhalb von `calc()` verwenden

Wenn sich die Funktion `anchor()` auf eine Seite des Standardankers bezieht, können Sie mit {{cssxref("margin")}} bei Bedarf Abstand zwischen den Kanten des Ankers und des positionierten Elements schaffen. Alternativ können Sie die Funktion `anchor()` innerhalb einer {{cssxref("calc")}}-Funktion verwenden, um Abstand hinzuzufügen.

Dieses Beispiel richtet die rechte Kante des positionierten Elements bündig an der linken Kante des Ankerelements aus und fügt dann einen Abstand zwischen den Kanten hinzu:

```css
.positionedElement {
  right: anchor(left);
  margin-right: 10px;
}
```

Dieses Beispiel positioniert die Kante am logischen Blockende des positionierten Elements `10px` von der Kante am logischen Blockanfang des Ankerelements entfernt:

```css
.positionedElement {
  inset-block-end: calc(anchor(start) + 10px);
}
```

### Ein Element relativ zu mehreren Ankern positionieren

Sie können ein Element relativ zu mehreren Ankern positionieren, indem Sie in den `anchor()`-Funktionen verschiedener Inset-Eigenschaften desselben Elements unterschiedliche `<anchor-name>`-Werte angeben (siehe unten [Element relativ zu mehreren Ankern positioniert](#element_relativ_zu_mehreren_ankern_positioniert)). So lassen sich beispielsweise Ziehpunkte an den Ecken eines positionierten Elements erstellen, mit denen seine Größe geändert werden kann.

Ein positioniertes Element kann zwar relativ zu mehreren Ankerelementen positioniert werden, ist aber immer nur dem einen Anker zugeordnet, der über seine Eigenschaft {{cssxref("position-anchor")}} (oder das HTML-Attribut [`anchor`](/de/docs/Web/HTML/Reference/Global_attributes/anchor)) festgelegt wurde. Mit diesem Anker bewegt sich das Element beim Scrollen der Seite mit. Er kann auch verwendet werden, um zu steuern, wann das Element [bedingt ausgeblendet](/de/docs/Web/CSS/Guides/Anchor_positioning/Try_options_hiding#conditionally_hiding_anchor-positioned_elements) wird.

## Formale Syntax

{{csssyntax}}

## Beispiele

### Übliche Verwendung

In diesem Beispiel wird mit der Funktion `anchor()` die Höhe eines relativ zum Anker positionierten Elements an die Höhe seines Ankers angepasst: Seine obere und untere Kante werden an den entsprechenden Kanten des Ankers ausgerichtet. Anschließend wird `anchor()` innerhalb einer `calc()`-Funktion verwendet, um das positionierte Element vom Anker abzurücken.

#### HTML

Wir fügen ein {{htmlelement("div")}}-Element ein, das als Anker dienen soll, sowie ein {{htmlelement("p")}}-Element, das wir relativ zu diesem Anker positionieren:

```html
<div class="anchor">⚓︎</div>

<p class="positionedElement">This is a positioned element.</p>
```

#### CSS

Wir setzen den Wert von `anchor-name` des Ankerelements als Wert der Eigenschaft `position-anchor` des positionierten Elements, um die Elemente einander zuzuordnen. Anschließend legen wir drei Inset-Eigenschaften für das relativ zum Anker positionierte Element fest. Die ersten beiden richten seine obere Kante bündig an der oberen Kante und seine untere Kante bündig an der unteren Kante des Ankers aus. In der dritten Inset-Eigenschaft wird `anchor()` innerhalb einer `calc()`-Funktion verwendet, um die linke Kante des Elements `10px` rechts von der rechten Kante des Ankers zu positionieren.

```css
.anchor {
  anchor-name: --infobox;
  background: palegoldenrod;
  font-size: 3em;
  width: fit-content;
  border: 1px solid goldenrod;
}

.positionedElement {
  position: absolute;
  position-anchor: --infobox;
  margin: 0;
  top: anchor(top);
  left: calc(anchor(right) + 10px);
  bottom: anchor(bottom);
  background-color: olive;
  border: 1px solid darkolivegreen;
}
```

#### Ergebnis

{{EmbedLiveSample("common_usage", "100%", '240')}}

### Vergleich verschiedener anchor-side-Werte

Dieses Beispiel zeigt ein Element, das über seine mit `anchor()`-Funktionen definierten Eigenschaften {{cssxref("top")}} und {{cssxref("left")}} relativ zu einem Anker positioniert ist. Zwei Dropdown-Menüs ermöglichen es Ihnen, die `<anchor-side>`-Werte in diesen Funktionen zu ändern und ihre Wirkung zu beobachten.

#### HTML

Wir definieren zwei {{htmlelement("div")}}-Elemente: eines mit der Klasse `anchor` und eines mit der Klasse `infobox`. Sie sollen als Ankerelement beziehungsweise als das ihm zugeordnete positionierte Element dienen.

Außerdem fügen wir um die beiden `<div>`-Elemente Platzhaltertext ein, damit das {{htmlelement("body")}}-Element höher und scrollbar wird. Das Beispiel enthält auch zwei {{htmlelement("select")}}-Elemente für die Dropdown-Menüs, mit denen sich verschiedene `<anchor-side>`-Werte für die Positionierung auswählen lassen. Der Kürze halber sind der Platzhaltertext und die `<select>`-Elemente ausgeblendet.

```html hidden
<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
```

```html
<div class="anchor">⚓︎</div>

<div class="infobox">
  <p>This is an information box.</p>
</div>
```

```html hidden
<p>
  Nisi quis eleifend quam adipiscing vitae proin sagittis nisl rhoncus. In arcu
  cursus euismod quis viverra nibh cras pulvinar. Vulputate ut pharetra sit amet
  aliquam.
</p>

<p>
  Malesuada nunc vel risus commodo viverra maecenas accumsan lacus. Vel elit
  scelerisque mauris pellentesque pulvinar pellentesque habitant morbi
  tristique. Porta lorem mollis aliquam ut porttitor. Turpis cursus in hac
  habitasse platea dictumst quisque. Dolor sit amet consectetur adipiscing elit.
  Ornare lectus sit amet est placerat. Nulla aliquet porttitor lacus luctus
  accumsan.
</p>

<form>
  <div>
    <label for="top-anchor-side">
      Choose a vertical <code>anchor()</code> value:
    </label>
    <select id="top-anchor-side" name="top-anchor-side">
      <option value="top">top: anchor(top)</option>
      <option value="bottom" selected>top: anchor(bottom)</option>
      <option value="start">top: anchor(start)</option>
      <option value="end">top: anchor(end)</option>
      <option value="center">top: anchor(center)</option>
      <option value="0%">top: anchor(0%)</option>
      <option value="25%">top: anchor(25%)</option>
      <option value="50%">top: anchor(50%)</option>
      <option value="75%">top: anchor(75%)</option>
      <option value="100%">top: anchor(100%)</option>
    </select>
  </div>
  <div>
    <label for="left-anchor-side">
      Choose a horizontal <code>anchor()</code> value:
    </label>
    <select id="left-anchor-side" name="left-anchor-side">
      <option value="left">left: anchor(left)</option>
      <option value="right" selected>left: anchor(right)</option>
      <option value="self-start">left: anchor(self-start)</option>
      <option value="self-end">left: anchor(self-end)</option>
      <option value="center">left: anchor(center)</option>
      <option value="0%">left: anchor(0%)</option>
      <option value="25%">left: anchor(25%)</option>
      <option value="50%">left: anchor(50%)</option>
      <option value="75%">left: anchor(75%)</option>
      <option value="100%">left: anchor(100%)</option>
    </select>
  </div>
</form>
```

#### CSS

Wir definieren das `anchor`-`<div>` als Ankerelement, indem wir ihm über die Eigenschaft {{cssxref("anchor-name")}} einen Ankernamen geben. Anschließend ordnen wir es dem positionierten Element zu, indem wir für dessen Eigenschaft {{cssxref("position-anchor")}} denselben Wert festlegen. `top: anchor(--my-anchor bottom)` richtet die obere Kante der Infobox bündig an der unteren Kante ihres Ankers aus; `left: anchor(right)` richtet ihre linke Kante bündig an der rechten Kante des Ankers aus. So entsteht eine Ausgangsposition, die durch die Auswahl anderer Werte in den Dropdown-Menüs überschrieben wird.

```css hidden
.anchor {
  font-size: 2rem;
  color: white;
  text-shadow: 1px 1px 1px black;
  background-color: hsl(240 100% 75%);
  width: 100px;
  height: 100px;
  text-align: center;
  line-height: 100px;
  border-radius: 10px;
  border: 1px solid black;
  padding: 3px;
}

body {
  width: 80%;
  margin: 0 auto;
}

form {
  background: white;
  border: 1px solid black;
  padding: 5px;
  position: fixed;
  top: 0;
  right: 2px;
}

select {
  display: block;
  margin-top: 5px;
}

form div:last-child {
  margin-top: 10px;
}

.infobox {
  color: darkblue;
  background-color: azure;
  border: 1px solid #dddddd;
  padding: 10px;
  border-radius: 10px;
  font-size: 1rem;
}
```

```css
.anchor {
  anchor-name: --my-anchor;
}

.infobox {
  position: fixed;
  position-anchor: --my-anchor;
  top: anchor(--my-anchor bottom);
  left: anchor(right);
}
```

#### JavaScript

Wir reagieren auf das `change`-Ereignis, das bei der Auswahl eines neuen `<anchor-side>`-Werts ausgelöst wird, und setzen den ausgewählten Wert als `<anchor-side>` in der `anchor()`-Funktion innerhalb des Werts der entsprechenden Inset-Eigenschaft (`top` oder `left`) der Infobox.

```js
const infobox = document.querySelector(".infobox");
const topSelect = document.querySelector("#top-anchor-side");
const leftSelect = document.querySelector("#left-anchor-side");

topSelect.addEventListener("change", (e) => {
  const anchorSide = e.target.value;
  infobox.style.top = `anchor(--my-anchor ${anchorSide})`;
});

leftSelect.addEventListener("change", (e) => {
  const anchorSide = e.target.value;
  infobox.style.left = `anchor(${anchorSide})`;
});
```

#### Ergebnis

Wählen Sie in den Dropdown-Menüs verschiedene Werte aus, um zu sehen, wie sie die Position der Infobox beeinflussen.

{{EmbedLiveSample("Comparison of different anchor-side values", "100%", '240')}}

### Element relativ zu mehreren Ankern positioniert

Dieses Beispiel positioniert ein Element relativ zu zwei verschiedenen Ankern. Sie bestimmen die Position seiner oberen linken und unteren rechten Ecke. Die Anker lassen sich per Tastatur oder durch Ziehen verschieben, wodurch die Größe des positionierten Elements geändert wird.

#### HTML

Wir definieren insgesamt drei {{htmlelement("div")}}-Elemente. Die ersten beiden haben die Klasse `anchor` und werden als Anker definiert. Jedes hat eine eigene `id`, über die unterschiedliche Positionsangaben festgelegt werden. Das letzte `<div>` hat die Klasse `infobox` und wird als positioniertes Element definiert. Wir fügen das Attribut [`tabindex`](/de/docs/Web/HTML/Reference/Global_attributes/tabindex) hinzu, damit die Elemente den Tastaturfokus erhalten können.

```html
<div id="anchor1" class="anchor" tabindex="0">⚓︎1</div>

<div id="anchor2" class="anchor" tabindex="0">⚓︎2</div>

<div class="infobox">
  <p>This is an information box.</p>
</div>
```

#### CSS

```css hidden
body {
  width: 150vw;
  height: 150vh;
}

.anchor {
  font-size: 1rem;
  color: white;
  text-shadow: 1px 1px 1px black;
  background-color: hsl(240 100% 75%);
  width: fit-content;
  border-radius: 10px;
  border: 1px solid black;
  padding: 3px;
  &:focus {
    background-color: hsl(60 100% 75%);
  }
}

.infobox {
  color: darkblue;
  background-color: azure;
  border: 1px solid #dddddd;
  padding: 10px;
  border-radius: 10px;
  font-size: 1rem;
}
```

Die Anker erhalten jeweils einen anderen {{cssxref("anchor-name")}}-Wert, den {{cssxref("position")}}-Wert `absolute` und unterschiedliche Inset-Werte, um sie in einer rechteckigen Anordnung zu positionieren.

```css
.anchor {
  position: absolute;
}

#anchor1 {
  anchor-name: --my-anchor1;
  top: 50px;
  left: 100px;
}

#anchor2 {
  anchor-name: --my-anchor2;
  top: 200px;
  left: 350px;
}
```

Das relativ zu den Ankern positionierte Element hat den `position`-Wert `fixed` und ist über seine Eigenschaft {{cssxref("position-anchor")}} einem Anker zugeordnet. Durch zwei unterschiedliche `<anchor-name>`-Werte in den `anchor()`-Funktionen seiner Inset-Eigenschaften wird es relativ zu zwei Ankern positioniert. In diesem Fall verwenden wir {{cssxref("percentage")}}-Werte für den Parameter `<anchor-side>`. Sie geben den Abstand vom Anfang der Achse der jeweiligen Inset-Eigenschaft an.

```css
.infobox {
  position-anchor: --my-anchor1;
  position: fixed;
  top: anchor(--my-anchor1 100%);
  left: anchor(--my-anchor1 100%);
  bottom: anchor(--my-anchor2 0%);
  right: anchor(--my-anchor2 0%);
}
```

```js hidden
// grab all the anchors and make each one draggable
const anchors = document.querySelectorAll(".anchor");
anchors.forEach((anchor) => makeDraggable(anchor));

function makeDraggable(elem) {
  let pos1, pos2, pos3, pos4;

  elem.onmousedown = dragMouseDown;
  elem.addEventListener("keyup", (e) => {
    switch (e.key) {
      case "d":
        elem.style.left = `${elem.offsetLeft + 5}px`;
        break;
      case "a":
        elem.style.left = `${elem.offsetLeft - 5}px`;
        break;
      case "w":
        elem.style.top = `${elem.offsetTop - 5}px`;
        break;
      case "s":
        elem.style.top = `${elem.offsetTop + 5}px`;
        break;
    }
    e.preventDefault();
  });

  function elementMove(e) {
    console.dir(e);
    // calculate the new cursor position:
    pos1 = pos3 - e.offsetLeft;
    pos2 = pos4 - e.offsetTop;
    pos3 = e.offsetLeft;
    pos4 = e.offsetTop;
    // set the element's new position:
    elem.style.top = `${elem.offsetTop - pos2}px`;
    elem.style.left = `${elem.offsetLeft - pos1}px`;
  }

  function dragMouseDown(e) {
    // get the mouse cursor position at startup:
    pos3 = e.clientX;
    pos4 = e.clientY;
    document.onmouseup = closeDragElement;
    // call a function whenever the mouse moves:
    document.onmousemove = elementDrag;
  }

  function elementDrag(e) {
    // calculate the new cursor position:
    pos1 = pos3 - e.clientX;
    pos2 = pos4 - e.clientY;
    pos3 = e.clientX;
    pos4 = e.clientY;
    // set the element's new position:
    elem.style.top = `${elem.offsetTop - pos2}px`;
    elem.style.left = `${elem.offsetLeft - pos1}px`;
  }

  function closeDragElement() {
    // stop moving when mouse button is released:
    document.onmouseup = null;
    document.onmousemove = null;
  }
}
```

#### Ergebnis

Das positionierte Element wird relativ zu beiden Ankerelementen positioniert. Ziehen Sie die Anker mit der Maus oder navigieren Sie per Tabulatortaste zu ihnen und verwenden Sie die Tasten <kbd>W</kbd>, <kbd>A</kbd>, <kbd>S</kbd> und <kbd>D</kbd>, um sie nach oben, links, unten und rechts zu bewegen. Beobachten Sie, wie sich dadurch ihre Position und folglich die Fläche des positionierten Elements verändert. Scrollen Sie, um zu sehen, wie die Positionen aller Elemente erhalten bleiben.

{{EmbedLiveSample("Element positioned relative to multiple anchors", "100%", '350')}}

> [!NOTE]
> Dieses Beispiel dient als Machbarkeitsnachweis und ist nicht für den Einsatz in Produktionscode gedacht. Unter anderem funktioniert es nicht mehr wie vorgesehen, wenn Sie versuchen, die Anker horizontal oder vertikal aneinander vorbeizubewegen.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("position-anchor")}}
- {{cssxref("position-area")}}
- Funktion {{cssxref("anchor-size()")}}
- Leitfaden [CSS-Ankerpositionierung verwenden](/de/docs/Web/CSS/Guides/Anchor_positioning/Using)
- Leitfaden [Fallback-Optionen und bedingtes Ausblenden bei Überlauf](/de/docs/Web/CSS/Guides/Anchor_positioning/Try_options_hiding)
- Modul [CSS-Ankerpositionierung](/de/docs/Web/CSS/Guides/Anchor_positioning)
