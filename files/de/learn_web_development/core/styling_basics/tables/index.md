---
title: Tabellen gestalten
slug: Learn_web_development/Core/Styling_basics/Tables
l10n:
  sourceCommit: 369d5bee61f35000c07a81bcd8aa3c4c202a1fcc
---

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/Test_your_skills/Images", "Learn_web_development/Core/Styling_basics/Home_color_scheme_search", "Learn_web_development/Core/Styling_basics")}}

Eine HTML-Tabelle zu gestalten ist nicht gerade die aufregendste Aufgabe der Welt, aber manchmal muss es sein. Dieser Artikel erklärt, wie Sie HTML-Tabellen ansprechend gestalten können, und stellt einige konkrete Techniken dafür vor.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        <a href="/de/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax"
          >Grundlegende HTML-Syntax</a
        > und <a href="/de/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics"
          >HTML-Tabellen</a
        > sowie CSS-<a href="/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units">Werte und Einheiten</a> und <a href="/de/docs/Learn_web_development/Core/Styling_basics/Sizing">Größenfestlegung</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Abstände in Tabellen festlegen, einschließlich des Zusammenfallens von Rahmen.</li>
          <li>Verschiedene Tabellenbereiche klar hervorheben, darunter Überschriften, Tabellenbeschriftung, Tabellenkopf, Tabellenkörper und Tabellenfuß.</li>
          <li>Zebrastreifen umsetzen und verstehen, warum sie nützlich sind.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Eine typische HTML-Tabelle

Sehen wir uns zunächst eine typische HTML-Tabelle an. Wobei „typisch“ relativ ist: Die meisten Beispiele für HTML-Tabellen handeln von Schuhen, dem Wetter oder Mitarbeitenden. Wir wollten es etwas interessanter machen und haben uns für bekannte Punkbands aus Großbritannien entschieden. Das Markup sieht so aus:

```html live-sample___unstyled live-sample___punk-style live-sample___best-practice-style
<table>
  <caption>
    A summary of the UK's most famous punk bands
  </caption>
  <thead>
    <tr>
      <th scope="col">Band</th>
      <th scope="col">Year formed</th>
      <th scope="col">No. of Albums</th>
      <th scope="col">Most famous song</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Buzzcocks</th>
      <td>1976</td>
      <td>9</td>
      <td>Ever fallen in love (with someone you shouldn't've)</td>
    </tr>
    <tr>
      <th scope="row">The Clash</th>
      <td>1976</td>
      <td>6</td>
      <td>London Calling</td>
    </tr>
    <tr>
      <th scope="row">The Damned</th>
      <td>1976</td>
      <td>10</td>
      <td>Smash it up</td>
    </tr>
    <tr>
      <th scope="row">Sex Pistols</th>
      <td>1975</td>
      <td>1</td>
      <td>Anarchy in the UK</td>
    </tr>
    <tr>
      <th scope="row">Sham 69</th>
      <td>1976</td>
      <td>13</td>
      <td>If The Kids Are United</td>
    </tr>
    <tr>
      <th scope="row">Siouxsie and the Banshees</th>
      <td>1976</td>
      <td>11</td>
      <td>Hong Kong Garden</td>
    </tr>
    <tr>
      <th scope="row">Stiff Little Fingers</th>
      <td>1977</td>
      <td>10</td>
      <td>Suspect Device</td>
    </tr>
    <tr>
      <th scope="row">The Stranglers</th>
      <td>1974</td>
      <td>17</td>
      <td>No More Heroes</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row" colspan="2">Total albums</th>
      <td colspan="2">77</td>
    </tr>
  </tfoot>
</table>
```

Dank Merkmalen wie [`scope`](/de/docs/Web/HTML/Reference/Elements/th#scope), {{htmlelement("caption")}}, {{htmlelement("thead")}} und {{htmlelement("tbody")}} ist die Tabelle sauber strukturiert, leicht zu gestalten und barrierefrei. Leider sieht sie noch nicht besonders gut aus. Mit den Standardeinstellungen des Browsers wirkt sie gedrängt, ist schwer zu lesen und etwas langweilig:

{{embedlivesample("unstyled", "", "200")}}

Das ändern wir mit CSS. Sie können eine Tabelle mit CSS ganz nach Ihren Vorstellungen gestalten. Wir haben beispielsweise dieses ziemlich „punkige“ Design erstellt:

```css hidden live-sample___punk-style
/* font import */
@import "https://fonts.googleapis.com/css2?family=Rock+Salt&display=swap";

/* spacing */
table {
  table-layout: fixed;
  width: 100%;
  border-collapse: collapse;
  border: 3px solid purple;
}

thead th {
  line-height: 1.5;
}

thead th:nth-child(1) {
  width: 30%;
}

thead th:nth-child(2) {
  width: 20%;
}

thead th:nth-child(3) {
  width: 15%;
}

thead th:nth-child(4) {
  width: 35%;
}

th,
td {
  padding: 20px;
}

/* typography */
html {
  font-family: "Helvetica Neue", "Helvetica", "Arial", sans-serif;
}

thead th,
tfoot th {
  font-family: "Rock Salt", cursive;
}

th {
  letter-spacing: 2px;
}

td {
  letter-spacing: 1px;
}

tbody td {
  text-align: center;
}

tfoot th {
  text-align: right;
}

/* graphics */
thead,
tfoot {
  background: url("https://mdn.github.io/learning-area/css/styling-boxes/styling-tables/leopardskin.jpg");
  color: white;
}

thead th,
tfoot th,
tfoot td {
  background: linear-gradient(to bottom, rgb(0 0 0 / 0.1), rgb(0 0 0 / 0.5));
  border: 3px solid purple;
  text-shadow: 1px 1px 1px black;
}

tbody tr:nth-child(odd) {
  background-color: #ff33cc;
}

tbody tr:nth-child(even) {
  background-color: #e495e4;
}

tbody tr {
  background-image: url("https://mdn.github.io/learning-area/css/styling-boxes/styling-tables/noise.png");
}

table {
  background-color: #ff33cc;
}

/* caption */
caption {
  font-family: "Rock Salt", cursive;
  padding: 20px;
  font-style: italic;
  caption-side: bottom;
  color: #666666;
  text-align: right;
  letter-spacing: 1px;
}
```

{{embedlivesample("punk-style", "", "500")}}

Dieses Design ist allerdings recht grell. In diesem Artikel gestalten wir die Tabelle stattdessen anhand einiger bewährter Vorgehensweisen für das Tabellendesign, wie sie in [Web Typography: designing tables to be read not looked at](https://alistapart.com/article/web-typography-tables/) beschrieben werden.

## Erste Schritte bei der Gestaltung unserer Tabelle

Gestalten wir die Beispieltabelle gemeinsam Schritt für Schritt.

1. Erstellen Sie zunächst eine lokale Kopie des [oben gezeigten Beispiel-Markups](#eine_typische_html-tabelle) und speichern Sie sie in einem Arbeitsverzeichnis auf Ihrem Computer.
2. Erstellen Sie anschließend eine neue Datei namens `style.css` und speichern Sie sie im selben Verzeichnis wie Ihre anderen Dateien.
3. Binden Sie das CSS in das HTML ein, indem Sie die folgende HTML-Zeile in Ihr {{htmlelement("head")}}-Element einfügen:

   ```html
   <link href="style.css" rel="stylesheet" />
   ```

Laden Sie Ihre HTML-Datei in einen Browser, um zu sehen, wie die Tabelle standardmäßig aussieht.

## Die Schriftart anpassen

Beginnen Sie Ihre CSS-Datei mit der folgenden Regel:

```css
html {
  font-family: "Helvetica", "Arial", sans-serif;
}
```

## Abstände

Als Erstes müssen wir die Abstände in unserer Tabelle verbessern – die Standardgestaltung ist viel zu gedrängt! Fügen Sie dazu das folgende CSS am Ende Ihrer Datei `style.css` hinzu:

```css
table {
  table-layout: fixed;
  width: 90%;
  margin: 10px auto;
  border-collapse: collapse;
}

th,
td {
  padding: 0.6em;
}
```

Die wichtigsten Punkte sind:

- Für {{cssxref("table-layout")}} ist der Wert `fixed` bei Tabellen in der Regel eine gute Wahl, weil sich die Tabelle dadurch berechenbarer verhält. Normalerweise richtet sich die Breite von Tabellenspalten danach, wie viel Inhalt sie enthalten. Das kann zu merkwürdigen Ergebnissen führen. Mit `table-layout: fixed` können Sie die Spalten anhand der Breite ihrer Überschriften bemessen und anschließend ihre Inhalte entsprechend behandeln. Chris Coyier erläutert diese Technik ausführlicher in [Fixed Table Layouts](https://css-tricks.com/fixing-tables-long-strings/).

- Wir haben das feste Layout mit einer {{cssxref("width")}} von `90%` und einem {{cssxref("margin")}} von `10px auto` kombiniert. Dadurch füllt die Tabelle den Viewport größtenteils aus und wird horizontal zentriert.

- Für {{cssxref("border-collapse")}} gilt `collapse` als bewährte Standardeinstellung bei der Tabellengestaltung. Wenn Sie Rahmen für Tabellenelemente festlegen, befindet sich standardmäßig zwischen diesen Rahmen ein Abstand, wie die folgende Abbildung zeigt: ![Eine Tabelle mit zwei Zeilen und zwei Spalten, deren Rahmen durch die standardmäßigen Abstände getrennt sind](no-border-collapse.png) Das sieht nicht besonders gut aus – es sei denn, genau diesen Effekt möchten Sie erzielen. Mit `border-collapse: collapse;` fallen die Rahmen zu einem einzigen Rahmen zusammen, was deutlich besser aussieht: ![Eine Tabelle mit zwei Zeilen und zwei Spalten, deren Rahmen durch die Eigenschaft border-collapse mit dem Wert collapse zusammenfallen](border-collapse.png)
- Wir haben für die Elemente {{htmlelement("th")}} und {{htmlelement("td")}} etwas {{cssxref("padding")}} festgelegt. Dadurch erhalten die Daten mehr Platz und die Tabelle wird deutlich besser lesbar.

Speichern Sie Ihren Code und aktualisieren Sie die Seite im Browser, um das Ergebnis zu sehen.

## Ausrichtung

Als Nächstes richten wir die verschiedenen Datentypen innerhalb ihrer Zellen aus. Als bewährte Vorgehensweise gilt, Text linksbündig und Zahlen rechtsbündig auszurichten. Das folgende CSS erledigt dies; fügen Sie es jetzt am Ende Ihrer CSS-Datei hinzu.

```css
tr :nth-child(2),
tr :nth-child(3) {
  text-align: right;
  width: 15%;
}

tr :nth-child(1),
tr :nth-child(4) {
  text-align: left;
  width: 35%;
}

tfoot tr :nth-child(1) {
  text-align: right;
}

tfoot tr :nth-child(2) {
  text-align: left;
}
```

Mit der Pseudoklasse {{cssxref(":nth-child")}} wählen wir Elemente anhand ihrer Position unter ihren Geschwisterelementen aus. Beispielsweise ist `tr :nth-child(2)` gleichbedeutend mit `tr *:nth-child(2)`. Das Leerzeichen ist ein [Nachfahren-Kombinator](/de/docs/Web/CSS/Reference/Selectors/Descendant_combinator). Der Selektor erfasst daher jeden Nachfahren eines `<tr>`-Elements, der das zweite Kind seines Elternelements ist. In der ersten Deklaration des vorherigen Beispiels ist dies die zweite Zelle jeder Zeile.

Beachten Sie außerdem, dass wir für die Tabellenzeilen bestimmte Breiten festgelegt haben: Zeilen mit Text sind deutlich breiter als Zeilen mit Zahlen. Das ist sinnvoll, denn Zeilen mit mehr Inhalt benötigen mehr Platz, damit ihr Inhalt möglichst in einer einzigen Zeile dargestellt werden kann. Zeilen mit weniger Inhalt brauchen dagegen nicht so viel Platz. Geben Sie ihnen zu viel Raum, wirken die Daten darin verloren und sind schwerer zu lesen.

Außerdem sollten die Daten am oberen Rand ihrer Zellen statt mittig ausgerichtet sein. Dafür verwenden wir die Eigenschaft {{cssxref("vertical-align")}}. Ändern Sie Ihre bestehende `th, td`-Regel wie folgt:

```css
th,
td {
  vertical-align: top;
  padding: 0.6em;
}
```

Speichern Sie die Datei erneut und aktualisieren Sie die Seite, um die Wirkung Ihrer letzten CSS-Änderungen zu sehen.

## Rahmen hinzufügen

Die Tabelle sieht schon viel besser aus. Nun sollten wir mit Rahmen eine sichtbare Trennung zwischen der Tabellenbeschriftung (`<caption>`), den Daten und der Summenzeile am Ende schaffen. Fügen Sie dazu die folgenden Regeln zu Ihrem CSS hinzu:

```css
tfoot {
  border-top: 1px solid #999999;
}
```

Ändern Sie anschließend Ihre bestehende `table`-Regel wie folgt:

```css
table {
  table-layout: fixed;
  width: 90%;
  margin: 10px auto;
  border-collapse: collapse;
  border-top: 1px solid #999999;
  border-bottom: 1px solid #999999;
}
```

Speichern Sie die Datei und aktualisieren Sie die Seite. Ihre Tabelle sollte jetzt schon gut lesbar sein!

## Zebrastreifen

In diesem Abschnitt zeigen wir Ihnen, wie Sie **Zebrastreifen** umsetzen: abwechselnd eingefärbte Zeilen, durch die sich die Datenzeilen Ihrer Tabelle leichter erfassen und lesen lassen. Fügen Sie das folgende CSS am Ende Ihrer Datei `style.css` hinzu:

```css
tbody tr:nth-child(odd) {
  background-color: #dddddd;
}
```

Die [Selektoren für die Ausrichtung](#ausrichtung) wenden `:nth-child()` auf Elemente innerhalb eines `<tr>`-Elements an. Bei `tbody tr:nth-child(odd)` ist die Pseudoklasse dagegen an `tr` gebunden. Damit werden Zeilen innerhalb eines `<tbody>`-Elements ausgewählt, die unter ihren Geschwisterelementen an einer ungeraden Position stehen.

Das Schlüsselwort `odd` ist eine Kurzform für die Formel `2n+1`, die auf die Positionen 1, 3, 5 usw. zutrifft. Das Schlüsselwort `even` steht entsprechend für `2n` und trifft auf die Positionen 2, 4, 6 usw. zu.

Vergessen Sie nicht, die Datei wieder zu speichern und die Seite zu aktualisieren, um das Ergebnis zu sehen.

## Die Tabellenbeschriftung gestalten

Eine letzte Aufgabe bleibt noch: die Tabellenbeschriftung gestalten. Fügen Sie dazu Folgendes am Ende Ihrer Datei `style.css` hinzu:

```css
caption {
  padding: 1em;
  font-style: italic;
  caption-side: bottom;
  letter-spacing: 1px;
}
```

Hier gibt es nichts Außergewöhnliches – mit Ausnahme der Eigenschaft {{cssxref("caption-side")}}, die den Wert `bottom` erhalten hat. Dadurch wird die Tabellenbeschriftung unterhalb der Tabelle angezeigt.

## Die fertige Tabelle

Ihre fertige Tabelle sollte so aussehen:

```css hidden live-sample___best-practice-style
html {
  font-family: "Helvetica", "Arial", sans-serif;
}

table {
  table-layout: fixed;
  width: 90%;
  margin: 10px auto;
  border-collapse: collapse;
  border-top: 1px solid #999999;
  border-bottom: 1px solid #999999;
}

th,
td {
  vertical-align: top;
  padding: 0.6em;
}

tr :nth-child(2),
tr :nth-child(3) {
  text-align: right;
  width: 15%;
}

tr :nth-child(1),
tr :nth-child(4) {
  text-align: left;
  width: 35%;
}

tfoot tr :nth-child(1) {
  text-align: right;
}

tfoot tr :nth-child(2) {
  text-align: left;
}

tfoot {
  border-top: 1px solid #999999;
}

tbody tr:nth-child(odd) {
  background-color: #dddddd;
}

caption {
  padding: 1em;
  font-style: italic;
  caption-side: bottom;
  letter-spacing: 1px;
}
```

{{embedlivesample("best-practice-style", "", "520")}}

## Kurztipps zur Tabellengestaltung

Bevor wir weitermachen, hier noch einmal die wichtigsten Punkte aus den obigen Beispielen:

- Halten Sie das Markup Ihrer Tabelle so einfach wie möglich und bleiben Sie flexibel.
- Verwenden Sie {{cssxref("table-layout", "table-layout: fixed")}} für ein berechenbareres Tabellenlayout. So können Sie die Spaltenbreiten einfach festlegen, indem Sie {{cssxref("width")}} auf die jeweiligen Überschriften ({{htmlelement("th")}}) anwenden.
- Verwenden Sie {{cssxref("border-collapse", "border-collapse: collapse")}}, damit die Rahmen von Tabellenelementen zusammenfallen. Das ergibt ein ordentlicheres Erscheinungsbild, das sich leichter steuern lässt.
- Gliedern Sie Ihre Tabelle mit {{htmlelement("thead")}}, {{htmlelement("tbody")}} und {{htmlelement("tfoot")}} in logische Bereiche. So haben Sie zusätzliche Ansatzpunkte für CSS und können bei Bedarf Formatierungen leichter übereinanderlegen.
- Verwenden Sie Zebrastreifen, damit sich aufeinanderfolgende Zeilen leichter unterscheiden und lesen lassen.
- Verwenden Sie {{cssxref("text-align")}}, um Text in {{htmlelement("th")}}- und {{htmlelement("td")}}-Elementen auszurichten. Das macht die Tabelle übersichtlicher und leichter erfassbar.

## Zusammenfassung

Nachdem wir uns mit der Gestaltung von Tabellen beschäftigt haben, wenden wir uns als Nächstes einem anderen Thema zu. Im folgenden Artikel geht es um die Fehlersuche in CSS: Wie lösen Sie Probleme, wenn Layouts nicht wie erwartet aussehen oder Eigenschaften nicht angewendet werden? Dazu erfahren Sie auch, wie Sie mit den Entwicklerwerkzeugen des Browsers Lösungen finden.

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/Test_your_skills/Images", "Learn_web_development/Core/Styling_basics/Home_color_scheme_search", "Learn_web_development/Core/Styling_basics")}}
