---
title: Leitfaden zum Schreibstil
short-title: Writing style
slug: MDN/Writing_guidelines/Writing_style_guide
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

Dieser Leitfaden beschreibt, wie Inhalte auf MDN Web Docs geschrieben, gegliedert, geschrieben und formatiert werden sollten.

Diese Richtlinien sollen für eine einheitliche Sprache und einen einheitlichen Stil auf der gesamten Website sorgen. Uns sind die Inhalte allerdings wichtiger als ihre Formatierung. Sie müssen daher nicht den gesamten Leitfaden kennen, bevor Sie etwas beitragen. Seien Sie jedoch nicht enttäuscht oder überrascht, wenn andere Mitwirkende Ihre Arbeit später an diesen Leitfaden anpassen. Auch bei der Prüfung eines Pull Requests für Inhalte können Sie auf diesen Leitfaden verwiesen werden.

> [!NOTE]
> Die sprachlichen Aspekte dieses Leitfadens gelten hauptsächlich für englischsprachige Dokumentation. Für andere Sprachen kann es eigene Stilrichtlinien geben; ausdrücklich erwünscht ist, solche Richtlinien zu erstellen. Sie sollten als Unterseiten der jeweiligen Seite des Lokalisierungsteams veröffentlicht werden. Für die Formatierung und Gliederung von Inhalten sollte dieser Leitfaden dennoch herangezogen werden.

Nach den allgemeinen Schreibrichtlinien beschreibt dieser Leitfaden den empfohlenen Schreibstil für MDN Web Docs. Anschließend erläutert er die Formatierung verschiedener Bestandteile einer Seite, etwa Listen und Überschriften.

## Allgemeine Schreibrichtlinien

Ziel ist es, Seiten zu schreiben, die alle Informationen enthalten, die Leser benötigen könnten, um das jeweilige Thema zu verstehen.

Die folgenden Abschnitte enthalten Empfehlungen dafür:

- [Berücksichtigen Sie Ihre Zielgruppe](#berücksichtigen_sie_ihre_zielgruppe)
- [Beachten Sie die drei Grundsätze guten Schreibens](#beachten_sie_die_drei_grundsätze_guten_schreibens)
- [Fügen Sie relevante Beispiele hinzu](#fügen_sie_relevante_beispiele_hinzu)
- [Schreiben Sie eine aussagekräftige Einleitung](#schreiben_sie_eine_aussagekräftige_einleitung)
- [Verwenden Sie inklusive Sprache](#verwenden_sie_inklusive_sprache)
- [Verwenden Sie barrierearme Sprache](#verwenden_sie_barrierearme_sprache)
- [Berücksichtigen Sie SEO beim Schreiben](#berücksichtigen_sie_seo_beim_schreiben)
- [Übernehmen Sie Verantwortung für Ihre Texte](#übernehmen_sie_verantwortung_für_ihre_texte)

### Berücksichtigen Sie Ihre Zielgruppe

Denken Sie beim Schreiben an die Zielgruppe Ihrer Inhalte. Eine Seite über fortgeschrittene Netzwerktechniken muss grundlegende Netzwerkkonzepte beispielsweise vermutlich nicht so ausführlich erklären wie eine allgemeine Seite über Netzwerke. Denken Sie daran, dass es sich um Richtlinien handelt. Nicht jeder Hinweis ist in jedem Fall anwendbar.

### Beachten Sie die drei Grundsätze guten Schreibens

Gute Texte sind klar, prägnant und konsistent.

- **Klar**: Schreiben Sie klar und einfach. Verwenden Sie im Allgemeinen das Aktiv und eindeutige Pronomen. Schreiben Sie kurze Sätze und behandeln Sie möglichst nur einen Gedanken pro Satz. Erklären Sie neue Begriffe mit Blick auf Ihre Zielgruppe, bevor Sie sie verwenden.
- **Prägnant**: Bei jedem Text ist es wichtig zu wissen, wie viel Sie sagen müssen. Zu viele Details machen eine Seite mühsam zu lesen, sodass sie seltener genutzt wird.
- **Konsistent**: Verwenden Sie auf einer Seite und über mehrere Seiten hinweg einheitliche Formulierungen.

### Fügen Sie relevante Beispiele hinzu

Ergänzen Sie Ihre Texte grundsätzlich um Beispiele oder realistische Szenarien. So können Leser konzeptionelle Informationen und Abläufe konkreter und praxisnäher verstehen.

Zeigen Sie anhand von Beispielen, wofür die einzelnen Parameter verwendet werden, und erläutern Sie mögliche Grenzfälle. Beispiele eignen sich auch, um Lösungen für häufige Aufgaben und mögliche Probleme zu demonstrieren.

### Schreiben Sie eine aussagekräftige Einleitung

Achten Sie darauf, dass die einleitenden Absätze vor der ersten Überschrift die Inhalte der Seite angemessen zusammenfassen. Sie können auch beschreiben, was Leser nach der Lektüre erreichen können. So lässt sich schnell erkennen, ob die Seite für ein bestimmtes Anliegen oder Lernziel relevant ist.

Bei einem Leitfaden oder Tutorial sollten die einleitenden Absätze die behandelten Themen sowie gegebenenfalls erforderliche Vorkenntnisse nennen. Der erste Absatz sollte die dokumentierten oder besprochenen Technologien und/oder APIs erwähnen, auf weiterführende Informationen verlinken und Hinweise darauf geben, in welchen Situationen der Artikel hilfreich sein kann.

- **Beispiel für eine zu kurze Einleitung**: Diese Einleitung ist viel zu kurz. Es fehlen wichtige Informationen, etwa was genau mit dem Zeichnen der Textkonturen gemeint ist und wo der Text gezeichnet wird.

  > **`CanvasRenderingContext2D.strokeText()`** zeichnet eine Zeichenfolge.

- **Beispiel für eine zu lange Einleitung**: Diese überarbeitete Einleitung ist nun viel zu lang. Sie enthält zu viele Details und geht zu ausführlich auf andere Methoden und Eigenschaften ein. Stattdessen sollte sie sich auf die Methode `strokeText()` konzentrieren und auf passende Leitfäden für die übrigen Details verweisen.

  > Beim Aufruf zeichnet die Methode **`CanvasRenderingContext2D.strokeText()`** der Canvas 2D API die Konturen der Zeichen in der angegebenen Zeichenfolge. Sie beginnt an den angegebenen Koordinaten und verwendet die aktuelle Stiftfarbe.
  > In der Terminologie der Computergrafik bedeutet das Zeichnen von Textkonturen, die Umrisse der Glyphen einer Zeichenfolge zu zeichnen, ohne die Zeichen farbig auszufüllen.
  >
  > Der Text wird mit der aktuellen Schriftart des Kontexts gezeichnet, die in dessen Eigenschaft [`font`](/de/docs/Web/API/CanvasRenderingContext2D/font) festgelegt ist.
  >
  > Die Position des Textes relativ zu den angegebenen Koordinaten bestimmen die Eigenschaften `textAlign`, `textBaseline` und `direction` des Kontexts.
  > `textAlign` steuert die Position der Zeichenfolge relativ zur angegebenen X-Koordinate. Bei `"center"` beginnt die Zeichenfolge bei `x - (stringWidth / 2)`, sodass die angegebene X-Koordinate in ihrer Mitte liegt.
  > Bei `"left"` beginnt die Zeichenfolge am angegebenen Wert von `x`.
  > Bei `"right"` wird der Text so gezeichnet, dass er an der angegebenen X-Koordinate endet.
  >
  > (…)
  >
  > Optional können Sie einen vierten Parameter angeben, der eine maximale Breite für die Zeichenfolge in Pixeln festlegt.
  > Wenn Sie diesen Parameter angeben, wird der Text beim Zeichnen horizontal gestaucht, skaliert oder anderweitig angepasst, damit er in den entsprechend breiten Bereich passt.
  >
  > Mit der Methode **`fillText()`** können Sie die Zeichen einer Zeichenfolge farbig ausgefüllt zeichnen, statt nur ihre Umrisse darzustellen.

- **Beispiel für eine angemessene Einleitung**: Der folgende Abschnitt bietet einen deutlich besseren Überblick über die Methode `strokeText()`.

  > Die Methode **`strokeText()`** von [`CanvasRenderingContext2D`](/de/docs/Web/API/CanvasRenderingContext2D), die zur [Canvas 2D API](/de/docs/Web/API/Canvas_API) gehört, zeichnet die Konturen der Zeichen einer angegebenen Zeichenfolge. Dabei wird der Text an der durch die X- und Y-Koordinaten angegebenen Position verankert.
  > Der Text wird mit der aktuellen [`font`](/de/docs/Web/API/CanvasRenderingContext2D/font) des Kontexts gezeichnet und gemäß den Eigenschaften [`textAlign`](/de/docs/Web/API/CanvasRenderingContext2D/textAlign), [`textBaseline`](/de/docs/Web/API/CanvasRenderingContext2D/textBaseline) und [`direction`](/de/docs/Web/API/CanvasRenderingContext2D/direction) ausgerichtet.
  >
  > Weitere Einzelheiten und Beispiele finden Sie im Abschnitt [Text](/de/docs/Learn_web_development/Extensions/Client-side_APIs/Drawing_graphics#text) auf der Seite zum Zeichnen von Grafiken sowie in unserem Hauptartikel zum Thema [Text zeichnen](/de/docs/Web/API/Canvas_API/Tutorial/Drawing_text).

### Verwenden Sie inklusive Sprache

MDN richtet sich an ein großes und vielfältiges Publikum. Wir empfehlen ausdrücklich, Texte so inklusiv wie möglich zu formulieren. Manche Begriffe sind zwar nicht beleidigend gemeint, können aber Leser mit bestimmten Hintergründen ausschließen. Beispiele:

- Vermeiden Sie die Begriffe **master** und **slave** und verwenden Sie stattdessen **main** und **replica**.
- Ersetzen Sie **whitelist** und **blacklist** durch **allowlist** und **denylist**.
- Ersetzen Sie **sanity** durch **coherence**.
- Verwenden Sie **placeholder** statt **dummy**.
- Die Begriffe **crazy** und **insane** sollten in der Dokumentation nicht nötig sein. Falls doch, ziehen Sie **fantastic** als Alternative in Betracht.

Vermeiden Sie bildhafte Redewendungen, die Gewalt oder Grausamkeit darstellen. Sie können für manche Leser belastend sein und setzen den falschen Ton für eine Dokumentation. Zum Beispiel:

- Verwenden Sie statt „kill two birds with one stone“ die Formulierung „solve two problems at once“.
- Verwenden Sie statt „beating a dead horse“ die Formulierung „belaboring the point“ oder „going round in circles“.
- Verwenden Sie statt „more than one way to skin a cat“ die Formulierung „more than one way to do this“.

Verwenden Sie möglichst geschlechtsneutrale Sprache, wenn das Geschlecht für das Thema keine Rolle spielt. Wenn Sie beispielsweise die Handlungen eines bestimmten Mannes beschreiben, sind „he“ und „his“ passend. Wenn eine Person beliebigen Geschlechts gemeint ist, sind diese Pronomen ungeeignet.

Betrachten Sie die folgenden Beispiele:

- **Falsch**: „A confirmation dialog asks the user if he wants to allow the web page to make use of his webcam.“
- **Falsch**: „A confirmation dialog asks the user if she wants to allow the web page to make use of her webcam.“

Beide Fassungen beziehen sich auf ein bestimmtes Geschlecht. Verwenden Sie stattdessen geschlechtsneutrale Pronomen:

- **Richtig**: „A confirmation dialog asks the user if they want to allow the web page to make use of their webcam.“

> [!NOTE]
> MDN Web Docs erlaubt den Plural der dritten Person für eine einzelne Person, bekannt als „[singular 'they'](https://en.wikipedia.org/wiki/Singular_they)“. Zu diesen geschlechtsneutralen Pronomen gehören „they“, „them“, „their“ und „theirs“.

Eine weitere Möglichkeit besteht darin, die Nutzer im Plural zu nennen:

- **Richtig**: „A confirmation dialog asks the users if they want to allow the web page to make use of their webcams.“

Am besten ist es, den Satz so umzuformulieren, dass keine entsprechenden Pronomen mehr nötig sind:

- **Richtig**: „A confirmation dialog requesting the user's permission for webcam access appears.“
- **Richtig**: „A confirmation dialog box that asks the user for permission to use the webcam appears.“

Die letzte Lösung ist vermutlich die beste. Sie ist nicht nur grammatikalisch präziser, sondern vermeidet auch einen Teil der Schwierigkeiten, die durch unterschiedliche Regeln zum grammatischen Geschlecht in verschiedenen Sprachen entstehen. Das kann die Übersetzung sowohl für Leser als auch für Übersetzer erleichtern.

### Verwenden Sie barrierearme Sprache

Vermeiden Sie räumliche und richtungsbezogene Wörter wie „above“, „below“, „left“, „right“ oder „here“. Solche Begriffe setzen eine bestimmte visuelle Anordnung voraus, die nicht für alle Nutzer gilt. Sie können außerdem unklar oder irreführend sein, insbesondere für Menschen, die Screenreader verwenden oder übersetzte Inhalte lesen. Bei responsiven Layouts kann sich die Position von Inhalten je nach Bildschirmgröße ändern, sodass solche Verweise unzutreffend werden. Das erschwert die Navigation und das Verständnis.

Verwenden Sie stattdessen beschreibende Formulierungen, die den gemeinten Abschnitt, Begriff oder Bestandteil eindeutig benennen. Verweisen Sie auf Abschnitte anhand ihrer Überschriften und auf Beispiele oder Codeausschnitte anhand dessen, was sie zeigen oder enthalten.

Zum Beispiel:

- **Richtig**: „Lesen Sie den Abschnitt [Barrierefreiheit](/de/docs/Web/CSS/Reference/Values/gradient/repeating-conic-gradient#accessibility) weiter hinten auf dieser Seite.“
- **Falsch**: „Lesen Sie den Abschnitt zur Barrierefreiheit weiter unten.“

- **Richtig**: „Im folgenden Codebeispiel animieren wir einen Kreis mit CSS-Transitions.“
- **Falsch**: „Im Codebeispiel unten animieren wir einen Kreis mit CSS-Transitions.“

- **Richtig**: „Dieses Konzept wird im vorangehenden Abschnitt mit dem Titel ‚Eine Media Query erstellen‘ erläutert.“
- **Falsch**: „Dieses Konzept wird im Abschnitt oben erläutert.“

Vermeiden Sie außerdem ungenaue Linktexte wie „Hier klicken“ oder „Diesen Artikel lesen“. Aussagekräftige Linktexte bieten allen Lesern mehr Kontext und verbessern die Nutzung mit unterstützenden Technologien.

<!-- markdownlint-disable descriptive-link-text -->

- **Richtig**: „Erfahren Sie mehr darüber, [wie Sie Flex-Elemente anordnen](/de/docs/Web/CSS/Guides/Flexible_box_layout/Ordering_items).“
- **Falsch**: „Klicken Sie [hier](/de/docs/Web/CSS/Guides/Flexible_box_layout/Ordering_items), um mehr zu erfahren.“
- **Falsch**: „Lesen Sie [diesen Artikel](/de/docs/Web/CSS/Guides/Flexible_box_layout/Ordering_items), um mehr zu erfahren.“

<!-- markdownlint-enable descriptive-link-text -->

Wenn Sie diese Richtlinien befolgen, tragen Sie dazu bei, dass die MDN-Dokumentation für alle zugänglich, verständlich und nutzbar ist – unabhängig davon, wie sie auf die Seite zugreifen.

### Berücksichtigen Sie SEO beim Schreiben

Das wichtigste Ziel aller Texte auf MDN Web Docs ist es, offene Webtechnologien zu erklären. Entwickler sollen schnell lernen können, wie sie ihre Ziele erreichen, oder die Details finden, die sie zur Verbesserung ihres Codes benötigen. Ebenso wichtig ist jedoch, dass sie unsere Inhalte _finden_ können. Dabei hilft es, beim Schreiben die Suchmaschinenoptimierung ({{Glossary("SEO", "SEO")}}) zu berücksichtigen.

Dieser Abschnitt beschreibt übliche Vorgehensweisen, Empfehlungen und Anforderungen an Inhalte, damit Suchmaschinen unser Material gut einordnen und indexieren können und Leser die benötigten Informationen finden. Zu den SEO-Richtlinien gehört, jede bearbeitete Seite sinnvoll zu gestalten, zu schreiben und auszuzeichnen. So erhalten Suchmaschinen den nötigen Kontext, um Artikel richtig zu indexieren.

Beachten Sie beim Schreiben und Prüfen von Inhalten die folgende Checkliste, damit Suchmaschinen die Seite und verwandte Seiten richtig indexieren können:

- **Achten Sie darauf, dass Seiten einander nicht zu ähnlich sind**: Wenn sich die Texte verschiedener Seiten stark ähneln, nehmen Suchmaschinen an, dass sie dasselbe Thema behandeln – selbst wenn das nicht stimmt.
  Hat eine Schnittstelle beispielsweise die Eigenschaften `width` und `height`, können die zugehörigen Dokumentationsseiten überraschend ähnlich ausfallen: Es werden nur wenige Wörter ausgetauscht und dasselbe Beispiel verwendet. Suchmaschinen können die Seiten dann schwer unterscheiden. Sie teilen sich unter Umständen die Platzierung in den Suchergebnissen und sind beide schwerer zu finden.

  Daher sollte jede Seite eigenständige Inhalte bieten. Die folgenden Vorschläge helfen dabei:
  - **Erklären Sie unterschiedliche Konzepte**: Überlegen Sie, ob sich die Anwendungsfälle stärker unterscheiden, als es zunächst scheint. Bei den Eigenschaften `width` und `height` könnten Sie etwa erklären, wie horizontaler und vertikaler Platz unterschiedlich genutzt werden. Sie könnten `width` im Zusammenhang mit dem Platz für eine Seitenleiste behandeln und `height` im Zusammenhang mit vertikalem Scrollen oder Fußbereichen. Informationen zu Fragen der Barrierefreiheit sind ebenfalls sinnvoll und wichtig.
  - **Verwenden Sie unterschiedliche Beispiele**: Gerade Beispiele sind in solchen Fällen oft noch ähnlicher als der übrige Text. Häufig verwenden sie bereits beide oder alle ähnlichen Methoden oder Eigenschaften und lassen sich daher nahezu unverändert wiederverwenden. Erstellen Sie lieber ein neues Beispiel oder bieten Sie mehrere Beispiele an, von denen sich zumindest einige unterscheiden.
  - **Beschreiben Sie die Beispiele**: Erklären Sie sowohl, was ein Beispiel zeigt, als auch, wie es funktioniert. Der Detaillierungsgrad sollte zur Komplexität des Themas und zur Zielgruppe passen.

  Am einfachsten vermeiden Sie übermäßig ähnliche Seiten, indem Sie jeden Artikel neu schreiben, sofern die Zeit dafür reicht.

- **Achten Sie darauf, dass Seiten nicht zu kurz sind**: Wenn eine Seite zu wenig Inhalt hat – im SEO-Bereich spricht man von „thin pages“ –, erfassen Suchmaschinen sie nicht zuverlässig oder überhaupt nicht. Sehr kurze Seiten sind schwer zu finden. Als Richtwert sollten Seiten auf MDN Web Docs nach Möglichkeit mindestens etwa 300 Wörter enthalten. Verlängern Sie eine Seite nicht künstlich, aber betrachten Sie diesen Wert, wenn möglich, als Mindestziel.

  Mit diesen grundlegenden Hinweisen können Sie Seiten erstellen, die genug Inhalt für die Suche bieten, ohne unnötigen Text hinzuzufügen:
  - **Vermeiden Sie unvollständige Artikel**: Wenn ein Artikel nur aus einem Grundgerüst besteht oder Inhalte fehlen, ergänzen Sie ihn. Wir versuchen, solche Seiten auf MDN Web Docs zu vermeiden, auch wenn es sie gibt. Daneben gibt es viele Seiten, denen größere Teile ihres Inhalts fehlen.
  - **Prüfen Sie die Seitenstruktur**: Kontrollieren Sie, ob die Seite passend zu ihrem [Seitentyp](/de/docs/MDN/Writing_guidelines/Page_structures/Page_types) aufgebaut ist. Stellen Sie sicher, dass alle Abschnitte vorhanden sind und angemessene Inhalte bieten.
  - **Stellen Sie Vollständigkeit sicher**: Prüfen Sie, ob in den Abschnitten Informationen fehlen. Alle Parameter sollten aufgeführt und erklärt sein. Berücksichtigen Sie auch Ausnahmen – gerade dort fehlen häufig Informationen.
  - **Erklären Sie Konzepte vollständig**: Eine kurze Erklärung ist schnell geschrieben. Achten Sie aber darauf, auch alle wichtigen Feinheiten zu behandeln. Gibt es Sonderfälle oder bekannte Einschränkungen, die Leser kennen sollten?
  - **Fügen Sie Beispiele hinzu**: Beispiele sollten alle Parameter abdecken oder zumindest diejenigen Parameter, Eigenschaften und Attribute, die Anfänger und Fortgeschrittene wahrscheinlich verwenden. Behandeln Sie auch anspruchsvollere Aspekte, die zusätzliche Erklärungen erfordern. Leiten Sie jedes Beispiel mit einem Überblick darüber ein, was es zeigt und welches Vorwissen möglicherweise nötig ist. Erklären Sie nach dem Beispiel – oder zwischen seinen einzelnen Teilen –, wie der Code funktioniert. Sparen Sie bei Details und bei der Fehlerbehandlung in Beispielen nicht. Bedenken Sie, dass Nutzer Ihr Beispiel _kopieren und einfügen_ und in eigenen Projekten verwenden werden. Ihr Code _wird_ auf produktiven Websites landen! Weitere Hinweise finden Sie in unseren [Richtlinien für Codebeispiele](/de/docs/MDN/Writing_guidelines/Code_style_guide).
  - **Erklären Sie Anwendungsfälle**: Wenn es besonders häufige Anwendungsfälle für die beschriebene Funktion gibt, gehen Sie darauf ein. Gehen Sie nicht davon aus, dass Nutzer selbst erkennen, wie eine dokumentierte Methode ein verbreitetes Entwicklungsproblem lösen kann. Ergänzen Sie einen Abschnitt mit einem Beispiel und erklären Sie, wie es funktioniert.
  - **Ergänzen Sie Informationen zu Bildern**: Versehen Sie alle Bilder und Diagramme mit aussagekräftigem [`alt`](/de/docs/Web/HTML/Reference/Elements/img#alt)-Text. Dieser Text und die Beschriftungen von Tabellen und anderen Abbildungen sind ebenfalls relevant: Suchmaschinen-Crawler können Bilder nicht lesen, aber der `alt`-Text beschreibt den Inhalt eingebundener Medien.
    > [!NOTE]
    > Verwenden Sie nicht übermäßig viele Schlüsselwörter oder solche, die nichts mit der Funktion zu tun haben, um die Platzierung in Suchmaschinen zu beeinflussen. Dieses Verhalten ist leicht zu erkennen und wird häufig abgestraft.
    > Fügen Sie auch **keine** sich wiederholenden, wenig hilfreichen Inhalte oder Ansammlungen von Schlüsselwörtern in den Seitentext ein, um die Länge der Seite oder ihre Platzierung zu verbessern. Das schadet sowohl der Lesbarkeit als auch den Suchergebnissen.

- **Konzentrieren Sie sich auf das Thema**: Es ist wesentlich besser, über das Thema einer Seite zu schreiben, als den Text auf ein einzelnes Schlüsselwort auszurichten. Für ein Thema gibt es wahrscheinlich viele passende Schlüsselwörter. SEO-Fachleute erstellen häufig Listen mit 5 bis 100 Schlüsselwörtern unterschiedlicher Länge für einen Artikel. Das sorgt für abwechslungsreichere Formulierungen und weniger Wiederholungen.

### Übernehmen Sie Verantwortung für Ihre Texte

Unabhängig davon, welche Hilfsmittel Sie beim Schreiben verwenden: Sie sind für das Ergebnis verantwortlich. Vor dem Einreichen muss ein Mensch sämtliche Fließtexte prüfen. Überarbeiten Sie den Text gemäß den [drei Grundsätzen guten Schreibens](#beachten_sie_die_drei_grundsätze_guten_schreibens) und prüfen Sie seine technische Richtigkeit.

## Schreibstil

Neben grammatikalisch korrekten englischen Sätzen empfehlen wir die folgenden Richtlinien, um die Inhalte auf MDN Web Docs einheitlich zu halten.

- [Abkürzungen und Akronyme](#abkürzungen_und_akronyme)
- [Groß- und Kleinschreibung](#groß-_und_kleinschreibung)
- [Kurzformen](#kurzformen)
- [Zahlen und Zahlzeichen](#zahlen_und_zahlzeichen)
- [Pluralbildung](#pluralbildung)
- [Apostrophe und Anführungszeichen](#apostrophe_und_anführungszeichen)
- [Kommas](#kommas)
- [Bindestriche](#bindestriche)
- [Rechtschreibung](#rechtschreibung)
- [Terminologie](#terminologie)
- [Aktiv und Passiv](#aktiv_und_passiv)

### Abkürzungen und Akronyme

Eine Abkürzung ist die Kurzform eines längeren Wortes. Ein Akronym ist ein neues Wort, das aus den Anfangsbuchstaben der Wörter einer Wortgruppe gebildet wird. Dieser Abschnitt enthält Richtlinien für beide Formen.

- **Ausschreiben**: Schreiben Sie Akronyme, die Nutzern vermutlich nicht vertraut sind, bei der ersten Erwähnung auf einer Seite aus. Im Zweifel sollten Sie den Begriff ausschreiben. Noch besser ist ein Link auf den entsprechenden Artikel oder einen Eintrag im [Glossar](/de/docs/Glossary).
  - **Richtig**: „XUL (XML User Interface Language) is Mozilla's XML-based language...“
  - **Falsch**: „XUL is Mozilla's XML-based language...“

- **Großschreibung und Punkte**: Schreiben Sie alle Buchstaben von Abkürzungen und Akronymen groß und verzichten Sie auf Punkte. Das gilt auch für Organisationen und Bezeichnungen wie „US“ und „UN“.
  - **Richtig**: XUL
  - **Falsch**: X.U.L.; Xul

- **Lateinische Abkürzungen**: Gängige lateinische Abkürzungen (etc., i.e., e.g.) können in Klammern und Hinweisen verwendet werden. Setzen Sie in diesen Abkürzungen Punkte und danach ein Komma oder ein anderes passendes Satzzeichen.

  <!-- markdownlint-disable search-replace -->
  - **Richtig**: Web browsers (e.g., Firefox) can be used ...
  - **Falsch**: Web browsers e.g. Firefox can be used ...
  - **Falsch**: Web browsers, e.g. Firefox, can be used ...
  - **Falsch**: Web browsers, (eg: Firefox) can be used ...

  <!-- markdownlint-enable search-replace -->

  Verwenden Sie im normalen Text, also außerhalb von Hinweisen und Klammern, die englische Entsprechung der Abkürzung.
  - **Richtig**: ... web browsers, and so on.
  - **Falsch**: ... web browsers, etc.

  - **Richtig**: Web browsers such as Firefox can be used ...
  - **Falsch**: Web browsers e.g., Firefox can be used ...

  Die folgende Tabelle fasst die Bedeutungen und englischen Entsprechungen lateinischer Abkürzungen zusammen:

  <!-- markdownlint-disable search-replace -->

  | Abkürzung | Latein           | Englisch                |
  | --------- | ---------------- | ----------------------- |
  | cf.       | _confer_         | compare                 |
  | e.g.      | _exempli gratia_ | for example             |
  | et al.    | _et alii_        | and others              |
  | etc.      | _et cetera_      | and so forth, and so on |
  | i.e.      | _id est_         | that is, in other words |
  | N.B.      | _nota bene_      | note well               |
  | P.S.      | _post scriptum_  | postscript              |

  <!-- markdownlint-enable search-replace -->

  > [!NOTE]
  > Überlegen Sie immer, ob eine lateinische Abkürzung tatsächlich hilfreich ist. Einige kommen so selten vor, dass viele Leser sie verwechseln oder nicht verstehen.
  >
  > Wenn Sie sich für eine solche Abkürzung entscheiden, verwenden Sie sie richtig. Verwechseln Sie beispielsweise nicht „e.g.“ mit „i.e.“ – ein häufiger Fehler.

- **Plural von Abkürzungen und Akronymen**: Hängen Sie für den Plural ein _s_ an. Verwenden Sie keinen Apostroph.
  - **Richtig**: CD-ROMs
  - **Falsch**: CD-ROM's

- **„Versus“, „vs.“ und „v.“**: Wenn Sie die Kurzform verwenden, bevorzugen Sie „vs.“ gegenüber „v.“. „vs.“ kann auch in Überschriften stehen. Im übrigen Text schreiben Sie „versus“ aus.
  - **Richtig**: this vs. that
  - **Falsch**: this v. that
  - **Richtig**: this versus that

### Groß- und Kleinschreibung

Befolgen Sie im Fließtext die üblichen englischen Regeln zur Groß- und Kleinschreibung und schreiben Sie „World Wide Web“ groß. „web“ – allein oder als näher bestimmendes Wort – und „internet“ dürfen kleingeschrieben werden.

> [!NOTE]
> Diese Richtlinie unterscheidet sich von einer früheren Fassung des Leitfadens. Daher finden Sie auf MDN möglicherweise noch viele Vorkommen von „Web“ und „Internet“.
> Sie können die Schreibweise bei anderen Änderungen mit anpassen. Einen Artikel nur deshalb zu bearbeiten, ist jedoch nicht nötig.

Namen von Tastaturtasten sollten wie normale Wörter und nicht vollständig in Großbuchstaben geschrieben werden. Schreiben Sie beispielsweise „<kbd>Enter</kbd>“ statt „<kbd>ENTER</kbd>“. Die einzige Ausnahme ist „<kbd>ESC</kbd>“ als Abkürzung für die Taste „<kbd>Escape</kbd>“.

Bestimmte Wörter sollten immer großgeschrieben werden. Dazu gehören Marken mit Großbuchstaben und Wörter, die von Personennamen abgeleitet sind – es sei denn, das Wort steht im Code und dessen Syntax verlangt Kleinschreibung. Beispiele:

- Boolean (benannt nach dem englischen Mathematiker und Logiker [George Boole](https://en.wikipedia.org/wiki/George_Boole))
- JavaScript (eine Marke der Oracle Corporation, deren Markenschreibweise immer beibehalten werden sollte)
- Python, TypeScript, Django sowie Namen anderer Programmiersprachen und Frameworks

Manche Werkzeuge und Projekte haben eigene Regeln für die Schreibweise ihrer Namen. Sie können vollständig kleingeschrieben sein („npm“ oder „webpack“), vollständig großgeschrieben („UNIX“, „GNOME“, „VIM“) oder Groß- und Kleinbuchstaben kombinieren („TypeScript“, „macOS“, „jQuery“).

Verwenden Sie immer die Schreibweise der offiziellen Website oder Dokumentation, auch am Satzanfang. Wenn Sie einen Satz nicht mit einem Kleinbuchstaben beginnen möchten, formulieren Sie ihn um. Schreiben Sie beispielsweise „You can use the npm package manager to...“ statt „npm allows you to...“.

### Kurzformen

Unser Schreibstil ist eher locker. Im Englischen können Sie daher Kurzformen wie „don't“, „can't“ und „shouldn't“ verwenden, wenn Sie diese bevorzugen.

### Zahlen und Zahlzeichen

- **Kommas**: Verwenden Sie im laufenden englischen Text Kommas nur bei Zahlen mit mindestens fünf Stellen.
  - **Richtig**: 4000; 54,000
  - **Falsch**: 4,000; 54000

- **Datumsangaben**: Verwenden Sie für Datumsangaben außerhalb von Codebeispielen das Format „January 1, 1900“.
  - **Richtig**: February 24, 1906
  - **Falsch**: February 24th, 1906; 24 February, 1906; 24/02/1906

  Alternativ können Sie das Format YYYY/MM/DD verwenden.
  - **Richtig**: 1906/02/24
  - **Falsch**: 02/24/1906; 24/02/1906; 02/24/06

- **Jahrzehnte**: Verwenden Sie das Format „1990s“ ohne Apostroph.
  - **Richtig**: 1920s
  - **Falsch**: 1920's

- **Plural von Zahlzeichen**: Hängen Sie „s“ an und verwenden Sie keinen Apostroph.
  - **Richtig**: 486s
  - **Falsch**: 486's

### Pluralbildung

Verwenden Sie englische Pluralformen statt lateinisch oder griechisch beeinflusster Formen.

- **Richtig**: syllabuses, octopuses
- **Falsch**: syllabi, octopi

### Apostrophe und Anführungszeichen

Verwenden Sie keine typografischen Anführungszeichen oder Apostrophe. Auf MDN Web Docs verwenden wir ausschließlich gerade Zeichen, um eine einheitliche Schreibweise sicherzustellen. Gelangen typografische Zeichen in Codeausschnitte – auch in Inline-Code –, könnten Leser sie kopieren und einfügen und erwarten, dass der Code funktioniert. Das wird er nicht.

- **Richtig**: Please don't use "curly quotes."
- **Falsch**: Please don&rsquo;t use &ldquo;curly quotes.&rdquo;

### Kommas

Die folgende Liste beschreibt häufige Fälle, in denen die englischen Kommaregeln zu beachten sind:

- **Nach einleitenden Nebensätzen**: Ein einleitender Nebensatz steht üblicherweise am Satzanfang. Setzen Sie danach ein Komma, um ihn vom folgenden Hauptsatz zu trennen.
  - Beispiel 1:
    - **Richtig**: „In this example, you will learn how to use a comma.“
    - **Falsch**: „In this example you will learn how to use a comma.“
  - Beispiel 2:
    - **Richtig**: „If you are looking for guidelines, refer to our writing style guide.“
    - **Falsch**: „If you are looking for guidelines refer to our writing style guide.“
  - Beispiel 3:
    - **Richtig**: „On mobile platforms, you tend to get a numeric keypad for entering data.“
    - **Falsch**: „On mobile platforms you tend to get a numeric keypad for entering data.“

- **Vor Konjunktionen**: Das sogenannte Oxford-Komma steht in einer Aufzählung von mindestens drei Elementen vor der abschließenden Konjunktion. Auf MDN Web Docs verwenden wir dieses Komma. Auch die übrigen Elemente der Aufzählung werden durch Kommas getrennt.
  - **Richtig**: „I will travel on trains, planes, and automobiles.“
  - **Falsch**: „I will travel on trains, planes and automobiles.“

  Setzen Sie in einer Aufzählung mit nur zwei Elementen kein Komma vor „and“ oder „or“.
  - **Richtig**: „My dog is cute and smart.“
  - **Falsch**: „My dog is cute, and smart.“

  Setzen Sie ein Komma vor „and“, „but“ oder „or“, wenn die Konjunktion zwei Hauptsätze verbindet. Wird der Satz dadurch sehr lang oder kompliziert, sollten Sie ihn in zwei Sätze aufteilen.
  - Beispiel 1:
    - **Richtig**: „You can perform this step, but you need to pay attention to the file setting.“
    - **Falsch**: „You can perform this step but you need to pay attention to the file setting.“
  - Beispiel 2:
    - **Richtig**: „My father is strict but loving.“
    - **Falsch**: „My father is strict, but loving.“

- **Vor „that“ und „which“**: Ein notwendiger Relativsatz ist für die Bedeutung des Satzes wesentlich und wird nicht durch Kommas vom übrigen Satz abgetrennt. Er beginnt üblicherweise mit „that“; davor sollte **kein** Komma stehen.
  - **Richtig**: „We have put together a course that includes all the essential information you need to work towards your goal.“
  - **Falsch**: „We have put together a course, that includes all the essential information you need to work towards your goal.“

  Ein nicht notwendiger Relativsatz ergänzt Informationen, die für die Bedeutung des Satzes nicht wesentlich sind. Er beginnt üblicherweise mit „which“ und sollte durch ein vorangestelltes Komma abgetrennt werden.
  - **Richtig**: „You write a policy, which is an allowed list of origins for each feature.“
  - **Falsch**: „You write a policy which is an allowed list of origins for each feature.“

- **Vor „such as“**: Wenn „such as“ einen nicht notwendigen Zusatz einleitet und der übrige Satz eigenständig ist, setzen Sie davor ein Komma.
  - **Richtig**: „The Array object has methods for manipulating arrays in various ways, such as joining, reversing, and sorting them.“
  - **Falsch**: „The Array object has methods for manipulating arrays in various ways such as joining, reversing, and sorting them.“

  Das folgende Beispiel zeigt, wann vor „such as“ kein Komma steht. Hier ist der mit „such as“ eingeleitete Teil für die Bedeutung des Satzes wesentlich.
  - **Richtig**: „Web applications are becoming more powerful by adding features such as audio and video manipulation and allowing access to raw data using WebSockets.“
  - **Falsch**: „Web applications are becoming more powerful by adding features, such as audio and video manipulation, and allowing access to raw data using WebSockets.“

### Bindestriche

Setzen Sie in zusammengesetzten englischen Wörtern nur dann einen Bindestrich, wenn der letzte Buchstabe des Präfixes ein Vokal ist und mit dem ersten Buchstaben des Grundworts übereinstimmt.

- **Richtig**: re-elect, co-op, email
- **Falsch**: reelect, coop, e&#45;mail

### Rechtschreibung

Verwenden Sie amerikanisches Englisch.

Orientieren Sie sich grundsätzlich am ersten Eintrag auf [Dictionary.com](https://www.dictionary.com/), sofern dieser nicht als abweichende Schreibweise oder als vorwiegend nicht amerikanisches Englisch gekennzeichnet ist. Wenn Sie beispielsweise [„behaviour“ nachschlagen](https://www.dictionary.com/browse/behaviour) – mit einem zusätzlichen _u_ gegenüber der amerikanischen Standardschreibweise –, finden Sie den Hinweis „Chiefly British“ und einen Link zur amerikanischen Standardform [„behavior“](https://www.dictionary.com/browse/behavior). Verwenden Sie keine abweichenden Schreibweisen.

<!-- cSpell:ignore localise behaviour colour -->

- **Richtig**: localize, behavior, color
- **Falsch**: localise, behaviour, colour

Zur Erkennung von Rechtschreibfehlern verwenden wir [cSpell](https://cspell.org/). Es wird jede Woche ausgeführt und erstellt im Repository [einen Bericht über Rechtschreibfehler](https://github.com/mdn/content/issues?q=Weekly+spelling+check+is%3Aissue+in%3Atitle). Sie können es mit dem folgenden Befehl auch lokal ausführen:

```bash
npm run lint:typos
```

Im Repository pflegen wir mehrere Wortlisten unter [`.vscode/dictionaries`](https://github.com/mdn/content/tree/main/.vscode/dictionaries). Sie enthalten zulässige Wörter, die nicht in den Standardwörterbüchern stehen. Wenn ein gültiges Wort von der Rechtschreibprüfung gemeldet wird, können Sie es in eine dieser Listen aufnehmen. In [`.vscode/cspell.json`](https://github.com/mdn/content/blob/main/.vscode/cspell.json) erfahren Sie, was die einzelnen Wörterbücher enthalten und wie die Rechtschreibprüfung konfiguriert ist.

### Terminologie

Für bestimmte technische Begriffe empfehlen wir Folgendes:

- **HTML-Elemente**: Verwenden Sie für HTML- und XML-Elemente die Bezeichnung „Element“ statt „Tag“. Schreiben Sie den Elementnamen außerdem in spitzen Klammern „<>“ und formatieren Sie ihn mit Backticks (`` ` ``). Wenn Sie beispielsweise \<input\> zwischen Backticks setzen, erscheint es wie vorgesehen als `<input>`.
  - **Richtig**: das `<span>`-Element
  - **Falsch**: der span-Tag

  Auf MDN können Sie ein HTML-Element optional mit dem [`HTMLElement`-Makro](/de/docs/MDN/Writing_guidelines/Page_structures/Macros/Commonly_used_macros#linking_to_reference_pages) angeben. Es formatiert das Element, fügt die spitzen Klammern „<>“ hinzu und verlinkt auf die Referenzseite.
  - **Mit Backticks**: `<span>`
  - **Mit dem Makro**: {{HTMLElement("span")}} (Markdown-Quelltext: `\{{HTMLElement("span")}}`)

- **Parameter und Argumente**: Auf MDN Web Docs wird der Begriff **Parameter** bevorzugt. Vermeiden Sie nach Möglichkeit den Begriff „Argumente“, damit die Terminologie einheitlich bleibt.

- **Aktionen in der Benutzeroberfläche**: Beschreiben Sie Aktionen in Schrittfolgen im Imperativ. Benennen Sie das Element der Benutzeroberfläche anhand seiner Beschriftung und seines Typs.
  - **Richtig**: „Klicken Sie auf die Schaltfläche Edit.“
  - **Falsch**: „Klicken Sie auf Edit.“

### Aktiv und Passiv

Das Aktiv wird bevorzugt, aber das Passiv ist angesichts des lockeren Stils unserer Inhalte ebenfalls zulässig. Achten Sie dabei auf Einheitlichkeit.

## Bestandteile einer Seite

Dieser Abschnitt enthält Richtlinien für verschiedene Bestandteile einer Seite, etwa Überschriften, Hinweise, Links und Beispiele.

- [Codebeispiele](#codebeispiele)
- [Querverweise](#cross-references_linking)
- [Externe Links](#externe_links)
- [Verkürzte URLs](#shortened_urls_shortlinks)
- [Überschriftenebenen](#überschriftenebenen)
- [Bilder und andere Medien](#bilder_und_andere_medien)
- [Listen](#listen)
- [Abschnitt „Siehe auch“](#abschnitt_„siehe_auch“)
- [Unterseiten](#unterseiten)
- [Slugs](#slugs)
- [Titel](#titel)

### Codebeispiele

Eine Seite auf MDN Web Docs kann mehrere Codebeispiele enthalten. Die folgende Liste enthält Empfehlungen für Codebeispiele:

- Jedes Codebeispiel sollte Folgendes enthalten:
  - **Überschrift**: Eine kurze Überschrift der Ebene `###` (`<h3>`), die das gezeigte Szenario beschreibt, beispielsweise „Versatzdruck verwenden“ oder „Zum Stil der vorherigen Ebene zurückkehren“.
  - **Beschreibung**: Eine kurze Beschreibung vor dem Code, die erklärt, worauf Leser besonders achten sollen. Zum Beispiel: „Im folgenden Beispiel werden im CSS zwei Kaskadenebenen definiert: `base` und `special`.“
  - **Erklärung des Ergebnisses**: Eine Erklärung nach dem Code, die das Ergebnis beschreibt und erläutert, wie der Code funktioniert.
- Ein Codebeispiel sollte grundsätzlich nicht nur die Syntax und Verwendung einer Funktion zeigen, sondern auch ihren Zweck und Situationen verdeutlichen, in denen Webentwickler sie verwenden möchten oder müssen.
- Umfangreiche Codebeispiele können in kleinere logische Teile zerlegt werden, die sich einzeln beschreiben lassen.
- Wenn Sie [interaktive Beispiele](/de/docs/MDN/Writing_guidelines/Page_structures/Live_samples) hinzufügen, beachten Sie: Alle Codeblöcke eines Beispiels mit demselben Typ (HTML, CSS oder JavaScript) werden vor der Ausführung zusammengefügt. Dadurch können Sie den Code in mehrere Abschnitte aufteilen und jeden Abschnitt bei Bedarf mit eigenen Beschreibungen und Überschriften versehen. Das macht die Dokumentation von Code besonders leistungsfähig und flexibel.

Wie Sie Codebeispiele für MDN Web Docs gestalten und formatieren, erfahren Sie in unseren [Richtlinien zur Gestaltung von Codebeispielen](/de/docs/MDN/Writing_guidelines/Code_style_guide).

### Querverweise

Wenn Sie anhand des Titels auf eine andere MDN-Seite oder einen Abschnitt verweisen, verwenden Sie im Linktext Groß- und Kleinschreibung im Satzstil, entsprechend dem Seiten- oder Abschnittstitel. Tun Sie das auch dann, wenn der verlinkte Titel anders geschrieben ist – möglicherweise ist dessen Groß- und Kleinschreibung falsch. Setzen Sie den Linktext nicht in Anführungszeichen. Für einen Verweis auf eine MDN-Seite anhand ihres Titels verwenden Sie diesen Stil:

- **Richtig**: „Lesen Sie den Leitfaden [Flex-Elemente anordnen](/de/docs/Web/CSS/Guides/Flexible_box_layout/Ordering_items).“
- **Falsch**: „Lesen Sie den Leitfaden ‚[Flex-Elemente anordnen](/de/docs/Web/CSS/Guides/Flexible_box_layout/Ordering_items)‘.“

Verwenden Sie für Links auf Abschnitte einer Seite einen einheitlichen Stil:

- **Richtig**: „Weitere Informationen finden Sie im Abschnitt [Speicherzuweisung in JavaScript](/de/docs/Web/JavaScript/Guide/Memory_management#allocation_in_javascript) des Leitfadens _Speicherverwaltung_.“

Wenn der verlinkte Abschnitt auf derselben Seite steht, können Sie seine Position mit einer beschreibenden Formulierung andeuten.

- **Richtig**: „Dieses Konzept wird im Abschnitt [Barrierefreiheit](/de/docs/Web/CSS/Reference/Values/gradient/repeating-conic-gradient#accessibility) dieses Dokuments ausführlicher beschrieben.“
- **Falsch**: „Dieses Konzept wird im Abschnitt [Barrierefreiheit](/de/docs/Web/CSS/Reference/Values/gradient/repeating-conic-gradient#accessibility) weiter unten ausführlicher beschrieben.“

Auf MDN können Sie Referenzseiten auch mithilfe von Makros verlinken. Diese sind auf der Seite [Häufig verwendete Makros](/de/docs/MDN/Writing_guidelines/Page_structures/Macros/Commonly_used_macros#linking_to_reference_pages) beschrieben. Verwenden Sie beispielsweise das Makro `HTMLElement` für die Referenzseite eines HTML-Elements und das Makro `CSSxRef` für die Referenzseite einer CSS-Eigenschaft.

Ähnliche Regeln für Querverweise gelten in den Abschnitten [Siehe auch](#siehe_auch) am Ende von Referenzseiten, Glossarseiten und Leitfäden.

### Externe Links

Externe Links sind auf MDN Web Docs in bestimmten Situationen erlaubt. Entscheiden Sie anhand der Richtlinien in diesem Abschnitt, ob ein externer Link geeignet ist. Pull Requests mit externen Links, die diese Richtlinien nicht erfüllen, werden abgelehnt.

Wenn Sie einen externen Link in Inhalte zum [Erlernen der Webentwicklung](/de/docs/Learn_web_development) aufnehmen möchten, lesen Sie auch [Richtlinien für Lerninhalte > Partnerlinks und Einbettungen](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds).

Stellen Sie grundsätzlich sicher, dass ein neuer externer Link möglichst wenig Risiko für Folgendes birgt:

- Defekte oder veraltete Links
- Den Eindruck einer Empfehlung, insbesondere für kommerzielle Produkte oder Dienstleistungen
- Den Versuch, MDN Web Docs zur Verbreitung von Spam zu nutzen
- Kurzlinks, die das Linkziel verschleiern

> [!NOTE]
> Bevor Sie einen externen Link hinzufügen, prüfen Sie, ob Sie stattdessen auf Inhalte innerhalb von MDN Web Docs verweisen können. Interne Links sind leichter zu pflegen und machen MDN Web Docs insgesamt wertvoller für Leser.

- **Gute externe Links**: Gute externe Links führen zu relevanten, beständigen und allgemein vertrauenswürdigen Ressourcen. Bevorzugen Sie externe Inhalte, die:
  - einzigartig oder unverzichtbar sind, beispielsweise ein IETF-RFC,
  - für eine Quellenangabe, ein Zitat oder eine Anerkennung erforderlich sind, beispielsweise im Rahmen einer Creative-Commons-Namensnennung,
  - zum jeweiligen Thema voraussichtlich besser gepflegt werden, als wenn wir die Inhalte selbst auf MDN Web Docs übernehmen würden, beispielsweise Versionshinweise eines Anbieters,
  - Open Source oder gemeinschaftlich organisiert sind, ähnlich wie MDN Web Docs.

- **Schlechte externe Links**: Schlechte externe Links sind wenig relevant, schwer zu pflegen oder nicht barrierefrei zugänglich oder stellen andere Hürden für Leser dar. Vermeiden Sie Links auf Inhalte, die:
  - allgemein oder unspezifisch sind, beispielsweise die Startseite eines Anbieters statt der passenden Dokumentation,
  - kurzlebig oder ungepflegt sind, beispielsweise eine einmalige Ankündigung,
  - vor allem der Eigenwerbung dienen, beispielsweise ein eigenes Projekt außerhalb von MDN Web Docs,
  - nur gegen Bezahlung zugänglich sind, beispielsweise ein teurer Kurs, der für Hobbyentwickler, Studierende oder Leser in Ländern mit niedrigerem Einkommen unerschwinglich ist,
  - nicht barrierefrei sind, beispielsweise ein Video ohne Untertitel.

- **Links zur Eigenwerbung oder zu Spam**: Persönliche Blogbeiträge, Konferenzvorträge und GitHub-Repositories können wertvoll sein. Links auf eigene Ressourcen können aber den Eindruck eines Interessenkonflikts erwecken. Überlegen Sie daher besonders sorgfältig, bevor Sie auf Ressourcen verlinken, zu denen Sie eine geschäftliche oder persönliche Beziehung haben.

  > [!NOTE]
  > Wenn Sie eine geschäftliche oder persönliche Beziehung zum Ziel eines Links haben, müssen Sie diese in Ihrem Pull Request offenlegen. Andernfalls kann Ihre weitere Mitarbeit an MDN Web Docs gefährdet sein.

  Manchmal sind solche Links relevant und angemessen. Wenn Sie beispielsweise an einer Spezifikation mitarbeiten und Dokumentation zu dieser Spezifikation beitragen, ist ein Link darauf zu erwarten und zulässig. Sie müssen Ihre Beziehung zum Linkziel jedoch offenlegen.

### Verkürzte URLs

Ein URL-Kürzungsdienst wie TinyURL oder Bitly kann lange Links in kurze, leichter zu merkende URLs umwandeln, sogenannte „Kurzlinks“. Allerdings verschleiern solche Links das Ziel der URL. Bei manchen Diensten lässt sich das Ziel nachträglich ändern, was für schädliche Zwecke missbraucht werden kann.

Verwenden Sie keine Links, die über URL-Kürzungsdienste Dritter erstellt wurden und deren Kurzlinks Nutzer selbst erzeugen können. Wenn beispielsweise `https://myshort.link/foobar` von einer beliebigen Person erstellt wurde und auf `https://example.com/somelongURL/details/show?page_id=foobar` weiterleitet, verwenden Sie die längere URL von `example.com`.

<!-- markdownlint-disable search-replace -->

Kurzlinks, die von derselben Organisation betrieben werden wie die Ziel-URLs, sind dagegen erwünscht. `https://bugzil.la` gehört Mozilla und wird von Mozilla betrieben. Der Dienst leitet auf `https://bugzilla.mozilla.org/` weiter, eine ebenfalls Mozilla gehörende Domain. Verwenden Sie in diesem Fall die kürzere URL, beispielsweise `https://bugzil.la/1682349` statt `https://bugzilla.mozilla.org/show_bug.cgi?id=1682349`.

<!-- markdownlint-enable search-replace -->

### Überschriftenebenen

Wenn ein neuer Absatz einen neuen Abschnitt beginnt, fügen Sie eine Überschrift hinzu. Verwenden Sie diese Markdown-Überschriftenebenen in absteigender Reihenfolge, ohne Ebenen zu überspringen: `##`, danach `###` und dann `####`. Sie entsprechen den [HTML-Überschriftenelementen](/de/docs/Web/HTML/Reference/Elements/Heading_Elements) `<h2>`, `<h3>` und `<h4>`.

`##` ist die höchste zulässige Ebene, weil `#` für den Seitentitel reserviert ist. Wir empfehlen, nicht mehr als drei Überschriftenebenen zu verwenden. Wenn Sie eine vierte Ebene benötigen, sollten Sie den Artikel in mehrere kürzere Artikel mit einer Übersichtsseite aufteilen. Alternativ können Sie Informationen als Aufzählung darstellen, statt eine Überschrift der vierten Ebene zu verwenden.

Beachten Sie beim Erstellen von Zwischenüberschriften Folgendes:

- **Erstellen Sie keine einzelnen Unterabschnitte.** Unterteilen Sie ein Thema nicht in nur ein Unterthema. Verwenden Sie entweder mindestens zwei Unterüberschriften oder keine.
- **Verwenden Sie in Überschriften keine Inline-Stile, Klassen oder Makros.** Backticks für Codebegriffe sind jedoch erlaubt, beispielsweise „Die Schnittstelle `FooBar` verwenden“.
- **Lassen Sie Überschriften nicht unmittelbar aufeinanderfolgen.** Zwischen einer Überschrift und ihrer ersten Unterüberschrift sollte erklärender Text stehen. Andernfalls wirkt der Abschnitt ungünstig und bietet zu Beginn keine Einführung.

### Bilder und andere Medien

Wenn Sie Bilder oder andere Medien auf einer Seite verwenden, beachten Sie diese Richtlinien:

- Stellen Sie sicher, dass die Medienlizenz die Verwendung erlaubt. Bevorzugen Sie Medien mit möglichst freizügigen Lizenzen wie [CC0](https://wiki.creativecommons.org/CC0) oder zumindest einer Lizenz, die mit unserer allgemeinen Inhaltslizenz – der [Creative Commons Attribution-ShareAlike-Lizenz](https://creativecommons.org/licenses/by-sa/2.5/) (CC-BY-SA) – vereinbar ist.
- Verarbeiten Sie Bilder mit <https://tinypng.com> oder <https://imageoptim.com>, um die Seitengröße zu verringern.
- Verarbeiten Sie `SVG`-Code mit [SVGOMG](https://jakearchibald.github.io/svgomg/) und stellen Sie sicher, dass die `SVG`-Datei am Dateiende eine Leerzeile enthält.
- Jedes Bild muss [aussagekräftigen `alt`-Text enthalten](/de/docs/MDN/Writing_guidelines/Howto/Images_media#adding_alternative_text_to_images).

### Listen

Listen sollten auf allen Seiten einheitlich formatiert und aufgebaut sein. Jeder Listeneintrag sollte passend mit Satzzeichen versehen sein, unabhängig vom Listenformat. Je nach Listenart sollten Sie Ihre Formulierungen jedoch wie in den folgenden Abschnitten beschrieben anpassen. Leiten Sie beide Listenarten mit einem Satz ein, der ihren Inhalt beschreibt.

- **Aufzählungen**: Verwenden Sie Aufzählungen, um zusammengehörige kurze Informationen zu gruppieren. Die Einträge sollten eine ähnliche Satzstruktur haben. Verwenden Sie die übliche Zeichensetzung: Vollständige Sätze enden mit einem Punkt, unvollständige Satzteile nicht.

  Wenn ein Listeneintrag mehrere Sätze enthält, muss jeder Satz mit einem Punkt enden, auch der letzte Satz des Eintrags. Das entspricht der Zeichensetzung in einem Absatz. Die folgende Aufzählung ist korrekt aufgebaut:

  > In diesem Beispiel sollten wir Folgendes aufnehmen:
  >
  > - Eine Bedingung mit einer kurzen Erklärung.
  > - Eine ähnliche Bedingung mit einer kurzen Erklärung.
  > - Eine weitere Bedingung mit einer zusätzlichen Erklärung.

  Beachten Sie, dass sich die Satzstruktur von Eintrag zu Eintrag wiederholt. Jeder Eintrag nennt eine Bedingung, gefolgt von einer kurzen Erklärung, und endet mit einem Punkt.

  Wenn die Einträge aus unvollständigen Sätzen bestehen, ist am Ende kein Punkt nötig. Zum Beispiel:

  > Die folgenden Eigenschaften für Farben sind in diesem Szenario hilfreich:
  >
  > - propertyA: Legt die Hintergrundfarbe fest
  > - propertyB: Fügt dem Text einen Schatten hinzu

  Wenn mindestens ein Eintrag ein vollständiger Satz ist, setzen Sie hinter jeden Eintrag einen Punkt – auch wenn ein Eintrag aus höchstens drei Wörtern besteht. Verwenden Sie nach Möglichkeit für alle Einträge dieselbe Struktur: entweder vollständige Sätze oder Satzteile.

- **Nummerierte Listen**: Nummerierte Listen dienen hauptsächlich dazu, einzelne Schritte einer Anleitung aufzuführen. Da Anleitungen komplex sein können, ist Klarheit besonders wichtig, vor allem bei längeren Einträgen. Beachten Sie wie bei Aufzählungen die üblichen Satzzeichen. Die folgende nummerierte Liste ist korrekt aufgebaut:

  > So strukturieren Sie eine nummerierte Liste:
  >
  > 1. Beginnen Sie mit einer Überschrift oder einem kurzen Absatz, der die Anleitung einführt. Es ist wichtig, vor den einzelnen Schritten den nötigen Kontext zu geben.
  > 2. Formulieren Sie die Anleitung und schreiben Sie jeden Schritt in einen eigenen nummerierten Eintrag.
  >    Eine Anleitung kann recht umfangreich sein. Schreiben Sie daher klar und achten Sie auf korrekte Zeichensetzung.
  > 3. Ergänzen Sie nach der nummerierten Liste eine kurze abschließende Zusammenfassung oder eine Erklärung des erwarteten Ergebnisses.

  Das folgende Beispiel zeigt eine abschließende Erklärung zur vorangehenden Liste:

  > Wir haben eine kurze nummerierte Liste erstellt, deren Schritte zeigen, wie eine nummerierte Liste richtig formatiert wird.

  Die Einträge einer nummerierten Liste lesen sich wie kurze Absätze. Da solche Listen häufig Anweisungen enthalten oder durch einen geordneten Ablauf führen, sollte jeder Eintrag auf einen Schritt konzentriert sein.

### Abschnitt „Siehe auch“

Die meisten Leitfäden, Referenzseiten und auch Glossarseiten auf MDN Web Docs enthalten am Ende einen Abschnitt _Siehe auch_. Er enthält [Querverweise](#cross-references_linking) auf verwandte Themen innerhalb von MDN und manchmal Links auf passende externe Artikel. Ein Beispiel ist der [Abschnitt „Siehe auch“](/de/docs/Web/CSS/Reference/At-rules/@layer#see_also) auf der Seite zu `@layer`.

Stellen Sie die Links in einem Abschnitt „Siehe auch“ grundsätzlich als [Aufzählung](#listen) dar, wobei jeder Eintrag eine Wortgruppe ist. Im MDN-Bereich [Webentwicklung lernen](/de/docs/Learn_web_development) hat der Abschnitt „Siehe auch“ dagegen das Format einer [Definitionsliste](/de/docs/MDN/Writing_guidelines/Howto/Markdown_in_MDN#definition_lists).

Beachten Sie die folgenden Richtlinien, wenn Sie einen Abschnitt „Siehe auch“ hinzufügen oder aktualisieren, damit MDN Web Docs einheitlich bleibt.

#### Linktext

- Der Linktext sollte dem Titel der verlinkten Seite oder des verlinkten Abschnitts entsprechen. Beispielsweise lautet der Linktext für diese [ARIA-Seite](/de/docs/Web/Accessibility/ARIA/Reference/Attributes) mit dem Seitentitel „ARIA states and properties“:
  - **Richtig**: [ARIA-Zustände und -Eigenschaften](/de/docs/Web/Accessibility/ARIA/Reference/Attributes)
- Verwenden Sie im Linktext Groß- und Kleinschreibung im Satzstil, auch wenn der verlinkte Seiten- oder Abschnittstitel anders geschrieben ist. Möglicherweise ist dessen Groß- und Kleinschreibung falsch. Für die Seite [Quirks Mode](/de/docs/Web/HTML/Guides/Quirks_mode_and_standards_mode) lautet der Linktext im korrekten englischen Satzstil beispielsweise:
  - **Richtig**: [Quirks mode](/de/docs/Web/HTML/Guides/Quirks_mode_and_standards_mode)
- Verwenden Sie auch bei externen Links Groß- und Kleinschreibung im Satzstil, selbst wenn der Titel auf der Zielseite anders geschrieben ist. Das sorgt für Einheitlichkeit auf MDN Web Docs. Ausnahmen sind Buchtitel.
- Auf MDN können Sie eine Seite optional mithilfe eines Makros verlinken, wie im Abschnitt [Referenzseiten verlinken](/de/docs/MDN/Writing_guidelines/Page_structures/Macros/Commonly_used_macros#linking_to_reference_pages) auf der Seite _Häufig verwendete Makros_ erklärt wird. Ein Makro versieht das Schlüsselwort im Linktext mit Codeformatierung, wie das nächste Beispiel zeigt.
- Am Anfang eines Listeneintrags ist kein englischer Artikel („A“, „An“, „The“) nötig. Am Ende ist kein Satzzeichen erforderlich, weil der Eintrag ein Begriff oder eine Wortgruppe ist.
  - **Richtig**: {{cssxref("revert-layer")}}
  - **Falsch**: Das Schlüsselwort {{cssxref("revert-layer")}}.
  - **Richtig**: [HTML DOM API](/de/docs/Web/API/HTML_DOM_API)
  - **Falsch**: Die [HTML DOM API](/de/docs/Web/API/HTML_DOM_API)
- Formatieren Sie Schlüsselwörter und Literale im Linktext mit Backticks (`` ` ``), wie in den vorangehenden Beispielen. Das gilt auch dann, wenn sie im Seiten- oder Abschnittstitel nicht so formatiert sind. Für den Seitentitel „Array() constructor“ lautet der Linktext beispielsweise [`Array()`-Konstruktor](/de/docs/Web/JavaScript/Reference/Global_Objects/Array/Array).

#### Beschreibender Text

- Halten Sie den Text um einen Link möglichst kurz. Falls Sie eine Beschreibung ergänzen, setzen Sie sie nach den Linktext und einen Doppelpunkt. Formulieren Sie die Beschreibung als Wortgruppe ohne abschließendes Satzzeichen. Platzieren Sie sämtliche Links am Anfang, damit die Liste leicht zu überfliegen ist.
  - **Richtig**: {{cssxref(":checked")}}, {{cssxref(":indeterminate")}}: CSS-Selektoren zur Gestaltung von Kontrollkästchen
- Verwenden Sie vor dem letzten Element einer Reihe nicht die Konjunktion „und“.
  - **Richtig**: {{cssxref("background-color")}}, {{cssxref("border-color")}}, {{cssxref("color")}}, {{cssxref("caret-color")}}, {{cssxref("column-rule-color")}}, {{cssxref("outline-color")}}, {{cssxref("text-decoration-color")}}, {{cssxref("text-emphasis-color")}}, {{cssxref("text-shadow")}}: Weitere Eigenschaften für Farben
- Nennen Sie bei externen Links nach Möglichkeit die Quellwebsite und das Veröffentlichungsjahr oder das Jahr der letzten Aktualisierung in Klammern, sofern dies sinnvoll ist. So erkennen Leser sofort, wohin der Link führt. Das Datum hilft ihnen, die Aktualität des Artikels einzuschätzen, und erleichtert es MDN-Mitwirkenden, lange nicht aktualisierte Links zu prüfen. Bei Links auf Wikipedia können Sie auf das Veröffentlichungs- oder Aktualisierungsdatum verzichten. Der folgende Eintrag zeigt einen Link auf den externen Artikel [Top-level await](https://v8.dev/features/top-level-await) im Abschnitt „Siehe auch“, ergänzt um Quelle und Jahr:
  - **Richtig**: [Top-level await](https://v8.dev/features/top-level-await) auf v8.dev (2019)
- Bei externen Links auf Bücher können Sie zusätzlich die Namen der Autoren nennen. Einige Beispiele finden Sie im Abschnitt [Weiterführende Literatur](#language_grammar_and_spelling). Nennen Sie bei verlinkten Blogbeiträgen oder GitHub-Repositories keine Autorennamen.

#### Reihenfolge der Links

- Führen Sie Links auf MDN-Seiten in dieser Reihenfolge auf: zuerst Referenzseiten, danach passende Leitfäden und Tutorials. Diese Reihenfolge erleichtert vor allem das Überfliegen der Liste.
- Wenn eine Liste interne und externe Links enthält, führen Sie zuerst die internen und dann die externen Links auf.
- Ordnen Sie die Links innerhalb dieser Gruppen alphabetisch oder vom Einfachen zum Anspruchsvollen – je nachdem, was im jeweiligen Zusammenhang sinnvoller ist.

### Unterseiten

Wenn Sie mehrere Artikel zu einem Thema oder Themenbereich hinzufügen, erstellen Sie üblicherweise zunächst eine Übersichtsseite und dann Unterseiten für die einzelnen Artikel. Die Übersichtsseite sollte mit einem oder zwei Absätzen beginnen, die das Thema oder die Technologie beschreiben. Danach sollte sie eine Liste der Unterseiten mit einer Beschreibung jeder Seite enthalten. Für das Einfügen von Seiten in diese Liste können Sie von uns erstellte Makros verwenden.

Betrachten Sie beispielsweise den [JavaScript](/de/docs/Web/JavaScript)-Leitfaden. Er ist wie folgt aufgebaut:

- [JavaScript/Guide](/de/docs/Web/JavaScript/Guide) – Hauptseite mit Inhaltsverzeichnis
- [JavaScript/Guide/JavaScript Overview](/de/docs/Web/JavaScript/Guide/Introduction)
- [JavaScript/Guide/Functions](/de/docs/Web/JavaScript/Guide/Functions)
- [JavaScript/Guide/Details of the Object Model](/de/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain)

Platzieren Sie Ihren Artikel nach Möglichkeit nicht auf der obersten Hierarchieebene. Das verlangsamt die Website und beeinträchtigt die Suche und die Seitennavigation.

### Slugs

Der Seitentitel wird oben auf der Seite angezeigt. Er kann sich vom „Slug“ unterscheiden, also dem Teil der Seiten-URL nach `<locale>/docs/`. Beachten Sie beim Festlegen eines Slugs die folgenden Richtlinien:

- Halten Sie Slugs kurz. Wenn Sie eine neue Hierarchieebene erstellen, sollte deren Bestandteil im Slug nur aus einem oder zwei Wörtern bestehen.
- Trennen Sie mehrere Wörter innerhalb eines Slug-Bestandteils durch Unterstriche, beispielsweise `Basic_HTML_syntax` in `/de/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax`.
- Verwenden Sie auch für jeden Slug-Bestandteil Groß- und Kleinschreibung im Satzstil, wie `Basic_HTML_syntax` im vorherigen Beispiel.

### Titel

Seitentitel erscheinen in Suchergebnissen und strukturieren die Seitenhierarchie in der Brotkrumennavigation am oberen Seitenrand. Wie im Abschnitt [Slugs](#slugs) erläutert, kann sich der Seitentitel vom „Slug“ unterscheiden.

Beachten Sie beim Schreiben von Titeln die folgenden Richtlinien:

- **Groß- und Kleinschreibung**: Auf MDN Web Docs sollten Seitentitel und Abschnittsüberschriften im englischen Satzstil geschrieben werden: Nur das erste Wort und Eigennamen werden großgeschrieben. Verwenden Sie nicht die Großschreibung für Überschriften, bei der die wichtigen Wörter großgeschrieben werden:
  - **Richtig**: „A new method for creating JavaScript rollovers“
  - **Falsch**: „A New Method for Creating JavaScript Rollovers“

  Viele ältere Seiten entstanden, bevor diese Regel eingeführt wurde. Sie können sie bei Bedarf aktualisieren. Wir passen sie nach und nach an.

- **Allgemeine Richtlinien**: Zu den ersten Schritten beim Schreiben gehört die Entscheidung, was Sie dokumentieren und wie Sie die Inhalte gliedern möchten. Ein Inhaltsverzeichnis kann Ihnen helfen, eine sinnvolle Reihenfolge festzulegen. Behandeln Sie zunächst einfache und dann zunehmend komplexe und fortgeschrittene Konzepte. Erklären Sie zuerst die Grundlagen und gehen Sie anschließend zu handlungsorientierten Themen über.

  Beachten Sie beim Schreiben von Seiten- und Abschnittstiteln Folgendes:
  - **Gehen Sie von höheren zu niedrigeren Ebenen**: Wechseln Sie, wie im Abschnitt [Überschriftenebenen](#überschriftenebenen) beschrieben, von `##` zu `####`, ohne Ebenen zu überspringen. Verwenden Sie höhere Ebenen für allgemeinere, einführende Titel und niedrigere Ebenen für spezifischere Titel.
  - **Gruppieren Sie logisch**: Fassen Sie zusammengehörige Unterabschnitte logisch unter einer übergeordneten Überschrift zusammen. Das Benennen der einzelnen Abschnitte kann Ihnen dabei helfen.
  - **Halten Sie Titel kurz**: Kurze Titel lassen sich im Text und im Inhaltsverzeichnis leichter überfliegen.
  - **Formulieren Sie Titel konkret**: Ein Titel sollte deutlich machen, welche Informationen der Abschnitt enthält. Für einen Abschnitt, der HTML-Elemente vorstellt, eignet sich beispielsweise „HTML-Elemente“ besser als „Einleitung“ oder „Überblick“.
  - **Konzentrieren Sie Titel auf ein Thema**: Ein Titel sollte ein Ziel, eine Idee oder ein Konzept benennen, das im Abschnitt behandelt wird. Vermeiden Sie deshalb nach Möglichkeit die Konjunktion „und“.
  - **Verwenden Sie einen parallelen Aufbau**: Formulieren Sie Titel derselben Überschriftenebene ähnlich. Wenn ein Titel der Ebene `###` beispielsweise ein englisches Gerundium wie „Installing“ verwendet, sollten möglichst alle Titel dieser Ebene Gerundien verwenden. Beginnt ein Titel mit einem Verb im Imperativ wie „Use“ oder „Configure“, sollten auch die anderen Titel dieser Ebene so beginnen.
  - **Wiederholen Sie übergeordnete Begriffe nicht**: Wiederholen Sie den Text einer übergeordneten Überschrift nicht in untergeordneten Titeln. In einem Abschnitt mit dem Titel „Kommas“ sollte eine Unterüberschrift beispielsweise „Nach einleitenden Nebensätzen“ statt „Kommas nach einleitenden Nebensätzen“ lauten.
  - **Beginnen Sie nicht mit einem Artikel**: Vermeiden Sie englische Artikel wie „a“, „an“ oder „the“ am Titelanfang.
  - **Fügen Sie eine Einleitung hinzu**: Schreiben Sie nach einem Titel einen kurzen Einführungstext, der erklärt, was der Abschnitt behandelt.

## Siehe auch

- [Richtlinien zum Schreiben von Codebeispielen](/de/docs/MDN/Writing_guidelines/Code_style_guide)
- [Richtlinien zum Schreiben von HTML-Codebeispielen](/de/docs/MDN/Writing_guidelines/Code_style_guide/HTML)
- [Richtlinien zum Schreiben von CSS-Codebeispielen](/de/docs/MDN/Writing_guidelines/Code_style_guide/CSS)
- [Richtlinien zum Schreiben von JavaScript-Codebeispielen](/de/docs/MDN/Writing_guidelines/Code_style_guide/JavaScript)
- [Richtlinien zum Schreiben von Codebeispielen für die Shell-Eingabeaufforderung](/de/docs/MDN/Writing_guidelines/Code_style_guide/Shell)

## Weiterführende Literatur

### Weitere Stilrichtlinien

Wenn Sie Fragen zu Sprachgebrauch und Stil haben, die dieser Leitfaden nicht beantwortet, empfehlen wir den [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/) oder das [Chicago Manual of Style](https://www.chicagomanualofstyle.org/).

### Sprache, Grammatik und Rechtschreibung

Wenn Sie Ihre Fähigkeiten im Schreiben und Überarbeiten von Texten verbessern möchten, können die folgenden Ressourcen hilfreich sein:

- [Häufige Fehler im englischen Sprachgebrauch](https://brians.wsu.edu/common-errors-in-english-usage/) auf brians.wsu.edu
- [Englische Sprache und Sprachgebrauch](https://english.stackexchange.com/) auf english.stackexchange.com: Frage-und-Antwort-Website zum englischen Sprachgebrauch
- [Merriam-Webster's Concise Dictionary of English Usage](https://books.google.com/books?id=UDIjAQAAIAAJ) auf google.com/books (veröffentlicht 2002): Wissenschaftlich fundierte, aber leicht verständliche Ratschläge auf Basis sprachlicher Belege; besonders hilfreich für Menschen, die Englisch nicht als Muttersprache sprechen, insbesondere bei der Verwendung von Präpositionen
- [On Writing Well](https://www.harpercollins.com/products/on-writing-well-william-zinsser) von William Zinsser auf harpercollins.com (veröffentlicht 2016)
- [Style: Lessons in Clarity and Grace](https://books.google.com/books?id=QjskvgEACAAJ) von Joseph Williams und Gregory Colomb auf google.com/books (veröffentlicht 2019)
