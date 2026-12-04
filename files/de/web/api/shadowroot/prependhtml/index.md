---
title: "ShadowRoot: Methode prependHTML()"
short-title: prependHTML()
slug: Web/API/ShadowRoot/prependHTML
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

Die Methode **`prependHTML()`** der Schnittstelle [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt dieses vor dem ersten Kind des `ShadowRoot` ein.

## Syntax

```js-nolint
prependHTML(input)
prependHTML(input, options)
```

### Parameter

- `input` {{experimental_inline}}
  - : Ein String mit dem HTML, das bereinigt und eingefügt werden soll.
- `options` {{optional_inline}} {{experimental_inline}}
  - : Ein Optionsobjekt mit den folgenden optionalen Parametern:
    - `sanitizer` {{optional_inline}} {{experimental_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Bestandteile der Eingabe entfernt werden, oder der String `"default"` für die [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).

        Wird diese Option weggelassen, kommt die Standardkonfiguration des Sanitizers zum Einsatz.
        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist ein `Sanitizer` wahrscheinlich effizienter als eine `SanitizerConfig`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird ausgelöst, wenn für `options.sanitizer` Folgendes übergeben wird:
    - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
      Ein Beispiel ist eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
    - Ein String, dessen Wert nicht `"default"` ist.
    - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt noch ein String ist.

## Beschreibung

**`prependHTML()`** ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt dieses vor dem ersten Kind des `ShadowRoot` ein.

Die Methode verwendet dieselbe Bereinigungslogik wie die anderen [XSS-sicheren Methoden zum Setzen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Sie sollten sie anstelle von [`ShadowRoot.prependHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/prependHTMLUnsafe) verwenden, sofern es nicht ausdrücklich erforderlich ist, unsichere Elemente und Attribute zuzulassen.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTML()`](/de/docs/Web/API/Element/setHTML#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel. Diese zeigen ähnliche Anwendungsmöglichkeiten wie bei `prependHTML()`.

Die folgenden Beispiele zeigen einige Möglichkeiten, mit `prependHTML()` einen HTML-String zu bereinigen und einzufügen.

### Grundlegende Verwendung mit dem Standard-Sanitizer

Verwendung des Standard-Sanitizers:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.prependHTML(unsanitizedString);
// Result is that the following is prepended to the current shadowroot:
// <p><i>abc</i> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers

Verwendung eines benutzerdefinierten `Sanitizer`, der nur die Elemente {{htmlelement("div")}}, {{htmlelement("p")}}, {{htmlelement("button")}} und {{htmlelement("script")}} zulässt. Beachten Sie, dass {{htmlelement("script")}} nicht XSS-sicher ist und daher trotzdem entfernt wird:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

const mySanitizer = new Sanitizer({
  elements: ["div", "p", "button", "script"],
});
target.prependHTML(unsanitizedString, { sanitizer: mySanitizer });
// Result is that the following is prepended to the current shadowroot:
// <p> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers mit `removeElements`

Verwendung einer benutzerdefinierten `SanitizerConfig`, die das Element {{htmlelement("i")}} sowie weitere nicht XSS-sichere Elemente und Attribute entfernt, die von dieser Methode grundsätzlich entfernt werden.

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.prependHTML(unsanitizedString, {
  sanitizer: { removeElements: ["i"] },
});
// Result is that the following is prepended to the current shadowroot:
// <p> def</p>
// The <i> is removed by the custom setting, and the <script> is removed by default.
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`ShadowRoot.prependHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/prependHTMLUnsafe)
- [`ShadowRoot.prependHTML()`](/de/docs/Web/API/ShadowRoot/prependHTML) und [`ShadowRoot.prependHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/prependHTMLUnsafe)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
