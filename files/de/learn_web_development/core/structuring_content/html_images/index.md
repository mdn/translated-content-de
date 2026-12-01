---
title: HTML-Bilder
short-title: Images
slug: Learn_web_development/Core/Structuring_content/HTML_images
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

{{PreviousMenuNext("Learn_web_development/Core/Structuring_content/Structuring_a_page_of_content", "Learn_web_development/Core/Structuring_content/Test_your_skills/Images", "Learn_web_development/Core/Structuring_content")}}

Anfangs bestand das Web nur aus Text, und das war ziemlich langweilig. Glücklicherweise dauerte es nicht lange, bis Bilder und andere interessante Inhalte in Webseiten eingebettet werden konnten. In diesem Artikel sehen wir uns das {{htmlelement("img")}}-Element genauer an: von den Grundlagen über Bildunterschriften mit {{htmlelement("figure")}} bis hin zum Unterschied zwischen HTML-Bildern und {{Glossary("CSS", "CSS")}}-Hintergrundbildern.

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
          <li>Was bedeutet der Begriff „ersetztes Element“?</li>
          <li>Grundlegende Syntax des <code>&lt;img&gt;</code>-Tags</li>
          <li>Mit <code>src</code> auf eine Ressource verweisen.</li>
          <li>Mit <code>width</code> und <code>height</code> beispielsweise störende, sprunghafte Änderungen der Benutzeroberfläche vermeiden, wenn ein Bild fertig geladen ist und angezeigt wird.</li>
          <li>Mediendateien für das Web optimieren und Dateigrößen gering halten.</li>
          <li>Lizenzen für Mediendateien verstehen: verschiedene Lizenztypen, die Einhaltung ihrer Bedingungen und die Suche nach passend lizenzierten Mediendateien für Projekte.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Wie fügen wir ein Bild in eine Webseite ein?

Um ein Bild in eine Webseite einzufügen, verwenden wir das {{htmlelement("img")}}-Element. Es ist ein {{Glossary("void_element", "leeres Element")}} (das heißt, es kann keinen untergeordneten Inhalt und kein End-Tag haben). Damit es sinnvoll verwendet werden kann, benötigt es zwei Attribute: `src` und `alt`. Das `src`-Attribut enthält eine URL, die auf das Bild verweist, das Sie in die Seite einbetten möchten. Wie beim `href`-Attribut von {{htmlelement("a")}}-Elementen kann diese URL relativ oder absolut sein. Ohne `src`-Attribut hat ein `img`-Element kein Bild, das es laden könnte.

Das [`alt`-Attribut wird weiter unten beschrieben](#alternativtext).

> [!NOTE]
> Lesen Sie vorab die [kurze Einführung in URLs und Pfade](/de/docs/Learn_web_development/Core/Structuring_content/Creating_links#a_quick_primer_on_urls_and_paths), um Ihre Kenntnisse über relative und absolute URLs aufzufrischen.

Wenn Ihr Bild beispielsweise `dinosaur.jpg` heißt und sich im selben Verzeichnis wie Ihre HTML-Seite befindet, können Sie es so einbetten:

```html
<img src="dinosaur.jpg" alt="Dinosaur" />
```

Wenn sich das Bild im Unterverzeichnis `images` befindet, das im selben Verzeichnis wie die HTML-Seite liegt, betten Sie es so ein:

```html
<img src="images/dinosaur.jpg" alt="Dinosaur" />
```

Und so weiter.

> [!NOTE]
> Suchmaschinen lesen auch Bilddateinamen und berücksichtigen sie bei der Suchmaschinenoptimierung (SEO). Geben Sie Ihrem Bild daher einen aussagekräftigen Dateinamen: `dinosaur.jpg` ist besser als `img835.png`.

Sie können das Bild auch über seine absolute URL einbetten, zum Beispiel:

```html
<img src="https://www.example.com/images/dinosaur.jpg" alt="Dinosaur" />
```

Die Verknüpfung über absolute URLs ist jedoch nicht empfehlenswert. Sie sollten die Bilder, die Sie auf Ihrer Website verwenden möchten, selbst hosten. Bei einfachen Konfigurationen bedeutet das, dass die Bilder Ihrer Website auf demselben Server liegen wie Ihre HTML-Dateien. Relative URLs sind außerdem einfacher zu pflegen als absolute URLs: Wenn Sie Ihre Website auf eine andere Domain verschieben, müssen Sie nicht alle URLs an die neue Domain anpassen. Bei komplexeren Konfigurationen können Sie Ihre Bilder über ein {{Glossary("CDN", "CDN (Content Delivery Network)")}} bereitstellen.

Wenn Sie die Bilder nicht selbst erstellt haben, stellen Sie sicher, dass Sie sie unter den Bedingungen der jeweiligen Lizenz verwenden dürfen (weitere Informationen finden Sie unten unter [Mediendateien und Lizenzen](#mediendateien_und_lizenzen)).

> [!WARNING]
> Lassen Sie das `src`-Attribut _niemals ohne Erlaubnis_ auf ein Bild verweisen, das auf einer fremden Website gehostet wird. Das nennt man „Hotlinking“. Es gilt als unethisch, weil jemand anderes für die Bandbreite zur Übertragung des Bildes bezahlt, wenn Ihre Seite besucht wird. Außerdem haben Sie keine Kontrolle darüber, ob das Bild entfernt oder durch etwas Peinliches ersetzt wird.

Der vorherige Codeausschnitt liefert sowohl mit der absoluten als auch mit der relativen URL folgendes Ergebnis:

![Ein einfaches Bild eines Dinosauriers, das in einem Browser eingebettet ist. Darüber steht „Images in HTML“.](basic-image.png)

> [!NOTE]
> Elemente wie {{htmlelement("img")}} und {{htmlelement("video")}} werden manchmal als **ersetzte Elemente** bezeichnet. Das liegt daran, dass Inhalt und Größe des Elements durch eine externe Ressource (etwa eine Bild- oder Videodatei) bestimmt werden und nicht durch den Inhalt des Elements selbst. Mehr dazu erfahren Sie unter {{Glossary("replaced_elements", "ersetzte Elemente")}}.

### Alternativtext

Das nächste Attribut, das wir betrachten, ist `alt`. Sein Wert soll das Bild in Textform beschreiben. Diese Beschreibung wird benötigt, wenn das Bild nicht gesehen oder angezeigt werden kann oder bei einer langsamen Internetverbindung lange zum Laden braucht. Unseren obigen Code könnten wir beispielsweise so ändern:

```html
<img
  src="images/dinosaur.jpg"
  alt="The head and torso of a dinosaur skeleton;
          it has a large head with long sharp teeth" />
```

Am einfachsten testen Sie Ihren `alt`-Text, indem Sie den Dateinamen absichtlich falsch schreiben. Würde unser Bild beispielsweise `dinosooooor.jpg` heißen, würde der Browser statt des Bildes den Alternativtext anzeigen:

![Die Überschrift „Images in HTML“, diesmal jedoch ohne das Dinosaurierbild. Stattdessen wird der Alternativtext angezeigt.](alt-text.png)

Warum kann Alternativtext angezeigt werden, und wozu braucht man ihn? Dafür gibt es mehrere Gründe:

- Eine Person mit Sehbeeinträchtigung verwendet einen [Screenreader](https://en.wikipedia.org/wiki/Screen_reader), der ihr die Webseite vorliest. Tatsächlich sind Alternativtexte, die Bilder beschreiben, für die meisten Nutzer hilfreich.
- Wie oben beschrieben, könnte der Datei- oder Pfadname falsch geschrieben sein.
- Der Browser unterstützt das Bildformat nicht. Manche Menschen verwenden weiterhin reine Textbrowser wie [Lynx](https://en.wikipedia.org/wiki/Lynx_%28web_browser%29), die den Alternativtext von Bildern anzeigen.
- Sie möchten Suchmaschinen einen Text zur Verfügung stellen. Suchmaschinen können beispielsweise Alternativtexte mit Suchanfragen abgleichen.
- Nutzer haben Bilder deaktiviert, um Datenvolumen zu sparen und Ablenkungen zu verringern. Das kommt besonders häufig auf Mobiltelefonen und in Ländern vor, in denen Bandbreite begrenzt oder teuer ist.

Was genau sollten Sie in Ihr `alt`-Attribut schreiben? Das hängt davon ab, _warum_ das Bild überhaupt vorhanden ist. Anders gesagt: Welche Information fehlt, wenn das Bild nicht angezeigt wird?

- **Dekoration.** Für dekorative Bilder sollten Sie [CSS-Hintergrundbilder](#css-hintergrundbilder) verwenden. Falls Sie dennoch HTML verwenden müssen, setzen Sie ein leeres `alt=""`. Wenn das Bild nicht zum Inhalt gehört, sollte ein Screenreader keine Zeit damit verbringen, es vorzulesen.
- **Inhalt.** Wenn Ihr Bild wichtige Informationen vermittelt, geben Sie dieselben Informationen in einem _kurzen_ `alt`-Text an – oder noch besser im Haupttext, den alle sehen können. Schreiben Sie keinen redundanten `alt`-Text. Wie störend wäre es für sehende Nutzer, wenn jeder Absatz im Hauptinhalt zweimal stünde? Wenn der Haupttext das Bild ausreichend beschreibt, können Sie einfach `alt=""` verwenden.
- **Link.** Wenn Sie ein Bild innerhalb von {{htmlelement("a")}}-Tags platzieren, um es zu einem Link zu machen, müssen Sie weiterhin einen [zugänglichen Linktext](/de/docs/Learn_web_development/Core/Structuring_content/Creating_links#use_clear_link_wording) bereitstellen. Sie können ihn entweder in dasselbe `<a>`-Element oder in das `alt`-Attribut des Bildes schreiben – je nachdem, was in Ihrem Fall besser funktioniert.
- **Text.** Sie sollten Text nicht in Bilder einfügen. Wenn Ihre Hauptüberschrift beispielsweise einen Schlagschatten braucht, [verwenden Sie dafür CSS](/de/docs/Web/CSS/Reference/Properties/text-shadow), statt den Text als Bild darzustellen. Falls Sie es _wirklich nicht vermeiden können_, geben Sie den Text im `alt`-Attribut an.

Entscheidend ist, dass eine Seite auch dann nutzbar bleibt, wenn ihre Bilder nicht gesehen werden können. So stellen Sie sicher, dass niemandem Inhalte entgehen. Versuchen Sie, Bilder in Ihrem Browser zu deaktivieren, und sehen Sie sich das Ergebnis an. Sie werden schnell feststellen, wie hilfreich Alternativtexte sind, wenn Bilder nicht angezeigt werden.

> [!NOTE]
> In unserem Leitfaden zu [Textalternativen](/de/docs/Learn_web_development/Core/Accessibility/HTML#text_alternatives) und im [Entscheidungsbaum für Alternativtexte](https://www.w3.org/WAI/tutorials/images/decision-tree/) erfahren Sie, wie Sie das `alt`-Attribut für Bilder in verschiedenen Situationen verwenden.

> [!NOTE]
> [HTML-Tags](https://scrimba.com/html-css-crash-course-c02l/~0d?via=mdn) <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> von Scrimba ist eine interaktive Lektion mit Informationen zu Bildern und kleinen Übungen.

### Breite und Höhe

Mit den Attributen [`width`](/de/docs/Web/HTML/Reference/Elements/img#width) und [`height`](/de/docs/Web/HTML/Reference/Elements/img#height) können Sie die Breite und Höhe Ihres Bildes angeben. Die Werte sind ganze Zahlen ohne Einheit und geben die Abmessungen des Bildes in Pixeln an.

Die Breite und Höhe eines Bildes können Sie auf verschiedene Weise herausfinden. Auf einem Mac können Sie beispielsweise <kbd>Cmd</kbd> + <kbd>I</kbd> drücken, um Informationen zur Bilddatei anzuzeigen. In unserem Beispiel könnten wir dann Folgendes schreiben:

```html
<img
  src="images/dinosaur.jpg"
  alt="The head and torso of a dinosaur skeleton;
          it has a large head with long sharp teeth"
  width="400"
  height="341" />
```

Dafür gibt es einen sehr guten Grund. Das HTML Ihrer Seite und das Bild sind separate Ressourcen, die der Browser über separate HTTP(S)-Anfragen abruft. Sobald der Browser das HTML empfangen hat, beginnt er, die Seite anzuzeigen. Wenn die Bilder noch nicht eingetroffen sind – was häufig vorkommt, da Bilddateien oft wesentlich größer als HTML-Dateien sind –, stellt der Browser zunächst nur das HTML dar und ergänzt die Bilder, sobald sie empfangen wurden.

Angenommen, nach dem Bild steht noch etwas Text:

```html
<h1>Images in HTML</h1>

<img
  src="dinosaur.jpg"
  alt="The head and torso of a dinosaur skeleton; it has a large head with long sharp teeth"
  title="A T-Rex on display in the Manchester University Museum" />
<blockquote>
  <p>
    But down there it would be dark now, and not the lovely lighted aquarium she
    imagined it to be during the daylight hours, eddying with schools of tiny,
    delicate animals floating and dancing slowly to their own serene currents
    and creating the look of a living painting. That was wrong, in any case. The
    ocean was different from an aquarium, which was an artificial environment.
    The ocean was a world. And a world is not art. Dorothy thought about the
    living things that moved in that world: large, ruthless and hungry. Like us
    up here.
  </p>
  <footer>- Rachel Ingalls, <cite>Mrs. Caliban</cite></footer>
</blockquote>
```

Sobald der Browser das HTML heruntergeladen hat, beginnt er, die Seite anzuzeigen.

Wenn das Bild geladen ist, fügt der Browser es der Seite hinzu. Da das Bild Platz benötigt, muss der Browser den Text nach unten verschieben, um darüber Platz für das Bild zu schaffen:

![Vergleich des Seitenlayouts während des Ladens und nach Abschluss des Ladevorgangs, wenn für das Bild keine Größe angegeben ist.](no-size.png)

Eine solche Verschiebung des Textes lenkt Nutzer stark ab, besonders wenn sie bereits mit dem Lesen begonnen haben. Außerdem muss der Browser die Seite erneut darstellen, was die Performance beeinträchtigt.

Wenn Sie die tatsächliche Größe des Bildes mit den Attributen `width` und `height` im HTML angeben, weiß der Browser schon vor dem Herunterladen, wie viel Platz er dafür freihalten muss.

Wenn das Bild heruntergeladen ist, muss der Browser den umgebenden Inhalt daher nicht verschieben.

![Vergleich des Seitenlayouts während des Ladens und nach Abschluss des Ladevorgangs, wenn die Bildgröße angegeben ist.](size.png)

Einen ausgezeichneten Artikel zur Geschichte dieser Funktion finden Sie unter [Setting height and width on images is important again](https://www.smashingmagazine.com/2020/03/setting-height-width-images-important-again/).

Wenn unter dem Bild kein Inhalt steht, ist die erneute Darstellung kein Problem, da durch die Größenänderung des Bildes keine anderen Elemente verschoben werden. In diesem Fall können Sie nur `width` festlegen. Wenn Sie `width`, aber nicht `height` angeben, erhält `height` standardmäßig den Wert `auto`. Die Höhe wird dann so berechnet, dass das {{Glossary("Aspect_ratio", "Seitenverhältnis")}} des Bildes erhalten bleibt.

#### Größe von Bildern ändern

Wie bereits erwähnt, ist es sinnvoll, die _tatsächliche_ Größe Ihrer Bilder mit HTML-Attributen anzugeben. Sie sollten diese Attribute jedoch nicht verwenden, um die Bildergröße zu _ändern_.

Wenn Sie eine zu große Bildgröße festlegen, können Bilder körnig oder unscharf aussehen. Bei einer zu kleinen Darstellung verschwenden Sie möglicherweise Bandbreite für den Download eines Bildes, dessen Größe nicht zu den Bedürfnissen der Nutzer passt. Wenn Sie das richtige {{Glossary("aspect_ratio", "Seitenverhältnis")}} nicht beibehalten, kann das Bild außerdem verzerrt wirken. Bringen Sie Ihr Bild mit einem Bildbearbeitungsprogramm auf die richtige Größe, bevor Sie es in Ihre Webseite einfügen.

Wenn Sie die Darstellungsgröße eines Bildes ändern müssen, verwenden Sie stattdessen [CSS](/de/docs/Learn_web_development/Core/Styling_basics).

### Bildtitel

Wie [bei Links](/de/docs/Learn_web_development/Core/Structuring_content/Creating_links#adding_supporting_information_with_the_title_attribute) können Sie Bildern ein `title`-Attribut hinzufügen, um bei Bedarf weitere Informationen bereitzustellen. In unserem Beispiel könnte das so aussehen:

```html
<img
  src="images/dinosaur.jpg"
  alt="The head and torso of a dinosaur skeleton;
          it has a large head with long sharp teeth"
  width="400"
  height="341"
  title="A T-Rex on display in the Manchester University Museum" />
```

Dadurch erscheint beim Bewegen des Mauszeigers über das Bild ein Tooltip, wie bei Linktiteln:

![Das Dinosaurierbild mit einem darüber eingeblendeten Tooltip, in dem „A T-Rex on display at the Manchester University Museum“ steht.](image-with-title.png)

Das ist allerdings nicht empfehlenswert: `title` bringt mehrere Probleme bei der Barrierefreiheit mit sich. Vor allem ist die Unterstützung durch Screenreader schwer vorhersehbar, und die meisten Browser zeigen den Text nur an, wenn Sie mit der Maus darüberfahren. Tastaturnutzer können daher beispielsweise nicht darauf zugreifen. Mehr dazu erfahren Sie in [The Trials and Tribulations of the Title Attribute](https://www.24a11y.com/2017/the-trials-and-tribulations-of-the-title-attribute/) von Scott O'Hara.

Besser ist es, solche zusätzlichen Informationen im Haupttext des Artikels unterzubringen, statt sie an das Bild anzuhängen.

### Übung: Ein Bild einbetten

Jetzt sind Sie an der Reihe! In dieser Aufgabe betten Sie ein Bild ein.

1. Klicken Sie im folgenden Codeblock auf **„Play“**, um das Beispiel im MDN Playground zu bearbeiten.
2. Bearbeiten Sie das vorhandene {{htmlelement("img")}}-Element so, dass es das Bild `dinosaur_small.jpg` einbettet.
3. Fügen Sie dem Bild ein `alt`-Attribut hinzu. Sie können prüfen, ob der Alternativtext funktioniert, indem Sie den Bilddateinamen vorübergehend falsch schreiben.
4. Legen Sie die richtige `width` und `height` des Bildes fest (Tipp: Es ist `200px` breit und `171px` hoch). Experimentieren Sie anschließend mit anderen Werten, um deren Wirkung zu sehen.
5. Legen Sie einen `title` für das Bild fest.

Wenn Sie einen Fehler machen, können Sie Ihre Änderungen im MDN Playground mit der Schaltfläche _Reset_ zurücksetzen. Wenn Sie nicht weiterkommen, finden Sie unter dem Codeblock eine Lösung.

```html live-sample___images-1
<img />
```

{{ EmbedLiveSample('images-1', "100%", 60) }}

<details>
<summary>Klicken Sie hier, um die Lösung anzuzeigen</summary>

Ihr fertiges HTML sollte ungefähr so aussehen:

```html
<img
  src="dinosaur_small.jpg"
  alt="The head and torso of a dinosaur skeleton; it has a large head with long sharp teeth"
  width="200"
  height="171"
  title="A T-Rex on display in the Manchester University Museum" />
```

</details>

## Mediendateien und Lizenzen

Bilder und andere Mediendateien, die Sie im Web finden, werden unter verschiedenen Lizenztypen veröffentlicht. Bevor Sie ein Bild auf einer Website verwenden, die Sie erstellen, stellen Sie sicher, dass es Ihnen gehört, dass Sie die Erlaubnis zur Verwendung haben oder dass Sie die Lizenzbedingungen der Rechteinhaber einhalten.

### Lizenztypen verstehen

Sehen wir uns einige häufige Lizenzkategorien an, denen Sie im Web begegnen können.

#### Alle Rechte vorbehalten

Urheber von Originalwerken wie Liedern, Büchern oder Software veröffentlichen ihre Werke häufig mit uneingeschränktem Urheberrechtsschutz. Das bedeutet, dass sie (oder ihre Verlage) standardmäßig das ausschließliche Recht haben, ihre Werke zu nutzen, beispielsweise sie anzuzeigen oder zu verbreiten. Wenn Sie urheberrechtlich geschützte Bilder verwenden möchten, für die _alle Rechte vorbehalten_ sind, müssen Sie eine der folgenden Voraussetzungen erfüllen:

- Sie holen eine ausdrückliche, schriftliche Erlaubnis des Rechteinhabers ein.
- Sie zahlen eine Lizenzgebühr für die Nutzung. Dabei kann es sich um eine einmalige Gebühr für eine unbegrenzte Nutzung („lizenzgebührenfrei“) handeln oder um eine nutzungsabhängige Lizenz. Im zweiten Fall können Gebühren beispielsweise nach Nutzungsdauer, geografischer Region, Branche oder Medienart anfallen.
- Sie beschränken die Nutzung auf Fälle, die in Ihrer Rechtsordnung als [fair use](https://fairuse.stanford.edu/overview/fair-use/what-is-fair-use/) oder [fair dealing](https://copyrightservice.co.uk/copyright/p27_work_of_others) gelten.

Urheber müssen ihren Werken keinen Urheberrechtshinweis und keine Lizenzbedingungen beifügen. Das Urheberrecht an einem Originalwerk entsteht automatisch, sobald es in einer wahrnehmbaren Form geschaffen wird. Wenn Sie also online ein Bild ohne Urheberrechtshinweis oder Lizenzbedingungen finden, gehen Sie sicherheitshalber davon aus, dass es urheberrechtlich geschützt ist und alle Rechte vorbehalten sind.

#### Freizügige Lizenzen

Wenn ein Bild unter einer freizügigen Lizenz wie [MIT](https://mit-license.org/), [BSD](https://opensource.org/license/BSD-3-clause) oder einer passenden [Creative-Commons-Lizenz (CC)](https://creativecommons.org/chooser/) veröffentlicht wurde, müssen Sie für seine Verwendung keine Lizenzgebühr zahlen und keine Erlaubnis einholen. Dennoch müssen Sie möglicherweise verschiedene Bedingungen erfüllen, die von der jeweiligen Lizenz abhängen.

Beispielsweise müssen Sie unter Umständen:

- Auf die Originalquelle des Bildes verlinken und seinen Urheber nennen.
- Angeben, ob Sie das Bild verändert haben.
- Abgeleitete Werke, die mithilfe des Bildes entstanden sind, unter derselben Lizenz wie das Original veröffentlichen.
- Auf die Veröffentlichung abgeleiteter Werke verzichten.
- Das Bild nicht in kommerziellen Werken verwenden.
- Jeder Veröffentlichung, in der das Bild verwendet wird, eine Kopie der Lizenz beifügen.

Lesen Sie die geltende Lizenz, um die konkreten Bedingungen zu erfahren, die Sie einhalten müssen.

> [!NOTE]
> Im Zusammenhang mit freizügigen Lizenzen kann Ihnen der Begriff „Copyleft“ begegnen. Copyleft-Lizenzen (etwa die [GNU General Public License (GPL)](https://www.gnu.org/licenses/gpl-3.0.en.html) oder Creative-Commons-Lizenzen mit „Share Alike“) schreiben vor, dass abgeleitete Werke unter derselben Lizenz wie das Original veröffentlicht werden.

Copyleft-Lizenzen spielen in der Softwarewelt eine wichtige Rolle. Die Grundidee ist, dass ein neues Projekt, das auf dem Code eines Copyleft-lizenzierten Projekts aufbaut (ein sogenannter „Fork“ der ursprünglichen Software), ebenfalls unter derselben Copyleft-Lizenz stehen muss. So bleibt auch der Quellcode des neuen Projekts für andere zugänglich, damit sie ihn untersuchen und verändern können. Beachten Sie, dass speziell für Software verfasste Lizenzen wie die GPL im Allgemeinen nicht als gute Lizenzen für andere Werke gelten, da sie nicht für diese konzipiert wurden.

Über die zuvor in diesem Abschnitt aufgeführten Links können Sie mehr über die verschiedenen Lizenztypen und ihre Bedingungen erfahren.

#### Gemeinfreiheit/CC0

Werke, die in die Gemeinfreiheit entlassen wurden, werden manchmal als Werke bezeichnet, für die „keine Rechte vorbehalten“ sind: Für sie gelten keine Urheberrechte, und sie können ohne Erlaubnis und ohne Erfüllung von Lizenzbedingungen genutzt werden. Werke können auf verschiedene Weise gemeinfrei werden, etwa durch den Ablauf des Urheberrechtsschutzes oder einen ausdrücklichen Rechteverzicht.

Eine besonders wirksame Möglichkeit, ein Werk der Gemeinfreiheit zuzuführen, ist die Veröffentlichung unter [CC0](https://wiki.creativecommons.org/CC0), einer speziellen Creative-Commons-Lizenz, die hierfür ein klares und eindeutiges rechtliches Instrument bereitstellt.

Wenn Sie gemeinfreie Bilder verwenden, sollten Sie einen Nachweis über deren Status beschaffen und aufbewahren. Machen Sie beispielsweise einen Screenshot der Originalquelle, auf dem der Lizenzstatus deutlich zu erkennen ist. Sie können auch eine Seite auf Ihrer Website mit einer Liste der verwendeten Bilder und ihrer Lizenzbedingungen anlegen.

### Nach Bildern mit freizügigen Lizenzen suchen

Bilder mit freizügigen Lizenzen für Ihre Projekte finden Sie über eine Bildersuchmaschine oder direkt in Bildarchiven.

Suchen Sie mit einer Beschreibung des gewünschten Bildes und ergänzen Sie passende Lizenzbegriffe. Wenn Sie beispielsweise nach „yellow dinosaur“ suchen, fügen Sie Begriffe wie „public domain images“, „public domain image library“ oder „open licensed images“ hinzu.

Manche Suchmaschinen bieten Werkzeuge, mit denen Sie Bilder mit freizügigen Lizenzen finden können. Bei Google können Sie beispielsweise zur Suche nach Bildern auf den Tab „Bilder“ und anschließend auf „Tools“ klicken. In der daraufhin angezeigten Symbolleiste finden Sie ein Dropdown-Menü „Nutzungsrechte“, mit dem Sie gezielt nach Bildern unter Creative-Commons-Lizenzen suchen können.

Bildarchive wie [Flickr](https://flickr.com/), [ShutterStock](https://www.shutterstock.com/) und [Pixabay](https://pixabay.com/) bieten Suchoptionen, mit denen Sie Ihre Suche auf Bilder mit freizügigen Lizenzen beschränken können. Einige Websites, etwa [Picryl](https://picryl.com/) und [The Noun Project](https://thenounproject.com/), stellen ausschließlich Bilder und Icons mit freizügigen Lizenzen bereit.

Um die Lizenz eines Bildes einzuhalten, müssen Sie die Lizenzangaben finden, die Lizenz oder die Anweisungen der Quelle lesen und diese befolgen. Seriöse Bildarchive stellen ihre Lizenzbedingungen klar und leicht auffindbar dar.

## Bilder mit Bildunterschriften versehen

Es gibt verschiedene Möglichkeiten, einem Bild eine Bildunterschrift hinzuzufügen. Beispielsweise könnten Sie Folgendes tun:

```html
<div class="figure">
  <img
    src="images/dinosaur.jpg"
    alt="The head and torso of a dinosaur skeleton;
            it has a large head with long sharp teeth"
    width="400"
    height="341" />

  <p>A T-Rex on display in the Manchester University Museum.</p>
</div>
```

Das ist grundsätzlich in Ordnung: Es enthält die benötigten Inhalte und lässt sich gut mit CSS gestalten. Es gibt jedoch ein Problem: Zwischen dem Bild und seiner Bildunterschrift besteht keine semantische Verknüpfung. Das kann für Screenreader problematisch sein. Wenn eine Seite beispielsweise 50 Bilder mit Bildunterschriften enthält, welche Bildunterschrift gehört dann zu welchem Bild?

Eine bessere Lösung sind die HTML-Elemente {{htmlelement("figure")}} und {{htmlelement("figcaption")}}. Sie wurden genau dafür geschaffen: Sie bilden einen semantischen Container für Abbildungen und verknüpfen eine Abbildung eindeutig mit ihrer Bildunterschrift. Unser obiges Beispiel ließe sich so umschreiben:

```html
<figure>
  <img
    src="images/dinosaur.jpg"
    alt="The head and torso of a dinosaur skeleton;
            it has a large head with long sharp teeth"
    width="400"
    height="341" />

  <figcaption>
    A T-Rex on display in the Manchester University Museum.
  </figcaption>
</figure>
```

Das {{htmlelement("figcaption")}}-Element teilt Browsern und unterstützenden Technologien mit, dass die Bildunterschrift den übrigen Inhalt des {{htmlelement("figure")}}-Elements beschreibt.

> [!NOTE]
> Im Hinblick auf die Barrierefreiheit haben Bildunterschriften und [`alt`](/de/docs/Web/HTML/Reference/Elements/img#alt)-Texte unterschiedliche Aufgaben. Bildunterschriften helfen auch Menschen, die das Bild sehen können. Ein [`alt`](/de/docs/Web/HTML/Reference/Elements/img#alt)-Text hingegen soll das fehlende Bild ersetzen. Daher sollten Bildunterschrift und `alt`-Text nicht einfach dasselbe aussagen: Beide werden angezeigt, wenn das Bild fehlt. Deaktivieren Sie testweise die Bilder in Ihrem Browser und sehen Sie sich das Ergebnis an.

Eine Abbildung muss kein einzelnes Bild sein. Sie ist eine eigenständige Inhaltseinheit, die:

- Ihre Aussage kompakt und leicht verständlich vermittelt.
- An verschiedenen Stellen im Lesefluss der Seite stehen könnte.
- Wesentliche Informationen zur Unterstützung des Haupttextes liefert.

Eine Abbildung kann aus mehreren Bildern, einem Codeausschnitt, Audio, Video, Formeln, einer Tabelle oder etwas anderem bestehen.

### Eine Abbildung erstellen

Nehmen Sie in dieser Aufgabe den fertigen Code aus der vorherigen Aufgabe als Ausgangspunkt und machen Sie daraus eine Abbildung:

1. Klicken Sie im folgenden Codeblock auf **„Play“**, um das Beispiel im MDN Playground zu bearbeiten.
2. Umschließen Sie das `<img>`-Element mit einem {{htmlelement("figure")}}-Element.
3. Kopieren Sie den Text aus dem `title`-Attribut in ein {{htmlelement("figcaption")}}-Element unterhalb des `<img>`-Elements. Entfernen Sie anschließend das `title`-Attribut.

Wenn Sie einen Fehler machen, können Sie Ihre Änderungen im MDN Playground mit der Schaltfläche _Reset_ zurücksetzen. Wenn Sie nicht weiterkommen, finden Sie unter dem Codeblock eine Lösung.

```html live-sample___images-2
<img
  src="dinosaur_small.jpg"
  alt="The head and torso of a dinosaur skeleton; it has a large head with long sharp teeth"
  width="200"
  height="171"
  title="A T-Rex on display in the Manchester University Museum" />
```

{{ EmbedLiveSample('images-2', "100%", 200) }}

<details>
<summary>Klicken Sie hier, um die Lösung anzuzeigen</summary>

Ihr fertiges HTML sollte so aussehen:

```html
<figure>
  <img
    src="dinosaur_small.jpg"
    alt="The head and torso of a dinosaur skeleton; it has a large head with long sharp teeth"
    width="200"
    height="171" />
  <figcaption>
    A T-Rex on display in the Manchester University Museum
  </figcaption>
</figure>
```

</details>

## CSS-Hintergrundbilder

Sie können Bilder auch mit CSS in Webseiten einbinden (und mit JavaScript, aber das ist eine andere Geschichte). Die CSS-Eigenschaft {{cssxref("background-image")}} und die anderen `background-*`-Eigenschaften steuern die Platzierung von Hintergrundbildern. Um beispielsweise jedem Absatz einer Seite ein Hintergrundbild zu geben, könnten Sie Folgendes tun:

```css
p {
  background-image: url("images/dinosaur.jpg");
}
```

Das so eingebundene Bild lässt sich möglicherweise leichter positionieren und steuern als ein HTML-Bild. Warum sollten Sie also überhaupt HTML-Bilder verwenden? Wie oben angedeutet, dienen CSS-Hintergrundbilder ausschließlich der Dekoration. Wenn Sie Ihre Seite optisch aufwerten möchten, ist das völlig in Ordnung. Solche Bilder haben jedoch keinerlei semantische Bedeutung. Sie können keine Textalternativen erhalten, sind für Screenreader unsichtbar und so weiter. Hier liegen die Stärken von HTML-Bildern!

Kurz gesagt: Wenn ein Bild für Ihren Inhalt eine Bedeutung hat, sollten Sie ein HTML-Bild verwenden. Dient es nur der Dekoration, sollten Sie ein CSS-Hintergrundbild verwenden. Auf CSS-Hintergrundbilder gehen wir später in den Core-Modulen ausführlich ein.

## Zusammenfassung

Das war es fürs Erste. Wir haben Bilder und Bildunterschriften ausführlich behandelt.

Im nächsten Artikel finden Sie Aufgaben, mit denen Sie prüfen können, wie gut Sie die Informationen zu HTML-Bildern verstanden und behalten haben.

{{PreviousMenuNext("Learn_web_development/Core/Structuring_content/Structuring_a_page_of_content", "Learn_web_development/Core/Structuring_content/Test_your_skills/Images", "Learn_web_development/Core/Structuring_content")}}
