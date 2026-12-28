---
title: "HTMLAnchorElement: hreflang-Eigenschaft"
short-title: hreflang
slug: Web/API/HTMLAnchorElement/hreflang
l10n:
  sourceCommit: 4c49a3a8522efd16ed41d9e1852ca932e15c6a87
---

{{ApiRef("HTML DOM")}}

Die **`hreflang`**-Eigenschaft der [`HTMLAnchorElement`](/de/docs/Web/API/HTMLAnchorElement)-Schnittstelle ist eine Zeichenfolge, die die Sprache der verlinkten Ressource angibt.

Sie spiegelt das `hreflang`-Attribut des {{HTMLElement("a")}}-Elements wider und ist die leere Zeichenfolge (`""`), wenn kein `hreflang`-Attribut vorhanden ist.

Webbrowser und Suchmaschinen können diese Information nutzen, um die Sprache des verlinkten Inhalts besser zu verstehen, müssen sie aber nicht berücksichtigen. Der Wert des `hreflang`-Attributs muss dem Format eines {{Glossary("BCP_47_language_tag", "BCP-47-Sprachtags")}} entsprechen. Andernfalls wird er ignoriert.

Webbrowser verlassen sich nach dem Abrufen der verlinkten Ressource nicht allein auf das `hreflang`-Attribut. Stattdessen verwenden sie Sprachinformationen, die direkt mit der Ressource verknüpft sind (z. B. über HTTP-Header), um deren Sprache zu bestimmen.

## Wert

Eine Zeichenfolge mit einem Sprachtag oder die leere Zeichenfolge (`""`), wenn kein `hreflang`-Attribut vorhanden ist.

## Beispiel

```html
<a id="exampleLink" href="https://example.com" hreflang="en-IN">Example Link</a>
<p class="hreflang"></p>
```

```css
#exampleLink {
  font-size: 1.5rem;
}
```

```js
const anchorElement = document.getElementById("exampleLink");
const pTag = document.querySelector(".hreflang");
console.log(anchorElement.hreflang); // Outputs: "en-IN"
pTag.textContent = anchorElement.hreflang;
```

## Ergebnis

{{EmbedLiveSample("Example",100,100)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`HTMLAreaElement.hreflang`](/de/docs/Web/API/HTMLAreaElement/hreflang)-Eigenschaft
- [`HTMLLinkElement.hreflang`](/de/docs/Web/API/HTMLLinkElement/hreflang)-Eigenschaft
