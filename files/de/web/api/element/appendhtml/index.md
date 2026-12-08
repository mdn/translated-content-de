---
title: "Element: Methode appendHTML()"
short-title: appendHTML()
slug: Web/API/Element/appendHTML
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("DOM")}}{{SeeCompatTable}}

Die Methode **`appendHTML()`** der Schnittstelle [`Element`](/de/docs/Web/API/Element) ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt dieses nach dem letzten Kindelement in das Element ein.

## Syntax

```js-nolint
appendHTML(input)
appendHTML(input, options)
```

### Parameter

- `input` {{experimental_inline}}
  - : Ein String mit HTML, das bereinigt und eingefügt werden soll.
- `options` {{optional_inline}} {{experimental_inline}}
  - : Ein Optionsobjekt mit den folgenden optionalen Parametern:
    - `sanitizer` {{optional_inline}} {{experimental_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Bestandteile der Eingabe entfernt werden, oder der String `"default"` für die [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).

        Wenn diese Option weggelassen wird, kommt die Standardkonfiguration des Sanitizers zum Einsatz.
        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist ein `Sanitizer` wahrscheinlich effizienter als ein `SanitizerConfig`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird ausgelöst, wenn für `options.sanitizer` einer der folgenden Werte übergeben wird:
    - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
      Beispielsweise eine Konfiguration, die sowohl die Einstellungen `elements` als auch `removeElements` enthält.
    - Ein String, dessen Wert nicht `"default"` ist.
    - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- noch ein [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt oder ein String ist.

- `HierarchyRequestError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn das Element ein {{HTMLElement("html")}}-Element ist.

## Beschreibung

**`appendHTML()`** ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt dieses nach dem letzten Kindelement in das Element ein.

Sie verwendet dieselbe Bereinigungslogik wie alle anderen [XSS-sicheren Methoden zum Setzen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Die Methode bewirkt nichts, wenn das Element ein {{HTMLElement("script")}}-Element ist (entsprechend auch bei SVG-{{SVGElement("script")}}-Elementen).

Bei {{HTMLElement("template")}}-Elementen wird das HTML in den Inhalt der Vorlage (das `DocumentFragment` der Vorlage) eingefügt, statt als direkte Kindelemente.

Die Methode sollte anstelle von [`Element.appendHTMLUnsafe()`](/de/docs/Web/API/Element/appendHTMLUnsafe) verwendet werden, sofern es nicht ausdrücklich erforderlich ist, unsichere Elemente und Attribute zuzulassen.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTML()`](/de/docs/Web/API/Element/setHTML#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel, die auch die Verwendung von `appendHTML()` veranschaulichen.

Diese Beispiele zeigen einige Möglichkeiten, `appendHTML()` zu verwenden, um einen HTML-String zu bereinigen und einzufügen.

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

Verwendung eines benutzerdefinierten `Sanitizer`, der nur die Elemente {{htmlelement("div")}}, {{htmlelement("p")}}, {{htmlelement("button")}} und {{htmlelement("script")}} zulässt. Beachten Sie, dass {{htmlelement("script")}} nicht XSS-sicher ist und daher trotzdem entfernt wird:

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

Verwendung einer benutzerdefinierten `SanitizerConfig`, die das {{htmlelement("i")}}-Element sowie weitere nicht XSS-sichere Elemente und Attribute entfernt, die von dieser Methode immer entfernt werden.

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
