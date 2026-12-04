---
title: "Sanitizer: Konstruktor Sanitizer()"
short-title: Sanitizer()
slug: Web/API/Sanitizer/Sanitizer
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("HTML Sanitizer API")}}

Der Konstruktor **`Sanitizer()`** erstellt ein neues [`Sanitizer`](/de/docs/Web/API/Sanitizer)-Objekt. Damit lassen sich unerwünschte Elemente und Attribute aus HTML oder Dokumenten herausfiltern, bevor diese in das DOM eingefügt bzw. dort geparst werden.

## Syntax

```js-nolint
new Sanitizer()
new Sanitizer(configuration)
```

### Parameter

- `configuration` {{optional_inline}}
  - : Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die eine [gültige Konfiguration](/de/docs/Web/API/SanitizerConfig#valid_configuration) definiert, oder die Zeichenfolge `"default"` für die [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).
    Auch die „leere Konfiguration“ (`{}`) kann übergeben werden. Sie führt zu einer [Remove-Konfiguration](/de/docs/Web/API/HTML_Sanitizer_API#remove_configurations) mit leeren Arrays.

    Wird der Parameter weggelassen, gibt der Konstruktor einen `Sanitizer` mit der Standardkonfiguration zurück.

### Rückgabewert

Eine Instanz des [`Sanitizer`](/de/docs/Web/API/Sanitizer)-Objekts.

### Ausnahmen

- {{jsxref("TypeError")}}
  - : Für den Parameter `configuration` wird einer der folgenden Werte übergeben:
    - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die keine gültige Konfiguration ist. Dies ist beispielsweise bei einer Konfiguration der Fall, die sowohl `elements` als auch `removeElements` enthält.
    - Eine Zeichenfolge, deren Wert nicht `"default"` ist.

## Beschreibung

Der Konstruktor erstellt ein neues [`Sanitizer`](/de/docs/Web/API/Sanitizer)-Objekt. Damit lassen sich unerwünschte Elemente und Attribute aus HTML oder Dokumenten herausfiltern, bevor diese in das DOM eingefügt bzw. dort geparst werden.

Die [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration) ist eine [Allow-Konfiguration](/de/docs/Web/API/HTML_Sanitizer_API#allow_configurations), die XSS-unsichere Elemente und Attribute sowie weitere Elemente und Attribute ausschließt, die möglicherweise für andere Angriffe wie Clickjacking und Spoofing verwendet werden können.
Diese Konfiguration eignet sich für die meisten Anwendungsfälle der Bereinigung.
Sie wird verwendet, wenn `"default"` oder kein Objekt an den Konstruktor übergeben wird.

Dem Konstruktor kann eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) mit einer [gültigen Konfiguration](/de/docs/Web/API/SanitizerConfig#valid_configuration) übergeben werden, um das Verhalten des Sanitizers anzupassen.

Eine gültige Konfiguration kann entweder ein `elements`- oder ein `removeElements`-Array enthalten (aber nicht beide) und entweder ein `attributes`- oder ein `removeAttributes`-Array (aber nicht beide).
In den meisten Fällen spielt es keine Rolle, welches dieser Arrays Sie verwenden: Beispielsweise kann die Methode [`allowAttribute()`](/de/docs/Web/API/Sanitizer/allowAttribute) dasselbe Verhalten bewirken, indem sie das Attribut zum `attributes`-Array hinzufügt oder es aus dem `removeAttributes`-Array entfernt.
Wichtig ist vor allem: Wenn Ihre Konfiguration `removeElements` enthält, können Sie keine Attribute für einzelne Elemente festlegen, da diese im `elements`-Array definiert werden müssen.

## Beispiele

### Den Standard-Sanitizer erstellen

Dieses Beispiel zeigt, wie Sie den Standard-`Sanitizer` erstellen und das resultierende Konfigurationsobjekt protokollieren.

```html hidden
<pre id="log"></pre>
```

```css hidden
#log {
  height: 400px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

#### JavaScript

Der Code prüft zunächst, ob die `Sanitizer`-Schnittstelle unterstützt wird.
Anschließend erstellt er den Standard-`Sanitizer`, ohne Optionen zu übergeben, ruft dessen Konfiguration ab und protokolliert sie.

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.textContent = text;
}
```

```js hidden
if ("Sanitizer" in window) {
```

```js
// Create default sanitizer
const sanitizer = new Sanitizer();

// Get and log the (default) configuration
const defaultConfig = sanitizer.get();
log(JSON.stringify(defaultConfig, null, 2));
```

```js hidden
} else {
  log("The HTML Sanitizer API is NOT supported in this browser.");
}
```

#### Ergebnisse

Die protokollierte Ausgabe ist unten zu sehen.
Beachten Sie, dass die Standardkonfiguration eine Allow-Konfiguration ist. Sie enthält sowohl ein `elements`- als auch ein `attributes`-Array mit den Elementen bzw. Attributen, die bei der Verwendung des Sanitizers zulässig sind.

{{EmbedLiveSample("Creating the default sanitizer","100","480px")}}

### Einen `Sanitizer` erstellen und mit `setHTML()` verwenden

Dieses Beispiel zeigt, wie Sie einen benutzerdefinierten Sanitizer erstellen und mit einer Methode zum sicheren Einfügen von HTML in das DOM verwenden können.

#### HTML

Hier definieren wir zwei {{htmlelement("pre")}}-Elemente, in denen sowohl das bereinigte als auch das unbereinigte HTML angezeigt wird.

```html
<pre id="unmodified"></pre>
<pre id="setHTML"></pre>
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

Der folgende Code prüft, ob die `Sanitizer`-Schnittstelle unterstützt wird.
Anschließend definiert er eine Zeichenfolge mit „unsicherem HTML“. Sie enthält sowohl sichere Elemente wie {{htmlelement("p")}} und {{htmlelement("span")}} als auch XSS-unsichere Elemente wie {{htmlelement("script")}}.

Danach erstellen wir ein `Sanitizer`-Objekt mit einer [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die die HTML-Elemente {{htmlelement("div")}}, {{htmlelement("p")}}, {{htmlelement("span")}} und {{htmlelement("script")}} zulässt.
Der Sanitizer wird mit der unsicheren Zeichenfolge in [`Element.setHTML()`](/de/docs/Web/API/Element/setHTML) verwendet.
Sowohl die ursprüngliche als auch die bereinigte Zeichenfolge werden als Textknoten angezeigt.

```js hidden
if ("Sanitizer" in window) {
```

```js
// Define unsafe string of HTML
const unsafeHTMLString = `
  <div>
    <p>This is a paragraph. <span onclick="alert('You clicked the span!')">Click me</span></p>
    <script src="path/to/amodule.js" type="module"
  </div>
`;

// Set unsafe string as a text node of first element
const unmodifiedElement = document.querySelector("#unmodified");
unmodifiedElement.innerText = unsafeHTMLString;

// Create sanitizer using a SanitizerConfig that allows script (and other elements)
const sanitizer = new Sanitizer({ elements: ["div", "p", "span", "script"] });

// Use the sanitizer to set the HTML of the second element using the safe method
const setHTMLElement = document.querySelector("#setHTML");
setHTMLElement.setHTML(unsafeHTMLString, { sanitizer });

// Get that HTML and set it back to the element as a text node
// (so we can see the elements)
setHTMLElement.innerText = setHTMLElement.innerHTML;

// Log the configuration
const sanitizerConfig = sanitizer.get();
log(JSON.stringify(sanitizerConfig, null, 2));
```

```js hidden
} else {
  log("The HTML Sanitizer API is NOT supported in this browser.");
}
```

#### Ergebnisse

Unten sind die ursprüngliche Zeichenfolge und das bereinigte HTML zu sehen, das in das DOM geparst wurde.
Beachten Sie, dass `<script>`-Elemente aus dem eingefügten HTML entfernt werden, wenn [`Element.setHTML()`](/de/docs/Web/API/Element/setHTML) verwendet wird – obwohl der Sanitizer sie zulässt.
Beachten Sie außerdem, dass die Konfiguration sowohl die Namen der Elemente als auch deren Namespaces enthält.

{{EmbedLiveSample("Creating the default sanitizer","100","650px")}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
