---
title: "Element: appendHTML()-Methode"
short-title: appendHTML()
slug: Web/API/Element/appendHTML
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

Die **`appendHTML()`**-Methode des [`Element`](/de/docs/Web/API/Element)-Interfaces ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt einen HTML-String mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt dieses nach dem letzten Kindknoten des Elements ein.

## Syntax

```js-nolint
appendHTML(input)
appendHTML(input, options)
```

### Parameter

- `input` {{experimental_inline}}
  - : Ein String mit dem HTML, das bereinigt und eingefügt werden soll.
- `options` {{optional_inline}} {{experimental_inline}}
  - : Ein Optionsobjekt mit dem folgenden optionalen Parameter:
    - `sanitizer` {{optional_inline}} {{experimental_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Bestandteile der Eingabe entfernt werden, oder der String `"default"` für die [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).

        Wird diese Option weggelassen, kommt die Standardkonfiguration des Sanitizers zum Einsatz.
        Beachten Sie: Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist ein `Sanitizer` wahrscheinlich effizienter als eine `SanitizerConfig`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird ausgelöst, wenn an `options.sanitizer` einer der folgenden Werte übergeben wird:
    - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
      Beispielsweise eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
    - Ein String, dessen Wert nicht `"default"` ist.
    - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt noch ein String ist.

- `HierarchyRequestError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn das Element ein {{HTMLElement("html")}}-Element ist.

## Beschreibung

**`appendHTML()`** ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt einen HTML-String mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt dieses nach dem letzten Kindknoten des Elements ein.

Sie verwendet dieselbe Bereinigungslogik wie alle anderen [XSS-sicheren Methoden zum Setzen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Die Methode bewirkt nichts, wenn das Element ein {{HTMLElement("script")}}-Element ist (das Gleiche gilt für SVG-{{SVGElement("script")}}-Elemente).

Bei {{HTMLElement("template")}}-Elementen wird das HTML in den Inhalt des Templates (das `DocumentFragment` des Templates) eingefügt und nicht als direkter Kindknoten.

Verwenden Sie diese Methode anstelle von [`Element.appendHTMLUnsafe()`](/de/docs/Web/API/Element/appendHTMLUnsafe), sofern es nicht ausdrücklich erforderlich ist, unsichere Elemente und Attribute zuzulassen.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTML()`](/de/docs/Web/API/Element/setHTML#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel, die auch die Verwendung von `appendHTML()` veranschaulichen.

Diese Beispiele zeigen einige Möglichkeiten, wie Sie mit `appendHTML()` einen HTML-String bereinigen und einfügen können.

### Grundlegende Verwendung mit dem Standard-Sanitizer

Verwendung des Standard-Sanitizers:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.appendHTML(unsanitizedString);
// Result is that the following is appended to the end of the current element:
// <p><i>abc</i> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers

Verwendung eines benutzerdefinierten `Sanitizer`, der nur die Elemente {{htmlelement("div")}}, {{htmlelement("p")}}, {{htmlelement("button")}} und {{htmlelement("script")}} zulässt. Beachten Sie, dass {{htmlelement("script")}} XSS-unsicher ist und daher trotzdem entfernt wird:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

const mySanitizer = new Sanitizer({
  elements: ["div", "p", "button", "script"],
});
target.appendHTML(unsanitizedString, { sanitizer: mySanitizer });
// Result is that the following is appended to the end of the current element:
// <p> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers mit `removeElements`

Verwendung einer benutzerdefinierten `SanitizerConfig`, die das Element {{htmlelement("i")}} sowie weitere XSS-unsichere Elemente und Attribute entfernt, die von dieser Methode immer entfernt werden.

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.appendHTML(unsanitizedString, {
  sanitizer: { removeElements: ["i"] },
});
// Result is that the following is appended to the end of the current element:
// <p> def</p>
// The <i> is removed by the custom setting, and the <script> is removed by default.
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Element.appendHTMLUnsafe()`](/de/docs/Web/API/Element/appendHTMLUnsafe)
- [`ShadowRoot.appendHTML()`](/de/docs/Web/API/ShadowRoot/appendHTML) und [`ShadowRoot.appendHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/appendHTMLUnsafe)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
