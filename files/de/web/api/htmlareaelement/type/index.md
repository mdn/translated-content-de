---
title: "HTMLAreaElement: type-Eigenschaft"
short-title: type
slug: Web/API/HTMLAreaElement/type
l10n:
  sourceCommit: e41a48086b80c5a8a6a5b5c36a65207e1a30816f
---

{{ApiRef("HTML DOM")}}

Die **`type`**-Eigenschaft der [`HTMLAreaElement`](/de/docs/Web/API/HTMLAreaElement)-Schnittstelle ist eine Zeichenfolge, die den {{Glossary("MIME_type", "MIME-Typ")}} der verlinkten Ressource angibt.

Sie spiegelt das [`type`](/de/docs/Web/HTML/Reference/Elements/area#type)-Attribut des {{HTMLElement("area")}}-Elements wider.

Der Wert ist lediglich ein Hinweis; Browser richten ihr Verhalten nicht danach. Skripte und andere Werkzeuge können ihn auslesen, um anzugeben, welche Art von Datei der Link öffnet, beispielsweise eine PDF-Datei statt einer HTML-Seite.

Setzen Sie das `type`-Attribut nur, wenn das `<area>`-Element auch ein [`href`](/de/docs/Web/HTML/Reference/Elements/area#href)-Attribut besitzt.

## Wert

Eine Zeichenfolge mit dem MIME-Typ oder eine leere Zeichenfolge (`""`), wenn das Attribut nicht angegeben ist.

## Beispiele

### PDF-Links in den Textlinks einer Image-Map kennzeichnen

Dieses Beispiel definiert eine Infografik mit anklickbaren Bereichen, die zu verschiedenen Bereichen der MDN-Website führen. Dazu werden ein Bild und eine Image-Map verwendet.

Die anklickbaren Bereiche einer Image-Map sind unsichtbar. Deshalb erstellen wir neben der Infografik aus den {{HTMLElement("area")}}-Elementen der Image-Map eine Liste von Textlinks.
Um die Verwendung von `type` zu demonstrieren, prüfen wir den Wert der Eigenschaft und hängen „(PDF)“ an die Textlinks an, die eine PDF-Datei öffnen.

#### HTML

Die Image-Map enthält für jeden Bereich der Infografik ein `<area>`-Element.
Der HTTP-Bereich verlinkt auf eine PDF-Datei und hat daher den `type`-Wert `application/pdf`.

```html
<map name="topics">
  <area
    shape="poly"
    coords="129,0,260,95,129,138"
    href="https://www.rfc-editor.org/rfc/rfc9110.pdf"
    type="application/pdf"
    alt="HTTP specification" />
  <area
    shape="poly"
    coords="260,96,209,249,130,138"
    href="https://developer.mozilla.org/en-US/docs/Web/HTML"
    alt="HTML" />
  <area
    shape="poly"
    coords="209,249,49,249,130,139"
    href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"
    alt="JavaScript" />
  <area
    shape="poly"
    coords="48,249,0,96,129,138"
    href="https://developer.mozilla.org/en-US/docs/Web/API"
    alt="Web APIs" />
  <area
    shape="poly"
    coords="0,95,128,0,128,137"
    href="https://developer.mozilla.org/en-US/docs/Web/CSS"
    alt="CSS" />
</map>
```

Das Bild der Infografik verwendet die Image-Map über sein `usemap`-Attribut.
Das Skript füllt die leere Liste daneben und verwendet den Absatz, um darauf hinzuweisen, wenn der Browser die `type`-Eigenschaft nicht unterstützt.

```html
<div class="container">
  <img
    usemap="#topics"
    src="/shared-assets/images/examples/mdn-info.png"
    width="260"
    height="260"
    alt="MDN infographic" />
  <div>
    <ul id="links"></ul>
    <p id="support"></p>
  </div>
</div>
```

#### CSS

```css
.container {
  display: flex;
  gap: 1rem;
  align-items: flex-start;
}
```

#### JavaScript

Das Skript prüft zunächst, ob der Browser die `type`-Eigenschaft unterstützt.
Falls nicht, zeigt es einen Hinweis an, dass PDF-Links nicht gekennzeichnet werden.

```js
const support = document.querySelector("#support");

if (!("type" in HTMLAreaElement.prototype)) {
  support.textContent =
    "HTMLAreaElement.type is not supported in this browser, so PDF links are not labeled.";
}
```

Anschließend erstellt das Skript für jeden Bereich einen Link und verwendet den `alt`-Text des jeweiligen Bereichs als Linktext.
Wenn der `type`-Wert des Bereichs `application/pdf` ist, fügt es dem Linktext „(PDF)“ hinzu.

```js
const map = document.querySelector('map[name="topics"]');
const list = document.querySelector("#links");

for (const area of map.areas) {
  const link = document.createElement("a");
  link.href = area.href;
  link.textContent = area.alt;
  if (area.type === "application/pdf") {
    link.textContent += " (PDF)";
  }

  const item = document.createElement("li");
  item.append(link);
  list.append(item);
}
```

#### Ergebnis

Die Liste zeigt für jeden Bereich der Image-Map einen Link. Der Link zur HTTP-Spezifikation endet mit „(PDF)“.
Wenn Ihr Browser die `type`-Eigenschaft nicht unterstützt, wird der Link nicht gekennzeichnet und eine entsprechende Meldung angezeigt.

{{EmbedLiveSample("Labeling PDF links in an image map's text links", "", 300)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`HTMLAnchorElement.type`](/de/docs/Web/API/HTMLAnchorElement/type)-Eigenschaft
- [`HTMLLinkElement.type`](/de/docs/Web/API/HTMLLinkElement/type)-Eigenschaft
- {{HTMLElement("area")}}
