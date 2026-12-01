---
title: "CSS: Inhalte gestalten"
short-title: Inhalte gestalten
slug: Learn_web_development/Getting_started/Your_first_website/Styling_the_content
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

{{PreviousMenuNext("Learn_web_development/Getting_started/Your_first_website/Creating_the_content", "Learn_web_development/Getting_started/Your_first_website/Adding_interactivity", "Learn_web_development/Getting_started/Your_first_website")}}

CSS (Cascading Style Sheets) ist der Code, mit dem Webinhalte gestaltet werden. Dieser Artikel vermittelt Ihnen ein grundlegendes Verständnis von CSS: wie es funktioniert und wie Sie das Erscheinungsbild der Inhaltsstruktur verbessern können, die Sie im vorherigen Artikel erstellt haben.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        Grundlegende Vertrautheit mit dem Betriebssystem Ihres Computers, der grundlegenden Software, mit der Sie eine Website erstellen werden, und Dateisystemen.
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Zweck und Funktionsweise von CSS.</li>
          <li>Die grundlegenden Bestandteile der CSS-Syntax: Regelsätze, Selektoren, Deklarationen, Eigenschaften und Eigenschaftswerte.</li>
          <li>Häufig verwendete CSS-Funktionen, darunter das Box-Modell, das Ändern von Farben und Schriftarten sowie das Positionieren von HTML-Elementen.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Was ist CSS?

Wie HTML ist CSS keine Programmiersprache. Es ist auch keine Auszeichnungssprache. **CSS ist eine Stylesheet-Sprache.** CSS wird verwendet, um HTML-Elemente zu gestalten: Sie wählen die Elemente aus, die Sie gestalten möchten, und legen Werte für ihre Stileigenschaften fest. Diese bestimmen, wie die Elemente aussehen.

Betrachten wir noch einmal das einfache HTML-Beispiel aus dem Artikel [Inhalte erstellen](/de/docs/Learn_web_development/Getting_started/Your_first_website/Creating_the_content):

```html live-sample___basic-html live-sample___basic-css
<p>Instructions for life:</p>

<ul>
  <li>Eat</li>
  <li>Sleep</li>
  <li>Repeat</li>
</ul>
```

Für sich genommen wird es wie folgt dargestellt:

{{EmbedLiveSample("basic-html", "100%", "140px")}}

Wenn wir CSS hinzufügen, können wir das Aussehen des HTML ändern. Der folgende Codeausschnitt wählt das Element {{htmlelement("p")}} aus und gibt ihm eine andere [Schriftart](/de/docs/Web/CSS/Reference/Properties/font-family) und eine rote Textfarbe über {{cssxref("color")}}. Anschließend wählt er alle {{htmlelement("li")}}-Elemente aus und gibt jedem einen grünlich-gelben {{cssxref("background-color")}}-Wert, einen 1 Pixel breiten, durchgezogenen schwarzen {{cssxref("border")}} und einen 5 Pixel großen [unteren Außenabstand](/de/docs/Web/CSS/Reference/Properties/margin-bottom):

```css live-sample___basic-css
p {
  font-family: sans-serif;
  color: red;
}

li {
  background-color: greenyellow;
  border: 1px solid black;
  margin-bottom: 5px;
}
```

Mit dem auf das HTML angewendeten CSS sieht das Beispiel nun so aus:

{{EmbedLiveSample("basic-css", "100%", "160px")}}

Wie Sie sehen, konnten wir das Aussehen einer schlichten Liste mit nur wenig CSS verändern.

CSS bietet viele weitere Möglichkeiten: von Hintergrundbildern und Farbverläufen über die Steuerung von Typografie und Scrollverhalten bis hin zu Animationen und dem Aufbau vollständiger Webseitenlayouts.

## CSS auf Ihr HTML anwenden

Bei der Verwendung von CSS sollten Sie zunächst sicherstellen, dass es erfolgreich auf Ihr HTML angewendet wird. In diesem Abschnitt fügen wir Ihrer `first-website` ein CSS-**Stylesheet** hinzu und wenden es auf Ihre Seite an.

1. Erstellen Sie in Ihrem Ordner `first-website` einen weiteren neuen Ordner namens `styles`.
2. Fügen Sie mit einem Texteditor das folgende CSS in eine neue Datei ein. Dadurch erhalten Ihre `<p>`-Elemente eine rote Textfarbe. Mit einer solchen einfachen Änderung lässt sich gut prüfen, ob Ihr Stylesheet korrekt auf Ihr HTML angewendet wird.

   ```css
   p {
     color: red;
   }
   ```

3. Speichern Sie die Datei im Ordner `styles` unter dem Dateinamen `style.css`.
4. Öffnen Sie Ihre Datei `index.html`. Fügen Sie die folgende Zeile in den HTML-Head ein (zwischen den Tags {{HTMLElement("head")}} und `</head>`):

   ```html
   <link href="styles/style.css" rel="stylesheet" />
   ```

5. Speichern Sie `index.html` und laden Sie die Datei in Ihrem Browser. Sie sollten ungefähr Folgendes sehen:

![Ein Mozilla-Logo und einige Absätze. Der Absatztext wurde durch unser CSS rot gestaltet.](website-screenshot-styled.png)

Wenn Ihr Absatztext rot ist: Glückwunsch! Ihr CSS funktioniert. Falls nicht, gehen Sie die obigen Schritte noch einmal durch und prüfen Sie sorgfältig, ob Sie jeden Schritt korrekt ausgeführt haben.

## Grundlagen der CSS-Syntax

Im vorherigen CSS-Beispiel wird `p` als **Selektor** bezeichnet: Er wählt die Elemente aus, die gestaltet werden sollen. Konkret wählt `p` alle Absätze im HTML aus. Die Zeile innerhalb der geschweiften Klammern (`{ }`) heißt **Deklaration**. Sie legt einen Wert für eine bestimmte Eigenschaft fest. In diesem Fall ist die **Eigenschaft** `color`, die die Textfarbe der Absätze steuert; der festgelegte **Eigenschaftswert** ist `red`.

Die gesamte Struktur heißt **Regelsatz**. (Der Begriff _Regelsatz_ wird oft einfach als _Regel_ bezeichnet.)

Sehen wir uns einen weiteren Regelsatz an, diesmal mit mehreren Deklarationen:

```css
p {
  color: red;
  width: 500px;
  border: 1px solid black;
}
```

Innerhalb eines Regelsatzes müssen Sie Deklarationen durch Semikolons (`;`) voneinander trennen. Innerhalb jeder Deklaration müssen Sie die Eigenschaft und ihren Wert durch einen Doppelpunkt (`:`) trennen.

Sie können auch mehrere Selektoren, durch Kommas getrennt, in eine Regel aufnehmen, um mehrere Elemente auszuwählen. Zum Beispiel:

```css
p,
.my-class,
#my-id {
  color: red;
}
```

In dieser CSS-Regel haben wir einen **Element**- oder **Typselektor** verwendet, der ein bestimmtes HTML-Element auswählt. Außerdem sind zwei weitere Selektortypen enthalten, die für den Rest dieses Tutorials nicht relevant sind. Wenn Sie wissen möchten, was sie bewirken, lesen Sie unseren Leitfaden zu [grundlegenden Selektoren](/de/docs/Learn_web_development/Core/Styling_basics/Basic_selectors).

> [!NOTE]
> [Schreiben Sie Ihre ersten CSS-Zeilen!](https://scrimba.com/frontend-path-c0j/~015?via=mdn) von Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> bietet eine hilfreiche interaktive Einführung in die CSS-Syntax.

## Den Text verbessern

Kehren wir zu unserem Beispiel zurück und verbessern wir mit CSS das Aussehen des Textes. Wir legen eine neue Schriftart für die Seite fest und ändern einige Texteinstellungen für verschiedene Elemente.

1. Suchen Sie zuerst den [Code von Google Fonts](/de/docs/Learn_web_development/Getting_started/Your_first_website/What_will_your_website_look_like#choosing_a_font), den Sie zuvor gespeichert haben. Falls Sie noch keine Schriftart ausgewählt haben, folgen Sie dem Link und wählen Sie jetzt eine aus.
2. Fügen Sie die {{htmlelement("link")}}-Elemente in den {{HTMLElement("head")}}-Bereich Ihrer `index.html` ein, direkt vor dem schließenden `</head>`-Tag. Sie sollten ungefähr so aussehen:

   ```html
   <link rel="preconnect" href="https://fonts.googleapis.com" />
   <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
   <link
     href="https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100..900;1,100..900&display=swap"
     rel="stylesheet" />
   ```

   Dieser Code verknüpft Ihre Seite mit einem vom Dienst Google Fonts bereitgestellten Stylesheet, das die von Ihnen gewählte Schriftart lädt.

3. Öffnen Sie als Nächstes Ihre Datei `style.css` und löschen Sie die vorhandene Regel. Unsere Absätze sollen nicht mehr rot sein.
4. Fügen Sie die folgenden Zeilen zu `style.css` hinzu:

   ```css
   html {
     /* px means "pixels". The base font size is now 10 pixels high */
     font-size: 10px;
     /* Replace PLACEHOLDER with the font-family property value you got from Google Fonts */
     font-family: PLACEHOLDER;
   }
   ```

   > [!NOTE]
   > Alles, was in CSS zwischen `/*` und `*/` steht, ist ein **CSS-Kommentar** und wird vom Browser ignoriert. Mit CSS-Kommentaren können Sie hilfreiche Anmerkungen zu Ihrem Code oder Ihrer Logik hinzufügen, ohne die Darstellung Ihrer Webseite zu beeinflussen.

5. Ersetzen Sie die Platzhalterzeile für `font-family` durch die `font-family`-Zeile aus Ihrem Google-Fonts-Code, zum Beispiel:

   ```css
   font-family: "Roboto", sans-serif;
   ```

   Mit der Eigenschaft `font-family` legen Sie fest, welche Schriftart oder Schriftarten auf Ihr HTML angewendet werden sollen. Diese Regel definiert eine globale Grundschriftart und Schriftgröße für die gesamte Seite. Alle Elemente innerhalb des {{HTMLElement("html")}}-Elements erben dieselben Werte für `font-size` und `font-family`.

6. Legen wir nun einige Schrift- und Textstile für unsere Elemente [`<h1>`](/de/docs/Web/HTML/Reference/Elements/Heading_Elements), {{htmlelement("li")}} und {{htmlelement("p")}} fest. Wir setzen für jedes Element neue {{cssxref("font-size")}}-Werte. Außerdem zentrieren wir die Überschrift mit {{cssxref("text-align")}} und erhöhen {{cssxref("line-height")}} und {{cssxref("letter-spacing")}} für die Absätze und Listeneinträge, damit der Seiteninhalt besser lesbar wird.

   ```css
   h1 {
     font-size: 60px;
     text-align: center;
   }

   p,
   li {
     font-size: 16px;
     line-height: 2;
     letter-spacing: 1px;
   }
   ```

7. Speichern Sie Ihren Code und laden Sie Ihr HTML in einem Browser. Falls die Seite bereits geöffnet ist, aktualisieren Sie sie. Ihr Zwischenstand sollte ungefähr so aussehen:

   ![Ein Mozilla-Logo und einige Absätze. Eine serifenlose Schriftart wurde festgelegt, Schriftgrößen, Zeilenhöhe und Zeichenabstand wurden angepasst und die Hauptüberschrift wurde zentriert.](website-screenshot-font-small.png)

   > [!NOTE]
   > Probieren Sie verschiedene `px`-Werte aus, bis Sie Schriftgrößen gefunden haben, die Ihnen für die Überschrift und den Fließtext gefallen.

## Bei CSS dreht sich vieles um Boxen

Wenn Sie CSS häufiger verwenden, werden Sie feststellen, dass sich vieles um Boxen dreht. Die meisten HTML-Elemente auf einer Seite können Sie sich als Boxen vorstellen, die über oder neben anderen Boxen liegen. Für diese Boxen können Sie Werte wie Größe, Farbe und Position festlegen. Dieses Konzept wird als [**Box-Modell**](/de/docs/Learn_web_development/Core/Styling_basics/Box_model) bezeichnet.

![Drei ineinanderliegende Boxen. Von außen nach innen sind sie mit margin, border und padding beschriftet.](box-model.png)

Jede Box, die auf Ihrer Seite Platz einnimmt, hat Eigenschaften wie:

- {{cssxref("padding")}}: Der Abstand um den Inhalt. Im vorherigen Beispiel ist das der Abstand um den Absatztext.
- {{cssxref("border")}}: Die durchgezogene Linie unmittelbar außerhalb des Innenabstands.
- {{cssxref("margin")}}: Der Abstand außerhalb des Rahmens.

In diesem Abschnitt verwenden wir außerdem die folgenden Eigenschaften, von denen Sie einige bereits kennen:

- {{cssxref("width")}}: Die Breite eines Elements.
- {{cssxref("background-color")}}: Die Farbe hinter dem Inhalt und dem Innenabstand eines Elements.
- {{cssxref("color")}}: Die Farbe des Inhalts eines Elements (normalerweise Text).
- {{cssxref("text-shadow")}}: Ein Schlagschatten für den Text innerhalb eines Elements.
- {{cssxref("display")}}: Der Darstellungsmodus eines Elements (also im Wesentlichen, wie es auf der Webseite erscheint oder angeordnet wird).

Gehen Sie in jedem der folgenden Abschnitte so vor:

1. Fügen Sie den angegebenen CSS-Code am Ende Ihrer Datei `style.css` ein.
2. Speichern Sie die Datei und aktualisieren Sie Ihren Browser, um zu sehen, wie sich das CSS auf die Darstellung des HTML auswirkt.
3. Lesen Sie die zugehörige Erklärung, um zu verstehen, wie das CSS funktioniert.
4. Wenn Sie experimentierfreudig sind, ändern Sie die Eigenschaftswerte, um Ihre Seite weiter anzupassen.

## Die Seitenfarbe ändern

Fügen Sie Folgendes hinzu:

```css
html {
  background-color: #00539f;
}
```

Diese Regel legt eine Hintergrundfarbe für die gesamte Seite fest. Ändern Sie den Farbcode in die Farbe, die Sie unter [Wie soll Ihre Website aussehen?](/de/docs/Learn_web_development/Getting_started/Your_first_website/What_will_your_website_look_like#choosing_a_theme_color) ausgewählt haben.

## Den Body gestalten

Fügen Sie als Nächstes diese Regel hinzu:

```css
body {
  width: 600px;
  margin: 0 auto;
  background-color: #ff9500;
  padding: 0 20px 20px 20px;
  border: 5px solid black;
}
```

Der obige Code legt neue Werte für mehrere Eigenschaften des {{htmlelement("body")}}-Elements fest. Gehen wir sie Zeile für Zeile durch:

- `width: 600px;`: Dadurch ist der Body immer 600 Pixel breit.
- `margin: 0 auto;`: Wenn Sie für eine Eigenschaft wie `margin` oder `padding` zwei Werte festlegen, gilt der erste Wert für die obere _und_ untere Seite des Elements (hier `0`); der zweite Wert gilt für die linke _und_ rechte Seite. `auto` ist ein spezieller Wert, der den verfügbaren horizontalen Platz gleichmäßig auf links und rechts verteilt.
- `background-color: #FF9500;`: Dadurch wird die Hintergrundfarbe des Elements festgelegt. In unserem Projekt verwenden wir für den Hintergrund von `<body>` ein rötliches Orange als Kontrast zum Dunkelblau des {{htmlelement("html")}}-Elements.
- `padding: 0 20px 20px 20px;`: Dadurch werden vier Werte für den Innenabstand festgelegt. Ziel ist es, etwas Platz um den Inhalt zu schaffen. In diesem Beispiel hat der Body oben keinen Innenabstand und rechts, unten und links jeweils 20 Pixel. Die Werte legen den Innenabstand in der Reihenfolge oben, rechts, unten und links fest.
- `border: 5px solid black;`: Dadurch werden Breite, Stil und Farbe des Rahmens festgelegt. In diesem Fall ist es ein 5 Pixel breiter, durchgezogener schwarzer Rahmen um alle Seiten des Body.

### Ein Exkurs zu Kurzschreibweisen für Eigenschaften

CSS-Eigenschaften, mit deren Werten mehrere Eigenschaften auf einmal festgelegt werden, heißen **Kurzschreibweisen für Eigenschaften**. Beispielsweise entspricht `padding: 0 20px 20px 20px` den folgenden vier Eigenschaften:

```css
padding-top: 0;
padding-right: 20px;
padding-bottom: 20px;
padding-left: 20px;
```

> [!NOTE]
> [Kurzschreibweise für margin und padding](https://scrimba.com/frontend-path-c0j/~0g?via=mdn) von Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> ist eine interaktive Lektion, die die Verwendung dieser Kurzschreibweisen anhand praktischer Beispiele erklärt.

## Die Hauptüberschrift positionieren und gestalten

Fügen Sie nun Folgendes hinzu:

```css
h1 {
  margin: 0;
  padding: 20px 0;
  color: #00539f;
  text-shadow: 3px 3px 1px black;
}
```

Möglicherweise ist Ihnen ein unschöner Abstand am oberen Rand des Body aufgefallen. Er entsteht, weil Browser auf das `<h1>`-Element Standardstile anwenden. Das mag ungünstig erscheinen, soll aber für eine grundlegende Lesbarkeit von Seiten ohne eigene Stile sorgen. Um den Abstand zu entfernen, überschreiben wir den Standardstil des Browsers mit `margin: 0;`.

Anschließend setzen wir den oberen und unteren Innenabstand der Überschrift auf 20 Pixel und geben dem Überschriftentext dieselbe Farbe wie dem HTML-Hintergrund.

Schließlich fügt `text-shadow` dem Textinhalt des Elements einen Schatten hinzu:

- Der erste Pixelwert legt den **horizontalen Versatz** des Schattens zum Text fest: wie weit er seitlich verschoben wird.
- Der zweite Pixelwert legt den **vertikalen Versatz** des Schattens zum Text fest: wie weit er nach unten verschoben wird.
- Der dritte Pixelwert legt den **Unschärferadius** des Schattens fest. Ein größerer Wert erzeugt einen weicheren Schatten.
- Der vierte Wert legt die Grundfarbe des Schattens fest.

## Das Bild zentrieren

Fügen Sie zum Schluss diese Regel ein:

```css
img {
  display: block;
  margin: 0 auto;
  max-width: 100%;
}
```

Nun zentrieren wir das Bild, damit es besser aussieht. Wir können denselben Trick mit `margin: 0 auto` verwenden wie beim Body. Allerdings gibt es Unterschiede, weshalb eine zusätzliche Einstellung nötig ist, damit das CSS funktioniert.

Das {{htmlelement("body")}}-Element ist ein **Blockelement**. Das bedeutet, dass es auf der Seite Platz einnimmt und Außenabstände, Innenabstände sowie andere Box-Eigenschaften annehmen kann. {{htmlelement("img")}}-Elemente (Bilder) sind dagegen **Inline-Elemente**: Standardmäßig verhalten sich ihre Außenabstände nicht wie die von Blockelementen. Damit der Trick mit den automatischen Außenabständen für dieses Bild funktioniert, müssen wir ihm mit `display: block;` das Verhalten eines Blockelements geben.

Abschließend setzen wir die Eigenschaft {{cssxref("max-width")}} auf `100%`. So stellen wir sicher, dass das Bild, falls es breiter als die für den Body festgelegte `width` (600 Pixel) ist, auf `600px` begrenzt wird und nicht darüber hinausreicht.

> [!NOTE]
> Machen Sie sich keine Sorgen, wenn Sie `display: block;`, die Unterschiede zwischen Block- und Inline-Elementen oder `max-width: 100%;` noch nicht vollständig verstehen. Wenn Sie sich weiter mit CSS beschäftigen, werden diese Konzepte klarer.

## Fazit

Wenn Sie alle Anweisungen in diesem Artikel befolgt haben, sollte Ihre Seite ungefähr so aussehen:

![Ein zentriertes Mozilla-Logo sowie eine Überschrift und Absätze. Die Seite ist nun ansprechend gestaltet: mit blauem Hintergrund für die gesamte Seite und orangefarbenem Hintergrund für den zentrierten Hauptinhaltsbereich.](website-screenshot-final.png)

Sie können sich [unsere Version hier ansehen](https://mdn.github.io/beginner-html-site-styled/). Falls Sie nicht weiterkommen, können Sie Ihre Arbeit jederzeit mit unserem [fertigen Beispielcode auf GitHub](https://github.com/mdn/beginner-html-site-styled/blob/main/styles/style.css) vergleichen.

In diesem Artikel haben wir CSS nur oberflächlich behandelt. Später im Kurs erfahren Sie im Kernmodul [Grundlagen der CSS-Gestaltung](/de/docs/Learn_web_development/Core/Styling_basics) noch viel mehr darüber.

## Siehe auch

- [HTML und CSS lernen](https://scrimba.com/learn-html-and-css-c0p?via=mdn), Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup>
  - : Im Kurs _HTML und CSS lernen_ von [Scrimba](https://scrimba.com?via=mdn) lernen Sie HTML und CSS, indem Sie fünf tolle Projekte erstellen und veröffentlichen. Dazu gibt es unterhaltsame interaktive Lektionen und Aufgaben, die von erfahrenen Lehrkräften vermittelt werden.

{{PreviousMenuNext("Learn_web_development/Getting_started/Your_first_website/Creating_the_content", "Learn_web_development/Getting_started/Your_first_website/Adding_interactivity", "Learn_web_development/Getting_started/Your_first_website")}}
