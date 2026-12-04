---
title: Listen gestalten
slug: Learn_web_development/Core/Text_styling/Styling_lists
l10n:
  sourceCommit: 85ffac2213eec89f9f45c66a1669902465a25441
---

{{PreviousMenuNext("Learn_web_development/Core/Text_styling/Fundamentals", "Learn_web_development/Core/Text_styling/Styling_links", "Learn_web_development/Core/Text_styling")}}

[Listen](/de/docs/Learn_web_development/Core/Structuring_content/Lists) verhalten sich größtenteils wie anderer Text. Es gibt jedoch einige CSS-Eigenschaften speziell für Listen, die Sie kennen sollten, sowie bewährte Vorgehensweisen, die Sie berücksichtigen sollten. Dieser Artikel erklärt beides.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        <a href="/de/docs/Learn_web_development/Core/Structuring_content"
          >Inhalte mit HTML strukturieren</a
        > und
        <a href="/de/docs/Learn_web_development/Core/Styling_basics">Grundlagen der CSS-Gestaltung</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Abstände zwischen Listenelementen festlegen, zum Beispiel mit margin oder line-height.</li>
          <li><code>list-style</code>-Eigenschaften verwenden.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Ein einfaches Listenbeispiel

Sehen wir uns ein einfaches Listenbeispiel an. In diesem Artikel betrachten wir ungeordnete Listen, geordnete Listen und Beschreibungslisten. Sie haben einige gemeinsame Gestaltungsmöglichkeiten, aber auch jeweils eigene.

Der HTML-Code für unser Listenbeispiel sieht so aus:

```html live-sample___unstyled live-sample___initial-style live-sample___finished-style
<h2>Shopping (unordered) list</h2>

<p>
  Paragraph for reference, paragraph for reference, paragraph for reference,
  paragraph for reference, paragraph for reference, paragraph for reference.
</p>

<ul>
  <li>Hummus</li>
  <li>Pita</li>
  <li>Green salad</li>
  <li>Halloumi</li>
</ul>

<h2>Recipe (ordered) list</h2>

<p>
  Paragraph for reference, paragraph for reference, paragraph for reference,
  paragraph for reference, paragraph for reference, paragraph for reference.
</p>

<ol>
  <li>Toast pita, leave to cool, then slice down the edge.</li>
  <li>
    Fry the halloumi in a shallow, non-stick pan, until browned on both sides.
  </li>
  <li>Wash and chop the salad.</li>
  <li>Fill pita with salad, hummus, and fried halloumi.</li>
</ol>

<h2>Ingredient description list</h2>

<p>
  Paragraph for reference, paragraph for reference, paragraph for reference,
  paragraph for reference, paragraph for reference, paragraph for reference.
</p>

<dl>
  <dt>Hummus</dt>
  <dd>
    A thick dip/sauce generally made from chick peas blended with tahini, lemon
    juice, salt, garlic, and other ingredients.
  </dd>
  <dt>Pita</dt>
  <dd>A soft, slightly leavened flatbread.</dd>
  <dt>Halloumi</dt>
  <dd>
    A semi-hard, unripened, brined cheese with a higher-than-usual melting
    point, usually made from goat/sheep milk.
  </dd>
  <dt>Green salad</dt>
  <dd>That green healthy stuff that many of us just use to garnish kebabs.</dd>
</dl>
```

Ohne Gestaltung wird er wie folgt dargestellt:

{{embedlivesample("unstyled", "100%", 400)}}

Untersuchen Sie diese Listenelemente mit den [Entwicklerwerkzeugen Ihres Browsers](/de/docs/Learn_web_development/Howto/Tools_and_setup/What_are_browser_developer_tools). Dabei werden Sie einige Standardstile feststellen:

- Die Elemente {{htmlelement("ul")}} und {{htmlelement("ol")}} haben oben und unten einen {{cssxref("margin")}} von `16px` (`1em`) und einen {{cssxref("padding-left")}} von `40px` (`2.5em`). Wenn das Attribut für die Schreibrichtung [`dir`](/de/docs/Web/HTML/Reference/Global_attributes/dir) bei `ul`- und `ol`-Elementen auf rechts nach links (`rtl`) gesetzt ist, wird stattdessen {{cssxref("padding-right")}} wirksam; dessen Standardwert beträgt `40px` (`2.5em`).
- Für die Abstände der Listeneinträge ({{htmlelement("li")}}-Elemente) sind keine Standardwerte festgelegt.
- Das Element {{htmlelement("dl")}} hat oben und unten einen {{cssxref("margin")}} von `16px` (`1em`), aber kein festgelegtes Padding.
- Die {{htmlelement("dd")}}-Elemente haben einen {{cssxref("margin-left")}} von `40px` (`2.5em`).
- Die {{htmlelement("p")}}-Elemente, die wir zum Vergleich eingefügt haben, haben oben und unten einen {{cssxref("margin")}} von `16px` (`1em`) – genau wie die verschiedenen Listentypen.

## Abstände in Listen festlegen

Wenn Sie Listen gestalten, sollten Sie ihre Stile so anpassen, dass sie vertikal dieselben Abstände wie die umgebenden Elemente (etwa Absätze und Bilder; dies wird manchmal als vertikaler Rhythmus bezeichnet) und horizontal dieselben Abstände untereinander aufweisen. Typischer CSS-Code für die Textgestaltung und Abstände könnte so aussehen:

```css live-sample___initial-style live-sample___list-style-type live-sample___list-style-position live-sample___custom-bullets live-sample___finished-style
html {
  font-family: "Helvetica", "Arial", sans-serif;
  font-size: 10px;
}

h2 {
  font-size: 2rem;
}

ul,
ol,
dl,
p {
  font-size: 1.5rem;
  line-height: 1.5;
}

dt {
  font-weight: bold;
}
```

- Die erste Regel legt eine Schriftart für die gesamte Website und eine Basisschriftgröße von 10px fest. Diese Werte werden an alle Elemente der Seite vererbt.
- Die Regeln 2 und 3 legen relative Schriftgrößen für Überschriften, verschiedene Listentypen und Absätze sowie dieselbe {{cssxref("line-height")}} für die Listentypen und Absätze fest. Dadurch erhalten jeder Absatz und jeder Listeneintrag dieselbe Schriftgröße und denselben vertikalen Zeilenabstand, was für einen einheitlichen vertikalen Rhythmus sorgt.
  > [!NOTE]
  > Da sowohl `font-size` als auch `line-height` vererbt werden, übernehmen die Kindelemente der Listen (`<li>`, `<dt>` und `<dd>`) diese Werte von ihren Elternelementen.
- Regel 4 legt für die Begriffe der Beschreibungslisten (`<dt>`) eine fette {{cssxref("font-weight")}} fest, damit sie sich optisch abheben.

Auf unseren zuvor gezeigten HTML-Code angewendet, führt dies zu folgender Darstellung:

{{embedlivesample("initial-style", "100%", 400)}}

## Listenspezifische Stile

Nachdem wir uns allgemeine Techniken für Listenabstände angesehen haben, betrachten wir nun einige listenspezifische Eigenschaften. Zunächst sollten Sie drei Eigenschaften kennen, die für {{htmlelement("ul")}}- oder {{htmlelement("ol")}}-Elemente festgelegt werden können:

- {{cssxref("list-style-type")}}: Legt die Art der Listenmarkierungen fest, zum Beispiel Quadrate oder Kreise für eine ungeordnete Liste oder Zahlen, Buchstaben oder römische Ziffern für eine geordnete Liste.
- {{cssxref("list-style-position")}}: Legt fest, ob die Markierungen am Anfang jedes Eintrags innerhalb oder außerhalb der Listeneinträge erscheinen.
- {{cssxref("list-style-image")}}: Ermöglicht die Verwendung eines eigenen Bildes als Listenmarkierung anstelle eines einfachen Quadrats oder Kreises.

### Arten von Listenmarkierungen

Wie oben erwähnt, können Sie mit der Eigenschaft {{cssxref("list-style-type")}} festlegen, welche Art von Listenmarkierung verwendet wird. In unserem Beispiel haben wir für die geordnete Liste römische Ziffern in Großschreibung festgelegt:

```html hidden live-sample___list-style-type live-sample___list-style-position
<ol>
  <li>Toast pita, leave to cool, then slice down the edge.</li>
  <li>
    Fry the halloumi in a shallow, non-stick pan, until browned on both sides.
  </li>
  <li>Wash and chop the salad.</li>
  <li>Fill pita with salad, hummus, and fried halloumi.</li>
</ol>
```

```css live-sample___list-style-type
ol {
  list-style-type: upper-roman;
}
```

Das ergibt folgende Darstellung:

{{embedlivesample("list-style-type", "100%", 120)}}

Weitere Möglichkeiten finden Sie auf der Referenzseite zu {{cssxref("list-style-type")}}.

### Position der Listenmarkierungen

Die Eigenschaft {{cssxref("list-style-position")}} legt fest, ob die Markierungen innerhalb der Listeneinträge oder davor außerhalb erscheinen. Der Standardwert ist `outside`; dadurch stehen die Markierungen außerhalb der Listeneinträge, wie oben zu sehen.

Wenn Sie den Wert auf `inside` setzen, stehen die Markierungen innerhalb der Zeilen:

```css live-sample___list-style-position live-sample___finished-style
ol {
  list-style-type: upper-roman;
  list-style-position: inside;
}
```

{{embedlivesample("list-style-position", "100%", 120)}}

### Ein eigenes Bild als Listenmarkierung verwenden

Mit der Eigenschaft {{cssxref("list-style-image")}} können Sie ein eigenes Bild als Listenmarkierung verwenden. Die Syntax sieht so aus:

```css
ul {
  list-style-image: url("https://mdn.github.io/shared-assets/images/examples/star-shape.png");
}
```

Diese Eigenschaft bietet allerdings nur eingeschränkte Möglichkeiten, die Position, Größe und andere Aspekte der Markierungen zu steuern. Dafür eignen sich die Eigenschaften rund um {{cssxref("background")}} besser, die Sie in der vorherigen Lektion [Hintergründe und Rahmen](/de/docs/Learn_web_development/Core/Styling_basics/Backgrounds_and_borders) kennengelernt haben.

In unserem fertigen Beispiel haben wir die ungeordnete Liste folgendermaßen gestaltet:

```html hidden live-sample___custom-bullets
<ul>
  <li>Hummus</li>
  <li>Pita</li>
  <li>Green salad</li>
  <li>Halloumi</li>
</ul>
```

```css live-sample___custom-bullets live-sample___finished-style
ul {
  padding-left: 2rem;
  list-style-type: none;
}

ul li {
  padding-left: 2rem;
  background-image: url("https://mdn.github.io/shared-assets/images/examples/star-shape.png");
  background-position: 0 0;
  background-size: 1.6rem 1.6rem;
  background-repeat: no-repeat;
}
```

Dabei haben wir Folgendes getan:

- Den {{cssxref("padding-left")}} des {{htmlelement("ul")}} vom Standardwert `40px` auf `20px` reduziert und für die Listeneinträge denselben Wert festgelegt. So bleiben die Listeneinträge insgesamt an den Einträgen der geordneten Liste und den Beschreibungen der Beschreibungsliste ausgerichtet. Zugleich haben die Listeneinträge genügend Innenabstand für die Hintergrundbilder. Ohne diese Anpassung würden die Hintergrundbilder den Text der Listeneinträge überlagern, was unordentlich aussähe.
- {{cssxref("list-style-type")}} auf `none` gesetzt, damit standardmäßig keine Listenmarkierungen erscheinen. Stattdessen verwenden wir Eigenschaften rund um {{cssxref("background")}} für die Markierungen.
- Jedem Eintrag der ungeordneten Liste eine Markierung hinzugefügt. Dafür sind folgende Eigenschaften relevant:
  - {{cssxref("background-image")}}: Verweist auf den Pfad der Bilddatei, die als Listenmarkierung verwendet werden soll.
  - {{cssxref("background-position")}}: Legt fest, wo das Bild im Hintergrund des ausgewählten Elements erscheint. Hier verwenden wir `0 0`, sodass die Markierung ganz oben links in jedem Listeneintrag erscheint.
  - {{cssxref("background-size")}}: Legt die Größe des Hintergrundbildes fest. Idealerweise sollten die Markierungen etwa so groß wie die Listeneinträge sein (oder geringfügig kleiner oder größer). Wir verwenden `1.6rem` (`16px`). Das passt gut zu den `20px` Innenabstand, die wir für die Markierung vorgesehen haben: 16px für die Markierung plus 4px Abstand zum Text des Listeneintrags.
  - {{cssxref("background-repeat")}}: Standardmäßig werden Hintergrundbilder wiederholt, bis sie den verfügbaren Hintergrundbereich ausfüllen. Wir möchten das Bild jedoch pro Eintrag nur einmal anzeigen und setzen den Wert daher auf `no-repeat`.

Das ergibt folgendes Ergebnis:

{{embedlivesample("custom-bullets", "100%", 120)}}

### Die Kurzschreibweise list-style

Die drei oben genannten Eigenschaften lassen sich gemeinsam mit der Kurzschreibweise {{cssxref("list-style")}} festlegen. Beispielsweise lässt sich das folgende CSS:

```css
ul {
  list-style-type: square;
  list-style-image: url("example.png");
  list-style-position: inside;
}
```

durch dieses ersetzen:

```css
ul {
  list-style: square url("example.png") inside;
}
```

Die Werte können in beliebiger Reihenfolge stehen. Sie können einen, zwei oder alle drei Werte angeben. Für nicht angegebene Eigenschaften gelten die Standardwerte `disc`, `none` und `outside`. Wenn sowohl ein `type` als auch ein `image` angegeben sind, dient der Typ als Ersatz, falls das Bild aus irgendeinem Grund nicht geladen werden kann.

## Vollständiges Beispiel

In den letzten Abschnitten haben wir die Auswirkungen einzelner Listenfunktionen gezeigt. Wenn wir sie alle auf unseren ursprünglichen HTML-Code anwenden, erhalten wir folgendes Ergebnis:

{{embedlivesample("finished-style", "100%", 400)}}

## Die Nummerierung von Listen steuern

Manchmal möchten Sie eine geordnete Liste anders nummerieren – zum Beispiel bei einer anderen Zahl als 1 beginnen, rückwärts zählen oder in Schritten von mehr als 1 zählen. HTML und CSS bieten dafür einige Möglichkeiten.

### start

Mit dem Attribut [`start`](/de/docs/Web/HTML/Reference/Elements/ol#start) können Sie die Nummerierung der Liste bei einer anderen Zahl als 1 beginnen lassen. Das folgende Beispiel:

```html live-sample___counting-control
<ol start="4">
  <li>Toast pita, leave to cool, then slice down the edge.</li>
  <li>
    Fry the halloumi in a shallow, non-stick pan, until browned on both sides.
  </li>
  <li>Wash and chop the salad.</li>
  <li>Fill pita with salad, hummus, and fried halloumi.</li>
</ol>
```

ergibt diese Ausgabe:

{{ EmbedLiveSample('counting-control', '100%', 150) }}

### reversed

Mit dem Attribut [`reversed`](/de/docs/Web/HTML/Reference/Elements/ol#reversed) läuft die Nummerierung der Liste abwärts statt aufwärts. Das folgende Beispiel:

```html live-sample___counting-control-reversed
<ol start="4" reversed>
  <li>Toast pita, leave to cool, then slice down the edge.</li>
  <li>
    Fry the halloumi in a shallow, non-stick pan, until browned on both sides.
  </li>
  <li>Wash and chop the salad.</li>
  <li>Fill pita with salad, hummus, and fried halloumi.</li>
</ol>
```

ergibt diese Ausgabe:

{{ EmbedLiveSample('counting-control-reversed', '100%', 150) }}

> [!NOTE]
> Wenn eine rückwärts nummerierte Liste mehr Einträge enthält, als der Wert des Attributs `start` angibt, wird nach null mit negativen Werten weitergezählt.

### value

Mit dem Attribut [`value`](/de/docs/Web/HTML/Reference/Elements/li#value) können Sie Listeneinträgen bestimmte Zahlenwerte zuweisen. Das folgende Beispiel:

```html live-sample___counting-control-values
<ol>
  <li value="2">Toast pita, leave to cool, then slice down the edge.</li>
  <li value="4">
    Fry the halloumi in a shallow, non-stick pan, until browned on both sides.
  </li>
  <li value="6">Wash and chop the salad.</li>
  <li value="8">Fill pita with salad, hummus, and fried halloumi.</li>
</ol>
```

ergibt diese Ausgabe:

{{ EmbedLiveSample('counting-control-values', '100%', 150) }}

> [!NOTE]
> Auch wenn Sie einen {{cssxref("list-style-type")}} verwenden, der keine Zahlen anzeigt, müssen Sie im Attribut `value` die entsprechenden Zahlenwerte angeben.

## Jetzt sind Sie dran: Eine verschachtelte Liste gestalten

Es ist Zeit für eine weitere Aufgabe. Diesmal sollen Sie das bisher Gelernte anwenden und eine verschachtelte Liste gestalten.

1. Klicken Sie im folgenden Codeblock auf **„Play“**, um das Beispiel im MDN Playground zu bearbeiten.
2. Gestalten Sie die ungeordnete Liste mit quadratischen Listenmarkierungen.
3. Legen Sie für die Einträge der ungeordneten und der geordneten Liste eine `line-height` vom `1.5`-Fachen ihrer `font-size` fest.
4. Verwenden Sie für die Markierungen der geordneten Liste Kleinbuchstaben.
5. Experimentieren Sie nach Belieben mit dem Listenbeispiel, etwa mit verschiedenen Markierungen, Abständen oder anderen Eigenschaften.

Wenn Ihnen ein Fehler unterläuft, können Sie Ihre Änderungen mit der Schaltfläche _Reset_ im MDN Playground zurücksetzen. Falls Sie nicht weiterkommen, finden Sie die Lösung unter der Beispielausgabe.

```html live-sample___styling_lists
<ul>
  <li>First, light the candle.</li>
  <li>Next, open the box.</li>
  <li>
    Finally, place the three magic items in the box, in this exact order, to
    complete the spell:
    <ol>
      <li>The book of spells</li>
      <li>The shiny rod</li>
      <li>The goblin statue</li>
    </ol>
  </li>
</ul>
```

```css live-sample___styling_lists

```

{{ EmbedLiveSample('styling_lists', "100%", 160) }}

<details>
<summary>Klicken Sie hier, um die Lösung anzuzeigen</summary>

Ihr fertiges CSS sollte ungefähr so aussehen:

```css
ul {
  list-style-type: square;
  line-height: 1.5;
}

ol {
  list-style-type: lower-alpha;
}
```

Hier haben wir `line-height` für das äußere `<ul>` festgelegt. Dabei kommt erneut die Vererbung zum Tragen: Alle `<li>`-Elemente übernehmen die `line-height`, sowohl die innerhalb des `<ul>` als auch die tiefer im `<ol>` verschachtelten. Alternativ könnten Sie `line-height` direkt für die `<li>`-Elemente festlegen:

```css
ul {
  list-style-type: square;
}

li {
  line-height: 1.5;
}
```

</details>

## Zusammenfassung

Listen zu gestalten ist relativ einfach, sobald Sie einige grundlegende Prinzipien und die entsprechenden Eigenschaften kennen. Im nächsten Artikel beschäftigen wir uns mit Techniken zur Gestaltung von Links.

{{PreviousMenuNext("Learn_web_development/Core/Text_styling/Fundamentals", "Learn_web_development/Core/Text_styling/Styling_links", "Learn_web_development/Core/Text_styling")}}
