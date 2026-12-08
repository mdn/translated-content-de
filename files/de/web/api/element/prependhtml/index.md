---
title: "Element: Methode prependHTML()"
short-title: prependHTML()
slug: Web/API/Element/prependHTML
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("DOM")}}{{SeeCompatTable}}

Die Methode **`prependHTML()`** der [`Element`](/de/docs/Web/API/Element)-Schnittstelle ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt ihn vor dem ersten Kind des Elements ein.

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

        Wenn diese Option weggelassen wird, wird die Standardkonfiguration des Sanitizers verwendet.
        Beachten Sie, dass die Verwendung eines `Sanitizer` wahrscheinlich effizienter ist als die einer `SanitizerConfig`, wenn Sie dieselbe Konfiguration mehrfach verwenden.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird ausgelöst, wenn an `options.sanitizer` einer der folgenden Werte übergeben wird:
    - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
      Beispielsweise eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
    - Ein String, dessen Wert nicht `"default"` ist.
    - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer) noch eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) noch ein String ist.

- `HierarchyRequestError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn das Element ein {{HTMLElement("html")}}-Element ist.

## Beschreibung

**`prependHTML()`** ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt ihn vor dem ersten Kind des Elements ein.

Sie verwendet dieselbe Bereinigungslogik wie alle anderen [XSS-sicheren Methoden zum Setzen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Die Methode bewirkt nichts, wenn das Element ein {{HTMLElement("script")}}-Element ist (entsprechendes gilt für {{SVGElement("script")}}-Elemente in SVG).

Bei {{HTMLElement("template")}}-Elementen wird das HTML in den Inhalt des Templates (das `DocumentFragment` des Templates) eingefügt, statt als direkte Kindelemente.

Sie sollte anstelle von [`Element.prependHTMLUnsafe()`](/de/docs/Web/API/Element/prependHTMLUnsafe) verwendet werden, sofern nicht ausdrücklich unsichere Elemente und Attribute zugelassen werden müssen.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTML()`](/de/docs/Web/API/Element/setHTML#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel, die auch zeigen, wie `prependHTML()` verwendet werden kann.

Diese Beispiele zeigen einige Möglichkeiten, mit `prependHTML()` einen HTML-String zu bereinigen und einzufügen.

### Grundlegende Verwendung mit dem Standard-Sanitizer

Verwendung des Standard-Sanitizers:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.prependHTML(unsanitizedString);
// Result is that the following is prepended to the current element:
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
// Result is that the following is prepended to the current element:
// <p> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers mit `removeElements`

Verwendung einer benutzerdefinierten `SanitizerConfig`, die das Element {{htmlelement("i")}} entfernt. Andere nicht XSS-sichere Elemente und Attribute, die diese Methode grundsätzlich entfernt, werden ebenfalls entfernt.

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.prependHTML(unsanitizedString, {
  sanitizer: { removeElements: ["i"] },
});
// Result is that the following is prepended to the current element:
// <p> def</p>
// The <i> is removed by the custom setting, and the <script> is removed by default.
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Element.prependHTMLUnsafe()`](/de/docs/Web/API/Element/prependHTMLUnsafe)
- [`ShadowRoot.prependHTML()`](/de/docs/Web/API/ShadowRoot/prependHTML) und [`ShadowRoot.prependHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/prependHTMLUnsafe)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
