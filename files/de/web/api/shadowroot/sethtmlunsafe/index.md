---
title: "ShadowRoot: Methode setHTMLUnsafe()"
short-title: setHTMLUnsafe()
slug: Web/API/ShadowRoot/setHTMLUnsafe
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("Shadow DOM")}}

> [!WARNING]
> Diese Methode verarbeitet ihre Eingabe als HTML und schreibt das Ergebnis in das DOM.
> APIs dieser Art gelten als [Injection Sinks](/de/docs/Web/API/Trusted_Types_API#concepts_and_usage) und können ein Einfallstor für [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) sein, wenn die Eingabe ursprünglich von einem Angreifer stammt.
>
> Sie können dieses Risiko verringern, indem Sie stets `TrustedHTML`-Objekte statt Zeichenfolgen übergeben und [Trusted Types erzwingen](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types).
> Weitere Informationen finden Sie unter [Sicherheitsaspekte der unsicheren Methoden](/de/docs/Web/API/HTML_Sanitizer_API#security_considerations_of_the_unsafe_methods).

> [!NOTE]
> Statt dieser Methode sollte nach Möglichkeit fast immer [`ShadowRoot.setHTML()`](/de/docs/Web/API/ShadowRoot/setHTML) verwendet werden, da diese Methode stets [XSS-sicher](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods) ist.

Die Methode **`setHTMLUnsafe()`** der Schnittstelle [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) kann HTML-Eingaben in ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) umwandeln, dabei optional unerwünschte Elemente und Attribute herausfiltern und anschließend den bestehenden Baum im Shadow DOM durch das Ergebnis ersetzen.

## Syntax

```js-nolint
setHTMLUnsafe(input)
setHTMLUnsafe(input, options)
```

### Parameter

- `input`
  - : Eine [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Instanz oder eine Zeichenfolge mit dem zu verarbeitenden HTML.
- `options` {{optional_inline}}
  - : Ein Optionsobjekt mit den folgenden optionalen Parametern:
    - `sanitizer` {{optional_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Elemente, Attribute, Kommentare und Verarbeitungsanweisungen der Eingabe zugelassen oder entfernt werden.
        Es kann auch die Zeichenfolge `"default"` sein. Dadurch wird ein `Sanitizer` mit der (XSS-sicheren) [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration) angewendet.
        Wenn dieser Parameter nicht angegeben wird, wird kein Sanitizer verwendet.

        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist es voraussichtlich effizienter, einen `Sanitizer` zu verwenden und ihn bei Bedarf anzupassen.
    - `runScripts` {{optional_inline}} {{experimental_inline}}
      - : Ein boolescher Wert, der angibt, ob Skripte im neu eingefügten HTML nach dem Einfügen ausgeführt werden sollen. Der Standardwert ist `false`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}}
  - : Wird in folgenden Fällen ausgelöst:
    - An `input` wird eine Zeichenfolge übergeben, obwohl [Trusted Types](/de/docs/Web/API/Trusted_Types_API) [durch eine CSP erzwungen werden](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types) und keine Standardrichtlinie definiert ist.
    - An `options.sanitizer` wird Folgendes übergeben:
      - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
        Ein Beispiel ist eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
      - Eine Zeichenfolge, deren Wert nicht `"default"` ist.
      - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer) noch eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) noch eine Zeichenfolge ist.
    - `options.runScripts` ist `true` oder `options.sanitizer` ist angegeben, während Trusted Types erzwungen werden und keine Standardrichtlinie `createParserOptions` definiert – selbst wenn die Eingabe ein `TrustedHTML` ist. (Die Übergabe eines `TrustedHTMLParserOptions`-Objekts als `options` vermeidet dies.)

## Beschreibung

Die Methode **`setHTMLUnsafe()`** kann eine HTML-Zeichenfolge verarbeiten, dabei optional unerwünschte Elemente und Attribute herausfiltern und das bestehende Shadow DOM durch das Ergebnis ersetzen.

Anders als bei [`ShadowRoot.innerHTML`](/de/docs/Web/API/ShadowRoot/innerHTML) werden [deklarative Shadow Roots](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) in der Eingabe in das DOM übernommen.
Wenn die HTML-Zeichenfolge mehr als einen [deklarativen Shadow Root](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) für einen bestimmten Shadow Host definiert, wird nur der erste [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) erstellt. Nachfolgende Deklarationen werden als `<template>`-Elemente innerhalb dieses Shadow Roots verarbeitet.

### Sicherheitsaspekte

Der Namenszusatz „Unsafe“ weist darauf hin, dass die Methode nicht die Entfernung aller HTML-Elemente und Attribute erzwingt, die hinsichtlich XSS unsicher sind. Daraus ergeben sich zusätzliche Sicherheitsaspekte, die in den Abschnitten [„Sicherheitsaspekte der unsicheren Methoden“](/de/docs/Web/API/HTML_Sanitizer_API#security_considerations_of_the_unsafe_methods) und [„Wann sollten die unsicheren Methoden verwendet werden?“](/de/docs/Web/API/HTML_Sanitizer_API#when_should_the_unsafe_methods_be_used) der Sanitizer-API beschrieben werden.

## Beispiele

### `setHTMLUnsafe()` mit Trusted Types

Um das XSS-Risiko zu verringern, erstellen wir zunächst aus der HTML-Zeichenfolge ein `TrustedHTML`-Objekt und übergeben dieses dann an `setHTMLUnsafe()`.
Da Trusted Types noch nicht von allen Browsern unterstützt werden, definieren wir das [Trusted Types Tinyfill](/de/docs/Web/API/Trusted_Types_API#trusted_types_tinyfill).
Es dient als transparenter Ersatz für die Trusted Types JavaScript-API:

```js
if (typeof trustedTypes === "undefined")
  trustedTypes = { createPolicy: (n, rules) => rules };
```

Als Nächstes erstellen wir eine [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy), die eine [`createHTML()`](/de/docs/Web/API/TrustedTypePolicy/createHTML)-Funktion definiert, um eine Eingabezeichenfolge in [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Instanzen umzuwandeln.
Implementierungen von `createHTML()` verwenden dazu häufig eine Bibliothek wie [DOMPurify](https://github.com/cure53/DOMPurify), um die Eingabe wie unten gezeigt zu bereinigen:

```js
const policy = trustedTypes.createPolicy("my-policy", {
  createHTML: (input) => DOMPurify.sanitize(input),
});
```

Anschließend verwenden wir dieses `policy`-Objekt, um aus der potenziell unsicheren Eingabezeichenfolge ein `TrustedHTML`-Objekt zu erstellen:

```js
// The potentially malicious string
const untrustedString = "abc <script>alert(1)<" + "/script> def";
// Create a TrustedHTML instance using the policy
const trustedHTML = policy.createHTML(untrustedString);
```

Mit `trustedHTML` können wir nun `setHTMLUnsafe()` verwenden.
Zuerst erstellen wir den [`ShadowRoot`](/de/docs/Web/API/ShadowRoot), den wir bearbeiten möchten.
Er könnte programmatisch mit [`Element.attachShadow()`](/de/docs/Web/API/Element/attachShadow) erstellt werden; für dieses Beispiel erstellen wir ihn jedoch deklarativ.

```html
<div id="host">
  <template shadowrootmode="open">
    <span>A span element in the shadow DOM</span>
  </template>
</div>
```

Anschließend greifen wir über das Element `#host` auf den Shadow Root zu und rufen `setHTMLUnsafe()` auf.
Da die Eingabe bereits durch die Umwandlungsfunktion verarbeitet wurde, übergeben wir der Methode keinen Sanitizer.

```js
const shadow = document.querySelector("#host").shadowRoot;
// setHTMLUnsafe() with no sanitizer (no filtering)
shadow.setHTMLUnsafe(trustedHTML);
```

### `setHTMLUnsafe()` ohne Trusted Types verwenden

Dieses Beispiel zeigt die Verwendung ohne Trusted Types. Deshalb übergeben wir Argumente für einen Sanitizer.

Der Code erstellt zunächst eine nicht vertrauenswürdige Zeichenfolge und zeigt mehrere Möglichkeiten, der Methode einen Sanitizer zu übergeben.

```js
// The potentially malicious string
const untrustedString = "abc <script>alert(1)<" + "/script> def";

// Get the shadow root element
const shadow = document.querySelector("#host").shadowRoot;

// Define custom Sanitizer and use in setHTMLUnsafe()
// This allows only elements: div, p, button, script
const sanitizer1 = new Sanitizer({
  elements: ["div", "p", "button", "script"],
});
shadow.setHTMLUnsafe(untrustedString, { sanitizer: sanitizer1 });

// Define custom SanitizerConfig within setHTMLUnsafe()
// Removes the <script> element but allows other potentially unsafe elements and attributes.
shadow.setHTMLUnsafe(untrustedString, {
  sanitizer: { removeElements: ["script"] },
});
```

### Interaktives Beispiel für `setHTMLUnsafe()`

Dieses interaktive Beispiel zeigt die Methode bei Aufrufen mit unterschiedlichen Sanitizern.
Der Code definiert Schaltflächen, mit denen Sie eine HTML-Zeichenfolge einfügen können.
Eine Schaltfläche fügt das HTML ohne Bereinigung ein. Die zweite verwendet einen benutzerdefinierten Sanitizer, der `<script>`-Elemente zulässt, andere unsichere Bestandteile jedoch nicht.
Die ursprüngliche Zeichenfolge und das eingefügte HTML werden protokolliert, damit Sie die Ergebnisse in beiden Fällen untersuchen können.

> [!NOTE]
> Da wir zeigen möchten, wie das Sanitizer-Argument verwendet wird, fügt der folgende Code eine Zeichenfolge statt eines Trusted Type ein.
> In Produktivcode sollten Sie dies nicht tun.

#### HTML

Das HTML definiert zwei {{htmlelement("button")}}-Elemente, mit denen das HTML ohne Sanitizer beziehungsweise mit einem benutzerdefinierten Sanitizer eingefügt wird, eine weitere Schaltfläche zum Zurücksetzen des Beispiels und ein {{htmlelement("div")}}, das den deklarativen Shadow Root enthält.

```html
<button id="buttonNoSanitizer" type="button">None</button>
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

Zuerst definieren wir den Handler für die Schaltfläche zum Zurücksetzen.

```js
const reload = document.querySelector("#reload");
reload.addEventListener("click", () => document.location.reload());
```

Dann definieren wir die Eingabezeichenfolge, die in den Shadow Root eingefügt wird und in allen Fällen gleich ist.
Sie enthält das {{htmlelement("script")}}-Element und den `onclick`-Handler, die beide hinsichtlich XSS als unsicher gelten.
Außerdem weisen wir der Variablen `shadow` eine Referenz auf den Shadow Root zu.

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

Als Nächstes definieren wir den Klick-Handler für die Schaltfläche, die den Shadow Root mit `setHTMLUnsafe()` setzt, ohne einen Sanitizer zu übergeben.
Da kein Sanitizer verwendet wird, erwarten wir, dass das eingefügte HTML mit der Eingabezeichenfolge übereinstimmt.

```js
const buttonNoSanitizer = document.querySelector("#buttonNoSanitizer");
buttonNoSanitizer.addEventListener("click", () => {
  // Set the content of the element with no sanitizer
  shadow.setHTMLUnsafe(unsanitizedString);

  // Log HTML before sanitization and after being injected
  logElement.textContent = "No sanitizer\n\n";
  log(`\nunsanitized: ${unsanitizedString}`);
  log(`\n\nsanitized: ${shadow.innerHTML}`);
});
```

Der nächste Klick-Handler setzt das Ziel-HTML mit einem benutzerdefinierten Sanitizer, der nur {{htmlelement("div")}}-, {{htmlelement("p")}}- und {{htmlelement("script")}}-Elemente zulässt.

```js
const allowScriptButton = document.querySelector("#buttonAllowScript");
allowScriptButton.addEventListener("click", () => {
  // Set the content of the element using a custom sanitizer
  const sanitizer1 = new Sanitizer({
    elements: ["div", "p", "script"],
  });
  shadow.setHTMLUnsafe(unsanitizedString, { sanitizer: sanitizer1 });

  // Log HTML before sanitization and after being injected
  logElement.textContent = "Sanitizer: {elements: ['div', 'p', 'script']}\n";
  log(`\n\nunsanitized: ${unsanitizedString}`);
  log(`\nsanitized: ${shadow.innerHTML}`);
});
```

```js hidden
} else {
  log("The HTML Sanitizer API is NOT supported in this browser.");
  // Provide fallback or alternative behavior
}
```

#### Ergebnisse

Klicken Sie auf die Schaltflächen „None“ und „allowScript“, um die Auswirkungen ohne Sanitizer beziehungsweise mit einem benutzerdefinierten Sanitizer zu sehen.

Wenn Sie auf „None“ klicken, sollten Eingabe und Ausgabe übereinstimmen, da kein Sanitizer angewendet wird.
Wenn Sie auf „allowScript“ klicken, bleibt das `<script>`-Element erhalten, das `<button>`-Element wird jedoch entfernt.
Mit diesem Ansatz können Sie sicheres HTML erzeugen, sind dazu aber nicht gezwungen.

{{EmbedLiveSample("setHTMLUnsafe() live example","100","450px")}}

### `setHTMLUnsafe()` mit `runScripts` verwenden

Dieses Beispiel zeigt, wie mit der Option `runScripts` die Ausführung von Skripten zugelassen wird. Verwenden Sie diese Möglichkeit mit Bedacht.

```js
// HTML from a trusted source
const htmlString = "<script src='example.js'></script><p>Other content</p>";

// Get the shadow root element
const shadow = document.querySelector("#host").shadowRoot;

// No sanitizer is passed, so the <script> element is kept
// and also executes the script after insertion.
shadow.setHTMLUnsafe(htmlString, {
  runScripts: true,
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`ShadowRoot.setHTML()`](/de/docs/Web/API/ShadowRoot/setHTML)
- [`ShadowRoot.innerHTML`](/de/docs/Web/API/ShadowRoot/innerHTML)
- [`Element.setHTML()`](/de/docs/Web/API/Element/setHTML) und [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
