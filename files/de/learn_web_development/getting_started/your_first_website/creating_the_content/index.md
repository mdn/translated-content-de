---
title: "HTML: Inhalte erstellen"
short-title: Inhalte erstellen
slug: Learn_web_development/Getting_started/Your_first_website/Creating_the_content
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

{{PreviousMenuNext("Learn_web_development/Getting_started/Your_first_website/What_will_your_website_look_like", "Learn_web_development/Getting_started/Your_first_website/Styling_the_content", "Learn_web_development/Getting_started/Your_first_website")}}

HTML (**H**yper**T**ext **M**arkup **L**anguage) ist der Code, mit dem eine Webseite und ihre Inhalte strukturiert werden. Dieser Artikel vermittelt Ihnen ein grundlegendes Verständnis von HTML und seiner Funktionsweise und zeigt Ihnen, wie Sie die grundlegenden Inhalte für Ihre erste Website erstellen.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        Grundlegende Vertrautheit mit dem Betriebssystem Ihres Computers, der grundlegenden Software, mit der Sie eine Website erstellen, und Dateisystemen.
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

HTML ist eine _Auszeichnungssprache_, die aus einer Reihe von **{{Glossary("element", "Elementen")}}** besteht. Mit diesen wird Text umschlossen, um seine Struktur festzulegen und sein Verhalten zu bestimmen.

Sehen wir uns ein Beispiel an: Der folgende Inhalt wird auf einer Webseite vollständig in einer einzigen Zeile angezeigt, weil er nicht strukturiert ist:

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

Dieses HTML wird in einem Webbrowser folgendermaßen dargestellt:

{{EmbedLiveSample("basic-html", "100%", "140px")}}

HTML dient nicht nur der Strukturierung von Text, sondern hat viele weitere Einsatzmöglichkeiten: Text oder Bilder mit anderen Webseiten verlinken, Bilder oder Videos einbetten, Datentabellen erstellen und vieles mehr.

> [!NOTE]
> Scrimbas [HTML-Tags](https://scrimba.com/frontend-path-c0j/~0g?via=mdn) <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> sind eine interaktive Lektion, in der Sie die Grundlagen von HTML, einschließlich Überschriften, üben können.

## Ihr erstes HTML-Dokument erstellen

Sehen wir uns an, wie einzelne Elemente zu einer HTML-Seite kombiniert werden. In diesem Abschnitt erstellen Sie eine einfache HTML-Datei und betrachten ihre Bestandteile.

1. Erstellen Sie innerhalb Ihres Ordners `web-projects` einen weiteren Ordner namens `first-website`.
2. Erstellen Sie innerhalb von `first-website` eine neue Datei namens `index.html` und fügen Sie den folgenden Code genau wie gezeigt in die Datei ein:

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

- `<!doctype html>`: Der {{Glossary("Doctype", "Doctype")}} ist eine erforderliche Präambel. In den Anfangszeiten von HTML (etwa 1991/92) sollten Doctypes auf Regeln verweisen, die eine HTML-Seite erfüllen musste, um als gutes HTML zu gelten. Das konnte beispielsweise eine automatische Fehlerprüfung und andere nützliche Funktionen ermöglichen. Heutzutage erfüllen sie allerdings kaum noch eine Funktion und werden im Wesentlichen nur benötigt, damit sich Ihr Dokument korrekt verhält. Mehr müssen Sie vorerst nicht darüber wissen.
- `<html></html>`: Das {{htmlelement("html")}}-Element umschließt den gesamten Inhalt der Seite und wird manchmal als **Wurzelelement** bezeichnet. Es enthält auch das {{Glossary("Attribute", "Attribut")}} `lang`, das die primäre Sprache des Dokuments festlegt.
- `<head></head>`: Das {{htmlelement("head")}}-Element dient als Container für alles, was Sie in die HTML-Seite aufnehmen möchten, das aber _nicht_ zum Inhalt gehört, den Sie den Besuchern Ihrer Seite anzeigen. Dazu zählen beispielsweise {{Glossary("keyword", "Schlüsselwörter")}} und eine Seitenbeschreibung, die in Suchergebnissen erscheinen sollen, {{Glossary("CSS", "CSS")}} zur Gestaltung der Inhalte sowie Angaben zum Zeichensatz.
- `<meta charset="utf-8">`: Dieses Element legt den Zeichensatz für Ihr Dokument auf {{Glossary("UTF-8", "UTF-8")}} fest, der die meisten Zeichen aus der überwiegenden Mehrheit der Schriftsprachen umfasst. Damit kann Ihr Dokument praktisch alle Textinhalte verarbeiten, die Sie darin verwenden möchten. Es gibt keinen Grund, diese Einstellung nicht vorzunehmen, und sie kann später einige Probleme vermeiden.
- `<meta name="viewport" content="width=device-width">`: Dieses [Viewport-Element](/de/docs/Web/CSS/Guides/CSSOM_view/Viewport_concepts#mobile_viewports) sorgt dafür, dass die Seite in der Breite des Browser-Viewports dargestellt wird. So wird verhindert, dass mobile Browser Seiten breiter als den Viewport darstellen und sie anschließend verkleinern.
- `<title></title>`: Das {{htmlelement("title")}}-Element legt den Titel Ihrer Seite fest. Dieser erscheint im Browser-Tab, in dem die Seite geöffnet ist. Er wird auch zur Beschreibung der Seite verwendet, wenn Sie sie als Lesezeichen oder Favorit speichern.
- `<body></body>`: Das {{htmlelement("body")}}-Element enthält _alle_ Inhalte, die Webnutzern beim Besuch Ihrer Seite angezeigt werden sollen – ob Text, Bilder, Videos, Spiele, abspielbare Audiodateien oder etwas anderes. Im Moment enthält es nur ein einziges `<img>`-Element, aber wir werden später weitere Inhalte hinzufügen.

> [!NOTE]
> Die meisten HTML-Elemente bestehen aus einem **öffnenden Tag** (zum Beispiel `<body>`), gefolgt vom Inhalt des Elements und einem **schließenden Tag** (zum Beispiel `</body>`). Manche HTML-Elemente haben außerdem **Attribute**, die zusätzliche Einstellungen oder Informationen zum Element enthalten – in unserem Codebeispiel etwa `charset`, `name` und `src`.

## Bilder einbetten

Betrachten wir nun das {{htmlelement("img")}}-Element:

```html
<img src="" alt="My test image" />
```

Es bettet an seiner Position ein Bild in unsere Seite ein. Dazu verwendet es das Attribut `src` (source), das den Pfad zur einzubettenden Bilddatei enthält.

Wir haben außerdem ein `alt`-Attribut (alternative) hinzugefügt. Im [`alt`-Attribut](/de/docs/Web/HTML/Reference/Elements/img#authoring_meaningful_alternate_descriptions) geben Sie einen beschreibenden Text für Nutzer an, die das Bild nicht sehen können. Dafür kann es unter anderem folgende Gründe geben:

1. Sie haben eine Sehbeeinträchtigung. Nutzer mit starken Sehbeeinträchtigungen verwenden häufig sogenannte Screenreader, die ihnen den Alternativtext vorlesen.
2. Ein Fehler verhindert, dass das Bild angezeigt wird. Wenn das Attribut `src` keinen gültigen Pfad zu einem Bild enthält, wird stattdessen der Alternativtext angezeigt:

   ![Die Wörter: my test image](alt-text-example.png)

Der Alternativtext sollte den Lesern genügend Informationen geben, damit sie verstehen können, was das Bild vermittelt. In diesem Beispiel ist unser aktueller Text „My test image“ ungeeignet, weil er das Bild nicht beschreibt. Eine deutlich bessere Alternative für unser Firefox-Logo wäre „Das Firefox-Logo: ein flammender Fuchs, der die Erde umschließt.“

> [!NOTE]
> Elemente wie `<img>` haben weder Inhalt noch ein schließendes Tag und werden daher **leere** (oder **{{Glossary("void_element", "Void-")}}**)Elemente genannt. Manchmal werden sie mit einem **abschließenden Schrägstrich** am Ende ihres einzigen Tags geschrieben (`<img />`); dieser ist jedoch optional.

Sorgen wir nun dafür, dass Ihr Bild angezeigt wird.

1. Erstellen Sie im Ordner `first-website` einen neuen Ordner namens `images` und legen Sie das Bild, das Sie im vorherigen Beispiel ausgewählt haben, darin ab.
2. Geben Sie im Wert des Attributs `src` des `<img>`-Tags den Pfad zu Ihrem Bild an. Das Bild befindet sich im Ordner `images`, der im selben Verzeichnis wie Ihre Datei `index.html` liegt. Der Pfad besteht daher aus `images/` und dem Namen Ihres Bildes. Wenn Ihr Bild beispielsweise `firefox-icon.png` heißt, sieht das Attribut so aus: `src="images/firefox-icon.png"`.
3. Ersetzen Sie den Wert des Attributs `alt` – `My test image` – durch einen Text, der Ihr Bild besser beschreibt.
4. Öffnen Sie Ihre Datei `index.html` in einem Webbrowser. Ihr Bild sollte nun angezeigt werden. Falls nicht, vergleichen Sie Ihr `<img>`-Element mit unserem Code und prüfen Sie, ob Teile der Syntax fehlen, beispielsweise Anführungszeichen. Vergewissern Sie sich auch, dass der Dateiname des Bildes stimmt.

Wenn das Bild sehr groß ist und deshalb nicht auf den Bildschirm passt, machen Sie sich keine Sorgen. Wir beheben dieses Problem im nächsten Artikel.

> [!NOTE]
> Mehr über die Verwendung des Attributs `alt` für Bilder in verschiedenen Situationen erfahren Sie in unserem [Tutorial zu barrierefreien Multimedia-Inhalten](/de/docs/Learn_web_development/Core/Accessibility/Multimedia) und im [Entscheidungsbaum für Alternativtexte](https://www.w3.org/WAI/tutorials/images/decision-tree/).

## Text auszeichnen

In diesem Abschnitt lernen Sie einige wichtige HTML-Elemente kennen, mit denen Sie Text auszeichnen können.

> [!NOTE]
> Scrimbas [Grundlagen von semantischem HTML](https://scrimba.com/frontend-path-c0j/~0xid?via=mdn) <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> sind eine interaktive Lektion, die HTML anschaulich erklärt und besonders darauf eingeht, warum der _semantische_ Aspekt wichtig ist.

### Überschriften

Mit Überschriftenelementen kennzeichnen Sie bestimmte Teile Ihres Inhalts als Überschriften oder Unterüberschriften. So wie ein Buch einen Haupttitel, Kapitelüberschriften und Untertitel hat, kann auch ein HTML-Dokument verschiedene Überschriften haben. HTML bietet sechs Überschriftenebenen, {{htmlelement("Heading_Elements", "&lt;h1&gt;–&lt;h6&gt;")}}, von denen Sie üblicherweise höchstens drei bis vier verwenden:

```html
<!-- 4 heading levels: -->
<h1>My main title</h1>
<h2>My top level heading</h2>
<h3>My subheading</h3>
<h4>My sub-subheading</h4>
```

> [!NOTE]
> Alles, was in HTML zwischen `<!--` und `-->` steht, ist ein **HTML-Kommentar**. Der Browser ignoriert Kommentare beim Darstellen des Codes. Sie sind also nicht auf der Seite sichtbar, sondern nur im Code. Mit HTML-Kommentaren können Sie Anmerkungen zu Ihrem Code oder Ihrer Vorgehensweise hinzufügen. Das kann für andere Personen nützlich sein, die am selben Code arbeiten – oder für Sie selbst, wenn Sie nach sechs Monaten darauf zurückkommen und sich nicht mehr erinnern, was Sie getan haben.

Fügen Sie den Titel Ihrer Seite direkt über Ihrem {{htmlelement("img")}}-Element in die HTML-Seite ein und umschließen Sie ihn mit `<h1> ... </h1>`-Tags. Speichern Sie die Datei und öffnen Sie sie in einem Browser, um das Ergebnis zu sehen.

### Absätze

Absatzelemente {{htmlelement("p")}} enthalten Textabsätze. Sie werden sie häufig verwenden, wenn Sie gewöhnliche Textinhalte auszeichnen:

```html
<p>This is a single paragraph</p>
```

Fügen Sie Ihren Beispieltext aus dem vorherigen Artikel in einem oder mehreren Absätzen direkt unter Ihrem {{htmlelement("img")}}-Element ein. Speichern Sie die Datei und sehen Sie sich Ihre Seite in einem Browser an.

### Listen

Viele Inhalte im Web sind Listen, und HTML bietet dafür spezielle Elemente. Zum Auszeichnen einer Liste werden immer mindestens zwei Elemente benötigt. Die häufigsten Listentypen sind ungeordnete und geordnete Listen:

1. **Ungeordnete Listen** eignen sich für Listen, bei denen die Reihenfolge der Einträge keine Rolle spielt, etwa eine Einkaufsliste. Sie werden von einem {{htmlelement("ul")}}-Element umschlossen.
2. **Geordnete Listen** eignen sich für Listen, bei denen die Reihenfolge der Einträge wichtig ist, etwa die Kochanweisungen in einem Rezept. Sie werden von einem {{htmlelement("ol")}}-Element umschlossen.

Jeder Listeneintrag wird in ein {{htmlelement("li")}}-Element (list item) gesetzt.

Wenn wir beispielsweise einen Teil des folgenden Absatzfragments in eine Liste umwandeln möchten:

```html
<p>
  At Mozilla, we're a global community of technologists, thinkers, and builders
  working together…
</p>
```

Könnten wir die Auszeichnung folgendermaßen ändern:

```html
<p>At Mozilla, we're a global community of</p>

<ul>
  <li>technologists</li>
  <li>thinkers</li>
  <li>builders</li>
</ul>

<p>working together…</p>
```

Versuchen Sie, Ihrer Beispielseite eine geordnete oder ungeordnete Liste hinzuzufügen, und sehen Sie sich das Ergebnis in einem Browser an.

## Links erstellen

Links sind sehr wichtig – sie machen das Web erst zum Web! Um einen Link hinzuzufügen, verwenden wir ein {{htmlelement("a")}}-Element. Das „a“ steht für „anchor“. Um Text in Ihrem Absatz in einen Link umzuwandeln, gehen Sie folgendermaßen vor:

1. Wählen Sie einen Text aus. Wir haben „Mozilla Manifesto“ gewählt.
2. Umschließen Sie den Text wie unten gezeigt mit einem {{htmlelement("a")}}-Element:

   ```html
   <a>Mozilla Manifesto</a>
   ```

3. Geben Sie dem {{htmlelement("a")}}-Element wie unten gezeigt ein `href`-Attribut:

   ```html
   <a href="">Mozilla Manifesto</a>
   ```

4. Tragen Sie als Wert dieses Attributs die Webadresse ein, auf die der Link verweisen soll:

   ```html
   <a href="https://www.mozilla.org/en-US/about/manifesto/">
     Mozilla Manifesto
   </a>
   ```

Wenn Sie den als _Protokoll_ bezeichneten Teil `https://` oder `http://` am Anfang der Webadresse weglassen, können unerwartete Ergebnisse auftreten. Klicken Sie auf den fertigen Link, um sicherzustellen, dass er zum gewünschten Ziel führt.

> [!NOTE]
> `href` mag zunächst wie ein etwas ungewöhnlicher Attributname wirken. Es steht für _**h**ypertext **ref**erence_.

Fügen Sie Ihrer Seite jetzt einen Link hinzu, falls Sie das noch nicht getan haben.

## Fazit

Wenn Sie alle Anweisungen in diesem Artikel befolgt haben, sollte Ihre Seite wie die unten gezeigte aussehen (Sie können sie auch [hier ansehen](https://mdn.github.io/beginner-html-site/)):

![Screenshot einer Webseite mit einem Firefox-Logo, der Überschrift „Mozilla is cool“ und zwei Absätzen mit Beispieltext](finished-test-page-small.png)

Wenn Sie nicht weiterkommen, können Sie Ihre Arbeit jederzeit mit unserem [fertigen Beispielcode](https://github.com/mdn/beginner-html-site/blob/main/index.html) auf GitHub vergleichen.

Wir haben hier nur an der Oberfläche von HTML gekratzt. Im weiteren Verlauf des Kurses erfahren Sie im Kernmodul [Inhalte mit HTML strukturieren](/de/docs/Learn_web_development/Core/Structuring_content) noch viel mehr darüber.

## Siehe auch

- [HTML und CSS lernen](https://scrimba.com/learn-html-and-css-c0p?via=mdn), Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup>
  - : Im Kurs _HTML und CSS lernen_ von [Scrimba](https://scrimba.com?via=mdn) lernen Sie HTML und CSS, indem Sie fünf spannende Projekte erstellen und veröffentlichen. Dabei begleiten Sie unterhaltsame interaktive Lektionen und Aufgaben von erfahrenen Lehrkräften.

{{PreviousMenuNext("Learn_web_development/Getting_started/Your_first_website/What_will_your_website_look_like", "Learn_web_development/Getting_started/Your_first_website/Styling_the_content", "Learn_web_development/Getting_started/Your_first_website")}}
