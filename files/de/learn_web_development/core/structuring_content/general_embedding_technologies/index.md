---
title: Von object zu iframe – allgemeine Technologien zum Einbetten
short-title: Technologien zum Einbetten
slug: Learn_web_development/Core/Structuring_content/General_embedding_technologies
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

Beim Einbetten von Medien in Webseiten denken Entwickler häufig an Bilder, Videos und Audioinhalte. In diesem Artikel betrachten wir einige Elemente, mit denen Sie eine Vielzahl von Inhaltstypen in Ihre Webseiten einbetten können: die Elemente {{htmlelement("iframe")}}, {{htmlelement("embed")}} und {{htmlelement("object")}}. Mit ihnen lassen sich externe Ressourcen wie andere Webseiten und PDF-Dateien einbetten.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        <a
          href="/de/docs/Learn_web_development/Getting_started/Environment_setup/Installing_software"
          >Grundlegende Software ist installiert</a
        >, Grundkenntnisse im
        <a
          href="/de/docs/Learn_web_development/Getting_started/Environment_setup/Dealing_with_files"
          >Umgang mit Dateien</a
        > und Vertrautheit mit den <a href="/de/docs/Learn_web_development/Core/Structuring_content"
          >HTML-Grundlagen</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Ziel:</th>
      <td>
        Lernen, wie Sie mit {{htmlelement("object")}}, {{htmlelement("embed")}}
        und {{htmlelement("iframe")}} Inhalte wie PDF-Dokumente und andere
        Webseiten in Webseiten einbetten.
      </td>
    </tr>
  </tbody>
</table>

## Eine kurze Geschichte des Einbettens

Vor langer Zeit war es im Web beliebt, Websites mithilfe von **Frames** zu erstellen – kleinen Teilen einer Website, die in einzelnen HTML-Seiten gespeichert waren. Diese wurden in ein übergeordnetes Dokument namens **Frameset** eingebettet. Darin ließ sich festlegen, welchen Bildschirmbereich jeder Frame ausfüllte, ähnlich wie bei der Festlegung der Breite von Tabellenspalten und der Höhe von Tabellenzeilen. Mitte bis Ende der 90er-Jahre galten Frames als besonders angesagt. Es gab Hinweise darauf, dass die Aufteilung einer Webseite in kleinere Teile die Downloadgeschwindigkeit verbesserte – was bei den damals langsamen Netzwerkverbindungen besonders auffiel. Frames brachten jedoch viele Probleme mit sich, die mit steigenden Netzwerkgeschwindigkeiten ihre Vorteile bei Weitem überwogen. Deshalb werden sie heute nicht mehr verwendet.

Etwas später (Ende der 90er- und Anfang der 2000er-Jahre) wurden Plugin-Technologien wie {{Glossary("Java", "Java-Applets")}} und {{Glossary("Adobe_Flash", "Flash")}} sehr beliebt. Damit konnten Webentwickler umfangreiche Inhalte wie Videos und Animationen in Webseiten einbetten, was mit HTML allein damals nicht möglich war. Zum Einbetten dienten Elemente wie {{htmlelement("object")}} und das seltener verwendete {{htmlelement("embed")}}. Zu ihrer Zeit waren sie sehr nützlich. Wegen zahlreicher Probleme, unter anderem bei Barrierefreiheit, Sicherheit und Dateigröße, werden sie inzwischen kaum noch verwendet. Heutzutage unterstützen die großen Browser Plugins wie Flash nicht mehr.

Schließlich kam das Element {{htmlelement("iframe")}} hinzu (neben weiteren Möglichkeiten zum Einbetten von Inhalten wie {{htmlelement("canvas")}}, {{htmlelement("video")}} usw.). Damit lässt sich ein vollständiges Webdokument in ein anderes einbetten, ähnlich wie ein {{htmlelement("img")}} oder ein vergleichbares Element. Diese Möglichkeit wird auch heute noch regelmäßig genutzt.

Nach diesem geschichtlichen Rückblick sehen wir uns an, wie einige dieser Elemente verwendet werden.

## Klassische Einsatzmöglichkeiten des Einbettens ausprobieren

In diesem Artikel beginnen wir direkt mit einer Übung, damit Sie sofort einen Eindruck davon bekommen, wofür Technologien zum Einbetten nützlich sind. [YouTube](https://www.youtube.com/) ist fast allen bekannt, doch viele kennen nicht alle dort verfügbaren Funktionen zum Teilen von Inhalten.

1. Öffnen Sie zunächst den [MDN Playground](/en-US/play).
2. Nun sehen wir uns an, wie Sie mit einem {{htmlelement("iframe")}} ein YouTube-Video in eine beliebige Seite einbetten können.
   1. Rufen Sie YouTube auf und suchen Sie ein Video, das Ihnen gefällt.
   2. Unter dem Video finden Sie die Schaltfläche _Teilen_. Wählen Sie sie aus, um die Optionen zum Teilen anzuzeigen.
   3. Wählen Sie _Einbetten_ aus. Daraufhin wird Ihnen `<iframe>`-Code angezeigt – kopieren Sie ihn.
   4. Fügen Sie ihn im Playground in den Bereich _HTML_ ein und sehen Sie sich das Ergebnis in der Ausgabe an.
3. Als Zusatzaufgabe können Sie auch eine [Google-Karte](https://www.google.com/maps/) im Playground einbetten:
   1. Rufen Sie Google Maps auf und suchen Sie eine Karte, die Ihnen gefällt.
   2. Klicken Sie oben links in der Benutzeroberfläche auf das „Hamburger-Menü“ (die drei waagerechten Linien).
   3. Wählen Sie _Karte teilen oder einbetten_ aus.
   4. Wählen Sie _Karte einbetten_ aus. Daraufhin erhalten Sie `<iframe>`-Code – kopieren Sie ihn.
   5. Fügen Sie ihn im Playground in den Bereich _HTML_ ein und sehen Sie sich das Ergebnis in der Ausgabe an.

Falls Ihnen ein Fehler unterläuft, können Sie den Playground jederzeit mit der Schaltfläche _Zurücksetzen_ zurücksetzen.

## Webseiten mit iframes einbetten

Das war einfach und hat Spaß gemacht, oder? {{htmlelement("iframe")}}-Elemente dienen dazu, andere Webdokumente in das aktuelle Dokument einzubetten. Das eignet sich gut, um Inhalte von Drittanbietern in Ihre Website einzubinden, über die Sie möglicherweise keine direkte Kontrolle haben und für die Sie keine eigene Lösung implementieren möchten – beispielsweise Videos von Online-Videoplattformen, Kommentarsysteme wie [Disqus](https://disqus.com/), Karten von Online-Kartendiensten oder Werbebanner. Selbst die interaktiv bearbeitbaren Beispiele, die Sie in diesem Kurs verwendet haben, sind mit `<iframe>`-Elementen umgesetzt.

Bevor wir uns der Verwendung von `<iframe>`-Elementen zuwenden, sollten Sie einige Sicherheitsaspekte kennen.
Angenommen, Sie möchten das MDN-Glossar mit dem Element {{htmlelement("iframe")}} in eine Ihrer Webseiten einbinden. Dann könnten Sie etwas wie im folgenden Codebeispiel versuchen.
Wenn Sie den folgenden Code in eine Ihrer Seiten einfügen, sehen Sie zu Ihrer Überraschung möglicherweise eine Fehlermeldung statt der Glossarseite:

```html
<iframe
  src="https://developer.mozilla.org/en-US/docs/Glossary"
  width="100%"
  height="500"
  allowfullscreen
  sandbox>
</iframe>
```

```css
iframe {
  border: none;
}
```

In der Konsole Ihres Browsers sehen Sie eine Fehlermeldung wie diese:

```plain
Refused to display 'https://developer.mozilla.org/' in a frame because it set 'X-Frame-Options' to 'deny'.
```

Im Abschnitt [Sicherheitsaspekte](#sicherheitsaspekte) weiter unten erfahren Sie genauer, warum dieser Fehler auftritt. Sehen wir uns zunächst an, was unser Code bewirkt.

Das Beispiel enthält die grundlegenden Angaben, die für die Verwendung eines `<iframe>` erforderlich sind:

- [`border: none`](/de/docs/Web/CSS/Reference/Properties/border)
  - : Falls verwendet, wird das `<iframe>` ohne umgebenden Rahmen angezeigt. Andernfalls zeigen Browser das `<iframe>` standardmäßig mit einem Rahmen an, was in der Regel unerwünscht ist.
- [`allowfullscreen`](/de/docs/Web/HTML/Reference/Elements/iframe#allowfullscreen)
  - : Wenn dieses Attribut gesetzt ist, kann das `<iframe>` mithilfe der [Fullscreen API](/de/docs/Web/API/Fullscreen_API) im Vollbildmodus angezeigt werden (was etwas über den Rahmen dieses Artikels hinausgeht).
- [`src`](/de/docs/Web/HTML/Reference/Elements/iframe#src)
  - : Wie bei {{htmlelement("video")}}/{{htmlelement("img")}} enthält dieses Attribut einen Pfad zur URL des einzubettenden Dokuments.
- [`width`](/de/docs/Web/HTML/Reference/Elements/iframe#width) und [`height`](/de/docs/Web/HTML/Reference/Elements/iframe#height)
  - : Diese Attribute legen die gewünschte Breite und Höhe des iframe fest.
- [`sandbox`](/de/docs/Web/HTML/Reference/Elements/iframe#sandbox)
  - : Dieses Attribut wird von etwas neueren Browsern unterstützt als die übrigen `<iframe>`-Funktionen (z. B. ab IE 10) und fordert strengere Sicherheitseinstellungen an. Darauf gehen wir im nächsten Abschnitt näher ein.

> [!NOTE]
> Um die Geschwindigkeit zu verbessern, empfiehlt es sich, das Attribut `src` des iframe erst mit JavaScript zu setzen, nachdem der Hauptinhalt geladen wurde. Dadurch ist Ihre Seite früher nutzbar und ihre offiziell gemessene Ladezeit sinkt (eine wichtige {{Glossary("SEO", "SEO")}}-Kennzahl).

### Sicherheitsaspekte

Oben haben wir Sicherheitsaspekte erwähnt. Sehen wir sie uns nun genauer an. Wir erwarten nicht, dass Sie beim ersten Lesen alles vollständig verstehen. Wir möchten Sie lediglich auf diese Aspekte aufmerksam machen und Ihnen eine Referenz bieten, auf die Sie zurückkommen können, wenn Sie mehr Erfahrung haben und `<iframe>`-Elemente in eigenen Experimenten oder Projekten einsetzen möchten. Sie müssen auch keine Angst davor haben, `<iframe>`-Elemente zu verwenden – Sie sollten lediglich vorsichtig sein. Lesen Sie weiter …

Browserhersteller und Webentwickler haben auf die harte Tour gelernt, dass iframes ein häufiges Ziel – der Fachbegriff lautet **Angriffsvektor** – für böswillige Personen im Web sind (oft **Hacker**, genauer gesagt **Cracker** genannt). Sie können versuchen, Ihre Webseite in böser Absicht zu verändern oder Menschen dazu zu bringen, etwas Unerwünschtes zu tun, etwa vertrauliche Informationen wie Benutzernamen und Passwörter preiszugeben. Deshalb haben Fachleute für Webstandards und Browserentwickler verschiedene Sicherheitsmechanismen entwickelt, um `<iframe>`-Elemente sicherer zu machen. Außerdem gibt es bewährte Vorgehensweisen, die Sie beachten sollten. Einige davon behandeln wir im Folgenden.

> [!NOTE]
> [Clickjacking](/de/docs/Web/Security/Attacks/Clickjacking) ist eine verbreitete Art von iframe-Angriff: Angreifer betten ein unsichtbares iframe in Ihr Dokument ein (oder Ihr Dokument in ihre eigene bösartige Website) und nutzen es, um Interaktionen von Nutzern abzufangen. So können sie Nutzer täuschen oder vertrauliche Daten stehlen.

Zunächst ein kurzes Beispiel: Laden Sie das zuvor gezeigte Beispiel in Ihrem Browser. Sie können es [auf GitHub live ansehen](https://mdn.github.io/learning-area/html/multimedia-and-embedding/other-embedding-technologies/iframe-detail.html) und auch [den Quellcode einsehen](https://github.com/mdn/learning-area/blob/main/html/multimedia-and-embedding/other-embedding-technologies/iframe-detail.html). Statt der erwarteten Seite sehen Sie vermutlich eine Meldung sinngemäß wie „Diese Seite kann nicht geöffnet werden“. Wenn Sie in den [Entwicklerwerkzeugen des Browsers](/de/docs/Learn_web_development/Howto/Tools_and_setup/What_are_browser_developer_tools) die _Konsole_ öffnen, erfahren Sie, warum. In Firefox erscheint beispielsweise eine Meldung wie: _Das Laden von „https\://developer.mozilla.org/de/docs/Glossary“ in einem Frame wurde durch die auf „DENY“ gesetzte „X-Frame-Options“-Direktive verweigert._ Der Grund ist eine Einstellung auf dem Server, der die MDN-Seiten bereitstellt: Die MDN-Entwickler haben festgelegt, dass diese Seiten nicht in `<iframe>`-Elemente eingebettet werden dürfen (siehe unten [CSP-Direktiven konfigurieren](#csp-direktiven_konfigurieren)). Das ist sinnvoll: Eine vollständige MDN-Seite in eine andere Seite einzubetten, ergibt kaum Sinn – es sei denn, jemand möchte sie auf der eigenen Website als eigenen Inhalt ausgeben oder versuchen, über [Clickjacking](/de/docs/Web/Security/Attacks/Clickjacking) Daten zu stehlen. Beides wäre äußerst problematisch. Wenn das außerdem alle täten, würden die zusätzlichen Datenübertragungen Mozilla viel Geld kosten.

#### Nur einbetten, wenn es nötig ist

Manchmal ist es sinnvoll, Inhalte von Drittanbietern wie YouTube-Videos oder Karten einzubetten. Sie können sich jedoch viele Probleme ersparen, wenn Sie solche Inhalte nur dann einbetten, wenn es wirklich nötig ist. Eine gute Faustregel für die Websicherheit lautet: _„Man kann nie zu vorsichtig sein. Wenn Sie etwas selbst erstellt haben, prüfen Sie es trotzdem noch einmal. Wenn jemand anderes es erstellt hat, gehen Sie von einer Gefahr aus, bis das Gegenteil bewiesen ist.“_

Neben der Sicherheit sollten Sie auch Fragen des geistigen Eigentums beachten. Die meisten Inhalte sind urheberrechtlich geschützt, sowohl offline als auch online – selbst Inhalte, bei denen Sie es vielleicht nicht erwarten (beispielsweise die meisten Bilder auf [Wikimedia Commons](https://commons.wikimedia.org/wiki/Main_Page)). Zeigen Sie Inhalte nur dann auf Ihrer Webseite an, wenn sie Ihnen gehören oder die Rechteinhaber Ihnen eine schriftliche, eindeutige Erlaubnis erteilt haben. Urheberrechtsverletzungen können schwerwiegende Folgen haben. Auch hier gilt: Man kann nie zu vorsichtig sein.

Wenn Inhalte unter einer Lizenz stehen, müssen Sie deren Bedingungen einhalten. Die Inhalte auf MDN stehen beispielsweise [unter der Lizenz CC-BY-SA](/de/docs/MDN/Writing_guidelines/Attrib_copyright_license#documentation). Das bedeutet, dass Sie [uns korrekt als Quelle nennen müssen](https://wiki.creativecommons.org/Best_practices_for_attribution), wenn Sie unsere Inhalte zitieren – auch wenn Sie sie wesentlich verändern.

#### HTTPS verwenden

{{Glossary("HTTPS", "HTTPS")}} ist die verschlüsselte Variante von {{Glossary("HTTP", "HTTP")}}. Sie verringert das Risiko, dass Inhalte während der Übertragung mitgelesen oder manipuliert werden.

Heutzutage müssen alle Inhalte über HTTPS bereitgestellt werden: Browser warnen zunehmend vor Inhalten, die über HTTP bereitgestellt werden, HTTP-Unterressourcen werden auf HTTPS-Seiten nicht geladen, und viele Webfunktionen setzen HTTPS voraus. Um HTTPS für Ihre Website zu aktivieren, muss ein Sicherheitszertifikat installiert werden. Die meisten Hosting-Anbieter bieten HTTPS standardmäßig an, sodass Sie selbst kein Zertifikat einrichten müssen.

Falls Sie die HTTPS-Unterstützung für Ihre Website _doch_ selbst einrichten müssen, bietet [Let's Encrypt](https://letsencrypt.org/) Werkzeuge und Anleitungen, mit denen Sie das erforderliche Zertifikat automatisch erstellen und installieren können. Dabei werden viele Webserver unterstützt, darunter Apache und Nginx. Die Werkzeuge von Let's Encrypt sollen diesen Vorgang so einfach wie möglich machen.

#### Immer das Attribut `sandbox` verwenden

Sie sollten Angreifern so wenig Spielraum wie möglich geben, auf Ihrer Website Schaden anzurichten. Gewähren Sie eingebetteten Inhalten deshalb _nur die Berechtigungen, die sie für ihre Aufgabe benötigen_. Das gilt selbstverständlich auch für Ihre eigenen Inhalte. Eine abgeschirmte Umgebung, in der Code für seinen vorgesehenen Zweck oder zu Testzwecken ausgeführt werden kann, ohne dem übrigen Codebestand versehentlich oder absichtlich zu schaden, heißt [Sandbox](<https://en.wikipedia.org/wiki/Sandbox_(computer_security)>).

Inhalte außerhalb einer Sandbox können möglicherweise JavaScript ausführen, Formulare absenden, Popup-Fenster öffnen usw. Standardmäßig sollten Sie alle verfügbaren Einschränkungen aktivieren, indem Sie das Attribut `sandbox` ohne Parameter verwenden, wie im vorherigen Beispiel gezeigt.

Falls unbedingt erforderlich, können Sie Berechtigungen einzeln wieder hinzufügen (innerhalb des Attributwerts `sandbox=""`). Alle verfügbaren Optionen finden Sie in der Referenz zum Attribut [`sandbox`](/de/docs/Web/HTML/Reference/Elements/iframe#sandbox). Wichtig ist, dass Sie Ihrem Attribut `sandbox` _niemals_ sowohl `allow-scripts` als auch `allow-same-origin` hinzufügen sollten, wenn der eingebettete Inhalt denselben Ursprung wie die einbettende Seite hat. In diesem Fall könnte der eingebettete Inhalt mit JavaScript das Attribut entfernen und sich neu laden, um die Sandbox vollständig zu deaktivieren.

> [!NOTE]
> Eine Sandbox bietet keinen Schutz, wenn Angreifer Menschen dazu bringen können, bösartige Inhalte direkt (außerhalb eines `iframe`) aufzurufen. Falls bestimmte Inhalte möglicherweise bösartig sind (z. B. von Nutzern erstellte Inhalte), stellen Sie sie bitte unter einer anderen {{Glossary("domain", "Domain")}} als Ihre Hauptwebsite bereit.

#### CSP-Direktiven konfigurieren

{{Glossary("CSP", "CSP")}} steht für **[Content Security Policy](/de/docs/Web/HTTP/Guides/CSP)**. Sie stellt [eine Reihe von HTTP-Headern](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy) bereit – Metadaten, die zusammen mit Ihren Webseiten gesendet werden, wenn ein Webserver sie ausliefert. Diese Header sollen die Sicherheit Ihres HTML-Dokuments verbessern. Um `<iframe>`-Elemente abzusichern, können Sie _[Ihren Server so konfigurieren, dass er einen passenden `X-Frame-Options`-Header sendet.](/de/docs/Web/HTTP/Reference/Headers/X-Frame-Options)_ Dadurch können Sie verhindern, dass andere Websites Ihre Inhalte in ihre Webseiten einbetten (was [Clickjacking](/de/docs/Web/Security/Attacks/Clickjacking) und zahlreiche andere Angriffe ermöglichen würde). Genau das haben die MDN-Entwickler getan, wie wir zuvor gesehen haben.

> [!NOTE]
> Weitere Hintergrundinformationen finden Sie in Frederik Brauns Beitrag [On the X-Frame-Options Security Header](https://blog.mozilla.org/security/2013/12/12/on-the-x-frame-options-security-header/). Eine vollständige Erklärung würde allerdings den Rahmen dieses Artikels sprengen.

## Die Elemente \<embed> und \<object>

Wie {{htmlelement("iframe")}} können auch die Elemente {{htmlelement("embed")}} und {{htmlelement("object")}} externe Inhalte einbetten. Je nach eingebettetem Inhalt kann dies eine ressourcenschonendere Option sein, da der Browser dafür keinen vollständigen Browsing-Kontext erstellen muss.

Historisch wurden diese Elemente auch verwendet, um Inhalte einzubetten, die von Browser-{{Glossary("Plugin", "Plugins")}} wie {{Glossary("Adobe_Flash", "Adobe Flash")}} verarbeitet wurden. Diese Technologie ist inzwischen jedoch veraltet und wird von modernen Browsern nicht mehr unterstützt. Heute lassen sich nahezu alle entsprechenden Anwendungsfälle mit `<iframe>` abdecken, das mehr Sicherheitsfunktionen bietet.

Wenn Sie externe Inhalte mit diesen Elementen einbetten müssen, benötigen Sie mindestens die folgenden Angaben:

<table class="standard-table no-markdown">
  <thead>
    <tr>
      <th scope="col"></th>
      <th scope="col">{{htmlelement("embed")}}</th>
      <th scope="col">{{htmlelement("object")}}</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>{{Glossary("URL", "URL")}} des eingebetteten Inhalts</td>
      <td><a href="/de/docs/Web/HTML/Reference/Elements/embed#src"><code>src</code></a></td>
      <td><a href="/de/docs/Web/HTML/Reference/Elements/object#data"><code>data</code></a></td>
    </tr>
    <tr>
      <td>
        <em>Korrekter </em>{{Glossary("MIME_type", "Medientyp")}}
        des eingebetteten Inhalts
      </td>
      <td><a href="/de/docs/Web/HTML/Reference/Elements/embed#type"><code>type</code></a></td>
      <td><a href="/de/docs/Web/HTML/Reference/Elements/object#type"><code>type</code></a></td>
    </tr>
    <tr>
      <td>
        Höhe und Breite (in CSS-Pixeln) der Box des eingebetteten Inhalts
      </td>
      <td>
         <a href="/de/docs/Web/HTML/Reference/Elements/embed#height"><code>height</code></a><br /><a href="/de/docs/Web/HTML/Reference/Elements/embed#width"><code>width</code></a>
      </td>
      <td>
         <a href="/de/docs/Web/HTML/Reference/Elements/object#height"><code>height</code></a><br /><a href="/de/docs/Web/HTML/Reference/Elements/object#width"><code>width</code></a>
      </td>
    </tr>
    <tr>
      <td>Eigenständiger HTML-Inhalt als Ersatz für eine nicht verfügbare Ressource</td>
      <td>Nicht unterstützt (<code>&#x3C;noembed></code> ist veraltet)</td>
      <td>
        Zwischen dem öffnenden und dem schließenden
        <code>&#x3C;object></code>-Tag enthalten
      </td>
    </tr>
  </tbody>
</table>

## PDFs einbetten

Für die meisten Medien gibt es im Web bereits eigene Elemente: {{HTMLElement("audio")}}, {{HTMLElement("img")}}, {{HTMLElement("video")}}, {{SVGElement("svg")}} usw. Neben Webseiten ist das Einbetten von PDF-Dokumenten der andere wichtige Anwendungsfall für die Elemente `<iframe>`, `<object>` und `<embed>`.

Alle heutigen Browser verfügen über integrierte PDF-Renderer. Diese führen ausführbare Inhalte bereits in einer Sandbox aus. Deshalb ist das Einbetten von PDFs standardmäßig im Allgemeinen sicher. Wenn Sie `<iframe>` verwenden, brauchen Sie das Attribut `sandbox` nicht anzugeben. Es kann sogar verhindern, dass der PDF-Viewer funktioniert.

Wenn Ihre Seite eine PDF-Vorschau benötigt, wählen Sie das Element anhand der benötigten Funktionen aus:

- Das Element {{htmlelement("iframe")}} sollte Ihre erste Wahl sein: Es bietet Steuerungsmöglichkeiten wie [`loading="lazy"`](/de/docs/Web/HTML/Reference/Elements/iframe#loading) und [`referrerpolicy`](/de/docs/Web/HTML/Reference/Elements/iframe#referrerpolicy).
- Verwenden Sie {{htmlelement("object")}} nur, wenn die Ressource möglicherweise nicht dargestellt werden kann und ein Ersatzinhalt benötigt wird.
- Das Element {{htmlelement("embed")}} bietet für eine PDF-Vorschau keinen Vorteil.

Da der PDF-Viewer des Browsers bereits eine eigene Sandbox bereitstellt, ist für das Element keine zusätzliche Sandbox erforderlich. Das Hinzufügen von `sandbox` kann sogar verhindern, dass der PDF-Viewer funktioniert. Wenn Sie eine [Content Security Policy](/de/docs/Web/HTTP/Guides/CSP) verwenden, werden `<iframe>`-Quellen über {{CSP("frame-src")}} gesteuert und Quellen für `<object>` und `<embed>` über {{CSP("object-src")}}. Wie auf der Referenzseite zu `object-src` beschrieben, sollten Sie im Allgemeinen `object-src 'none'` beibehalten. In diesem Fall ist `<iframe>` die einzige praktikable Option.

Sehen wir uns ein Beispiel mit `<object>` an, das ein PDF in eine Seite einbettet:

```html
<object data="my-pdf.pdf" type="application/pdf" width="800" height="1200">
  <p>
    The PDF preview is unavailable.
    <a href="my-pdf.pdf">Open the PDF file.</a>
  </p>
</object>
```

PDFs waren ein notwendiger Zwischenschritt auf dem Weg vom Papier zum Digitalen, bringen aber viele [Herausforderungen für die Barrierefreiheit](https://webaim.org/techniques/acrobat/acrobat) mit sich und sind auf kleinen Bildschirmen oft schwer zu lesen. In manchen Bereichen sind sie nach wie vor beliebt. Dennoch ist es wesentlich besser, auf sie zu verlinken, damit sie heruntergeladen oder auf einer separaten Seite gelesen werden können, statt sie in eine Webseite einzubetten.

## Zusammenfassung

Das Einbetten anderer Inhalte in Webdokumente kann schnell sehr komplex werden. Deshalb haben wir versucht, das Thema in diesem Artikel auf einfache, vertraute und unmittelbar nützliche Weise vorzustellen und gleichzeitig einige der fortgeschritteneren Möglichkeiten der beteiligten Technologien anzudeuten. Anfangs werden Sie das Einbetten vermutlich hauptsächlich nutzen, um Inhalte von Drittanbietern wie Karten und Videos in Ihre Seiten einzubinden. Mit zunehmender Erfahrung werden Sie wahrscheinlich weitere Einsatzmöglichkeiten entdecken.

Neben den hier besprochenen gibt es viele weitere Technologien, mit denen externe Inhalte eingebettet werden können. Einige davon haben wir in früheren Artikeln kennengelernt, etwa {{htmlelement("video")}}, {{htmlelement("audio")}} und {{htmlelement("img")}}. Weitere sind beispielsweise {{htmlelement("canvas")}} für mit JavaScript erzeugte 2D- und 3D-Grafiken sowie {{SVGElement("svg")}} zum Einbetten von Vektorgrafiken.
