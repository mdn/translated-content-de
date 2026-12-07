---
title: Grundlagen der Text- und Schriftgestaltung
short-title: Grundlagen zu Text und Schrift
slug: Learn_web_development/Core/Text_styling/Fundamentals
l10n:
  sourceCommit: b485ca57cda5f1f9cf52c28fafc9ee5c075c27d2
---

{{NextMenu("Learn_web_development/Core/Text_styling/Styling_lists", "Learn_web_development/Core/Text_styling")}}

In diesem Artikel beginnen Sie, die Gestaltung von Text mit {{Glossary("CSS", "CSS")}} zu erlernen. Wir behandeln die Grundlagen der Text- und Schriftgestaltung im Detail: Schriftstärke, Schriftfamilie und Schriftstil, die Kurzschreibweise für Schrifteigenschaften, Textausrichtung und weitere Effekte sowie Zeilen- und Buchstabenabstände.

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
          <li>Die Konzepte von Schriftfamilien, Font-Stacks und websicheren Schriftarten verstehen.</li>
          <li>Schriftfarbe, -stärke, -größe und -stil festlegen.</li>
          <li>Textausrichtung, -transformation und -dekoration festlegen.</li>
          <li>Zeilenhöhe festlegen.</li>
          <li>Wissen, dass es weitere Eigenschaften zur Gestaltung von Schrift und Text gibt, und diese selbst erkunden.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Was gehört zur Textgestaltung mit CSS?

Text innerhalb eines Elements wird in dessen [Inhaltsbereich](/de/docs/Learn_web_development/Core/Styling_basics/Box_model#parts_of_a_box) angeordnet. Er beginnt oben links im Inhaltsbereich (bei Text in RTL-Sprachen oben rechts) und fließt bis zum Ende der Zeile. Dort wird er in der nächsten Zeile fortgesetzt. Dieses Muster wiederholt sich, bis der gesamte Inhalt im Bereich untergebracht ist. Textinhalt verhält sich dabei wie eine Folge von Inline-Elementen, die nebeneinander in Zeilen angeordnet werden. Zeilenumbrüche entstehen erst am Zeilenende oder wenn Sie mit dem Element {{htmlelement("br")}} manuell einen Umbruch erzwingen.

> [!NOTE]
> Falls Sie der vorangegangene Absatz verwirrt hat, ist das kein Problem: Lesen Sie noch einmal unseren Artikel zum [Box-Modell](/de/docs/Learn_web_development/Core/Styling_basics/Box_model), bevor Sie fortfahren.

Die CSS-Eigenschaften zur Textgestaltung lassen sich im Allgemeinen in zwei Kategorien einteilen, die wir in diesem Artikel getrennt betrachten:

- **Schrifteigenschaften**: Eigenschaften, die die Schrift eines Textes beeinflussen, beispielsweise welche Schriftart verwendet wird, wie groß sie ist und ob sie fett oder kursiv dargestellt wird.
- **Eigenschaften für das Textlayout**: Eigenschaften, die Abstände und andere Layoutmerkmale des Textes beeinflussen. Damit können Sie zum Beispiel die Abstände zwischen Zeilen und Buchstaben sowie die Ausrichtung des Textes innerhalb des Inhaltsbereichs ändern.

> [!NOTE]
> Beachten Sie, dass sich solche Eigenschaften auf den gesamten Text innerhalb eines Elements auswirken. Sie können einzelne Textabschnitte nur dann auswählen und gestalten, wenn Sie sie in ein geeignetes Element einschließen (etwa {{htmlelement("span")}} oder {{htmlelement("strong")}}) oder ein textspezifisches Pseudoelement verwenden, beispielsweise {{cssxref("::first-letter")}} (wählt den ersten Buchstaben des Elementtexts aus), {{cssxref("::first-line")}} (wählt die erste Zeile des Elementtexts aus) oder {{cssxref("::selection")}} (wählt den aktuell markierten Text aus).

## Schriftarten

Sehen wir uns die Eigenschaften zur Schriftgestaltung an. In diesem Beispiel wenden wir einige CSS-Eigenschaften auf das folgende HTML an:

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

Die Eigenschaft {{cssxref("color")}} legt die Farbe des Vordergrundinhalts ausgewählter Elemente fest. In der Regel ist das der Text; es können aber auch andere Bestandteile dazugehören, etwa eine Unter- oder Überstreichung, die mit der Eigenschaft {{cssxref("text-decoration")}} hinzugefügt wurde.

`color` akzeptiert jeden [CSS-Farbwert](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#color), zum Beispiel:

```css live-sample___1color live-sample___2fonts live-sample___3font-style live-sample___4shadows live-sample___5text-align live-sample___6line-height live-sample___7letter-word-spacing
p {
  color: red;
}
```

Dadurch werden die Absätze rot statt in der üblichen schwarzen Standardfarbe des Browsers dargestellt:

{{ EmbedLiveSample('1color', '100%', 230) }}

### Schriftfamilien

Um für Ihren Text eine andere Schriftart festzulegen, verwenden Sie die Eigenschaft {{cssxref("font-family")}}. Damit geben Sie eine Schriftart oder eine Liste von Schriftarten an, die der Browser auf die ausgewählten Elemente anwenden soll. Der Browser verwendet eine Schriftart nur, wenn sie auf dem Gerät verfügbar ist, auf dem die Website aufgerufen wird. Andernfalls greift er auf eine [Standardschriftart](#standardschriftarten) zurück. Ein einfaches Beispiel:

```css
p {
  font-family: "Arial";
}
```

Damit würden alle Absätze einer Seite in Arial dargestellt, einer Schriftart, die auf vielen Computern verfügbar ist.

> [!NOTE]
> Scrimbas interaktive Lerneinheit [Websichere Schriftarten](https://scrimba.com/learn-html-and-css-c0p/~01r?via=mdn) <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> erklärt, warum Schriftarten wichtig sind, was websichere Schriftarten sind und wie Sie Schriftarten in CSS angeben. Eine Übung hilft Ihnen, Ihr Wissen zu überprüfen.

#### Websichere Schriftarten

Apropos Verfügbarkeit: Nur eine begrenzte Anzahl von Schriftarten ist auf nahezu allen Systemen vorhanden und kann deshalb relativ bedenkenlos verwendet werden. Diese heißen **websichere Schriftarten**.

Bei der Webentwicklung möchten wir meist genauer steuern, mit welchen Schriftarten unsere Textinhalte angezeigt werden. Das Problem besteht darin, zu wissen, welche Schriftarten auf dem Computer verfügbar sind, mit dem jemand unsere Webseiten betrachtet. Das lässt sich nicht in jedem Fall feststellen. Websichere Schriftarten sind jedoch auf fast allen Installationen der meistgenutzten Betriebssysteme verfügbar: Windows, macOS, den verbreitetsten Linux-Distributionen, Android und iOS.

Welche Schriftarten tatsächlich websicher sind, ändert sich mit der Weiterentwicklung der Betriebssysteme. Zumindest derzeit können die folgenden Schriftarten aber als websicher gelten. Viele von ihnen wurden Ende der 1990er- und Anfang der 2000er-Jahre durch Microsofts Initiative _[Core fonts for the Web](https://en.wikipedia.org/wiki/Core_fonts_for_the_Web)_ bekannt:

<table class="standard-table no-markdown">
  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Allgemeiner Typ</th>
      <th scope="col">Hinweise</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Arial</td>
      <td>sans-serif</td>
      <td>
        Es gilt oft als bewährte Praxis, auch <em>Helvetica</em> als bevorzugte
        Alternative zu <em>Arial</em> anzugeben. Obwohl die beiden Schriftbilder
        fast identisch sind, wird <em>Helvetica</em> häufig als ansprechender
        empfunden, während <em>Arial</em> weiter verbreitet ist.
      </td>
    </tr>
    <tr>
      <td>Courier New</td>
      <td>monospace</td>
      <td>
        Manche Betriebssysteme bieten eine alternative, möglicherweise ältere
        Version von <em>Courier New</em> namens <em>Courier</em>. Es gilt als
        bewährte Praxis, beide anzugeben und <em>Courier New</em> zu bevorzugen.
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
        Manche Betriebssysteme bieten eine alternative, möglicherweise ältere
        Version von <em>Times New Roman</em> namens <em>Times</em>. Es gilt als
        bewährte Praxis, beide anzugeben und <em>Times New Roman</em> zu
        bevorzugen.
      </td>
    </tr>
    <tr>
      <td>Trebuchet MS</td>
      <td>sans-serif</td>
      <td>
        Verwenden Sie diese Schriftart mit Bedacht: Auf mobilen Betriebssystemen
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
> Sie können eine benutzerdefinierte Schriftart zusammen mit einer Webseite herunterladen lassen und so die verwendeten Schriftarten nach Ihren Wünschen gestalten. Solche Schriftarten heißen **Webfonts**. Das ist etwas komplexer; wir besprechen es später in diesem Modul in einem [eigenen Artikel](/de/docs/Learn_web_development/Core/Text_styling/Web_fonts).

#### Standardschriftarten

CSS definiert fünf generische Namen für Schriftfamilien: `serif`, `sans-serif`, `monospace`, `cursive` und `fantasy`. Diese Bezeichnungen sind sehr allgemein. Welche konkrete Schriftart dafür verwendet wird, kann je nach Browser und Betriebssystem unterschiedlich sein. Sie sind eine Art _Notlösung_: Der Browser versucht, eine passende Schriftart bereitzustellen. `serif`, `sans-serif` und `monospace` liefern recht vorhersehbare Ergebnisse. `cursive` und `fantasy` sind dagegen weniger vorhersehbar. Wir empfehlen, sie vorsichtig zu verwenden und das Ergebnis zu testen.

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
        Schriftarten mit Serifen, also kleinen Verzierungen und Details an den
        Enden der Buchstabenstriche.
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
        häufig für Code verwendet.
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
        Schriftarten, die Handschrift mit fließenden, verbundenen Strichen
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

Da Sie nicht garantieren können, dass die gewünschten Schriftarten auf den Geräten Ihrer Besucher verfügbar sind – selbst das Laden eines Webfonts _kann_ fehlschlagen –, können Sie einen **Font-Stack** angeben. So hat der Browser mehrere Schriftarten zur Auswahl. Dazu enthält der Wert von `font-family` mehrere durch Kommas getrennte Schriftartnamen, zum Beispiel:

```css
p {
  font-family: "Trebuchet MS", "Verdana", sans-serif;
}
```

Der Browser beginnt am Anfang der Liste und prüft, ob die erste Schriftart auf dem Gerät verfügbar ist. Falls ja, wendet er sie auf die ausgewählten Elemente an. Falls nicht, prüft er die nächste Schriftart und so weiter.

Es empfiehlt sich, am Ende des Font-Stacks eine passende generische Schriftfamilie anzugeben. Wenn keine der anderen Schriftarten verfügbar ist, kann der Browser so zumindest eine annähernd passende verwenden. Ohne eine solche Angabe erhalten Absätze beispielsweise die Serifenschrift des Browsers, meist Times New Roman. Das ist kein guter Ersatz für eine serifenlose Schrift!

> [!NOTE]
> Sie können Namen von Schriftfamilien mit Leerzeichen, etwa `Trebuchet MS`, auch ohne Anführungszeichen verwenden. Um Fehler beim Escaping zu vermeiden, empfiehlt es sich jedoch, Namen in Anführungszeichen zu setzen, wenn sie Leerzeichen, Ziffern oder andere Satzzeichen als Bindestriche enthalten.

> [!WARNING]
> Namen von Schriftfamilien, die mit einer generischen Schriftfamilie oder einem globalen CSS-Schlüsselwort verwechselt werden könnten, müssen in Anführungszeichen stehen. Schriftfamiliennamen können zwar als {{cssxref("custom-ident")}} oder {{cssxref("string")}} angegeben werden. Stimmen sie jedoch mit einem globalen CSS-Eigenschaftswert wie `initial` oder `inherit` oder mit einer generischen Schriftfamilie wie `sans-serif` oder `fantasy` überein, müssen sie als Zeichenfolge in Anführungszeichen angegeben werden. Andernfalls wird der Name als entsprechendes CSS-Schlüsselwort oder als generische Schriftfamilie interpretiert. Werden die generischen Schriftfamilien `serif`, `sans-serif`, `monospace`, `cursive` und `fantasy` oder globale CSS-Schlüsselwörter als Schlüsselwörter verwendet, dürfen sie **nicht** in Anführungszeichen stehen: Zeichenfolgen werden nicht als CSS-Schlüsselwörter interpretiert.

#### Ein Beispiel für font-family

Ergänzen wir unser vorheriges Beispiel und geben den Absätzen eine serifenlose Schrift:

```css live-sample___2fonts live-sample___3font-style live-sample___4shadows live-sample___5text-align live-sample___6line-height live-sample___7letter-word-spacing
p {
  color: red;
  font-family: "Helvetica", "Arial", sans-serif;
}
```

Das ergibt folgendes Ergebnis:

{{ EmbedLiveSample('2fonts', '100%', 220) }}

### Schriftgröße

Im Artikel [CSS-Werte und -Einheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units) des vorherigen Moduls haben wir Längen- und Größeneinheiten behandelt. Für die Schriftgröße, die mit der Eigenschaft {{cssxref("font-size")}} festgelegt wird, können die meisten dieser Einheiten verwendet werden, aber auch andere Werte wie [Prozentangaben](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#percentages). Am häufigsten werden Sie für Textgrößen diese Einheiten verwenden:

- `px` (Pixel): Gibt an, wie viele Pixel hoch der Text sein soll. Das ist eine absolute Einheit: Sie führt unter fast allen Umständen zum selben berechneten Schriftgrößenwert auf der Seite.
- `em`: 1 `em` entspricht der Schriftgröße des Elternelements des Elements, das Sie gerade gestalten. Bei vielen verschachtelten Elementen mit unterschiedlichen Schriftgrößen kann die Berechnung schwierig werden, ist aber machbar, wie Sie gleich sehen werden. Wozu der Aufwand? Sobald Sie sich daran gewöhnt haben, lässt sich `em` gut verwenden – nicht nur für Textgrößen, sondern für alle Größenangaben. Eine vollständig mit `em` dimensionierte Website lässt sich leichter pflegen.
- `rem`: Diese Einheit funktioniert ähnlich wie `em`, aber 1 `rem` entspricht der Schriftgröße des Wurzelelements des Dokuments, also {{htmlelement("html")}}, und nicht der des Elternelements. Dadurch lassen sich Schriftgrößen wesentlich einfacher berechnen.

Die `font-size` eines Elements wird von seinem Elternelement geerbt. Ausgangspunkt ist das Wurzelelement des Dokuments, {{htmlelement("html")}}, dessen standardmäßige `font-size` in Browsern `16px` beträgt. Jeder Absatz – oder jedes andere Element, für das der Browser keine abweichende Größe festlegt – innerhalb des Wurzelelements hat daher eine berechnete Größe von `16px`. Andere Elemente können abweichende Standardgrößen haben. Ein {{htmlelement("Heading_Elements", "h1")}}-Element hat beispielsweise standardmäßig eine Größe von `2em` und damit eine berechnete Größe von `32px`.

Komplizierter wird es, wenn Sie die Schriftgröße verschachtelter Elemente ändern. Angenommen, Sie haben auf Ihrer Seite ein {{htmlelement("article")}}-Element und setzen dessen `font-size` auf `1.5em` (das ergibt eine berechnete Größe von `24px`). Die Absätze innerhalb des `<article>`-Elements sollen eine berechnete Schriftgröße von 20 `px` haben. Welchen `em`-Wert müssten Sie verwenden?

```html
<!-- document base font-size is 16px -->
<article>
  <!-- If my font-size is 1.5em -->
  <p>My paragraph</p>
  <!-- How do I compute to 20px font-size? -->
</article>
```

Sie müssten den `em`-Wert auf 20/24 beziehungsweise 0,83333333 `em` setzen. Diese Berechnungen können kompliziert werden. Überlegen Sie daher sorgfältig, wie Sie Größen festlegen. Verwenden Sie nach Möglichkeit `rem`, um die Berechnung einfach zu halten, und vermeiden Sie es möglichst, die `font-size` von Containerelementen festzulegen.

### Schriftstil, Schriftstärke, Texttransformation und Textdekoration

CSS bietet vier häufig verwendete Eigenschaften, mit denen Sie die Darstellung und Hervorhebung von Text ändern können:

- {{cssxref("font-style")}}: Schaltet die kursive Darstellung ein oder aus. Mögliche Werte sind die folgenden. Sie werden diese Eigenschaft nur selten benötigen, außer wenn Sie beispielsweise eine vorhandene kursive Darstellung aufheben möchten:
  - `normal`: Verwendet den normalen Schriftschnitt und hebt eine vorhandene kursive Darstellung auf.
  - `italic`: Verwendet die kursive Variante der Schriftart, sofern sie verfügbar ist. Andernfalls wird die kursive Darstellung durch Schrägstellung simuliert.
  - `oblique`: Verwendet eine durch Schrägstellen des normalen Schriftschnitts simulierte kursive Darstellung.

- {{cssxref("font-weight")}}: Legt fest, wie fett der Text dargestellt wird. Es stehen viele Werte zur Verfügung, falls die Schriftart entsprechend viele Varianten bietet, etwa _light_, _normal_, _bold_, _extrabold_ oder _black_. In der Praxis werden Sie meist nur `normal` und `bold` verwenden:
  - `normal`, `bold`: Normale beziehungsweise fette Schriftstärke.
  - `lighter`, `bolder`: Stellt den Text des aktuellen Elements eine Stufe leichter beziehungsweise fetter dar als den des Elternelements.
  - `100` – `900`: Numerische Werte für eine feinere Abstufung der Schriftstärke.

- {{cssxref("text-transform")}}: Legt fest, wie die Groß- und Kleinschreibung des Textes umgewandelt wird. Mögliche Werte sind:
  - `none`: Verhindert eine Umwandlung.
  - `uppercase`: Wandelt den gesamten Text in Großbuchstaben um.
  - `lowercase`: Wandelt den gesamten Text in Kleinbuchstaben um.
  - `capitalize`: Schreibt den ersten Buchstaben jedes Wortes groß.
  - `full-width`: Stellt alle Schriftzeichen in einem Quadrat fester Breite dar, ähnlich wie bei einer Festbreitenschrift. So können beispielsweise lateinische Zeichen an Zeichen asiatischer Schriftsysteme wie Chinesisch, Japanisch oder Koreanisch ausgerichtet werden.

- {{cssxref("text-decoration")}}: Fügt Textdekorationen hinzu oder entfernt sie. Sie werden die Eigenschaft vor allem verwenden, um beim Gestalten von Links deren standardmäßige Unterstreichung zu entfernen. Verfügbare Werte sind:
  - `none`: Entfernt vorhandene Textdekorationen.
  - `underline`: Unterstreicht den Text.
  - `overline`: Fügt eine Linie über dem Text hinzu.
  - `line-through`: Streicht den Text durch.

  Beachten Sie, dass {{cssxref("text-decoration")}} mehrere Werte gleichzeitig akzeptiert, wenn Sie mehrere Dekorationen kombinieren möchten, beispielsweise `text-decoration: underline overline`. Außerdem ist {{cssxref("text-decoration")}} eine Kurzschreibweise für {{cssxref("text-decoration-line")}}, {{cssxref("text-decoration-style")}} und {{cssxref("text-decoration-color")}}. Durch Kombination dieser Eigenschaftswerte lassen sich interessante Effekte erzielen, beispielsweise `text-decoration: line-through red wavy`.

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

### Schlagschatten für Text

Mit der Eigenschaft {{cssxref("text-shadow")}} können Sie Text einen Schlagschatten geben. Sie akzeptiert bis zu vier Werte, wie im folgenden Beispiel:

```css
text-shadow: 4px 4px 5px red;
```

Die vier Werte haben folgende Bedeutung:

1. Der horizontale Versatz des Schattens gegenüber dem ursprünglichen Text. Hier können die meisten CSS-[Längen- und Größeneinheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#lengths) verwendet werden; am häufigsten ist `px`. Positive Werte verschieben den Schatten nach rechts, negative nach links. Dieser Wert ist erforderlich.
2. Der vertikale Versatz des Schattens gegenüber dem ursprünglichen Text. Er funktioniert wie der horizontale Versatz, verschiebt den Schatten aber nach oben oder unten statt nach links oder rechts. Auch dieser Wert ist erforderlich.
3. Der Unschärferadius: Je höher der Wert, desto weiter wird der Schatten verteilt. Fehlt dieser Wert, gilt standardmäßig 0, also keine Unschärfe. Hier können die meisten CSS-[Längen- und Größeneinheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#lengths) verwendet werden.
4. Die Grundfarbe des Schattens. Sie kann als beliebiger [CSS-Farbwert](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#color) angegeben werden. Fehlt sie, wird standardmäßig [`currentColor`](/de/docs/Web/CSS/Reference/Values/color_value#currentcolor_keyword) verwendet: Die Schattenfarbe stammt dann aus der Eigenschaft {{cssxref("color")}} des Elements.

#### Mehrere Schatten

Sie können demselben Text mehrere Schatten geben, indem Sie mehrere durch Kommas getrennte Schattenwerte angeben, zum Beispiel:

```css live-sample___4shadows live-sample___5text-align live-sample___6line-height live-sample___7letter-word-spacing
h1 {
  text-shadow:
    1px 1px 1px red,
    2px 2px 1px red;
}
```

Wenn wir das auf das {{htmlelement("Heading_Elements", "&lt;h1>")}}-Element unseres Beispiels mit Tommy The Cat anwenden, erhalten wir Folgendes:

{{ EmbedLiveSample('4shadows', '100%', 260) }}

> [!NOTE]
> Weitere interessante Beispiele für `text-shadow` finden Sie im SitePoint-Artikel [Moonlighting with CSS text-shadow](https://www.sitepoint.com/moonlighting-css-text-shadow/).

## Textlayout

Nachdem wir die grundlegenden Schrifteigenschaften behandelt haben, sehen wir uns Eigenschaften an, mit denen Sie das Textlayout beeinflussen können.

### Textausrichtung

Mit der Eigenschaft {{cssxref("text-align")}} steuern Sie, wie Text innerhalb seines Inhaltsbereichs ausgerichtet wird. Die verfügbaren Werte sind unten aufgeführt. Sie funktionieren im Wesentlichen wie die entsprechenden Optionen einer Textverarbeitung:

- `left`: Richtet den Text linksbündig aus.
- `right`: Richtet den Text rechtsbündig aus.
- `center`: Zentriert den Text.
- `justify`: Verteilt den Text, indem die Abstände zwischen den Wörtern so angepasst werden, dass alle Zeilen gleich breit sind. Verwenden Sie dies mit Bedacht: Besonders bei Absätzen mit vielen langen Wörtern kann das Ergebnis unschön aussehen. Wenn Sie Blocksatz verwenden, sollten Sie zusätzlich beispielsweise {{cssxref("hyphens")}} einsetzen, um längere Wörter am Zeilenende zu trennen.

Wenn wir in unserem Beispiel `text-align: center;` auf das {{htmlelement("Heading_Elements", "&lt;h1>")}}-Element anwenden, erhalten wir Folgendes:

```css hidden live-sample___5text-align live-sample___6line-height live-sample___7letter-word-spacing
h1 {
  text-align: center;
}
```

{{ EmbedLiveSample('5text-align', '100%', 260) }}

### Zeilenhöhe

Die Eigenschaft {{cssxref("line-height")}} legt die Höhe jeder Textzeile fest. Sie akzeptiert nicht nur die meisten [Längen- und Größeneinheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#lengths), sondern auch einen einheitenlosen Wert. Dieser wirkt als Multiplikator und gilt im Allgemeinen als beste Wahl: Die {{cssxref("font-size")}} wird damit multipliziert, um die `line-height` zu berechnen. Fließtext wirkt meist ansprechender und ist leichter zu lesen, wenn zwischen den Zeilen etwas Abstand liegt. Empfohlen wird eine Zeilenhöhe von etwa 1,5 bis 2. Um die Zeilenhöhe auf das 1,6-Fache der Schriftgröße zu setzen, verwenden wir:

```css live-sample___6line-height live-sample___7letter-word-spacing
p {
  line-height: 1.6;
}
```

Auf die {{htmlelement("p")}}-Elemente unseres Beispiels angewendet ergibt das:

{{ EmbedLiveSample('6line-height', '100%', 300) }}

### Buchstaben- und Wortabstände

Mit den Eigenschaften {{cssxref("letter-spacing")}} und {{cssxref("word-spacing")}} legen Sie die Abstände zwischen Buchstaben beziehungsweise Wörtern fest. Sie werden diese Eigenschaften nicht oft benötigen, können damit aber ein bestimmtes Erscheinungsbild erzielen oder die Lesbarkeit einer besonders gedrängten Schrift verbessern. Die Eigenschaften akzeptieren die meisten [Längeneinheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#lengths).

Zur Veranschaulichung können wir die Wort- und Buchstabenabstände in der ersten Zeile jedes {{htmlelement("p")}}-Elements unseres HTML-Beispiels ändern:

```css live-sample___7letter-word-spacing
p::first-line {
  letter-spacing: 4px;
  word-spacing: 4px;
}
```

Das HTML wird dann so dargestellt:

{{ EmbedLiveSample('7letter-word-spacing', '100%', 330) }}

### Weitere interessante Eigenschaften

Die bisher behandelten Eigenschaften zeigen Ihnen, wie Sie mit der Textgestaltung auf einer Webseite beginnen können. Es gibt jedoch noch viele weitere Eigenschaften. Hier wollten wir nur die wichtigsten vorstellen. Wenn Sie mit ihnen vertraut sind, lohnt sich auch ein Blick auf die folgenden:

Schrifteigenschaften:

- {{cssxref("font-variant")}}: Zwischen Kapitälchen und normalen Schriftvarianten wechseln.
- {{cssxref("font-kerning")}}: Kerning ein- oder ausschalten.
- {{cssxref("font-feature-settings")}}: Verschiedene [OpenType](https://en.wikipedia.org/wiki/OpenType)-Funktionen einer Schriftart ein- oder ausschalten.
- {{cssxref("font-variant-alternates")}}: Die Verwendung alternativer Schriftzeichen einer Schriftart steuern.
- {{cssxref("font-variant-caps")}}: Die Verwendung alternativer Großbuchstaben steuern.
- {{cssxref("font-variant-east-asian")}}: Die Verwendung alternativer Schriftzeichen für ostasiatische Schriftsysteme wie Japanisch und Chinesisch steuern.
- {{cssxref("font-variant-ligatures")}}: Festlegen, welche Ligaturen und kontextabhängigen Zeichenformen im Text verwendet werden.
- {{cssxref("font-variant-numeric")}}: Die Verwendung alternativer Schriftzeichen für Zahlen, Brüche und Ordnungszahlen steuern.
- {{cssxref("font-variant-position")}}: Die Verwendung kleinerer, hoch- oder tiefgestellter Schriftzeichen steuern.
- {{cssxref("font-size-adjust")}}: Die wahrgenommene Größe der Schrift unabhängig von ihrer tatsächlichen Schriftgröße anpassen.
- {{cssxref("font-stretch")}}: Zwischen verfügbaren gestreckten Varianten einer Schriftart wechseln.
- {{cssxref("text-underline-position")}}: Die Position von Unterstreichungen festlegen, die mit dem Wert `underline` der Eigenschaft `text-decoration-line` erzeugt werden.
- {{cssxref("text-rendering")}}: Die Textdarstellung nach Möglichkeit optimieren.

Eigenschaften für das Textlayout:

- {{cssxref("text-indent")}}: Festlegen, wie viel horizontaler Platz vor der ersten Zeile des Textinhalts freigelassen wird.
- {{cssxref("text-overflow")}}: Festlegen, wie nicht angezeigter überlaufender Inhalt kenntlich gemacht wird.
- {{cssxref("white-space")}}: Festlegen, wie Leerraum und damit verbundene Zeilenumbrüche innerhalb eines Elements behandelt werden.
- {{cssxref("word-break")}}: Festlegen, ob Zeilen innerhalb von Wörtern umbrochen werden.
- {{cssxref("direction")}}: Die Schreibrichtung festlegen. Sie hängt von der Sprache ab. Meist ist es besser, dies HTML zu überlassen, da die Schreibrichtung mit dem Textinhalt zusammenhängt.
- {{cssxref("hyphens")}}: Die Silbentrennung für unterstützte Sprachen ein- oder ausschalten.
- {{cssxref("line-break")}}: Die Regeln für Zeilenumbrüche in asiatischen Sprachen lockern oder verschärfen.
- {{cssxref("text-align-last")}}: Festlegen, wie die letzte Zeile eines Blocks oder eine Zeile unmittelbar vor einem erzwungenen Zeilenumbruch ausgerichtet wird.
- {{cssxref("text-orientation")}}: Die Ausrichtung des Textes innerhalb einer Zeile festlegen.
- {{cssxref("overflow-wrap")}}: Festlegen, ob der Browser Zeilen innerhalb von Wörtern umbrechen darf, um einen Überlauf zu verhindern.
- {{cssxref("writing-mode")}}: Festlegen, ob Textzeilen horizontal oder vertikal angeordnet werden und in welche Richtung nachfolgende Zeilen verlaufen.

## Kurzschreibweise für Schrifteigenschaften

Viele Schrifteigenschaften lassen sich auch mit der Kurzschreibweise {{cssxref("font")}} festlegen. Die Werte werden in folgender Reihenfolge angegeben: {{cssxref("font-style")}}, {{cssxref("font-variant")}}, {{cssxref("font-weight")}}, {{cssxref("font-stretch")}}, {{cssxref("font-size")}}, {{cssxref("line-height")}} und {{cssxref("font-family")}}.

Bei Verwendung der Kurzschreibweise `font` sind nur `font-size` und `font-family` erforderlich.

Zwischen den Werten für {{cssxref("font-size")}} und {{cssxref("line-height")}} muss ein Schrägstrich stehen.

Ein vollständiges Beispiel sieht so aus:

```css
font:
  italic normal bold normal 3em/1.5 "Helvetica",
  "Arial",
  sans-serif;
```

## Textgestaltung ausprobieren

Jetzt sind Sie an der Reihe. Für diese Aufgabe gibt es keine festen Übungen. Probieren Sie einfach verschiedene Eigenschaften für Schrift und Textlayout aus und sehen Sie, welche Ergebnisse Sie erzielen!

1. Klicken Sie im folgenden Codeblock auf **„Play“**, um das Beispiel im MDN Playground zu bearbeiten.
2. Ergänzen Sie die leere Regel `p { }` um Deklarationen, die die Gestaltung des vorgegebenen Textes ändern. Seien Sie so kreativ, wie Sie möchten.

Falls Ihnen ein Fehler unterläuft, können Sie Ihre Änderungen über die Schaltfläche _Reset_ im MDN Playground zurücksetzen. In den vorherigen Abschnitten dieses Artikels finden Sie weitere Informationen zu den Schrift- und Texteigenschaften, die Sie verwenden können.

```html live-sample___fonts_text
<p>Some sample text for your delight</p>
```

```css-nolint live-sample___fonts_text
p {

}
```

{{ EmbedLiveSample('fonts_text', "100%", 60) }}

## Zusammenfassung

Wir hoffen, das Experimentieren mit Text hat Ihnen Spaß gemacht! Im nächsten Artikel erfahren Sie alles Wichtige über die Gestaltung von HTML-Listen.

## Siehe auch

- [Alles über die CSS-Eigenschaft font-family](https://explainers.dev/font-family/), explainers.dev
- [Websichere Schriftarten](https://scrimba.com/frontend-path-c0j/~02b?via=mdn), Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup>

{{NextMenu("Learn_web_development/Core/Text_styling/Styling_lists", "Learn_web_development/Core/Text_styling")}}
