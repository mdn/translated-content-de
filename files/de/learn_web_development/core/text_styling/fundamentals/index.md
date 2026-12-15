---
title: Grundlagen der Text- und Schriftgestaltung
short-title: Grundlagen von Text und Schrift
slug: Learn_web_development/Core/Text_styling/Fundamentals
l10n:
  sourceCommit: 544ba1de341583a75c4bf8578f6a7dc87203b68c
---

{{NextMenu("Learn_web_development/Core/Text_styling/Styling_lists", "Learn_web_development/Core/Text_styling")}}

In diesem Artikel beginnen Sie, die Textgestaltung mit {{Glossary("CSS", "CSS")}} zu erlernen. Wir behandeln ausführlich die Grundlagen der Text- und Schriftgestaltung: Schriftstärke, Schriftfamilie und Schriftstil, die Kurzschreibweise für Schrifteigenschaften, Textausrichtung und weitere Effekte sowie Zeilen- und Zeichenabstände.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        <a href="/de/docs/Learn_web_development/Core/Structuring_content"
          >Inhalte mit HTML strukturieren</a
        > und
        <a href="/de/docs/Learn_web_development/Core/Styling_basics">Grundlagen der Gestaltung mit CSS</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Die Konzepte von Schriftfamilien, Font-Stacks und web-sicheren Schriftarten verstehen.</li>
          <li>Schriftfarbe, -stärke, -größe und -stil festlegen.</li>
          <li>Textausrichtung, Texttransformation und Textdekoration festlegen.</li>
          <li>Die Zeilenhöhe festlegen.</li>
          <li>Wissen, dass es weitere Eigenschaften zur Gestaltung von Schrift und Text gibt, und diese selbst erkunden.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Was gehört zur Textgestaltung mit CSS?

Text innerhalb eines Elements wird in dessen [Inhaltsbereich](/de/docs/Learn_web_development/Core/Styling_basics/Box_model#parts_of_a_box) angeordnet. Er beginnt oben links im Inhaltsbereich (bei rechts-nach-links geschriebenen Sprachen oben rechts) und verläuft bis zum Ende der Zeile. Dort wird er in der nächsten Zeile fortgesetzt. Dieses Muster wiederholt sich, bis der gesamte Inhalt im Bereich angeordnet ist. Textinhalt verhält sich dabei im Wesentlichen wie eine Folge von Inline-Elementen: Er wird nebeneinander in Zeilen angeordnet und erzeugt erst am Zeilenende einen Umbruch – es sei denn, Sie erzwingen mit dem Element {{htmlelement("br")}} einen Zeilenumbruch.

> [!NOTE]
> Falls Sie der vorangegangene Absatz verwirrt hat, ist das kein Problem. Lesen Sie noch einmal unseren Artikel zum [Box-Modell](/de/docs/Learn_web_development/Core/Styling_basics/Box_model), bevor Sie fortfahren.

Die CSS-Eigenschaften zur Textgestaltung lassen sich im Allgemeinen in zwei Kategorien einteilen, die wir in diesem Artikel getrennt betrachten:

- **Schriftgestaltung**: Eigenschaften, die die Schrift eines Textes beeinflussen, etwa welche Schriftart verwendet wird, wie groß sie ist und ob sie fett oder kursiv dargestellt wird.
- **Textlayout**: Eigenschaften, die Abstände und andere Layoutmerkmale des Textes beeinflussen. Damit können Sie beispielsweise die Abstände zwischen Zeilen und Zeichen sowie die Ausrichtung des Textes im Inhaltsbereich anpassen.

> [!NOTE]
> Beachten Sie, dass der Text innerhalb eines Elements als Ganzes von dessen Gestaltung betroffen ist. Sie können einzelne Textabschnitte nur dann auswählen und gestalten, wenn Sie sie in ein geeignetes Element einschließen (etwa {{htmlelement("span")}} oder {{htmlelement("strong")}}) oder ein textspezifisches Pseudoelement verwenden: {{cssxref("::first-letter")}} wählt den ersten Buchstaben des Textes eines Elements aus, {{cssxref("::first-line")}} dessen erste Textzeile und {{cssxref("::selection")}} den aktuell markierten Text.

## Schriftarten

Sehen wir uns die Eigenschaften zur Schriftgestaltung an. Im folgenden Beispiel wenden wir einige CSS-Eigenschaften auf dieses HTML-Beispiel an:

```html live-sample___0unstyled live-sample___1color live-sample___2fonts live-sample___3font-style live-sample___4shadows live-sample___5text-align live-sample___6line-height live-sample___7letter-word-spacing
<h1>Tommy the cat</h1>

<p>Well I remember it as though it were a meal ago…</p>

<p>
  Said Tommy the Cat as he reeled back to clear whatever foreign matter may have
  nestled its way into his mighty throat. Many a fat alley rat had met its
  demise while staring point blank down the cavernous barrel of this awesome
  prowling machine. Truly a wonder of nature this urban predator — Tommy the cat
  had many a story to tell. But it was a rare occasion such as this that he did.
</p>
```

### Farbe

Die Eigenschaft {{cssxref("color")}} legt die Farbe des Vordergrundinhalts der ausgewählten Elemente fest. Das ist normalerweise der Text, kann aber auch andere Dinge umfassen, beispielsweise eine Unter- oder Überstreichung, die mit {{cssxref("text-decoration")}} auf den Text angewendet wurde.

`color` akzeptiert jeden [CSS-Farbwert](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#color), zum Beispiel:

```css live-sample___1color live-sample___2fonts live-sample___3font-style live-sample___4shadows live-sample___5text-align live-sample___6line-height live-sample___7letter-word-spacing
p {
  color: red;
}
```

Dadurch werden die Absätze rot statt standardmäßig schwarz dargestellt:

{{ EmbedLiveSample('1color', '100%', 230) }}

### Schriftfamilien

Um für Ihren Text eine andere Schriftart festzulegen, verwenden Sie die Eigenschaft {{cssxref("font-family")}}. Damit können Sie eine Schriftart oder eine Liste von Schriftarten angeben, die der Browser auf die ausgewählten Elemente anwenden soll. Der Browser verwendet eine Schriftart nur, wenn sie auf dem Gerät verfügbar ist, auf dem die Website aufgerufen wird. Andernfalls greift er auf eine [Standardschriftart](#standardschriftarten) zurück. Ein einfaches Beispiel sieht so aus:

```css
p {
  font-family: "Arial";
}
```

Damit würden alle Absätze einer Seite die Schriftart Arial verwenden, die auf jedem Computer zu finden ist.

> [!NOTE]
> Das interaktive Lernmodul [Web-safe fonts](https://scrimba.com/learn-html-and-css-c0p/~01r?via=mdn) von Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> erklärt, warum Schriftarten wichtig sind, was web-sichere Schriftarten sind und wie Sie Schriftarten in CSS angeben. Eine Übung hilft Ihnen, Ihr Wissen zu überprüfen.

#### Web-sichere Schriftarten

Was die Verfügbarkeit angeht, gibt es nur eine begrenzte Anzahl von Schriftarten, die im Allgemeinen auf allen Systemen vorhanden sind und sich daher weitgehend bedenkenlos verwenden lassen. Diese werden **web-sichere Schriftarten** genannt.

Als Webentwickler möchten wir meist genauer bestimmen, mit welchen Schriftarten unsere Textinhalte angezeigt werden. Das Problem besteht darin, herauszufinden, welche Schriftarten auf dem Computer verfügbar sind, auf dem unsere Webseiten betrachtet werden. Das lässt sich nicht in jedem Fall feststellen. Web-sichere Schriftarten sind jedoch auf nahezu allen Installationen der meistverwendeten Betriebssysteme verfügbar: Windows, macOS, den gängigsten Linux-Distributionen, Android und iOS.

Die Liste der tatsächlich web-sicheren Schriftarten verändert sich mit der Weiterentwicklung der Betriebssysteme. Zumindest derzeit können Sie die folgenden Schriftarten aber als web-sicher betrachten. Viele davon wurden Ende der 1990er- und Anfang der 2000er-Jahre durch die Microsoft-Initiative _[Core fonts for the Web](https://en.wikipedia.org/wiki/Core_fonts_for_the_Web)_ verbreitet:

<table class="standard-table no-markdown">
  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Generischer Typ</th>
      <th scope="col">Hinweise</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Arial</td>
      <td>sans-serif</td>
      <td>
        Es gilt häufig als bewährte Vorgehensweise, <em>Helvetica</em>
        zusätzlich als bevorzugte Alternative zu <em>Arial</em> anzugeben.
        Obwohl sich die Schriftbilder kaum unterscheiden, wird die Form von
        <em>Helvetica</em> oft als ansprechender empfunden. <em>Arial</em> ist
        allerdings weiter verbreitet.
      </td>
    </tr>
    <tr>
      <td>Courier New</td>
      <td>monospace</td>
      <td>
        Auf einigen Betriebssystemen gibt es eine alternative, möglicherweise
        ältere Version von <em>Courier New</em> namens <em>Courier</em>. Es gilt
        als bewährte Vorgehensweise, beide anzugeben und <em>Courier New</em>
        zu bevorzugen.
      </td>
    </tr>
    <tr>
      <td>Georgia</td>
      <td>serif</td>
      <td></td>
    </tr>
    <tr>
      <td>Times New Roman</td>
      <td>serif</td>
      <td>
        Auf einigen Betriebssystemen gibt es eine alternative, möglicherweise
        ältere Version von <em>Times New Roman</em> namens <em>Times</em>. Es
        gilt als bewährte Vorgehensweise, beide anzugeben und
        <em>Times New Roman</em> zu bevorzugen.
      </td>
    </tr>
    <tr>
      <td>Trebuchet MS</td>
      <td>sans-serif</td>
      <td>
        Verwenden Sie diese Schriftart mit Bedacht: Auf mobilen
        Betriebssystemen ist sie nicht weit verbreitet.
      </td>
    </tr>
    <tr>
      <td>Verdana</td>
      <td>sans-serif</td>
      <td></td>
    </tr>
  </tbody>
</table>

> [!NOTE]
> Sie können eine benutzerdefinierte Schriftart zusammen mit einer Webseite herunterladen lassen und so die verwendeten Schriftarten frei anpassen. Solche Schriftarten heißen **Webfonts**. Das ist etwas komplexer; wir behandeln sie später im Modul in einem [separaten Artikel](/de/docs/Learn_web_development/Core/Text_styling/Web_fonts).

#### Standardschriftarten

CSS definiert fünf generische Namen für Schriftarten: `serif`, `sans-serif`, `monospace`, `cursive` und `fantasy`. Diese Bezeichnungen sind sehr allgemein. Welche konkrete Schriftart dafür verwendet wird, hängt vom Browser und Betriebssystem ab. Sie sind eine Lösung für den _ungünstigsten Fall_: Der Browser versucht dann, eine möglichst passende Schriftart bereitzustellen. Bei `serif`, `sans-serif` und `monospace` ist das Ergebnis recht vorhersehbar und in der Regel brauchbar. `cursive` und `fantasy` sind dagegen weniger vorhersehbar. Wir empfehlen, sie nur mit Bedacht und nach entsprechenden Tests einzusetzen.

Die fünf Namen sind wie folgt definiert:

<table class="standard-table no-markdown">
  <thead>
    <tr>
      <th scope="col">Bezeichnung</th>
      <th scope="col">Definition</th>
      <th scope="col">Beispiel</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>serif</code></td>
      <td>
        Schriftarten mit Serifen, also kleinen Verzierungen und anderen Details
        an den Enden der Striche mancher Schriften.
      </td>
      <td id="serif-example">
        <pre class="brush: html hidden">My big red elephant</pre>
        <pre class="brush: css hidden">
body {
  font-family: serif;
}</pre
        >
        {{EmbedLiveSample("serif-example", 100, 60)}}
      </td>
    </tr>
    <tr>
      <td><code>sans-serif</code></td>
      <td>Schriftarten ohne Serifen.</td>
      <td id="sans-serif-example">
        <pre class="brush: html hidden">My big red elephant</pre>
        <pre class="brush: css hidden">
body {
  font-family: sans-serif;
}</pre
        >
        {{EmbedLiveSample("sans-serif-example", 100, 60)}}
      </td>
    </tr>
    <tr>
      <td><code>monospace</code></td>
      <td>
        Schriftarten, bei denen jedes Zeichen gleich breit ist. Sie werden
        typischerweise zur Darstellung von Code verwendet.
      </td>
      <td id="monospace-example">
        <pre class="brush: html hidden">My big red elephant</pre>
        <pre class="brush: css hidden">
body {
  font-family: monospace;
}</pre
        >
        {{EmbedLiveSample("monospace-example", 100, 60)}}
      </td>
    </tr>
    <tr>
      <td><code>cursive</code></td>
      <td>
        Schriftarten, die mit fließenden, verbundenen Strichen eine
        Handschrift nachahmen sollen.
      </td>
      <td id="cursive-example">
        <pre class="brush: html hidden">My big red elephant</pre>
        <pre class="brush: css hidden">
body {
  font-family: cursive;
}</pre
        >
        {{EmbedLiveSample("cursive-example", 100, 60)}}
      </td>
    </tr>
    <tr>
      <td><code>fantasy</code></td>
      <td>Dekorative Schriftarten.</td>
      <td id="fantasy-example">
        <pre class="brush: html hidden">My big red elephant</pre>
        <pre class="brush: css hidden">
body {
  font-family: fantasy;
}</pre
        >
        {{EmbedLiveSample("fantasy-example", 100, 60)}}
      </td>
    </tr>
  </tbody>
</table>

#### Font-Stacks

Da Sie nicht garantieren können, dass die gewünschten Schriftarten auf den Geräten verfügbar sind, auf denen Ihre Webseiten angezeigt werden – selbst ein Webfont _könnte_ aus irgendeinem Grund nicht geladen werden –, können Sie einen **Font-Stack** angeben. So hat der Browser mehrere Schriftarten zur Auswahl. Dazu geben Sie für `font-family` mehrere durch Kommas getrennte Schriftartnamen an, zum Beispiel:

```css
p {
  font-family: "Trebuchet MS", "Verdana", sans-serif;
}
```

Der Browser beginnt am Anfang der Liste und prüft, ob die jeweilige Schriftart auf dem Gerät verfügbar ist. Falls ja, wendet er sie auf die ausgewählten Elemente an. Falls nicht, prüft er die nächste Schriftart und so weiter.

Es empfiehlt sich, am Ende des Font-Stacks einen passenden generischen Schriftartnamen anzugeben. Wenn keine der zuvor aufgeführten Schriftarten verfügbar ist, kann der Browser so zumindest eine annähernd passende Schriftart verwenden. Ohne eine solche Alternative würden Absätze die serifenbetonte Standardschriftart des Browsers erhalten – meist Times New Roman. Das ist keine gute Lösung, wenn Sie eine serifenlose Schriftart wünschen!

> [!NOTE]
> Namen von Schriftfamilien mit Leerzeichen wie `Trebuchet MS` können Sie auch ohne Anführungszeichen verwenden. Um Fehler beim Escaping zu vermeiden, empfiehlt es sich jedoch, Namen mit Leerraum, Ziffern oder Satzzeichen außer Bindestrichen in Anführungszeichen zu setzen.

> [!WARNING]
> Jeder Schriftfamilienname, der mit einem generischen Schriftfamiliennamen oder einem CSS-weiten Schlüsselwort verwechselt werden könnte, muss in Anführungszeichen stehen. Schriftfamiliennamen können als {{cssxref("custom-ident")}} oder {{cssxref("string")}} angegeben werden. Stimmen sie jedoch mit einem CSS-weiten Eigenschaftswert wie `initial` oder `inherit` oder mit einem generischen Schriftfamiliennamen wie `sans-serif` oder `fantasy` überein, müssen sie als Zeichenfolge in Anführungszeichen stehen. Andernfalls wird der Name als entsprechendes CSS-Schlüsselwort beziehungsweise als generischer Schriftfamilienname interpretiert. Werden die generischen Schriftfamiliennamen – `serif`, `sans-serif`, `monospace`, `cursive` und `fantasy` – oder die globalen CSS-Schlüsselwörter als Schlüsselwörter verwendet, DÜRFEN sie NICHT in Anführungszeichen stehen: Zeichenfolgen werden nicht als CSS-Schlüsselwörter interpretiert.

#### Ein Beispiel für font-family

Ergänzen wir unser vorheriges Beispiel und geben den Absätzen eine serifenlose Schriftart:

```css live-sample___2fonts live-sample___3font-style live-sample___4shadows live-sample___5text-align live-sample___6line-height live-sample___7letter-word-spacing
p {
  color: red;
  font-family: "Helvetica", "Arial", sans-serif;
}
```

Das ergibt folgendes Ergebnis:

{{ EmbedLiveSample('2fonts', '100%', 220) }}

### Schriftgröße

Im Artikel [CSS-Werte und -Einheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units) des vorherigen Moduls haben wir Längen- und Größeneinheiten behandelt. Die Schriftgröße, die mit {{cssxref("font-size")}} festgelegt wird, kann in den meisten dieser Einheiten angegeben werden – ebenso in weiteren Einheiten wie [Prozentwerten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#percentages). Am häufigsten werden Sie zur Festlegung der Textgröße jedoch diese Einheiten verwenden:

- `px` (Pixel): Gibt die gewünschte Höhe des Textes in Pixeln an. Dies ist eine absolute Einheit: Der endgültig berechnete Wert für die Schriftart auf der Seite ist in nahezu jeder Situation gleich.
- `em`: Eine relative Längeneinheit, die auf einer Schriftgröße beruht. Bei `font-size` entspricht `1em` der berechneten Schriftgröße des Elternelements. Verschachtelte `em`-Werte verstärken sich deshalb gegenseitig. Wenn Sie beispielsweise ein Element in einem anderen verschachteln und für beide `font-size: 1.2em` festlegen, beträgt die Schriftgröße des inneren Elements tatsächlich das 1,44-Fache der Schriftgröße des Elternelements des äußeren Elements. Bei allen anderen Eigenschaften entspricht `1em` der berechneten Schriftgröße des Elements selbst. Dadurch skalieren Längenwerte für Eigenschaften wie `padding`, `margin` und `width` mit dem Text des Elements.
- `rem`: Diese Einheit funktioniert wie `em`, allerdings entspricht `1rem` der Schriftgröße des Wurzelelements des Dokuments (also {{htmlelement("html")}}) und nicht der des Elternelements. Dadurch lassen sich Schriftgrößen wesentlich einfacher berechnen.

Die `font-size` eines Elements wird von dessen Elternelement geerbt. Ausgangspunkt ist das Wurzelelement des gesamten Dokuments – {{htmlelement("html")}} –, dessen Standardwert für `font-size` browserübergreifend `16px` beträgt. Jeder Absatz innerhalb des Wurzelelements (oder jedes andere Element, dem der Browser keine andere Größe zuweist) hat somit eine endgültige Schriftgröße von `16px`. Andere Elemente können abweichende Standardgrößen haben. Für ein {{htmlelement("Heading_Elements", "h1")}}-Element ist beispielsweise standardmäßig eine Größe von `2em` festgelegt; seine endgültige Größe beträgt daher `32px`.

Schwieriger wird es, wenn Sie die Schriftgröße verschachtelter Elemente ändern. Angenommen, Sie haben auf Ihrer Seite ein {{htmlelement("article")}}-Element und setzen dessen `font-size` auf `1.5em` (was einer endgültigen Größe von `24px` entspricht). Die Absätze innerhalb des `<article>`-Elements sollen eine berechnete Schriftgröße von `20px` haben. Welchen `em`-Wert müssten Sie dafür verwenden?

```html
<!-- document base font-size is 16px -->
<article>
  <!-- If my font-size is 1.5em -->
  <p>My paragraph</p>
  <!-- How do I compute to 20px font-size? -->
</article>
```

Sie müssten den `em`-Wert auf 20/24, also `0.83333333em`, setzen. Solche Berechnungen können kompliziert werden. Überlegen Sie daher sorgfältig, wie Sie Ihre Elemente gestalten. Verwenden Sie nach Möglichkeit `rem`, um es einfach zu halten, und vermeiden Sie es, die `font-size` von Container-Elementen festzulegen, wenn es nicht nötig ist.

### Schriftstil, Schriftstärke, Texttransformation und Textdekoration

CSS bietet vier häufig verwendete Eigenschaften, um das Erscheinungsbild und die Hervorhebung von Text zu verändern:

- {{cssxref("font-style")}}: Aktiviert oder deaktiviert kursive Schrift. Die möglichen Werte sind folgende (Sie werden diese Eigenschaft selten benötigen, außer wenn Sie beispielsweise eine bestehende Kursivdarstellung aufheben möchten):
  - `normal`: Stellt den Text in normaler Schrift dar (hebt eine vorhandene Kursivdarstellung auf).
  - `italic`: Verwendet die kursive Variante der Schriftart, sofern verfügbar. Andernfalls wird die Kursivdarstellung durch eine Schrägstellung simuliert.
  - `oblique`: Simuliert eine kursive Schriftart, indem die normale Variante schräg gestellt wird.

- {{cssxref("font-weight")}}: Legt fest, wie fett der Text dargestellt wird. Falls viele Schriftvarianten verfügbar sind (etwa _light_, _normal_, _bold_, _extrabold_ und _black_), stehen zahlreiche Werte zur Verfügung. In der Praxis werden Sie aber meist nur `normal` und `bold` verwenden:
  - `normal`, `bold`: Normale beziehungsweise fette Schriftstärke.
  - `lighter`, `bolder`: Stellt die Schriftstärke des aktuellen Elements eine Stufe leichter beziehungsweise kräftiger dar als die des Elternelements.
  - `100` – `900`: Numerische Werte für die Schriftstärke, mit denen Sie bei Bedarf eine feinere Abstufung als mit den genannten Schlüsselwörtern erreichen.

- {{cssxref("text-transform")}}: Ermöglicht die Umwandlung der Groß- und Kleinschreibung sowie weitere Texttransformationen. Mögliche Werte sind:
  - `none`: Verhindert jede Transformation.
  - `uppercase`: Wandelt den gesamten Text in Großbuchstaben um.
  - `lowercase`: Wandelt den gesamten Text in Kleinbuchstaben um.
  - `capitalize`: Schreibt den ersten Buchstaben jedes Wortes groß.
  - `full-width`: Stellt jedes Schriftzeichen innerhalb eines Quadrats mit fester Breite dar, ähnlich wie bei einer nichtproportionalen Schriftart. So lassen sich beispielsweise lateinische Zeichen an Schriftzeichen asiatischer Sprachen wie Chinesisch, Japanisch oder Koreanisch ausrichten.

- {{cssxref("text-decoration")}}: Legt Textdekorationen fest oder hebt sie auf. Hauptsächlich werden Sie damit beim Gestalten von Links deren standardmäßige Unterstreichung entfernen. Mögliche Werte sind:
  - `none`: Hebt vorhandene Textdekorationen auf.
  - `underline`: Unterstreicht den Text.
  - `overline`: Fügt eine Linie über dem Text hinzu.
  - `line-through`: Streicht den Text durch.

  Beachten Sie, dass {{cssxref("text-decoration")}} mehrere Werte gleichzeitig akzeptiert, wenn Sie mehrere Dekorationen kombinieren möchten, zum Beispiel `text-decoration: underline overline`. Außerdem ist {{cssxref("text-decoration")}} eine Kurzschreibweise für {{cssxref("text-decoration-line")}}, {{cssxref("text-decoration-style")}} und {{cssxref("text-decoration-color")}}. Durch Kombination dieser Eigenschaftswerte können Sie interessante Effekte erzielen, beispielsweise mit `text-decoration: line-through red wavy`.

Fügen wir unserem Beispiel einige dieser Eigenschaften hinzu:

```css live-sample___3font-style live-sample___4shadows live-sample___5text-align live-sample___6line-height live-sample___7letter-word-spacing
html {
  font-size: 10px;
}

h1 {
  font-size: 5rem;
  text-transform: capitalize;
}

h1 + p {
  font-weight: bold;
}

p {
  font-size: 1.5rem;
  color: red;
  font-family: "Helvetica", "Arial", sans-serif;
}
```

Das neue Ergebnis sieht so aus:

{{ EmbedLiveSample('3font-style', '100%', 260) }}

### Textschatten

Mit der Eigenschaft {{cssxref("text-shadow")}} können Sie Ihrem Text Schlagschatten hinzufügen. Sie akzeptiert bis zu vier Werte, wie im folgenden Beispiel gezeigt:

```css
text-shadow: 4px 4px 5px red;
```

Die vier Werte haben folgende Bedeutung:

1. Der horizontale Versatz des Schattens gegenüber dem ursprünglichen Text. Hier sind die meisten CSS-[Längen- und Größeneinheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#lengths) möglich; am häufigsten wird `px` verwendet. Positive Werte verschieben den Schatten nach rechts, negative nach links. Dieser Wert ist erforderlich.
2. Der vertikale Versatz des Schattens gegenüber dem ursprünglichen Text. Er funktioniert ähnlich wie der horizontale Versatz, verschiebt den Schatten aber nach oben oder unten statt nach links oder rechts. Auch dieser Wert ist erforderlich.
3. Der Weichzeichnungsradius: Je höher der Wert, desto weiter verteilt sich der Schatten. Wird kein Wert angegeben, gilt standardmäßig 0; der Schatten wird dann nicht weichgezeichnet. Hier sind die meisten CSS-[Längen- und Größeneinheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#lengths) möglich.
4. Die Grundfarbe des Schattens. Hier kann jeder [CSS-Farbwert](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#color) verwendet werden. Ohne Angabe gilt standardmäßig [`currentColor`](/de/docs/Web/CSS/Reference/Values/color_value#currentcolor_keyword): Die Schattenfarbe wird dann von der Eigenschaft {{cssxref("color")}} des Elements übernommen.

#### Mehrere Schatten

Sie können mehrere Schatten auf denselben Text anwenden, indem Sie mehrere durch Kommas getrennte Schattenwerte angeben, zum Beispiel:

```css live-sample___4shadows live-sample___5text-align live-sample___6line-height live-sample___7letter-word-spacing
h1 {
  text-shadow:
    1px 1px 1px red,
    2px 2px 1px red;
}
```

Wenden wir dies im Beispiel mit Tommy The Cat auf das Element {{htmlelement("Heading_Elements", "&lt;h1>")}} an, erhalten wir folgendes Ergebnis:

{{ EmbedLiveSample('4shadows', '100%', 260) }}

> [!NOTE]
> Weitere interessante Beispiele für die Verwendung von `text-shadow` finden Sie im SitePoint-Artikel [Moonlighting with CSS text-shadow](https://www.sitepoint.com/moonlighting-css-text-shadow/).

## Textlayout

Nachdem wir die grundlegenden Schrifteigenschaften behandelt haben, sehen wir uns Eigenschaften an, mit denen Sie das Textlayout beeinflussen können.

### Textausrichtung

Mit der Eigenschaft {{cssxref("text-align")}} bestimmen Sie, wie Text innerhalb seines umgebenden Inhaltsbereichs ausgerichtet wird. Die möglichen Werte sind unten aufgeführt. Sie funktionieren weitgehend wie in einer herkömmlichen Textverarbeitung:

- `left`: Richtet den Text linksbündig aus.
- `right`: Richtet den Text rechtsbündig aus.
- `center`: Zentriert den Text.
- `justify`: Verteilt den Text im Blocksatz. Dazu werden die Abstände zwischen den Wörtern angepasst, sodass alle Textzeilen gleich breit sind. Verwenden Sie diesen Wert mit Bedacht: Gerade bei Absätzen mit vielen langen Wörtern kann das Ergebnis unschön aussehen. Wenn Sie ihn verwenden, sollten Sie zusätzlich eine Eigenschaft wie {{cssxref("hyphens")}} in Betracht ziehen, um längere Wörter über mehrere Zeilen zu trennen.

Wenn wir im Beispiel `text-align: center;` auf das Element {{htmlelement("Heading_Elements", "&lt;h1>")}} anwenden, erhalten wir Folgendes:

```css hidden live-sample___5text-align live-sample___6line-height live-sample___7letter-word-spacing
h1 {
  text-align: center;
}
```

{{ EmbedLiveSample('5text-align', '100%', 260) }}

### Zeilenhöhe

Die Eigenschaft {{cssxref("line-height")}} legt die Höhe jeder Textzeile fest. Sie akzeptiert nicht nur die meisten [Längen- und Größeneinheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#lengths), sondern auch einen Wert ohne Einheit. Dieser wirkt als Multiplikator und gilt allgemein als die beste Wahl: Die {{cssxref("font-size")}} wird mit diesem Wert multipliziert, um die `line-height` zu bestimmen. Fließtext sieht bei größerem Zeilenabstand meist besser aus und lässt sich leichter lesen. Empfohlen wird eine Zeilenhöhe von etwa 1,5 bis 2 (doppelter Zeilenabstand). Um für unsere Textzeilen das 1,6-Fache der Schrifthöhe festzulegen, verwenden wir:

```css live-sample___6line-height live-sample___7letter-word-spacing
p {
  line-height: 1.6;
}
```

Auf die {{htmlelement("p")}}-Elemente unseres Beispiels angewendet, ergibt das:

{{ EmbedLiveSample('6line-height', '100%', 300) }}

### Zeichen- und Wortabstand

Mit den Eigenschaften {{cssxref("letter-spacing")}} und {{cssxref("word-spacing")}} legen Sie die Abstände zwischen Zeichen beziehungsweise Wörtern fest. Sie werden diese Eigenschaften vermutlich nicht oft benötigen. Für ein bestimmtes Erscheinungsbild oder zur besseren Lesbarkeit einer besonders dicht gesetzten Schrift können sie jedoch nützlich sein. Beide akzeptieren die meisten [Längeneinheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#lengths).

Zur Veranschaulichung können wir mit Folgendem den Zeichen- und Wortabstand der ersten Zeile jedes {{htmlelement("p")}}-Elements in unserem HTML-Beispiel verändern:

```css live-sample___7letter-word-spacing
p::first-line {
  letter-spacing: 4px;
  word-spacing: 4px;
}
```

Unser HTML wird dann so dargestellt:

{{ EmbedLiveSample('7letter-word-spacing', '100%', 330) }}

### Weitere interessante Eigenschaften

Die bisherigen Eigenschaften zeigen Ihnen, wie Sie mit der Textgestaltung auf einer Webseite beginnen können. Es gibt jedoch noch viele weitere Eigenschaften. Hier wollten wir nur die wichtigsten behandeln. Wenn Sie mit ihnen vertraut sind, können Sie auch die folgenden erkunden:

Schriftgestaltung:

- {{cssxref("font-variant")}}: Zwischen Kapitälchen und normalen Schriftvarianten wechseln.
- {{cssxref("font-kerning")}}: Kerning der Schriftart aktivieren oder deaktivieren.
- {{cssxref("font-feature-settings")}}: Verschiedene [OpenType](https://en.wikipedia.org/wiki/OpenType)-Schriftfunktionen aktivieren oder deaktivieren.
- {{cssxref("font-variant-alternates")}}: Die Verwendung alternativer Schriftzeichenformen für eine Schriftart steuern.
- {{cssxref("font-variant-caps")}}: Die Verwendung alternativer Großbuchstabenformen steuern.
- {{cssxref("font-variant-east-asian")}}: Die Verwendung alternativer Schriftzeichenformen für ostasiatische Schriften wie Japanisch und Chinesisch steuern.
- {{cssxref("font-variant-ligatures")}}: Steuern, welche Ligaturen und kontextabhängigen Formen im Text verwendet werden.
- {{cssxref("font-variant-numeric")}}: Die Verwendung alternativer Zeichenformen für Zahlen, Brüche und Ordnungszahlen steuern.
- {{cssxref("font-variant-position")}}: Die Verwendung kleinerer, hoch- oder tiefgestellter Zeichenformen steuern.
- {{cssxref("font-size-adjust")}}: Die optische Größe der Schrift unabhängig von ihrer tatsächlichen Schriftgröße anpassen.
- {{cssxref("font-stretch")}}: Zwischen verfügbaren Varianten einer Schriftart mit unterschiedlicher Breite wechseln.
- {{cssxref("text-underline-position")}}: Die Position von Unterstreichungen festlegen, die mit dem Wert `underline` der Eigenschaft `text-decoration-line` erzeugt werden.
- {{cssxref("text-rendering")}}: Die Textdarstellung nach Möglichkeit optimieren.

Textlayout:

- {{cssxref("text-indent")}}: Festlegen, wie viel horizontaler Platz vor dem Anfang der ersten Zeile des Textinhalts bleibt.
- {{cssxref("text-overflow")}}: Festlegen, wie Nutzern überlaufender, nicht angezeigter Inhalt signalisiert wird.
- {{cssxref("white-space")}}: Festlegen, wie Leerraum und damit verbundene Zeilenumbrüche innerhalb des Elements behandelt werden.
- {{cssxref("word-break")}}: Festlegen, ob Zeilen innerhalb von Wörtern umgebrochen werden dürfen.
- {{cssxref("direction")}}: Die Schreibrichtung des Textes festlegen. Sie hängt von der Sprache ab. In der Regel ist es besser, dies HTML zu überlassen, da die Schreibrichtung mit dem Textinhalt verknüpft ist.
- {{cssxref("hyphens")}}: Die Silbentrennung für unterstützte Sprachen aktivieren oder deaktivieren.
- {{cssxref("line-break")}}: Die Regeln für Zeilenumbrüche in asiatischen Sprachen lockern oder verschärfen.
- {{cssxref("text-align-last")}}: Festlegen, wie die letzte Zeile eines Blocks oder die Zeile unmittelbar vor einem erzwungenen Zeilenumbruch ausgerichtet wird.
- {{cssxref("text-orientation")}}: Die Ausrichtung des Textes innerhalb einer Zeile festlegen.
- {{cssxref("overflow-wrap")}}: Festlegen, ob der Browser Zeilen innerhalb von Wörtern umbrechen darf, um einen Überlauf zu verhindern.
- {{cssxref("writing-mode")}}: Festlegen, ob Textzeilen horizontal oder vertikal angeordnet werden und in welche Richtung die folgenden Zeilen verlaufen.

## Kurzschreibweise für Schrifteigenschaften

Viele Schrifteigenschaften lassen sich auch mit der Kurzschreibweise {{cssxref("font")}} festlegen. Dabei werden die Eigenschaften in folgender Reihenfolge angegeben: {{cssxref("font-style")}}, {{cssxref("font-variant")}}, {{cssxref("font-weight")}}, {{cssxref("font-stretch")}}, {{cssxref("font-size")}}, {{cssxref("line-height")}} und {{cssxref("font-family")}}.

Bei Verwendung der Kurzschreibweise `font` sind nur `font-size` und `font-family` erforderlich.

Zwischen den Werten für {{cssxref("font-size")}} und {{cssxref("line-height")}} muss ein Schrägstrich stehen.

Ein vollständiges Beispiel sieht so aus:

```css
font:
  italic normal bold normal 3em/1.5 "Helvetica",
  "Arial",
  sans-serif;
```

## Mit der Textgestaltung experimentieren

Jetzt sind Sie an der Reihe. Für diese Aufgabe gibt es keine konkreten Übungen. Probieren Sie einfach einige Eigenschaften für Schrift und Textlayout aus und sehen Sie, was Sie damit gestalten können!

1. Klicken Sie im folgenden Codeblock auf **„Play“**, um das Beispiel im MDN Playground zu bearbeiten.
2. Ergänzen Sie die leere Regel `p { }` um Deklarationen, die das Erscheinungsbild des vorgegebenen Textes verändern. Seien Sie dabei so kreativ, wie Sie möchten.

Falls Ihnen ein Fehler unterläuft, können Sie Ihre Änderungen mit der Schaltfläche _Reset_ im MDN Playground zurücksetzen. Informationen zu den verfügbaren Schrift- und Textstilen finden Sie in den vorangegangenen Abschnitten dieses Artikels.

```html live-sample___fonts_text
<p>Some sample text for your delight</p>
```

```css-nolint live-sample___fonts_text
p {

}
```

{{ EmbedLiveSample('fonts_text', "100%", 60) }}

## Zusammenfassung

Wir hoffen, Sie hatten Freude daran, in diesem Artikel mit der Textgestaltung zu experimentieren! Im nächsten Artikel erfahren Sie alles Wichtige über die Gestaltung von HTML-Listen.

## Siehe auch

- [Alles über die CSS-Eigenschaft font-family](https://explainers.dev/font-family/), explainers.dev
- [Web-sichere Schriftarten](https://scrimba.com/frontend-path-c0j/~02b?via=mdn), Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup>

{{NextMenu("Learn_web_development/Core/Text_styling/Styling_lists", "Learn_web_development/Core/Text_styling")}}
