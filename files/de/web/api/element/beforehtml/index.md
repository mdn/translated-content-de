---
title: "Element: beforeHTML()-Methode"
short-title: beforeHTML()
slug: Web/API/Element/beforeHTML
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("DOM")}}{{SeeCompatTable}}

Die Methode **`beforeHTML()`** der Schnittstelle [`Element`](/de/docs/Web/API/Element) ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt eine HTML-Zeichenfolge mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API), erstellt daraus ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt es unmittelbar vor dem Element in die Liste der Kindknoten seines Elternelements ein.

## Syntax

```js-nolint
beforeHTML(input)
beforeHTML(input, options)
```

### Parameter

- `input` {{experimental_inline}}
  - : Eine Zeichenfolge mit HTML, das bereinigt und eingefügt werden soll.
- `options` {{optional_inline}} {{experimental_inline}}
  - : Ein Optionsobjekt mit dem folgenden optionalen Parameter:
    - `sanitizer` {{optional_inline}} {{experimental_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Bestandteile der Eingabe entfernt werden, oder die Zeichenfolge `"default"` für die [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).

        Wird diese Option weggelassen, kommt die Standardkonfiguration des Sanitizers zum Einsatz.
        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist ein `Sanitizer` wahrscheinlich effizienter als eine `SanitizerConfig`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird ausgelöst, wenn an `options.sanitizer` einer der folgenden Werte übergeben wird:
    - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist. Dazu gehört beispielsweise eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
    - Eine Zeichenfolge, deren Wert nicht `"default"` ist.
    - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- noch ein [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt und auch keine Zeichenfolge ist.

- `HierarchyRequestError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der Elternknoten ein [`Document`](/de/docs/Web/API/Document), ein {{HTMLElement("html")}}-Element, ein {{HTMLElement("template")}}-Element oder ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) ohne Host ist. Dies unterscheidet sich von [`Element.insertAdjacentHTML`](/de/docs/Web/API/Element/insertAdjacentHTML), das bei einem [`Document`](/de/docs/Web/API/Document) als Elternknoten `NoModificationAllowedError` auslöst.

## Beschreibung

**`beforeHTML()`** ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt eine HTML-Zeichenfolge mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API), erstellt daraus ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt es unmittelbar vor dem Element in die Liste der Kindknoten seines Elternelements ein.

Sie verwendet dieselbe Bereinigungslogik wie alle anderen [XSS-sicheren Methoden zum Setzen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Wenn der Knoten keinen Elternknoten hat oder der Elternknoten ein {{HTMLElement("script")}}-Element ist, geschieht nichts. Dasselbe gilt entsprechend für {{SVGElement("script")}}-Elemente in SVG.

Verwenden Sie diese Methode anstelle von [`Element.beforeHTMLUnsafe()`](/de/docs/Web/API/Element/beforeHTMLUnsafe), sofern nicht ausdrücklich unsichere Elemente und Attribute zugelassen werden müssen.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTML()`](/de/docs/Web/API/Element/setHTML#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel. Diese zeigen ähnliche Verwendungsmöglichkeiten wie bei `beforeHTML()`.

Die folgenden Beispiele zeigen einige Möglichkeiten, mit `beforeHTML()` eine HTML-Zeichenfolge zu bereinigen und einzufügen.

### Grundlegende Verwendung mit dem Standard-Sanitizer

Verwendung des Standard-Sanitizers:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.beforeHTML(unsanitizedString);
// Result is that the following is added before the current element:
// <p><i>abc</i> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers

Verwendung eines benutzerdefinierten `Sanitizer`, der nur die Elemente {{htmlelement("div")}}, {{htmlelement("p")}}, {{htmlelement("button")}} und {{htmlelement("script")}} zulässt. Da {{htmlelement("script")}} XSS-unsicher ist, wird es dennoch entfernt:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

const mySanitizer = new Sanitizer({
  elements: ["div", "p", "button", "script"],
});
target.beforeHTML(unsanitizedString, { sanitizer: mySanitizer });
// Result is that the following is added before the current element:
// <p> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers mit `removeElements`

Verwendung einer benutzerdefinierten `SanitizerConfig`, die das Element {{htmlelement("i")}} entfernt. Andere XSS-unsichere Elemente und Attribute, die diese Methode grundsätzlich entfernt, werden ebenfalls entfernt.

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.beforeHTML(unsanitizedString, {
  sanitizer: { removeElements: ["i"] },
});
// Result is that the following is added before the current element:
// <p> def</p>
// The <i> is removed by the custom setting, and the <script> is removed by default.
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Element.beforeHTMLUnsafe()`](/de/docs/Web/API/Element/beforeHTMLUnsafe)
- [`CharacterData.beforeHTML()`](/de/docs/Web/API/CharacterData/beforeHTML) und [`CharacterData.beforeHTMLUnsafe()`](/de/docs/Web/API/CharacterData/beforeHTMLUnsafe)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
