---
title: Positionierung
slug: Learn_web_development/Core/CSS_layout/Positioning
l10n:
  sourceCommit: 43036a83fff41db9f84a7f2e3b4b75203abbbeb0
---

{{PreviousMenuNext("Learn_web_development/Core/CSS_layout/Test_your_skills/Floats", "Learn_web_development/Core/CSS_layout/Test_your_skills/Position", "Learn_web_development/Core/CSS_layout")}}

Mit der Positionierung können Sie Elemente aus dem normalen Dokumentfluss herausnehmen und ihr Verhalten ändern. Beispielsweise können Elemente übereinanderliegen oder unabhängig vom Scrollen immer an derselben Stelle im Browserfenster bleiben. Dieser Artikel erklärt die verschiedenen Werte von {{cssxref("position")}} und ihre Verwendung.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        <a href="/de/docs/Learn_web_development/Core/Structuring_content"
          >Inhalte mit HTML strukturieren</a
        >,
        <a href="/de/docs/Learn_web_development/Core/Styling_basics">CSS-Grundlagen der Gestaltung</a>,
        <a href="/de/docs/Learn_web_development/Core/Text_styling/Fundamentals">Grundlagen der Text- und Schriftgestaltung</a>,
        Vertrautheit mit den <a href="/de/docs/Learn_web_development/Core/CSS_layout/Introduction">Grundkonzepten des CSS-Layouts</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Die Positionierung mit <code>static</code> ist die Standardeinstellung für Elemente auf der Seite.</li>
          <li>Relativ positionierte Elemente bleiben im normalen Dokumentfluss. Die absolute Positionierung (ebenso wie die fixe und die Sticky-Positionierung) nimmt Elemente dagegen vollständig aus dem normalen Dokumentfluss heraus und platziert sie auf einer eigenen Ebene.</li>
          <li>Die endgültige Position im Layout lässt sich mit den Eigenschaften <code>top</code>, <code>bottom</code>, <code>left</code> und <code>right</code> verändern. Ihre Wirkung hängt jedoch vom festgelegten Wert für <code>position</code> ab.</li>
          <li>Der Positionierungskontext eines positionierten Elements lässt sich festlegen, indem ein Vorfahrenelement positioniert wird.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Die Übungen durcharbeiten

Wir möchten, dass Sie die folgenden Übungen auf Ihrem lokalen Computer durchführen. Erstellen Sie zunächst eine neue HTML-Datei und fügen Sie den folgenden Inhalt ein:

```html
<!doctype html>
<html lang="en-US">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>Positioning example</title>

    <style>
      body {
        width: 500px;
        margin: 0 auto;
      }

      p {
        background: aqua;
        border: 3px solid blue;
        padding: 10px;
        margin: 10px;
      }

      span {
        background: red;
        border: 1px solid black;
      }
    </style>
  </head>
  <body>
    <h1>Basic document flow</h1>

    <p>
      I am a basic block level element. My adjacent block level elements sit on
      new lines below me.
    </p>

    <p>
      By default we span 100% of the width of our parent element, and our height
      is as tall as our child content. Our total width and height is our content
      + padding + border width/height.
    </p>

    <p>
      We are separated by our margins. Because of margin collapsing, we are
      separated by the width of one of our margins, not both.
    </p>

    <p>
      inline elements <span>like this one</span> and <span>this one</span> sit
      on the same line as one another, and adjacent text nodes, if there is
      space on the same line. Overflowing inline elements
      <span
        >wrap onto a new line if possible — like this one containing text</span
      >, or just go on to a new line if not, much like this image will do:
      <img
        src="https://mdn.github.io/shared-assets/images/examples/long.jpg"
        alt="a wide but short section of a photo of several fabrics" />
    </p>
  </body>
</html>
```

## Einführung in die Positionierung

Mit der Positionierung können wir interessante Ergebnisse erzielen, indem wir den normalen Dokumentfluss überschreiben. Möchten Sie einige Boxen gegenüber ihrer Standardposition im Dokumentfluss leicht verschieben, um einen etwas unregelmäßigen, versetzten Eindruck zu erzeugen? Dafür eignet sich die Positionierung. Oder möchten Sie ein UI-Element erstellen, das über anderen Teilen der Seite schwebt und/oder unabhängig vom Scrollen immer an derselben Stelle im Browserfenster bleibt? Auch solche Layouts lassen sich mit Positionierung umsetzen.

Für HTML-Elemente gibt es verschiedene Arten der Positionierung. Um eine bestimmte Art für ein Element zu aktivieren, verwenden wir die Eigenschaft {{cssxref("position")}}.

## Statische Positionierung

Die statische Positionierung ist die Standardeinstellung für jedes Element. Sie bedeutet lediglich: „Platziere das Element an seiner Standardposition im normalen Dokumentfluss – hier passiert nichts Besonderes.“

Um sich das anzusehen und das Beispiel für die folgenden Abschnitte vorzubereiten, fügen Sie zunächst dem zweiten {{htmlelement("p")}} im HTML die `class` `positioned` hinzu:

```html
<p class="positioned">…</p>
```

Fügen Sie nun die folgende Regel am Ende Ihres CSS hinzu:

```html hidden live-sample___static
<h1>Static positioning</h1>

<p>
  I am a basic block level element. My adjacent block level elements sit on new
  lines below me.
</p>

<p class="positioned">
  By default we span 100% of the width of our parent element, and our are as
  tall as our child content. Our total width and height is our content + padding
  + border width/height.
</p>

<p>
  We are separated by our margins. Because of margin collapsing, we are
  separated by the width of one of our margins, not both.
</p>

<p>
  inline elements <span>like this one</span> and <span>this one</span> sit on
  the same line as one another, and adjacent text nodes, if there is space on
  the same line. Overflowing inline elements
  <span>wrap onto a new line if possible — like this one containing text</span>,
  or just go on to a new line if not, much like this image will do:
  <img
    src="https://mdn.github.io/shared-assets/images/examples/long.jpg"
    alt="a wide but short section of a photo of several fabrics" />
</p>
```

```css hidden live-sample___static live-sample___relative live-sample___absolute
body {
  width: 500px;
  margin: 0 auto;
}

p {
  background: aqua;
  border: 3px solid blue;
  padding: 10px;
  margin: 10px;
}

span {
  background: red;
  border: 1px solid black;
}
```

```css live-sample___static
.positioned {
  position: static;
  background: yellow;
}
```

Wenn Sie speichern und die Seite neu laden, sehen Sie keinen Unterschied – abgesehen von der geänderten Hintergrundfarbe des zweiten Absatzes. Das Beispiel sollte so aussehen:

{{embedlivesample("static", "100%", 500)}}

Das ist zu erwarten: Wie bereits erwähnt, ist die statische Positionierung das Standardverhalten.

## Relative Positionierung

Die relative Positionierung ist die erste Positionierungsart, die wir uns genauer ansehen. Sie ähnelt der statischen Positionierung sehr. Nachdem das positionierte Element seinen Platz im normalen Dokumentfluss eingenommen hat, können Sie jedoch seine endgültige Position verändern und es dabei auch mit anderen Elementen auf der Seite überlappen lassen. Ändern Sie die `position`-Deklaration in Ihrem Code:

```css
.positioned {
  position: relative;
  background: yellow;
}
```

Wenn Sie jetzt speichern und die Seite neu laden, sehen Sie noch keine Veränderung. Wie ändern Sie also die Position des Elements? Dazu benötigen Sie die Eigenschaften {{cssxref("top")}}, {{cssxref("bottom")}}, {{cssxref("left")}} und {{cssxref("right")}}, die wir im nächsten Abschnitt erklären.

### Einführung in top, bottom, left und right

Mit {{cssxref("top")}}, {{cssxref("bottom")}}, {{cssxref("left")}} und {{cssxref("right")}} legen Sie zusammen mit {{cssxref("position")}} fest, wohin das positionierte Element verschoben werden soll. Um dies auszuprobieren, fügen Sie der Regel `.positioned` in Ihrem CSS die folgenden Deklarationen hinzu:

```css live-sample___relative
.positioned {
  position: relative;
  background: yellow;
  top: 30px;
  left: 30px;
}
```

> [!NOTE]
> Die Werte dieser Eigenschaften können alle üblichen [Einheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units) verwenden, etwa Pixel, mm, rem, % usw.

Wenn Sie jetzt speichern und die Seite neu laden, erhalten Sie ungefähr dieses Ergebnis:

```html hidden live-sample___relative
<h1>Relative positioning</h1>

<p>
  I am a basic block level element. My adjacent block level elements sit on new
  lines below me.
</p>

<p class="positioned">
  By default we span 100% of the width of our parent element, and we are as tall
  as our child content. Our total width and height is our content + padding +
  border width/height.
</p>

<p>
  We are separated by our margins. Because of margin collapsing, we are
  separated by the width of one of our margins, not both.
</p>

<p>
  Inline elements <span>like this one</span> and <span>this one</span> sit on
  the same line as one another, and adjacent text nodes, if there is space on
  the same line. Overflowing inline elements
  <span>wrap onto a new line if possible — like this one containing text</span>,
  or just go on to a new line if not, much like this image will do:
  <img
    src="https://mdn.github.io/shared-assets/images/examples/long.jpg"
    alt="snippet of cloth" />
</p>
```

{{embedlivesample("relative", "100%", 500)}}

Interessant, oder? Vermutlich haben Sie aber etwas anderes erwartet. Warum wurde das Element nach unten und rechts verschoben, obwohl wir _top_ und _left_ angegeben haben? Das mag widersprüchlich erscheinen. Stellen Sie sich eine unsichtbare Kraft vor, die auf die angegebene Seite der positionierten Box drückt und sie so in die entgegengesetzte Richtung verschiebt. Wenn Sie beispielsweise `top: 30px;` angeben, ist es, als würde eine Kraft auf die Oberseite der Box drücken und sie um `30px` nach unten verschieben.

## Absolute Positionierung

Die absolute Positionierung führt zu ganz anderen Ergebnissen.

### position: absolute festlegen

Ändern Sie die `position`-Deklaration in Ihrem Code wie folgt:

```css live-sample___absolute
.positioned {
  position: absolute;
  background: yellow;
  top: 30px;
  left: 30px;
}
```

Wenn Sie jetzt speichern und die Seite neu laden, sollten Sie ungefähr Folgendes sehen:

```html hidden live-sample___absolute
<h1>Absolute positioning</h1>

<p>
  I am a basic block level element. My adjacent block level elements sit on new
  lines below me.
</p>

<p class="positioned">
  By default we span 100% of the width of our parent element, and we are as tall
  as our child content. Our total width and height is our content + padding +
  border width/height.
</p>

<p>
  We are separated by our margins. Because of margin collapsing, we are
  separated by the width of one of our margins, not both.
</p>

<p>
  inline elements <span>like this one</span> and <span>this one</span> sit on
  the same line as one another, and adjacent text nodes, if there is space on
  the same line. Overflowing inline elements
  <span>wrap onto a new line if possible — like this one containing text</span>,
  or just go on to a new line if not, much like this image will do:
  <img
    src="https://mdn.github.io/shared-assets/images/examples/long.jpg"
    alt="snippet of cloth" />
</p>
```

{{embedlivesample("absolute", "100%", 420)}}

Beachten Sie zunächst, dass die Lücke, die das positionierte Element im Dokumentfluss einnehmen sollte, verschwunden ist: Das erste und das dritte Element sind zusammengerückt, als wäre das zweite Element nicht mehr vorhanden. In gewisser Weise stimmt das auch. Ein absolut positioniertes Element ist nicht mehr Teil des normalen Dokumentflusses. Stattdessen befindet es sich auf einer eigenen Ebene, getrennt von allen anderen Elementen. Das ist sehr nützlich: So können wir eigenständige UI-Komponenten erstellen, die das Layout der übrigen Elemente auf der Seite nicht beeinflussen. Beispiele sind Popup-Infoboxen, Steuerungsmenüs, Panels, die beim Darüberfahren mit der Maus erscheinen, sowie UI-Komponenten, die sich per Drag-and-drop beliebig auf der Seite verschieben lassen.

Beachten Sie außerdem, dass sich die Position des Elements geändert hat. Das liegt daran, dass sich {{cssxref("top")}}, {{cssxref("bottom")}}, {{cssxref("left")}} und {{cssxref("right")}} bei absoluter Positionierung anders verhalten. Statt das Element ausgehend von seiner relativen Position im normalen Dokumentfluss zu verschieben, geben sie den Abstand zu den jeweiligen Seiten seines umschließenden Elements an. In diesem Fall soll das absolut positionierte Element 30px vom oberen Rand des **umschließenden Elements** (hier des **anfänglichen umschließenden Blocks**, siehe unten) und 30px vom linken Rand entfernt sein.

> [!NOTE]
> Bei Bedarf können Sie mit {{cssxref("top")}}, {{cssxref("bottom")}}, {{cssxref("left")}} und {{cssxref("right")}} auch die Größe von Elementen verändern. Probieren Sie für Ihre positionierten Elemente `top: 0; bottom: 0; left: 0; right: 0;` und `margin: 0;` aus und sehen Sie, was passiert. Setzen Sie die Werte danach wieder zurück.

> [!NOTE]
> Ja, Außenabstände wirken sich weiterhin auf positionierte Elemente aus. Das Zusammenfallen von Außenabständen hingegen nicht.

### Positionierungskontexte

Welches Element ist das „umschließende Element“ eines absolut positionierten Elements? Das hängt wesentlich vom Wert der Eigenschaft `position` bei den Vorfahren des positionierten Elements ab.

Wenn für keines der Vorfahrenelemente die Eigenschaft `position` ausdrücklich festgelegt wurde, haben sie standardmäßig alle eine statische Position. Dadurch wird das absolut positionierte Element vom **anfänglichen umschließenden Block** umschlossen. Dieser Block hat die Abmessungen des Viewports und umschließt auch das Element {{htmlelement("html")}}. Anders ausgedrückt: Das absolut positionierte Element wird außerhalb des Elements {{htmlelement("html")}} dargestellt und relativ zum anfänglichen Viewport positioniert.

Im HTML-Quelltext ist das positionierte Element in {{htmlelement("body")}} verschachtelt. Im endgültigen Layout liegt es jedoch jeweils 30px vom oberen und linken Rand der Seite entfernt.

Wir können den **Positionierungskontext** ändern, also festlegen, relativ zu welchem Element das absolut positionierte Element platziert wird. Dazu positionieren wir eines seiner Vorfahrenelemente – also ein Element, in dem es verschachtelt ist. Es kann nicht relativ zu einem Element positioniert werden, in dem es nicht verschachtelt ist. Um dies zu sehen, ergänzen Sie in Ihrer `body`-Regel `position: relative`:

```css
body {
  width: 500px;
  margin: 0 auto;
  position: relative;
}
```

Das sollte zu folgendem Ergebnis führen:

```html hidden live-sample___contexts
<h1>Positioning context</h1>

<p>
  I am a basic block level element. My adjacent block level elements sit on new
  lines below me.
</p>

<p class="positioned">
  Now I'm absolutely positioned relative to the
  <code>&lt;body&gt;</code> element, not the <code>&lt;html&gt;</code> element!
</p>

<p>
  We are separated by our margins. Because of margin collapsing, we are
  separated by the width of one of our margins, not both.
</p>

<p>
  inline elements <span>like this one</span> and <span>this one</span> sit on
  the same line as one another, and adjacent text nodes, if there is space on
  the same line. Overflowing inline elements
  <span>wrap onto a new line if possible — like this one containing text</span>,
  or just go on to a new line if not, much like this image will do:
  <img
    src="https://mdn.github.io/shared-assets/images/examples/long.jpg"
    alt="snippet of cloth" />
</p>
```

```css hidden live-sample___contexts live-sample___z-index
body {
  width: 500px;
  margin: 0 auto;
  position: relative;
}

p {
  background: aqua;
  border: 3px solid blue;
  padding: 10px;
  margin: 10px;
}

span {
  background: red;
  border: 1px solid black;
}

.positioned {
  position: absolute;
  background: yellow;
  top: 30px;
  left: 30px;
}
```

{{embedlivesample("contexts", "100%", 420)}}

Das positionierte Element ist nun relativ zum Element {{htmlelement("body")}} platziert.

### Einführung in z-index

Die absolute Positionierung bietet viele Möglichkeiten, aber eine weitere Eigenschaft haben wir noch nicht betrachtet. Wenn sich Elemente überlappen: Was bestimmt, welche Elemente über und welche unter den anderen erscheinen? In unserem bisherigen Beispiel gibt es nur ein positioniertes Element im Positionierungskontext. Es erscheint oben, weil positionierte Elemente über nicht positionierten Elementen liegen. Was passiert aber, wenn es mehrere positionierte Elemente gibt?

Fügen Sie Ihrem CSS Folgendes hinzu, um auch den ersten Absatz absolut zu positionieren:

```css
p:nth-of-type(1) {
  position: absolute;
  background: lime;
  top: 10px;
  right: 30px;
}
```

Jetzt sehen Sie, dass der erste Absatz limettengrün eingefärbt, aus dem Dokumentfluss herausgenommen und etwas oberhalb seiner ursprünglichen Position platziert ist. Dort, wo sich die beiden Absätze überlappen, liegt er außerdem unter dem ursprünglichen Absatz `.positioned`. Das liegt daran, dass `.positioned` in der Quellreihenfolge der zweite Absatz ist: Positionierte Elemente, die später im Quelltext stehen, liegen über früheren positionierten Elementen.

Können Sie die Stapelreihenfolge ändern? Ja, mit der Eigenschaft {{cssxref("z-index")}}. „z-index“ bezieht sich auf die Z-Achse. Vielleicht erinnern Sie sich aus früheren Teilen des Kurses daran, dass Webseiten horizontale (X-Achse) und vertikale (Y-Achse) Koordinaten verwenden, um beispielsweise Hintergrundbilder zu positionieren oder den Versatz von Schlagschatten festzulegen. Bei Sprachen, die von links nach rechts geschrieben werden, liegt (0,0) oben links auf der Seite beziehungsweise im Element. Die X-Achse verläuft nach rechts, die Y-Achse nach unten.

Webseiten haben auch eine Z-Achse: eine gedachte Linie, die von der Bildschirmoberfläche auf Ihr Gesicht zu verläuft (oder auf das, was sich sonst vor dem Bildschirm befindet). Werte für {{cssxref("z-index")}} beeinflussen, wo positionierte Elemente auf dieser Achse liegen. Positive Werte verschieben sie im Stapel nach oben, negative nach unten. Standardmäßig haben positionierte Elemente alle einen `z-index` von `auto`, was praktisch 0 entspricht.

Um die Stapelreihenfolge zu ändern, fügen Sie Ihrer Regel `p:nth-of-type(1)` die Deklaration `z-index: 1` hinzu:

```css live-sample___z-index
p:nth-of-type(1) {
  position: absolute;
  background: lime;
  top: 10px;
  right: 30px;
  z-index: 1;
}
```

Jetzt sollte der limettengrüne Absatz oben liegen:

```html hidden live-sample___z-index
<h1>z-index</h1>

<p>
  I am a basic block level element. My adjacent block level elements sit on new
  lines below me.
</p>

<p class="positioned">
  Now I'm absolutely positioned relative to the
  <code>&lt;body&gt;</code> element, not the <code>&lt;html&gt;</code> element!
</p>

<p>
  We are separated by our margins. Because of margin collapsing, we are
  separated by the width of one of our margins, not both.
</p>

<p>
  inline elements <span>like this one</span> and <span>this one</span> sit on
  the same line as one another, and adjacent text nodes, if there is space on
  the same line. Overflowing inline elements
  <span>wrap onto a new line if possible — like this one containing text</span>,
  or just go on to a new line if not, much like this image will do:
  <img
    src="https://mdn.github.io/shared-assets/images/examples/long.jpg"
    alt="snippet of cloth" />
</p>
```

{{embedlivesample("z-index", "100%", 350)}}

Beachten Sie, dass `z-index` nur einheitenlose Indexwerte akzeptiert. Sie können nicht festlegen, dass sich ein Element 23 Pixel höher auf der Z-Achse befinden soll – so funktioniert diese Eigenschaft nicht. Elemente mit höheren Werten liegen über Elementen mit niedrigeren Werten. Welche Werte Sie verwenden, bleibt Ihnen überlassen: 2 und 3 haben denselben Effekt wie 300 und 40000.

## Fixe Positionierung

Sehen wir uns nun die fixe Positionierung an. Sie funktioniert fast genauso wie die absolute Positionierung, mit einem entscheidenden Unterschied: Während die absolute Positionierung ein Element relativ zu seinem nächsten positionierten Vorfahren fixiert (oder relativ zum anfänglichen umschließenden Block, wenn es keinen solchen Vorfahren gibt), fixiert die **fixe Positionierung** ein Element relativ zum sichtbaren Bereich des Viewports. So können Sie nützliche UI-Elemente erstellen, die an ihrem Platz bleiben, etwa dauerhaft sichtbare Navigationsmenüs, unabhängig davon, wie weit auf der Seite gescrollt wird.

Ein einfaches Beispiel verdeutlicht das. Löschen Sie zunächst die vorhandenen Regeln `p:nth-of-type(1)` und `.positioned` aus Ihrem CSS.

Entfernen Sie anschließend die Deklaration `position: relative;` aus der `body`-Regel und fügen Sie eine feste Höhe hinzu:

```css
body {
  width: 500px;
  height: 1400px;
  margin: 0 auto;
}
```

Nun geben wir dem Element {{htmlelement("Heading_Elements", "&lt;h1>")}} die Deklaration `position: fixed;` und platzieren es am oberen Rand des Viewports. Fügen Sie Ihrem CSS die folgende Regel hinzu:

```css
h1 {
  position: fixed;
  top: 0;
  width: 500px;
  margin-top: 0;
  background: white;
  padding: 10px;
}
```

`top: 0;` ist erforderlich, damit das Element am oberen Bildschirmrand bleibt. Wir geben der Überschrift dieselbe Breite wie der Inhaltsspalte sowie einen weißen Hintergrund und etwas Innen- und Außenabstand, damit der Inhalt darunter nicht sichtbar ist.

Wenn Sie speichern und die Seite neu laden, sehen Sie einen interessanten Effekt: Die Überschrift bleibt stehen, während der Inhalt nach oben scrollt und darunter verschwindet. Beachten Sie aber, dass ein Teil des Inhalts anfangs von der Überschrift verdeckt wird. Das liegt daran, dass die positionierte Überschrift nicht mehr Teil des Dokumentflusses ist und der restliche Inhalt daher nach oben rückt.

Das können wir verbessern, indem wir die Absätze etwas nach unten verschieben. Geben Sie dem ersten Absatz einen oberen Außenabstand:

```css
p:nth-of-type(1) {
  margin-top: 60px;
}
```

Das gerenderte Beispiel sollte nun so aussehen:

```html hidden live-sample___fixed
<h1>Fixed positioning</h1>

<p>
  I am a basic block level element. My adjacent block level elements sit on new
  lines below me.
</p>

<p class="positioned">I'm not positioned any more.</p>

<p>
  We are separated by our margins. Because of margin collapsing, we are
  separated by the width of one of our margins, not both.
</p>

<p>
  Inline elements <span>like this one</span> and <span>this one</span> sit on
  the same line as one another, and adjacent text nodes, if there is space on
  the same line. Overflowing inline elements
  <span>wrap onto a new line if possible — like this one containing text</span>,
  or just go on to a new line if not, much like this image will do:
  <img
    src="https://mdn.github.io/shared-assets/images/examples/long.jpg"
    alt="snippet of cloth" />
</p>
```

```css hidden live-sample___fixed
body {
  width: 500px;
  height: 1400px;
  margin: 0 auto;
}

p {
  background: aqua;
  border: 3px solid blue;
  padding: 10px;
  margin: 10px;
}

span {
  background: red;
  border: 1px solid black;
}

h1 {
  position: fixed;
  top: 0px;
  width: 500px;
  margin-top: 0;
  background: white;
  padding: 10px;
}

p:nth-of-type(1) {
  margin-top: 60px;
}
```

{{ EmbedLiveSample('fixed', '100%', 400) }}

## Sticky-Positionierung

Ein Element mit `position: sticky` beginnt an seiner normalen Position und scrollt zunächst mit dem umgebenden Inhalt. Sobald es einen festgelegten Abstand erreicht (beispielsweise 10px vom oberen Rand des Viewports), bleibt es beim weiteren Scrollen an diesem Abstand haften. Das Element kann sich dabei nur innerhalb seines [umschließenden Blocks](/de/docs/Web/CSS/Guides/Display/Containing_block) verschieben. Sobald es den gegenüberliegenden Rand dieses Blocks erreicht, scrollt es mit dem Block weiter.

### Einfaches Beispiel

Mit der Sticky-Positionierung können Sie beispielsweise eine Navigationsleiste erstellen, die zunächst mit der Seite scrollt und ab einem bestimmten Punkt am oberen Seitenrand haften bleibt.

```html hidden live-sample___basic-sticky
<h1>Sticky positioning</h1>

<p>
  Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla luctus aliquam
  dolor, eu lacinia lorem placerat vulputate. Duis felis orci, pulvinar id metus
  ut, rutrum luctus orci. Cras porttitor imperdiet nunc, at ultricies tellus
  laoreet sit amet. Sed auctor cursus massa at porta. Integer ligula ipsum,
  tristique sit amet orci vel, viverra egestas ligula. Curabitur vehicula tellus
  neque, ac ornare ex malesuada et. In vitae convallis lacus. Aliquam erat
  volutpat. Suspendisse ac imperdiet turpis. Aenean finibus sollicitudin eros
  pharetra congue. Duis ornare egestas augue ut luctus. Proin blandit quam nec
  lacus varius commodo et a urna. Ut id ornare felis, eget fermentum sapien.
</p>

<div class="positioned">Sticky</div>

<p>
  Nam vulputate diam nec tempor bibendum. Donec luctus augue eget malesuada
  ultrices. Phasellus turpis est, posuere sit amet dapibus ut, facilisis sed
  est. Nam id risus quis ante semper consectetur eget aliquam lorem. Vivamus
  tristique elit dolor, sed pretium metus suscipit vel. Mauris ultricies lectus
  sed lobortis finibus. Vivamus eu urna eget velit cursus viverra quis
  vestibulum sem. Aliquam tincidunt eget purus in interdum. Cum sociis natoque
  penatibus et magnis dis parturient montes, nascetur ridiculus mus.
</p>

<p>
  Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla luctus aliquam
  dolor, eu lacinia lorem placerat vulputate. Duis felis orci, pulvinar id metus
  ut, rutrum luctus orci. Cras porttitor imperdiet nunc, at ultricies tellus
  laoreet sit amet. Sed auctor cursus massa at porta. Integer ligula ipsum,
  tristique sit amet orci vel, viverra egestas ligula. Curabitur vehicula tellus
  neque, ac ornare ex malesuada et. In vitae convallis lacus. Aliquam erat
  volutpat. Suspendisse ac imperdiet turpis. Aenean finibus sollicitudin eros
  pharetra congue. Duis ornare egestas augue ut luctus. Proin blandit quam nec
  lacus varius commodo et a urna. Ut id ornare felis, eget fermentum sapien.
</p>
```

```css hidden live-sample___basic-sticky
body {
  width: 500px;
  margin: 0 auto;
}

.positioned {
  background: rgb(255 84 104 / 30%);
  border: 2px solid rgb(255 84 104);
  padding: 10px;
  margin: 10px;
  border-radius: 5px;
}
```

```css live-sample___basic-sticky
.positioned {
  position: sticky;
  top: 30px;
  left: 30px;
}
```

{{ EmbedLiveSample('basic-sticky', '100%', 200) }}

### Scrollendes Verzeichnis

Ein interessanter und häufiger Einsatz von `position: sticky` ist eine scrollende Verzeichnisseite, bei der verschiedene Überschriften am oberen Seitenrand haften bleiben, sobald sie ihn erreichen. Das Markup für ein solches Beispiel könnte so aussehen:

```html live-sample___sticky-scrolling-index
<h1>Sticky scrolling index</h1>

<dl>
  <dt>A</dt>
  <dd>Apple</dd>
  <dd>Ant</dd>
  <dd>Altimeter</dd>
  <dd>Airplane</dd>
  <dt>B</dt>
  <dd>Bird</dd>
  <dd>Buzzard</dd>
  <dd>Bee</dd>
  <dd>Banana</dd>
  <dd>Beanstalk</dd>
  <dt>C</dt>
  <dd>Calculator</dd>
  <dd>Cane</dd>
  <dd>Camera</dd>
  <dd>Camel</dd>
  <dt>D</dt>
  <dd>Duck</dd>
  <dd>Dime</dd>
  <dd>Dipstick</dd>
  <dd>Drone</dd>
</dl>

<p>Index continued below.</p>

<dl>
  <dt>E</dt>
  <dd>Egg</dd>
  <dd>Elephant</dd>
  <dd>Egret</dd>
</dl>
```

Mit `position: sticky` und einem {{cssxref("top")}}-Wert von `0` bleibt jedes {{htmlelement("dt")}} am oberen Rand des Viewports haften, sobald es ihn erreicht. In der ersten Liste überdeckt jede Überschrift die vorherige, wenn sie den oberen Rand erreicht. Sobald der untere Rand des ersten {{htmlelement("dl")}} den unteren Rand der Überschrift `D` erreicht, scrollt die Überschrift weiter. Der Absatz zwischen den Listen lässt erkennen, wie `D` den Viewport verlässt, bevor `E` haften bleibt.

```css live-sample___sticky-scrolling-index
dt {
  background-color: black;
  color: white;
  padding: 10px;
  position: sticky;
  top: 0;
  left: 0;
  margin: 1em 0;
}
```

```css hidden live-sample___sticky-scrolling-index
body {
  width: 500px;
  margin: 0 auto;
  padding-bottom: 100vh;
}

p {
  margin-block: 3em;
}
```

{{ EmbedLiveSample('sticky-scrolling-index', '100%', 200) }}

Sticky-Elemente haften relativ zum nächsten Vorfahren mit einem „Scrolling-Mechanismus“. Ob ein solcher vorhanden ist, wird durch die Eigenschaft [overflow](/de/docs/Web/CSS/Reference/Properties/overflow) der Vorfahren bestimmt.

## Zusammenfassung

Ich hoffe, das Experimentieren mit den Grundlagen der Positionierung hat Ihnen Spaß gemacht. Für vollständige Layouts ist sie zwar nicht die ideale Methode, für viele konkrete Aufgaben aber gut geeignet.

Im nächsten Artikel finden Sie einige Tests, mit denen Sie prüfen können, wie gut Sie diese Informationen verstanden und behalten haben.

## Siehe auch

- Die Referenz zur Eigenschaft {{cssxref("position")}}.
- [Praktische Beispiele zur Positionierung](/de/docs/Learn_web_development/Core/CSS_layout/Practical_positioning_examples) mit weiteren nützlichen Ideen.

{{PreviousMenuNext("Learn_web_development/Core/CSS_layout/Test_your_skills/Floats", "Learn_web_development/Core/CSS_layout/Test_your_skills/Position", "Learn_web_development/Core/CSS_layout")}}
