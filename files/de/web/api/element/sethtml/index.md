---
title: "Element: Methode setHTML()"
short-title: setHTML()
slug: Web/API/Element/setHTML
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("HTML Sanitizer API")}}

Die Methode **`setHTML()`** des Interfaces [`Element`](/de/docs/Web/API/Element) ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt einen HTML-String mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt dieses als Teilbaum des Elements in das DOM ein.

Wenn die Methode unterstützt wird, empfiehlt sie sich als direkter Ersatz für [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML), wenn ein von Benutzern bereitgestellter HTML-String gesetzt wird.

## Syntax

```js-nolint
setHTML(input)
setHTML(input, options)
```

### Parameter

- `input`
  - : Ein String mit HTML, das bereinigt und in das Element eingefügt werden soll.
- `options` {{optional_inline}}
  - : Ein Optionsobjekt mit den folgenden optionalen Parametern:
    - `sanitizer`
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Bestandteile der Eingabe entfernt werden, oder der String `"default"` für die [Standard-Sanitizer-Konfiguration](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).

        Wenn diese Option nicht angegeben wird, kommt die Standard-Sanitizer-Konfiguration zum Einsatz.
        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist ein `Sanitizer` wahrscheinlich effizienter als eine `SanitizerConfig`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}}
  - : Wird ausgelöst, wenn für `options.sanitizer` einer der folgenden Werte übergeben wird:
    - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
      Ein Beispiel ist eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
    - Ein String, dessen Wert nicht `"default"` ist.
    - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)-Objekt noch ein [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt noch ein String ist.

## Beschreibung

**`setHTML()`** ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt einen HTML-String mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt dieses als Teilbaum des Elements in das DOM ein.

Sie verwendet dieselbe Bereinigungslogik wie alle anderen [XSS-sicheren Methoden zum Setzen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Bei {{HTMLElement("template")}}-Elementen wird das HTML in den Inhalt des Templates (das `DocumentFragment`) eingefügt, statt als direkte Kindelemente.

Zum Einfügen nicht vertrauenswürdiger HTML-Strings in ein Element sollten Sie `setHTML()` statt [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) verwenden.
Auch [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe) sollten Sie durch `setHTML()` ersetzen, sofern Sie nicht ausdrücklich unsichere Elemente und Attribute zulassen müssen.

## Beispiele

Diese Beispiele zeigen einige Möglichkeiten, mit `setHTML()` einen HTML-String zu bereinigen und einzufügen.

### Grundlegende Verwendung mit dem Standard-Sanitizer

Verwendung des Standard-Sanitizers:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.setHTML(unsanitizedString);
// Result is that the element is set to the sanitized string:
// <p><i>abc</i> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers

Verwendung eines benutzerdefinierten `Sanitizer`, der nur die Elemente {{htmlelement("div")}}, {{htmlelement("p")}}, {{htmlelement("button")}} und {{htmlelement("script")}} zulässt. Beachten Sie, dass {{htmlelement("script")}} in Bezug auf XSS unsicher ist und daher trotzdem entfernt wird:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

const mySanitizer = new Sanitizer({
  elements: ["div", "p", "button", "script"],
});
target.setHTML(unsanitizedString, { sanitizer: mySanitizer });
// Result is that the element is set to the sanitized string:
// <p> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers mit `removeElements`

Verwendung einer benutzerdefinierten `SanitizerConfig`, die nur das Element {{htmlelement("i")}} entfernt – zusätzlich zu anderen XSS-unsicheren Elementen und Attributen, die diese Methode immer entfernt.

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.setHTML(unsanitizedString, {
  sanitizer: { removeElements: ["i"] },
});
// Result is that the element is set to sanitized string:
// <p> def</p>
```

### Interaktives Beispiel für `setHTML()`

Dieses Beispiel demonstriert die Methode bei Aufrufen mit unterschiedlichen Sanitizern.
Der Code definiert Schaltflächen, auf die Sie klicken können, um einen HTML-String entweder mit dem Standard-Sanitizer oder mit einem benutzerdefinierten Sanitizer zu bereinigen und einzufügen.
Der ursprüngliche String und das bereinigte HTML werden protokolliert, damit Sie die Ergebnisse jeweils prüfen können.

#### HTML

Das HTML definiert zwei {{htmlelement("button")}}-Elemente zum Anwenden unterschiedlicher Sanitizer, eine weitere Schaltfläche zum Zurücksetzen des Beispiels und ein {{htmlelement("div")}}-Element, in das der String eingefügt wird.

```html
<button id="buttonDefault" type="button">Default</button>
<button id="buttonAllowScript" type="button">allowScript</button>

<button id="reload" type="button">Reload</button>
<div id="target">Original content of target element</div>
```

```html hidden
<pre id="log"></pre>
```

```css hidden
#log {
  height: 320px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
  margin: 5px;
}
```

#### JavaScript

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.textContent += text;
}
```

```js hidden
if ("Sanitizer" in window) {
```

Zuerst definieren wir den zu bereinigenden String, der in allen Fällen gleich bleibt.
Er enthält das Element {{htmlelement("script")}} und den `onclick`-Handler. Beide gelten in Bezug auf XSS als unsicher.
Außerdem definieren wir den Handler für die Schaltfläche zum Neuladen.

```js
// Define unsafe string of HTML
const unsanitizedString = `
  <div>
    <p>Paragraph to inject into shadow DOM.
      <button onclick="alert('You clicked the button!')">Click me</button>
    </p>
    <script src="path/to/a/module.js" type="module"><\/script>
    <p data-id="123">Para with <code>data-</code> attribute</p>
  </div>
`;

const reload = document.querySelector("#reload");
reload.addEventListener("click", () => document.location.reload());
```

Als Nächstes definieren wir den Klick-Handler für die Schaltfläche, die das HTML mit dem Standard-Sanitizer setzt.
Dieser sollte alle unsicheren Bestandteile entfernen, bevor der HTML-String eingefügt wird.
Welche Elemente genau entfernt werden, sehen Sie in den [Beispielen zum `Sanitizer()`-Konstruktor](/de/docs/Web/API/Sanitizer/Sanitizer#creating_the_default_sanitizer).

```js
const defaultSanitizerButton = document.querySelector("#buttonDefault");
defaultSanitizerButton.addEventListener("click", () => {
  // Set the content of the element using the default sanitizer
  target.setHTML(unsanitizedString);

  // Log HTML before sanitization and after being injected
  logElement.textContent =
    "Default sanitizer: remove script element, onclick attribute, data- attribute\n\n";
  log(`\nunsanitized: ${unsanitizedString}`);
  log(`\n\nsanitized: ${target.innerHTML}`);
});
```

Der nächste Klick-Handler setzt das HTML des Zielelements mit einem benutzerdefinierten Sanitizer, der nur die Elemente {{htmlelement("div")}}, {{htmlelement("p")}} und {{htmlelement("script")}} zulässt.
Da wir die Methode `setHTML` verwenden, wird auch `<script>` entfernt!

```js
const allowScriptButton = document.querySelector("#buttonAllowScript");
allowScriptButton.addEventListener("click", () => {
  // Set the content of the element using a custom sanitizer
  const sanitizer1 = new Sanitizer({
    elements: ["div", "p", "script"],
  });
  target.setHTML(unsanitizedString, { sanitizer: sanitizer1 });

  // Log HTML before sanitization and after being injected
  logElement.textContent =
    "Sanitizer: {elements: ['div', 'p', 'script']}\n Script removed even though allowed\n";
  log(`\nunsanitized: ${unsanitizedString}`);
  log(`\n\nsanitized: ${target.innerHTML}`);
});
```

```js hidden
} else {
  log("The HTML Sanitizer API is NOT supported in this browser.");
  // Provide fallback or alternative behavior
}
```

#### Ergebnisse

Klicken Sie auf die Schaltflächen „Default“ und „allowScript“, um die Auswirkungen des Standard-Sanitizers beziehungsweise des benutzerdefinierten Sanitizers zu sehen.

Da wir eine sichere Bereinigungsmethode verwenden, werden in beiden Fällen das Element `<script>` und der `onclick`-Handler entfernt – selbst wenn der Sanitizer sie ausdrücklich zulässt.
Das Attribut `data-` wird hingegen vom Standard-Sanitizer entfernt, bleibt aber erhalten, wenn wir einen Sanitizer übergeben.

{{EmbedLiveSample("setHTML() live example","100","450px")}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe)
- [`ShadowRoot.setHTML()`](/de/docs/Web/API/ShadowRoot/setHTML) und [`ShadowRoot.setHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/setHTMLUnsafe)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
