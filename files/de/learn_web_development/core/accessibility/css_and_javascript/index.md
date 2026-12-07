---
title: Best Practices für Barrierefreiheit mit CSS und JavaScript
short-title: Barrierefreies CSS und JavaScript
slug: Learn_web_development/Core/Accessibility/CSS_and_JavaScript
l10n:
  sourceCommit: 9caa1085f51ecbbb505958bd03a9e908c55f884a
---

{{PreviousMenuNext("Learn_web_development/Core/Accessibility/Test_your_skills/HTML","Learn_web_development/Core/Accessibility/Test_your_skills/CSS_and_JavaScript", "Learn_web_development/Core/Accessibility")}}

Richtig eingesetzt können CSS und JavaScript barrierefreie Weberlebnisse ermöglichen. Bei falscher Verwendung können sie die Barrierefreiheit jedoch erheblich beeinträchtigen. Dieser Artikel beschreibt einige Best Practices für CSS und JavaScript, die Sie berücksichtigen sollten, damit auch komplexe Inhalte möglichst barrierefrei sind.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>Vertrautheit mit <a href="/de/docs/Learn_web_development/Core/Structuring_content">HTML</a> und <a href="/de/docs/Learn_web_development/Core/Styling_basics">CSS</a> sowie ein <a href="/de/docs/Learn_web_development/Core/Accessibility/What_is_accessibility">grundlegendes Verständnis von Barrierefreiheit</a>.</td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Barrierefreie Textgrößen und Layouts.</li>
          <li>Farbkontrast.</li>
          <li>Die Bedeutung von <code>:focus</code>- und <code>:hover</code>-Styles.</li>
          <li>Sinnvoller Einsatz von Animationen: Setzen Sie Animationen dezent ein und bieten Sie eine Möglichkeit, sie auszuschalten.</li>
          <li>Best Practices für das Ausblenden von Inhalten, ohne sie unzugänglich zu machen.</li>
          <li>Warum es auch zu viel JavaScript geben kann und welchen Wert unaufdringliches JavaScript hat.</li>
          <li>Der sinnvolle Einsatz von Events, damit bestimmte Arten der Bedienung nicht ausgeschlossen werden.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Sind CSS und JavaScript barrierefrei?

CSS und JavaScript sind für die Barrierefreiheit nicht so unmittelbar wichtig wie HTML. Je nachdem, wie sie eingesetzt werden, können sie die Barrierefreiheit aber verbessern oder beeinträchtigen. Anders ausgedrückt: Sie sollten einige Best Practices beachten, damit Ihre Verwendung von CSS und JavaScript die Barrierefreiheit Ihrer Dokumente nicht beeinträchtigt.

## CSS

Beginnen wir mit CSS.

### Korrekte Semantik und Erwartungen der Benutzer

Mit CSS lässt sich jedes HTML-Element so gestalten, dass es wie _etwas Beliebiges_ aussieht. Das bedeutet aber nicht, dass Sie das tun sollten. Wie wir in unserem Artikel [HTML: Eine gute Grundlage für Barrierefreiheit](/de/docs/Learn_web_development/Core/Accessibility/HTML) mehrfach erwähnt haben, sollten Sie nach Möglichkeit immer das passende semantische Element verwenden. Andernfalls kann es zu Verwirrung und Problemen bei der Bedienbarkeit kommen – für alle, besonders aber für Menschen mit Behinderungen. Die korrekte Semantik hängt eng mit den Erwartungen der Benutzer zusammen: Elemente sehen ihrer Funktion entsprechend auf eine bestimmte Weise aus und verhalten sich auf eine bestimmte Weise. Benutzer erwarten diese vertrauten Konventionen.

Beispielsweise können Benutzer eines Screenreaders nicht anhand von Überschriften durch eine Seite navigieren, wenn der Entwickler die Inhalte nicht mit den passenden Überschriftenelementen ausgezeichnet hat. Ebenso verliert eine Überschrift ihren visuellen Zweck, wenn Sie sie so gestalten, dass sie nicht mehr wie eine Überschrift aussieht.

Kurz gesagt: Sie können das Erscheinungsbild eines Seitenelements an Ihr Design anpassen. Verändern Sie es aber nicht so stark, dass es nicht mehr wie erwartet aussieht oder funktioniert. Die folgenden Abschnitte fassen die wichtigsten HTML-Funktionen zusammen, die Sie dabei berücksichtigen sollten.

#### Struktur von „Standard“-Textinhalten

Überschriften, Absätze und Listen – die grundlegenden Textinhalte Ihrer Seite:

```html
<h1>Heading</h1>

<p>Paragraph</p>

<ul>
  <li>My list</li>
  <li>has two items.</li>
</ul>
```

Typisches CSS könnte so aussehen:

```css
h1 {
  font-size: 5rem;
}

p,
li {
  line-height: 1.5;
  font-size: 1.6rem;
}
```

Sie sollten:

- Sinnvolle Schriftgrößen, Zeilenhöhen, Zeichenabstände usw. wählen, damit Ihr Text logisch strukturiert, gut lesbar und angenehm zu lesen ist.
- Dafür sorgen, dass sich Ihre Überschriften vom Fließtext abheben – üblicherweise sind sie wie in der Standarddarstellung groß und fett. Ihre Listen sollten als Listen erkennbar sein.
- Darauf achten, dass sich die Textfarbe deutlich von der Hintergrundfarbe abhebt.

Weitere Informationen finden Sie unter [Überschriften und Absätze in HTML](/de/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs) und [Textgestaltung mit CSS](/de/docs/Learn_web_development/Core/Text_styling).

#### Hervorgehobener Text

Inline-Markup, das dem umschlossenen Text eine bestimmte Hervorhebung verleiht:

```html
<p>The water is <em>very hot</em>.</p>

<p>
  Water droplets collecting on surfaces is called <strong>condensation</strong>.
</p>
```

Sie können hervorgehobenen Text beispielsweise mit einer dezenten Farbe versehen:

```css
strong,
em {
  color: #a60000;
}
```

In der Regel müssen Sie Hervorhebungselemente jedoch nicht wesentlich anders gestalten. Die üblichen Konventionen für fetten und kursiven Text sind leicht zu erkennen; eine Änderung kann Verwirrung stiften. Weitere Informationen finden Sie unter [Hervorhebung und Wichtigkeit](/de/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance).

#### Abkürzungen

Ein Element, mit dem eine Abkürzung, ein Akronym oder ein Initialwort seiner ausgeschriebenen Form zugeordnet werden kann:

```html
<p>
  Web content is marked up using Hypertext Markup Language, or
  <abbr>HTML</abbr>.
</p>
```

Auch dieses Element können Sie auf einfache Weise gestalten:

```css
abbr {
  color: #a60000;
}
```

Die übliche Darstellung von Abkürzungen ist eine gepunktete Unterstreichung. Es ist nicht ratsam, deutlich davon abzuweichen. Weitere Informationen finden Sie unter [Abkürzungen](/de/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features#abbreviations).

#### Links

Hyperlinks – mit ihnen gelangen Sie zu anderen Orten im Web:

```html
<p>Visit the <a href="https://www.mozilla.org">Mozilla homepage</a>.</p>
```

Einige einfache Styles für Links sehen so aus:

```css
a {
  color: red;
}

a:hover,
a:visited,
a:focus {
  color: #a60000;
  text-decoration: none;
}

a:active {
  color: black;
  background-color: #a60000;
}
```

Üblicherweise sind Links im Normalzustand unterstrichen und haben eine andere Farbe (standardmäßig Blau). Bereits besuchte Links haben eine weitere Farbvariante (standardmäßig Violett), aktivierte Links wiederum eine andere Farbe (standardmäßig Rot). Außerdem ändert sich der Mauszeiger zu einem Zeigersymbol, wenn die Maus über einem Link steht. Ein Link wird hervorgehoben, wenn er den Fokus erhält (beispielsweise durch Navigation mit der Tabulatortaste) oder aktiviert wird. Die folgenden Bilder zeigen die Hervorhebung in Firefox (eine gepunktete Kontur) und Chrome (eine blaue Kontur):

![Screenshot einer Linkliste im Firefox-Browser. Die Liste enthält vier Einträge. Der zweite Eintrag ist durch eine blaue gepunktete Kontur hervorgehoben, nachdem er durch Navigation mit der Tabulatortaste den Fokus erhalten hat.](focus-highlight-firefox.png)

![Screenshot einer Linkliste im Chrome-Browser. Die Liste enthält vier Einträge. Der dritte Eintrag ist durch eine blaue Kontur hervorgehoben, nachdem er durch Navigation mit der Tabulatortaste den Fokus erhalten hat.](focus-highlight-chrome.png)

Bei der Gestaltung von Links können Sie kreativ sein, solange Benutzer bei der Interaktion mit ihnen weiterhin eine Rückmeldung erhalten. Wenn sich der Zustand eines Links ändert, sollte das unbedingt erkennbar sein. Entfernen Sie weder den Zeiger-Cursor noch die Fokus-Kontur – beides sind wichtige Hilfen für Menschen, die die Tastatur verwenden.

#### Formularelemente

Elemente, mit denen Benutzer Daten auf Websites eingeben können:

```html
<div>
  <label for="name">Enter your name</label>
  <input type="text" id="name" name="name" />
</div>
```

Ein gutes CSS-Beispiel finden Sie in [form-css.html](https://github.com/mdn/learning-area/blob/main/accessibility/css/form-css.html) ([Live-Demo ansehen](https://mdn.github.io/learning-area/accessibility/css/form-css.html)).

Das meiste CSS, das Sie für Formulare schreiben, dient dazu, die Größe der Elemente festzulegen, Beschriftungen und Eingabefelder auszurichten und für ein übersichtliches Erscheinungsbild zu sorgen.

Sie sollten jedoch nicht zu stark von der visuellen Rückmeldung abweichen, die Formularelemente erwartungsgemäß erhalten, wenn sie den Fokus haben. Diese entspricht im Wesentlichen der Rückmeldung bei Links (siehe oben). Sie können die Styles für Fokus und Hover bei Formularelementen anpassen, um das Verhalten browserübergreifend einheitlicher zu gestalten oder besser an Ihr Seitendesign anzupassen. Entfernen Sie die Rückmeldung aber nicht vollständig – Menschen verlassen sich auf diese Hinweise, um zu verstehen, was gerade geschieht.

#### Tabellen

Tabellen dienen der Darstellung tabellarischer Daten.

Ein gutes, einfaches Beispiel für HTML und CSS einer Tabelle finden Sie in [table-css.html](https://github.com/mdn/learning-area/blob/main/accessibility/css/table-css.html) ([Live-Demo ansehen](https://mdn.github.io/learning-area/accessibility/css/table-css.html)).

CSS für Tabellen dient im Allgemeinen dazu, sie besser in Ihr Design einzufügen und ansprechender zu gestalten. Achten Sie darauf, dass sich Tabellenüberschriften abheben (üblicherweise durch Fettdruck), und verwenden Sie abwechselnde Zeilenfarben, damit sich die einzelnen Zeilen leichter unterscheiden lassen.

### Farbe und Farbkontrast

Achten Sie bei der Wahl eines Farbschemas für Ihre Website darauf, dass sich die Textfarbe (Vordergrundfarbe) deutlich von der Hintergrundfarbe abhebt. Ihr Design mag gut aussehen, aber das nützt wenig, wenn Menschen mit Sehbeeinträchtigungen wie Farbsehschwäche Ihre Inhalte nicht lesen können.

Ob der Kontrast ausreichend ist, lässt sich leicht überprüfen. Es gibt verschiedene Online-Tools, in die Sie Ihre Vorder- und Hintergrundfarben eingeben können. Der [Color Contrast Checker](https://webaim.org/resources/contrastchecker/) von WebAIM ist beispielsweise einfach zu bedienen und erklärt, welche Anforderungen Sie erfüllen müssen, um den WCAG-Kriterien für Farbkontrast zu entsprechen.

> [!NOTE]
> Ein hohes Kontrastverhältnis erleichtert auch Menschen mit einem Smartphone oder Tablet mit glänzendem Bildschirm das Lesen in heller Umgebung, etwa bei Sonnenlicht.

Verlassen Sie sich außerdem bei Hinweisen und Informationen nicht allein auf Farbe, da Menschen, die diese Farbe nicht wahrnehmen können, sonst nichts davon haben. Kennzeichnen Sie beispielsweise Pflichtfelder in Formularen nicht nur rot, sondern zusätzlich mit einem Sternchen.

### Inhalte ausblenden

Bei vielen visuellen Designs sollen nicht alle Inhalte gleichzeitig angezeigt werden. In unserem [Beispiel einer Infobox mit Tabs](https://mdn.github.io/learning-area/css/css-layout/practical-positioning-examples/tabbed-info-box.html) (siehe [Quellcode](https://github.com/mdn/learning-area/blob/main/css/css-layout/practical-positioning-examples/tabbed-info-box.html)) gibt es beispielsweise drei Bereiche mit Informationen, von denen jeweils nur einer angezeigt wird. Über anklickbare Tabs lässt sich zwischen ihnen wechseln. Die Tabs sind auch mit der Tastatur bedienbar: Drücken Sie <kbd>Tab</kbd>, um zu den Tabs zu gelangen, die linke und rechte Pfeiltaste, um zwischen ihnen zu wechseln, und <kbd>Enter</kbd>/<kbd>Return</kbd> oder <kbd>Leertaste</kbd>, um den Bereich des fokussierten Tabs anzuzeigen.

![Oberfläche mit drei Tabs, bei der Tab 1 ausgewählt ist und nur dessen Inhalt angezeigt wird. Die Inhalte der anderen Tabs sind ausgeblendet. Wenn ein Tab ausgewählt wird, ändert sich seine Textfarbe von Schwarz zu Weiß und seine Hintergrundfarbe von Orangerot zu Sattelbraun.](tabbed-info-box.png)

Die nicht ausgewählten Bereiche werden mit {{cssxref("display", "display: none")}} ausgeblendet. Dadurch sind sie für alle verborgen, auch für Benutzer von Screenreadern. Genau das ist hier erwünscht: Ein nicht angezeigter Bereich sollte weder vorgelesen noch über die Tastatur erreichbar sein. Die ARIA-Attribute der Tabs, etwa [`aria-selected`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-selected) und [`aria-controls`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-controls), teilen assistiven Technologien mit, welcher Tab ausgewählt ist und welchen Bereich er steuert. So können Benutzer von Screenreadern die Tabs genauso bedienen wie alle anderen. {{cssxref("visibility", "visibility: hidden")}} blendet Inhalte auf dieselbe Weise für alle aus.

Manchmal ist das Gegenteil gewünscht: Inhalte sollen visuell verborgen, für Screenreader aber weiterhin verfügbar sein – etwa ein zusätzlicher Text, der den Kontext für einen Button liefert, der nur ein Symbol zeigt. Verwenden Sie in diesem Fall weder `display: none` noch `visibility: hidden`, da beide den Inhalt auch vor Screenreadern verbergen.

> [!NOTE]
> [Invisible Content Just for Screen Reader Users](https://webaim.org/techniques/css/invisiblecontent/) enthält viele weitere nützliche Informationen zu diesem Thema.

### Akzeptieren Sie, dass Benutzer Styles überschreiben können

Benutzer können Ihre Styles durch eigene benutzerdefinierte Styles ersetzen. Zum Beispiel:

- Sarah Maddox erklärt in [How to use a custom style sheet (CSS) with Firefox](https://www.itsupportguides.com/knowledge-base/computer-accessibility/how-to-use-a-custom-style-sheet-css-with-firefox/), wie sich dies in Firefox manuell umsetzen lässt.
- Mit einer Erweiterung ist es wahrscheinlich einfacher. Die Erweiterung Stylus ist beispielsweise für [Firefox](https://addons.mozilla.org/en-US/firefox/addon/styl-us/) verfügbar; für [Chrome](https://chromewebstore.google.com/detail/stylish-custom-themes-for/fjnbnpbmkenffdnngjfgmeleoegfcffe) gibt es mit Stylish eine vergleichbare Erweiterung.

Dafür kann es verschiedene Gründe geben. Menschen mit Sehbeeinträchtigungen möchten möglicherweise den Text auf allen besuchten Websites vergrößern. Menschen mit ausgeprägter Farbsehschwäche möchten Websites vielleicht in kontrastreichen Farben darstellen, die sie gut erkennen können. Unabhängig vom Grund sollten Sie dies zulassen und Ihre Designs so flexibel gestalten, dass solche Änderungen funktionieren. Stellen Sie beispielsweise sicher, dass Ihr Hauptinhaltsbereich auch größeren Text aufnehmen kann – gegebenenfalls indem er scrollbar wird –, statt den Text einfach abzuschneiden oder das Layout völlig unbrauchbar zu machen.

## JavaScript

Auch JavaScript kann je nach Verwendung die Barrierefreiheit beeinträchtigen.

Modernes JavaScript ist eine leistungsfähige Sprache. Heute können wir damit vieles umsetzen, von einfachen Aktualisierungen von Inhalten und Benutzeroberflächen bis hin zu vollwertigen 2D- und 3D-Spielen. Es gibt keine Regel, nach der sämtliche Inhalte für alle Menschen zu 100 % barrierefrei sein müssen. Sie sollten aber tun, was Sie können, und Ihre Anwendungen so barrierefrei wie möglich gestalten.

Einfache Inhalte und Funktionen lassen sich vergleichsweise leicht barrierefrei gestalten – beispielsweise Text, Bilder, Tabellen, Formulare und Buttons, die Funktionen auslösen. Wie wir im Artikel [HTML: Eine gute Grundlage für Barrierefreiheit](/de/docs/Learn_web_development/Core/Accessibility/HTML) erläutert haben, sind dabei vor allem folgende Punkte wichtig:

- Gute Semantik: Verwenden Sie für jede Aufgabe das passende Element. Achten Sie beispielsweise darauf, Überschriften und Absätze sowie {{htmlelement("button")}}- und {{htmlelement("a")}}-Elemente zu verwenden.
- Stellen Sie sicher, dass Inhalte als Text verfügbar sind: direkt als Textinhalt, in Form aussagekräftiger Beschriftungen für Formularelemente oder als [Textalternativen](/de/docs/Learn_web_development/Core/Accessibility/HTML#text_alternatives), beispielsweise als Alternativtext für Bilder.

Wir haben uns auch ein Beispiel dafür angesehen, wie sich fehlende Funktionalität mit JavaScript ergänzen lässt – siehe [Tastaturbedienbarkeit nachträglich herstellen](/de/docs/Learn_web_development/Core/Accessibility/HTML#building_keyboard_accessibility_back_in). Das ist nicht ideal; eigentlich sollten Sie einfach das passende Element verwenden. Das Beispiel zeigt jedoch, dass dies möglich ist, wenn Sie aus irgendeinem Grund keinen Einfluss auf das verwendete Markup haben. Eine weitere Möglichkeit, die Barrierefreiheit nicht semantischer, JavaScript-basierter Widgets zu verbessern, ist WAI-ARIA. Damit können Sie zusätzliche semantische Informationen für Benutzer von Screenreadern bereitstellen. Der nächste Artikel behandelt dies ausführlicher.

Komplexe Funktionen wie 3D-Spiele lassen sich nicht so leicht barrierefrei gestalten. Ein komplexes 3D-Spiel, das mit [WebGL](/de/docs/Web/API/WebGL_API) erstellt wurde, wird in einem {{htmlelement("canvas")}}-Element gerendert. Dieses bietet derzeit keine Möglichkeit, Textalternativen oder andere Informationen bereitzustellen, die Menschen mit starker Sehbeeinträchtigung nutzen könnten. Man kann argumentieren, dass diese Menschen nicht zur Hauptzielgruppe eines solchen Spiels gehören und es unangemessen wäre, von Ihnen zu erwarten, es für blinde Menschen zu 100 % barrierefrei zu machen. Sie könnten jedoch eine [Tastatursteuerung](/de/docs/Games/Techniques/Control_mechanisms/Desktop_with_mouse_and_keyboard) implementieren, damit das Spiel auch ohne Maus nutzbar ist, und ein ausreichend kontrastreiches Farbschema wählen, damit Menschen mit Farbsehschwäche es verwenden können.

### Das Problem mit zu viel JavaScript

Probleme entstehen häufig, wenn zu viel von JavaScript abhängt. Manchmal werden auf einer Website alle Inhalte mit JavaScript erstellt: Das HTML wird mit JavaScript generiert, das CSS ebenfalls und so weiter. Das bringt verschiedene Probleme mit sich, unter anderem für die Barrierefreiheit, und ist daher nicht zu empfehlen.

Ebenso wie Sie das passende Element für die jeweilige Aufgabe verwenden sollten, sollten Sie auch die passende Technologie wählen. Überlegen Sie sorgfältig, ob Sie diese aufwendige JavaScript-basierte 3D-Infobox wirklich brauchen oder ob einfacher Text ausreicht. Überlegen Sie, ob ein komplexes, nicht standardisiertes Formular-Widget nötig ist oder ob ein Texteingabefeld genügt. Und vermeiden Sie es nach Möglichkeit, sämtliche HTML-Inhalte mit JavaScript zu generieren.

### JavaScript unaufdringlich einsetzen

Behalten Sie bei der Erstellung Ihrer Inhalte **unaufdringliches JavaScript** im Blick. Die Idee dahinter ist, JavaScript nach Möglichkeit zur Verbesserung von Funktionen zu verwenden, statt die Funktionen vollständig damit zu erstellen. Grundlegende Funktionen sollten idealerweise auch ohne JavaScript funktionieren, wenngleich dies nicht immer möglich ist. Ein wichtiger Teil dieses Ansatzes besteht darin, nach Möglichkeit die integrierten Funktionen des Browsers zu nutzen.

Gute Beispiele für unaufdringliches JavaScript sind:

- Clientseitige Formularvalidierung, die Benutzer schnell auf Probleme mit ihren Eingaben hinweist, ohne dass sie warten müssen, bis der Server die Daten geprüft hat. Ist sie nicht verfügbar, funktioniert das Formular weiterhin; die Validierung kann dann allerdings länger dauern.
- Benutzerdefinierte Steuerelemente für HTML-`<video>`-Elemente, die auch mit der Tastatur bedienbar sind, sowie ein direkter Link zum Video, über den es ohne JavaScript aufgerufen werden kann (die standardmäßigen Browser-Steuerelemente für `<video>` sind in den meisten Browsern nicht per Tastatur bedienbar).

Als Beispiel haben wir eine einfache, schnell umgesetzte clientseitige Formularvalidierung erstellt: [form-validation.html](https://github.com/mdn/learning-area/blob/main/accessibility/css/form-validation.html) ([Live-Demo ansehen](https://mdn.github.io/learning-area/accessibility/css/form-validation.html)). Dort sehen Sie ein einfaches Formular. Wenn Sie versuchen, es mit einem oder zwei leeren Feldern abzusenden, schlägt das Absenden fehl und eine Fehlermeldung erklärt Ihnen, was nicht stimmt.

Diese Art der Formularvalidierung ist unaufdringlich: Das Formular lässt sich auch ohne JavaScript verwenden. Jede vernünftige Formularimplementierung sollte zudem eine serverseitige Validierung enthalten, da böswillige Benutzer die clientseitige Validierung leicht umgehen können – beispielsweise indem sie JavaScript im Browser deaktivieren. Dennoch ist die clientseitige Validierung für Fehlermeldungen sehr nützlich: Benutzer erfahren sofort von ihren Fehlern, statt auf die Anfrage an den Server und das erneute Laden der Seite warten zu müssen. Das ist ein deutlicher Vorteil für die Bedienbarkeit.

> [!NOTE]
> In dieser einfachen Demo wurde keine serverseitige Validierung implementiert.

Wir haben auch darauf geachtet, diese Formularvalidierung möglichst barrierefrei zu gestalten. Mit {{htmlelement("label")}}-Elementen stellen wir sicher, dass die Beschriftungen eindeutig mit den jeweiligen Eingabefeldern verknüpft sind, damit Screenreader sie zusammen vorlesen können:

```html
<label for="name">Enter your name:</label>
<input type="text" name="name" id="name" />
```

Die Validierung erfolgt erst beim Absenden des Formulars. So wird die Benutzeroberfläche nicht zu häufig aktualisiert, was Benutzer von Screenreadern (und möglicherweise auch andere) verwirren könnte:

```js
form.onsubmit = validate;

function validate(e) {
  errorList.textContent = "";
  for (const testItem of formItems) {
    if (testItem.input.value === "") {
      errorField.style.left = "360px";
      createLink(testItem);
    }
  }

  if (errorList.hasChildNodes()) {
    e.preventDefault();
  }
}
```

> [!NOTE]
> In diesem Beispiel blenden wir das Feld mit der Fehlermeldung durch absolute Positionierung ein und aus, statt eine andere Methode wie visibility oder display zu verwenden. Dadurch bleibt der Inhalt für Screenreader lesbar.

Eine echte Formularvalidierung wäre wesentlich komplexer. Sie sollten prüfen, ob der eingegebene Name tatsächlich wie ein Name aussieht und ob das eingegebene Alter eine realistische Zahl ist (beispielsweise nicht negativ und mit weniger als vier Ziffern). Hier prüfen wir lediglich, ob in jedes Eingabefeld ein Wert eingetragen wurde (`if (testItem.input.value === '')`).

Nach der Validierung wird das Formular abgesendet, wenn alle Prüfungen erfolgreich waren. Sind Fehler vorhanden (`if (errorList.hasChildNodes())`), verhindern wir das Absenden mit [`preventDefault()`](/de/docs/Web/API/Event/preventDefault) und zeigen die erstellten Fehlermeldungen an (siehe unten). Dadurch werden Fehlermeldungen nur dann angezeigt, wenn tatsächlich Fehler vorliegen – das verbessert die Bedienbarkeit.

Für jedes Eingabefeld, das beim Absenden des Formulars leer ist, erstellen wir einen Listeneintrag mit einem Link und fügen ihn in `errorList` ein.

```js
function createLink(testItem) {
  const listItem = document.createElement("li");
  const anchor = document.createElement("a");

  const name = testItem.input.name;
  anchor.textContent = `${name} field is empty: fill in your ${name}.`;
  anchor.href = `#${name}`;
  listItem.appendChild(anchor);
  errorList.appendChild(listItem);
}
```

Jeder Link erfüllt zwei Zwecke: Er beschreibt den Fehler, und Sie können ihn anklicken oder aktivieren, um direkt zum betreffenden Eingabefeld zu gelangen und Ihre Eingabe zu korrigieren.

Außerdem steht `errorField` in der Quelltextreihenfolge ganz am Anfang (auch wenn es in der Benutzeroberfläche mit CSS anders positioniert ist). Benutzer können daher zum Anfang der Seite zurückkehren, genau erfahren, was beim Absenden ihres Formulars schiefgelaufen ist, und zu den betreffenden Eingabefeldern gelangen.

Abschließend haben wir in unserer Demo einige WAI-ARIA-Attribute verwendet. Sie helfen bei Problemen mit der Barrierefreiheit, die entstehen, wenn Inhaltsbereiche ohne erneutes Laden der Seite laufend aktualisiert werden: Screenreader erfassen solche Aktualisierungen standardmäßig nicht und weisen Benutzer nicht darauf hin.

```html
<div class="errors" role="alert" aria-relevant="all">
  <ul></ul>
</div>
```

Diese Attribute erläutern wir im nächsten Artikel, der [WAI-ARIA](/de/docs/Learn_web_development/Core/Accessibility/WAI-ARIA_basics) ausführlicher behandelt.

> [!NOTE]
> Einige von Ihnen denken vermutlich daran, dass HTML-Formulare integrierte Validierungsmechanismen besitzen, etwa die Attribute `required`, `min`/`minlength` und `max`/`maxlength` (weitere Informationen finden Sie in der Referenz zum {{htmlelement("input")}}-Element). Wir haben sie in der Demo nicht verwendet, da ihre Unterstützung in verschiedenen Browsern lückenhaft ist (beispielsweise werden sie erst ab IE10 unterstützt).

> [!NOTE]
> WebAIMs [Usable and Accessible Form Validation and Error Recovery](https://webaim.org/techniques/formvalidation/) enthält weitere nützliche Informationen zur barrierefreien Formularvalidierung.

### Weitere Aspekte der Barrierefreiheit bei JavaScript

Bei der Implementierung von JavaScript gibt es im Hinblick auf die Barrierefreiheit noch weitere Punkte zu beachten. Wir werden diesen Abschnitt ergänzen, sobald wir weitere finden.

#### Mausspezifische Events

Die meisten Benutzerinteraktionen werden in clientseitigem JavaScript mithilfe von Event-Handlern implementiert. Damit können Funktionen als Reaktion auf bestimmte Events ausgeführt werden. Einige Events können Probleme für die Barrierefreiheit verursachen. Die wichtigsten Beispiele sind mausspezifische Events wie [mouseover](/de/docs/Web/API/Element/mouseover_event), [mouseout](/de/docs/Web/API/Element/mouseout_event) und [dblclick](/de/docs/Web/API/Element/dblclick_event). Funktionen, die auf diese Events reagieren, sind über andere Bedienmethoden wie die Tastatur nicht zugänglich.

Um solche Probleme zu vermeiden, sollten Sie diese Events durch vergleichbare Events ergänzen, die sich auf andere Weise auslösen lassen – sogenannte geräteunabhängige Event-Handler. [focus](/de/docs/Web/API/Element/focus_event) und [blur](/de/docs/Web/API/Element/blur_event) ermöglichen beispielsweise den Zugriff per Tastatur.

Sehen wir uns ein Beispiel an, das zeigt, wann dies nützlich ist. Vielleicht möchten wir ein Vorschaubild anbieten, dessen größere Version angezeigt wird, wenn die Maus darüber bewegt wird oder das Bild den Fokus erhält – wie in einem Produktkatalog eines Onlineshops.

Ein sehr einfaches Beispiel finden Sie unter [mouse-and-keyboard-events.html](https://mdn.github.io/learning-area/accessibility/css/mouse-and-keyboard-events.html) (siehe auch den [Quellcode](https://github.com/mdn/learning-area/blob/main/accessibility/css/mouse-and-keyboard-events.html)). Der Code enthält zwei Funktionen, die das vergrößerte Bild ein- und ausblenden. Die folgenden Zeilen legen diese Funktionen als Event-Handler fest:

```js
imgThumb.onmouseover = showImg;
imgThumb.onmouseout = hideImg;

imgThumb.onfocus = showImg;
imgThumb.onblur = hideImg;
```

Die ersten beiden Zeilen führen die Funktionen aus, wenn der Mauszeiger über das Vorschaubild bewegt beziehungsweise wieder davon entfernt wird. So lässt sich die vergrößerte Ansicht jedoch nicht per Tastatur aufrufen. Deshalb haben wir die letzten beiden Zeilen ergänzt: Sie führen die Funktionen aus, wenn das Bild den Fokus erhält beziehungsweise verliert. Das Bild kann durch Navigation mit der Tabulatortaste fokussiert werden, weil wir ihm `tabindex="0"` hinzugefügt haben.

Das [click](/de/docs/Web/API/Element/click_event)-Event ist interessant: Es klingt nach einer reinen Mausaktion, aber die meisten Browser lösen [onclick](/de/docs/Web/API/Element/click_event)-Event-Handler auch aus, wenn bei einem fokussierten Link oder Formularelement Enter/Return gedrückt wird oder wenn ein solches Element auf einem Touchscreen angetippt wird. Standardmäßig funktioniert dies jedoch nicht, wenn Sie einem normalerweise nicht fokussierbaren Element mit tabindex die Fokussierung ermöglichen. In diesem Fall müssen Sie ausdrücklich erkennen, wann die betreffende Taste gedrückt wird (siehe [Tastaturbedienbarkeit nachträglich herstellen](/de/docs/Learn_web_development/Core/Accessibility/HTML#building_keyboard_accessibility_back_in)).

## Zusammenfassung

Wir hoffen, dass Ihnen dieser Artikel einen guten Überblick über die Probleme der Barrierefreiheit vermittelt hat, die beim Einsatz von CSS und JavaScript auf Webseiten auftreten können.

Im nächsten Artikel stellen wir Ihnen einige Tests vor, mit denen Sie prüfen können, wie gut Sie diese Informationen verstanden und behalten haben.

{{PreviousMenuNext("Learn_web_development/Core/Accessibility/Test_your_skills/HTML","Learn_web_development/Core/Accessibility/Test_your_skills/CSS_and_JavaScript", "Learn_web_development/Core/Accessibility")}}
