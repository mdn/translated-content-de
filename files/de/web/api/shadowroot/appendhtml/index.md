---
title: "ShadowRoot: Methode appendHTML()"
short-title: appendHTML()
slug: Web/API/ShadowRoot/appendHTML
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

Die Methode **`appendHTML()`** der Schnittstelle [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) bietet eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods), um eine HTML-Zeichenfolge mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) zu parsen und zu bereinigen, daraus ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) zu erzeugen und dieses nach dem letzten Kindknoten in den `ShadowRoot` einzufügen.

## Syntax

```js-nolint
appendHTML(input)
appendHTML(input, options)
```

### Parameter

- `input` {{experimental_inline}}
  - : Eine HTML-Zeichenfolge, die bereinigt und eingefügt werden soll.
- `options` {{optional_inline}} {{experimental_inline}}
  - : Ein Optionsobjekt mit dem folgenden optionalen Parameter:
    - `sanitizer` {{optional_inline}} {{experimental_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Bestandteile der Eingabe entfernt werden, oder die Zeichenfolge `"default"` für die [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).

        Wird diese Option weggelassen, kommt die Standardkonfiguration des Sanitizers zum Einsatz.
        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist ein `Sanitizer` wahrscheinlich effizienter als ein `SanitizerConfig`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird ausgelöst, wenn an `options.sanitizer` einer der folgenden Werte übergeben wird:
    - Ein [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
      Dies gilt beispielsweise für eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
    - Eine Zeichenfolge, deren Wert nicht `"default"` ist.
    - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- noch ein [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt oder eine Zeichenfolge ist.

## Beschreibung

**`appendHTML()`** bietet eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods), um eine HTML-Zeichenfolge mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) zu parsen und zu bereinigen, daraus ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) zu erzeugen und dieses nach dem letzten Kindknoten in den `ShadowRoot` einzufügen.

Die Methode verwendet dieselbe Bereinigungslogik wie alle anderen [XSS-sicheren Methoden zum Setzen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Sie sollte anstelle von [`ShadowRoot.appendHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/appendHTMLUnsafe) verwendet werden, sofern nicht ausdrücklich unsichere Elemente und Attribute zugelassen werden müssen.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTML()`](/de/docs/Web/API/Element/setHTML#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel. Diese Beispiele lassen sich in ähnlicher Weise auf `appendHTML()` übertragen.

Die folgenden Beispiele zeigen einige Möglichkeiten, `appendHTML()` zum Bereinigen und Einfügen einer HTML-Zeichenfolge zu verwenden.

### Grundlegende Verwendung mit dem Standard-Sanitizer

Verwendung des Standard-Sanitizers:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.appendHTML(unsanitizedString);
// Result is that the following is appended to the current shadowroot:
// <p><i>abc</i> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers

Verwendung eines benutzerdefinierten `Sanitizer`, der nur die Elemente {{htmlelement("div")}}, {{htmlelement("p")}}, {{htmlelement("button")}} und {{htmlelement("script")}} zulässt. Beachten Sie, dass {{htmlelement("script")}} ein XSS-Risiko darstellt und deshalb trotzdem entfernt wird:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

const mySanitizer = new Sanitizer({
  elements: ["div", "p", "button", "script"],
});
target.appendHTML(unsanitizedString, { sanitizer: mySanitizer });
// Result is that the following is appended to the current shadowroot:
// <p> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers mit `removeElements`

Verwendung eines benutzerdefinierten `SanitizerConfig`, der das Element {{htmlelement("i")}} entfernt. Darüber hinaus werden weitere XSS-unsichere Elemente und Attribute entfernt, die diese Methode grundsätzlich entfernt.

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.appendHTML(unsanitizedString, {
  sanitizer: { removeElements: ["i"] },
});
// Result is that the following is appended to the current shadowroot:
// <p> def</p>
// The <i> is removed by the custom setting, and the <script> is removed by default.
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`ShadowRoot.appendHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/appendHTMLUnsafe)
- [`ShadowRoot.appendHTML()`](/de/docs/Web/API/ShadowRoot/appendHTML) und [`ShadowRoot.appendHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/appendHTMLUnsafe)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
