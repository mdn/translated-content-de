---
title: "ShadowRoot: Methode setHTML()"
short-title: setHTML()
slug: Web/API/ShadowRoot/setHTML
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("HTML Sanitizer API")}}

Die Methode **`setHTML()`** der Schnittstelle [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment), das anschließend den vorhandenen Baum im Shadow DOM ersetzt.

Sofern unterstützt, wird sie als direkter Ersatz für [`ShadowRoot.innerHTML`](/de/docs/Web/API/ShadowRoot/innerHTML) empfohlen, wenn ein von Benutzern bereitgestellter HTML-String gesetzt wird.

## Syntax

```js-nolint
setHTML(input)
setHTML(input, options)
```

### Parameter

- `input`
  - : Ein String, der das HTML definiert, das bereinigt und in die Shadow Root eingefügt werden soll.
- `options` {{optional_inline}}
  - : Ein Optionsobjekt mit dem folgenden optionalen Parameter:
    - `sanitizer`
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Elemente der Eingabe zugelassen oder entfernt werden, oder der String `"default"` für die [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).
        Die Methode entfernt alle XSS-unsicheren Elemente und Attribute, selbst wenn der Sanitizer sie zulässt.
        Wenn der Parameter nicht angegeben wird, kommt die Standardkonfiguration von `Sanitizer` zum Einsatz.

        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist es voraussichtlich effizienter, einen `Sanitizer` zu verwenden und ihn bei Bedarf anzupassen.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}}
  - : Wird ausgelöst, wenn an `options.sanitizer` einer der folgenden Werte übergeben wird:
    - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
      Ein Beispiel ist eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
    - Ein String mit einem anderen Wert als `"default"`.
    - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- noch ein [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt oder ein String ist.

## Beschreibung

**`setHTML()`** ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und ersetzt damit den vorhandenen Baum im Shadow DOM.

Sie verwendet dieselbe Bereinigungslogik wie alle anderen [XSS-sicheren Methoden zum Setzen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Verwenden Sie `setHTML()` anstelle von [`ShadowRoot.innerHTML`](/de/docs/Web/API/ShadowRoot/innerHTML), um nicht vertrauenswürdige HTML-Strings in das Shadow DOM einzufügen.
Verwenden Sie die Methode auch anstelle von [`ShadowRoot.setHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/setHTMLUnsafe), sofern es nicht ausdrücklich erforderlich ist, unsichere Elemente und Attribute zuzulassen.

## Beispiele

Diese Beispiele zeigen einige Möglichkeiten, `setHTML()` zum Bereinigen und Einfügen eines HTML-Strings zu verwenden.

### Grundlegende Verwendung

Dieses Beispiel zeigt einige Möglichkeiten, `setHTML()` zum Bereinigen und Einfügen eines HTML-Strings zu verwenden.

Zunächst erstellen wir die [`ShadowRoot`](/de/docs/Web/API/ShadowRoot), die wir verwenden möchten.
Sie ließe sich programmatisch mit [`Element.attachShadow()`](/de/docs/Web/API/Element/attachShadow) erstellen; für dieses Beispiel erstellen wir sie jedoch deklarativ.

```html
<div id="host">
  <template shadowrootmode="open">
    <span>A span element in the shadow DOM</span>
  </template>
</div>
```

Über das Element `#host` können wir wie folgt auf die Shadow Root zugreifen:

```js
const shadow = document.querySelector("#host").shadowRoot;
```

Der folgende Code zeigt, wie Sie `setHTML()` mit einem String und verschiedenen Sanitizern aufrufen, um das HTML zu filtern und in die Shadow Root einzufügen.

```js
// Define unsanitized string of HTML
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";

// setHTML() with default sanitizer
shadow.setHTML(unsanitizedString);

// Define custom Sanitizer and use in setHTML()
// This allows only elements: <div>, <p>, <span> (<script> is unsafe and will be removed)
const sanitizer1 = new Sanitizer({ elements: ["div", "p", "span", "script"] });
shadow.setHTML(unsanitizedString, { sanitizer: sanitizer1 });

// Define custom SanitizerConfig within setHTML()
// This removes elements <div>, <p>, <span>, <script>, and any other unsafe elements/attributes
shadow.setHTML(unsanitizedString, {
  sanitizer: { removeElements: ["div", "p", "span", "script"] },
});
```

### Interaktives Beispiel zu `setHTML()`

Dieses Beispiel demonstriert die Methode interaktiv mit verschiedenen Sanitizern.
Der Code definiert Schaltflächen, auf die Sie klicken können, um einen HTML-String mit dem Standard-Sanitizer beziehungsweise einem benutzerdefinierten Sanitizer zu bereinigen und einzufügen.
Der ursprüngliche String und das bereinigte HTML werden protokolliert, sodass Sie die Ergebnisse jeweils prüfen können.

#### HTML

Das HTML definiert zwei {{htmlelement("button")}}-Elemente zum Anwenden verschiedener Sanitizer, eine weitere Schaltfläche zum Zurücksetzen des Beispiels und ein {{htmlelement("div")}}-Element, das die deklarative Shadow Root enthält.

```html
<button id="buttonDefault" type="button">Default</button>
<button id="buttonAllowScript" type="button">allowScript</button>
<button id="reload" type="button">Reload</button>

<div id="host">
  <template shadowrootmode="open">
    <span>I am in the shadow DOM </span>
  </template>
</div>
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

Zunächst definieren wir den Handler für die Schaltfläche zum Neuladen.

```js
const reload = document.querySelector("#reload");
reload.addEventListener("click", () => document.location.reload());
```

Anschließend definieren wir den String, der bereinigt werden soll und in allen Fällen gleich bleibt.
Er enthält das Element {{htmlelement("script")}} und den `onclick`-Handler, die beide als XSS-unsicher gelten.
Außerdem erhalten wir die Variable `shadow`, über die wir auf die Shadow Root zugreifen.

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

const shadow = document.querySelector("#host").shadowRoot;
```

Als Nächstes definieren wir den Click-Handler für die Schaltfläche, die den Inhalt der Shadow Root mit dem Standard-Sanitizer setzt.
Dieser sollte alle unsicheren Bestandteile entfernen, bevor der HTML-String eingefügt wird.
Welche Elemente genau entfernt werden, sehen Sie in den [Beispielen zum Konstruktor `Sanitizer()`](/de/docs/Web/API/Sanitizer/Sanitizer#creating_the_default_sanitizer).

```js
const defaultSanitizerButton = document.querySelector("#buttonDefault");
defaultSanitizerButton.addEventListener("click", () => {
  // Set the content of the element using the default sanitizer
  shadow.setHTML(unsanitizedString);

  // Log HTML before sanitization and after being injected
  logElement.textContent =
    "Default sanitizer: remove script element, onclick attribute, data- attribute\n\n";
  log(`\nunsanitized: ${unsanitizedString}`);
  log(`\n\nsanitized: ${shadow.innerHTML}`);
});
```

Der nächste Click-Handler setzt das Ziel-HTML mit einem benutzerdefinierten Sanitizer, der nur die Elemente {{htmlelement("div")}}, {{htmlelement("p")}} und {{htmlelement("script")}} zulässt.
Da wir die Methode `setHTML` verwenden, wird auch `<script>` entfernt!

```js
const allowScriptButton = document.querySelector("#buttonAllowScript");
allowScriptButton.addEventListener("click", () => {
  // Set the content of the element using a custom sanitizer
  const sanitizer1 = new Sanitizer({
    elements: ["div", "p", "script"],
  });
  shadow.setHTML(unsanitizedString, { sanitizer: sanitizer1 });

  // Log HTML before sanitization and after being injected
  logElement.textContent =
    "Sanitizer: {elements: ['div', 'p', 'script']}\n Script removed even though allowed\n";
  log(`\nunsanitized: ${unsanitizedString}`);
  log(`\n\nsanitized: ${shadow.innerHTML}`);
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

Da wir eine sichere Bereinigungsmethode verwenden, werden in beiden Fällen das Element `<script>` und der `onclick`-Handler entfernt, selbst wenn der Sanitizer sie ausdrücklich zulässt.
Während das `data-`-Attribut beim Standard-Sanitizer entfernt wird, ist es dagegen zulässig, wenn wir einen Sanitizer übergeben.

{{EmbedLiveSample("setHTML() live example","100","450px")}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`ShadowRoot.setHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/setHTMLUnsafe)
- [`Element.setHTML()`](/de/docs/Web/API/Element/setHTML) und [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
