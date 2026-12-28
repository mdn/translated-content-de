---
title: "HTMLAreaElement: hreflang-Eigenschaft"
short-title: hreflang
slug: Web/API/HTMLAreaElement/hreflang
l10n:
  sourceCommit: 4c49a3a8522efd16ed41d9e1852ca932e15c6a87
---

{{ApiRef("HTML DOM")}}

Die **`hreflang`**-Eigenschaft der [`HTMLAreaElement`](/de/docs/Web/API/HTMLAreaElement)-Schnittstelle ist eine Zeichenfolge, die die Sprache der verlinkten Ressource als {{Glossary("BCP_47_language_tag", "BCP-47-Sprachtag")}} angibt.

Sie spiegelt das [`hreflang`](/de/docs/Web/HTML/Reference/Elements/area#hreflang)-Attribut des {{HTMLElement("area")}}-Elements wider.

Der Wert ist lediglich ein Hinweis; Browser richten ihr Verhalten nicht danach. Skripte und andere Werkzeuge können ihn auslesen, um Nutzern die Sprache der verlinkten Ressource anzuzeigen.

Setzen Sie das `hreflang`-Attribut nur, wenn das `<area>`-Element auch ein [`href`](/de/docs/Web/HTML/Reference/Elements/area#href)-Attribut hat.

## Wert

Eine Zeichenfolge mit einem Sprachtag oder eine leere Zeichenfolge (`""`), wenn das Attribut nicht angegeben ist.

## Beispiele

### Sprache des Links eines area-Elements auslesen

Dieses Beispiel liest die `hreflang`-Eigenschaft eines `<area>`-Elements aus, das auf eine Seite in indischem Englisch verlinkt.

```html
<map name="example-map">
  <area
    id="example-area"
    href="https://example.com"
    hreflang="en-IN"
    alt="Example link" />
</map>
```

```js
const area = document.getElementById("example-area");

console.log(area.hreflang); // "en-IN"
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`HTMLAnchorElement.hreflang`](/de/docs/Web/API/HTMLAnchorElement/hreflang)
- {{HTMLElement("area")}}
