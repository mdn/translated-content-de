---
title: Kaskadenebenen
slug: Learn_web_development/Core/Styling_basics/Cascade_layers
l10n:
  sourceCommit: cc56ba76ab5d87e7e0ffb7c900a8527cbb223ab0
---

In dieser Lektion lernen Sie [Kaskadenebenen](/de/docs/Web/CSS/Reference/At-rules/@layer) kennen. Diese fortgeschrittene Funktion baut auf den grundlegenden Konzepten der [CSS-Kaskade](/de/docs/Web/CSS/Guides/Cascade/Introduction) und der [CSS-Spezifität](/de/docs/Web/CSS/Guides/Cascade/Specificity) auf.

Wenn Sie neu bei CSS sind, erscheint Ihnen diese Lektion möglicherweise zunächst weniger relevant und etwas theoretischer als andere Teile des Kurses. Dennoch ist es hilfreich, die Grundlagen von Kaskadenebenen zu kennen, falls Sie ihnen in Ihren Projekten begegnen. Je mehr Sie mit CSS arbeiten, desto eher ersparen Ihnen das Verständnis von Kaskadenebenen und der gezielte Einsatz ihrer Möglichkeiten Schwierigkeiten bei der Verwaltung einer Codebasis, die CSS von verschiedenen Beteiligten, Plugins und Entwicklungsteams enthält.

Kaskadenebenen sind besonders relevant, wenn Sie mit CSS aus mehreren Quellen arbeiten und dabei widersprüchliche CSS-Selektoren und konkurrierende Spezifitäten auftreten oder wenn Sie erwägen, {{cssxref("important", "!important")}} zu verwenden.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>Grundkenntnisse der Funktionsweise von CSS, einschließlich Kaskade und Spezifität (lesen Sie
        <a href="/de/docs/Learn_web_development/Core/Styling_basics">Grundlagen der CSS-Stilgestaltung</a> und <a href="/de/docs/Learn_web_development/Core/Styling_basics/Handling_conflicts">Umgang mit Konflikten</a>).
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziel:</th>
      <td>
        Verstehen, wie Kaskadenebenen funktionieren.
      </td>
    </tr>
  </tbody>
</table>

Für jede CSS-Eigenschaft, die auf ein Element angewendet wird, kann es nur einen Wert geben. Sie können alle auf ein Element angewendeten Eigenschaftswerte sehen, indem Sie das Element in den Entwicklertools Ihres Browsers untersuchen. Der Bereich „Styles“ zeigt alle Eigenschaftswerte für das untersuchte Element sowie den passenden Selektor und die CSS-Quelldatei an. Die Werte des Selektors aus dem Ursprung mit Vorrang werden auf das passende Element angewendet.

Neben den angewendeten Stilen zeigt der Bereich „Styles“ auch durchgestrichene Werte an, die zwar zum ausgewählten Element passen, aufgrund der Kaskade, der Spezifität oder der Reihenfolge im Quellcode aber nicht angewendet wurden. Durchgestrichene Stile können aus demselben Ursprung mit Vorrang stammen, aber eine geringere Spezifität haben. Sie können auch denselben Ursprung und dieselbe Spezifität aufweisen, jedoch früher in der Codebasis stehen. Für einen angewendeten Eigenschaftswert kann es mehrere durchgestrichene Deklarationen aus vielen verschiedenen Quellen geben. Wenn ein durchgestrichener Stil einen Selektor mit höherer Spezifität hat, fehlt ihm der nötige Vorrang aufgrund seines Ursprungs oder seiner Wichtigkeit.

Mit zunehmender Komplexität einer Website steigt häufig auch die Anzahl der Stylesheets. Dadurch wird ihre Reihenfolge im Quellcode zugleich wichtiger und schwerer zu verwalten. Kaskadenebenen vereinfachen die Pflege von Stylesheets in solchen Codebasen. Sie sind ausdrücklich definierte Container für Spezifität, die eine einfachere und bessere Kontrolle darüber bieten, welche CSS-Deklarationen letztlich angewendet werden. So können Webentwickler Bereiche des CSS priorisieren, ohne gegen die Spezifität ankämpfen zu müssen.

Um Kaskadenebenen zu verstehen, müssen Sie die CSS-Kaskade gut kennen. Die folgenden Abschnitte wiederholen kurz die wichtigsten Konzepte der Kaskade.

## Wiederholung: das Konzept der Kaskade

Das „C“ in CSS steht für „Cascading“. Damit ist das Verfahren gemeint, nach dem Stile innerhalb der Kaskade zusammenwirken. Der User Agent durchläuft mehrere klar definierte Schritte, um den Wert jeder Eigenschaft für jedes Element zu bestimmen. Wir führen diese Schritte hier zunächst kurz auf und gehen anschließend näher auf Schritt 4, **Kaskadenebenen**, ein – das eigentliche Thema dieser Lektion:

1. **Relevanz:** Alle Deklarationsblöcke finden, deren Selektor auf das jeweilige Element passt.
2. **Wichtigkeit:** Regeln danach sortieren, ob sie normal oder wichtig sind. Wichtige Stile sind solche, bei denen {{cssxref("important", "!important")}} gesetzt ist.
3. **Ursprung:** Regeln innerhalb jeder der beiden Wichtigkeitsgruppen nach ihrem Ursprung als Autor-, Benutzer- oder User-Agent-Stil sortieren.
4. **Kaskadenebenen:** Innerhalb jeder der sechs Gruppen aus Ursprung und Wichtigkeit nach Kaskadenebene sortieren. Bei normalen Deklarationen reicht die Ebenenreihenfolge von der zuerst erstellten bis zur zuletzt erstellten Ebene; danach folgen normale Stile ohne Ebene. Für wichtige Stile ist diese Reihenfolge umgekehrt: Wichtige Stile ohne Ebene haben den geringsten Vorrang.
5. **Spezifität:** Konkurrierende Stile in der Ursprungsebene mit Vorrang nach ihrer [Spezifität](/de/docs/Web/CSS/Guides/Cascade/Specificity) sortieren.
6. **Nähe zum Geltungsbereich**: Wenn zwei Selektoren in der Ursprungsebene mit Vorrang dieselbe Spezifität haben, gewinnt der Eigenschaftswert aus den Regeln mit Geltungsbereich, bei denen die Wurzel des Geltungsbereichs über die wenigsten Schritte in der DOM-Hierarchie erreicht wird. Weitere Einzelheiten und ein Beispiel finden Sie unter [Wie Konflikte bei `@scope` aufgelöst werden](/de/docs/Web/CSS/Reference/At-rules/@scope#how_scope_conflicts_are_resolved).
7. **Reihenfolge des Auftretens:** Wenn zwei Selektoren in der Ursprungsebene mit Vorrang dieselbe Spezifität und dieselbe Nähe zum Geltungsbereich haben, gewinnt der Eigenschaftswert des zuletzt deklarierten Selektors mit der höchsten Spezifität.

Bei jedem Schritt gehen nur die Deklarationen weiter, die noch „im Rennen“ sind, und „konkurrieren“ im nächsten Schritt. Ist nur noch eine Deklaration im Rennen, „gewinnt“ sie; die folgenden Schritte spielen dann keine Rolle mehr.

### Ursprung und Kaskade

Es gibt drei [Arten von Kaskadenursprüngen](/de/docs/Web/CSS/Guides/Cascade/Introduction#origin_types): User-Agent-Stylesheets, Benutzer-Stylesheets und Autor-Stylesheets. Der Browser ordnet jede Deklaration anhand ihres Ursprungs und ihrer Wichtigkeit einer von sechs Ursprungsgruppen zu. Insgesamt gibt es acht Vorrangstufen: die sechs Ursprungsgruppen sowie Eigenschaften, die gerade animiert werden, und Eigenschaften, für die gerade eine Transition läuft. Die Reihenfolge reicht von normalen User-Agent-Stilen mit dem geringsten Vorrang über Stile in laufenden Animationen und wichtige User-Agent-Stile bis zu Stilen in laufenden Transitions mit dem höchsten Vorrang:

1. normale User-Agent-Stile
2. normale Benutzerstile
3. normale Autorstile
4. Stile in laufenden Animationen
5. wichtige Autorstile
6. wichtige Benutzerstile
7. wichtige User-Agent-Stile
8. Stile in laufenden Transitions

Der „User Agent“ ist der Browser. Der „Benutzer“ ist die Person, die die Website besucht. Der „Autor“ sind Sie als Entwickler. Stile, die mithilfe des Elements {{HTMLElement('style')}} direkt für ein Element deklariert werden, sind Autorstile. Lässt man animierte Stile und Stile in Transitions außer Betracht, haben normale User-Agent-Stile den geringsten und wichtige User-Agent-Stile den höchsten Vorrang.

### Ursprung und Spezifität

Für jede Eigenschaft „gewinnt“ die Deklaration aus dem Ursprung, der aufgrund seiner Gewichtung als normal oder wichtig Vorrang hat. Lassen wir Ebenen vorerst außer Acht, wird der Wert aus dem Ursprung mit dem höchsten Vorrang angewendet. Enthält der siegreiche Ursprung mehr als eine Eigenschaftsdeklaration für ein Element, wird die [Spezifität](/de/docs/Web/CSS/Guides/Cascade/Specificity) der Selektoren für diese konkurrierenden Eigenschaftswerte verglichen. Die Spezifität von Selektoren aus unterschiedlichen Ursprüngen wird niemals miteinander verglichen.

Im folgenden Beispiel gibt es zwei Links. Auf den ersten werden keine Autorstile angewendet, sondern nur User-Agent-Stile (und gegebenenfalls Ihre persönlichen Benutzerstile). Für den zweiten werden {{cssxref("text-decoration")}} und {{cssxref("color")}} durch Autorstile festgelegt, obwohl der Selektor im Autor-Stylesheet eine Spezifität von [`0-0-0`](/de/docs/Web/CSS/Guides/Cascade/Specificity#selector_weight_categories) hat. Die Autorstile „gewinnen“, weil bei widersprüchlichen Stilen aus verschiedenen Ursprüngen die Regeln aus dem Ursprung mit Vorrang angewendet werden – unabhängig von der Spezifität im Ursprung ohne Vorrang.

```html live-sample___basic-cascade
<p><a href="https://example.org">User agent styles</a></p>
<p><a class="author" href="https://example.org">Author styles</a></p>
```

```css live-sample___basic-cascade
:where(a.author) {
  text-decoration: overline;
  color: red;
}
```

{{EmbedLiveSample("basic-cascade")}}

Zum Zeitpunkt der Erstellung dieses Artikels lautet der „konkurrierende“ Selektor im User-Agent-Stylesheet `a:any-link` und hat ein Spezifitätsgewicht von `0-1-1`. Das ist zwar höher als das des Selektors `0-0-0` im Autor-Stylesheet, spielt aber keine Rolle – auch dann nicht, wenn der Selektor in Ihrem aktuellen User Agent anders lautet. Die Spezifitätsgewichte aus Autor- und User-Agent-Ursprung werden niemals verglichen. Erfahren Sie mehr darüber, [wie das Spezifitätsgewicht berechnet wird](/de/docs/Web/CSS/Guides/Cascade/Specificity#how_is_specificity_calculated).

Der Vorrang des Ursprungs setzt sich immer gegen die Spezifität des Selektors durch. Wenn eine Eigenschaft eines Elements in mehreren Ursprüngen durch normale Stildeklarationen gestaltet wird, überschreibt das Autor-Stylesheet stets entsprechende normale Eigenschaften aus einem Benutzer- oder User-Agent-Stylesheet. Ist ein Stil wichtig, haben die Stile des User-Agent-Stylesheets immer Vorrang vor Benutzer- und Autorstilen. Durch den Vorrang des Kaskadenursprungs entstehen zwischen Ursprüngen keine Spezifitätskonflikte.

Bevor wir fortfahren, ist noch eines wichtig: Die Reihenfolge des Auftretens spielt nur dann eine Rolle, wenn konkurrierende Deklarationen im Ursprung mit Vorrang dieselbe Spezifität haben.

## Überblick über Kaskadenebenen

Was „Vorrang des Kaskadenursprungs“ bedeutet, wissen wir nun. Aber was bedeutet „Vorrang einer Kaskadenebene“? Um diese Frage zu beantworten, betrachten wir, was Kaskadenebenen sind, wie sie angeordnet werden und wie Stile ihnen zugewiesen werden. Wir behandeln [reguläre Ebenen](#kaskadenebenen_erstellen), [verschachtelte Ebenen](#überblick_über_verschachtelte_kaskadenebenen) und anonyme Ebenen. Zunächst sehen wir uns an, welche Probleme Kaskadenebenen lösen.

### Vorrangreihenfolge von Kaskadenebenen

Ähnlich wie die sechs Prioritätsstufen auf Grundlage von Ursprung und Wichtigkeit ermöglichen uns Kaskadenebenen, innerhalb eines Ursprungs weitere Prioritätsstufen zu schaffen.

Jede der sechs Ursprungsgruppen kann mehrere Kaskadenebenen enthalten. Die [Reihenfolge, in der die Ebenen erstellt werden](/de/docs/Web/CSS/Reference/At-rules/@layer), ist dabei sehr wichtig. Sie bestimmt die Vorrangreihenfolge der Ebenen innerhalb eines Ursprungs.

In den Gruppen normaler Stile werden die Ebenen nach ihrer Erstellungsreihenfolge sortiert. Der Vorrang steigt von der zuerst erstellten bis zur zuletzt erstellten Ebene; danach folgen normale Stile ohne Ebene.

Für wichtige Stile ist diese Reihenfolge umgekehrt. Alle wichtigen Stile ohne Ebene werden gemeinsam in einer impliziten Ebene kaskadiert und haben Vorrang vor allen normalen Stilen, für die gerade keine Transition läuft. Gegenüber wichtigen Stilen in Ebenen haben wichtige Stile ohne Ebene jedoch einen geringeren Vorrang. Innerhalb desselben Ursprungs haben wichtige Stile in früher deklarierten Ebenen Vorrang vor wichtigen Stilen in später deklarierten Ebenen.

Im weiteren Verlauf dieses Tutorials beschränken wir uns auf Autorstile. Beachten Sie jedoch, dass Ebenen auch in Benutzer- und User-Agent-Stylesheets vorkommen können.

### Probleme, die Kaskadenebenen lösen können

In großen Codebasen können Stile von mehreren Teams, Komponentenbibliotheken, Frameworks und Drittanbietern stammen. Unabhängig davon, wie viele Stylesheets eingebunden sind, werden all diese Stile innerhalb eines einzigen Ursprungs kaskadiert: dem _Autor_-Stylesheet.

Wenn Stile aus vielen Quellen gemeinsam kaskadiert werden, kann das Probleme verursachen – insbesondere, wenn die beteiligten Teams nicht zusammenarbeiten. Teams können unterschiedliche Vorgehensweisen haben: Ein Team achtet vielleicht darauf, die Spezifität möglichst gering zu halten, während ein anderes standardmäßig in jeden Selektor eine `id` aufnimmt.

Spezifitätskonflikte können schnell eskalieren. Ein Webentwickler könnte als „schnelle Lösung“ `!important` hinzufügen. Das mag einfach erscheinen, verlagert den Spezifitätskonflikt aber häufig nur von normalen zu wichtigen Deklarationen.

So wie Kaskadenursprünge ein Kräfteverhältnis zwischen Benutzer-, User-Agent- und Autorstilen herstellen, bieten Kaskadenebenen eine strukturierte Möglichkeit, Anforderungen innerhalb eines einzelnen Ursprungs zu organisieren und gegeneinander abzuwägen – als wäre jede Ebene ein eigener Teilursprung. Für jedes Team, jede Komponente und jeden Drittanbieter kann eine Ebene erstellt werden. Der Vorrang der Stile richtet sich dann nach der Reihenfolge der Ebenen.

Regeln innerhalb einer Ebene werden gemeinsam kaskadiert, ohne mit Stilregeln außerhalb dieser Ebene zu konkurrieren. Mit Kaskadenebenen lassen sich ganze Stylesheets gegenüber anderen Stylesheets priorisieren, ohne dass Sie sich um die Spezifität zwischen diesen Teilursprüngen kümmern müssen.

Der Vorrang einer Ebene setzt sich immer gegen die Spezifität eines Selektors durch. Stile in Ebenen mit höherem Vorrang „gewinnen“ gegenüber Stilen in Ebenen mit geringerem Vorrang. Die Spezifität eines Selektors in einer unterlegenen Ebene ist unerheblich. Für konkurrierende Eigenschaftswerte innerhalb einer Ebene spielt die Spezifität weiterhin eine Rolle. Zwischen Ebenen entsteht jedoch kein Spezifitätskonflikt, weil für jede Eigenschaft nur die Ebene mit dem höchsten Vorrang berücksichtigt wird.

### Probleme, die verschachtelte Kaskadenebenen lösen können

Kaskadenebenen können verschachtelte Ebenen enthalten. Jede Kaskadenebene kann solche Ebenen aufnehmen.

Beispielsweise kann eine Komponentenbibliothek in eine Ebene `components` importiert werden. Eine reguläre Kaskadenebene fügt die Komponentenbibliothek dem Autor-Ursprung hinzu und beseitigt dadurch Spezifitätskonflikte mit anderen Autorstilen. Innerhalb der Ebene `components` kann ein Entwickler verschiedene Themes definieren, jeweils als eigene verschachtelte Ebene. Die Reihenfolge dieser verschachtelten Theme-Ebenen kann von Media Queries abhängen (siehe den Abschnitt [Erstellen von Ebenen und Media Queries](#erstellen_von_ebenen_und_media_queries)), etwa von der Größe des Viewports oder der [Ausrichtung](/de/docs/Web/CSS/Reference/At-rules/@media/orientation). Mit solchen verschachtelten Ebenen lassen sich Themes erstellen, die nicht aufgrund ihrer Spezifität miteinander in Konflikt geraten.

Die Möglichkeit, Ebenen zu verschachteln, ist besonders nützlich für alle, die Komponentenbibliotheken, Frameworks, Widgets von Drittanbietern oder Themes entwickeln.

Durch verschachtelte Ebenen müssen Sie sich außerdem weniger Sorgen über kollidierende Ebenennamen machen. Darauf gehen wir im Abschnitt über [verschachtelte Ebenen](#überblick_über_verschachtelte_kaskadenebenen) ein.

> „Autoren können Ebenen erstellen, um Standardwerte für Elemente, Bibliotheken von Drittanbietern, Themes, Komponenten, Überschreibungen und andere Aspekte der Stilgestaltung abzubilden. Sie können die Kaskadenreihenfolge der Ebenen ausdrücklich ändern, ohne die Selektoren oder die Spezifität innerhalb der einzelnen Ebenen zu verändern oder sich bei Konflikten zwischen Ebenen auf die Reihenfolge des Auftretens verlassen zu müssen.“
>
> — [Spezifikation zu Kaskadierung und Vererbung](https://drafts.csswg.org/css-cascade-5/#layering).

## Kaskadenebenen erstellen

Ebenen können auf eine der folgenden Arten erstellt werden:

- Mit der Anweisung des At-Rules {{cssxref("@layer")}}: Auf `@layer` folgen die Namen einer oder mehrerer Ebenen. Dadurch werden benannte Ebenen erstellt, ohne ihnen Stile zuzuweisen.
- Mit dem Block-At-Rule `@layer`: Alle Stile innerhalb des Blocks werden einer benannten oder unbenannten Ebene hinzugefügt.
- Mit der Regel {{cssxref("@import")}} und dem Schlüsselwort `layer` oder der Funktion `layer()`: Der Inhalt der importierten Datei wird der jeweiligen Ebene zugewiesen.

Alle drei Methoden erstellen eine Ebene, sofern noch keine Ebene dieses Namens initialisiert wurde. Wird beim At-Rule `@layer` oder bei `@import` mit `layer()` kein Ebenenname angegeben, entsteht eine neue anonyme (unbenannte) Ebene.

> [!NOTE]
> Die Vorrangreihenfolge der Ebenen entspricht der Reihenfolge, in der sie erstellt werden. Stile außerhalb einer Ebene, auch „Stile ohne Ebene“ genannt, werden gemeinsam in einer abschließenden impliziten Ebene kaskadiert.

Bevor wir verschachtelte Ebenen behandeln, sehen wir uns die drei Möglichkeiten zum Erstellen einer Ebene genauer an.

### Die @layer-Anweisung für benannte Ebenen

Die Reihenfolge der Ebenen wird durch die Reihenfolge bestimmt, in der sie in Ihrem CSS erscheinen. Eine Möglichkeit, die [Ebenenreihenfolge](#den_vorrang_anhand_der_ebenenreihenfolge_bestimmen) festzulegen, besteht darin, mit `@layer` und den Namen einer oder mehrerer Ebenen Ebenen zu deklarieren, ohne ihnen Stile zuzuweisen.

Das CSS-At-Rule {{cssxref("@layer")}} dient dazu, eine Kaskadenebene zu deklarieren und bei mehreren Kaskadenebenen die Vorrangreihenfolge festzulegen. Das folgende At-Rule deklariert drei Ebenen in der angegebenen Reihenfolge:

```css
@layer theme, layout, utilities;
```

Häufig ist es sinnvoll, diese `@layer`-Deklaration als erste Zeile Ihres CSS zu verwenden – natürlich mit Ebenennamen, die zu Ihrer Website passen. So behalten Sie die volle Kontrolle über die Ebenenreihenfolge.

Ist die obige Anweisung die erste Zeile des CSS einer Website, lautet die Ebenenreihenfolge `theme`, `layout`, `utilities`. Wurden zuvor bereits andere Ebenen erstellt, werden diese drei Ebenen am Ende der bestehenden Ebenenliste hinzugefügt, sofern noch keine Ebenen mit diesen Namen existieren. Gibt es jedoch bereits eine Ebene mit demselben Namen, erstellt die Anweisung nur zwei neue Ebenen. Wenn etwa `layout` bereits existiert, werden nur `theme` und `utilities` neu erstellt. Die Ebenenreihenfolge lautet dann `layout`, `theme`, `utilities`.

### Das @layer-Block-At-Rule für benannte und anonyme Ebenen

Ebenen können auch mit dem Block-At-Rule `@layer` erstellt werden. Folgt auf `@layer` ein Bezeichner und ein Block mit Stilen, dient der Bezeichner als Ebenenname; die Stile des At-Rules werden dieser Ebene hinzugefügt. Gibt es noch keine Ebene mit diesem Namen, wird eine neue erstellt. Existiert sie bereits, werden die Stile der bestehenden Ebene hinzugefügt. Wird beim Erstellen eines Stilblocks mit `@layer` kein Name angegeben, werden die Stile des At-Rules einer neuen anonymen Ebene hinzugefügt.

Im folgenden Beispiel verwenden wir vier `@layer`-Block-At-Rules und eine `@layer`-Anweisung. Dieses CSS bewirkt in der aufgeführten Reihenfolge Folgendes:

1. Es erstellt eine benannte Ebene `layout`.
2. Es erstellt eine unbenannte, anonyme Ebene.
3. Es deklariert eine Liste von drei Ebenen, erstellt aber nur die beiden neuen Ebenen `theme` und `utilities`, weil `layout` bereits existiert.
4. Es fügt der bestehenden Ebene `layout` weitere Stile hinzu.
5. Es erstellt eine zweite unbenannte, anonyme Ebene.

```css
/* file: layers1.css */

/* unlayered styles */
body {
  color: #333333;
}

/* creates the first layer: `layout` */
@layer layout {
  main {
    display: grid;
  }
}

/* creates the second layer: an unnamed, anonymous layer */
@layer {
  body {
    margin: 0;
  }
}

/* creates the third and fourth layers: `theme` and `utilities` */
@layer theme, layout, utilities;

/* adds styles to the already existing `layout` layer */
@layer layout {
  main {
    color: black;
  }
}

/* creates the fifth layer: an unnamed, anonymous layer */
@layer {
  body {
    margin: 1vw;
  }
}
```

Im obigen CSS haben wir fünf Ebenen erstellt: `layout`, `<anonymous(01)>`, `theme`, `utilities` und `<anonymous(02)>` – in dieser Reihenfolge. Hinzu kommt eine sechste, implizite Ebene für die Stile ohne Ebene im Stilblock von `body`. Die Ebenenreihenfolge entspricht der Erstellungsreihenfolge; die implizite Ebene mit Stilen ohne Ebene steht dabei immer an letzter Stelle. Ist eine Ebene einmal erstellt, lässt sich ihre Position in der Reihenfolge nicht mehr ändern.

Der Ebene `layout` haben wir einige Stile zugewiesen. Existiert eine benannte Ebene noch nicht, wird sie erstellt, sobald ihr Name in einem `@layer`-At-Rule angegeben wird – unabhängig davon, ob ihr dabei Stile zugewiesen werden. Die neue Ebene wird am Ende der bestehenden Ebenenliste hinzugefügt. Existiert die benannte Ebene bereits, werden alle Stile des benannten Blocks an die Stile dieser Ebene angehängt. Wenn Sie den Namen einer bestehenden Ebene für einen weiteren Stilblock erneut verwenden, entsteht keine neue Ebene.

Anonyme Ebenen entstehen, indem Sie einer Ebene Stile zuweisen, ohne sie zu benennen. Einer unbenannten Ebene können Stile nur bei ihrer Erstellung hinzugefügt werden.

> [!NOTE]
> Jede weitere Verwendung von `@layer` ohne Ebenennamen erstellt eine zusätzliche unbenannte Ebene. Die Stile werden nicht an eine bereits bestehende unbenannte Ebene angehängt.

Das At-Rule `@layer` erstellt eine benannte oder unbenannte Ebene oder fügt einer bereits vorhandenen benannten Ebene Stile hinzu. Die erste anonyme Ebene nennen wir hier `<anonymous(01)>`, die zweite `<anonymous(02)>` – lediglich, damit wir sie erläutern können. Tatsächlich haben diese Ebenen keinen Namen. Es gibt keine Möglichkeit, auf sie zu verweisen oder ihnen später weitere Stile hinzuzufügen.

Alle außerhalb von Ebenen deklarierten Stile werden in einer impliziten Ebene zusammengefasst. Im obigen Beispielcode setzt die erste Deklaration für `body` die Eigenschaft `color: #333333`. Sie steht außerhalb jeder Ebene. Normale Deklarationen ohne Ebene haben Vorrang vor normalen Deklarationen in Ebenen, selbst wenn die Stile ohne Ebene eine geringere Spezifität haben und im Quellcode früher stehen. Obwohl das CSS ohne Ebene im Codeblock zuerst deklariert wurde, hat die implizite Ebene mit diesen Stilen also Vorrang – so, als wäre sie die zuletzt deklarierte Ebene.

In der Zeile `@layer theme, layout, utilities;`, die mehrere Ebenen deklariert, werden nur `theme` und `utilities` erstellt; `layout` wurde bereits in der ersten Zeile erstellt. Beachten Sie, dass diese Deklaration die Reihenfolge bestehender Ebenen nicht ändert. Derzeit gibt es keine Möglichkeit, bereits deklarierte Ebenen neu anzuordnen.

Im folgenden Beispiel weisen wir zwei Ebenen Stile zu und erstellen und benennen sie dabei. Da sie schon bei ihrer ersten Verwendung erstellt werden, bewirkt ihre Deklaration in der letzten Zeile nichts mehr.

```html live-sample___layer-order
<h1>Is this heading underlined?</h1>
```

```css live-sample___layer-order
@layer page {
  h1 {
    text-decoration: overline;
    color: red;
  }
}

@layer site {
  h1 {
    text-decoration: underline;
    color: green;
  }
}

/* this does nothing */
@layer site, page;
```

{{EmbedLiveSample("layer-order")}}

Versuchen Sie, die letzte Zeile, `@layer site, page;`, an den Anfang zu verschieben. Was geschieht?

#### Erstellen von Ebenen und Media Queries

Wenn Sie eine Ebene mithilfe von [Media Queries](/de/docs/Web/CSS/Guides/Media_queries/Using) oder [Feature Queries](/de/docs/Web/CSS/Guides/Conditional_rules/Using_feature_queries) definieren, wird die Ebene nicht erstellt, falls die Medienbedingung nicht zutrifft oder das Feature nicht unterstützt wird. Das folgende Beispiel zeigt, wie eine Änderung der Geräte- oder Browsergröße die Ebenenreihenfolge beeinflussen kann. Hier erstellen wir die Ebene `site` zunächst nur in breiteren Browserfenstern. Anschließend weisen wir den Ebenen `page` und `site` in dieser Reihenfolge Stile zu.

```html live-sample___media-order
<h1>Is this heading underlined?</h1>
```

```css live-sample___media-order
@media (width >= 50em) {
  @layer site;
}

@layer page {
  h1 {
    text-decoration: overline;
    color: red;
  }
}

@layer site {
  h1 {
    text-decoration: underline;
    color: green;
  }
}
```

{{EmbedLiveSample("media-order")}}

Auf breiten Bildschirmen wird die Ebene `site` bereits in der ersten Zeile deklariert. Daher hat `site` einen geringeren Vorrang als `page`. Andernfalls hat `site` Vorrang vor `page`, weil die Ebene auf schmalen Bildschirmen später deklariert wird. Falls Sie den Unterschied nicht sehen, versuchen Sie, `50em` in der Media Query in `10em` oder `100em` zu ändern.

### Stylesheets mit @import in benannte und anonyme Ebenen importieren

Mit der Regel {{cssxref("@import")}} können Stilregeln aus anderen Stylesheets entweder direkt in eine CSS-Datei oder in ein Element {{htmlelement('style')}} importiert werden.

Beim Importieren von Stylesheets muss die `@import`-Anweisung vor allen CSS-Stilen im Stylesheet oder `<style>`-Block stehen. Vor `@import` darf jedoch ein `@layer`-At-Rule stehen, das eine oder mehrere Ebenen erstellt, ohne ihnen Stile zuzuweisen. (Auch eine {{cssxref("@charset")}}-Regel darf vor `@import` stehen.)

Sie können ein Stylesheet in eine benannte Ebene, eine benannte verschachtelte Ebene oder eine anonyme Ebene importieren. Die folgenden Anweisungen importieren die Stylesheets der Reihe nach in die Ebene `components`, in die darin verschachtelte Ebene `dialog` und in eine unbenannte Ebene:

```css
@import "components-lib.css" layer(components);
@import "dialog.css" layer(components.dialog);
@import "marketing.css" layer();
```

Sie können mehrere CSS-Dateien in eine einzige Ebene importieren. Die folgende Deklaration importiert zwei separate Dateien in die Ebene `social`:

```css
@import "comments.css" layer(social);
@import "sm-icons.css" layer(social);
```

Mit [Media Queries](/de/docs/Web/CSS/Guides/Media_queries/Using) und [Feature Queries](/de/docs/Web/CSS/Guides/Conditional_rules/Using_feature_queries) können Sie Stile importieren und Ebenen nur unter bestimmten Bedingungen erstellen. Im folgenden Beispiel wird ein Stylesheet nur dann in die Ebene `international` importiert, wenn der Browser `display: ruby` unterstützt. Welche Datei importiert wird, hängt zudem von der Bildschirmbreite ab.

```css
@import "ruby-narrow.css" layer(international) supports(display: ruby)
  (width < 32rem);
@import "ruby-wide.css" layer(international) supports(display: ruby)
  (width >= 32rem);
```

> [!NOTE]
> Für das Verknüpfen von Stylesheets mit {{HTMLElement('link')}} gibt es kein entsprechendes Verfahren zum Zuweisen einer Ebene. Verwenden Sie `@import`, um ein Stylesheet in eine Ebene zu importieren, wenn Sie `@layer` nicht innerhalb des Stylesheets verwenden können.

## Überblick über verschachtelte Kaskadenebenen

Verschachtelte Ebenen sind Ebenen innerhalb einer benannten oder anonymen Ebene. Jede Kaskadenebene – auch eine anonyme – kann verschachtelte Ebenen enthalten. Ebenen, die in eine andere Ebene importiert werden, werden zu deren verschachtelten Ebenen.

### Vorteile verschachtelter Ebenen

Dank der Verschachtelung können Teams Kaskadenebenen erstellen, ohne sich darum sorgen zu müssen, ob andere Teams diese in eine weitere Ebene importieren. Ebenso können Sie Stylesheets von Drittanbietern in eine Ebene importieren, ohne sich Gedanken darüber zu machen, ob das importierte Stylesheet selbst Ebenen enthält. Da Ebenen verschachtelt werden können, sind gleichlautende Ebenennamen in externen und internen Stylesheets kein Problem.

### Verschachtelte Kaskadenebenen erstellen

Verschachtelte Ebenen lassen sich mit denselben Methoden wie reguläre Ebenen erstellen. Beispielsweise können Sie ein `@layer`-At-Rule verwenden, auf das die Namen einer oder mehrerer Ebenen in Punktnotation folgen. Mehrere Punkte und Ebenennamen stehen für mehrere Verschachtelungsstufen.

Wenn Sie ein `@layer`-Block-At-Rule innerhalb eines anderen `@layer`-Block-At-Rules verschachteln, wird der innere Block zu einer verschachtelten Ebene – unabhängig davon, ob er einen Namen hat. Wird ein Stylesheet mit einer `@import`-Deklaration importiert, die das Schlüsselwort `layer` oder die Funktion `layer()` enthält, werden die Stile entsprechend einer benannten oder anonymen Ebene zugewiesen. Enthält das mit `@import` importierte Stylesheet selbst Ebenen, werden diese zu verschachtelten Ebenen innerhalb der benannten oder anonymen Zielebene.

Sehen wir uns das folgende Beispiel an:

```css
@import "components-lib.css" layer(components);
@import "narrow-theme.css" layer(components.narrow);
```

In der ersten Zeile importieren wir `components-lib.css` in die Ebene `components`. Enthält diese Datei Ebenen – benannte oder unbenannte –, werden sie zu verschachtelten Ebenen innerhalb von `components`.

Die zweite Zeile importiert `narrow-theme.css` in die Ebene `narrow`, eine Unterebene von `components`. Die verschachtelte Ebene `components.narrow` wird als letzte Ebene innerhalb von `components` erstellt, sofern `components-lib.css` nicht bereits eine Ebene `narrow` enthält. In diesem Fall würde der Inhalt von `narrow-theme.css` an die bestehende verschachtelte Ebene `components.narrow` angehängt. Weitere benannte verschachtelte Ebenen können nach dem Muster `components.<layerName>` zur Ebene `components` hinzugefügt werden. Wie bereits erwähnt, können unbenannte Ebenen erstellt werden, später aber nicht mehr gezielt angesprochen werden.

Betrachten wir ein weiteres Beispiel, in dem wir [`layers1.css` mit der folgenden Anweisung in eine benannte Ebene importieren](#the_layer_block_at-rule_for_named_and_anonymous_layers):

```css
@import "layers1.css" layer(example);
```

Dadurch entsteht eine einzelne Ebene namens `example`, die einige Deklarationen und fünf verschachtelte Ebenen enthält: `example.layout`, `example.<anonymous(01)>`, `example.theme`, `example.utilities` und `example.<anonymous(02)>`.

Um einer benannten verschachtelten Ebene Stile hinzuzufügen, verwenden Sie die Punktnotation:

```css
@layer example.layout {
  main {
    width: 50vw;
  }
}
```

## Den Vorrang anhand der Ebenenreihenfolge bestimmen

Die Reihenfolge der Ebenen bestimmt ihren Vorrang. Sie ist daher sehr wichtig. So wie die Kaskade nach Ursprung und Wichtigkeit sortiert, sortiert sie jede CSS-Deklaration nach Ursprungsebene und Wichtigkeit.

### Vorrangreihenfolge regulärer Kaskadenebenen

```css
@import "A.css" layer(firstLayer);
@import "B.css" layer(secondLayer);
@import "C.css";
```

Der obige Code erstellt zwei benannte Ebenen (die Stile aus C.css werden der impliziten Ebene für Stile ohne Ebene hinzugefügt). Nehmen wir an, dass keine der drei Dateien (`A.css`, `B.css` und `C.css`) weitere Ebenen enthält. Die folgende Liste zeigt, wie Stile aus diesen Dateien und Stile außerhalb davon nach aufsteigendem Vorrang sortiert werden – vom geringsten (1) bis zum höchsten (10):

1. normale Stile in `firstLayer` (`A.css`)
2. normale Stile in `secondLayer` (`B.css`)
3. normale Stile ohne Ebene (`C.css`)
4. normale Inline-Stile
5. Stile in laufenden Animationen
6. wichtige Stile ohne Ebene (`C.css`)
7. wichtige Stile in `secondLayer` (`B.css`)
8. wichtige Stile in `firstLayer` (`A.css`)
9. wichtige Inline-Stile
10. Stile in laufenden Transitions

Normale Stile innerhalb von Ebenen erhalten die niedrigste Priorität und werden nach der Erstellungsreihenfolge der Ebenen sortiert. Normale Stile in der zuerst erstellten Ebene haben den geringsten Vorrang; normale Stile in der zuletzt erstellten Ebene haben unter den Ebenen den höchsten Vorrang. Anders ausgedrückt: Normale Stile in `firstLayer` werden bei Konflikten von allen späteren passenden Stilen in der Liste überschrieben.

Danach folgen Stile, die außerhalb von Ebenen deklariert wurden. Die Stile aus `C.css` wurden in keine Ebene importiert und überschreiben daher widersprüchliche Stile aus `firstLayer` und `secondLayer`. Stile ohne Ebene haben stets Vorrang vor Stilen, die _innerhalb_ einer Ebene deklariert wurden – mit Ausnahme wichtiger Stile.

Inline-Stile werden mit dem [Attribut `style`](/de/docs/Web/HTML/Reference/Global_attributes/style) deklariert. Auf diese Weise deklarierte normale Stile haben Vorrang vor normalen Stilen in Stylesheets mit und ohne Ebene (`firstLayer – A.css`, `secondLayer – B.css` und `C.css`).

Stile in laufenden Animationen haben Vorrang vor allen normalen Stilen, einschließlich normaler Inline-Stile.

Wichtige Stile, also Eigenschaftswerte mit `!important`, haben Vorrang vor allen bisher genannten Stilen. Sie werden in umgekehrter Reihenfolge zu normalen Stilen sortiert. Wichtige Stile außerhalb einer Ebene haben einen geringeren Vorrang als wichtige Stile innerhalb einer Ebene. Auch wichtige Stile in Ebenen werden nach der Erstellungsreihenfolge der Ebenen sortiert. Bei wichtigen Stilen hat die zuletzt erstellte Ebene den geringsten und die zuerst erstellte Ebene den höchsten Vorrang unter den deklarierten Ebenen.

Wichtige Inline-Stile haben wiederum Vorrang vor wichtigen Stilen, die an anderer Stelle deklariert wurden.

Stile in laufenden Transitions haben den höchsten Vorrang. Während für einen normalen Eigenschaftswert eine Transition läuft, hat er Vorrang vor allen anderen Deklarationen dieser Eigenschaft – sogar vor wichtigen Inline-Stilen. Das gilt jedoch nur für die Dauer der Transition.

```html live-sample___layer-precedence
<div>
  <h1 style="color: yellow; background-color: maroon !important;">
    Inline styles
  </h1>
</div>
```

```css live-sample___layer-precedence
@layer A, B;

h1 {
  font-family: sans-serif;
  margin: 1em;
  padding: 0.2em;
  color: orange;
  background-color: green;
  text-decoration: overline pink !important;
  box-shadow: 5px 5px lightgreen !important;
}

@layer A {
  h1 {
    color: grey;
    background-color: black !important;
    text-decoration: line-through grey;
    box-shadow: -5px -5px lightblue !important;
    font-style: normal;
    font-weight: normal !important;
  }
}

@layer B {
  h1 {
    color: aqua;
    background: yellow !important;
    text-decoration: underline aqua;
    box-shadow: -5px 5px magenta !important;
    font-style: italic;
    font-weight: bold !important;
  }
}
```

{{EmbedLiveSample("layer-precedence")}}

In diesem Beispiel werden zunächst zwei Ebenen (`A` und `B`) mit einer `@layer`-Anweisung ohne Stile definiert. Die Stile der Ebenen stehen in zwei `@layer`-Block-At-Rules nach der CSS-Regel für `h1`, die außerhalb jeder Ebene deklariert wurde.

Die Inline-Stile, die dem Element `h1` über das Attribut `style` hinzugefügt wurden, legen einen normalen Wert für `color` und einen wichtigen Wert für `background-color` fest. Normale Inline-Stile überschreiben alle normalen Stile mit und ohne Ebene. Wichtige Inline-Stile überschreiben alle normalen und wichtigen Autorstile mit und ohne Ebene. Autorstile können wichtige Inline-Stile nicht überschreiben.

Der normale Wert für `text-decoration` und der wichtige Wert für `box-shadow` gehören nicht zu den Inline-Stilen im Attribut `style` und können daher überschrieben werden. Bei normalen Stilen, die keine Inline-Stile sind, haben Stile ohne Ebene Vorrang. Für wichtige Stile spielt auch die Ebenenreihenfolge eine Rolle. Während normale Stile ohne Ebene alle normalen Stile in Ebenen überschreiben, ist die Vorrangreihenfolge bei wichtigen Stilen umgekehrt: Wichtige Stile ohne Ebene haben einen geringeren Vorrang als wichtige Stile in Ebenen.

Die beiden Eigenschaften, die ausschließlich innerhalb von Ebenen festgelegt werden, sind `font-style` als normaler Stil und `font-weight` mit `!important`. Bei normalen Stilen überschreibt die zuletzt deklarierte Ebene `B` die Stile der zuvor deklarierten Ebene `A`. Spätere Ebenen haben für normale Stile Vorrang vor früheren Ebenen. Bei wichtigen Stilen ist es umgekehrt. Für die wichtigen `font-weight`-Deklarationen hat die zuerst deklarierte Ebene `A` Vorrang vor der zuletzt deklarierten Ebene `B`.

Sie können die Ebenenreihenfolge umkehren, indem Sie die erste Zeile von `@layer A, B;` in `@layer B, A;` ändern. Probieren Sie es aus: Welche Stile ändern sich, welche bleiben gleich? Warum?

Die Ebenenreihenfolge wird durch die Reihenfolge bestimmt, in der die Ebenen in Ihrem CSS erscheinen. In der ersten Zeile haben wir mit `@layer`, den Ebenennamen und einem abschließenden Semikolon Ebenen deklariert, ohne ihnen Stile zuzuweisen. Hätten wir diese Zeile weggelassen, wäre das Ergebnis gleich geblieben. Warum? Wir haben die Stilregeln in benannten `@layer`-Blöcken in der Reihenfolge A, dann B zugewiesen. Die beiden Ebenen wurden bereits durch die erste Zeile erstellt. Ohne diese Zeile hätten die Regelblöcke sie in derselben Reihenfolge erstellt.

Wir haben die erste Zeile aus zwei Gründen aufgenommen: Erstens können Sie sie leicht bearbeiten und so die Reihenfolge vertauschen. Zweitens ist es für die Verwaltung der Ebenenreihenfolge häufig sinnvoll, diese gleich zu Beginn ausdrücklich zu deklarieren.

Zusammengefasst:

- Die Vorrangreihenfolge der Ebenen entspricht ihrer Erstellungsreihenfolge.
- Nach dem Erstellen lässt sich die Ebenenreihenfolge nicht mehr ändern.
- Bei normalen Stilen steigt der Vorrang mit der Erstellungsreihenfolge der Ebenen.
- Normale Stile ohne Ebene haben Vorrang vor normalen Stilen in Ebenen.
- Bei wichtigen Stilen ist die Vorrangreihenfolge der Ebenen umgekehrt: Früher erstellte Ebenen haben Vorrang.
- Alle wichtigen Stile in Ebenen haben Vorrang vor wichtigen (und normalen) Stilen ohne Ebene.
- Normale Inline-Stile haben Vorrang vor allen anderen normalen Stilen, ob mit oder ohne Ebene.
- Wichtige Inline-Stile haben Vorrang vor allen anderen Stilen, mit Ausnahme von Stilen in laufenden Transitions.
- Autorstile können wichtige Inline-Stile nicht überschreiben. Eine vorübergehende Ausnahme bilden Transitions.

### Vorrangreihenfolge verschachtelter Kaskadenebenen

Die Vorrangreihenfolge verschachtelter Ebenen ähnelt der regulärer Ebenen, gilt aber innerhalb der übergeordneten Ebene. Sie richtet sich nach der Erstellungsreihenfolge der verschachtelten Ebenen. Nicht verschachtelte Stile innerhalb einer Ebene haben Vorrang vor normalen Stilen in ihren verschachtelten Ebenen; für wichtige Stile gilt die umgekehrte Reihenfolge. Das Spezifitätsgewicht spielt zwischen verschachtelten Ebenen keine Rolle, wohl aber bei widersprüchlichen Stilen innerhalb derselben verschachtelten Ebene.

Das folgende Beispiel erstellt die Ebene `components` sowie ihre verschachtelten Ebenen `components.narrow` und `components.wide` und fügt ihnen Stile hinzu:

```html hidden
<div>Text</div>
```

```css hidden
div {
  height: 150px;
  width: 150px;
  margin: 1rem;
  padding: 1rem;
  font-size: 3rem;
}
```

```css
div {
  background-color: wheat;
  color: pink !important;
}

@layer components {
  div {
    background-color: yellow;
    border: 1rem dashed red;
    color: orange !important;
  }
}

@layer components.narrow {
  div {
    background-color: skyblue;
    border: 1rem dashed blue;
    color: purple !important;
    border-radius: 50%;
  }
}

@layer components.wide {
  div {
    background-color: limegreen;
    border: 1rem dashed green;
    color: seagreen !important;
    border-radius: 20%;
  }
}
```

{{EmbedLiveSample("Precedence order of nested cascade layers", "100%", "250")}}

Hier sehen Sie eine Zusammenfassung der verwendeten Eigenschaften und der Gründe, warum die jeweiligen Deklarationen angewendet werden:

- `background-color`: Da normale Stile ohne Ebene Vorrang vor normalen Stilen in Ebenen haben, gewinnt die Farbe `wheat`.
- `border`: Da innerhalb einer Ebene nicht verschachtelte Stile Vorrang vor normalen Stilen in verschachtelten Ebenen haben, gewinnt die Farbe `red`.
- `color`: Bei wichtigen Stilen haben Stile in Ebenen Vorrang vor Stilen ohne Ebene. Wichtige Stile in früher deklarierten Ebenen haben zudem Vorrang vor wichtigen Stilen in später deklarierten Ebenen. In diesem Beispiel wird `components.narrow` vor `components.wide` erstellt. Daher haben wichtige Stile in `components.narrow` Vorrang vor denen in `components.wide`, und die Farbe `purple` gewinnt.
- `border-radius`: Diese Eigenschaft wird nur in den verschachtelten Ebenen festgelegt. Aufgrund der Deklarationsreihenfolge gewinnt daher der Radius `20%`.

## Zusammenfassung

Wenn Sie den Großteil dieses Artikels verstanden haben: gut gemacht! Sie kennen nun die grundlegende Funktionsweise von CSS-Kaskadenebenen.
