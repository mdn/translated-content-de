---
title: Floats
slug: Learn_web_development/Core/CSS_layout/Floats
l10n:
  sourceCommit: 43036a83fff41db9f84a7f2e3b4b75203abbbeb0
---

{{PreviousMenuNext("Learn_web_development/Core/CSS_layout/Introduction", "Learn_web_development/Core/CSS_layout/Test_your_skills/Floats", "Learn_web_development/Core/CSS_layout")}}

Die Eigenschaft {{cssxref("float")}} wurde ursprünglich entwickelt, um Bilder innerhalb von Textblöcken umfließen zu lassen. Später wurde sie zu einem der am häufigsten verwendeten Werkzeuge für mehrspaltige Layouts auf Webseiten. Mit der Einführung von Flexbox und Grid wird sie nun wieder für ihren ursprünglichen Zweck verwendet, wie dieser Artikel erklärt.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        <a href="/de/docs/Learn_web_development/Core/Structuring_content"
          >Inhalte mit HTML strukturieren</a
        >,
        <a href="/de/docs/Learn_web_development/Core/Styling_basics">Grundlagen der Gestaltung mit CSS</a>,
        <a href="/de/docs/Learn_web_development/Core/Text_styling/Fundamentals">Grundlagen der Text- und Schriftgestaltung</a>,
        Vertrautheit mit <a href="/de/docs/Learn_web_development/Core/CSS_layout/Introduction">den grundlegenden Konzepten des CSS-Layouts</a>.
      </td>
    </tr>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Den Zweck von Floats verstehen: Bilder innerhalb von Textspalten umfließen lassen sowie weitere Techniken wie Initialen und umflossene Infokästen umsetzen.</li>
          <li>Verstehen, dass Floats früher für mehrspaltige Layouts verwendet wurden, dies dank besserer verfügbarer Werkzeuge heute aber nicht mehr üblich ist.</li>
          <li>Mit der Eigenschaft <code>float</code> Floats erstellen.</li>
          <li>Floats mit <code>clear</code> und dem Wert <code>display: flow-root</code> bereinigen.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Hintergrund zu Floats

Die Eigenschaft {{cssxref("float")}} wurde eingeführt, damit Webentwickler Layouts erstellen können, in denen ein Bild innerhalb einer Textspalte steht und der Text links oder rechts darum herumfließt. So etwas findet man beispielsweise in Zeitungslayouts.

Webentwickler erkannten jedoch schnell, dass sich nicht nur Bilder, sondern beliebige Elemente mit `float` versehen lassen. Dadurch wurde die Eigenschaft auch für andere Zwecke genutzt, etwa für gestalterische Effekte wie [Initialen](https://css-tricks.com/snippets/css/drop-caps/).

Floats wurden häufig verwendet, um ganze Website-Layouts mit mehreren nebeneinanderstehenden Informationsspalten zu erstellen. Ohne Floats würden die Spalten standardmäßig in der Reihenfolge, in der sie im Quelltext stehen, untereinander erscheinen. Inzwischen gibt es neuere und bessere Layout-Techniken. Floats auf diese Weise einzusetzen, gilt als veraltete Technik.

In diesem Artikel konzentrieren wir uns auf die sinnvollen Einsatzmöglichkeiten von Floats.

## Ein Beispiel für Floats

Sehen wir uns an, wie Floats verwendet werden. Wir beginnen mit einem Beispiel, bei dem Text um ein Element herumfließt. Sie können mitmachen, indem Sie auf Ihrem Computer eine neue Datei namens `index.html` erstellen, sie mit einer [HTML-Vorlage](https://github.com/mdn/learning-area/blob/main/html/introduction-to-html/getting-started/index.html) füllen und den folgenden Code an den passenden Stellen einfügen. Am Ende dieses Abschnitts sehen Sie ein interaktives Beispiel des fertigen Codes.

Beginnen wir mit etwas HTML. Fügen Sie Folgendes in den Body Ihres HTML-Dokuments ein und entfernen Sie zuvor alles, was sich dort befindet:

```html
<h1>Float example</h1>

<div class="box">Float</div>

<p>
  Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla luctus aliquam
  dolor, eu lacinia lorem placerat vulputate. Duis felis orci, pulvinar id metus
  ut, rutrum luctus orci. Cras porttitor imperdiet nunc, at ultricies tellus
  laoreet sit amet.
</p>

<p>
  Sed auctor cursus massa at porta. Integer ligula ipsum, tristique sit amet
  orci vel, viverra egestas ligula. Curabitur vehicula tellus neque, ac ornare
  ex malesuada et. In vitae convallis lacus. Aliquam erat volutpat. Suspendisse
  ac imperdiet turpis. Aenean finibus sollicitudin eros pharetra congue. Duis
  ornare egestas augue ut luctus. Proin blandit quam nec lacus varius commodo et
  a urna. Ut id ornare felis, eget fermentum sapien.
</p>

<p>
  Nam vulputate diam nec tempor bibendum. Donec luctus augue eget malesuada
  ultrices. Phasellus turpis est, posuere sit amet dapibus ut, facilisis sed
  est. Nam id risus quis ante semper consectetur eget aliquam lorem. Vivamus
  tristique elit dolor, sed pretium metus suscipit vel. Mauris ultricies lectus
  sed lobortis finibus. Vivamus eu urna eget velit cursus viverra quis
  vestibulum sem. Aliquam tincidunt eget purus in interdum. Cum sociis natoque
  penatibus et magnis dis parturient montes, nascetur ridiculus mus.
</p>
```

Wenden Sie nun das folgende CSS auf Ihr HTML an – entweder mit einem {{htmlelement("style")}}-Element oder über ein {{htmlelement("link")}}-Element zu einer separaten `.css`-Datei:

```css
body {
  width: 90%;
  max-width: 900px;
  margin: 0 auto;
  font:
    0.9em/1.2 "Helvetica",
    "Arial",
    sans-serif;
}

.box {
  width: 150px;
  height: 100px;
  border-radius: 5px;
  background-color: rgb(207 232 220);
  padding: 1em;
}
```

Wenn Sie die Datei speichern und die Seite neu laden, sehen Sie in etwa das erwartete Ergebnis: Die Box steht im normalen Layoutfluss über dem Text.

### Die Box floaten lassen

Damit die Box vom Text umflossen wird, fügen Sie der Regel `.box` die Eigenschaften {{cssxref("float")}} und {{cssxref("margin-right")}} hinzu:

```html hidden
<h1>Float example</h1>

<div class="box">Float</div>

<p>
  Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla luctus aliquam
  dolor, eu lacinia lorem placerat vulputate. Duis felis orci, pulvinar id metus
  ut, rutrum luctus orci. Cras porttitor imperdiet nunc, at ultricies tellus
  laoreet sit amet.
</p>

<p>
  Sed auctor cursus massa at porta. Integer ligula ipsum, tristique sit amet
  orci vel, viverra egestas ligula. Curabitur vehicula tellus neque, ac ornare
  ex malesuada et. In vitae convallis lacus. Aliquam erat volutpat. Suspendisse
  ac imperdiet turpis. Aenean finibus sollicitudin eros pharetra congue. Duis
  ornare egestas augue ut luctus. Proin blandit quam nec lacus varius commodo et
  a urna. Ut id ornare felis, eget fermentum sapien.
</p>

<p>
  Nam vulputate diam nec tempor bibendum. Donec luctus augue eget malesuada
  ultrices. Phasellus turpis est, posuere sit amet dapibus ut, facilisis sed
  est. Nam id risus quis ante semper consectetur eget aliquam lorem. Vivamus
  tristique elit dolor, sed pretium metus suscipit vel. Mauris ultricies lectus
  sed lobortis finibus. Vivamus eu urna eget velit cursus viverra quis
  vestibulum sem. Aliquam tincidunt eget purus in interdum. Cum sociis natoque
  penatibus et magnis dis parturient montes, nascetur ridiculus mus.
</p>
```

```css hidden
body {
  width: 90%;
  max-width: 900px;
  margin: 0 auto;
  font:
    0.9em/1.2 "Helvetica",
    "Arial",
    sans-serif;
}
```

```css
.box {
  float: left;
  margin-right: 15px;
  width: 150px;
  height: 100px;
  border-radius: 5px;
  background-color: rgb(207 232 220);
  padding: 1em;
}
```

Wenn Sie die Datei jetzt speichern und die Seite neu laden, sehen Sie etwa Folgendes:

{{EmbedLiveSample('Floating_the_box', '100%', 500)}}

Sehen wir uns an, wie der Float funktioniert. Das Element mit gesetzter `float`-Eigenschaft – in diesem Fall das {{htmlelement("div")}}-Element – wird aus dem normalen Layoutfluss des Dokuments herausgenommen und an die linke Seite seines übergeordneten Containers gesetzt, hier {{htmlelement("body")}}. Inhalte, die im normalen Layoutfluss unter dem gefloateten Element erscheinen würden, fließen nun stattdessen rechts darum herum und füllen den verfügbaren Platz bis zur Oberkante des gefloateten Elements. Dort beginnen sie.

Wird das Element nach rechts gefloatet, ist der Effekt spiegelverkehrt: Das Element steht rechts, und der Inhalt fließt links darum herum. Ändern Sie im letzten Regelsatz den Wert von `float` in `right` und ersetzen Sie {{cssxref("margin-right")}} durch {{cssxref("margin-left")}}, um das Ergebnis zu sehen.

### Den Float sichtbar machen

Wir können dem Float einen Außenabstand geben, um den Text von ihm wegzurücken. Dem Text selbst können wir jedoch keinen Außenabstand geben, um ihn vom Float wegzurücken. Das liegt daran, dass ein gefloatetes Element aus dem normalen Layoutfluss herausgenommen wird und die Boxen der folgenden Elemente tatsächlich hinter dem Float verlaufen. Das können Sie sehen, wenn Sie Ihr Beispiel etwas verändern.

Fügen Sie dem ersten Textabsatz unmittelbar nach der gefloateten Box die Klasse `special` hinzu. Ergänzen Sie dann in Ihrem CSS die folgenden Regeln. Dadurch erhält der Absatz eine Hintergrundfarbe.

```css
.special {
  background-color: rgb(148 255 172);
  padding: 10px;
  color: purple;
}
```

Damit der Effekt deutlicher zu erkennen ist, ändern Sie beim Float `margin-right` in `margin`, sodass auf allen Seiten ein Abstand entsteht. Wie im folgenden Beispiel sehen Sie dann, dass sich der Hintergrund des Absatzes direkt unter der gefloateten Box fortsetzt.

```html hidden
<h1>Float example</h1>

<div class="box">Float</div>

<p class="special">
  Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla luctus aliquam
  dolor, eu lacinia lorem placerat vulputate. Duis felis orci, pulvinar id metus
  ut, rutrum luctus orci. Cras porttitor imperdiet nunc, at ultricies tellus
  laoreet sit amet.
</p>

<p>
  Sed auctor cursus massa at porta. Integer ligula ipsum, tristique sit amet
  orci vel, viverra egestas ligula. Curabitur vehicula tellus neque, ac ornare
  ex malesuada et. In vitae convallis lacus. Aliquam erat volutpat. Suspendisse
  ac imperdiet turpis. Aenean finibus sollicitudin eros pharetra congue. Duis
  ornare egestas augue ut luctus. Proin blandit quam nec lacus varius commodo et
  a urna. Ut id ornare felis, eget fermentum sapien.
</p>

<p>
  Nam vulputate diam nec tempor bibendum. Donec luctus augue eget malesuada
  ultrices. Phasellus turpis est, posuere sit amet dapibus ut, facilisis sed
  est. Nam id risus quis ante semper consectetur eget aliquam lorem. Vivamus
  tristique elit dolor, sed pretium metus suscipit vel. Mauris ultricies lectus
  sed lobortis finibus. Vivamus eu urna eget velit cursus viverra quis
  vestibulum sem. Aliquam tincidunt eget purus in interdum. Cum sociis natoque
  penatibus et magnis dis parturient montes, nascetur ridiculus mus.
</p>
```

```css hidden
body {
  width: 90%;
  max-width: 900px;
  margin: 0 auto;
  font:
    0.9em/1.2 "Helvetica",
    "Arial",
    sans-serif;
}

.box {
  float: left;
  margin: 15px;
  width: 150px;
  height: 150px;
  border-radius: 5px;
  background-color: rgb(207 232 220);
  padding: 1em;
}
```

{{EmbedLiveSample('Visualizing_the_float', '100%', 500)}}

Die [Zeilenboxen](/de/docs/Web/CSS/Guides/Display/Visual_formatting_model#line_boxes) des folgenden Elements wurden verkürzt, damit der Text um den Float herumfließt. Da der Float jedoch aus dem normalen Layoutfluss herausgenommen wurde, erstreckt sich die Box des Absatzes weiterhin über die gesamte Breite.

## Floats bereinigen

Wir haben gesehen, dass ein Float aus dem normalen Layoutfluss herausgenommen wird und andere Elemente neben ihm erscheinen. Wenn wir verhindern möchten, dass das folgende Element nach oben rückt, müssen wir den Float mit der Eigenschaft {{cssxref("clear")}} bereinigen.

Fügen Sie im HTML des vorherigen Beispiels dem zweiten Absatz nach dem gefloateten Element die Klasse `cleared` hinzu. Ergänzen Sie dann Ihr CSS wie folgt:

```css
.cleared {
  clear: left;
}
```

```html hidden
<h1>Float example</h1>

<div class="box">Float</div>

<p class="special">
  Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla luctus aliquam
  dolor, eu lacinia lorem placerat vulputate. Duis felis orci, pulvinar id metus
  ut, rutrum luctus orci. Cras porttitor imperdiet nunc, at ultricies tellus
  laoreet sit amet.
</p>

<p class="cleared">
  Sed auctor cursus massa at porta. Integer ligula ipsum, tristique sit amet
  orci vel, viverra egestas ligula. Curabitur vehicula tellus neque, ac ornare
  ex malesuada et. In vitae convallis lacus. Aliquam erat volutpat. Suspendisse
  ac imperdiet turpis. Aenean finibus sollicitudin eros pharetra congue. Duis
  ornare egestas augue ut luctus. Proin blandit quam nec lacus varius commodo et
  a urna. Ut id ornare felis, eget fermentum sapien.
</p>

<p>
  Nam vulputate diam nec tempor bibendum. Donec luctus augue eget malesuada
  ultrices. Phasellus turpis est, posuere sit amet dapibus ut, facilisis sed
  est. Nam id risus quis ante semper consectetur eget aliquam lorem. Vivamus
  tristique elit dolor, sed pretium metus suscipit vel. Mauris ultricies lectus
  sed lobortis finibus. Vivamus eu urna eget velit cursus viverra quis
  vestibulum sem. Aliquam tincidunt eget purus in interdum. Cum sociis natoque
  penatibus et magnis dis parturient montes, nascetur ridiculus mus.
</p>
```

```css hidden
body {
  width: 90%;
  max-width: 900px;
  margin: 0 auto;
  font:
    0.9em/1.2 "Helvetica",
    "Arial",
    sans-serif;
}

.box {
  float: left;
  margin: 15px;
  width: 150px;
  height: 150px;
  border-radius: 5px;
  background-color: rgb(207 232 220);
  padding: 1em;
}

.special {
  background-color: rgb(148 255 172);
  padding: 10px;
  color: purple;
}

.cleared {
  clear: left;
}
```

{{EmbedLiveSample('Clearing_floats', '100%', 600)}}

Sie sollten sehen, dass der zweite Absatz nun unterhalb des gefloateten Elements beginnt und nicht mehr daneben erscheint. Die Eigenschaft `clear` akzeptiert folgende Werte:

- `left`: Nach links gefloatete Elemente bereinigen.
- `right`: Nach rechts gefloatete Elemente bereinigen.
- `both`: Alle gefloateten Elemente bereinigen, unabhängig davon, ob sie links oder rechts stehen.

## Boxen bereinigen, die einen Float umschließen

Sie wissen jetzt, wie Sie verhindern, dass ein Element nach einem Float neben diesem erscheint. Sehen wir uns nun an, was passiert, wenn ein hoher Float und ein kurzer Absatz gemeinsam in einer Box liegen.

### Das Problem

Ändern Sie Ihr Dokument so, dass der erste Absatz und die gefloatete Box gemeinsam von einem {{htmlelement("div")}}-Element mit der Klasse `wrapper` umschlossen werden.

```html live-sample___the_problem
<div class="wrapper">
  <div class="box">Float1</div>

  <p>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla luctus
    aliquam dolor, eu lacinia lorem placerat vulputate. Duis felis orci,
    pulvinar id metus ut, rutrum luctus orci. Cras porttitor imperdiet nunc, at
    ultricies tellus laoreet sit amet.
  </p>
</div>
```

Fügen Sie in Ihrem CSS die folgende Regel für die Klasse `.wrapper` hinzu und laden Sie die Seite neu:

```css live-sample___the_problem
.wrapper {
  background-color: rgb(148 255 172);
  padding: 10px;
  color: purple;
}
```

Entfernen Sie außerdem die zuvor hinzugefügte Klasse `.cleared`:

```css
.cleared {
  clear: left;
}
```

Sie werden sehen, dass die Hintergrundfarbe hinter dem Float weiterläuft – genau wie in dem Beispiel, in dem wir dem Absatz eine Hintergrundfarbe gegeben haben.

```html hidden live-sample___the_problem
<p>
  Sed auctor cursus massa at porta. Integer ligula ipsum, tristique sit amet
  orci vel, viverra egestas ligula. Curabitur vehicula tellus neque, ac ornare
  ex malesuada et. In vitae convallis lacus. Aliquam erat volutpat. Suspendisse
  ac imperdiet turpis. Aenean finibus sollicitudin eros pharetra congue. Duis
  ornare egestas augue ut luctus. Proin blandit quam nec lacus varius commodo et
  a urna. Ut id ornare felis, eget fermentum sapien.
</p>

<p>
  Nam vulputate diam nec tempor bibendum. Donec luctus augue eget malesuada
  ultrices. Phasellus turpis est, posuere sit amet dapibus ut, facilisis sed
  est. Nam id risus quis ante semper consectetur eget aliquam lorem. Vivamus
  tristique elit dolor, sed pretium metus suscipit vel. Mauris ultricies lectus
  sed lobortis finibus. Vivamus eu urna eget velit cursus viverra quis
  vestibulum sem. Aliquam tincidunt eget purus in interdum. Cum sociis natoque
  penatibus et magnis dis parturient montes, nascetur ridiculus mus.
</p>
```

```css hidden live-sample___the_problem
body {
  width: 90%;
  max-width: 900px;
  margin: 0 auto;
  font:
    0.9em/1.2 "Helvetica",
    "Arial",
    sans-serif;
}

.box {
  float: left;
  margin: 15px;
  width: 150px;
  height: 150px;
  border-radius: 5px;
  background-color: rgb(207 232 220);
  padding: 1em;
  color: black;
}
```

{{EmbedLiveSample('the_problem', '100%', 600)}}

Der Grund ist erneut, dass der Float aus dem normalen Layoutfluss herausgenommen wurde. Vielleicht erwarten Sie, dass der nachfolgende Inhalt unterhalb der gefloateten Box beginnt, wenn Sie diese und den sie umfließenden Text des ersten Absatzes gemeinsam umschließen. Das ist jedoch nicht der Fall.

### display: flow-root

Damit der Wrapper den Float einschließt, setzen Sie seine Eigenschaft {{cssxref("display")}} auf `flow-root`. Dadurch entsteht ein neuer Blockformatierungskontext, sodass die Höhe des Wrappers den Float berücksichtigt.

```css
.wrapper {
  background-color: rgb(148 255 172);
  padding: 10px;
  color: purple;
  display: flow-root;
}
```

```html hidden
<h1>Float example</h1>
<div class="wrapper">
  <div class="box">Float</div>

  <p>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla luctus
    aliquam dolor, eu lacinia lorem placerat vulputate. Duis felis orci,
    pulvinar id metus ut, rutrum luctus orci. Cras porttitor imperdiet nunc, at
    ultricies tellus laoreet sit amet.
  </p>
</div>
<p class="cleared">
  Sed auctor cursus massa at porta. Integer ligula ipsum, tristique sit amet
  orci vel, viverra egestas ligula. Curabitur vehicula tellus neque, ac ornare
  ex malesuada et. In vitae convallis lacus. Aliquam erat volutpat. Suspendisse
  ac imperdiet turpis. Aenean finibus sollicitudin eros pharetra congue. Duis
  ornare egestas augue ut luctus. Proin blandit quam nec lacus varius commodo et
  a urna. Ut id ornare felis, eget fermentum sapien.
</p>

<p>
  Nam vulputate diam nec tempor bibendum. Donec luctus augue eget malesuada
  ultrices. Phasellus turpis est, posuere sit amet dapibus ut, facilisis sed
  est. Nam id risus quis ante semper consectetur eget aliquam lorem. Vivamus
  tristique elit dolor, sed pretium metus suscipit vel. Mauris ultricies lectus
  sed lobortis finibus. Vivamus eu urna eget velit cursus viverra quis
  vestibulum sem. Aliquam tincidunt eget purus in interdum. Cum sociis natoque
  penatibus et magnis dis parturient montes, nascetur ridiculus mus.
</p>
```

```css hidden
body {
  width: 90%;
  max-width: 900px;
  margin: 0 auto;
  font:
    0.9em/1.2 "Helvetica",
    "Arial",
    sans-serif;
}

.box {
  float: left;
  margin: 15px;
  width: 150px;
  height: 150px;
  border-radius: 5px;
  background-color: rgb(207 232 220);
  padding: 1em;
  color: black;
}
```

{{EmbedLiveSample('display_flow-root', '100%', 600)}}

## Zusammenfassung

Das ist alles, was Sie über Floats wissen müssen. Im nächsten Artikel finden Sie einige Aufgaben, mit denen Sie überprüfen können, wie gut Sie diese Informationen verstanden und behalten haben.

{{PreviousMenuNext("Learn_web_development/Core/CSS_layout/Introduction", "Learn_web_development/Core/CSS_layout/Test_your_skills/Floats", "Learn_web_development/Core/CSS_layout")}}
