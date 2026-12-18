---
title: CSS Custom Highlight API
slug: Web/API/CSS_Custom_Highlight_API
l10n:
  sourceCommit: aeb8b2d5bd7da28b36bb337d8fcf87ad6a0466e2
---

{{DefaultAPISidebar("CSS Custom Highlight API")}}

Die CSS Custom Highlight API bietet einen Mechanismus, um beliebige Textbereiche in einem Dokument zu gestalten: JavaScript erstellt die Bereiche, CSS gestaltet sie.

## Konzepte und Verwendung

Die Gestaltung von Textbereichen auf einer Webseite kann sehr nützlich sein. Webanwendungen zur Textbearbeitung heben beispielsweise Rechtschreib- oder Grammatikfehler hervor, während Code-Editoren Syntaxfehler hervorheben.

Die CSS Custom Highlight API erweitert das Konzept anderer Hervorhebungs-Pseudoelemente wie {{cssxref("::selection")}}, {{cssxref("::spelling-error")}}, {{cssxref("::grammar-error")}} und {{cssxref("::target-text")}}. Sie ermöglicht es, beliebige [`StaticRange`](/de/docs/Web/API/StaticRange)- oder [`Range`](/de/docs/Web/API/Range)-Objekte zu erstellen und zu gestalten, statt auf vom Browser festgelegte Bereiche beschränkt zu sein.

Mit der CSS Custom Highlight API können Sie Textbereiche programmgesteuert erstellen und hervorheben, ohne die DOM-Struktur der Seite zu verändern.

Die Gestaltung von Textbereichen auf einer Webseite mit der CSS Custom Highlight API umfasst vier Schritte:

1. [`StaticRange`](/de/docs/Web/API/StaticRange)- oder [`Range`](/de/docs/Web/API/Range)-Objekte erstellen.
2. [`Highlight`](/de/docs/Web/API/Highlight)-Objekte für diese Bereiche erstellen.
3. Die Hervorhebungen mit der [`HighlightRegistry`](/de/docs/Web/API/HighlightRegistry) registrieren.
4. Die Hervorhebungen mit dem Pseudoelement {{cssxref("::highlight", "::highlight()")}} gestalten.

### Bereiche erstellen

Erstellen Sie zunächst [`StaticRange`](/de/docs/Web/API/StaticRange)- oder [`Range`](/de/docs/Web/API/Range)-Objekte für die Textbereiche, die Sie gestalten möchten.

Verwenden Sie `StaticRange`-Objekte, wenn sich das DOM während der Anzeige der Hervorhebung nicht ändert oder wenn Ihr Code DOM-Änderungen überwacht und die Bereiche nach jeder Änderung neu erstellt. Ein `StaticRange` wird bei DOM-Änderungen nicht aktualisiert. Nach einer Änderung kann er den falschen Text umfassen oder nicht mehr [gültig](/de/docs/Web/API/StaticRange#description) sein. Ungültige Bereiche werden bei der Hervorhebung ignoriert.

Verwenden Sie `Range`-Objekte, wenn der Browser die Bereiche bei DOM-Änderungen an den Inhalt anpassen soll. Das ist praktisch, aber die Aktualisierung der Bereiche bei jeder DOM-Änderung verursacht erhebliche Leistungskosten.

Um `StaticRange`-Objekte zu erstellen, übergeben Sie dem Konstruktor [`StaticRange()`](/de/docs/Web/API/StaticRange/StaticRange) ein Objekt mit den Eigenschaften `startContainer`, `startOffset`, `endContainer` und `endOffset`. Dieses und das nächste Beispiel erstellen zwei Bereiche im Text eines Elements mit der ID `foo`. Der Text des Elements muss mindestens 60 Zeichen lang sein:

```js
const textNode = document.getElementById("foo").firstChild;

const range1 = new StaticRange({
  startContainer: textNode,
  startOffset: 10,
  endContainer: textNode,
  endOffset: 20,
});

const range2 = new StaticRange({
  startContainer: textNode,
  startOffset: 40,
  endContainer: textNode,
  endOffset: 60,
});
```

Wenn sich das DOM während der Anzeige der Hervorhebung ändern könnte, überwachen Sie die Änderungen, beispielsweise mit einem [`MutationObserver`](/de/docs/Web/API/MutationObserver). Entfernen Sie nach jeder Änderung die veralteten statischen Bereiche aus der Hervorhebung und fügen Sie neue Bereiche hinzu, die zum aktualisierten Inhalt passen.

So erstellen Sie stattdessen [`Range`](/de/docs/Web/API/Range)-Objekte:

```js
const textNode = document.getElementById("foo").firstChild;

const range1 = new Range();
range1.setStart(textNode, 10);
range1.setEnd(textNode, 20);

const range2 = new Range();
range2.setStart(textNode, 40);
range2.setEnd(textNode, 60);
```

### Hervorhebungen erstellen

Erstellen Sie im zweiten Schritt [`Highlight`](/de/docs/Web/API/Highlight)-Objekte für Ihre Textbereiche.

Einer Hervorhebung können mehrere Bereiche zugeordnet werden. Wenn Sie mehrere Textstellen auf dieselbe Weise hervorheben möchten, erstellen Sie eine einzelne Hervorhebung und initialisieren sie mit den entsprechenden Bereichen.

```js
const highlight = new Highlight(range1, range2);
```

Sie können aber auch beliebig viele Hervorhebungen erstellen. Wenn Sie beispielsweise einen kollaborativen Texteditor entwickeln, in dem jede Person eine andere Textfarbe erhält, können Sie für jede Person eine Hervorhebung erstellen, wie im folgenden Codeausschnitt gezeigt:

```js
const user1Highlight = new Highlight(user1Range1, user1Range2);
const user2Highlight = new Highlight(user2Range1, user2Range2, user2Range3);
```

Jede Hervorhebung kann unterschiedlich gestaltet werden.

### Hervorhebungen registrieren

Nachdem Sie die Hervorhebungen erstellt haben, registrieren Sie sie mit der [`HighlightRegistry`](/de/docs/Web/API/HighlightRegistry), die über [`CSS.highlights`](/de/docs/Web/API/CSS/highlights_static) verfügbar ist.

Die Registry ist ein {{jsxref("Map")}}-ähnliches Objekt, mit dem Hervorhebungen unter Namen registriert werden, wie hier gezeigt:

```js
CSS.highlights.set("user-1-highlight", user1Highlight);
CSS.highlights.set("user-2-highlight", user2Highlight);
```

Im obigen Codeausschnitt sind die Zeichenfolgen `user-1-highlight` und `user-2-highlight` benutzerdefinierte Bezeichner, mit denen Sie die registrierten Hervorhebungen in CSS gestalten können.

Sie können beliebig viele Hervorhebungen in der Registry registrieren, einzelne Hervorhebungen entfernen und die gesamte Registry leeren.

```js
// Remove a single highlight from the registry.
CSS.highlights.delete("user-1-highlight");

// Clear the registry.
CSS.highlights.clear();
```

### Hervorhebungen gestalten

Gestalten Sie abschließend die registrierten Hervorhebungen mit dem Pseudoelement {{cssxref("::highlight", "::highlight()")}}. So gestalten Sie beispielsweise die im vorherigen Schritt registrierte Hervorhebung `user-1-highlight`:

```css
::highlight(user-1-highlight) {
  background-color: yellow;
  color: black;
}
```

### Barrierefreiheit

Benutzerdefinierte Hervorhebungen vermitteln in der Dokumentstruktur nicht von sich aus eine semantische Bedeutung. Das Attribut [`type`](/de/docs/Web/API/Highlight/type) macht semantische Informationen, etwa zu Rechtschreib- oder Grammatikfehlern, für assistive Technologien zugänglich. Die Unterstützung kann jedoch je nach Plattform und verwendetem Typ variieren.

Wenn die Kompatibilität mit assistiven Technologien wichtig ist, sollten Sie semantische HTML-Elemente wie {{HTMLElement("mark")}} verwenden oder zusätzliche barrierefreie Hinweise für Hervorhebungen bereitstellen, die wichtige Informationen vermitteln.

## Schnittstellen

- [`Highlight`](/de/docs/Web/API/Highlight)
  - : Diese Schnittstelle stellt eine Sammlung von Bereichen dar, die in einem Dokument gestaltet werden sollen.
- [`HighlightRegistry`](/de/docs/Web/API/HighlightRegistry)
  - : Dieses über [`CSS.highlights`](/de/docs/Web/API/CSS/highlights_static) zugängliche, {{jsxref("Map")}}-ähnliche Objekt dient dazu, Hervorhebungen mit benutzerdefinierten Bezeichnern zu registrieren.

### Zugehörige Schnittstellen

- [`AbstractRange`](/de/docs/Web/API/AbstractRange)
  - : Die Basisschnittstelle für verschiedene Arten von Bereichen. Ein [`Highlight`](/de/docs/Web/API/Highlight) kann Bereiche beliebiger Art enthalten.
- [`StaticRange`](/de/docs/Web/API/StaticRange)
  - : Ein fester Bereich, dessen Anfang und Ende auch bei DOM-Änderungen gleich bleiben. Verwenden Sie ihn für Hervorhebungen, wenn sich das DOM nicht ändert oder Ihr Code die Bereiche nach jeder Änderung ersetzt.
- [`Range`](/de/docs/Web/API/Range)
  - : Ein Bereich, den der Browser bei DOM-Änderungen aktualisiert, damit er weiterhin zum Inhalt passt. Verwenden Sie ihn für Hervorhebungen, die Änderungen am Inhalt folgen müssen.

## Beispiele

### Suchergebnisse hervorheben

Dieses Beispiel zeigt, wie Sie mit der CSS Custom Highlight API Suchergebnisse hervorheben.

#### HTML

Der folgende HTML-Codeausschnitt definiert ein Suchfeld und einen Artikel mit einigen Textabsätzen:

```html
<label>Search within text <input id="query" type="text" /></label>
<article>
  <p>
    Maxime debitis hic, delectus perspiciatis laborum molestiae labore,
    deleniti, quam consequatur iure veniam alias voluptas nisi quo. Dolorem
    eaque alias, quo vel quas repudiandae architecto deserunt quidem, sapiente
    laudantium nulla.
  </p>
  <p>
    Maiores odit molestias, necessitatibus doloremque dolor illum reprehenderit
    provident nostrum laboriosam iste, tempore perferendis! Ab porro neque esse
    voluptas libero necessitatibus fugiat, ex, minus atque deserunt veniam
    molestiae tempora? Vitae.
  </p>
  <p>
    Dolorum facilis voluptate eaque eius similique ducimus dignissimos assumenda
    quos architecto. Doloremque deleniti non exercitationem rerum quam alias
    harum, nisi obcaecati corporis temporibus vero sapiente voluptatum est
    quibusdam id ipsa.
  </p>
</article>
```

#### CSS

Das Pseudoelement `::highlight()` wird in CSS verwendet, um die vom folgenden JavaScript registrierten Hervorhebungen zu gestalten:

```css
::highlight(search-results) {
  background-color: #ff0066;
  color: white;
}
```

#### JavaScript

JavaScript überwacht das `input`-Ereignis des Suchfelds. Wenn das Ereignis ausgelöst wird, sucht der Code im Artikeltext nach Übereinstimmungen mit dem eingegebenen Text, erstellt Bereiche für die Treffer und verwendet die CSS Custom Highlight API, um ein `search-results`-Hervorhebungsobjekt zu erstellen und zu registrieren. Der Code verwendet `StaticRange`-Objekte, da sich der Artikel während der Anzeige der Hervorhebungen nicht ändert und die Bereiche bei jedem `input`-Ereignis neu erstellt werden:

```js
const query = document.getElementById("query");
const article = document.querySelector("article");

// Find all text nodes in the article. We'll search within
// these text nodes.
const treeWalker = document.createTreeWalker(article, NodeFilter.SHOW_TEXT);
const allTextNodes = [];
let currentNode = treeWalker.nextNode();
while (currentNode) {
  allTextNodes.push(currentNode);
  currentNode = treeWalker.nextNode();
}

// Listen to the input event to run the search.
query.addEventListener("input", () => {
  // If the CSS Custom Highlight API is not supported,
  // display a message and bail-out.
  if (!CSS.highlights) {
    article.textContent = "CSS Custom Highlight API not supported.";
    return;
  }

  // Clear the HighlightRegistry to remove the
  // previous search results.
  CSS.highlights.clear();

  // Clean-up the search query and bail-out if
  // if it's empty.
  const str = query.value.trim().toLowerCase();
  if (!str) {
    return;
  }

  // Iterate over all text nodes and find matches.
  const ranges = allTextNodes
    .map((el) => ({ el, text: el.textContent.toLowerCase() }))
    .map(({ text, el }) => {
      const indices = [];
      let startPos = 0;
      while (startPos < text.length) {
        const index = text.indexOf(str, startPos);
        if (index === -1) break;
        indices.push(index);
        startPos = index + str.length;
      }

      // Create a StaticRange object for each instance of
      // str we found in the text node.
      return indices.map(
        (index) =>
          new StaticRange({
            startContainer: el,
            startOffset: index,
            endContainer: el,
            endOffset: index + str.length,
          }),
      );
    });

  // Create a Highlight object for the ranges.
  const searchResultsHighlight = new Highlight(...ranges.flat());

  // Register the Highlight object in the registry.
  CSS.highlights.set("search-results", searchResultsHighlight);
});
```

#### Ergebnis

Das Ergebnis wird unten angezeigt. Geben Sie Text in das Suchfeld ein, um Übereinstimmungen im Artikel hervorzuheben:

{{ EmbedLiveSample('Highlighting search results', 700, 300) }}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- HTML-Attribut [`contentEditable`](/de/docs/Web/HTML/Reference/Global_attributes/contenteditable)
- CSS-{{cssxref("pseudo-elements")}}
- Modul [CSS custom highlight API](/de/docs/Web/CSS/Guides/Custom_highlight_API)
- [CSS Custom Highlight API: Die Zukunft der Hervorhebung von Textbereichen im Web](https://css-tricks.com/css-custom-highlight-api-early-look/) auf CSS-Tricks (2022)
