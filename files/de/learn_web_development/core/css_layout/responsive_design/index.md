---
title: Responsives Webdesign
slug: Learn_web_development/Core/CSS_layout/Responsive_Design
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

{{PreviousMenuNext("Learn_web_development/Core/CSS_layout/Fundamental_Layout_Comprehension", "Learn_web_development/Core/CSS_layout/Media_queries", "Learn_web_development/Core/CSS_layout")}}

_Responsives Webdesign_ (RWD) ist ein Gestaltungsansatz, mit dem Webseiten auf allen Bildschirmgrößen und -auflösungen gut dargestellt werden und zugleich gut benutzbar bleiben. So lassen sich Websites für eine Vielzahl von Geräten gestalten. In diesem Artikel lernen Sie einige Techniken kennen, mit denen Sie das erreichen können.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        <a href="/de/docs/Learn_web_development/Core/Structuring_content"
          >Inhalte mit HTML strukturieren</a
        >,
        <a href="/de/docs/Learn_web_development/Core/Styling_basics">Grundlagen der CSS-Gestaltung</a>,
        <a href="/de/docs/Learn_web_development/Core/Text_styling/Fundamentals">Grundlagen der Text- und Schriftgestaltung</a>,
        Vertrautheit mit <a href="/de/docs/Learn_web_development/Core/CSS_layout/Introduction">grundlegenden Konzepten des CSS-Layouts</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Was responsives Design ist: Weblayouts so gestalten, dass sie flexibel sind und bei unterschiedlichen Bildschirmgrößen, Auflösungen usw. gut funktionieren.</li>
          <li>Wie moderne Layout-Werkzeuge wie Grid und Flexbox mit responsivem Design zusammenhängen.</li>
          <li>Die Konzepte hinter dem Einsatz von Media Queries für responsives Design, einschließlich Mobile First und Breakpoints.</li>
          <li>Warum <code>&lt;meta viewport=""&gt;</code> benötigt wird, damit Webdokumente auf Mobilgeräten richtig dargestellt werden.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Vorläufer des responsiven Designs: Webdesign für Mobilgeräte

Bevor responsives Webdesign zum Standardansatz wurde, um Websites auf verschiedenen Gerätetypen nutzbar zu machen, sprachen Webentwickler von Webdesign für Mobilgeräte, mobiler Webentwicklung oder manchmal von mobilfreundlichem Design. Im Wesentlichen verfolgen diese Ansätze dieselben Ziele wie responsives Webdesign: Websites sollen auf Geräten mit unterschiedlichen physischen Eigenschaften wie Bildschirmgröße und Auflösung hinsichtlich Layout, Inhalten (Text und Medien) und Leistung gut funktionieren.

Der Unterschied liegt vor allem in den beteiligten Geräten und den Technologien, mit denen sich Lösungen umsetzen lassen:

- Früher unterschieden wir meist zwischen Desktop- und Mobilgeräten. Heute gibt es viele Gerätetypen, darunter Desktop-Computer, Laptops, Mobiltelefone, Tablets und Uhren. Statt nur einige Bildschirmgrößen zu berücksichtigen, müssen wir Websites vorausschauend für gängige Bildschirmgrößen und Auflösungen sowie für unbekannte Fälle gestalten.
- Früher waren Mobilgeräte hinsichtlich CPU-/GPU-Leistung und verfügbarer Bandbreite eingeschränkt. Manche unterstützten weder CSS noch HTML. Deshalb war es üblich, den Geräte- oder Browsertyp serverseitig zu erkennen und anschließend eine Website auszuliefern, die das Gerät verarbeiten konnte. Mobilgeräte bekamen oft nur eine sehr einfache Darstellung, weil sie nicht mehr bewältigen konnten. Heutige Mobilgeräte können dieselben Technologien wie Desktop-Computer verarbeiten; solche Verfahren sind daher weniger verbreitet.
  - Sie sollten die in diesem Artikel beschriebenen Techniken dennoch einsetzen, um Nutzern von Mobilgeräten eine geeignete Nutzungserfahrung zu bieten. Einschränkungen wie Akkulaufzeit und Bandbreite spielen weiterhin eine Rolle.
  - Auch die Benutzerfreundlichkeit bleibt wichtig. Wer eine Reisewebsite auf dem Mobilgerät besucht, möchte beispielsweise vielleicht nur Flugzeiten und Verspätungen prüfen – und nicht zuerst eine animierte 3D-Weltkugel mit Flugrouten und der Unternehmensgeschichte sehen.
- Moderne Technologien eignen sich wesentlich besser für responsive Darstellungen. Beispielsweise ermöglichen [Technologien für responsive Bilder und Medien](#responsive_imagesmedia) inzwischen, verschiedenen Geräten passende Medien bereitzustellen, ohne auf Verfahren wie die serverseitige Geräteerkennung angewiesen zu sein.

## Einführung in responsives Webdesign

HTML ist grundsätzlich responsiv, also _flexibel_. Wenn Sie eine Webseite erstellen, die nur HTML und kein CSS enthält, und die Fenstergröße ändern, bricht der Browser den Text automatisch so um, dass er in den Viewport passt.

Auch wenn dieses standardmäßige responsive Verhalten zunächst ausreichend erscheinen mag, können lange Textzeilen auf einem breiten Bildschirm schwer lesbar sein. Mit CSS lässt sich das beispielsweise durch schmalere Spalten lösen, die die Zeilenlänge begrenzen. Das kann jedoch neue Probleme verursachen, wenn Nutzer ihr Browserfenster verkleinern oder die Website auf einem Mobilgerät betrachten: Die Spalten werden zusammengedrückt und sind schwieriger zu lesen.

![Ein Layout mit zwei Spalten, die in einem Viewport für Mobilgeräte zusammengedrückt sind.](mdn-rwd-liquid.png)

Eine nicht skalierbare Webseite mit fester Breite funktioniert ebenfalls nicht: Auf schmalen Geräten entstehen Scrollbalken, während auf breiten Bildschirmen zu viel Leerraum bleibt.

Responsives Webdesign, kurz RWD, ist ein Gestaltungsansatz, der die gesamte Bandbreite verfügbarer Geräte und Gerätegrößen berücksichtigt. Inhalte passen sich dabei automatisch an den Bildschirm an – unabhängig davon, ob sie auf einem Tablet, Telefon, Fernseher oder einer Uhr betrachtet werden.

Responsives Webdesign ist keine eigenständige Technologie, sondern ein Ansatz. Der Begriff bezeichnet eine Reihe bewährter Verfahren, mit denen sich ein Layout erstellen lässt, das auf jedes Gerät _reagiert_, auf dem die Inhalte angezeigt werden.

Der Begriff _responsives Design_ wurde [2010 von Ethan Marcotte geprägt](https://alistapart.com/article/responsive-web-design/). Er beschrieb damit den Einsatz flexibler Grids, flexibler Bilder und Media Queries zur Erstellung responsiver Inhalte.

Damals wurde empfohlen, für das Layout CSS `float` zu verwenden und mit Media Queries die Browserbreite abzufragen, um Layouts für verschiedene Breakpoints zu erstellen. Flexible Bilder dürfen die Breite ihres Containers nicht überschreiten; ihre Eigenschaft `max-width` wird auf `100%` gesetzt. Sie werden kleiner, wenn die Spalte, die sie enthält, schmaler wird. Wird die Spalte breiter, wachsen die Bilder jedoch nicht über ihre ursprüngliche Größe hinaus. So passt sich ein Bild seinem Container an, statt über ihn hinauszuragen, wird aber nicht vergrößert und dadurch pixelig, wenn der Container breiter als das Bild ist.

Moderne CSS-Layoutmethoden sind von Natur aus responsiv. Seit der Veröffentlichung von Marcottes Artikel sind zudem zahlreiche Funktionen zur Webplattform hinzugekommen, die das Gestalten responsiver Websites erleichtern.

Im weiteren Verlauf dieses Artikels erfahren Sie, welche Funktionen der Webplattform Sie für eine responsive Website nutzen können.

## Media Queries

Mit [Media Queries](/de/docs/Web/CSS/Guides/Media_queries/Using) können wir Bedingungen prüfen – beispielsweise, ob der Bildschirm eines Nutzers eine bestimmte Breite oder Auflösung überschreitet – und CSS gezielt anwenden, um die Seite passend zu gestalten.

Die folgende Media Query prüft beispielsweise, ob die aktuelle Webseite auf einem Bildschirm und nicht als gedrucktes Dokument angezeigt wird und ob der Viewport mindestens `80rem` breit ist. Die Regel `.container` wird nur angewendet, wenn beide Bedingungen erfüllt sind.

```css
@media screen and (width >= 80rem) {
  .container {
    margin: 1em 2em;
  }
}
```

Sie können mehrere Media Queries in ein Stylesheet aufnehmen und damit Ihr gesamtes Layout oder einzelne Teile an verschiedene Bildschirmgrößen anpassen. Die Punkte, an denen eine Media Query greift und sich das Layout ändert, heißen _Breakpoints_.

Ein verbreiteter Ansatz besteht darin, zunächst ein einfaches einspaltiges Layout für Geräte mit schmalem Bildschirm, etwa Mobiltelefone, zu erstellen. Anschließend wird geprüft, ob der Bildschirm breit genug für ein mehrspaltiges Layout ist. Dieses Vorgehen heißt **Mobile-First-Design**.

Wenn Sie Breakpoints verwenden, empfiehlt es sich, sie in Media Queries mit [relativen Einheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units#relative_length_units) statt anhand der absoluten Abmessungen eines bestimmten Geräts festzulegen.

Für die Gestaltung innerhalb von Media-Query-Blöcken gibt es verschiedene Ansätze. Sie reichen von Media Queries, die Stylesheets über {{htmlelement("link")}} abhängig von der Browserbreite einbinden, bis hin zu Blöcken, die lediglich Werte für den jeweiligen Breakpoint in benutzerdefinierten Eigenschaften speichern.

Media Queries können bei RWD helfen, sind aber keine Voraussetzung. Flexible Grids, relative Einheiten sowie Mindest- und Höchstwerte lassen sich auch ohne Media Queries verwenden.

> [!NOTE]
> Scrimba bietet das Tutorial [Exkurs: Media Queries](https://scrimba.com/frontend-path-c0j/~0j3?via=mdn) <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup>. Es enthält eine interaktive Einführung in Media Queries und eine Aufgabe, mit der Sie Ihr Verständnis der Grundlagen überprüfen können.

## Technologien für responsive Layouts

Responsive Websites beruhen auf flexiblen Grids. Sie müssen daher nicht für jede denkbare Gerätegröße ein pixelgenaues Layout erstellen.

Mit einem flexiblen Grid können Sie eine Eigenschaft ändern oder an der Stelle einen Breakpoint hinzufügen, an der die Inhalte nicht mehr gut aussehen. Damit Textzeilen bei zunehmender Bildschirmgröße nicht unlesbar lang werden, können Sie beispielsweise {{cssxref('columns')}} verwenden. Wenn eine Box bei abnehmender Breite so zusammengedrückt wird, dass nur noch zwei Wörter in jede Zeile passen, können Sie einen Breakpoint setzen.

Mehrere Layoutmethoden – darunter [Flexbox](/de/docs/Learn_web_development/Core/CSS_layout/Flexbox) und [CSS Grid](/de/docs/Learn_web_development/Core/CSS_layout/Grids) – sind standardmäßig responsiv. Sie gehen davon aus, dass Sie ein flexibles Grid erstellen möchten, und erleichtern Ihnen dies.

### Flexbox

In Flexbox werden Flex-Elemente kleiner oder größer. Dabei wird der Platz zwischen den Elementen entsprechend dem verfügbaren Raum in ihrem Container verteilt. Mit den Werten für `flex-grow` und `flex-shrink` legen Sie fest, wie sich die Elemente verhalten sollen, wenn ihnen mehr oder weniger Platz zur Verfügung steht.

Im folgenden Beispiel erhalten die Flex-Elemente jeweils gleich viel Platz im Flex-Container. Dafür wird, wie bereits erläutert, die Kurzschreibweise `flex: 1` verwendet (siehe [Flexbox: Flexible Größenanpassung von Flex-Elementen](/de/docs/Learn_web_development/Core/CSS_layout/Flexbox#flexible_sizing_of_flex_items)).

```css
.container {
  display: flex;
}

.item {
  flex: 1;
}
```

So könnten wir Flexbox zusammen mit einer Media Query für responsives Design verwenden:

```html live-sample___flex-based-rwd
<div class="wrapper">
  <div class="col1">
    <p>
      This layout is responsive. See what happens if you make the browser window
      wider or narrow.
    </p>
  </div>
  <div class="col2">
    <p>
      One November night in the year 1782, so the story runs, two brothers sat
      over their winter fire in the little French town of Annonay, watching the
      grey smoke-wreaths from the hearth curl up the wide chimney. Their names
      were Stephen and Joseph Montgolfier, they were papermakers by trade, and
      were noted as possessing thoughtful minds and a deep interest in all
      scientific knowledge and new discovery.
    </p>
    <p>
      Before that night—a memorable night, as it was to prove—hundreds of
      millions of people had watched the rising smoke-wreaths of their fires
      without drawing any special inspiration from the fact.
    </p>
  </div>
</div>
```

```css hidden live-sample___flex-based-rwd
body {
  font: 1.2em / 1.5 sans-serif;
  margin: 20px;
  padding: 0;
  background-color: #eeeeee;
}
.wrapper {
  max-width: 960px;
  margin: 2em auto;
}

.col1,
.col2 {
  background-color: white;
}
```

```css live-sample___flex-based-rwd
@media screen and (width >= 600px) {
  .wrapper {
    display: flex;
  }

  .col1 {
    flex: 1;
    margin-right: 5%;
  }

  .col2 {
    flex: 2;
  }
}
```

{{EmbedLiveSample("flex-based-rwd", "", "550px")}}

Ändern Sie die Größe Ihres Browserfensters. Das Layout wechselt zwischen einer und zwei Spalten, wenn die Breite im obigen Beispiel den Schwellenwert von `600px` über- oder unterschreitet.

### CSS Grid

Im CSS-Grid-Layout ermöglicht die Einheit `fr`, verfügbaren Platz auf Grid-Tracks zu verteilen. Das nächste Beispiel erstellt einen Grid-Container mit drei Tracks der Größe `1fr`. Dadurch entstehen drei Spalten-Tracks, die jeweils einen gleichen Anteil des verfügbaren Platzes im Container erhalten. Diesen Ansatz haben Sie bereits kennengelernt (zur Wiederholung siehe [Flexible Grids mit der Einheit fr](/de/docs/Learn_web_development/Core/CSS_layout/Grids#flexible_grids_with_the_fr_unit)).

```css
.container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
}
```

So könnten wir ein Grid-Layout zusammen mit einer Media Query für responsives Design verwenden:

```html live-sample___grid-based-rwd
<div class="wrapper">
  <div class="col1">
    <p>
      This layout is responsive. See what happens if you make the browser window
      wider or narrow.
    </p>
  </div>
  <div class="col2">
    <p>
      One November night in the year 1782, so the story runs, two brothers sat
      over their winter fire in the little French town of Annonay, watching the
      grey smoke-wreaths from the hearth curl up the wide chimney. Their names
      were Stephen and Joseph Montgolfier, they were papermakers by trade, and
      were noted as possessing thoughtful minds and a deep interest in all
      scientific knowledge and new discovery.
    </p>
    <p>
      Before that night—a memorable night, as it was to prove—hundreds of
      millions of people had watched the rising smoke-wreaths of their fires
      without drawing any special inspiration from the fact.
    </p>
  </div>
</div>
```

```css hidden live-sample___grid-based-rwd
body {
  font: 1.2em / 1.5 sans-serif;
  margin: 20px;
  padding: 0;
  background-color: #eeeeee;
}
.wrapper {
  max-width: 960px;
  margin: 2em auto;
}

.col1,
.col2 {
  background-color: white;
}
```

```css live-sample___grid-based-rwd
@media screen and (width >= 600px) {
  .wrapper {
    display: grid;
    grid-template-columns: 1fr 2fr;
    column-gap: 5%;
  }
}
```

{{EmbedLiveSample("grid-based-rwd", "", "550px")}}

Ändern Sie erneut die Größe Ihres Browserfensters. Wie im vorherigen Beispiel sollte sich das Layout beim Schwellenwert von `600px` ändern.

## Responsive Bilder und Medien

Damit Medien nie größer als ihr responsiver Container werden, können Sie folgenden Ansatz verwenden:

```css
img,
picture,
video {
  max-width: 100%;
}
```

So werden Medienelemente skaliert, damit sie nicht über ihre Container hinausragen.

> [!NOTE]
> Ein einziges großes Bild zu verwenden und es für kleine Geräte herunterzuskalieren, verschwendet Bandbreite, da ein größeres Bild als nötig heruntergeladen wird. Auch die Darstellung kann darunter leiden: Ein Bild im Querformat sieht auf einem breiten Monitor möglicherweise gut aus, ist auf einem Mobilgerät aber schwer zu erkennen. Dort könnte ein Bild im Hochformat besser geeignet sein. Solche Probleme lassen sich mit dem Element {{htmlelement("picture")}} sowie den Attributen `srcset` und `sizes` von {{htmlelement("img")}} lösen. Diese fortgeschrittenen Funktionen gehen über den Rahmen dieses Kurses hinaus. Eine ausführliche Anleitung finden Sie unter [Responsive Bilder](/de/docs/Web/HTML/Guides/Responsive_images).

Weitere hilfreiche Tipps:

- Verwenden Sie für Bilder auf Ihrer Website stets ein geeignetes Bildformat, etwa PNG oder JPG. Optimieren Sie die Dateigröße mit einem Grafikprogramm, bevor Sie die Bilder auf Ihrer Website einbinden.
- Mit CSS-Funktionen wie [Farbverläufen](/de/docs/Web/CSS/Guides/Images/Using_gradients) und [Schatten](/de/docs/Web/CSS/Reference/Properties/box-shadow) können Sie visuelle Effekte ohne Bilder umsetzen.
- Sie können Media Queries im Attribut `media` von {{htmlelement("source")}}-Elementen verwenden, die in {{htmlelement("video")}}- oder {{htmlelement("audio")}}-Elemente eingebettet sind. So können Sie verschiedenen Geräten passende Video- und Audiodateien bereitstellen (responsive Videos und Audiodateien).

## Responsive Typografie

Responsive Typografie bedeutet, Schriftgrößen mithilfe von Media Queries zu ändern oder Viewport-Einheiten zu verwenden, damit die Schriftgröße den verfügbaren Platz auf dem Bildschirm berücksichtigt.

### Media Queries für responsive Typografie verwenden

In diesem Beispiel soll unsere Überschrift der Ebene 1 die Größe `4rem` erhalten – also viermal so groß sein wie die Basisschriftgröße. Das ist eine sehr große Überschrift! Wir möchten sie nur auf größeren Bildschirmen anzeigen. Deshalb geben wir der Überschrift zunächst die kleinere Größe `2rem` und überschreiben diese anschließend mit einer Media Query, wenn die Bildschirmbreite mindestens `1200px` beträgt.

```css
html {
  font-size: 1em;
}

h1 {
  font-size: 2rem;
}

@media (width >= 1200px) {
  h1 {
    font-size: 4rem;
  }
}
```

Das nächste Beispiel ist eine angepasste Version unseres früheren responsiven Grid-Beispiels. Es enthält eine responsive Überschrift, die nach der beschriebenen Methode gestaltet wurde. Auf Mobilgeräten ist sie kleiner, auf Desktop-Computern größer:

```html live-sample___type-rwd
<div class="wrapper">
  <div class="col1">
    <h1>Watch my size!</h1>
    <p>
      This layout is responsive. See what happens if you make the browser window
      wider or narrow.
    </p>
  </div>
  <div class="col2">
    <p>
      One November night in the year 1782, so the story runs, two brothers sat
      over their winter fire in the little French town of Annonay, watching the
      grey smoke-wreaths from the hearth curl up the wide chimney. Their names
      were Stephen and Joseph Montgolfier, they were papermakers by trade, and
      were noted as possessing thoughtful minds and a deep interest in all
      scientific knowledge and new discovery.
    </p>
    <p>
      Before that night—a memorable night, as it was to prove—hundreds of
      millions of people had watched the rising smoke-wreaths of their fires
      without drawing any special inspiration from the fact.
    </p>
  </div>
</div>
```

```css live-sample___type-rwd
html {
  font-size: 1em;
}

body {
  font:
    1.2em "Helvetica",
    "Arial",
    sans-serif;
  margin: 20px;
  padding: 0;
  background-color: #eeeeee;
}
.wrapper {
  max-width: 960px;
  margin: 2em auto;
}

h1 {
  font-size: 2rem;
  margin: 0;
}

.col1,
.col2 {
  background-color: white;
}

@media screen and (width >= 600px) {
  .wrapper {
    display: grid;
    grid-template-columns: 1fr 2fr;
    column-gap: 5%;
  }

  h1 {
    font-size: 4rem;
  }
}
```

{{EmbedLiveSample("type-rwd", "", "550px")}}

Ändern Sie wie in den vorherigen Beispielen die Breite des Browserfensters. Beachten Sie, dass sich beim Schwellenwert von `600px` nicht nur das Layout, sondern auch die Größe der Überschrift ändert.

Wie dieser Ansatz zur Typografie zeigt, müssen Media Queries nicht auf Änderungen am Seitenlayout beschränkt bleiben. Sie können damit jedes Element anpassen, um es bei anderen Bildschirmgrößen benutzerfreundlicher oder ansprechender zu gestalten.

### Viewport-Einheiten für responsive Typografie verwenden

Mit der Viewport-Einheit `vw` lässt sich responsive Typografie auch ohne Breakpoints in Media Queries umsetzen. `1vw` entspricht einem Prozent der Viewport-Breite. Wenn Sie eine Schriftgröße mit `vw` festlegen, hängt sie daher immer von der Größe des Viewports ab.

```css
h1 {
  font-size: 6vw;
}
```

Das Problem bei diesem Vorgehen ist, dass Nutzer Text, dessen Größe mit der Einheit `vw` festgelegt wurde, nicht vergrößern können, da seine Größe stets an die Viewport-Größe gebunden ist. **Legen Sie Textgrößen daher niemals ausschließlich mit Viewport-Einheiten fest.**

Eine Lösung bietet {{cssxref("calc()")}}. Wenn Sie die Einheit `vw` zu einem Wert mit einer festen Größe, etwa in `em` oder `rem`, addieren, bleibt der Text vergrößerbar. Die Einheit `vw` ergänzt dann im Wesentlichen den vergrößerten Wert:

```css
h1 {
  font-size: calc(1.5rem + 4vw);
}
```

So müssen wir die Schriftgröße der Überschrift nur einmal festlegen, statt sie für Mobilgeräte zu definieren und in Media Queries neu festzulegen. Die Schrift wird dann mit zunehmender Viewport-Größe allmählich größer.

```html live-sample___type-vw
<div class="wrapper">
  <div class="col1">
    <h1>Watch my size!</h1>
    <p>
      This layout is responsive. See what happens if you make the browser window
      wider or narrow.
    </p>
  </div>
  <div class="col2">
    <p>
      One November night in the year 1782, so the story runs, two brothers sat
      over their winter fire in the little French town of Annonay, watching the
      grey smoke-wreaths from the hearth curl up the wide chimney. Their names
      were Stephen and Joseph Montgolfier, they were papermakers by trade, and
      were noted as possessing thoughtful minds and a deep interest in all
      scientific knowledge and new discovery.
    </p>
  </div>
</div>
```

```css live-sample___type-vw
body {
  font: 1.2em / 1.5 sans-serif;
  margin: 20px;
  padding: 0;
  background-color: #eeeeee;
}

.wrapper {
  max-width: 960px;
  margin: 2em auto;
}

h1 {
  font-size: calc(1.5rem + 4vw);
  margin: 0;
}

.col1,
.col2 {
  background-color: white;
}

@media screen and (width >= 600px) {
  .wrapper {
    display: grid;
    grid-template-columns: 1fr 2fr;
    column-gap: 5%;
  }
}
```

{{EmbedLiveSample("type-vw", "", "550px")}}

Ändern Sie wie zuvor die Größe des Browserfensters. Beachten Sie, dass die Überschrift diesmal mit zunehmender Breite _stufenlos_ größer wird.

## Das Viewport-Meta-Tag

Wenn Sie sich den HTML-Quelltext einer responsiven Seite ansehen, finden Sie im `<head>` des Dokuments üblicherweise das folgende {{htmlelement("meta")}}-Tag:

```html
<meta name="viewport" content="width=device-width" />
```

Dieses [`viewport`](/de/docs/Web/HTML/Reference/Elements/meta/name/viewport)-Meta-Tag weist mobile Browser an, die Breite des Viewports auf die Gerätebreite zu setzen. Dadurch wird das Dokument in der von Ihnen vorgesehenen, für Mobilgeräte optimierten Größe angezeigt.

Warum ist das nötig? Weil mobile Browser bei der Breite ihres Viewports häufig einen anderen Wert angeben als die tatsächliche Gerätebreite.

Dieses Meta-Tag entstand, weil die meisten Websites beim Aufkommen der ersten Smartphones nicht für Mobilgeräte optimiert waren. Mobile Browser setzten die Viewport-Breite daher auf 980 Pixel, stellten die Seite in dieser Breite dar und zeigten das Ergebnis als verkleinerte Version des Desktop-Layouts. Nutzer konnten hineinzoomen und die Seite verschieben, um die Bereiche zu sehen, die sie interessierten. Die Darstellung war jedoch unbefriedigend.

Mit `width=device-width` überschreiben Sie den Standardwert eines Mobilgeräts, beispielsweise `width=980px` beim iPhone, mit der tatsächlichen Gerätebreite. Ohne diese Angabe funktioniert Ihr responsives Design mit Breakpoints und Media Queries in mobilen Browsern möglicherweise nicht wie vorgesehen. Angenommen, Ihr Layout für schmale Bildschirme wird bei einer Viewport-Breite von höchstens 480px aktiv, das Gerät meldet aber eine Breite von 980px: In diesem Fall sehen Nutzer das Layout für schmale Bildschirme nicht.

**Fügen Sie das Viewport-Meta-Tag daher _immer_ im head Ihrer Dokumente ein.**

Für das Attribut `content` des Viewport-Meta-Tags gibt es weitere Optionen. Einzelheiten finden Sie in der Referenz zu [`<meta name="viewport">`](/de/docs/Web/HTML/Reference/Elements/meta/name/viewport).

## Zusammenfassung

Responsives Design bezeichnet die Gestaltung einer Website oder Anwendung, die sich an die Umgebung anpasst, in der sie betrachtet wird. Es umfasst verschiedene CSS- und HTML-Funktionen und -Techniken und ist heute im Wesentlichen die übliche Art, Websites zu erstellen. Denken Sie an die Websites, die Sie auf Ihrem Telefon besuchen: Wahrscheinlich begegnet Ihnen nur selten eine einfach verkleinerte Desktop-Version oder eine Seite, auf der Sie seitwärts scrollen müssen, um etwas zu finden. Das liegt daran, dass responsives Design zum Standard im Web geworden ist.

Mit den in diesem Artikel vorgestellten Layoutmethoden ist es außerdem deutlich einfacher geworden, responsive Designs umzusetzen. Wenn Sie heute mit der Webentwicklung beginnen, stehen Ihnen wesentlich mehr Werkzeuge zur Verfügung als zu Beginn des responsiven Designs. Prüfen Sie daher, wie alt die Materialien sind, die Sie verwenden. Historische Artikel sind weiterhin nützlich, aber mit modernen CSS- und HTML-Funktionen lassen sich ansprechende und zweckmäßige Designs viel leichter erstellen – unabhängig davon, mit welchem Gerät Besucher Ihre Website aufrufen.

Als Nächstes sehen wir uns Media Queries genauer an und zeigen, wie Sie damit einige häufige Probleme lösen können.

## Siehe auch

- Arbeiten mit Touchscreen-Geräten:
  - [Touch Events](/de/docs/Web/API/Touch_events) ermöglichen es, Finger- oder Stiftbewegungen auf Touchscreens oder Trackpads zu interpretieren. Damit lassen sich auch komplexe touchbasierte Benutzeroberflächen gut unterstützen.
  - Verwenden Sie die Media Queries [pointer](/de/docs/Web/CSS/Reference/At-rules/@media/pointer) oder [any-pointer](/de/docs/Web/CSS/Reference/At-rules/@media/any-pointer), um auf Geräten mit Touch-Unterstützung anderes CSS zu laden.
- [CSS-Tricks-Leitfaden zu Media Queries](https://css-tricks.com/a-complete-guide-to-css-media-queries/)
- [Der Lernpfad für Frontend-Entwickler](https://scrimba.com/frontend-path-c0j?via=mdn) <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> von Scrimba vermittelt Ihnen mit interaktiven Lektionen und Aufgaben, fachkundigen Lehrkräften und einer unterstützenden Community alles, was Sie für die Frontend-Webentwicklung benötigen. So können Sie ohne Vorkenntnisse beginnen und auf Ihre erste Stelle im Frontend hinarbeiten. Viele Kursbestandteile sind auch einzeln und kostenlos verfügbar, darunter ein Modul zu responsivem Design.

{{PreviousMenuNext("Learn_web_development/Core/CSS_layout/Fundamental_Layout_Comprehension", "Learn_web_development/Core/CSS_layout/Media_queries", "Learn_web_development/Core/CSS_layout")}}
