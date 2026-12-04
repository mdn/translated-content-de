---
title: Die HTML Sanitizer API verwenden
slug: Web/API/HTML_Sanitizer_API/Using_the_HTML_Sanitizer_API
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{DefaultAPISidebar("HTML Sanitizer API")}}

Die [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) stellt Methoden bereit, mit denen Entwickler nicht vertrauenswürdiges HTML sicher in ein [`Element`](/de/docs/Web/API/Element), eine [`ShadowRoot`](/de/docs/Web/API/ShadowRoot), ein [`CharacterData`](/de/docs/Web/API/CharacterData) oder ein [`Document`](/de/docs/Web/API/Document) einfügen können.
Die API bietet Entwicklern außerdem die Möglichkeit, bei Bedarf genauer festzulegen, welche HTML-Elemente und -Attribute zulässig sind.

## Standardmäßig sichere Bereinigung

Der häufigste Anwendungsfall für die API besteht darin, eine von Benutzern bereitgestellte Zeichenfolge sicher in ein [`Element`](/de/docs/Web/API/Element) einzufügen.
Sofern die einzufügende Zeichenfolge keine unsicheren HTML-Elemente oder -Attribute enthalten _muss_, können Sie [`Element.setHTML()`](/de/docs/Web/API/Element/setHTML) als direkten Ersatz für [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) verwenden.

Der folgende Code entfernt beispielsweise alle im Hinblick auf XSS unsicheren Elemente und Attribute aus der Eingabezeichenfolge (in diesem Fall das Element {{htmlelement("script")}}). Er entfernt auch alle Elemente, die gemäß der HTML-Spezifikation keine Kindelemente des Zielelements sein dürfen:

```js
const untrustedString = "abc <script>alert(1)<" + "/script> def";
const someElement = document.getElementById("target");

// someElement.innerHTML = untrustedString;
someElement.setHTML(untrustedString);

console.log(someElement.innerHTML); // abc def
```

Die anderen [XSS-sicheren Methoden](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods) werden auf die gleiche Weise verwendet.

## Eine Sanitizer-Konfiguration verwenden

Allen Bereinigungsmethoden kann ein [`Sanitizer`](/de/docs/Web/API/Sanitizer) oder eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) übergeben werden. Damit wird festgelegt, welche Elemente, Attribute, Kommentare und Verarbeitungsanweisungen beim Einfügen von HTML-Zeichenfolgen zulässig sind oder entfernt werden sollen.

Der [`Sanitizer`](/de/docs/Web/API/Sanitizer) ist im Wesentlichen ein Wrapper um eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig). Er führt Optimierungen und Normalisierungen durch, die die Verwendung, Weitergabe und Änderung der Konfiguration einfacher und sicherer machen.

### Sichere Methoden mit einem Sanitizer verwenden

Die sicheren Methoden entfernen stets alle im Hinblick auf XSS unsicheren HTML-Elemente und -Attribute (wie unter [XSS-sichere Basiskonfiguration](/de/docs/Web/API/HTML_Sanitizer_API#xss-safe_baseline_configuration) beschrieben).

Sie können den sicheren Methoden einen Sanitizer als zweites Argument übergeben, um höchstens dieselben Elemente und Attribute wie in der Standardkonfiguration zuzulassen. Diese Konfiguration – entweder die als Argument übergebene oder, falls keine angegeben wurde, die [Standard-Sanitizer-Konfiguration](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration) – wird zusätzlich zur Basiskonfiguration angewendet.

Wenn Sie beispielsweise wissen, dass im Kontext von `someElement` nur die Elemente {{htmlelement("p")}} und {{htmlelement("a")}} zu erwarten sind, können Sie eine Sanitizer-Konfiguration erstellen, die nur diese Elemente zulässt:

```js
const sanitizerOne = new Sanitizer({ elements: ["p", "a"] });
sanitizerOne.allowAttribute("href");
someElement.setHTML(untrustedString, { sanitizer: sanitizerOne });
```

### Unsichere Bereinigung zulassen

Manchmal möchten Sie Eingaben einfügen, die potenziell unsichere Elemente oder Attribute enthalten müssen. In diesem Fall können Sie eine der [XSS-unsicheren Methoden](/de/docs/Web/API/HTML_Sanitizer_API#unsafe_methods) verwenden, beispielsweise [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe).

Um das Risiko etwas zu verringern, können Sie zunächst den Standard-Sanitizer erstellen, der nur XSS-sichere Elemente zulässt, und anschließend ausschließlich die unsicheren Elemente oder Attribute zulassen, die in der Eingabe erwartet werden.

Im folgenden Sanitizer sind beispielsweise alle sicheren Elemente zulässig. Zusätzlich erlauben wir den unsicheren `onclick`-Handler, allerdings nur für `button`-Elemente.

```js
const untrustedString = '<button onclick="alert(1)">Button text</button>';
const someElement = document.getElementById("target");

const sanitizerOne = new Sanitizer(); // Default sanitizer
sanitizerOne.allowElement({ name: "button", attributes: ["onclick"] });
someElement.setHTMLUnsafe(untrustedString, { sanitizer: sanitizerOne });
```

Mit diesem Code wäre `alert(1)` zulässig. Das Attribut könnte daher möglicherweise für böswillige Zwecke verwendet werden.
Wir wissen jedoch, dass alle anderen im Hinblick auf XSS unsicheren HTML-Elemente und -Attribute entfernt wurden. Deshalb müssen wir nur diesen einen Fall berücksichtigen und können weitere Schutzmaßnahmen ergreifen.

Die unsicheren Methoden verwenden jede von Ihnen bereitgestellte Sanitizer-Konfiguration (oder auch keine). Gehen Sie bei ihrer Verwendung daher vorsichtig vor.
Sie sollten zumindest [Trusted Types](/de/docs/Web/API/HTML_Sanitizer_API#sanitization_and_trusted_types) erzwingen und den Methoden [`TrustedHTML`](/de/docs/Web/API/TrustedHTML) statt Zeichenfolgen übergeben.

## Zulassungskonfigurationen

Sie können eine [Zulassungskonfiguration für den Sanitizer](/de/docs/Web/API/HTML_Sanitizer_API#allow_and_remove_configurations) erstellen, indem Sie nur die HTML-Elemente und -Attribute angeben, die bei Verwendung des Sanitizers eingefügt werden dürfen.
Diese Form der Konfiguration ist leicht verständlich und nützlich, wenn Sie genau wissen, welche HTML-Elemente und -Attribute im Zielkontext zulässig sein sollen.

Die folgende Konfiguration lässt beispielsweise die Elemente {{htmlelement("p")}} und {{htmlelement("div")}} sowie die Attribute `cite` und `onclick` zu.
Außerdem ersetzt sie {{htmlelement("b")}}-Elemente durch deren Inhalt. Auch dies ist eine Form der Zulassung, da der Elementinhalt nicht entfernt wird.

```js
const sanitizer = new Sanitizer({
  elements: ["p", "div"],
  attributes: ["cite", "onclick"],
  replaceWithChildrenElements: ["b"],
});
```

### Elemente zulassen

Zulässige Elemente können über die Eigenschaft [`elements`](/de/docs/Web/API/SanitizerConfig#elements) der [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Instanz angegeben werden, die an den `Sanitizer()`-Konstruktor (oder direkt an die Bereinigungsmethoden) übergeben wird.

Am einfachsten geben Sie ein Array mit Elementnamen an:

```js
const sanitizer = new Sanitizer({
  elements: ["div", "span"],
});
```

Sie können jedes zulässige Element aber auch als Objekt mit `name` und `namespace` angeben, wie unten gezeigt. `Sanitizer` leitet einen Namespace automatisch ab, sofern dies möglich ist.

```js
const sanitizer = new Sanitizer({
  elements: [
    {
      name: "div",
      namespace: "http://www.w3.org/1999/xhtml",
    },
    {
      name: "span",
      namespace: "http://www.w3.org/1999/xhtml",
    },
  ],
});
```

Sie können die Elemente auch mit [`Sanitizer.allowElement()`](/de/docs/Web/API/Sanitizer/allowElement) zu einem `Sanitizer` hinzufügen.
Hier fügen wir dieselben Elemente einer leeren Sanitizer-Konfiguration hinzu:

```js
const sanitizer = new Sanitizer({});
sanitizer.allowElement("div");
sanitizer.allowElement({
  name: "span",
  namespace: "http://www.w3.org/1999/xhtml",
});
```

### Globale Attribute zulassen

Um Attribute für jedes Element zuzulassen, für das sie gemäß der HTML-Spezifikation zulässig sind, können Sie die Eigenschaft [`attributes`](/de/docs/Web/API/SanitizerConfig#attributes_2) der [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) verwenden.

Am einfachsten geben Sie für die Eigenschaft `attributes` ein Array mit Attributnamen an:

```js
const sanitizer = new Sanitizer({
  attributes: ["cite", "onclick"],
});
```

Wie bei Elementen können Sie auch jedes Attribut mit den Eigenschaften `name` und `namespace` angeben:

```js
const sanitizer = new Sanitizer({
  attributes: [
    {
      name: "cite",
      namespace: null,
    },
    {
      name: "onclick",
      namespace: null,
    },
  ],
});
```

Sie können jedes zulässige Attribut auch mit der Methode [`Sanitizer.allowAttribute()`](/de/docs/Web/API/Sanitizer/allowAttribute) zu einem `Sanitizer` hinzufügen:

```js
const sanitizer = new Sanitizer({});
sanitizer.allowAttribute("cite");
sanitizer.allowAttribute("onclick");
```

### Attribute für ein bestimmtes Element zulassen oder entfernen

Sie können Attribute auch für ein bestimmtes Element zulassen oder entfernen.
Dies gehört zu einer Zulassungskonfiguration, da das Element in diesem Fall weiterhin eingefügt werden darf.

Um ein Attribut für ein Element zuzulassen, können Sie das Element als Objekt mit den Eigenschaften `name` und `attributes` angeben.
Die Eigenschaft [`attributes`](/de/docs/Web/API/SanitizerConfig#attributes) enthält ein Array der für das Element zulässigen Attribute.

Im Folgenden zeigen wir einen Sanitizer, der die Elemente {{htmlelement("div")}}, {{htmlelement("a")}} und {{htmlelement("span")}} zulässt. Für das Element {{htmlelement("a")}} sind zusätzlich die Attribute `href`, `rel`, `hreflang` und `type` zulässig.

```js
const sanitizer = new Sanitizer({
  elements: [
    "div",
    { name: "a", attributes: ["href", "rel", "hreflang", "type"] },
    "span",
  ],
});
```

Entsprechend können wir mit einem Elementobjekt und dessen Eigenschaft [`removeAttributes`](/de/docs/Web/API/SanitizerConfig#removeattributes) angeben, welche Attribute für ein Element nicht zulässig sind.
Der folgende Sanitizer würde beispielsweise das Attribut `type` von allen `<a>`-Elementen entfernen.

```js
const sanitizer = new Sanitizer({
  elements: ["div", { name: "a", removeAttributes: ["type"] }],
});
```

In beiden Fällen können Sie jedes Attribut auch als Objekt mit den Eigenschaften `name` und `namespace` angeben.
Sie können die Attributeigenschaften auch über dasselbe Elementobjekt festlegen, das an [`Sanitizer.allowElement()`](/de/docs/Web/API/Sanitizer/allowElement) übergeben wird.

Beachten Sie, dass sich das Verhalten von Attributen für einzelne Elemente bei einem `Sanitizer` mit einer Entfernungskonfiguration nicht festlegen lässt, da das dafür erforderliche Array `elements` fehlt.
Weitere Einschränkungen für Attribute einzelner Elemente werden unter [Gültige Konfigurationen](/de/docs/Web/API/SanitizerConfig#valid_configuration) beschrieben.

### Elemente durch ihre Kindelemente ersetzen

Sie können ein Array von Elementen angeben, die durch ihren Inhalt ersetzt werden sollen.
Dies wird am häufigsten verwendet, um Formatierungen von Elementen zu entfernen.

Der folgende Code verwendet beispielsweise die Eigenschaft [`replaceWithChildrenElements`](/de/docs/Web/API/SanitizerConfig#replacewithchildrenelements) der [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), um festzulegen, dass das Element {{htmlelement("b")}} ersetzt werden soll:

```js
const replaceBoldSanitizer = new Sanitizer({
  replaceWithChildrenElements: ["b"],
});

targetElement.setHTML("This <b>highlighting</b> isn't needed", {
  sanitizer: replaceBoldSanitizer,
});

// Log the result
console.log(targetElement.innerHTML); // This highlighting isn't needed
```

Wie bei Elementen und Attributen können Sie die zu ersetzenden Elemente auch mit einem Namespace angeben oder die Methode [`Sanitizer.replaceElementWithChildren()`](/de/docs/Web/API/Sanitizer/replaceElementWithChildren) verwenden:

```js
const sanitizer = new Sanitizer({});
sanitizer.replaceElementWithChildren("b");
sanitizer.replaceElementWithChildren({
  name: "i",
  namespace: "http://www.w3.org/1999/xhtml",
});
```

## Entfernungskonfigurationen

Sie können eine [Entfernungskonfiguration für den Sanitizer](/de/docs/Web/API/HTML_Sanitizer_API#allow_and_remove_configurations) erstellen, indem Sie die HTML-Elemente und -Attribute angeben, die bei Verwendung des Sanitizers aus der Eingabe entfernt werden sollen.
Alle anderen Elemente und Attribute sind laut Konfiguration zulässig. Sie können jedoch trotzdem entfernt werden, wenn Sie die Konfiguration mit einer sicheren Bereinigungsmethode verwenden.

> [!NOTE]
> Eine Sanitizer-Konfiguration kann Zulassungslisten oder Entfernungslisten enthalten, aber nicht beides.

Die folgende Konfiguration entfernt beispielsweise die Elemente {{htmlelement("script")}}, {{htmlelement("div")}} und {{htmlelement("span")}} sowie das Attribut `onclick`.

```js
const sanitizer = new Sanitizer({
  removeElements: ["script", "div", "span"],
  removeAttributes: ["onclick"],
});
```

Elemente anzugeben, die entfernt werden sollen, ist besonders nützlich, wenn Sie eine bestehende Konfiguration anpassen möchten.
Angenommen, wir verwenden den (sicheren) Standard-Sanitizer, möchten aber sicherstellen, dass auch bestimmte weitere Elemente entfernt werden:

```js
const sanitizer = new Sanitizer();
sanitizer.removeElement("div");
```

### Elemente entfernen

Mit der Eigenschaft [`removeElements`](/de/docs/Web/API/SanitizerConfig#removeelements) einer [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Instanz können Sie die zu entfernenden Elemente angeben.

Am einfachsten geben Sie ein Array mit Elementnamen an:

```js
const sanitizer = new Sanitizer({
  removeElements: ["div", "span"],
});
```

Wie beim [Zulassen von Elementen](#elemente_zulassen) können Sie jedes zu entfernende Element auch als Objekt mit `name` und `namespace` angeben.
Sie können die zu entfernenden Elemente auch über die `Sanitizer`-API konfigurieren, wie hier gezeigt:

```js
const sanitizer = new Sanitizer({});
sanitizer.removeElement("div");
sanitizer.removeElement({
  name: "span",
  namespace: "http://www.w3.org/1999/xhtml",
});
```

### Attribute entfernen

Mit der Eigenschaft [`removeElements`](/de/docs/Web/API/SanitizerConfig#removeelements) der [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) können Attribute angegeben werden, die global entfernt werden sollen.

Am einfachsten geben Sie für die Eigenschaft ein Array mit Elementnamen an:

```js
const sanitizer = new Sanitizer({
  removeAttributes: ["onclick", "lang"],
});
```

Sie können jedes Element auch als Objekt mit `name` und `namespace` angeben und mit [`Sanitizer.removeAttribute()`](/de/docs/Web/API/Sanitizer/removeAttribute) ein Attribut hinzufügen, das von allen Elementen entfernt werden soll.

```js
const sanitizer = new Sanitizer({});
sanitizer.removeAttribute("onclick");
sanitizer.removeAttribute("lang");
```

## Verarbeitungsanweisungen, Kommentare und Datenattribute

Mit der [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) können Sie über die Eigenschaften [`processingInstructions`](/de/docs/Web/API/SanitizerConfig#processingInstructions) und [`comments`](/de/docs/Web/API/SanitizerConfig#comments) festlegen, ob Verarbeitungsanweisungen und Kommentare aus eingefügten Inhalten herausgefiltert werden. Über die boolesche Eigenschaft [`dataAttributes`](/de/docs/Web/API/SanitizerConfig#dataattributes) können Sie festlegen, ob `data-`-Attribute zulässig sind, ohne sie zum Array `attributes` hinzufügen zu müssen.

Um Kommentare und alle `data-*`-Attribute zuzulassen, können Sie eine Konfiguration wie diese verwenden:

```js
const sanitizer = new Sanitizer({
  comments: true,
  dataAttributes: true,
});
```

Ebenso können Sie die Eigenschaften für Kommentare und Datenattribute bei einem bestehenden Sanitizer mit [`Sanitizer.setComments()`](/de/docs/Web/API/Sanitizer/setComments) und [`Sanitizer.setDataAttributes()`](/de/docs/Web/API/Sanitizer/setDataAttributes) festlegen:

```js
const sanitizer = new Sanitizer({});
sanitizer.setComments(true);
sanitizer.setDataAttributes(true);
```

## Sanitizer und SanitizerConfig im Vergleich

Allen Bereinigungsmethoden kann als Sanitizer-Konfiguration entweder eine [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Instanz übergeben werden.

Mit [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) können Sie kompakt mehrere Elemente oder Attribute angeben, die gleichzeitig zugelassen oder entfernt werden sollen.
Beim Ändern dieses Objekts ist möglicherweise Vorsicht geboten, damit es eine [gültige Konfiguration](/de/docs/Web/API/SanitizerConfig#valid_configuration) bleibt.

Das [`Sanitizer`](/de/docs/Web/API/Sanitizer)-Objekt ist ein Wrapper um [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) und bietet zusätzliche nützliche Funktionen:

- Der Standardkonstruktor erstellt eine Konfiguration, die alle XSS-sicheren Elemente und Attribute zulässt. Sie eignet sich daher gut als Ausgangspunkt für Sanitizer, die etwas mehr oder etwas weniger restriktiv sein sollen.
- Die Methoden von `Sanitizer` stellen sicher, dass die zugrunde liegende `SanitizerConfig` eine [gültige Konfiguration](/de/docs/Web/API/SanitizerConfig#valid_configuration) bleibt.
  Wenn Sie beispielsweise `allowElement()` aufrufen, um ein Element zuzulassen, wird dieses Element auch aus dem zugrunde liegenden Array `replaceWithChildrenElements` entfernt, sofern es dort vorhanden ist.
  Die Normalisierungen machen die Konfiguration effizienter.
- Mit der Methode [`Sanitizer.removeUnsafe()`](/de/docs/Web/API/Sanitizer/removeUnsafe) können alle im Hinblick auf XSS unsicheren Elemente und Attribute aus einer bestehenden Konfiguration entfernt werden.
- Sie können die Konfiguration exportieren, um genau zu sehen, welche Elemente und Attribute zugelassen und welche verworfen werden.

Beachten Sie: Wenn Sie die sicheren Bereinigungsmethoden verwenden können, müssen Sie möglicherweise überhaupt keine Sanitizer-Konfiguration definieren.

## Beispiele

Weitere Beispiele finden Sie auf der Seite zur [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) und bei den einzelnen Methoden der [`Sanitizer`](/de/docs/Web/API/Sanitizer)-Schnittstelle.

### Sanitizer-Demo

Dieses Beispiel zeigt, wie Sie einen Sanitizer mit den Methoden von [`Sanitizer`](/de/docs/Web/API/Sanitizer) aktualisieren können.
Das Ergebnis ist eine Demo-Oberfläche, auf der Sie Elemente und Attribute zu Zulassungs- und Entfernungslisten hinzufügen und ihre Auswirkungen sehen können, wenn der Sanitizer mit [`Element.setHTML()`](/de/docs/Web/API/Element/setHTML) und [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe) verwendet wird.

#### HTML

Zunächst definieren wir Schaltflächen, mit denen der Standard-Sanitizer beziehungsweise ein leerer Sanitizer neu erstellt werden kann.

```html
<div class="button-group">
  <button id="defaultSanitizerBtn">Default Sanitizer</button>
  <button id="emptySanitizerBtn">Empty Sanitizer</button>
</div>
```

Danach folgen {{htmlelement("select")}}-Elemente, über die Benutzer Elemente und Attribute auswählen können, die den Zulassungs- und Entfernungslisten hinzugefügt werden sollen.

```html
<div class="select-group">
  <label for="allowElementSelect">allowElement:</label>
  <select id="allowElementSelect">
    <option value="">--Choose element--</option>
    <option value="h1">h1</option>
    <option value="div">div</option>
    <option value="span">span</option>
    <option value="script">script</option>
    <option value="p">p</option>
    <option value="button">button</option>
    <option value="img">img</option>
  </select>

  <label for="removeElementSelect">removeElement:</label>
  <select id="removeElementSelect">
    <option value="">--Choose element--</option>
    <option value="h1">h1</option>
    <option value="div">div</option>
    <option value="span">span</option>
    <option value="script">script</option>
    <option value="p">p</option>
    <option value="button">button</option>
    <option value="img">img</option>
  </select>
</div>
<div class="select-group">
  <label for="allowAttributeSelect">allowAttribute:</label>
  <select id="allowAttributeSelect">
    <option value="">--Choose attribute--</option>
    <option value="class">class</option>
    <option value="autocapitalize">autocapitalize</option>
    <option value="hidden">hidden</option>
    <option value="lang">lang</option>
    <option value="title">title</option>
    <option value="onclick">onclick</option>
  </select>
  <label for="removeAttributeSelect">removeAttribute:</label>
  <select id="removeAttributeSelect">
    <option value="">--Choose attribute--</option>
    <option value="class">class</option>
    <option value="autocapitalize">autocapitalize</option>
    <option value="hidden">hidden</option>
    <option value="lang">lang</option>
    <option value="title">title</option>
    <option value="onclick">onclick</option>
  </select>
</div>
```

Anschließend fügen wir Schaltflächen hinzu, mit denen sich umschalten lässt, ob Kommentare und Datenattribute zugelassen oder entfernt werden.

```html
<div class="button-group">
  <button id="toggleCommentsBtn">Toggle comments</button>
  <button id="toggleDataAttributesBtn">Toggle data-attributes</button>
</div>
```

Die übrigen Elemente zeigen die zu parsende Zeichenfolge (bearbeitbar) und das Ergebnis an, wenn diese Zeichenfolge mit `setHTML()` beziehungsweise `setHMLUnsafe()` in ein Element eingefügt wird:

```html
<div>
  <p>Original string (Editable)</p>
  <pre contenteditable id="unmodified"></pre>
  <p>setHTML() (HTML as string)</p>
  <pre id="setHTML"></pre>
  <p>setHTMLUnsafe() (HTML as string)</p>
  <pre id="setHTMLUnsafe"></pre>
</div>
```

```html hidden
<pre id="log"></pre>
```

```css hidden
#log {
  height: 430px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

#### JavaScript

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.textContent = text;
}
```

Der Code prüft zunächst, ob die [`Sanitizer`](/de/docs/Web/API/Sanitizer)-Schnittstelle unterstützt wird.
Anschließend definiert er eine Zeichenfolge mit „unsicherem HTML“, die sowohl XSS-sichere als auch XSS-unsichere Elemente enthält, darunter {{htmlelement("script")}}.
Diese Zeichenfolge wird als Text in das erste Textfeld eingefügt.
Das Textfeld ist bearbeitbar, sodass Benutzer den Text später ändern können.

Anschließend holen wir die Elemente für die Textfelder `setHTML` und `setHTMLUnsafe`, in die wir das geparste HTML schreiben, und erstellen eine leere `Sanitizer`-Konfiguration.
Die Methode `applySanitizer()` wird mit dem neuen Sanitizer aufgerufen, um das Ergebnis der Bereinigung der ursprünglichen Zeichenfolge mit einer sicheren und einer unsicheren Methode zu protokollieren.

```js
if ("Sanitizer" in window) {
  // Define unsafe string of HTML
  const initialHTMLString =
    `<div id="mainDiv"><!-- HTML comment -->
    <p data-test="true">This is a paragraph. <button onclick="alert('You clicked the button!')">Click me</button></p>
    <p>Be <b>bold</b> and brave!</p>
    <script>alert(1)<` + "/script></div>";

  // Set unsafe string as a text node of first element
  const unmodifiedElement = document.querySelector("#unmodified");
  unmodifiedElement.innerText = initialHTMLString;
  unsafeHTMLString = unmodifiedElement.innerText;

  const setHTMLElement = document.querySelector("#setHTML");
  const setHTMLUnsafeElement = document.querySelector("#setHTMLUnsafe");
  // Create and apply default sanitizer when we start
  let sanitizer = new Sanitizer({});
  applySanitizer(sanitizer);
```

Die protokollierende Methode `applySanitizer()` ist unten dargestellt.
Sie liest den ursprünglichen Inhalt der „nicht vertrauenswürdigen Zeichenfolge“ aus dem ersten Textfeld und parst ihn mit den Methoden [`Element.setHTML()`](/de/docs/Web/API/Element/setHTML) und [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe) sowie dem übergebenen Argument `sanitizer` in die jeweiligen Textfelder.
In beiden Fällen wird das eingefügte HTML anschließend mit `innerHTML` aus dem Element gelesen und als `innerText` wieder in das Element geschrieben, damit es für Menschen lesbar ist.

Danach protokolliert der Code die aktuelle Sanitizer-Konfiguration, die er mit [`Sanitizer.get()`](/de/docs/Web/API/Sanitizer/get) abruft.

```js
function applySanitizer(sanitizer) {
  // Get string to parse into element
  unsafeHTMLString = unmodifiedElement.innerText;

  // Sanitize string using safe method and then display as text
  setHTMLElement.setHTML(unsafeHTMLString, { sanitizer });
  setHTMLElement.innerText = setHTMLElement.innerHTML;

  // Sanitize string using unsafe method and then display as text
  setHTMLUnsafeElement.setHTMLUnsafe(unsafeHTMLString, { sanitizer });
  setHTMLUnsafeElement.innerText = setHTMLUnsafeElement.innerHTML;

  // Display sanitizer configuration
  const sanitizerConfig = sanitizer.get();
  log(JSON.stringify(sanitizerConfig, null, 2));
}
```

Als Nächstes holen wir die Elemente für die einzelnen Schaltflächen und Auswahllisten.

```js
const defaultSanitizerBtn = document.querySelector("#defaultSanitizerBtn");
const emptySanitizerBtn = document.querySelector("#emptySanitizerBtn");
const allowElementSelect = document.querySelector("#allowElementSelect");
const removeElementSelect = document.querySelector("#removeElementSelect");
const allowAttributeSelect = document.querySelector("#allowAttributeSelect");
const removeAttributeSelect = document.querySelector("#removeAttributeSelect");

const toggleCommentsBtn = document.querySelector("#toggleCommentsBtn");
const toggleDataAttributesBtn = document.querySelector(
  "#toggleDataAttributesBtn",
);
```

Die Handler für die ersten beiden Schaltflächen erstellen den Standard-Sanitizer beziehungsweise einen leeren Sanitizer.
Die zuvor gezeigte Methode `applySanitizer()` wird verwendet, um den Sanitizer auszuführen und die protokollierten Ergebnisse zu aktualisieren.

```js
defaultSanitizerBtn.addEventListener("click", () => {
  sanitizer = new Sanitizer();
  applySanitizer(sanitizer);
});

emptySanitizerBtn.addEventListener("click", () => {
  sanitizer = new Sanitizer({});
  applySanitizer(sanitizer);
});
```

Als Nächstes sehen Sie die Handler für die Auswahllisten.
Sobald ein neues Element oder Attribut ausgewählt wird, rufen sie die zugehörige Sanitizer-Methode für den aktuellen Sanitizer auf.
Der Listener für `allowElementSelect` ruft beispielsweise [`Sanitizer.allowElement()`](/de/docs/Web/API/Sanitizer/allowElement) auf, um das ausgewählte Element zu den zulässigen Elementen hinzuzufügen.
In jedem Fall protokolliert `applySanitizer()` die Ergebnisse mit dem aktuellen Sanitizer.

```js
allowElementSelect.addEventListener("change", (event) => {
  if (event.target.value !== "") {
    sanitizer.allowElement(event.target.value);
    applySanitizer(sanitizer);
  }
});
removeElementSelect.addEventListener("change", (event) => {
  if (event.target.value !== "") {
    sanitizer.removeElement(event.target.value);
    applySanitizer(sanitizer);
  }
});
allowAttributeSelect.addEventListener("change", (event) => {
  if (event.target.value !== "") {
    sanitizer.allowAttribute(event.target.value);
    applySanitizer(sanitizer);
  }
});
removeAttributeSelect.addEventListener("change", (event) => {
  if (event.target.value !== "") {
    sanitizer.removeAttribute(event.target.value);
    applySanitizer(sanitizer);
  }
});
```

Die Handler für die letzten beiden Schaltflächen sind unten dargestellt.
Sie schalten die Werte der Variablen `dataAttributesActive` und `commentsActive` um und verwenden diese Werte anschließend in [`Sanitizer.setComments()`](/de/docs/Web/API/Sanitizer/setComments) und [`Sanitizer.setDataAttributes()`](/de/docs/Web/API/Sanitizer/setDataAttributes).
Beachten Sie, dass der erste Klick auf die Schaltfläche möglicherweise keine Wirkung hat, wenn Kommentare anfangs deaktiviert sind!

```js
let dataAttributesActive = true;
let commentsActive = true;

toggleCommentsBtn.addEventListener("click", () => {
  commentsActive = !commentsActive;
  sanitizer.setComments(commentsActive);
  applySanitizer(sanitizer);
});

toggleDataAttributesBtn.addEventListener("click", () => {
  dataAttributesActive = !dataAttributesActive;
  sanitizer.setDataAttributes(dataAttributesActive);
  applySanitizer(sanitizer);
});


} else {
  log("The HTML Sanitizer API is NOT supported in this browser.");
  // Provide fallback or alternative behavior
}
```

#### Ergebnisse

Das Ergebnis ist unten zu sehen.
Wählen Sie die oberen Schaltflächen, um einen neuen Standard-Sanitizer beziehungsweise einen leeren Sanitizer festzulegen.
Anschließend können Sie über die Auswahllisten Elemente und Attribute zu den jeweiligen Zulassungs- und Entfernungslisten des Sanitizers hinzufügen. Mit den anderen Schaltflächen können Sie Kommentare ein- und ausschalten.
Die aktuelle Sanitizer-Konfiguration wird protokolliert.
Der Text im oberen Textfeld wird mit der aktuellen Sanitizer-Konfiguration bereinigt und mit `setHTML()` und `setHTMLUnsafe()` geparst.

{{EmbedLiveSample("Sanitizer demo","100","650px")}}

Beachten Sie, dass Elemente und Attribute beim Hinzufügen zu Zulassungslisten aus den Entfernungslisten entfernt werden und umgekehrt.
Außerdem können Sie Elemente im Sanitizer zulassen, die mit den unsicheren Methoden eingefügt werden, nicht jedoch mit den sicheren Methoden.
