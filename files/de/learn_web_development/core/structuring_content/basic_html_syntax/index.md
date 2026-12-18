---
title: Grundlegende HTML-Syntax
slug: Learn_web_development/Core/Structuring_content/Basic_HTML_syntax
l10n:
  sourceCommit: 7f12590ecad9194461b33e378e4d83f4c194c661
---

{{NextMenu("Learn_web_development/Core/Structuring_content/Webpage_metadata", "Learn_web_development/Core/Structuring_content")}}

In diesem Artikel behandeln wir die Grundlagen von HTML, einschließlich Terminologie, Syntax und Struktur. Unterwegs lösen Sie einige interaktive Aufgaben, um sich mit dem Schreiben von einfachem HTML vertraut zu machen.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        <a href="/de/docs/Learn_web_development/Getting_started/Environment_setup/Installing_software">Installierte Basissoftware</a> und Grundkenntnisse im <a href="/de/docs/Learn_web_development/Getting_started/Environment_setup/Dealing_with_files">Umgang mit Dateien</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Der Aufbau eines HTML-Elements – Element, öffnendes Tag, Inhalt, schließendes Tag und Attribute.</li>
          <li>Der HTML-Body und seine Funktion als Container für den Seiteninhalt.</li>
          <li>Was leere Elemente sind und wie sie sich von anderen Elementen unterscheiden.</li>
          <li>Warum am Anfang eines HTML-Dokuments ein Doctype benötigt wird, welchem Zweck er ursprünglich diente und dass er heute gewissermaßen ein historisches Relikt ist.</li>
          <li>Verstehen, dass HTML-Elemente korrekt verschachtelt sein müssen.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Was ist HTML?

{{Glossary("HTML", "HTML")}} (HyperText Markup Language) ist eine _Auszeichnungssprache_, die Webbrowsern vorgibt, wie die von Ihnen besuchten Webseiten strukturiert sind. HTML besteht aus einer Reihe von {{Glossary("Element", "Elementen")}}. Mit ihnen können Sie verschiedene Teile eines Inhalts einschließen oder _auszeichnen_, damit sie auf eine bestimmte Weise dargestellt werden oder funktionieren. Die umschließenden {{Glossary("Tag", "Tags")}} können beispielsweise aus einem Inhalt einen Hyperlink zu einer anderen Seite machen oder Wörter kursiv darstellen. Betrachten Sie zum Beispiel die folgende Textzeile:

```plain
My cat is very grumpy
```

Wir könnten festlegen, dass dieser Text ein Absatz ist, indem wir ihn mit Absatz-Tags ({{htmlelement("p")}}) umschließen:

```html
<p>My cat is very grumpy</p>
```

Oder wir könnten festlegen, dass dieser Text eine Überschrift der obersten Ebene ist, indem wir ihn mit [`<h1>`](/de/docs/Web/HTML/Reference/Elements/Heading_Elements)-Tags umschließen:

```html
<h1>My cat is very grumpy</h1>
```

HTML steht in Textdateien, die **HTML-Dokumente** oder einfach **Dokumente** heißen und die Dateiendung `.html` haben. Wenn wir bisher von Webseiten gesprochen haben: Ein HTML-Dokument enthält den Inhalt einer Webseite und legt ihre Struktur fest.

Die häufigste HTML-Datei, der Sie begegnen werden, ist `index.html`. Sie enthält üblicherweise den Inhalt der Startseite einer Website. Häufig enthalten auch Unterordner eigene `index.html`-Dateien, sodass eine Website an verschiedenen Stellen mehrere Indexdateien haben kann.

> [!NOTE]
> Bei Tags in HTML spielt die Groß- und Kleinschreibung keine Rolle. Sie können also in Groß- oder Kleinbuchstaben geschrieben werden. Ein {{htmlelement("title")}}-Tag kann beispielsweise als `<title>`, `<TITLE>`, `<Title>`, `<TiTlE>` usw. geschrieben werden und funktioniert trotzdem. Für einheitlichen und gut lesbaren Code empfiehlt es sich jedoch, alle Tags kleinzuschreiben.

## Aufbau eines HTML-Elements

Sehen wir uns das Absatz-Element aus dem vorherigen Abschnitt genauer an:

![Ein Codebeispiel, das den Aufbau eines HTML-Elements zeigt: <p> My cat is very grumpy </p>.](grumpy-cat-small.png)

Unser vollständiges Element besteht aus:

- **Dem öffnenden Tag:** Es besteht aus dem Namen des Elements (in diesem Beispiel _p_ für Absatz), der von spitzen Klammern umschlossen ist. Das öffnende Tag kennzeichnet die Stelle, an der das Element beginnt beziehungsweise wirksam wird. In diesem Beispiel steht es vor dem Absatztext.
- **Dem Inhalt:** Das ist der Inhalt des Elements. In diesem Beispiel ist es der Absatztext „My cat is very grumpy“.
- **Dem schließenden Tag:** Es entspricht dem öffnenden Tag, enthält aber vor dem Elementnamen zusätzlich einen Schrägstrich. Es kennzeichnet die Stelle, an der das Element endet. Ein fehlendes schließendes Tag ist ein häufiger Anfängerfehler und kann zu ungewöhnlichen Ergebnissen führen.

> [!NOTE]
> Eine interaktive Erklärung zu HTML-Tags finden Sie im [HTML tags](https://scrimba.com/learn-html-and-css-c0p/~02?via=mdn)-Scrim unseres Lernpartners Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup>.

### Ihr erstes HTML-Element erstellen

Üben Sie nun, eigene HTML-Elemente zu schreiben:

1. Klicken Sie im folgenden Codeblock auf **„Play“**, um das Beispiel im MDN Playground zu bearbeiten.
2. Umschließen Sie die Textzeile mit den Tags `<em>` und `</em>`. Um _das Element zu öffnen_, setzen Sie das öffnende Tag (`<em>`) an den Anfang der Zeile. Um _das Element zu schließen_, setzen Sie das schließende Tag (`</em>`) an das Ende der Zeile. Der dargestellte Text sollte dadurch kursiv erscheinen.
3. Wenn Sie experimentieren möchten, recherchieren Sie [weitere HTML-Elemente](/de/docs/Web/HTML/Reference/Elements) und wenden Sie sie auf das Textbeispiel an.

Falls Sie einen Fehler machen, können Sie Ihre Änderungen im MDN Playground mit der Schaltfläche _Reset_ zurücksetzen. Wenn Sie nicht weiterkommen, können Sie sich unter dem Codeblock die Lösung ansehen.

```html live-sample___basic_html_1
This is my text.
```

{{ EmbedLiveSample('basic_html_1', "100%", 60) }}

<details>
<summary>Klicken Sie hier, um die Lösung anzuzeigen</summary>

Ihre fertige HTML-Zeile sollte so aussehen:

```html
<em>This is my text.</em>
```

</details>

### Elemente verschachteln

Elemente können innerhalb anderer Elemente stehen. Das nennt man _Verschachtelung_. Wenn wir ausdrücken möchten, dass unsere Katze **sehr** mürrisch ist, könnten wir das Wort _very_ mit einem {{htmlelement("strong")}}-Element umschließen. Dadurch erhält das Wort eine stärkere Textformatierung:

```html
<p>My cat is <strong>very</strong> grumpy.</p>
```

In diesem Codeblock ist der gesamte Text „My cat is very grumpy.“ als Absatz definiert. Das Wort „very“ ist zusätzlich als besonders wichtig gekennzeichnet.

Bei der Verschachtelung gibt es eine richtige und eine falsche Vorgehensweise. Im obigen Codeblock öffnen wir zuerst das `<p>`-Element und dann das `<strong>`-Element. Für eine korrekte Verschachtelung schließen wir zuerst das `<strong>`-Element und danach das `<p>`-Element.

Das folgende Beispiel zeigt eine _falsche_ Verschachtelung:

```html-nolint example-bad
<p>My cat is <strong>very grumpy.</p></strong>
```

**Tags müssen so geöffnet und geschlossen werden, dass die Elemente vollständig ineinander oder außerhalb voneinander liegen.** Da sich die Elemente im vorherigen Codeblock überschneiden, muss der Browser erraten, was Sie beabsichtigt haben. Das kann zu unerwarteten Ergebnissen führen.

### Leere Elemente

Nicht alle Elemente bestehen aus einem öffnenden Tag, Inhalt und einem schließenden Tag. Manche Elemente bestehen aus einem einzigen Tag, das üblicherweise dazu dient, etwas in das Dokument einzufügen oder einzubetten. Solche Elemente heißen {{Glossary("void_element", "leere Elemente")}}. Das bedeutet, dass sie keinen weiteren HTML-Inhalt enthalten können.

Das {{htmlelement("br")}}-Element fügt beispielsweise einen Zeilenumbruch in einen Text ein, sodass dieser über mehrere Zeilen verteilt wird:

```html live-sample___void-example
<p>
  This is a single paragraph, but we are going to <br />break it onto two lines.
</p>
```

Das wird folgendermaßen dargestellt:

{{ EmbedLiveSample('void-example', "100%", 100) }}

> [!NOTE]
> In manchen HTML-Beispielen sehen Sie am Ende des Tags eines leeren Elements einen zusätzlichen `/`, zum Beispiel `<br />`. Das ist eine andere Schreibweise der Auszeichnungssyntax und nicht falsch. Dieser „schließende Schrägstrich“ ist jedoch nicht erforderlich.

## Attribute

Elemente können auch Attribute haben. Attribute sehen so aus:

![Absatz-Tag mit hervorgehobenem Attribut 'class="editor-note"'](grumpy-cat-attribute-small.png)

Attribute enthalten zusätzliche Informationen über das Element, die nicht zu seinem Inhalt gehören. Das Attribut **`class`** stellt einen identifizierenden Namen bereit, mit dem das Element für Formatierungen (CSS) oder Skripte (JavaScript) angesprochen werden kann.

Ein Attribut sollte Folgendes aufweisen:

- Ein Leerzeichen zwischen dem Attribut und dem Elementnamen. Wenn ein Element mehrere Attribute hat, sollten diese ebenfalls durch Leerzeichen getrennt sein.
- Den Attributnamen, gefolgt von einem Gleichheitszeichen (`=`).
- Einen Attributwert, der in Anführungszeichen eingeschlossen ist.

### Einem Element Attribute hinzufügen

Nun sind Sie wieder an der Reihe. In diesem Abschnitt beschäftigen Sie sich mit dem {{htmlelement("img")}}-Element, das ein Bild auf der Seite anzeigt. Das `<img>`-Element kann mehrere Attribute haben, darunter:

- `src`: Ein **erforderliches** Attribut, das die {{Glossary("URL", "URL")}} (Webadresse) des Bildes angibt. Zum Beispiel: `src="https://mdn.github.io/shared-assets/images/examples/fx-nightly-512.png"`.
- `alt`: Gibt eine Textbeschreibung des Bildes für Personen an, die es nicht sehen können. Zum Beispiel: `alt="The Firefox Nightly icon"`. Dieses Attribut ist technisch nicht erforderlich. Sie sollten aber für alle Bilder, die eine Bedeutung vermitteln und nicht nur dekorativ sind, eine Textbeschreibung angeben.
- `width`: Gibt die Breite des Bildes in Pixeln an. Zum Beispiel: `width="300"`.
- `height`: Gibt die Höhe des Bildes in Pixeln an. Zum Beispiel: `height="300"`.

Führen Sie die folgenden Schritte aus, um die Aufgabe abzuschließen:

1. Klicken Sie im folgenden Codeblock auf **„Play“**, um das Beispiel im MDN Playground zu bearbeiten.
2. Suchen Sie online nach einem Bild, das Ihnen gefällt, klicken Sie mit der rechten Maustaste darauf und wählen Sie _Bildlink/Bildadresse kopieren_. Alternativ können Sie die oben angegebene Bild-URL kopieren.
3. Fügen Sie im MDN Playground dem `<img>`-Element das Attribut `src` hinzu und setzen Sie dessen Wert auf die URL aus Schritt 2.
4. Setzen Sie das Attribut `alt` auf eine passende Beschreibung des Bildes.
5. Setzen Sie das Attribut `width` beispielsweise auf `300`, damit Sie das Bild im Ausgabebereich besser sehen können. Passen Sie den Wert bei Bedarf an.

Falls Sie einen Fehler machen, können Sie Ihre Änderungen im MDN Playground mit der Schaltfläche _Reset_ zurücksetzen. Wenn Sie nicht weiterkommen, können Sie sich unter dem Codeblock die Lösung ansehen.

```html live-sample___basic_html_2
<img />
```

{{ EmbedLiveSample('basic_html_2', "100%", 60) }}

<details>
<summary>Klicken Sie hier, um die Lösung anzuzeigen</summary>

Ihr fertiges HTML-Element sollte ungefähr so aussehen:

```html
<img
  src="https://mdn.github.io/shared-assets/images/examples/fx-nightly-512.png"
  alt="A description of the image"
  width="300" />
```

</details>

### Boolesche Attribute

Manchmal werden HTML-Attribute ohne Wert geschrieben. Diese heißen {{Glossary("Boolean/HTML", "boolesche Attribute")}}. Wenn ein boolesches Attribut vorhanden ist, wird sein Wert als `true` behandelt – unabhängig davon, welcher Wert ihm zugewiesen wurde oder ob überhaupt ein Wert angegeben ist. Fehlt das Attribut in einem HTML-Tag, wird sein Wert als `false` behandelt.

Betrachten Sie beispielsweise das Attribut [`disabled`](/de/docs/Web/HTML/Reference/Elements/input#disabled). Sie können es {{htmlelement("input")}}-Elementen eines Formulars zuweisen, um zu verhindern, dass Benutzer dort Daten eingeben:

```html live-sample___boolean-example
<label for="first-input">This input is disabled</label>
<input id="first-input" type="text" disabled="disabled" />
<br />
```

Als Kurzform können Sie das Attribut `disabled` auch ohne Wert schreiben:

```html live-sample___boolean-example
<label for="second-input">This input is also disabled</label>
<input id="second-input" type="text" disabled />
<br />
```

Zum Vergleich zeigen wir außerdem ein nicht deaktiviertes `<input>`-Element. Beachten Sie, dass die deaktivierten `input`-Elemente in der folgenden Darstellung etwas ausgegraut sind:

```html live-sample___boolean-example
<label for="third-input">This input isn't disabled; you can type into it</label>
<input id="third-input" type="text" />
```

Die obigen HTML-Ausschnitte werden so dargestellt:

{{ EmbedLiveSample('boolean-example', "100%", 100) }}

> [!NOTE]
> Mit den {{htmlelement("label")}}-Elementen im obigen Code können beschreibende Beschriftungen mit Formularelementen verknüpft werden. Wir haben sie eingefügt, weil dies empfehlenswert ist und die Eingabefelder dadurch besser voneinander abgegrenzt sind.

### Anführungszeichen um Attributwerte weglassen

Unter bestimmten Umständen können Sie die Anführungszeichen um Attributwerte weglassen. Da dies unter anderen Umständen jedoch Ihre Auszeichnung beschädigen kann, empfehlen wir Ihnen, **immer** Anführungszeichen zu verwenden. Sehen wir uns an, warum.

Das Element im folgenden Codeausschnitt, {{htmlelement("a")}}, heißt **Anker**. Anker umschließen Text und machen ihn zu einem Link. Das Attribut `href` gibt die URL an, auf die der Link verweist. Die Anführungszeichen um den unten gezeigten Wert des Attributs `href` können Sie ohne negative Folgen weglassen, da er keine Leerzeichen enthält:

```html
<a href=https://www.mozilla.org/>favorite website</a>
```

Wenn ein Attributwert _Leerzeichen enthält_, führt das Weglassen der Anführungszeichen jedoch schnell zu Problemen. Betrachten Sie das folgende Attribut `title`. Es enthält eine Beschreibung der verlinkten Seite („The Mozilla homepage“), die als Tooltip erscheinen soll, wenn der Mauszeiger über dem Link steht.

```html-nolint example-bad live-sample___bad-no-quotes
<a href=https://www.mozilla.org/ title=The Mozilla homepage>favorite website</a>
```

Da der Wert des Attributs `title` nicht in Anführungszeichen steht, interpretiert der Browser ihn als drei Attribute: ein Attribut `title` mit dem Wert `The` sowie zwei boolesche Attribute – `Mozilla` und `homepage`. Das ist offensichtlich nicht beabsichtigt! Wenn Sie ein Gerät mit Mauszeiger verwenden, können Sie den Zeiger über den Link bewegen, um den Tooltip anzuzeigen. Statt des beabsichtigten Textes „The Mozilla homepage“ sehen Sie dort nur „The“.

{{ EmbedLiveSample('bad-no-quotes', 700, 100) }}

Setzen Sie Attributwerte immer in Anführungszeichen. Das vermeidet Fehler und unbeabsichtigtes Verhalten und macht den Code besser lesbar.

### Einfache oder doppelte Anführungszeichen?

In diesem Artikel haben wir alle Attributwerte in doppelte Anführungszeichen gesetzt. In anderem HTML-Code können Ihnen jedoch auch einfache Anführungszeichen begegnen. Das ist eine Stilfrage. Sie können die Variante wählen, die Sie bevorzugen. Diese beiden Zeilen sind gleichwertig:

```html-nolint
<a href='https://www.example.com'>A link to my example.</a>

<a href="https://www.example.com">A link to my example.</a>
```

Achten Sie darauf, einfache und doppelte Anführungszeichen nicht zu vermischen. Im folgenden Beispiel werden sie vermischt. Das führt zu Fehlern, weil der Wert des Attributs `href` aus Sicht des Browsers nicht abgeschlossen wurde:

```html-nolint example-bad
<a href="https://www.example.com'>A link to my example.</a>
```

Wenn Sie eine Art von Anführungszeichen verwenden, können Sie die jeweils andere Art _innerhalb_ Ihrer Attributwerte verwenden. Das funktioniert:

```html
<a href="https://www.example.com" title="Isn't this fun?">
  A link to my example.
</a>
```

Um Anführungszeichen innerhalb gleichartiger Anführungszeichen zu verwenden – also einfache innerhalb einfacher oder doppelte innerhalb doppelter –, können Sie [Zeichenreferenzen](#character_references_including_special_characters_in_html) verwenden. Das folgende Beispiel funktioniert nicht:

```html-nolint example-bad
<a href="https://www.example.com" title="An "interesting" reference">A link to my example.</a>
```

Stattdessen müssen Sie es so schreiben:

```html-nolint
<a href="https://www.example.com" title="An &quot;interesting&quot; reference">A link to my example.</a>
```

## Aufbau eines HTML-Dokuments

Einzelne HTML-Elemente sind für sich genommen nicht besonders nützlich. Sehen wir uns nun an, wie einzelne Elemente zusammen eine vollständige HTML-Seite bilden.

Das folgende Beispiel zeigt eine sehr einfache vollständige Webseite:

```html
<!doctype html>
<html lang="en-US">
  <head>
    <meta charset="utf-8" />
    <title>My test page</title>
  </head>
  <body>
    <p>This is my page</p>
  </body>
</html>
```

Das Beispiel besteht aus folgenden Teilen:

1. `<!doctype html>`: Der Doctype. In den Anfangsjahren von HTML (1991–1992) sollten Doctypes auf ein Regelwerk verweisen, das eine HTML-Seite erfüllen musste, um als gültiges HTML zu gelten. Früher sahen Doctypes etwa so aus:

   ```html
   <!doctype html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
   ```

   Heute ist der Doctype ein historisches Relikt, das dennoch enthalten sein muss, damit alles andere korrekt funktioniert. `<!doctype html>` ist die kürzeste Zeichenfolge, die als gültiger Doctype zählt, und sollte am Anfang jeder Webseite stehen. Mehr müssen Sie dazu nicht wissen!

2. `<html></html>`: Das {{htmlelement("html")}}-Element. Es umschließt den gesamten Inhalt der Seite und wird manchmal als Wurzelelement bezeichnet.
3. `<head></head>`: Das {{htmlelement("head")}}-Element. Es dient als Container für Informationen über die Seite, die _nicht_ zu den für Benutzer sichtbaren Inhalten gehören. Dazu können Schlüsselwörter und eine Seitenbeschreibung für Suchergebnisse, CSS zur Gestaltung der Inhalte, Angaben zur Zeichenkodierung und mehr gehören. Im nächsten Artikel erfahren Sie mehr über den Head einer Seite.
4. `<meta charset="utf-8">`: Ein {{htmlelement("meta")}}-Element. Es steht für Metadaten, die die Seite beschreiben. Das Attribut [`charset`](/de/docs/Web/HTML/Reference/Elements/meta#charset) gibt die Zeichenkodierung des Dokuments an. UTF-8 umfasst die meisten Zeichen der überwiegenden Mehrheit der menschlichen Schriftsprachen. Dadurch kann die Seite verschiedene Sprachen korrekt anzeigen. Es gibt keinen Grund, diese Angabe wegzulassen; sie kann später einige Probleme verhindern.
5. `<title></title>`: Das {{htmlelement("title")}}-Element. Es legt den Titel der Seite fest, der im Browser-Tab erscheint, in dem die Seite geladen ist. Der Seitentitel wird auch zur Beschreibung der Seite verwendet, wenn ein Lesezeichen für sie gesetzt wird.
6. `<body></body>`: Das {{htmlelement("body")}}-Element. Es enthält _alle_ auf der Seite angezeigten Inhalte, darunter Text, Bilder, Videos, Spiele, abspielbare Audiodateien und mehr.

### Ein HTML-Dokument um einige Bestandteile erweitern

Jetzt sollen Sie üben, etwas umfangreicheren HTML-Inhalt zu schreiben. Dazu haben Sie zwei Möglichkeiten: Sie können das HTML auf Ihrem lokalen Computer erstellen oder wie in den vorherigen Beispielen den MDN Playground verwenden.

#### Beispiel vorbereiten

- Auf Ihrem lokalen Computer:
  1. Kopieren Sie das HTML-Seitenbeispiel aus dem vorherigen Abschnitt und fügen Sie es in eine neue Datei in Ihrem Code-Editor ein. Diese [einfache HTML-Vorlage](https://github.com/mdn/learning-area/blob/main/html/introduction-to-html/getting-started/index.html) finden Sie auch in unserem GitHub-Repository.
  2. Nehmen Sie die in der [Anleitung](#anleitung_zum_beispiel) beschriebenen Änderungen an der Seite vor.
  3. Speichern Sie die Datei als `index.html` und öffnen Sie sie in einem neuen Browser-Tab, um das Ergebnis zu sehen.
- Im MDN Playground: Klicken Sie im Ausgabebereich unten auf **„Play“**, um das Beispiel zu bearbeiten, und folgen Sie dann der [Anleitung](#anleitung_zum_beispiel). Falls Sie einen Fehler machen, können Sie Ihre Änderungen mit der Schaltfläche _Reset_ zurücksetzen.

```html hidden live-sample___basic_html_3
<!doctype html>
<html lang="en-US">
  <head>
    <meta charset="utf-8" />
    <title>My test page</title>
  </head>
  <body>
    <p>This is my page</p>
  </body>
</html>
```

{{ EmbedLiveSample('basic_html_3', "100%", 60) }}

#### Anleitung zum Beispiel

Führen Sie die folgenden Schritte aus:

1. Fügen Sie direkt unter dem öffnenden Tag des {{htmlelement("body")}}-Elements eine Hauptüberschrift für das Dokument ein. Sie sollte von einem öffnenden `<h1>`- und einem schließenden `</h1>`-Tag umschlossen sein.
2. Ändern Sie den Absatztext, sodass er ein Thema behandelt, das Sie interessant finden.
3. Heben Sie wichtige Wörter fett hervor, indem Sie sie mit einem {{htmlelement("strong")}}-Element umschließen.
4. Fügen Sie Ihrem Absatz zwei Links hinzu. Verwenden Sie dazu das {{htmlelement("a")}}-Element.
5. Fügen Sie unterhalb des Absatzes ein Bild in Ihr Dokument ein, wie [zuvor erklärt](#einem_element_attribute_hinzufügen). Falls es zu groß ist, fügen Sie ein Attribut `width` hinzu, um es zu verkleinern.

Wenn Sie nicht weiterkommen, können Sie sich hier eine mögliche Lösung ansehen:

<details>
<summary>Klicken Sie hier, um die Lösung anzuzeigen</summary>

Der Inhalt des Body Ihres fertigen HTML-Dokuments sollte ungefähr so aussehen:

```html
<h1>Some music</h1>
<p>
  I really enjoy <strong>playing the drums</strong>. One of my favorite drummers
  is Neal Peart, who used to play in the band
  <a href="https://en.wikipedia.org/wiki/Rush_%28band%29">Rush</a>. My favorite
  Rush album is currently
  <a href="https://www.deezer.com/album/942295">Moving Pictures</a>.
</p>
<img
  src="https://www.cygnus-x1.net/links/rush/images/albums/sectors/sector2-movingpictures-cover-s.jpg"
  alt="Rush Moving Pictures album cover"
  width="300" />
```

</details>

## Leerraum in HTML

In den vorherigen Beispielen haben wir viel Leerraum im Code verwendet. Meistens ist er völlig optional und dient vor allem dazu, den Code besser lesbar zu machen. Diese beiden Codeausschnitte sind beispielsweise gleichwertig:

```html-nolint live-sample___whitespace-example
<p id="noWhitespace">Dogs are silly.</p>

<p id="whitespace">Dogs
    are
        silly.</p>
```

Beide werden genau gleich dargestellt:

{{ EmbedLiveSample('whitespace-example', 700, 100) }}

Bei fast allen Elementen – es gibt Ausnahmen wie {{htmlelement("pre")}} – reduziert der HTML-Parser bei der Darstellung jede Folge von Leerraum innerhalb des Elementinhalts auf ein einzelnes Leerzeichen, unabhängig davon, wie viel Leerraum Sie verwendet haben.

Welchen Stil Sie für die Formatierung Ihres Codes bevorzugen, bleibt Ihnen überlassen. Üblich ist es, jedes verschachtelte Element um zwei Leerzeichen weiter einzurücken als das Element, in dem es steht. Diesen Stil verwenden wir auch auf MDN.

Zum Beispiel:

```html
<section>
  <div>
    <p>A paragraph of content.</p>
  </div>
</section>
```

## Zeichenreferenzen: Sonderzeichen in HTML einfügen

In HTML sind die Zeichen `<`, `>`, `"`, `'` und `&` Sonderzeichen. Sie sind Teil der HTML-Syntax selbst. Wie können Sie diese Sonderzeichen also in Ihren Text einfügen? Wie können Sie beispielsweise ein kaufmännisches Und-Zeichen oder ein Kleiner-als-Zeichen direkt in Ihrem Inhalt verwenden, ohne dass es als Code interpretiert wird?

Dazu verwenden Sie {{Glossary("character_reference", "Zeichenreferenzen")}}. Das sind spezielle Codes, die Zeichen für genau solche Fälle darstellen. Jede Zeichenreferenz beginnt mit einem kaufmännischen Und-Zeichen (&) und endet mit einem Semikolon (;).

| Zeichen | Entsprechende Zeichenreferenz |
| ------- | ----------------------------- |
| <       | `&lt;`                        |
| >       | `&gt;`                        |
| "       | `&quot;`                      |
| '       | `&apos;`                      |
| &       | `&amp;`                       |

Zeichenreferenzen lassen sich recht leicht merken, weil ihr Text eine Abkürzung für den englischen Namen des Zeichens ist – zum Beispiel „lt“ für „less than“, „quot“ für „quotation“ und „amp“ für „ampersand“. Weitere Informationen finden Sie in der [Liste der XML- und HTML-Zeichenreferenzen](https://en.wikipedia.org/wiki/List_of_XML_and_HTML_character_entity_references) (Wikipedia).

Das folgende Beispiel enthält zwei Absätze:

```html-nolint live-sample___entity-ref-example
<p>In HTML, you define a paragraph using the <p> element.</p>

<p>In HTML, you define a paragraph using the &lt;p&gt; element.</p>
```

Sie werden so dargestellt:

{{ EmbedLiveSample('entity-ref-example', 700, 150) }}

Sie sehen, dass der erste Absatz nicht wie beabsichtigt dargestellt wird, weil der Browser das zweite `<p>` als Beginn eines neuen Absatzes interpretiert. Der zweite Absatz wird korrekt dargestellt, weil die spitzen Klammern des Inhalts „&lt;p&gt;“ durch Zeichenreferenzen repräsentiert werden.

> [!NOTE]
> Für andere Symbole müssen Sie keine Zeichenreferenzen verwenden. Moderne Browser können die Zeichen selbst problemlos verarbeiten, solange die [Zeichenkodierung Ihres HTML-Dokuments auf UTF-8 eingestellt ist](/de/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata#specifying_your_documents_character_encoding).

## HTML-Kommentare

HTML bietet eine Möglichkeit, Kommentare in den Code zu schreiben. Browser stellen Kommentare nicht dar; ihr Inhalt ist für Benutzer daher unsichtbar. Mit Kommentaren können Sie Notizen in Ihren Code aufnehmen und erklären, wie er funktioniert. Das ist hilfreich, wenn Sie nach längerer Zeit zu einer Codebasis zurückkehren und sich nicht mehr an alles erinnern oder wenn jemand daran arbeitet, der den Code noch nie gesehen hat.

Um einen HTML-Kommentar zu schreiben, umschließen Sie ihn wie unten gezeigt mit den speziellen Markierungen `<!--` und `-->`:

```html live-sample___comment-example
<p>I'm not inside a comment</p>

<!-- <p>I am!</p> -->
```

Dieser Code wird folgendermaßen dargestellt:

{{ EmbedLiveSample('comment-example', 700, 100) }}

In der Live-Ausgabe wird nur der erste Absatz angezeigt. Die zweite Zeile wird nicht dargestellt, weil sie ein HTML-Kommentar ist.

> [!NOTE]
> HTML-Kommentare werden zwar nicht auf der Webseite angezeigt, sind aber weiterhin im Quellcode der Seite sichtbar. Diesen kann jeder mit den [Entwicklerwerkzeugen](/de/docs/Learn_web_development/Howto/Tools_and_setup/What_are_browser_developer_tools) seines Browsers einsehen. Nehmen Sie daher niemals sensible Informationen in HTML-Kommentare auf.

## Zusammenfassung

Sie haben das Ende des Artikels erreicht! Wir hoffen, Ihnen hat dieser Rundgang durch die HTML-Grundlagen gefallen.

Sie sollten jetzt verstehen, wie HTML aussieht und in seinen Grundzügen funktioniert. Außerdem sollten Sie einige Elemente und Attribute selbst schreiben können. Die folgenden Artikel dieses Moduls vertiefen einige der hier vorgestellten Themen und behandeln weitere Themen.

> [!NOTE]
> Wenn Sie mehr über HTML lernen, sollten Sie auch die Grundlagen von [CSS](/de/docs/Learn_web_development/Core/Styling_basics) kennenlernen. Mit dieser Sprache werden Webseiten gestaltet, etwa indem Farben, Schriftarten und Abstände geändert werden. HTML und CSS werden auf den meisten Webseiten gemeinsam verwendet. Deshalb kann es sinnvoll sein, beide gleichzeitig zu lernen.

{{NextMenu("Learn_web_development/Core/Structuring_content/Webpage_metadata", "Learn_web_development/Core/Structuring_content")}}
