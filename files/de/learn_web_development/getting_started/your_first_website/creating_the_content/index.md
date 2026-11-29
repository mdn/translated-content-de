---
title: "HTML: Inhalte erstellen"
short-title: Inhalte erstellen
slug: Learn_web_development/Getting_started/Your_first_website/Creating_the_content
l10n:
  sourceCommit: 4912184e504098f880380f930d3c159bb2f4456e
---

{{PreviousMenuNext("Learn_web_development/Getting_started/Your_first_website/What_will_your_website_look_like", "Learn_web_development/Getting_started/Your_first_website/Styling_the_content", "Learn_web_development/Getting_started/Your_first_website")}}

HTML (**H**yper**T**ext **M**arkup **L**anguage) ist der Code, mit dem eine Webseite und ihre Inhalte strukturiert werden. Dieser Artikel vermittelt ein grundlegendes Verständnis von HTML und seiner Funktionsweise und zeigt Ihnen, wie Sie die grundlegenden Inhalte für Ihre erste Website erstellen.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        Grundlegende Vertrautheit mit dem Betriebssystem Ihres Computers, der Software, die Sie zum Erstellen einer Website verwenden, und Dateisystemen.
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Zweck und Funktionsweise von HTML.</li>
          <li>Die grundlegenden Bestandteile der HTML-Syntax – öffnende und schließende Tags, Elemente, Attribute, head und body.</li>
          <li>Häufig verwendete HTML-Elemente, darunter Absätze, Überschriften, Bilder, Listen und Links.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Was ist HTML?

HTML ist eine _Auszeichnungssprache_, die aus einer Reihe von **{{Glossary("element", "Elementen")}}** besteht. Mit ihnen werden Textinhalte umschlossen, um ihre Struktur festzulegen und zu bestimmen, wie sie dargestellt werden.

Sehen wir uns ein Beispiel an: Der folgende Inhalt würde auf einer Webseite vollständig in einer Zeile angezeigt, da er keinerlei Struktur hat:

```plain
Instructions for life:
Eat
Sleep
Repeat
```

Wenn wir diesen Inhalt mit den folgenden HTML-Elementen umschließen, können wir aus der einzelnen Zeile einen Absatz ({{htmlelement("p")}}) und drei Aufzählungspunkte ({{htmlelement("li")}}) machen:

```html live-sample___basic-html
<p>Instructions for life:</p>

<ul>
  <li>Eat</li>
  <li>Sleep</li>
  <li>Repeat</li>
</ul>
```

Dieses HTML wird in einem Webbrowser wie folgt dargestellt:

{{EmbedLiveSample("basic-html", "100%", "140px")}}

Neben der Strukturierung von Text hat HTML viele weitere Einsatzmöglichkeiten: Text oder Bilder können mit anderen Webseiten verlinkt, Bilder oder Videos eingebettet und Datentabellen erstellt werden.

> [!NOTE]
> [HTML tags](https://scrimba.com/frontend-path-c0j/~0g?via=mdn) von Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> ist eine interaktive Lektion, in der Sie die HTML-Grundlagen einschließlich Überschriften üben können.

## Ihr erstes HTML-Dokument erstellen

Sehen wir uns an, wie einzelne Elemente zu einer HTML-Seite zusammengesetzt werden. In diesem Abschnitt erstellen Sie eine einfache HTML-Datei und betrachten ihre Bestandteile.

1. Erstellen Sie im Ordner `web-projects` einen weiteren Ordner namens `first-website`.
2. Erstellen Sie in `first-website` eine neue Datei namens `index.html` und fügen Sie den folgenden Code genau wie gezeigt ein:

```html
<!doctype html>
<html lang="en-US">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>My test page</title>
  </head>
  <body>
    <img src="" alt="My test image" />
  </body>
</html>
```

Der Code enthält Folgendes:

- `<!doctype html>`: Der {{Glossary("Doctype", "Doctype")}} ist eine erforderliche Präambel. In den frühen Tagen von HTML (etwa 1991/92) sollten Doctypes auf Regeln verweisen, die eine HTML-Seite einhalten musste, um als gültiges HTML zu gelten. Das konnte eine automatische Fehlerprüfung und andere nützliche Funktionen ermöglichen. Heute bewirken sie allerdings nicht mehr viel und werden im Wesentlichen nur benötigt, damit sich Ihr Dokument korrekt verhält. Mehr müssen Sie darüber vorerst nicht wissen.
- `<html></html>`: Das {{htmlelement("html")}}-Element umschließt den gesamten Inhalt der Seite und wird manchmal als **Wurzelelement** bezeichnet. Es enthält außerdem das {{Glossary("Attribute", "Attribut")}} `lang`, das die Hauptsprache des Dokuments festlegt.
- `<head></head>`: Das {{htmlelement("head")}}-Element dient als Container für alles, was Sie in die HTML-Seite aufnehmen möchten, das aber _nicht_ zum Inhalt gehört, den Besucher Ihrer Seite sehen. Dazu zählen beispielsweise {{Glossary("keyword", "Schlüsselwörter")}} und eine Seitenbeschreibung für Suchergebnisse, {{Glossary("CSS", "CSS")}} zur Gestaltung der Inhalte und Angaben zum Zeichensatz.
- `<meta charset="utf-8">`: Dieses Element legt den Zeichensatz des Dokuments auf {{Glossary("UTF-8", "UTF-8")}} fest. Dieser umfasst die meisten Zeichen der überwiegenden Mehrheit geschriebener Sprachen. Damit kann Ihr Dokument praktisch alle Textinhalte verarbeiten, die Sie einfügen möchten. Es gibt keinen Grund, diese Angabe wegzulassen; sie kann später einige Probleme vermeiden.
- `<meta name="viewport" content="width=device-width">`: Dieses [Viewport-Element](/de/docs/Web/CSS/Guides/CSSOM_view/Viewport_concepts#mobile_viewports) sorgt dafür, dass die Seite in der Breite des Browser-Viewports dargestellt wird. Dadurch wird verhindert, dass mobile Browser Seiten zunächst breiter als den Viewport darstellen und anschließend verkleinern.
- `<title></title>`: Das {{htmlelement("title")}}-Element legt den Titel Ihrer Seite fest. Dieser erscheint im Browser-Tab, in dem die Seite geöffnet ist. Er wird auch verwendet, um die Seite zu beschreiben, wenn Sie ein Lesezeichen dafür anlegen oder sie als Favoriten speichern.
- `<body></body>`: Das {{htmlelement("body")}}-Element enthält _alle_ Inhalte, die Besucher Ihrer Webseite sehen sollen – ob Text, Bilder, Videos, Spiele, abspielbare Audiodateien oder etwas anderes. Im Moment enthält es nur ein einzelnes `<img>`-Element, aber später werden wir weitere Inhalte hinzufügen.

> [!NOTE]
> Die meisten HTML-Elemente bestehen aus einem **öffnenden Tag** (beispielsweise `<body>`), dem Inhalt des Elements und einem **schließenden Tag** (beispielsweise `</body>`). Manche HTML-Elemente haben außerdem **Attribute**, die zusätzliche Einstellungen oder Informationen zum Element enthalten – in unserem Codebeispiel etwa `charset`, `name` und `src`.

## Bilder einbetten

Sehen wir uns nun das {{htmlelement("img")}}-Element an:

```html
<img src="" alt="My test image" />
```

Es bettet an der entsprechenden Stelle ein Bild in unsere Seite ein. Dafür verwendet es das Attribut `src` (source), das den Pfad zur Bilddatei enthält, die wir einbetten möchten.

Wir haben außerdem ein Attribut `alt` (alternative) hinzugefügt. Im [Attribut `alt`](/de/docs/Web/HTML/Reference/Elements/img#authoring_meaningful_alternate_descriptions) geben Sie einen beschreibenden Text für Personen an, die das Bild nicht sehen können. Dafür kann es beispielsweise folgende Gründe geben:

1. Sie haben eine Sehbeeinträchtigung. Menschen mit erheblichen Sehbeeinträchtigungen verwenden häufig Programme namens Screenreader, die ihnen den Alternativtext vorlesen.
2. Ein Fehler verhindert, dass das Bild angezeigt wird. Wenn das Attribut `src` keinen gültigen Pfad zu einem Bild enthält, wird stattdessen der Alternativtext angezeigt:

   ![Die Worte: my test image](alt-text-example.png)

Der Alternativtext sollte genügend Informationen enthalten, damit Leser eine gute Vorstellung davon bekommen, was das Bild vermittelt. In diesem Beispiel ist der aktuelle Text „My test image“ ungeeignet, weil er das Bild nicht beschreibt. Eine deutlich bessere Alternative für unser Firefox-Logo wäre „Das Firefox-Logo: ein flammender Fuchs, der die Erde umschließt.“

> [!NOTE]
> Elemente wie `<img>` haben weder Inhalt noch ein schließendes Tag und werden daher als **leere** (oder **{{Glossary("void_element", "Void-")}}**)Elemente bezeichnet. Manchmal werden sie mit einem **abschließenden Schrägstrich** am Ende ihres einzigen Tags geschrieben (`<img />`); dieser ist jedoch optional.

Sorgen wir nun dafür, dass Ihr Bild angezeigt wird.

1. Erstellen Sie im Ordner `first-website` einen neuen Ordner namens `images` und legen Sie das Bild, das Sie im vorherigen Beispiel ausgewählt haben, darin ab.
2. Tragen Sie im Attribut `src` des Tags `<img>` den Pfad zu Ihrem Bild ein. Es liegt im Ordner `images`, der sich im selben Verzeichnis wie Ihre Datei `index.html` befindet. Der Pfad besteht daher aus `images/` und dem Namen Ihres Bildes. Wenn Ihr Bild beispielsweise `firefox-icon.png` heißt, sieht Ihr Attribut `src` so aus: `src="images/firefox-icon.png"`.
3. Ersetzen Sie den Wert des Attributs `alt` – `My test image` – durch einen Text, der Ihr Bild besser beschreibt.
4. Öffnen Sie Ihre Datei `index.html` in einem Webbrowser. Ihr Bild sollte angezeigt werden. Falls nicht, vergleichen Sie Ihr `<img>`-Element mit unserem Code. Achten Sie darauf, dass keine Bestandteile der Syntax fehlen, etwa die Anführungszeichen, und dass der Dateiname des Bildes stimmt.

Wenn das Bild sehr groß ist und deshalb nicht auf den Bildschirm passt, ist das kein Problem. Wir beheben das im nächsten Artikel.

> [!NOTE]
> Mehr über die Verwendung des Attributs `alt` für Bilder in unterschiedlichen Situationen erfahren Sie in unserem [Tutorial zu barrierefreien Multimedia-Inhalten](/de/docs/Learn_web_development/Core/Accessibility/Multimedia) und in [An alt Decision Tree](https://www.w3.org/WAI/tutorials/images/decision-tree/).

## Text auszeichnen

In diesem Abschnitt lernen Sie einige wichtige HTML-Elemente kennen, mit denen Sie Text auszeichnen können.

> [!NOTE]
> [The basics of semantic HTML](https://scrimba.com/the-frontend-developer-career-path-c0j/~0xid?via=mdn) von Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> ist eine interaktive Lektion, die HTML verständlich erklärt und besonders darauf eingeht, warum der _semantische_ Aspekt wichtig ist.

### Überschriften

Mit Überschriftenelementen können Sie festlegen, dass bestimmte Teile Ihres Inhalts Überschriften oder Zwischenüberschriften sind. So wie ein Buch einen Haupttitel, Kapitelüberschriften und Untertitel hat, kann auch ein HTML-Dokument entsprechend gegliedert sein. HTML bietet sechs Überschriftenebenen, {{htmlelement("Heading_Elements", "&lt;h1&gt;–&lt;h6&gt;")}}, von denen Sie üblicherweise höchstens drei oder vier verwenden:

```html
<!-- 4 heading levels: -->
<h1>My main title</h1>
<h2>My top level heading</h2>
<h3>My subheading</h3>
<h4>My sub-subheading</h4>
```

> [!NOTE]
> Alles, was in HTML zwischen `<!--` und `-->` steht, ist ein **HTML-Kommentar**. Der Browser ignoriert Kommentare beim Darstellen des Codes. Sie sind also nicht auf der Seite sichtbar, sondern nur im Code. Mit HTML-Kommentaren können Sie Anmerkungen zu Ihrem Code oder dessen Logik hinzufügen. Das kann für andere hilfreich sein, die am selben Code arbeiten – oder für Sie selbst, wenn Sie nach sechs Monaten darauf zurückkommen und sich nicht mehr erinnern, was Sie gemacht haben.

Fügen Sie den Titel Ihrer Seite direkt oberhalb Ihres {{htmlelement("img")}}-Elements in die HTML-Seite ein und umschließen Sie ihn mit den Tags `<h1> ... </h1>`. Speichern Sie die Datei und betrachten Sie die Seite in einem Browser, um die Wirkung zu sehen.

### Absätze

{{htmlelement("p")}}-Elemente enthalten Textabsätze. Sie werden sie häufig verwenden, wenn Sie gewöhnliche Textinhalte auszeichnen:

```html
<p>This is a single paragraph</p>
```

Fügen Sie Ihren Beispieltext aus dem vorherigen Artikel in einen oder mehrere Absätze direkt unterhalb Ihres {{htmlelement("img")}}-Elements ein. Speichern Sie die Datei und betrachten Sie Ihre Seite in einem Browser.

### Listen

Viele Inhalte im Web sind Listen, und HTML bietet dafür spezielle Elemente. Zum Auszeichnen einer Liste sind immer mindestens zwei Elemente erforderlich. Die häufigsten Listentypen sind ungeordnete und geordnete Listen:

1. **Ungeordnete Listen** eignen sich für Listen, bei denen die Reihenfolge der Einträge keine Rolle spielt, etwa eine Einkaufsliste. Sie werden von einem {{htmlelement("ul")}}-Element umschlossen.
2. **Geordnete Listen** eignen sich für Listen, bei denen die Reihenfolge der Einträge wichtig ist, etwa die Zubereitungsschritte eines Rezepts. Sie werden von einem {{htmlelement("ol")}}-Element umschlossen.

Jeder Eintrag einer Liste steht in einem {{htmlelement("li")}}-Element (Listeneintrag).

Wenn wir beispielsweise einen Teil des folgenden Absatzes in eine Liste umwandeln möchten:

```html
<p>
  At Mozilla, we're a global community of technologists, thinkers, and builders
  working together…
</p>
```

Können wir das Markup wie folgt ändern:

```html
<p>At Mozilla, we're a global community of</p>

<ul>
  <li>technologists</li>
  <li>thinkers</li>
  <li>builders</li>
</ul>

<p>working together…</p>
```

Versuchen Sie, Ihrer Beispielseite eine geordnete oder ungeordnete Liste hinzuzufügen, und betrachten Sie das Ergebnis in einem Browser.

## Links erstellen

Links sind sehr wichtig – sie machen das Web erst zum Web! Um einen Link hinzuzufügen, benötigen wir ein {{htmlelement("a")}}-Element. Das „a“ steht für „anchor“ (Anker). Gehen Sie wie folgt vor, um Text innerhalb Ihres Absatzes in einen Link umzuwandeln:

1. Wählen Sie einen Text aus. Wir haben „Mozilla Manifesto“ gewählt.
2. Umschließen Sie den Text wie unten gezeigt mit einem {{htmlelement("a")}}-Element:

   ```html
   <a>Mozilla Manifesto</a>
   ```

3. Geben Sie dem {{htmlelement("a")}}-Element wie unten gezeigt ein Attribut `href`:

   ```html
   <a href="">Mozilla Manifesto</a>
   ```

4. Tragen Sie als Wert dieses Attributs die Webadresse ein, auf die der Link verweisen soll:

   ```html
   <a href="https://www.mozilla.org/en-US/about/manifesto/">
     Mozilla Manifesto
   </a>
   ```

Wenn Sie den als _Protokoll_ bezeichneten Teil `https://` oder `http://` am Anfang der Webadresse weglassen, kann das zu unerwarteten Ergebnissen führen. Klicken Sie nach dem Erstellen auf den Link, um zu prüfen, ob er Sie zum gewünschten Ziel führt.

> [!NOTE]
> `href` wirkt als Attributname zunächst vielleicht etwas ungewöhnlich. Es steht für _**h**ypertext **ref**erence_.

Fügen Sie Ihrer Seite jetzt einen Link hinzu, falls Sie das noch nicht getan haben.

## Fazit

Wenn Sie alle Anweisungen in diesem Artikel befolgt haben, sollte Ihre Seite ungefähr so aussehen wie die folgende (Sie können sie auch [hier ansehen](https://mdn.github.io/beginner-html-site/)):

![Screenshot einer Webseite mit einem Firefox-Logo, der Überschrift „Mozilla is cool“ und zwei Absätzen mit Beispieltext](finished-test-page-small.png)

Falls Sie nicht weiterkommen, können Sie Ihre Arbeit jederzeit mit unserem [fertigen Beispielcode](https://github.com/mdn/beginner-html-site/blob/main/index.html) auf GitHub vergleichen.

Wir haben hier nur an der Oberfläche von HTML gekratzt. Im weiteren Verlauf des Kurses erfahren Sie in unserem Kernmodul [Inhalte mit HTML strukturieren](/de/docs/Learn_web_development/Core/Structuring_content) noch viel mehr darüber.

## Siehe auch

- [HTML und CSS lernen](https://scrimba.com/learn-html-and-css-c0p?via=mdn), Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup>
  - : Im Kurs _Learn HTML and CSS_ von [Scrimba](https://scrimba.com?via=mdn) lernen Sie HTML und CSS, indem Sie fünf spannende Projekte erstellen und veröffentlichen. Dazu gibt es unterhaltsame interaktive Lektionen und Aufgaben von erfahrenen Lehrkräften.

{{PreviousMenuNext("Learn_web_development/Getting_started/Your_first_website/What_will_your_website_look_like", "Learn_web_development/Getting_started/Your_first_website/Styling_the_content", "Learn_web_development/Getting_started/Your_first_website")}}
