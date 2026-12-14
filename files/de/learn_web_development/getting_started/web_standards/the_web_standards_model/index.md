---
title: Das Modell der Webstandards
slug: Learn_web_development/Getting_started/Web_standards/The_web_standards_model
l10n:
  sourceCommit: 5f52e6e5e700a2c3bc519606dfb8f98a823e16b5
---

{{PreviousMenuNext("Learn_web_development/Getting_started/Web_standards/How_the_web_works", "Learn_web_development/Getting_started/Web_standards/How_browsers_load_websites", "Learn_web_development/Getting_started/Web_standards")}}

Dieser Artikel vermittelt nützliches Hintergrundwissen über das Web und Webstandards: wie sie entstanden sind, welche Webstandardtechnologien es gibt und wie sie zusammenarbeiten.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        Grundkenntnisse Ihres Computerbetriebssystems, von Webbrowsern und Webtechnologien.
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Webstandards und die wichtigsten Prinzipien, auf denen sie beruhen.</li>
          <li>Wie Standardisierungsgremien arbeiten – zum Beispiel das <a href="https://www.w3.org/">W3C</a>, die <a href="https://whatwg.org/">WHATWG</a>, <a href="https://tc39.es/">TC39</a> und die <a href="https://www.khronos.org/">Khronos Group</a> – und wie Standards entstehen.</li>
          <li>Die wichtigsten Webstandardtechnologien und ihr Zusammenspiel.</li>
          <li>Serverseitige (dynamische) und clientseitige (statische) Dateien.</li>
          <li>Bewährte Vorgehensweisen für das Web.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Kurze Geschichte des Webs

Ende der 1960er-Jahre entwickelte das US-Militär ein Kommunikationsnetz namens {{Glossary("Arpanet", "ARPANET")}}. Es kann als Vorläufer des **Internets** gelten: Es nutzte [Paketvermittlung](https://en.wikipedia.org/wiki/Packet_switching) und beinhaltete die erste Implementierung der [TCP/IP](https://en.wikipedia.org/wiki/Internet_protocol_suite)-Protokollfamilie. Diese beiden Technologien bilden die Grundlage der Infrastruktur, auf der das Internet aufbaut.

1980 schrieb [Tim Berners-Lee](https://en.wikipedia.org/wiki/Tim_Berners-Lee) (oft TimBL genannt) ein Programm namens ENQUIRE, das Verknüpfungen zwischen verschiedenen Knoten vorsah. Kommt Ihnen das bekannt vor?

1989 verfasste TimBL am CERN [Information Management: A Proposal](https://www.w3.org/History/1989/proposal.html) und HyperText. Zusammen bildeten diese beiden Veröffentlichungen die Grundlage dafür, wie das Web funktionieren sollte. Sie stießen auf genügend Interesse, um TimBLs Vorgesetzte davon zu überzeugen, ihm die Entwicklung eines globalen Hypertextsystems zu gestatten.

Bis 1990/91 hatte TimBL alles geschaffen, was für die erste Version des **World Wide Web** (meist einfach **Web** genannt) nötig war: [HTTP](/de/docs/Web/HTTP), [HTML](/de/docs/Web/HTML), den ersten Webbrowser namens [WorldWideWeb](https://en.wikipedia.org/wiki/WorldWideWeb), einen Webserver und einige Webseiten, die man sich ansehen konnte.

> [!NOTE]
> Die Begriffe „Web“ und „Internet“ werden manchmal gleichbedeutend verwendet, bezeichnen aber unterschiedliche Dinge. Das Internet ist die Infrastruktur, über die Informationen weltweit zwischen Servern und Clients übertragen werden können. Das Web hingegen ist ein System, das auf dem Internet aufbaut. Es definiert Arten von Informationen (Inhalte und Code), die über das Internet übertragen werden, sowie Kommunikationsprotokolle zur Steuerung dieser Übertragung.

1994 gründete TimBL das [World Wide Web Consortium](https://en.wikipedia.org/wiki/World_Wide_Web_Consortium) (W3C), eine Organisation, in der Vertreter vieler verschiedener Unternehmen gemeinsam an Webtechnologien arbeiten. Das W3C befasste sich damit, bestehende Webtechnologien wie HTML und HTTP zu standardisieren und zu verbessern sowie neue Technologien wie [CSS](/de/docs/Web/CSS) und [JavaScript](/de/docs/Web/JavaScript) zu entwickeln. Insbesondere CSS und JavaScript waren entscheidend dafür, dem Web Gestaltung und Interaktivität zu verleihen und es dem Web ähnlicher zu machen, das wir heute kennen.

In den folgenden Jahren wuchs das Web rasant: Mehrere Browser erschienen, Tausende Webserver wurden eingerichtet und Millionen Webseiten erstellt. Weitere Standardisierungsorganisationen entstanden, um unterschiedliche Aspekte der Webtechnologien zu standardisieren.

> [!NOTE]
> Wenn Sie mehr über die Geschichte des Webs erfahren möchten, suchen Sie in Ihrer bevorzugten [Suchmaschine](/de/docs/Learn_web_development/Getting_started/Environment_setup/Browsing_the_web#search_engine) nach „history of the web“.

## Webstandards

**Webstandards** sind die Technologien, mit denen wir Websites erstellen. Sie werden in umfangreichen technischen Dokumenten, sogenannten Spezifikationen, beschrieben. Darin ist genau festgelegt, wie die jeweilige Technologie funktionieren soll. Um zu lernen, wie man diese Technologien verwendet, sind solche Dokumente wenig hilfreich (deshalb gibt es Websites wie MDN Web Docs). Sie richten sich vielmehr an Softwareentwickler, die diese Technologien implementieren – üblicherweise in Webbrowsern.

### Standardisierungsgremien und -verfahren

Webstandards werden von Standardisierungsgremien entwickelt. Diese Institutionen bringen Menschen aus verschiedenen Technologieunternehmen zusammen, damit sie sich darauf einigen, wie die Technologien funktionieren sollen, um alle vorgesehenen Anwendungsfälle bestmöglich abzudecken.

Das W3C ist das bekannteste Standardisierungsgremium für das Web, aber es gibt weitere. Zum Beispiel:

- Die [WHATWG](https://whatwg.org/) betreut den [HTML Living Standard](https://html.spec.whatwg.org/multipage/). Darin ist genau beschrieben, wie HTML – einschließlich aller HTML-Elemente, der zugehörigen APIs und weiterer damit verbundener Technologien – implementiert werden soll.
- [TC39](https://tc39.es/) und [ECMA](https://ecma-international.org/) definieren und veröffentlichen den Standard für ECMAScript, auf dem modernes JavaScript basiert.
- [Khronos](https://www.khronos.org/) veröffentlicht Technologien für 3D-Grafik, etwa WebGL.

Die Verfahren zur Entwicklung von Standards können umfangreich und komplex sein. Wenn Sie nicht selbst neue Webtechnologien entwickeln möchten, müssen Sie die meisten Einzelheiten jedoch nicht verstehen. Möchten Sie sich an Diskussionen über neue Technologien beteiligen und Feedback geben, genügt es in der Regel, der entsprechenden Mailingliste oder einem anderen Diskussionskanal beizutreten. Diskussionen über Standards finden öffentlich statt – daher spricht man von [„offenen“ Standards](#open_standards).

Zunächst genügt ein allgemeiner Überblick darüber, wie Standardisierungsverfahren ablaufen:

1. Jemand stellt fest, dass eine neue Funktion für Webstandards benötigt wird, die Entwicklern die Arbeit erleichtert. Vielleicht gibt es beispielsweise ein häufig verwendetes Muster für Weboberflächen, das sich nur mühsam umsetzen lässt. Eine eigens dafür vorgesehene CSS-Funktion würde die Umsetzung erheblich vereinfachen. Der Vorschlag kann von jeder Person kommen – von einem einzelnen Entwickler ebenso wie von einer Ingenieurin in einem großen Technologieunternehmen.
2. Die Person bespricht die Funktion mit anderen Entwicklern, Browseringenieuren und weiteren Beteiligten und weckt Interesse an ihrer Implementierung. Üblicherweise verfasst sie ein erläuterndes Dokument, das den Bedarf und die Funktionsweise beschreibt, sowie eine Code-Demo, die die Funktion im Einsatz zeigt.
3. Wenn genügend Interesse besteht, wird die Funktion in der zuständigen Arbeitsgruppe eines Standardisierungsgremiums offiziell erörtert. CSS-Funktionen werden beispielsweise üblicherweise in der [CSS Working Group](https://www.w3.org/groups/wg/css/) (WG) besprochen (weitere Informationen und Hintergründe finden Sie auf der [Wikipedia-Seite zur CSS Working Group](https://en.wikipedia.org/wiki/CSS_Working_Group)). Bevor eine neue Webtechnologie angenommen wird, muss sie gründlich geprüft werden, um sicherzustellen, dass sie für das Web geeignet ist: Sie darf beispielsweise keine Sicherheitsprobleme verursachen, muss [zugänglich und mit anderen Webtechnologien kompatibel](#zugänglich_und_interoperabel) sein und darf nicht von Patenten abhängig sein.
4. Um die Funktion zu erproben, geschieht Verschiedenes. Diese Schritte können etwa gleichzeitig mit Schritt 3 oder sogar davor stattfinden (Browserhersteller implementieren mitunter zunächst proprietäre, nicht standardisierte Funktionen und versuchen anschließend, sie standardisieren zu lassen):
   1. Ein oder mehrere Browserhersteller implementieren eine experimentelle Version der neuen Funktion. Sie ist häufig standardmäßig deaktiviert, kann aber von Personen aktiviert werden, die sie testen und Feedback geben möchten.
   2. Ein Mitglied der Arbeitsgruppe ergänzt die Funktion in einer Technologiespezifikation, damit Browserhersteller sie einheitlich implementieren können.
   3. Die Beteiligten holen Feedback von anderen Browserherstellern ein, um zu erfahren, welche Probleme sie bei dem Vorschlag sehen und wie wahrscheinlich eine Implementierung ist. Solche Stellungnahmen heißen Standards positions. Ein Beispiel sind die [Mozilla Standards Positions](https://mozilla.github.io/standards-positions/).
   4. Die Beteiligten erstellen außerdem eine umfangreiche Testsuite, um nachzuweisen, dass die Funktion wie beschrieben arbeitet.

5. Wenn alles gut läuft, wird die Funktion schließlich in allen Browsern implementiert und kann bei der Erstellung von Websites eingesetzt werden.

> [!NOTE]
> Es ist durchaus möglich, dass dieselbe Person oder dieselben Personen die Funktion vorschlagen, im Browser implementieren, die Spezifikation erstellen, Tests schreiben und Feedback sammeln.

Weitere Informationen zu den Verfahren einzelner Standardisierungsgremien finden Sie beispielsweise hier:

- [W3C-Verfahrensdokument](https://www.w3.org/policies/process/)
- [WHATWG – Arbeitsweise](https://whatwg.org/working-mode)
- [Das TC39-Verfahren](https://tc39.es/process-document/)

## Grundprinzipien der Webstandards

Die Grundprinzipien des Webs, die die Arbeit in diesem Bereich besonders und spannend machen, sind:

- Offen für Beiträge und Nutzung, daher weder durch Patente eingeschränkt noch von einem einzelnen privaten Akteur kontrolliert.
- Zugänglich und interoperabel.
- Sie dürfen das bestehende Web nicht beeinträchtigen.

Sehen wir uns diese Prinzipien genauer an.

### „Offene“ Standards

Ein zentraler Aspekt der Webstandards, auf den sich TimBL und das W3C von Anfang an verständigten, ist, dass das Web (und Webtechnologien) **offen** sein sollen. Das bedeutet, dass sich alle kostenlos an ihrer Entwicklung beteiligen und sie kostenlos nutzen können, ohne durch Patente oder Lizenzen eingeschränkt zu werden. Das ist wichtig: Wenn eine Webtechnologie für ihre Funktion auf patentierten oder lizenzierten Technologien beruht, können die Rechteinhaber von Browserherstellern möglicherweise hohe Beträge verlangen. Diese Kosten würden dann an die Browsernutzer weitergegeben.

Da Webtechnologien zudem offen und in Zusammenarbeit vieler verschiedener Unternehmen entstehen, kann kein einzelnes Unternehmen sie kontrollieren – und das ist gut so. Schließlich möchten Sie nicht, dass ein Unternehmen plötzlich das gesamte Web hinter eine Bezahlschranke stellt, eine neue HTML-Version veröffentlicht, die alle kaufen müssen, um weiterhin Websites erstellen zu können, oder – noch schlimmer – das Interesse verliert und das Web einfach abschaltet.

Offene Standards sorgen dafür, dass das Web eine frei verfügbare öffentliche Ressource bleibt: Alle können kostenlos Code für eine Website schreiben und sich an der Entwicklung von Standards beteiligen.

### Zugänglich und interoperabel

Das Web und Webbrowser sind grundsätzlich so konzipiert, dass Webinhalte für Menschen mit Behinderungen **zugänglich** sind. Ursprünglich war das Web als Mittel gedacht, das Menschen unabhängig von ihren Umständen gleichen Zugang zu Informationen ermöglicht. Das bedeutet zum Beispiel:

- Menschen, die keine Maus oder kein anderes Zeigegerät verwenden können, können mit der Tastatur durch das Web navigieren.
- Menschen mit Sehbeeinträchtigungen können Inhalte vergrößern oder sich Inhalte von einem Programm namens **Screenreader** vorlesen und Bedienelemente verständlich beschreiben lassen.

> [!NOTE]
> Im weiteren Verlauf des Lernpfads erfahren Sie mehr über [Barrierefreiheit](/de/docs/Learn_web_development/Core/Accessibility).

Außerdem sollen Webtechnologien **interoperabel** sein. Da sie gemäß veröffentlichten Standards implementiert werden, sollten Browser bei einer bestimmten Eingabe (beispielsweise HTML-, CSS- oder JS-Code) dasselbe gerenderte Ergebnis liefern. Anders gesagt: Eine Website sollte in verschiedenen Browsern einheitlich funktionieren.

### Das Web nicht beeinträchtigen

Im Zusammenhang mit offenen Webstandards hören Sie häufig den Grundsatz „Das Web nicht beeinträchtigen“. Dahinter steht die Idee, dass jede neue Webtechnologie mit früheren Technologien abwärtskompatibel sein sollte, damit bestehende Websites weiterhin wie zuvor funktionieren.

Browserhersteller sollten neue Webtechnologien implementieren können, ohne dabei Darstellung oder Funktionalität so zu verändern, dass Nutzer eine Website für defekt halten und deshalb zu einem anderen Browser wechseln.

## Überblick über moderne Webtechnologien

Wenn Sie Frontend-Webentwickler werden möchten, müssen Sie mehrere Technologien kennenlernen. In diesem Abschnitt stellen wir sie kurz vor.

### HTML, CSS und JavaScript

[HTML](/de/docs/Web/HTML), [CSS](/de/docs/Web/CSS) und [JavaScript](/de/docs/Web/JavaScript) sind die drei wichtigsten Technologien, mit denen Sie Websites erstellen. Sie haben sie bereits im [vorherigen Modul](/de/docs/Learn_web_development/Getting_started/Your_first_website) kennengelernt. Zur Erinnerung:

- HyperText Markup Language, kurz **HTML**, ist eine Auszeichnungssprache. Sie besteht aus verschiedenen Elementen, mit denen Sie Inhalte umschließen (auszeichnen), um ihnen Bedeutung (Semantik) und Struktur zu geben. Bei einem Vergleich mit dem Hausbau entspräche HTML dem Fundament und den Wänden, die dem Haus Struktur geben und es zusammenhalten.
- Cascading Style Sheets (**CSS**) ist eine regelbasierte Sprache, mit der Sie Ihr HTML gestalten können – etwa indem Sie Text- und Hintergrundfarben festlegen, Rahmen hinzufügen, Elemente animieren oder eine Seite auf bestimmte Weise anordnen. Im Hausvergleich entspricht CSS der Farbe, den Tapeten, Teppichen und Bildern, mit denen Sie das Haus ansprechend gestalten.
- **JavaScript** ist die Programmiersprache, mit der wir Websites interaktiv machen: von dynamischen Stilwechseln über das Abrufen von Aktualisierungen vom Server bis hin zu komplexen 3D-Grafiken.
  - Im Zusammenhang mit JavaScript begegnet Ihnen auch der Begriff **API**. Er steht für **Application Programming Interface**. Eine JavaScript-API ist eine auf JavaScript aufbauende Funktionalität, mit der Sie komplexere Codebestandteile oder andere Funktionen Ihres Computers (etwa Hardwaregeräte wie Webcam oder Mikrofon) auf handhabbare Weise steuern können.
  - Im Hausvergleich entspricht JavaScript dem Herd, Fernseher, der Mikrowelle oder dem Haartrockner – also den Dingen, die Ihrem Haus nützliche Funktionen verleihen.

### Weitere Webtechnologien

Im Web werden auch andere Technologien eingesetzt, zum Beispiel:

- [HTTP](/de/docs/Web/HTTP) für die Kommunikation zwischen Clients und Servern, wie bereits erwähnt.
- [SVG](/de/docs/Web/SVG) zum Erstellen und Bearbeiten von Vektorgrafiken.
- [MathML](/de/docs/Web/MathML) zum Beschreiben mathematischer Formeln.

HTML, CSS und JavaScript sind jedoch mit Abstand die wichtigsten Technologien, die Sie lernen sollten. Deshalb konzentrieren wir uns in unserem Lernpfad hauptsächlich auf sie.

## Werkzeuge

Nachdem Sie die grundlegenden Standardtechnologien zum Erstellen von Webseiten – etwa HTML, CSS und JavaScript – kennengelernt haben, werden Sie bald auf verschiedene Werkzeuge stoßen, die Ihre Arbeit erleichtern oder effizienter machen. Dazu gehören:

- [Entwicklerwerkzeuge](/de/docs/Learn_web_development/Howto/Tools_and_setup/What_are_browser_developer_tools) in modernen Browsern, mit denen Sie Fehler in Ihrem Code finden können.
- [Testwerkzeuge](/de/docs/Learn_web_development/Extensions/Testing), mit denen Sie prüfen können, ob sich Ihr Code wie beabsichtigt verhält.
- [Frameworks und Bibliotheken](/de/docs/Learn_web_development/Core/Frameworks_libraries), die auf JavaScript aufbauen und mit denen sich bestimmte Arten von Websites wesentlich schneller und effektiver erstellen lassen.
- Sogenannte **Linter** und **Formatter**, die Ihren Code anhand von Regeln für den Codestil prüfen und ihn entsprechend anpassen. Prettier, das Sie [bereits früher im Kurs kennengelernt haben](/de/docs/Learn_web_development/Getting_started/Environment_setup/Code_editors#enhancing_your_code_editor_with_extensions), ist ein Beispiel für einen Formatter.

## Serverseitige Sprachen und Frameworks

HTML, CSS und JavaScript sind Frontend- beziehungsweise clientseitige Sprachen. Das bedeutet, dass sie vom Browser verarbeitet werden, um ein Frontend zu erzeugen, das Ihre Nutzer verwenden können.

Daneben gibt es Backend- beziehungsweise serverseitige Sprachen. Sie werden auf dem Server ausgeführt, bevor das Ergebnis zur Anzeige an den Browser gesendet wird. Ein typischer Anwendungsfall besteht darin, Daten aus einer Datenbank abzurufen, HTML zur Darstellung dieser Daten zu erzeugen und dieses HTML anschließend an den Browser zu senden.

Beispiele für serverseitige Frameworks und Sprachen sind ASP.NET (C#), Django (Python), Laravel (PHP) und Next.js (JavaScript).

Diese Technologien gelten nicht als „Webstandards“: Sie werden von Organisationen außerhalb der Standardisierungsverfahren von Einrichtungen wie dem W3C und der WHATWG entwickelt. Einige von ihnen haben allerdings ähnlich offene Verfahren.

### Statisch und dynamisch

Clientseitige und serverseitige Technologien werden häufig auch als **statisch** beziehungsweise **dynamisch** beschrieben:

- Eine einfache HTML-Datei ist auf dem Server gespeichert. Wird sie angefordert, wird sie unverändert an den Client ausgeliefert und vom Browser gerendert. Da sie sich nicht verändert, wird sie als „statisch“ bezeichnet.
- Serverseitiger Code (etwa ein Python-Skript oder eine ASP.NET-Seite) erzeugt HTML-Inhalte, die je nach übergebenen Daten unterschiedlich ausfallen, und sendet das HTML anschließend an den Client. Daher wird er als „dynamisch“ bezeichnet. Dieselbe Seite mit einer Wettervorhersage kann beispielsweise unterschiedliche Daten anzeigen – je nachdem, ob es sonnig ist oder regnet, wo sich der Nutzer befindet und welche Einstellungen er gewählt hat. Manche Nutzer möchten etwa Pollenbelastung und Luftfeuchtigkeit sehen, während andere diese Angaben ausblenden möchten.

Die Begriffe „statisch“ und „dynamisch“ überschneiden sich bisweilen. Serverseitige Sprachen definieren HTML-Strukturen üblicherweise in Vorlagendateien. Diese bestehen meist überwiegend aus statischem HTML, enthalten aber auch spezielle dynamische Abschnitte, die sich je nach einzufügenden Daten ändern.

## Bewährte Vorgehensweisen für das Web

Wir haben die Technologien zum Erstellen von Websites kurz vorgestellt. Sehen wir uns nun bewährte Vorgehensweisen an, mit denen Webentwickler sicherstellen, dass möglichst viele Menschen ihre Websites nutzen können.

Eine wesentliche Unsicherheit bei der Webentwicklung besteht darin, dass Sie nicht wissen, mit welcher Kombination von Technologien die einzelnen Nutzer Ihre Website aufrufen:

- Nutzer 1 betrachtet sie möglicherweise auf einem iPhone mit einem kleinen, schmalen Bildschirm.
- Nutzer 2 betrachtet sie vielleicht auf einem Windows-Laptop, an den ein Breitbildmonitor angeschlossen ist.
- Nutzer 3 hat möglicherweise eine Sehbeeinträchtigung und verwendet einen Screenreader, um die Webseite zu lesen und mit ihr zu interagieren.
- Nutzer 4 verwendet vielleicht einen sehr alten Desktopcomputer, auf dem moderne Browser nicht laufen.

Da Sie nicht genau wissen, welche Geräte und Technologien Ihre Nutzer einsetzen, müssen Sie vorausschauend gestalten: Machen Sie Ihre Website so flexibel wie möglich, damit alle genannten Personen sie nutzen können – auch wenn sie nicht alle genau dieselbe Erfahrung machen.

Im Laufe Ihrer Ausbildung werden Ihnen die folgenden Konzepte begegnen. Sie beschreiben bewährte Vorgehensweisen, die Ihre Websites idealerweise berücksichtigen sollten. Beschäftigen Sie sich vorerst nicht zu intensiv damit. Im größten Teil des Kurses vermitteln wir sie indirekt: Wenn wir Ihnen HTML, CSS und JavaScript beibringen, folgen unsere Beispiele nach Möglichkeit diesen Vorgehensweisen. Später auf Ihrem Lernweg werden Sie sich wahrscheinlich ausführlicher mit ihnen befassen.

- **Progressive Enhancement**
  - : Zunächst wird eine minimale Nutzererfahrung geschaffen, die allen die wesentlichen Funktionen bietet. In Browsern, die es unterstützen, kommen anschließend eine bessere Nutzererfahrung und weitere Verbesserungen hinzu. Progressive Enhancement wird oft für unwichtig gehalten, weil Browser neue Funktionen heute meist einheitlicher unterstützen und viele Menschen über schnellere Internetverbindungen mit großzügigeren Datenlimits verfügen. Denken Sie aber beispielsweise daran, auf dekorative Elemente zu verzichten, damit eine mobile Website flüssiger läuft und weniger Daten verbraucht. Oder bieten Sie Menschen, die pro Megabyte zahlen oder einen volumenabhängigen Tarif haben, eine schlankere Version mit geringem Bandbreitenbedarf an.
- **Browserübergreifende Kompatibilität**
  - : Sie versuchen sicherzustellen, dass Ihre Webseite auf möglichst vielen Geräten funktioniert. Dazu gehört, Technologien einzusetzen, die alle Browser unterstützen, leistungsfähigeren Browsern eine bessere Nutzererfahrung zu bieten (Progressive Enhancement) und/oder Code so zu schreiben, dass ältere Browser auf eine einfachere, aber weiterhin nutzbare Darstellung zurückgreifen können (sogenannte **Graceful Degradation**). Außerdem müssen Sie testen, ob in bestimmten Browsern etwas nicht funktioniert, und solche Fehler anschließend beheben.
- **Trennung der Ebenen**
  - : Inhalte (HTML), Gestaltung (CSS) und Verhalten (JavaScript) werden in getrennten Codedateien untergebracht, statt alles an einer Stelle zusammenzufassen. Dafür gibt es viele gute Gründe, darunter eine einfachere Codeverwaltung, bessere Verständlichkeit und eine klarere Aufgabenverteilung im Team. In der Praxis lässt sich diese Trennung nicht immer eindeutig umsetzen. Sie ist ein Ziel, das Sie nach Möglichkeit anstreben sollten, keine unumstößliche Regel.
- **Responsives Webdesign**
  - : Funktionen und Layouts werden so flexibel gestaltet, dass sie sich automatisch an verschiedene Browser anpassen. Ein naheliegendes Beispiel ist eine Website, die auf einem Desktopcomputer in einem breiten Browserfenster ein bestimmtes Layout zeigt, im Browser eines Mobiltelefons aber als kompakteres, einspaltiges Layout erscheint. Verändern Sie einmal die Breite Ihres Browserfensters und beobachten Sie, was mit dem Seitenlayout geschieht.
- **Performance**
  - : Websites sollen möglichst schnell laden, aber auch intuitiv und einfach zu bedienen sein, damit Nutzer nicht frustriert zu einer anderen Website wechseln.
- **Internationalisierung**
  - : Websites sollen für Menschen aus verschiedenen Kulturen nutzbar sein, die andere Sprachen sprechen als Sie. Dabei gibt es technische Aspekte (etwa ein Layout so anzupassen, dass es auch für Sprachen funktioniert, die von rechts nach links oder von oben nach unten geschrieben werden) und sprachliche Aspekte (etwa einfache Sprache ohne umgangssprachliche Ausdrücke zu verwenden, damit Menschen aus unterschiedlichen Kulturen Ihre Texte besser verstehen).
- **Datenschutz** und **Sicherheit**
  - : Diese beiden Konzepte hängen zusammen, sind aber nicht dasselbe. Datenschutz bedeutet, dass Menschen Ihre Website nutzen können, ohne ausspioniert zu werden oder mehr persönliche Daten preisgeben zu müssen, als unbedingt erforderlich sind. Sicherheit bedeutet, Ihre Website so zu gestalten, dass böswillige Akteure keine darauf gespeicherten Informationen von Ihnen oder Ihren Nutzern stehlen können.

{{PreviousMenuNext("Learn_web_development/Getting_started/Web_standards/How_the_web_works", "Learn_web_development/Getting_started/Web_standards/How_browsers_load_websites", "Learn_web_development/Getting_started/Web_standards")}}
