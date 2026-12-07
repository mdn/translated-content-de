---
title: Webfonts
slug: Learn_web_development/Core/Text_styling/Web_fonts
l10n:
  sourceCommit: b485ca57cda5f1f9cf52c28fafc9ee5c075c27d2
---

{{PreviousMenuNext("Learn_web_development/Core/Text_styling/Styling_links", "Learn_web_development/Core/Text_styling/Typesetting_a_homepage", "Learn_web_development/Core/Text_styling")}}

Im ersten Artikel dieses Moduls haben wir die grundlegenden CSS-Funktionen zur Gestaltung von Schriftarten und Text kennengelernt. In diesem Artikel befassen wir uns ausführlicher mit Webfonts. Sie erfahren, wie Sie eigene Schriftarten auf Ihrer Webseite verwenden, um Text vielfältiger und individueller zu gestalten.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        <a href="/de/docs/Learn_web_development/Core/Structuring_content"
          >Inhalte mit HTML strukturieren</a
        >,
        <a href="/de/docs/Learn_web_development/Core/Styling_basics">Grundlagen der CSS-Gestaltung</a>,
        <a href="/de/docs/Learn_web_development/Core/Text_styling/Fundamentals">Grundlagen der Text- und Schriftgestaltung</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
       <ul>
         <li>Verstehen, dass Entwickler mit Webfonts über die Auswahl websicherer Schriftarten hinaus eigene Schriftarten in ihren Webanwendungen verwenden können.</li>
         <li>Die grundlegende Einrichtung mit der At-Regel <code>@font-face</code> und häufig verwendeten Deskriptoren kennenlernen.</li>
         <li>Einen Webfont mit der Eigenschaft <code>font-family</code> verwenden.</li>
         <li>Onlinedienste nutzen, um Webfonts zu finden und den dafür benötigten Code zu erzeugen.</li>
       </ul>
      </td>
    </tr>
  </tbody>
</table>

## Schriftfamilien im Überblick

Wie im Artikel [Grundlagen der Text- und Schriftgestaltung](/de/docs/Learn_web_development/Core/Text_styling/Fundamentals) beschrieben, können Sie die für Ihr HTML verwendeten Schriftarten mit der Eigenschaft {{cssxref("font-family")}} festlegen. Sie nimmt einen oder mehrere Namen von Schriftfamilien entgegen. Beim Anzeigen einer Webseite geht der Browser die Liste der `font-family`-Werte durch, bis er eine Schriftart findet, die auf seinem System verfügbar ist:

```css
p {
  font-family: "Helvetica", "Trebuchet MS", "Verdana", sans-serif;
}
```

Dieses System funktioniert gut, aber traditionell war die Auswahl an Schriftarten für Webentwickler begrenzt. Nur bei einer Handvoll Schriftarten können Sie davon ausgehen, dass sie auf allen gängigen Systemen verfügbar sind: den sogenannten [websicheren Schriftarten](/de/docs/Learn_web_development/Core/Text_styling/Fundamentals#web_safe_fonts). Mit einem Font-Stack können Sie bevorzugte Schriftarten angeben, gefolgt von websicheren Alternativen und schließlich der Standardschriftart des Systems. Das erhöht allerdings Ihren Aufwand, da Sie testen müssen, ob Ihre Gestaltung mit jeder Schriftart funktioniert.

## Webfonts

Es gibt eine gut funktionierende Alternative: Mit CSS können Sie Schriftdateien angeben, die im Web verfügbar sind und beim Aufrufen Ihrer Website heruntergeladen werden. Dadurch kann jeder Browser, der diese CSS-Funktion unterstützt, die von Ihnen ausgewählten Schriftarten anzeigen. Die erforderliche Syntax sieht ungefähr so aus:

Zunächst steht am Anfang des CSS ein {{cssxref("@font-face")}}-Regelblock, der die herunterzuladende(n) Schriftdatei(en) angibt:

```css
@font-face {
  font-family: "myFont";
  src: url("myFont.woff2");
}
```

Darunter verwenden Sie wie gewohnt den innerhalb von {{cssxref("@font-face")}} festgelegten Namen der Schriftfamilie, um Ihre eigene Schriftart auf beliebige Elemente anzuwenden:

```css
html {
  font-family: "myFont", "Bitstream Vera Serif", serif;
}
```

Die Syntax kann etwas komplexer werden. Darauf gehen wir weiter unten genauer ein.

Beachten Sie bei Webfonts einige wichtige Punkte:

1. Schriftarten dürfen in der Regel nicht uneingeschränkt kostenlos verwendet werden. Möglicherweise müssen Sie dafür bezahlen und/oder andere Lizenzbedingungen einhalten, etwa den Urheber der Schriftart in Ihrem Code oder auf Ihrer Website nennen. Verwenden Sie keine Schriftarten ohne die erforderliche Erlaubnis oder Namensnennung.
2. Alle modernen Browser unterstützen WOFF2 (Web Open Font Format Version 2). Dieses Format verwenden wir daher in diesem Artikel.
3. WOFF2 unterstützt die vollständigen TrueType- und OpenType-Spezifikationen, einschließlich variabler Schriftarten, mehrfarbiger Schriftarten und Schriftartensammlungen.
4. Stellen Sie möglichst wenige Webfont-Dateien bereit. Wenn Sie nur die benötigten Formate verwenden, muss Ihre Website weniger Dateien ausliefern und die Schriftdatei-Downloads bleiben kleiner.
5. Wenn Sie in einem realen Projekt ältere Browser unterstützen müssen, kann es nötig sein, zusätzlich WOFF bereitzustellen. In der [Tabelle zur Browser-Kompatibilität](/de/docs/Web/CSS/Reference/At-rules/@font-face#browser_compatibility) von {{cssxref("@font-face")}} können Sie nachsehen, wie weit die Unterstützung für WOFF und WOFF2 zurückreicht.

Mit dem [Firefox Font Editor](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/edit_fonts/index.html) können Sie die auf Ihrer Seite verwendeten Schriftarten untersuchen und anpassen – unabhängig davon, ob es sich um Webfonts handelt.

## Eigene Webfonts hinzufügen

Erstellen wir nun Schritt für Schritt ein einfaches Webfont-Beispiel. Verwenden Sie die Dateien [web-font-start.html](https://github.com/mdn/learning-area/blob/main/css/web-fonts/web-font-start.html) und [web-font-start.css](https://github.com/mdn/learning-area/blob/main/css/web-fonts/web-font-start.css) als Ausgangspunkt für Ihren Code (siehe das [Live-Beispiel](https://mdn.github.io/learning-area/css/web-fonts/web-font-start.html)). Legen Sie jetzt Kopien dieser Dateien in einem neuen Verzeichnis auf Ihrem Computer an. In der Datei `web-font-start.css` finden Sie bereits etwas CSS für das grundlegende Layout und die Textgestaltung des Beispiels.

### Schriftarten finden

Für dieses Beispiel verwenden wir zwei Webfonts: einen für die Überschriften und einen für den Fließtext. Zunächst benötigen wir die entsprechenden Schriftdateien. Schriftarten werden von Schriftgießereien erstellt und in verschiedenen Dateiformaten gespeichert. Im Allgemeinen gibt es drei Arten von Websites, über die Sie Schriftarten beziehen können:

- Anbieter kostenloser Schriftarten: Solche Websites stellen Schriftarten kostenlos zum Download bereit. Dennoch können Lizenzbedingungen gelten, etwa die Pflicht, den Urheber zu nennen. Beispiele sind [DaFont](https://www.dafont.com/) und [Everything Fonts](https://everythingfonts.com/).
- Anbieter kostenpflichtiger Schriftarten: Solche Websites bieten Schriftarten gegen Bezahlung an, beispielsweise [myfonts.com](https://www.myfonts.com/). Sie können Schriftarten auch direkt bei Schriftgießereien kaufen, etwa bei [Linotype](https://www.linotype.com/), [Monotype](https://www.monotype.com/) oder [Exljbris](https://www.exljbris.com/).
- Online-Schriftartendienste: Diese Websites speichern und liefern die Schriftarten für Sie aus, was den gesamten Vorgang vereinfacht. Weitere Informationen finden Sie im Abschnitt [Einen Online-Schriftartendienst verwenden](#einen_online-schriftartendienst_verwenden).

Suchen wir nun einige Schriftarten aus. Öffnen Sie [DaFont](https://www.dafont.com/) und wählen Sie zwei Schriftarten: eine interessante Schrift für die Überschriften, zum Beispiel eine Display-Schrift oder eine Slab-Serif-Schrift, und eine etwas zurückhaltendere, besser lesbare Schrift für die Absätze. Wenn Sie eine passende Schriftart gefunden haben, klicken Sie auf die Download-Schaltfläche und speichern Sie die Datei im selben Verzeichnis wie die zuvor gespeicherten HTML- und CSS-Dateien. Dabei spielt es keine Rolle, ob es sich um TrueType Fonts (TTF) oder OpenType Fonts (OTF) handelt.

Entpacken Sie die beiden Schriftpakete. Webfonts werden üblicherweise als ZIP-Dateien bereitgestellt, die Schriftdateien und Lizenzinformationen enthalten. Möglicherweise finden Sie in einem Paket mehrere Schriftdateien: Manche Schriftarten werden als Familie mit verschiedenen Varianten angeboten, etwa dünn, mittel, fett, kursiv oder dünn kursiv. Für dieses Beispiel benötigen Sie pro ausgewählter Schriftart nur eine Datei.

### Den erforderlichen Code erzeugen

Als Nächstes erzeugen Sie den erforderlichen Code und die Schriftformate. Gehen Sie dazu wie folgt vor:

1. Stellen Sie sicher, dass Sie alle Lizenzbedingungen erfüllen, wenn Sie die Schriftarten in einem kommerziellen Projekt und/oder einem Webprojekt verwenden möchten.
2. Öffnen Sie den [Webfont-Generator](https://transfonter.org/) von Transfonter.
3. Laden Sie Ihre beiden Schriftdateien mit der Schaltfläche _Upload your fonts_ hoch.
4. Stellen Sie sicher, dass nur das Kontrollkästchen **WOFF2** aktiviert ist. Deaktivieren Sie **WOFF**.
5. Klicken Sie auf _Convert_.
6. Klicken Sie auf _Download_.

Entpacken Sie die heruntergeladene ZIP-Datei und verschieben Sie das entpackte Verzeichnis in dasselbe Verzeichnis wie Ihre HTML- und CSS-Dateien.

### Den Code in Ihrem Beispiel verwenden

Im entpackten Verzeichnis finden Sie einige nützliche Dateien:

- Eine `.woff2`-Version jeder Schriftart.
- Für jede Schriftart eine Demo-HTML-Datei. Öffnen Sie diese in Ihrem Browser, um zu sehen, wie die Schriftart in verschiedenen Verwendungssituationen aussieht.
- Eine Datei namens `stylesheet.css` mit dem erzeugten `@font-face`-Code, den Sie benötigen.

So verwenden Sie die Schriftarten in Ihrem Beispiel:

1. Benennen Sie das entpackte Verzeichnis in etwas Kurzes und Einfaches um, beispielsweise `fonts`.
2. Öffnen Sie die Datei `stylesheet.css` und kopieren Sie die beiden `@font-face`-Regelblöcke in Ihre Datei `web-font-start.css`. Fügen Sie sie ganz oben vor Ihrem übrigen CSS ein, da die Schriftarten importiert werden müssen, bevor Sie sie auf Ihrer Website verwenden können.
3. Jede `url()`-Funktion verweist auf eine Schriftdatei, die in Ihr CSS importiert werden soll. Prüfen Sie, ob die Dateipfade stimmen, und stellen Sie jedem Pfad `fonts/` voran. Passen Sie die Pfade bei Bedarf an.
4. Jetzt können Sie die Schriftarten wie websichere oder standardmäßig auf dem System verfügbare Schriftarten in Ihren Font-Stacks verwenden. Zum Beispiel:

   ```css
   @font-face {
     font-family: "zantrokeregular";
     src: url("fonts/zantroke-webfont.woff2") format("woff2");
     font-weight: normal;
     font-style: normal;
     font-display: swap;
   }
   ```

   ```css
   font-family: "zantrokeregular", serif;
   ```

   Die generische Schriftfamilie `serif` dient als Systemschrift-Alternative, falls der Webfont nicht geladen werden kann. Wenn Sie die Anzahl der Webfont-Dateien und -Formate gering halten, verbessert das außerdem die Leistung, da der Browser weniger Ressourcen abrufen muss.

Am Ende sollten Sie eine Beispielseite mit ansprechenden Schriftarten haben. Da verschiedene Schriftarten in unterschiedlichen Größen gestaltet sind, müssen Sie möglicherweise Schriftgröße, Abstände und Ähnliches anpassen, um das Erscheinungsbild zu verbessern.

![Das fertige Design einer Webfont-Übung. Die Seite enthält zwei Überschriften und drei Absätze mit verschiedenen Schriftarten und Textgrößen.](web-font-example.png)

> [!NOTE]
> Falls etwas nicht funktioniert, können Sie Ihre Version mit unseren fertigen Dateien vergleichen: [web-font-finished.html](https://github.com/mdn/learning-area/blob/main/css/web-fonts/web-font-finished.html) und [web-font-finished.css](https://github.com/mdn/learning-area/blob/main/css/web-fonts/web-font-finished.css). Sie können auch den [Code von GitHub herunterladen](https://github.com/mdn/learning-area/tree/main/css/web-fonts) oder das [fertige Beispiel live ansehen](https://mdn.github.io/learning-area/css/web-fonts/web-font-finished.html).

## Einen Online-Schriftartendienst verwenden

Online-Schriftartendienste speichern und liefern Schriftarten in der Regel für Sie aus. Daher müssen Sie sich nicht selbst um den `@font-face`-Code kümmern. Stattdessen reicht es meist, ein oder zwei einfache Codezeilen in Ihre Website einzufügen. Beispiele sind [Adobe Fonts](https://fonts.adobe.com/) und [Cloud.typography](https://www.typography.com/webfonts). Die meisten dieser Dienste erfordern ein Abonnement. Eine wichtige Ausnahme ist [Google Fonts](https://fonts.google.com/), ein nützlicher kostenloser Dienst, insbesondere für schnelle Tests und Beispiele.

Die meisten dieser Dienste sind einfach zu verwenden. Sehen wir uns Google Fonts kurz an, damit Sie das Prinzip kennenlernen. Verwenden Sie erneut Kopien von `web-font-start.html` und `web-font-start.css` als Ausgangspunkt.

1. Öffnen Sie [Google Fonts](https://fonts.google.com/).
2. Suchen Sie mithilfe der Filter und der Suchleiste nach einigen Schriftarten, die Ihnen gefallen.
3. Klicken Sie auf eine Schriftart, um ihre Detailseite zu öffnen.
4. Wenn Ihnen eine Schriftart gefällt, klicken Sie auf ihrer Detailseite auf **Get font**, um sie der Seite mit den ausgewählten Schriftarten hinzuzufügen. Wenn Sie eine weitere Schriftart hinzufügen möchten, verwenden Sie die Zurück-Schaltfläche Ihres Browsers und suchen Sie erneut.
5. Wenn Sie alle Schriftarten ausgewählt haben, klicken Sie auf der Seite mit den ausgewählten Schriftarten auf **Get embed code** und kopieren Sie die bereitgestellten `<link>`-Elemente.
6. Fügen Sie die `<link>`-Elemente im `<head>` Ihres HTML-Dokuments oberhalb der vorhandenen Stylesheet-Verweise ein.
7. Kopieren Sie die bereitgestellten `font-family`-CSS-Regeln und verwenden Sie sie in Ihrem CSS, um die Schriftarten ähnlich wie im vorherigen Beispiel anzuwenden.

> [!NOTE]
> Wenn Sie Ihre Arbeit mit unserer vergleichen möchten, finden Sie eine fertige Version unter [google-font.html](https://github.com/mdn/learning-area/blob/main/css/web-fonts/google-font.html) und [google-font.css](https://github.com/mdn/learning-area/blob/main/css/web-fonts/google-font.css). Sie können das [Beispiel auch live ansehen](https://mdn.github.io/learning-area/css/web-fonts/google-font.html).

## @font-face im Detail

Sehen wir uns die `@font-face`-Syntax genauer an, die Transfonter für Sie erzeugt hat. Die Regelblöcke sehen ungefähr so aus:

```css
@font-face {
  font-family: "zantrokeregular";
  src: url("zantroke-webfont.woff2") format("woff2");
  font-weight: normal;
  font-style: normal;
  font-display: swap;
}
```

Die einzelnen Bestandteile haben folgende Funktionen:

- `font-family`: Diese Zeile legt den Namen fest, unter dem Sie auf die Schriftart verweisen möchten. Sie können einen beliebigen Namen wählen, solange Sie ihn in Ihrem gesamten CSS einheitlich verwenden.
- `src`: Diese Zeile gibt den Pfad zur Schriftdatei an, die in Ihr CSS importiert werden soll (der `url`-Teil), sowie das Schriftformat (der `format`-Teil). Die Angabe des Formats ist optional, aber nützlich: Browser können dadurch schneller feststellen, ob sie die Schriftart verwenden können. Wenn Sie ältere Browser unterstützen müssen, können Sie zusätzliche Schriftquellen durch Kommas getrennt aufführen. Geben Sie dabei das bevorzugte Format, üblicherweise WOFF2, zuerst an.
- {{cssxref("@font-face/font-weight", "font-weight")}}/{{cssxref("@font-face/font-style", "font-style")}}: Diese Zeilen geben die Strichstärke der Schriftart an und legen fest, ob sie kursiv ist. Wenn Sie mehrere Strichstärken derselben Schriftart importieren, können Sie für jede Variante die entsprechende Strichstärke und den Stil angeben. Anschließend wählen Sie mit unterschiedlichen Werten für `font-weight` und `font-style` zwischen den Varianten, statt jedem Mitglied der Schriftfamilie einen eigenen Namen geben zu müssen. Der Artikel [@font-face tip: define font-weight and font-style to keep your CSS simple](https://www.456bereastreet.com/archive/201012/font-face_tip_define_font-weight_and_font-style_to_keep_your_css_simple/) von Roger Johansson erklärt dies ausführlicher.
- {{cssxref("@font-face/font-display", "font-display")}}: Diese Zeile legt fest, wie die Schriftart während des Ladevorgangs angezeigt wird.

> [!NOTE]
> Sie können für Ihre Webfonts auch bestimmte Werte für {{cssxref("@font-face/font-variation-settings", "font-variation-settings")}} und {{cssxref("@font-face/font-stretch", "font-stretch")}} angeben. In neueren Browsern können Sie zudem mit {{cssxref("@font-face/unicode-range", "unicode-range")}} einen bestimmten Zeichenbereich festlegen, den Sie aus dem Webfont verwenden möchten. Unterstützt der Browser diese Funktion, wird die Schriftart nur heruntergeladen, wenn die Seite Zeichen aus diesem Bereich enthält. So lassen sich unnötige Downloads vermeiden. Der Artikel [Creating Custom Font Stacks with Unicode-Range](https://24ways.org/2011/creating-custom-font-stacks-with-unicode-range/) von Drew McLellan enthält einige nützliche Anregungen dazu.

## Zusammenfassung

Nachdem Sie unsere Artikel über die Grundlagen der Textgestaltung durchgearbeitet haben, können Sie Ihr Verständnis mit der Aufgabe zu diesem Modul überprüfen: [Die Startseite einer Gemeindeschule gestalten](/de/docs/Learn_web_development/Core/Text_styling/Typesetting_a_homepage).

Wenn Sie die Aufgabe abgeschlossen haben, können Sie sich als Nächstes mit [CSS-Layout](/de/docs/Learn_web_development/Core/CSS_layout) beschäftigen.

## Siehe auch

- [Leitfaden zu variablen Schriftarten](/de/docs/Web/CSS/Guides/Fonts/Variable_fonts)
- [Wissenswertes über Schriftarten](https://fonts.google.com/knowledge), Google Fonts
- [Tool zur Überprüfung von Font-Stacks und Ersatzschriftarten](https://susnet.co.uk/resources/font-stacks/), Susnet

{{PreviousMenuNext("Learn_web_development/Core/Text_styling/Styling_links", "Learn_web_development/Core/Text_styling/Typesetting_a_homepage", "Learn_web_development/Core/Text_styling")}}
