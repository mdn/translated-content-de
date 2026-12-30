---
title: "HTMLAreaElement: hreflang-Eigenschaft"
short-title: hreflang
slug: Web/API/HTMLAreaElement/hreflang
l10n:
  sourceCommit: e41a48086b80c5a8a6a5b5c36a65207e1a30816f
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

Die **`hreflang`**-Eigenschaft des [`HTMLAreaElement`](/de/docs/Web/API/HTMLAreaElement)-Interfaces liest und setzt die Sprache der verlinkten Ressource. Sie spiegelt das `hreflang`-Attribut des {{htmlelement("area")}}-Elements wider.

Webbrowser und Suchmaschinen können diese Angabe verwenden, um die Sprache des verlinkten Inhalts besser zu erkennen, müssen sie aber nicht berücksichtigen. Der Wert des `hreflang`-Attributs muss dem Format eines {{Glossary("BCP_47_language_tag", "BCP-47-Sprachtags")}} entsprechen. Andernfalls wird er ignoriert.

## Wert

Ein String mit einem {{Glossary("BCP_47_language_tag", "BCP-47-Sprachtag")}} oder der leere String (`""`), wenn kein `hreflang`-Attribut vorhanden ist.

## Beispiele

### Mit JavaScript auf den hreflang-Wert zugreifen

Dieses Beispiel zeigt, wie Sie den `hreflang`-Wert eines `<area>`-Elements mit JavaScript auslesen.

```html
<map name="example-map">
  <area
    id="example-area"
    shape="rect"
    coords="0,0,100,100"
    href="https://example.com"
    hreflang="en-IN"
    alt="Example area" />
</map>
```

```js
const areaElement = document.getElementById("example-area");
console.log(areaElement.hreflang); // en-IN
```

### Den hreflang-Wert mit JavaScript setzen

Sie können das `hreflang`-Attribut auch auf einen neuen Wert setzen:

```js
areaElement.hreflang = "fr";
console.log(areaElement.hreflang); // fr
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`HTMLAnchorElement.hreflang`](/de/docs/Web/API/HTMLAnchorElement/hreflang)-Eigenschaft
- [`HTMLLinkElement.hreflang`](/de/docs/Web/API/HTMLLinkElement/hreflang)-Eigenschaft
- {{HTMLElement("area")}}
