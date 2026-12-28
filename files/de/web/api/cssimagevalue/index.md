---
title: CSSImageValue
slug: Web/API/CSSImageValue
l10n:
  sourceCommit: ad10f9545044bd5f60fdd6530acc6a4e106df6b2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

Die Schnittstelle **`CSSImageValue`** der [CSS Typed Object Model API](/de/docs/Web/API/CSS_Typed_OM_API) repräsentiert Werte für CSS-Eigenschaften, die einen {{cssxref("image")}}-Wert akzeptieren, beispielsweise {{cssxref("background-image")}}, {{cssxref("list-style-image")}} oder {{cssxref("border-image-source")}}.

{{InheritanceDiagram}}

## Instanzeigenschaften

Keine.

## Instanzmethoden

_Erbt außerdem Methoden von der übergeordneten Schnittstelle [`CSSStyleValue`](/de/docs/Web/API/CSSStyleValue)._

## Beschreibung

Ein `CSSImageValue` repräsentiert einen {{cssxref("image")}}-Wert wie `url("cat.png")`.
Bilder, die nicht mit der Funktion {{cssxref("url_function", "url()")}} angegeben werden, etwa Verläufe, werden stattdessen durch einen einfachen [`CSSStyleValue`](/de/docs/Web/API/CSSStyleValue) repräsentiert.

Bei Bildwerten, die eine URL enthalten, etwa `url()`, werden relative URLs und Fragment-URLs auf dieselbe Weise wie in CSS aufgelöst: relativ zur URL des Stylesheets beziehungsweise bei Inline-Styles relativ zur URL des Dokuments.

Die Auflösung erfolgt bei der Berechnung des Werts und nicht beim Parsen. Daher hängt der Wert eines `CSSImageValue` davon ab, ob Sie mit dem angegebenen oder dem berechneten Wert arbeiten:

- Ein **angegebener** Wert enthält eine noch nicht aufgelöste relative URL.
  Wird dieser Wert in ein Element eines anderen Dokuments kopiert, wird die URL anhand der Basis-URL des Zieldokuments aufgelöst und kann auf eine andere Ressource verweisen.
- Ein **berechneter** Wert wurde bereits in eine absolute URL aufgelöst. Er verhält sich daher unabhängig davon, in welchem Dokument er später verwendet wird, gleich.
- Ein URL-Wert, der **nur aus einem Fragment** besteht, wird immer anhand des aktuellen Dokuments aufgelöst.

Beachten Sie, dass `CSSImageValue`-Objekte absichtlich keine Informationen über das Bild preisgeben, das sie repräsentieren.

## Beispiele

### Grundlegende Verwendung

Dieses Beispiel setzt `background-image` eines {{htmlelement("button")}}-Elements mithilfe von `url()` auf eine relative Datei-URL.
Anschließend zeigen wir, wie sich der berechnete und der angegebene Wert als Zeichenfolgen ausgeben lassen.

Beachten Sie, dass nicht gezeigter Code zur Protokollierung vorhanden ist, der für das Beispiel nicht relevant ist.

#### HTML

Zuerst definieren wir das Button-Element:

```html
<button>Magic Wand</button>
```

```html hidden
<pre id="log"></pre>
```

#### CSS

Wir fügen CSS hinzu, darunter ein Hintergrundbild, für das eine Binärdatei angefordert wird:

```css
button {
  display: inline-block;
  min-height: 100px;
  min-width: 100px;
  background: no-repeat 5% center url("magic-wand.png") aqua;
}
```

```css hidden
#log {
  height: 100px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

#### JavaScript

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText = `${logElement.innerText}${text}\n`;
  logElement.scrollTop = logElement.scrollHeight;
}
```

Als Nächstes rufen wir das `<button>`-Element ab, um seine angegebenen und berechneten Styles abfragen zu können.

```js
// get the element
const button = document.querySelector("button");
```

Um den berechneten Wert von `background-image` zu erhalten, rufen wir zunächst die Style-Map des Elements ab.
Dann rufen wir `get()` für `background-image` auf der Style-Map auf und wandeln den Wert in eine Zeichenfolge um.
Außerdem geben wir den Namen des Konstruktors aus, um zu zeigen, dass das zurückgegebene Objekt ein `CSSImageValue` ist.

```js
// Get all computed styles with computedStyleMap()
const allComputedStyles = button.computedStyleMap();
const computedImageCSS = allComputedStyles.get("background-image");
log(computedImageCSS.toString());
log(computedImageCSS.constructor.name); // CSSImageValue
```

Als Nächstes rufen wir den angegebenen Wert von `background-image` ab.
Dazu holen wir zunächst die CSS-Regeln, die dem Element `css-output` zugeordnet sind – dort schreibt MDN das CSS für den Playground.
Anschließend filtern wir die Regeln, um die CSS-Regel zu finden, deren Selektor genau „button“ ist (beachten Sie, dass dieser Code in einer realen Anwendung fehleranfällig wäre).
Sobald wir die zugehörige Regel haben, können wir das Bild aus ihrer Style-Map abrufen und den Wert protokollieren.

```js
// Get the specified value
const sheet = document.getElementById("css-output").sheet;
const rule = [...sheet.cssRules].find((r) => r.selectorText === "button");
const specifiedImageCSS = rule.styleMap.get("background-image");
log(specifiedImageCSS.toString());
log(specifiedImageCSS.constructor.name); // CSSImageValue
```

#### Ergebnis

Die Ergebnisse sind unten dargestellt.
Beachten Sie, dass der zuerst angezeigte berechnete Wert eine vollständig aufgelöste URL enthält, während der angegebene Wert eine relative URL ist.

{{EmbedLiveSample("Examples", 120, 300)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`CSSKeywordValue`](/de/docs/Web/API/CSSKeywordValue)
- [`CSSNumericValue`](/de/docs/Web/API/CSSNumericValue)
- [`CSSPositionValue`](/de/docs/Web/API/CSSPositionValue)
- [`CSSTransformValue`](/de/docs/Web/API/CSSTransformValue)
- [`CSSUnparsedValue`](/de/docs/Web/API/CSSUnparsedValue)
