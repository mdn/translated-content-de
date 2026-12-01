---
title: Grundlegende CSS-Selektoren
short-title: Grundlegende Selektoren
slug: Learn_web_development/Core/Styling_basics/Basic_selectors
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/Styling_a_bio_page", "Learn_web_development/Core/Styling_basics/Attribute_selectors", "Learn_web_development/Core/Styling_basics")}}

Sie haben bereits gesehen, wie Selektoren in {{Glossary("CSS", "CSS")}} verwendet werden, um die {{Glossary("HTML", "HTML")}}-Elemente auf unseren Webseiten auszuwählen, die wir gestalten möchten. Es gibt eine Vielzahl von CSS-Selektoren, mit denen sich die zu gestaltenden Elemente sehr gezielt auswählen lassen. In den nächsten Artikeln sehen wir uns die verschiedenen Arten genauer an. In diesem Artikel wiederholen wir einige Grundlagen zu Selektoren, darunter Typ-, Klassen- und ID-Selektoren sowie Selektorlisten. Außerdem stellen wir den universellen Selektor vor.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        HTML-Grundlagen (lesen Sie
        <a href="/de/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax"
          >Grundlegende HTML-Syntax</a
        >).
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Die grundlegenden Selektortypen – Elementtyp, Klasse und ID.</li>
          <li>Verstehen, dass IDs innerhalb eines Dokuments eindeutig sind – Sie sollten eine ID verwenden, um ein bestimmtes Element auszuwählen.</li>
          <li>Verstehen, dass ein Element mehrere Klassen haben kann und dass Sie damit bei Bedarf verschiedene Stile kombinieren können.</li>
          <li>Selektorlisten.</li>
          <li>Universeller Selektor.</li>
        <ul>
      </td>
    </tr>
  </tbody>
</table>

## Was ist ein Selektor?

Ein CSS-Selektor ist der erste Teil einer CSS-Regel. Er besteht aus einem Muster aus Elementen und anderen Bestandteilen, das dem Browser mitteilt, auf welche HTML-Elemente die CSS-Eigenschaftswerte innerhalb der Regel angewendet werden sollen. Das oder die vom Selektor ausgewählten Elemente werden als _Subjekt des Selektors_ bezeichnet.

![Ein Codebeispiel, in dem h1 hervorgehoben ist.](selector.png)

In früheren Artikeln haben Sie verschiedene Selektoren kennengelernt und erfahren, dass sie Elemente eines Dokuments auf unterschiedliche Weise auswählen können: beispielsweise anhand eines Elements wie `h1` oder einer Klasse wie `.special`. Wiederholen wir zunächst die wichtigsten Selektoren, die Sie bereits gesehen haben.

## Typselektoren

Ein **Typselektor** wird manchmal auch _Tag-Namen-Selektor_ oder _Elementselektor_ genannt, weil er ein HTML-Tag beziehungsweise HTML-Element in Ihrem Dokument auswählt. Im folgenden Beispiel verwenden wir die Selektoren `span`, `em` und `strong`.

Bearbeiten Sie das folgende Beispiel (klicken Sie auf **„Play“**, um es im MDN Playground zu öffnen): Fügen Sie eine CSS-Regel hinzu, die das Element `<h1>` auswählt und seine Farbe in Blau ändert.

```html live-sample___type
<h1>Type selectors</h1>
<p>
  Veggies es bonus vobis, proinde vos postulo essum magis
  <span>kohlrabi welsh onion</span> daikon amaranth tatsoi tomatillo melon azuki
  bean garlic.
</p>

<p>
  Gumbo beet greens corn soko <strong>endive</strong> gumbo gourd. Parsley
  shallot courgette tatsoi pea sprouts fava bean collard greens dandelion okra
  wakame tomato. Dandelion cucumber earthnut pea peanut soko zucchini.
</p>

<p>
  Turnip greens yarrow ricebean rutabaga <em>endive cauliflower</em> sea lettuce
  kohlrabi amaranth water spinach avocado daikon napa cabbage asparagus winter
  purslane kale. Celery potato scallion desert raisin horseradish spinach
</p>
```

```css live-sample___type
body {
  font-family: sans-serif;
}

span {
  background-color: yellow;
}

strong {
  color: rebeccapurple;
}

em {
  color: rebeccapurple;
}
```

{{EmbedLiveSample("type", "", "280px")}}

## Klassenselektoren

Der Klassenselektor unterscheidet zwischen Groß- und Kleinschreibung und beginnt mit einem Punkt (`.`). Er wählt alle Elemente im Dokument aus, denen diese Klasse zugewiesen wurde. Im interaktiven Beispiel unten haben wir eine Klasse namens `highlight` erstellt und sie an mehreren Stellen im Dokument verwendet. Alle Elemente mit dieser Klasse werden hervorgehoben.

```html live-sample___class
<h1 class="highlight">Class selectors</h1>
<p>
  Veggies es bonus vobis, proinde vos postulo essum magis
  <span class="highlight">kohlrabi welsh onion</span> daikon amaranth tatsoi
  tomatillo melon azuki bean garlic.
</p>

<p class="highlight">
  Gumbo beet greens corn soko <strong>endive</strong> gumbo gourd. Parsley
  shallot courgette tatsoi pea sprouts fava bean collard greens dandelion okra
  wakame tomato. Dandelion cucumber earthnut pea peanut soko zucchini.
</p>
```

```css live-sample___class
body {
  font-family: sans-serif;
}

.highlight {
  background-color: yellow;
}
```

{{EmbedLiveSample("class", "", "220px")}}

### Mit Klassenselektoren experimentieren

Bearbeiten Sie das obige Beispiel im MDN Playground und nehmen Sie folgende Änderungen vor:

1. Ändern Sie im HTML die Inhalte, auf die die `.highlight`-Stile angewendet werden. Sie könnten beispielsweise einige `<span>`-Elemente hinzufügen, um verschiedene Teile des vorhandenen Inhalts zu umschließen und ihnen die Klasse `highlight` zuzuweisen, vorhandene `highlight`-Klassen entfernen oder neue Inhalte hinzufügen, auf die Sie die Klasse `highlight` anwenden.
2. Ändern Sie im CSS die Deklarationen innerhalb der `.highlight`-Regel und fügen Sie nach Wunsch neue hinzu. Beobachten Sie, wie sich das auf die Gestaltung aller Elemente auswirkt, denen die Klasse `highlight` zugewiesen wurde.
3. Erstellen Sie im CSS eine neue Klassenregel mit anderen Deklarationen (beispielsweise mit dem Selektor `.highlight2`) und wenden Sie sie auf einige Ihrer HTML-Elemente an.

### Klassen auf bestimmten Elementen auswählen

Sie können einen Selektor erstellen, der nur bestimmte Elemente mit einer zugewiesenen Klasse auswählt. Im nächsten Beispiel heben wir ein `<span>` mit der Klasse `highlight` anders hervor als eine `<h1>`-Überschrift mit derselben Klasse. Dazu verwenden wir den Typselektor für das gewünschte Element und hängen die Klasse mit einem Punkt direkt und ohne Leerzeichen an.

```html live-sample___class-type
<h1 class="highlight">Class selectors</h1>
<p>
  Veggies es bonus vobis, proinde vos postulo essum magis
  <span class="highlight">kohlrabi welsh onion</span> daikon amaranth tatsoi
  tomatillo melon azuki bean garlic.
</p>

<p class="highlight">
  Gumbo beet greens corn soko <strong>endive</strong> gumbo gourd. Parsley
  shallot courgette tatsoi pea sprouts fava bean collard greens dandelion okra
  wakame tomato. Dandelion cucumber earthnut pea peanut soko zucchini.
</p>
```

```css live-sample___class-type
body {
  font-family: sans-serif;
}

span.highlight {
  background-color: yellow;
}

h1.highlight {
  background-color: pink;
}
```

{{EmbedLiveSample("class-type", "", "200px")}}

Dieser Ansatz schränkt den Geltungsbereich einer Regel ein. Die Regel gilt nur für diese bestimmte Kombination aus Element und Klasse. Wenn die Regel auch für andere Elemente gelten soll, müssen Sie einen weiteren Selektor hinzufügen.

### Ein Element mit mehreren zugewiesenen Klassen auswählen

Sie können einem Element mehrere Klassen zuweisen und es über jede Klasse einzeln auswählen. Sie können es aber auch nur dann auswählen, wenn alle im Selektor angegebenen Klassen vorhanden sind. Das ist hilfreich, wenn Sie Komponenten erstellen, die sich auf Ihrer Website auf unterschiedliche Weise kombinieren lassen.

Im folgenden Beispiel haben wir ein `<div>` mit einem Hinweis. Der graue Rahmen wird angewendet, wenn das Feld die Klasse `notebox` hat. Wenn es außerdem die Klasse `warning` oder `danger` hat, ändern wir die {{cssxref("border-color")}}.

Indem wir die Klassen im Selektor ohne Leerzeichen aneinanderhängen, teilen wir dem Browser mit, dass das Element nur dann ausgewählt werden soll, wenn ihm beide Klassen zugewiesen wurden. Sie sehen, dass auf das letzte `<div>` keine Stile angewendet werden, weil es nur die Klasse `danger` hat. Damit Stile angewendet werden, benötigt es zusätzlich die Klasse `notebox`.

```html live-sample___class-many
<div class="notebox">This is an informational note.</div>

<div class="notebox warning">This note shows a warning.</div>

<div class="notebox danger">This note shows danger!</div>

<div class="danger">
  This won't get styled — it also needs to have the notebox class
</div>
```

```css live-sample___class-many
body {
  font-family: sans-serif;
}

.notebox {
  border: 4px solid #666666;
  padding: 0.5em;
  margin: 0.5em;
}

.notebox.warning {
  border-color: orange;
  font-weight: bold;
}

.notebox.danger {
  border-color: red;
  font-weight: bold;
}
```

{{EmbedLiveSample("class-many", "", "200px")}}

## ID-Selektoren

Der ID-Selektor unterscheidet zwischen Groß- und Kleinschreibung und beginnt statt mit einem Punkt mit einem `#`. Ansonsten wird er wie ein Klassenselektor verwendet. Der Unterschied besteht darin, dass eine ID pro Seite nur einmal verwendet werden darf und ein Element nur einen einzigen `id`-Wert haben kann. Ein ID-Selektor wählt ein Element mit einer bestimmten `id` aus. Sie können der ID einen Typselektor voranstellen, damit das Element nur ausgewählt wird, wenn sowohl der Elementtyp als auch die ID übereinstimmen. Beide Varianten sehen Sie im folgenden Beispiel:

```html live-sample___id
<h1 id="heading">ID selector</h1>
<p>
  Veggies es bonus vobis, proinde vos postulo essum magis kohlrabi welsh onion
  daikon amaranth tatsoi tomatillo melon azuki bean garlic.
</p>

<p id="one">
  Gumbo beet greens corn soko <strong>endive</strong> gumbo gourd. Parsley
  shallot courgette tatsoi pea sprouts fava bean collard greens dandelion okra
  wakame tomato. Dandelion cucumber earthnut pea peanut soko zucchini.
</p>
```

```css live-sample___id
body {
  font-family: sans-serif;
}

#one {
  background-color: yellow;
}

h1#heading {
  color: rebeccapurple;
}
```

{{EmbedLiveSample("id", "", "200px")}}

> [!WARNING]
> Dieselbe ID mehrfach in einem Dokument zu verwenden, scheint für die Gestaltung möglicherweise zu funktionieren. Tun Sie das dennoch nicht: Dadurch entsteht ungültiger Code, der an vielen Stellen zu unerwartetem Verhalten führt.

### Mit ID-Selektoren experimentieren

Bearbeiten Sie das obige Beispiel und nehmen Sie folgende Änderungen vor:

1. Ändern Sie das HTML so, dass die `#one`-Stile auf den ersten statt auf den zweiten Absatz angewendet werden.
2. Ändern Sie im CSS die Deklarationen innerhalb der ID-Selektoren und beobachten Sie, wie sich dadurch das Erscheinungsbild des HTML ändert.

## Selektorlisten

Wenn Sie dasselbe CSS auf mehrere Elemente anwenden möchten, können Sie einzelne Selektoren zu einer _Selektorliste_ zusammenfassen. Die Regel wird dann auf alle einzelnen Selektoren angewendet. Wenn ich beispielsweise dasselbe CSS für `h1` und den Selektor `.special` verwenden möchte, könnte ich zwei separate Regeln schreiben.

```css
h1 {
  color: blue;
}

.special {
  color: blue;
}
```

Ich könnte sie aber auch zu einer Selektorliste zusammenfassen, indem ich ein Komma zwischen die Selektoren setze.

```css-nolint
h1, .special {
  color: blue;
}
```

Leerzeichen vor oder nach dem Komma sind zulässig. Möglicherweise finden Sie die Selektoren auch besser lesbar, wenn jeder in einer eigenen Zeile steht.

```css
h1,
.special {
  color: blue;
}
```

### Mit Selektorlisten experimentieren

Versuchen Sie im folgenden Beispiel, die beiden Selektoren mit identischen Deklarationen zusammenzufassen. Die visuelle Darstellung sollte danach gleich bleiben.

```html live-sample___selector-list
<h1>Type selectors</h1>
<p>
  Veggies es bonus vobis, proinde vos postulo essum magis
  <span>kohlrabi welsh onion</span> daikon amaranth tatsoi tomatillo melon azuki
  bean garlic.
</p>

<p>
  Gumbo beet greens corn soko <strong>endive</strong> gumbo gourd. Parsley
  shallot courgette tatsoi pea sprouts fava bean collard greens dandelion okra
  wakame tomato. Dandelion cucumber earthnut pea peanut soko zucchini.
</p>

<p>
  Turnip greens yarrow ricebean rutabaga <em>endive cauliflower</em> sea lettuce
  kohlrabi amaranth water spinach avocado daikon napa cabbage asparagus winter
  purslane kale. Celery potato scallion desert raisin horseradish spinach
</p>
```

```css live-sample___selector-list
body {
  font-family: sans-serif;
}
span {
  background-color: yellow;
}

strong {
  color: rebeccapurple;
}

em {
  color: rebeccapurple;
}
```

{{EmbedLiveSample("selector-list", "", "280px")}}

### Ungültige Selektoren in Selektorlisten

Wenn Sie Selektoren auf diese Weise gruppieren und einer davon syntaktisch ungültig ist, wird die gesamte Regel ignoriert.

Im folgenden Beispiel wird die Regel mit dem ungültigen Klassenselektor ignoriert, während `h1` weiterhin gestaltet wird.

```css-nolint
h1 {
  color: blue;
}

..special {
  color: blue;
}
```

Werden die Selektoren dagegen zusammengefasst, wird weder `h1` noch die Klasse gestaltet, weil die gesamte Regel als ungültig gilt.

```css-nolint
h1, ..special {
  color: blue;
}
```

## Der universelle Selektor

Der universelle Selektor wird durch ein Sternchen (`*`) dargestellt. Er wählt alle Elemente im Dokument aus. Wenn `*` mithilfe eines [Nachfahren-Kombinators](/de/docs/Web/CSS/Reference/Selectors/Descendant_combinator) mit einem anderen Selektor verknüpft wird, wählt er alle Elemente innerhalb des ausgewählten Vorfahrenelements aus. Beispielsweise wählt `p *` alle verschachtelten Elemente innerhalb eines `<p>`-Elements aus.

Im folgenden Beispiel verwenden wir den universellen Selektor, um die Außenabstände aller Elemente zu entfernen. Statt der Standardgestaltung des Browsers, bei der Überschriften und Absätze durch Außenabstände voneinander getrennt sind, steht nun alles dicht beieinander.

```html live-sample___universal
<h1>Universal selector</h1>
<p>
  Veggies es bonus vobis, proinde vos postulo essum magis
  <span>kohlrabi welsh onion</span> daikon amaranth tatsoi tomatillo melon azuki
  bean garlic.
</p>

<p>
  Gumbo beet greens corn soko <strong>endive</strong> gumbo gourd. Parsley
  shallot courgette tatsoi pea sprouts fava bean collard greens dandelion okra
  wakame tomato. Dandelion cucumber earthnut pea peanut soko zucchini.
</p>
```

```css live-sample___universal
body {
  font-family: sans-serif;
}

* {
  margin: 0;
}
```

{{EmbedLiveSample("universal")}}

Dieses Verhalten findet sich manchmal in „Reset-Stylesheets“, die die gesamte Standardgestaltung des Browsers entfernen. Da der universelle Selektor globale Änderungen bewirkt, verwenden wir ihn nur in ganz bestimmten Situationen, wie der folgenden.

### Den universellen Selektor verwenden, um Selektoren besser lesbar zu machen

Eine Verwendung des universellen Selektors besteht darin, Selektoren besser lesbar und intuitiver zu machen. Wenn wir beispielsweise alle Nachfahrenelemente eines `<article>`-Elements auswählen möchten, die jeweils das erste Kind ihres Elternelements sind – einschließlich direkter Kinder –, können wir die Pseudoklasse {{cssxref(":first-child")}} verwenden. Mehr dazu erfahren Sie unter [Pseudoklassen und Pseudoelemente](/de/docs/Learn_web_development/Core/Styling_basics/Pseudo_classes_and_elements):

```css
article :first-child {
  font-weight: bold;
}
```

Dieser Selektor könnte jedoch mit `article:first-child` verwechselt werden. Letzterer wählt jedes `<article>`-Element aus, das das erste Kind eines anderen Elements ist.

Um diese Verwechslung zu vermeiden, können wir der Pseudoklasse `:first-child` den universellen Selektor voranstellen. So wird deutlicher, was der Selektor bewirkt: Er wählt _jedes_ Element aus, das das erste Kind eines `<article>`-Elements oder das erste Kind eines beliebigen Nachfahrenelements von `<article>` ist:

```css
article *:first-child {
  font-weight: bold;
}
```

Beide Varianten sind gleichwertig, aber manche finden die zweite leichter lesbar.

> [!NOTE]
> Auf veröffentlichten Websites werden Sie diese Technik wahrscheinlich nicht häufig sehen. Auch auf MDN verwenden wir sie beispielsweise nur selten. Wenn Sie Ihren Code dadurch leichter verständlich finden, sollten Sie ihre Verwendung dennoch in Betracht ziehen.

## Zusammenfassung

In diesem Artikel haben wir CSS-Selektoren wiederholt, mit denen Sie bestimmte HTML-Elemente auswählen können. Dabei haben wir uns Typ-, Klassen- und ID-Selektoren etwas genauer angesehen als zuvor. Im nächsten Artikel befassen wir uns mit Attributselektoren.

> [!NOTE]
> Eine vollständige Liste der Selektoren finden Sie in unserer [CSS-Selektorenreferenz](/de/docs/Web/CSS/Guides/Selectors).

## Siehe auch

- [CSS-Klassen](https://scrimba.com/frontend-path-c0j/~01d?via=mdn), Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup>
  - : Eine interaktive Lektion mit Erläuterungen zu CSS-Klassen.

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/Styling_a_bio_page", "Learn_web_development/Core/Styling_basics/Attribute_selectors", "Learn_web_development/Core/Styling_basics")}}
