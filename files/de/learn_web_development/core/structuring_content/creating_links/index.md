---
title: Links erstellen
slug: Learn_web_development/Core/Structuring_content/Creating_links
l10n:
  sourceCommit: 72b6fc7cba022cba6453c42e5d166bdb5fde6591
---

{{PreviousMenuNext("Learn_web_development/Core/Structuring_content/Structuring_documents", "Learn_web_development/Core/Structuring_content/Test_your_skills/Links", "Learn_web_development/Core/Structuring_content")}}

Links (auch Hyperlinks genannt) sind sehr wichtig – sie machen das Web erst zu einem _Netz_.
Dieser Artikel zeigt die Syntax zum Erstellen von Links und erläutert bewährte Vorgehensweisen.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        Grundkenntnisse in HTML, wie sie unter
        <a href="/de/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax"
          >Grundlegende HTML-Syntax</a
        > vermittelt werden. Textsemantik, etwa
        <a href="/de/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs"
          >Überschriften und Absätze</a
        > sowie
        <a href="/de/docs/Learn_web_development/Core/Structuring_content/Lists"
          >Listen</a
        >.
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Verstehen, warum Links das grundlegende Merkmal des Webs sind. Ohne Links gibt es kein Web.</li>
          <li>Das Attribut <code>href</code>.</li>
          <li>Absolute und relative Pfade und wann sie verwendet werden.</li>
          <li>Die Pfadsyntax im Detail – Schrägstriche, ein einzelner Punkt und zwei Punkte.</li>
          <li>Inline-Links und Links auf Blockebene.</li>
          <li>Die Vorteile aussagekräftiger Linktexte verstehen, etwa eine bessere Zugänglichkeit für Personen, die Screenreader verwenden, und mögliche positive Auswirkungen auf die Suchmaschinenoptimierung (SEO).</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Was ist ein Hyperlink?

Hyperlinks sind Bestandteile eines HTML-Dokuments, die den Browser beim Anklicken oder anderweitigen Aktivieren zu anderen Dokumenten oder Ressourcen führen – manchmal auch zu bestimmten Stellen innerhalb eines Dokuments.
Hyperlinks gehören zu den bedeutendsten Neuerungen des Webs.
Es gibt sie seit den Anfängen des Webs, und sie machen das Web erst zu einem _Netz_.
Jede Ressource im Web hat eine Adresse, eine sogenannte {{Glossary("URL", "URL")}} (Uniform Resource Locator), auf die Hyperlinks verweisen.

> [!NOTE]
> Eine URL kann auf HTML-Dateien, Textdateien, Bilder, Textdokumente, Video- und Audiodateien oder andere Ressourcen im Web verweisen.
> Wenn der Webbrowser nicht weiß, wie er eine Datei anzeigen oder verarbeiten soll, fragt er Sie, ob Sie die Datei öffnen möchten (in diesem Fall übernimmt eine geeignete auf dem Gerät installierte Anwendung diese Aufgabe) oder ob Sie sie herunterladen möchten (um sich später damit zu befassen).

Die Startseite der BBC enthält beispielsweise viele Links, die nicht nur zu verschiedenen Nachrichtenartikeln führen, sondern auch zu anderen Bereichen der Website (Navigation), zu Anmelde- und Registrierungsseiten (Benutzerfunktionen) und zu weiteren Zielen.

![Startseite von bbc.co.uk mit vielen Nachrichtenmeldungen und einem Navigationsmenü](updated-bbc-website.png)

## Aufbau eines Links

Ein einfacher Link entsteht, indem Sie Text oder andere Inhalte in ein {{htmlelement("a")}}-Element einschließen und das Attribut [`href`](/de/docs/Web/HTML/Reference/Elements/a#href) verwenden. Dieses Attribut wird auch als **Hypertext-Referenz** oder **Ziel** bezeichnet und enthält die Webadresse.

```html
<p>
  I'm creating a link to
  <a href="https://www.mozilla.org/en-US/">the Mozilla homepage</a>.
</p>
```

Das ergibt folgendes Ergebnis:

Ich erstelle einen Link zur [Mozilla-Startseite](https://www.mozilla.org/en-US/).

> [!NOTE]
> Das Scrim [Anchor tags](https://scrimba.com/learn-html-and-css-c0p/~0a?via=mdn) von Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> zeigt interaktiv, wie Sie mit HTML Links erstellen, und bietet eine Übung, in der Sie selbst Links erstellen können.

### Links auf Blockebene

Wie bereits erwähnt, lässt sich fast jeder Inhalt in einen Link verwandeln, sogar {{Glossary("Block/CSS", "Elemente auf Blockebene")}}.
Wenn Sie eine Überschrift zu einem Link machen möchten, schließen Sie das Überschriftenelement wie im folgenden Codeausschnitt in ein Anchor-Element (`<a>`) ein:

```html
<a href="https://developer.mozilla.org/en-US/">
  <h1>MDN Web Docs</h1>
</a>
<p>
  Documenting web technologies, including CSS, HTML, and JavaScript, since 2005.
</p>
```

Dadurch wird die Überschrift zu einem Link:
{{EmbedLiveSample('Block level links', '100%', 150)}}

### Bilder als Links

Um ein Bild in einen Link umzuwandeln, schließen Sie das {{htmlelement("img")}}-Element in ein {{htmlelement("a")}}-Element ein. Das folgende Beispiel verwendet einen relativen Pfad, um auf eine lokal gespeicherte SVG-Bilddatei zu verweisen.

```css hidden
img {
  height: 100px;
  width: 150px;
  border: 1px solid gray;
}
```

```html
<a href="https://developer.mozilla.org/en-US/">
  <img src="mdn_logo.svg" alt="MDN Web Docs" />
</a>
```

Dadurch wird das MDN-Logo zu einem Link:
{{EmbedLiveSample('Image links', '100%', 150)}}

> [!NOTE]
> Mehr über die Verwendung von Bildern im Web erfahren Sie in einem späteren Artikel.

### Zusätzliche Informationen mit dem title-Attribut hinzufügen

Sie können Ihren Links auch ein `title`-Attribut hinzufügen.
Es enthält zusätzliche Informationen über den Link, beispielsweise welche Informationen die verlinkte Seite bietet oder was auf der Website zu beachten ist.

```html
<p>
  I'm creating a link to
  <a
    href="https://www.mozilla.org/en-US/"
    title="The best place to find more information about Mozilla's mission and how to contribute">
    the Mozilla homepage</a
  >.
</p>
```

Das ergibt folgendes Ergebnis. Wenn Sie den Mauszeiger über den Link bewegen, wird der Titel als Tooltip angezeigt:

{{EmbedLiveSample('Adding supporting information with the title attribute', '100%', 150)}}

> [!NOTE]
> Der Titel eines Links wird nur angezeigt, wenn der Mauszeiger darüber bewegt wird. Personen, die Webseiten mit der Tastatur oder einem Touchscreen bedienen, können daher nur schwer auf diese Informationen zugreifen.
> Wenn die Informationen im Titel für die Benutzbarkeit der Seite wichtig sind, sollten Sie sie so bereitstellen, dass sie für alle zugänglich sind – beispielsweise als normalen Text.

### Eigene Beispiellinks erstellen

Jetzt sind Sie an der Reihe!

1. Klicken Sie im folgenden Codeblock auf **„Play“**, um das Beispiel im MDN Playground zu bearbeiten. Alternativ können Sie eine Kopie unserer [Vorlage für den Einstieg](https://github.com/mdn/learning-area/blob/main/html/introduction-to-html/getting-started/index.html) erstellen und den folgenden Code dort einfügen.
2. Verlinken Sie die Texte „Red squirrel“ und „Eastern gray squirrel“ mit Wikipedia-Seiten, die die jeweilige Tierart beschreiben. Geben Sie jedem Link ein `title`-Attribut mit dem wissenschaftlichen Namen der Art.
3. Verlinken Sie den Text „Wikipedia Squirrel page“ mit der Hauptseite von Wikipedia über Eichhörnchen.

Falls Sie einen Fehler machen, können Sie Ihre Änderungen im MDN Playground mit der Schaltfläche _Reset_ zurücksetzen. Wenn Sie nicht weiterkommen, finden Sie die Lösung unterhalb des Codeblocks.

```html live-sample___links-1
<h1>Squirrels</h1>

<p>
  Squirrels are commonly thought of as tree-dwelling mammals, but the squirrel
  family extends far beyond that to include ground-dwelling rodents such as
  chipmunks and prairie dogs, and flying squirrels.
</p>

<p>Two of the most common and best-known squirrel species are the:</p>

<ul>
  <li>Red squirrel</li>
  <li>Eastern gray squirrel</li>
</ul>

<p>
  For a good starting point on squirrel information, see the Wikipedia Squirrel
  page.
</p>
```

{{ EmbedLiveSample('links-1', "100%", 280) }}

<details>
<summary>Klicken Sie hier, um die Lösung anzuzeigen</summary>

Ihr fertiger HTML-Code sollte so aussehen:

```html
<h1>Squirrels</h1>

<p>
  Squirrels are commonly thought of as tree-dwelling mammals, but the squirrel
  family extends far beyond that to include ground-dwelling rodents such as
  chipmunks and prairie dogs, and flying squirrels.
</p>

<p>Two of the most common and best-known squirrel species are the:</p>

<ul>
  <li>
    <a
      href="https://en.wikipedia.org/wiki/Red_squirrel"
      title="Sciurus vulgaris">
      Red squirrel
    </a>
  </li>
  <li>
    <a
      href="https://en.wikipedia.org/wiki/Eastern_gray_squirrel"
      title="Sciurus carolinensis">
      Eastern gray squirrel
    </a>
  </li>
</ul>

<p>
  For a good starting point on squirrel information, see the
  <a href="https://en.wikipedia.org/wiki/Squirrel">Wikipedia Squirrel page</a>.
</p>
```

</details>

## Eine kurze Einführung in URLs und Pfade

Linkziele sind URLs. Eine URL (Uniform Resource Locator) ist eine Zeichenfolge, die angibt, wo sich etwas im Web befindet. Die englischsprachige Startseite von Mozilla befindet sich beispielsweise unter `https://www.mozilla.org/en-US/`.

Ein [Webserver](/de/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_web_server) empfängt Anfragen nach URLs und antwortet mit der entsprechenden Ressource. Die meisten Ressourcen sind als Dateien im Dateisystem des Servers gespeichert. Deshalb ähneln ihre URLs häufig Dateipfaden.

> [!NOTE]
> Dateipfade und URLs sind nicht dasselbe. Um das Verständnis zu erleichtern, behandeln wir sie vorerst jedoch so, als wären sie gleich. Die Unterschiede erläutern wir im Abschnitt [Wie werden URLs in Dateipfade übersetzt?](#how_do_urls_translate_into_file_paths).

Sehen wir uns als Beispiel eine Verzeichnisstruktur auf einem Server an:

![Eine einfache Verzeichnisstruktur. Das übergeordnete Verzeichnis heißt creating-hyperlinks und enthält die Dateien index.html und contacts.html sowie die Verzeichnisse projects und pdfs. Diese enthalten eine index.html-Datei beziehungsweise die Datei project-brief.pdf.](simple-directory.png)

Das **Stammverzeichnis** dieser Verzeichnisstruktur heißt `creating-hyperlinks`. Wenn Sie lokal an einer Website arbeiten, haben Sie ein Verzeichnis, das die gesamte Website enthält. Im **Stammverzeichnis** liegen eine Datei `index.html` und eine Datei `contacts.html`. Auf einer echten Website wäre `index.html` die Startseite oder Landingpage – also eine Webseite, die als Einstiegspunkt für eine Website oder einen bestimmten Bereich dient.

In unserem Stammverzeichnis liegen außerdem zwei Verzeichnisse: `pdfs` und `projects`. Sie enthalten jeweils eine Datei: ein PDF (`project-brief.pdf`) beziehungsweise eine `index.html`-Datei. Beachten Sie, dass ein Projekt mehrere `index.html`-Dateien enthalten kann, solange sie an unterschiedlichen Stellen im Dateisystem liegen. Die zweite `index.html` könnte beispielsweise die zentrale Einstiegsseite für projektbezogene Informationen sein.

Anhand einiger Links zwischen den Dateien dieser Verzeichnisstruktur sehen wir uns nun verschiedene Arten von Pfaden an.

### Dasselbe Verzeichnis

Wenn Sie in der `index.html` im Stammverzeichnis einen Link auf `contacts.html` einfügen möchten, reicht als Pfad der Dateiname aus: Die Zieldatei liegt im selben Verzeichnis wie die aktuelle Datei. Die entsprechende URL lautet `contacts.html`:

```html
<p>
  Want to contact a specific staff member? Find details on our
  <a href="contacts.html">contacts page</a>.
</p>
```

Sie können einen Pfad zu einer Datei im selben Verzeichnis auch mit einem einzelnen Punkt und einem Schrägstrich beginnen: `./`. Das folgende Beispiel entspricht dem vorherigen. Manche verwenden `./` dennoch gern, weil sie den Pfad dadurch eindeutiger finden:

```html
<p>
  Want to contact a specific staff member? Find details on our
  <a href="./contacts.html">contacts page</a>.
</p>
```

> [!NOTE]
> In manchen Fällen macht es einen Unterschied, ob Ihr Pfad `./` enthält, beispielsweise bei Pfaden für den Import von [JavaScript-Modulen](/de/docs/Web/JavaScript/Guide/Modules). Bei Links in statischem HTML und CSS müssen Sie sich darüber jedoch keine Gedanken machen.

### In Unterverzeichnisse wechseln

Wenn Sie in der `index.html` im Stammverzeichnis einen Link auf `projects/index.html` einfügen möchten, müssen Sie zunächst in das Verzeichnis `projects` wechseln und dann die Zieldatei angeben. Dazu schreiben Sie den Verzeichnisnamen, gefolgt von einem Schrägstrich und dem Dateinamen. Die URL lautet `projects/index.html`:

```html
<p>Visit my <a href="projects/index.html">project homepage</a>.</p>
```

### In übergeordnete Verzeichnisse zurückwechseln

Wenn Sie in `projects/index.html` einen Link auf `pdfs/project-brief.pdf` einfügen möchten, müssen Sie zunächst eine Verzeichnisebene nach oben und dann in das Verzeichnis `pdfs` wechseln. Für den Wechsel nach oben verwenden Sie zwei Punkte – `..`. Die URL lautet also `../pdfs/project-brief.pdf`:

```html
<p>A link to my <a href="../pdfs/project-brief.pdf">project brief</a>.</p>
```

> [!NOTE]
> Bei Bedarf können Sie diese Bestandteile zu komplexeren Pfaden kombinieren, beispielsweise `../../../complex/path/to/my/file.html`.

### Relativ zum Stammverzeichnis verlinken

Die bisherigen URLs funktionieren. Beachten Sie jedoch, dass der Link nicht mehr funktioniert, wenn Sie entweder die verlinkende Datei oder die Zieldatei an einen anderen Ort verschieben.

Um auf einen festen Ort zu verlinken, ohne dass der Link durch das Verschieben der verlinkenden Datei ungültig wird, setzen Sie einen einzelnen Schrägstrich an den Anfang des Pfads. Er gibt an, dass der Pfad im Stammverzeichnis der Website beginnt. Der vorherige Link in `projects/index.html` ließe sich beispielsweise so umschreiben:

```html
<p>A link to my <a href="/pdfs/project-brief.pdf">project brief</a>.</p>
```

Der Pfad beginnt nun immer im Stammverzeichnis (`creating-hyperlinks`), führt in das Verzeichnis `pdfs` und verweist dort auf die Datei `project-brief.pdf`. Er funktioniert weiterhin, wenn Sie die verlinkende Datei an einen anderen Ort verschieben, beispielsweise nach `a/b/c/d/e/index.html`.

Wenn Sie dagegen die verlinkte Datei `project-brief.pdf` verschieben, funktioniert der Link nicht mehr.

Im Web begegnen Ihnen häufig die Begriffe **absoluter Pfad** und **relativer Pfad**.

- Absoluter Pfad: Verweist auf einen Ort, der durch seine feste Position auf Ihrer Website (oder anderswo im Web) bestimmt wird. Beispielsweise können Sie mit einem Schrägstrich am Anfang des Pfads einen Link erstellen, der immer auf denselben Ort relativ zum Stammverzeichnis der Website verweist: `/pdfs/project-brief.pdf`.
- Relativer Pfad: Verweist auf einen Ort _relativ_ zu der Datei, die den Link enthält. Im vorherigen Beispiel haben wir mit `projects/index.html` einen relativen Link zwischen der aktuellen Datei und einer Datei namens `index.html` im Unterverzeichnis `projects` erstellt. Wenn Sie die aktuelle Datei verschieben, bleibt der Pfad relativ zu dieser Datei, verweist dann aber auf einen anderen absoluten Ort.

Diese Begriffe werden nicht immer einheitlich verwendet. Beispielsweise ist `/pdfs/project-brief.pdf` in Bezug auf den Ort der aktuellen Datei absolut, in Bezug auf den [Domainnamen](/de/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_domain_name) jedoch relativ. Eine URL mit dem vollständigen Domainnamen, etwa `https://example.com/pdfs/project-brief.pdf`, ist in Bezug auf das gesamte Web absolut.

### Mit vollständigen URLs verlinken

Sie können als Pfad eine vollständige URL angeben. Sie verweist immer auf denselben Ort im Web, unabhängig davon, wo Sie sie verwenden. Zum Beispiel:

```html
<a href="https://www.example.com/projects/">projects</a>
```

Dieser Link verweist immer auf `https://www.example.com/projects/`, auch wenn Ihre Website auf eine andere Domain umzieht.

### Interne und externe Links

Verweist ein Link auf eine Ressource auf _Ihrer_ Website, heißt er **interner Link**. Verweist er auf eine Ressource auf einer _anderen_ Website, heißt er **externer Link**.

Für einen externen Link müssen Sie immer die vollständige URL als Pfad angeben, beispielsweise:

```html
<a href="https://www.some-other-site.com">projects</a>
```

Mit einem Pfad wie `/pdfs/project-brief.pdf` oder `projects/index.html` können Sie nicht auf eine andere Website verweisen. Beide Pfade beziehen sich auf einen Ort auf Ihrer eigenen Website. Damit der Browser die andere Website findet, benötigt er ihren Domainnamen.

Für einen internen Link können Sie einen relativen oder absoluten Pfad oder eine vollständige URL verwenden. In unserem Beispiel sind diese Links gleichwertig:

```html
<a href="https://www.example.com/projects/">projects</a>

<a href="projects">projects</a>
```

Wir empfehlen die Variante ohne vollständigen Domainnamen, weil sie leichter übertragbar ist. Wie bereits erwähnt, verweist `https://www.example.com/projects/` immer auf `https://www.example.com/projects/`. Wenn Sie Ihre Website später auf eine andere Domain verschieben, beispielsweise `another-example.com`, müssen Sie alle Links mit vollständigen URLs ändern. Pfade wie `/projects` funktionieren dagegen weiterhin, da sie sich nach wie vor auf die Verzeichnisstruktur beziehen.

### Dokumentfragmente

Sie können statt auf den Anfang eines HTML-Dokuments auch auf einen bestimmten Teil davon verlinken. Dieser wird **Dokumentfragment** genannt.
Elemente mit einem [`id`](/de/docs/Web/HTML/Reference/Global_attributes/id)-Attribut erzeugen im Dokument automatisch ein Dokumentfragment, auf das verlinkt werden kann.

Am häufigsten wird auf eine bestimmte Überschrift verlinkt. Eine solche Überschrift sieht beispielsweise so aus:

```html
<h2 id="mailing_address">Mailing address</h2>
```

Um auf diese `id` zu verlinken, fügen Sie sie am Ende des Pfads ein, mit einem Rautezeichen (`#`) davor. Zum Beispiel:

```html
<p>
  Want to write us a letter? Use our
  <a href="contacts.html#mailing_address">mailing address</a>.
</p>
```

Sie können die Referenz auf ein Dokumentfragment auch allein verwenden, um auf _einen anderen Teil des aktuellen Dokuments_ zu verlinken:

```html
<p>
  The <a href="#mailing_address">company mailing address</a> can be found at the
  bottom of this page.
</p>
```

### Wie werden URLs in Dateipfade übersetzt?

Alle bisher betrachteten Linkziele sind _URLs_. Ein Webserver verarbeitet sie, um die entsprechende Ressource zu finden.
**Webinhalte können nicht direkt auf das Dateisystem des Servers zugreifen.**

Das bisher betrachtete Serverbeispiel stellt eine {{Glossary("SSG", "statische Website")}} bereit.
Der Server entnimmt der URL einfach den [Pfadnamen](/de/docs/Web/API/URL/pathname) und sucht im Dateisystem direkt nach der entsprechenden Datei.

> [!NOTE]
> Viele Server erzeugen Inhalte für eine URL dynamisch, statt sie aus einer statischen Datei abzurufen. Wenn Sie ein [Web-Framework](/de/docs/Learn_web_development/Core/Frameworks_libraries) verwenden, kann sich auch das Verzeichnis Ihres Quellcodes deutlich von der Struktur unterscheiden, die auf dem Server bereitgestellt wird. Wenn Sie an Ihrer eigenen Website arbeiten, müssen Sie Ihre Build-Werkzeuge und Ihre Serverkonfiguration kennen, um zu verstehen, wie URLs Ihren Quelldateien zugeordnet werden.

Angenommen, wir starten einen Webserver (siehe [Wie richten Sie einen lokalen Testserver ein?](/de/docs/Learn_web_development/Howto/Tools_and_setup/set_up_a_local_testing_server)) mit dem Verzeichnis unserer Beispielwebsite als Stammverzeichnis und legen `example.com` als {{Glossary("domain_name", "Domainnamen")}} der Website fest. Dann wäre unsere Datei `pdfs/project-brief.pdf` unter `https://www.example.com/pdfs/project-brief.pdf` erreichbar.

Alle Links werden relativ zur URL des aktuellen Dokuments aufgelöst. Das bedeutet:

- Auf allen Seiten der Domain `https://example.com` führt ein Link auf `/pdfs/project-brief.pdf` immer zu `https://www.example.com/pdfs/project-brief.pdf`. Deren Pfadname lautet `/pdfs/project-brief.pdf`. Der Server sucht im Stammverzeichnis nach dem Verzeichnis `pdfs` und darin nach der Datei `project-brief.pdf`.
- Ein Link auf `projects/index.html` führt nur dann zu `https://www.example.com/projects/index.html`, wenn er in einer Datei im Stammverzeichnis steht, etwa in der obersten `index.html`-Datei oder in `contacts.html`. Stünde er beispielsweise in der HTML-Datei `pdfs/index.html`, würde er auf `https://www.example.com/pdfs/projects/index.html` verweisen. Deren Pfadname lautet `/pdfs/projects/index.html`. Da dieser Pfad nicht existiert, wäre der Link ungültig.

#### Die standardmäßige `index.html`-Seite

Wenn Sie auf eine `index.html`-Datei verweisen, müssen Sie `index.html` normalerweise nicht in die URL beziehungsweise den Pfad aufnehmen. Webserver suchen nach einer standardmäßigen Einstiegsseite namens `index.html`, wenn kein Dateiname angegeben ist.

Betrachten wir noch einmal den Pfad `projects/index.html`: Wir könnten stattdessen einfach `projects` schreiben. Dadurch entstünde ein Link zu `https://www.example.com/projects/index.html`. Um die Seite aufzurufen, könnten wir auch `https://www.example.com/projects/` in die Adressleiste eingeben und würden zur richtigen Seite gelangen.

> [!NOTE]
> Der abschließende Schrägstrich (`/`) am Ende der URL ist wichtig. Mit ihm wird ein relativer Link auf `contacts.html` innerhalb von `projects/index.html` zu `https://www.example.com/projects/contacts.html` aufgelöst (im selben Verzeichnis). Ohne ihn würde die URL als Datei behandelt und der relative Link zu `https://www.example.com/contacts.html` aufgelöst (ein Verzeichnis höher).
>
> [Verschiedene Webserver behandeln eine URL wie `https://www.example.com/projects` unterschiedlich](https://github.com/slorber/trailing-slash-guide): Manche leiten automatisch auf die URL mit abschließendem Schrägstrich weiter, andere liefern dieselbe `index.html` aus, ohne weiterzuleiten. Letzteres kann dazu führen, dass relative Links nicht mehr funktionieren.

## Bewährte Vorgehensweisen für Links

Beim Erstellen von Links sollten Sie einige bewährte Vorgehensweisen beachten. Sehen wir sie uns an.

### Aussagekräftige Linktexte verwenden

Links auf einer Seite einzufügen ist einfach. Das allein reicht jedoch nicht. Unsere Links müssen für alle Leserinnen und Leser _zugänglich_ sein – unabhängig davon, in welchem Kontext sie ihnen begegnen und welche Hilfsmittel sie verwenden. Zum Beispiel:

- Personen, die Screenreader verwenden, springen auf einer Seite häufig von Link zu Link und lassen sich Links ohne den umgebenden Text vorlesen.
- Suchmaschinen verwenden Linktexte, um Zieldateien zu indexieren. Deshalb sollten Sie Schlüsselwörter in den Linktext aufnehmen, die das Linkziel treffend beschreiben.
- Menschen, die eine Seite visuell lesen, überfliegen sie oft, statt jedes Wort zu lesen. Auffällige Elemente wie Links ziehen dabei ihren Blick auf sich. Für sie sind aussagekräftige Linktexte hilfreich.

Sehen wir uns ein konkretes Beispiel an:

**Guter** Linktext: [Firefox herunterladen](https://www.firefox.com/en-US/?redirect_source=firefox-com)

```html example-good
<p><a href="https://www.firefox.com/en-US/">Download Firefox</a></p>
```

<!-- markdownlint-disable descriptive-link-text -->

**Schlechter** Linktext: [Hier klicken](https://www.firefox.com/en-US/), um Firefox herunterzuladen

```html example-bad
<p>
  <a href="https://www.firefox.com/en-US/">Click here</a> to download Firefox
</p>
```

<!-- markdownlint-enable descriptive-link-text -->

Weitere Tipps:

- Wiederholen Sie die URL nicht im Linktext. URLs sind schwer zu lesen und klingen noch unverständlicher, wenn ein Screenreader sie Buchstabe für Buchstabe vorliest.
- Schreiben Sie nicht „Link“ oder „Link zu“ in den Linktext. Das sind überflüssige Informationen: Screenreader kündigen Links an. Auch visuell erkennen Menschen Links in der Regel an einer anderen Farbe und an der Unterstreichung. Von dieser vertrauten Gestaltung sollten Sie normalerweise nicht abweichen.
- Halten Sie den Linktext so kurz wie möglich. Das ist hilfreich, weil Screenreader den gesamten Linktext wiedergeben müssen.
- Vermeiden Sie es möglichst, denselben Linktext mehrfach für unterschiedliche Ziele zu verwenden. Für Personen, die Screenreader verwenden, ist eine Liste aus dem Zusammenhang gelöster Links mit Bezeichnungen wie „Hier klicken“, „Hier klicken“, „Hier klicken“ schwer verständlich.

### Links auf Nicht-HTML-Ressourcen – klare Hinweise geben

Wenn ein Link auf eine Ressource verweist, die nicht im Rahmen einer „normalen Navigation“ auf der aktuellen Seite geöffnet wird, sollte der Linktext deutlich machen, was passieren wird. Das gilt beispielsweise, wenn eine Ressource heruntergeladen oder gestreamt wird, ein Popup geöffnet wird oder eine andere möglicherweise unerwartete Aktion folgt. Für Personen mit langsamen Internetverbindungen ist das wichtig, da sie das Herunterladen mehrerer Megabyte großer Dateien möglicherweise vermeiden möchten. Außerdem wissen Personen, die Screenreader verwenden, so besser, was sie erwartet.

Sehen wir uns einige Beispiele für geeignete Formulierungen an:

```html
<p>
  <a href="/large-report.pdf" download>
    Download the sales report (PDF, 10MB)
  </a>
</p>

<p>
  <a href="https://www.example.com/video-stream/" target="_blank">
    Watch the video (stream opens in separate tab, HD quality)
  </a>
</p>
```

### Für Download-Links das download-Attribut verwenden

Wenn Sie auf eine Ressource verlinken, die heruntergeladen statt im Browser geöffnet werden soll, können Sie mit dem `download`-Attribut einen vorgeschlagenen Dateinamen für das Speichern angeben. Hier ist ein Beispiel für einen Download-Link zur aktuellen Windows-Version von Firefox:

```html
<a
  href="https://download.mozilla.org/?product=firefox-latest-ssl&os=win64&lang=en-US"
  download="firefox-latest-64bit-installer.exe">
  Download Latest Firefox for Windows (64-bit) (English, US)
</a>
```

### Wann Links in einem neuen Tab geöffnet werden sollten

Standardmäßig öffnen sich Links im selben Tab wie die Seite, auf der sie stehen. So können Benutzerinnen und Benutzer mit der Zurück-Schaltfläche des Browsers zur vorherigen Seite zurückkehren. Viele Websites (darunter MDN) öffnen jedoch bestimmte Links, insbesondere externe Links, in einem neuen Tab. Dazu wird das Attribut [`target`](/de/docs/Web/HTML/Reference/Elements/a#target) auf `"_blank"` gesetzt.

```html
Firefox is developed by the
<a href="https://www.mozilla.org/en-US/" target="_blank">Mozilla Foundation</a>.
```

Ob Links in einem neuen Tab geöffnet werden sollen, sollte eine bewusste Entscheidung sein, die sich an der Benutzererfahrung orientiert. Bedenken Sie dabei Folgendes:

- Wenn ein Link in einem neuen Tab geöffnet wird, stehen beide Dokumente gleichzeitig zur Verfügung. Das ist für eine „parallele“ Navigation nützlich. Links, die im selben Tab geöffnet werden, wirken dagegen eher wie eine Fortsetzung der aktuellen Seite.
- Ein neuer Tab kann Personen verwirren, die daran gewöhnt sind, die Zurück-Schaltfläche zu verwenden.
- Auch wenn Links standardmäßig im selben Tab geöffnet werden, können Benutzerinnen und Benutzer sie über Tastenkombinationen oder das Kontextmenü in einem neuen Tab öffnen. Umgekehrt ist es schwierig, einen Link, der einen neuen Tab erzwingt, im selben Tab zu öffnen.
- Personen, die Screenreader verwenden, bemerken möglicherweise nicht, dass sich ein neuer Tab geöffnet hat. Dadurch können sie die Orientierung verlieren.

Ein häufiger Ansatz ist, externe Links in neuen Tabs und interne Links im selben Tab zu öffnen.
Manche Designerinnen und Designer ziehen es vor, alle Links im selben Tab zu öffnen.
Wenn Sie Links in neuen Tabs öffnen, sollten Sie dies kennzeichnen, beispielsweise mit einem Symbol neben dem Linktext.

## Ein Navigationsmenü erstellen

In dieser Übung verknüpfen Sie mehrere Seiten über ein Navigationsmenü zu einer mehrseitigen Website. So werden Websites häufig aufgebaut: Jede Seite hat dieselbe Grundstruktur, einschließlich desselben Navigationsmenüs. Beim Anklicken eines Links entsteht dadurch der Eindruck, man bliebe an derselben Stelle, während andere Inhalte angezeigt werden.

Erstellen Sie lokale Kopien der folgenden vier Seiten und speichern Sie alle im selben Verzeichnis. Eine vollständige Dateiliste finden Sie im Verzeichnis [navigation-menu-start](https://github.com/mdn/learning-area/tree/main/html/introduction-to-html/navigation-menu-start):

- [index.html](https://github.com/mdn/learning-area/blob/main/html/introduction-to-html/navigation-menu-start/index.html)
- [projects.html](https://github.com/mdn/learning-area/blob/main/html/introduction-to-html/navigation-menu-start/projects.html)
- [pictures.html](https://github.com/mdn/learning-area/blob/main/html/introduction-to-html/navigation-menu-start/pictures.html)
- [social.html](https://github.com/mdn/learning-area/blob/main/html/introduction-to-html/navigation-menu-start/social.html)

Gehen Sie wie folgt vor:

1. Fügen Sie an der angegebenen Stelle auf einer der Seiten eine ungeordnete Liste mit den Namen der zu verlinkenden Seiten ein. Ein Navigationsmenü ist normalerweise eine Liste von Links; das ist also auch semantisch passend.
2. Wandeln Sie jeden Seitennamen in einen Link zur jeweiligen Seite um.
3. Kopieren Sie das Navigationsmenü auf alle Seiten.
4. Entfernen Sie auf jeder Seite nur den Link zur jeweiligen Seite selbst. Ein Link von einer Seite auf sich selbst ist verwirrend und unnötig. Außerdem macht das Fehlen des Links optisch deutlich, auf welcher Seite Sie sich gerade befinden.

Das fertige Beispiel sollte ungefähr so aussehen:

![Beispiel für ein einfaches HTML-Navigationsmenü mit den Einträgen Startseite, Bilder, Projekte und Soziales](navigation-example.png)

> [!NOTE]
> Wenn Sie nicht weiterkommen oder sich bei Ihrer Lösung unsicher sind, können Sie im Verzeichnis [navigation-menu-marked-up](https://github.com/mdn/learning-area/tree/main/html/introduction-to-html/navigation-menu-marked-up) die richtige Antwort nachsehen.

## E-Mail-Links

Sie können Links oder Schaltflächen erstellen, die beim Anklicken eine neue ausgehende E-Mail öffnen, statt zu einer Ressource oder Seite zu führen.
Dazu verwenden Sie das Element {{HTMLElement("a")}} und das URL-Schema `mailto:`.

In seiner einfachsten und häufigsten Form enthält ein `mailto:`-Link die E-Mail-Adresse der vorgesehenen empfangenden Person. Zum Beispiel:

```html
<a href="mailto:nowhere@mozilla.org">Send email to nowhere</a>
```

Das ergibt einen Link, der so aussieht: [E-Mail an eine nicht vorhandene Adresse senden](mailto:nowhere@mozilla.org).

Die E-Mail-Adresse ist tatsächlich optional. Wenn Sie sie weglassen und Ihr [`href`](/de/docs/Web/HTML/Reference/Elements/a#href) „mailto:“ lautet, öffnet das E-Mail-Programm der Benutzerin oder des Benutzers eine neue Nachricht ohne Empfängeradresse.
Das ist häufig für „Teilen“-Links nützlich, über die eine E-Mail an eine selbst gewählte Adresse gesendet werden kann.

### Details angeben

Neben der E-Mail-Adresse können Sie weitere Informationen angeben. Tatsächlich lassen sich alle standardmäßigen E-Mail-Header-Felder zur angegebenen `mailto`-URL hinzufügen.
Am häufigsten werden „subject“, „cc“ und „body“ verwendet. „body“ ist zwar kein echtes Header-Feld, ermöglicht es aber, einen kurzen Nachrichtentext für die neue E-Mail anzugeben.
Jedes Feld wird zusammen mit seinem Wert als Abfrageparameter angegeben.

Hier ist ein Beispiel mit cc, bcc, Betreff und Nachrichtentext:

```html
<a
  href="mailto:nowhere@mozilla.org?cc=name2@rapidtables.com&bcc=name3@rapidtables.com&subject=The%20subject%20of%20the%20email&body=The%20body%20of%20the%20email">
  Send mail with cc, bcc, subject and body
</a>
```

> [!NOTE]
> Die Werte aller Felder müssen URL-kodiert sein. Nicht druckbare Zeichen (unsichtbare Zeichen wie Tabulatoren, Wagenrückläufe und Seitenumbrüche) und Leerzeichen müssen {{Glossary("Percent-encoding", "prozentkodiert")}} werden.
> Beachten Sie außerdem das Fragezeichen (`?`), das die Haupt-URL von den Feldwerten trennt, und die kaufmännischen Und-Zeichen (&), die die einzelnen Felder in der `mailto:`-URL voneinander trennen.
> Dies ist die übliche Schreibweise für URL-Abfrageparameter.
> Unter [Die GET-Methode](/de/docs/Learn_web_development/Extensions/Forms/Sending_and_retrieving_form_data#the_get_method) erfahren Sie, wofür URL-Abfrageparameter häufiger verwendet werden.

Hier sind einige weitere Beispiele für `mailto`-URLs:

- <mailto:>
- <mailto:nowhere@mozilla.org>
- <mailto:nowhere@mozilla.org,nobody@mozilla.org>
- <mailto:nowhere@mozilla.org?cc=nobody@mozilla.org>
- <mailto:nowhere@mozilla.org?cc=nobody@mozilla.org&subject=This%20is%20the%20subject>

## Zusammenfassung

Das war es vorerst zu Links! Später im Kurs beschäftigen Sie sich erneut mit ihnen, wenn Sie lernen, wie man Links gestaltet. Als Nächstes erwarten Sie einige Tests, mit denen Sie überprüfen können, wie gut Sie die Informationen über Links verstanden und behalten haben.

{{PreviousMenuNext("Learn_web_development/Core/Structuring_content/Structuring_documents", "Learn_web_development/Core/Structuring_content/Test_your_skills/Links", "Learn_web_development/Core/Structuring_content")}}
