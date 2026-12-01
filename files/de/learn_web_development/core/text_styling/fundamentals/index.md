---
title: Grundlagen der Text- und Schriftgestaltung
short-title: Grundlagen von Text und Schrift
slug: Learn_web_development/Core/Text_styling/Fundamentals
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

{{NextMenu("Learn_web_development/Core/Text_styling/Styling_lists", "Learn_web_development/Core/Text_styling")}}

In diesem Artikel beginnen Sie, sich mit der Textgestaltung mithilfe von {{Glossary("CSS", "CSS")}} vertraut zu machen. Wir behandeln die Grundlagen der Text- und Schriftgestaltung im Detail: Schriftstärke, Schriftfamilie und Schriftstil, die Kurzschreibweise für Schrift-Eigenschaften, Textausrichtung und weitere Effekte sowie Zeilen- und Buchstabenabstände.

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
          <li>Die Konzepte von Schriftfamilien, Font-Stacks und websicheren Schriften verstehen.</li>
          <li>Schriftfarbe, -stärke, -größe und -stil festlegen.</li>
          <li>Textausrichtung, Texttransformation und Textdekoration festlegen.</li>
          <li>Zeilenhöhe festlegen.</li>
          <li>Wissen, dass es weitere Eigenschaften zur Schrift- und Textgestaltung gibt, und diese selbstständig erkunden.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Was gehört zur Textgestaltung mit CSS?

Text innerhalb eines Elements wird in dessen [Inhaltsbereich](/de/docs/Learn_web_development/Core/Styling_basics/Box_model#parts_of_a_box) angeordnet. Er beginnt oben links im Inhaltsbereich (bei Inhalten in Sprachen mit Schreibrichtung von rechts nach links oben rechts) und läuft bis zum Zeilenende. Dort wird er in der nächsten Zeile fortgesetzt. Dieses Muster wiederholt sich, bis der gesamte Inhalt im Element angeordnet ist. Textinhalt verhält sich dabei im Wesentlichen wie eine Reihe von Inline-Elementen, die nebeneinander in Zeilen angeordnet werden. Ein Zeilenumbruch entsteht erst am Zeilenende oder wenn Sie ihn mit dem Element {{htmlelement("br")}} ausdrücklich einfügen.

> [!NOTE]
> Falls Sie der vorangegangene Absatz verwirrt, ist das kein Problem. Lesen Sie noch einmal unseren Artikel zum [Box-Modell](/de/docs/Learn_web_development/Core/Styling_basics/Box_model), bevor Sie fortfahren.

Die CSS-Eigenschaften zur Textgestaltung lassen sich im Allgemeinen in zwei Kategorien einteilen, die wir in diesem Artikel getrennt betrachten:

- **Schriftgestaltung**: Eigenschaften, die die Schrift eines Textes beeinflussen, etwa die verwendete Schrift, ihre Größe und ob sie fett oder kursiv dargestellt wird.
- **Textlayout**: Eigenschaften, die Abstände und andere Aspekte der Textanordnung beeinflussen. Damit können Sie beispielsweise den Abstand zwischen Zeilen und Buchstaben sowie die Ausrichtung des Textes im Inhaltsbereich steuern.

> [!NOTE]
> Beachten Sie, dass der Text innerhalb eines Elements als Ganzes von diesen Eigenschaften beeinflusst wird. Sie können einzelne Textabschnitte nur auswählen und gestalten, wenn Sie sie in ein geeignetes Element einschließen (etwa {{htmlelement("span")}} oder {{htmlelement("strong")}}) oder ein textspezifisches Pseudoelement verwenden: {{cssxref("::first-letter")}} wählt den ersten Buchstaben des Textes eines Elements aus, {{cssxref("::first-line")}} dessen erste Zeile und {{cssxref("::selection")}} den aktuell markierten Text.

## Schriften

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

Die Eigenschaft {{cssxref("color")}} legt die Farbe des Vordergrundinhalts der ausgewählten Elemente fest. Das ist normalerweise der Text, kann aber auch andere Bestandteile umfassen, etwa eine mit {{cssxref("text-decoration")}} hinzugefügte Unter- oder Überstreichung.

`color` akzeptiert jeden [CSS-Farbwert](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#color), zum Beispiel:

```css live-sample___1color live-sample___2fonts live-sample___3font-style live-sample___4shadows live-sample___5text-align live-sample___6line-height live-sample___7letter-word-spacing
p {
  color: red;
}
```

Dadurch werden die Absätze rot statt in der standardmäßig vom Browser verwendeten Farbe Schwarz dargestellt:

{{ EmbedLiveSample('1color', '100%', 230) }}

### Schriftfamilien

Um eine andere Schrift für Ihren Text festzulegen, verwenden Sie die Eigenschaft {{cssxref("font-family")}}. Damit können Sie eine Schrift oder eine Liste von Schriften angeben, die der Browser auf die ausgewählten Elemente anwenden soll. Der Browser verwendet eine Schrift nur, wenn sie auf dem Gerät verfügbar ist, auf dem die Website aufgerufen wird. Andernfalls verwendet er eine [Standardschrift](#standardschriften). Ein einfaches Beispiel sieht so aus:

```css
p {
  font-family: "Arial";
}
```

Damit würden alle Absätze einer Seite in Arial dargestellt, einer Schrift, die auf jedem Computer zu finden ist.

> [!NOTE]
> Die interaktive Lerneinheit [Websichere Schriften](https://scrimba.com/learn-html-and-css-c0p/~01r?via=mdn) von Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> erklärt, warum Schriften wichtig sind, was websichere Schriften sind und wie Sie Schriften in CSS angeben. Mit einer Übung können Sie Ihr Wissen testen.

#### Websichere Schriften

Was die Verfügbarkeit von Schriften betrifft, gibt es nur eine begrenzte Anzahl, die im Allgemeinen auf allen Systemen verfügbar ist und daher weitgehend bedenkenlos verwendet werden kann. Diese werden als **websichere Schriften** bezeichnet.

Als Webentwickler möchten wir meist genauer bestimmen, welche Schriften unsere Textinhalte darstellen. Das Problem besteht darin, zu wissen, welche Schrift auf dem Computer verfügbar ist, auf dem jemand unsere Webseiten betrachtet. Das lässt sich nicht in jedem Fall feststellen. Websichere Schriften sind jedoch auf fast allen Installationen der meistgenutzten Betriebssysteme verfügbar: Windows, macOS, den gängigsten Linux-Distributionen, Android und iOS.

Welche Schriften tatsächlich websicher sind, ändert sich mit der Weiterentwicklung der Betriebssysteme. Zumindest vorerst können die folgenden Schriften aber als websicher gelten. Viele von ihnen wurden durch die Microsoft-Initiative _[Core fonts for the Web](https://en.wikipedia.org/wiki/Core_fonts_for_the_Web)_ in den späten 1990er- und frühen 2000er-Jahren populär:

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
        Es gilt oft als bewährte Vorgehensweise, zusätzlich <em>Helvetica</em>
        als bevorzugte Alternative zu <em>Arial</em> anzugeben. Obwohl sich die
        Schriftbilder fast gleichen, wird <em>Helvetica</em> häufig als
        ansprechender empfunden. <em>Arial</em> ist allerdings weiter verbreitet.
      </td>
    </tr>
    <tr>
      <td>Courier New</td>
      <td>monospace</td>
      <td>
        Auf manchen Betriebssystemen gibt es eine alternative, möglicherweise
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
        Auf manchen Betriebssystemen gibt es eine alternative, möglicherweise
        ältere Version von <em>Times New Roman</em> namens <em>Times</em>. Es
        gilt als bewährte Vorgehensweise, beide anzugeben und
        <em>Times New Roman</em> zu bevorzugen.
      </td>
    </tr>
    <tr>
      <td>Trebuchet MS</td>
      <td>sans-serif</td>
      <td>
        Verwenden Sie diese Schrift mit Bedacht: Auf mobilen Betriebssystemen
        ist sie nicht weit verbreitet.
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
> Die Website [cssfontstack.com](https://www.cssfontstack.com/) führt eine Liste websicherer Schriften, die unter Windows und macOS verfügbar sind. Zusammen mit anderen Quellen kann sie Ihnen bei der Entscheidung helfen, welche Schriften Sie für Ihre Zwecke als sicher ansehen.

> [!NOTE]
> Sie können auch eine eigene Schrift zusammen mit einer Webseite herunterladen lassen und die Schriftauswahl so nach Ihren Vorstellungen gestalten. Solche Schriften heißen **Webfonts**. Das ist etwas komplexer; wir behandeln es später im Modul in einem [separaten Artikel](/de/docs/Learn_web_development/Core/Text_styling/Web_fonts).

#### Standardschriften

CSS definiert fünf generische Namen für Schriftfamilien: `serif`, `sans-serif`, `monospace`, `cursive` und `fantasy`. Sie sind sehr allgemein gehalten. Welche konkrete Schrift dafür verwendet wird, kann je nach Browser und Betriebssystem variieren. Sie dienen als _Notlösung_, bei der der Browser versucht, eine passende Schrift bereitzustellen. `serif`, `sans-serif` und `monospace` sind recht vorhersehbar und sollten ein brauchbares Ergebnis liefern. `cursive` und `fantasy` sind dagegen weniger vorhersehbar. Wir empfehlen, sie nur mit Bedacht und nach ausgiebigem Testen zu verwenden.

Die fünf Namen sind wie folgt definiert:

<table class="standard-table no-markdown">
  <thead>
    <tr>
      <th scope="col">Begriff</th>
      <th scope="col">Definition</th>
      <th scope="col">Beispiel</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>serif</code></td>
      <td>
        Schriften mit Serifen, also den kleinen Verzierungen an den Enden
        mancher Buchstabenstriche.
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
      <td>Schriften ohne Serifen.</td>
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
        Schriften, bei denen jedes Zeichen gleich breit ist. Sie werden
        typischerweise für Quellcode verwendet.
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
        Schriften, die mit fließenden, verbundenen Strichen Handschrift
        nachahmen sollen.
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
      <td>Schriften, die dekorativ wirken sollen.</td>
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

Da Sie nicht garantieren können, dass die gewünschten Schriften auf den Geräten Ihrer Besucher verfügbar sind – selbst ein Webfont _kann_ aus irgendeinem Grund nicht geladen werden –, können Sie einen **Font-Stack** angeben. So hat der Browser mehrere Schriften zur Auswahl. Dazu geben Sie für `font-family` mehrere durch Kommas getrennte Schriftnamen an, zum Beispiel:

```css
p {
  font-family: "Trebuchet MS", "Verdana", sans-serif;
}
```

Der Browser beginnt am Anfang der Liste und prüft, ob die jeweilige Schrift auf dem Gerät verfügbar ist. Falls ja, verwendet er sie für die ausgewählten Elemente. Falls nicht, prüft er die nächste Schrift und so weiter.

Am Ende des Font-Stacks sollten Sie einen passenden generischen Schriftnamen angeben. Ist keine der aufgeführten Schriften verfügbar, kann der Browser so zumindest eine annähernd passende Schrift verwenden. Ohne weitere verfügbare Option würden Absätze beispielsweise die standardmäßige Serifenschrift des Browsers erhalten – in der Regel Times New Roman. Das wäre für einen Text, der serifenlos sein soll, ungeeignet!

> [!NOTE]
> Namen von Schriftfamilien mit Leerzeichen, etwa `Trebuchet MS`, können Sie auch ohne Anführungszeichen verwenden. Um Fehler beim Escaping zu vermeiden, empfiehlt es sich jedoch, Namen mit Leerzeichen, Ziffern oder Satzzeichen außer Bindestrichen in Anführungszeichen zu setzen.

> [!WARNING]
> Jeder Name einer Schriftfamilie, der mit einem generischen Schriftnamen oder einem CSS-weiten Schlüsselwort verwechselt werden könnte, muss in Anführungszeichen stehen. Schriftfamiliennamen können als {{cssxref("custom-ident")}} oder {{cssxref("string")}} angegeben werden. Namen, die einem CSS-weiten Eigenschaftswert wie `initial` oder `inherit` oder einem generischen Schriftnamen wie `sans-serif` oder `fantasy` entsprechen, müssen jedoch als Zeichenfolge in Anführungszeichen angegeben werden. Andernfalls werden sie als entsprechendes CSS-Schlüsselwort beziehungsweise als generischer Schriftname interpretiert. Wenn die generischen Schriftnamen – `serif`, `sans-serif`, `monospace`, `cursive` und `fantasy` – und die globalen CSS-Schlüsselwörter als Schlüsselwörter verwendet werden, dürfen sie NICHT in Anführungszeichen stehen: Zeichenfolgen werden nicht als CSS-Schlüsselwörter interpretiert.

#### Ein Beispiel für `font-family`

Ergänzen wir unser vorheriges Beispiel und geben den Absätzen eine serifenlose Schrift:

```css live-sample___2fonts live-sample___3font-style live-sample___4shadows live-sample___5text-align live-sample___6line-height live-sample___7letter-word-spacing
p {
  color: red;
  font-family: "Helvetica", "Arial", sans-serif;
}
```

Das Ergebnis sieht so aus:

{{ EmbedLiveSample('2fonts', '100%', 220) }}

### Schriftgröße

Im Artikel [CSS-Werte und -Einheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units) des vorherigen Moduls haben wir Längen- und Größeneinheiten behandelt. Die mit {{cssxref("font-size")}} festgelegte Schriftgröße kann Werte in den meisten dieser Einheiten annehmen, ebenso wie beispielsweise [Prozentwerte](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#percentages). Für Textgrößen werden Sie am häufigsten diese Einheiten verwenden:

- `px` (Pixel): Gibt die gewünschte Höhe des Textes in Pixeln an. Dies ist eine absolute Einheit: Der endgültige berechnete Wert für die Schrift auf der Seite ist in nahezu jeder Situation gleich.
- `em`: 1 `em` entspricht der Schriftgröße, die für das Elternelement des gerade gestalteten Elements festgelegt ist (genauer gesagt der Breite eines großen M im Elternelement). Bei vielen ineinander verschachtelten Elementen mit unterschiedlichen Schriftgrößen kann die Berechnung schwierig werden, ist aber möglich, wie Sie weiter unten sehen werden. Warum sich die Mühe machen? Sobald Sie sich daran gewöhnt haben, ist die Verwendung recht natürlich. Außerdem können Sie mit `em` nicht nur Text, sondern alles bemessen. Eine ganze Website kann auf `em` basieren, was ihre Pflege erleichtert.
- `rem`: Diese Einheit funktioniert ähnlich wie `em`, allerdings entspricht 1 `rem` der Schriftgröße des Wurzelelements des Dokuments (also {{htmlelement("html")}}) und nicht der des Elternelements. Dadurch lassen sich Schriftgrößen wesentlich einfacher berechnen.

Ein Element erbt seinen `font-size`-Wert vom Elternelement. Ausgangspunkt ist das Wurzelelement des gesamten Dokuments – {{htmlelement("html")}} –, dessen standardmäßiger `font-size`-Wert browserübergreifend `16px` beträgt. Jeder Absatz innerhalb des Wurzelelements (und jedes andere Element, für das der Browser keine andere Größe festlegt) hat somit eine endgültige Schriftgröße von `16px`. Andere Elemente können andere Standardgrößen haben. Für ein {{htmlelement("Heading_Elements", "h1")}}-Element ist beispielsweise standardmäßig `2em` festgelegt, was einer endgültigen Größe von `32px` entspricht.

Schwieriger wird es, wenn Sie die Schriftgröße verschachtelter Elemente ändern. Angenommen, Ihre Seite enthält ein {{htmlelement("article")}}-Element, dessen `font-size` Sie auf `1.5em` setzen. Das ergibt eine endgültige Größe von `24px`. Die Absätze innerhalb des `<article>`-Elements sollen dagegen eine berechnete Schriftgröße von 20 `px` haben. Welchen `em`-Wert würden Sie dafür verwenden?

```html
<!-- document base font-size is 16px -->
<article>
  <!-- If my font-size is 1.5em -->
  <p>My paragraph</p>
  <!-- How do I compute to 20px font-size? -->
</article>
```

Sie müssten den `em`-Wert auf 20/24, also 0,83333333 `em`, setzen. Solche Berechnungen können kompliziert werden. Überlegen Sie daher sorgfältig, wie Sie Ihre Elemente gestalten. Verwenden Sie nach Möglichkeit `rem`, um es einfach zu halten, und vermeiden Sie es, die `font-size` von Containerelementen festzulegen.

### Schriftstil, Schriftstärke, Texttransformation und Textdekoration

CSS bietet vier häufig verwendete Eigenschaften, mit denen Sie die visuelle Wirkung und Hervorhebung von Text verändern können:

- {{cssxref("font-style")}}: Schaltet kursive Schrift ein oder aus. Folgende Werte sind möglich (meist benötigen Sie diese Eigenschaft nur, wenn Sie eine vorhandene Kursivstellung entfernen möchten):
  - `normal`: Stellt den Text in der normalen Schrift dar und hebt eine vorhandene Kursivstellung auf.
  - `italic`: Verwendet die kursive Variante der Schrift, falls vorhanden. Andernfalls wird die Kursivstellung durch eine Schrägstellung simuliert.
  - `oblique`: Verwendet eine simulierte kursive Schrift, die durch Schrägstellen der normalen Variante entsteht.

- {{cssxref("font-weight")}}: Legt fest, wie fett der Text dargestellt wird. Dafür gibt es viele Werte, falls zahlreiche Schriftvarianten verfügbar sind (etwa _-light_, _-normal_, _-bold_, _-extrabold_ und _-black_). In der Praxis werden Sie aber meist nur `normal` und `bold` verwenden:
  - `normal`, `bold`: Normale beziehungsweise fette Schriftstärke.
  - `lighter`, `bolder`: Legt die Schriftstärke des aktuellen Elements eine Stufe leichter beziehungsweise stärker als die des Elternelements fest.
  - `100` – `900`: Numerische Werte für die Schriftstärke, die bei Bedarf eine feinere Steuerung als die genannten Schlüsselwörter ermöglichen.

- {{cssxref("text-transform")}}: Ermöglicht die Umwandlung der Groß- und Kleinschreibung des Textes. Mögliche Werte sind:
  - `none`: Verhindert jede Umwandlung.
  - `uppercase`: Wandelt den gesamten Text in Großbuchstaben um.
  - `lowercase`: Wandelt den gesamten Text in Kleinbuchstaben um.
  - `capitalize`: Schreibt den ersten Buchstaben jedes Wortes groß.
  - `full-width`: Stellt alle Glyphen in einem Quadrat mit fester Breite dar, ähnlich wie bei einer dicktengleichen Schrift. So lassen sich beispielsweise lateinische Zeichen an Zeichen asiatischer Schriften wie Chinesisch, Japanisch oder Koreanisch ausrichten.

- {{cssxref("text-decoration")}}: Fügt Textdekorationen hinzu oder entfernt sie. Sie werden diese Eigenschaft vor allem verwenden, um bei der Gestaltung von Links die standardmäßige Unterstreichung zu entfernen. Verfügbare Werte sind:
  - `none`: Entfernt vorhandene Textdekorationen.
  - `underline`: Unterstreicht den Text.
  - `overline`: Versieht den Text mit einer Überstreichung.
  - `line-through`: Streicht den Text durch.

  Beachten Sie, dass {{cssxref("text-decoration")}} mehrere Werte gleichzeitig annehmen kann, wenn Sie mehrere Dekorationen hinzufügen möchten, beispielsweise `text-decoration: underline overline`. Außerdem ist {{cssxref("text-decoration")}} eine Kurzschreibweise für {{cssxref("text-decoration-line")}}, {{cssxref("text-decoration-style")}} und {{cssxref("text-decoration-color")}}. Durch Kombination dieser Eigenschaftswerte lassen sich interessante Effekte erzielen, beispielsweise `text-decoration: line-through red wavy`.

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

Mit der Eigenschaft {{cssxref("text-shadow")}} können Sie Text einen Schlagschatten geben. Sie akzeptiert bis zu vier Werte, wie das folgende Beispiel zeigt:

```css
text-shadow: 4px 4px 5px red;
```

Die vier Werte haben folgende Bedeutung:

1. Der horizontale Versatz des Schattens gegenüber dem ursprünglichen Text. Hierfür eignen sich die meisten CSS-[Längen- und Größeneinheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#lengths); am häufigsten wird `px` verwendet. Positive Werte verschieben den Schatten nach rechts, negative nach links. Dieser Wert ist erforderlich.
2. Der vertikale Versatz des Schattens gegenüber dem ursprünglichen Text. Er funktioniert ähnlich wie der horizontale Versatz, verschiebt den Schatten aber nach oben oder unten statt nach links oder rechts. Dieser Wert ist erforderlich.
3. Der Weichzeichnungsradius: Je höher der Wert, desto weiter verteilt sich der Schatten. Ohne Angabe ist der Standardwert 0; dann wird der Schatten nicht weichgezeichnet. Hierfür eignen sich die meisten CSS-[Längen- und Größeneinheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#lengths).
4. Die Grundfarbe des Schattens. Hierfür kann jeder [CSS-Farbwert](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#color) verwendet werden. Ohne Angabe ist der Standardwert [`currentColor`](/de/docs/Web/CSS/Reference/Values/color_value#currentcolor_keyword): Die Schattenfarbe wird dann von der Eigenschaft {{cssxref("color")}} des Elements übernommen.

#### Mehrere Schatten

Sie können demselben Text mehrere Schatten zuweisen, indem Sie mehrere durch Kommas getrennte Schattenwerte angeben, zum Beispiel:

```css live-sample___4shadows live-sample___5text-align live-sample___6line-height live-sample___7letter-word-spacing
h1 {
  text-shadow:
    1px 1px 1px red,
    2px 2px 1px red;
}
```

Wenn wir dies auf das Element {{htmlelement("Heading_Elements", "&lt;h1>")}} in unserem Beispiel mit Tommy der Katze anwenden, erhalten wir folgendes Ergebnis:

{{ EmbedLiveSample('4shadows', '100%', 260) }}

> [!NOTE]
> Weitere interessante Beispiele für die Verwendung von `text-shadow` finden Sie im SitePoint-Artikel [Moonlighting with CSS text-shadow](https://www.sitepoint.com/moonlighting-css-text-shadow/).

## Textlayout

Nachdem wir die grundlegenden Schrifteigenschaften behandelt haben, sehen wir uns Eigenschaften an, mit denen Sie die Anordnung von Text beeinflussen können.

### Textausrichtung

Mit der Eigenschaft {{cssxref("text-align")}} steuern Sie, wie Text innerhalb seines Inhaltsbereichs ausgerichtet wird. Die verfügbaren Werte sind nachstehend aufgeführt. Sie funktionieren weitgehend wie in einer gewöhnlichen Textverarbeitung:

- `left`: Richtet den Text linksbündig aus.
- `right`: Richtet den Text rechtsbündig aus.
- `center`: Zentriert den Text.
- `justify`: Verteilt den Text, indem die Abstände zwischen den Wörtern angepasst werden, sodass alle Textzeilen gleich breit sind. Verwenden Sie diesen Wert mit Bedacht: Besonders bei Absätzen mit vielen langen Wörtern kann das Ergebnis unschön aussehen. Wenn Sie ihn verwenden, sollten Sie ergänzend beispielsweise {{cssxref("hyphens")}} einsetzen, um längere Wörter am Zeilenende zu trennen.

Wenn wir in unserem Beispiel `text-align: center;` auf {{htmlelement("Heading_Elements", "&lt;h1>")}} anwenden, erhalten wir folgendes Ergebnis:

```css hidden live-sample___5text-align live-sample___6line-height live-sample___7letter-word-spacing
h1 {
  text-align: center;
}
```

{{ EmbedLiveSample('5text-align', '100%', 260) }}

### Zeilenhöhe

Die Eigenschaft {{cssxref("line-height")}} legt die Höhe jeder Textzeile fest. Sie akzeptiert die meisten [Längen- und Größeneinheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#lengths), aber auch einen Wert ohne Einheit. Dieser wirkt als Multiplikator und gilt allgemein als beste Wahl. Bei einem Wert ohne Einheit wird {{cssxref("font-size")}} mit diesem Wert multipliziert; daraus ergibt sich die `line-height`. Fließtext wirkt im Allgemeinen ansprechender und ist leichter lesbar, wenn zwischen den Zeilen etwas Platz ist. Empfohlen wird eine Zeilenhöhe von etwa 1,5 bis 2 (doppelter Zeilenabstand). Um die Höhe unserer Textzeilen auf das 1,6-Fache der Schriftgröße festzulegen, verwenden wir:

```css live-sample___6line-height live-sample___7letter-word-spacing
p {
  line-height: 1.6;
}
```

Auf die {{htmlelement("p")}}-Elemente unseres Beispiels angewendet, ergibt das folgendes Ergebnis:

{{ EmbedLiveSample('6line-height', '100%', 300) }}

### Buchstaben- und Wortabstand

Mit den Eigenschaften {{cssxref("letter-spacing")}} und {{cssxref("word-spacing")}} legen Sie den Abstand zwischen den Buchstaben beziehungsweise Wörtern Ihres Textes fest. Sie werden diese Eigenschaften nicht oft benötigen, können damit aber ein bestimmtes Erscheinungsbild erzielen oder die Lesbarkeit einer besonders gedrängten Schrift verbessern. Beide akzeptieren die meisten [Längeneinheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#lengths).

Zur Veranschaulichung könnten wir für die erste Zeile jedes {{htmlelement("p")}}-Elements in unserem HTML-Beispiel Wort- und Buchstabenabstände festlegen:

```css live-sample___7letter-word-spacing
p::first-line {
  letter-spacing: 4px;
  word-spacing: 4px;
}
```

Dadurch wird unser HTML wie folgt dargestellt:

{{ EmbedLiveSample('7letter-word-spacing', '100%', 330) }}

### Weitere interessante Eigenschaften

Die bisherigen Eigenschaften zeigen Ihnen, wie Sie mit der Textgestaltung auf einer Webseite beginnen können. Es gibt jedoch noch viele weitere Eigenschaften. Hier wollten wir nur die wichtigsten behandeln. Sobald Sie mit den genannten Eigenschaften vertraut sind, sollten Sie auch die folgenden erkunden:

Schriftgestaltung:

- {{cssxref("font-variant")}}: Zwischen Kapitälchen und normalen Schriftvarianten wechseln.
- {{cssxref("font-kerning")}}: Unterschneidung für Schriften ein- oder ausschalten.
- {{cssxref("font-feature-settings")}}: Verschiedene [OpenType](https://en.wikipedia.org/wiki/OpenType)-Schriftfunktionen ein- oder ausschalten.
- {{cssxref("font-variant-alternates")}}: Die Verwendung alternativer Glyphen für eine bestimmte Schrift steuern.
- {{cssxref("font-variant-caps")}}: Die Verwendung alternativer Großbuchstaben-Glyphen steuern.
- {{cssxref("font-variant-east-asian")}}: Die Verwendung alternativer Glyphen für ostasiatische Schriften wie Japanisch und Chinesisch steuern.
- {{cssxref("font-variant-ligatures")}}: Steuern, welche Ligaturen und kontextabhängigen Formen im Text verwendet werden.
- {{cssxref("font-variant-numeric")}}: Die Verwendung alternativer Glyphen für Zahlen, Brüche und Ordinalzeichen steuern.
- {{cssxref("font-variant-position")}}: Die Verwendung kleinerer alternativer Glyphen als Hoch- oder Tiefstellung steuern.
- {{cssxref("font-size-adjust")}}: Die visuelle Größe der Schrift unabhängig von ihrer tatsächlichen Schriftgröße anpassen.
- {{cssxref("font-stretch")}}: Zwischen verfügbaren gestreckten oder gestauchten Varianten einer Schrift wechseln.
- {{cssxref("text-underline-position")}}: Die Position von Unterstreichungen festlegen, die über den Wert `underline` der Eigenschaft `text-decoration-line` erzeugt werden.
- {{cssxref("text-rendering")}}: Optimierungen bei der Textdarstellung anfordern.

Textlayout:

- {{cssxref("text-indent")}}: Festlegen, wie viel horizontaler Platz vor dem Beginn der ersten Zeile des Textinhalts frei bleibt.
- {{cssxref("text-overflow")}}: Festlegen, wie Nutzern signalisiert wird, dass überlaufender Inhalt nicht angezeigt wird.
- {{cssxref("white-space")}}: Festlegen, wie Leerraum und damit zusammenhängende Zeilenumbrüche innerhalb des Elements behandelt werden.
- {{cssxref("word-break")}}: Festlegen, ob Zeilen innerhalb von Wörtern umgebrochen werden dürfen.
- {{cssxref("direction")}}: Die Textrichtung festlegen. Diese hängt von der Sprache ab; da sie mit dem Textinhalt zusammenhängt, ist es meist besser, sie über HTML festzulegen.
- {{cssxref("hyphens")}}: Die Silbentrennung für unterstützte Sprachen ein- oder ausschalten.
- {{cssxref("line-break")}}: Die Regeln für Zeilenumbrüche in asiatischen Sprachen lockern oder verschärfen.
- {{cssxref("text-align-last")}}: Festlegen, wie die letzte Zeile eines Blocks oder eine Zeile unmittelbar vor einem erzwungenen Zeilenumbruch ausgerichtet wird.
- {{cssxref("text-orientation")}}: Die Ausrichtung des Textes innerhalb einer Zeile festlegen.
- {{cssxref("overflow-wrap")}}: Festlegen, ob der Browser Zeilen innerhalb von Wörtern umbrechen darf, um ein Überlaufen zu verhindern.
- {{cssxref("writing-mode")}}: Festlegen, ob Textzeilen horizontal oder vertikal angeordnet werden und in welche Richtung die folgenden Zeilen verlaufen.

## Kurzschreibweise für Schrifteigenschaften

Viele Schrifteigenschaften lassen sich auch über die Kurzschreibweise {{cssxref("font")}} festlegen. Dabei werden sie in folgender Reihenfolge angegeben: {{cssxref("font-style")}}, {{cssxref("font-variant")}}, {{cssxref("font-weight")}}, {{cssxref("font-stretch")}}, {{cssxref("font-size")}}, {{cssxref("line-height")}} und {{cssxref("font-family")}}.

Bei Verwendung der Kurzschreibweise `font` sind von diesen Eigenschaften nur `font-size` und `font-family` erforderlich.

Zwischen den Werten für {{cssxref("font-size")}} und {{cssxref("line-height")}} muss ein Schrägstrich stehen.

Ein vollständiges Beispiel sieht so aus:

```css
font:
  italic normal bold normal 3em/1.5 "Helvetica",
  "Arial",
  sans-serif;
```

## Mit Textgestaltung experimentieren

Jetzt sind Sie an der Reihe. Für diese Aufgabe gibt es keine konkreten Übungen. Probieren Sie einfach einige Eigenschaften zur Schriftgestaltung und zum Textlayout aus. Sehen Sie selbst, was Sie damit gestalten können!

1. Klicken Sie im folgenden Codeblock auf **„Play“**, um das Beispiel im MDN Playground zu bearbeiten.
2. Ergänzen Sie in der leeren Regel `p { }` einige Deklarationen, um die Gestaltung des vorgegebenen Textes zu ändern. Lassen Sie Ihrer Kreativität freien Lauf.

Wenn Ihnen ein Fehler unterläuft, können Sie Ihre Änderungen mit der Schaltfläche _Reset_ im MDN Playground zurücksetzen. In den vorangegangenen Abschnitten erfahren Sie mehr über die Schrift- und Texteigenschaften, die Sie festlegen können.

```html live-sample___fonts_text
<p>Some sample text for your delight</p>
```

```css-nolint live-sample___fonts_text
p {

}
```

{{ EmbedLiveSample('fonts_text', "100%", 60) }}

## Zusammenfassung

Wir hoffen, dass Ihnen das Experimentieren mit Text in diesem Artikel Spaß gemacht hat! Im nächsten Artikel erfahren Sie alles, was Sie über die Gestaltung von HTML-Listen wissen müssen.

## Siehe auch

- [Alles über die CSS-Eigenschaft font-family](https://explainers.dev/font-family/), explainers.dev
- [Websichere Schriften](https://scrimba.com/frontend-path-c0j/~02b?via=mdn), Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup>

{{NextMenu("Learn_web_development/Core/Text_styling/Styling_lists", "Learn_web_development/Core/Text_styling")}}
