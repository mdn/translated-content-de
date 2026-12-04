---
title: "Element: replaceWithHTML()-Methode"
short-title: replaceWithHTML()
slug: Web/API/Element/replaceWithHTML
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

Die **`replaceWithHTML()`**-Methode des [`Element`](/de/docs/Web/API/Element)-Interfaces ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt einen HTML-String mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt dieses als Ersatz für das `Element` in das DOM ein.

## Syntax

```js-nolint
replaceWithHTML(input)
replaceWithHTML(input, options)
```

### Parameter

- `input` {{experimental_inline}}
  - : Ein String mit HTML, das bereinigt werden und das Element ersetzen soll.
- `options` {{optional_inline}} {{experimental_inline}}
  - : Ein Optionsobjekt mit den folgenden optionalen Parametern:
    - `sanitizer` {{optional_inline}} {{experimental_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Bestandteile der Eingabe entfernt werden, oder der String `"default"` für die [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).

        Wenn diese Option weggelassen wird, kommt die Standardkonfiguration des Sanitizers zum Einsatz.
        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist ein `Sanitizer` wahrscheinlich effizienter als eine `SanitizerConfig`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird ausgelöst, wenn an `options.sanitizer` Folgendes übergeben wird:
    - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
      Beispielsweise eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
    - Ein String, dessen Wert nicht `"default"` ist.
    - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer) noch eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) oder ein String ist.

- `HierarchyRequestError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der Elternknoten ein [`Document`](/de/docs/Web/API/Document), ein {{HTMLElement("html")}}-Element, ein {{HTMLElement("template")}}-Element oder ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) ohne Host ist. Dies unterscheidet sich von [`Element.insertAdjacentHTML`](/de/docs/Web/API/Element/insertAdjacentHTML), das bei einem [`Document`](/de/docs/Web/API/Document) als Elternknoten `NoModificationAllowedError` auslöst.

## Beschreibung

**`replaceWithHTML()`** ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt einen HTML-String mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt dieses als Ersatz für das `Element` in das DOM ein.

Wenn der Knoten keinen Elternknoten hat oder der Elternknoten ein {{HTMLElement("script")}}-Element ist, geschieht nichts (entsprechendes gilt für SVG-{{SVGElement("script")}}-Elemente).

Die Methode verwendet dieselbe Bereinigungslogik wie alle anderen [XSS-sicheren HTML-Setter](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Sie sollte anstelle von [`Element.replaceWithHTMLUnsafe()`](/de/docs/Web/API/Element/replaceWithHTMLUnsafe) verwendet werden, sofern es keinen besonderen Grund gibt, unsichere Elemente und Attribute zuzulassen.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTML()`](/de/docs/Web/API/Element/setHTML#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel, die auch die Verwendung von `replaceWithHTML()` veranschaulichen.

Diese Beispiele zeigen einige Möglichkeiten, `replaceWithHTML()` zu verwenden, um einen HTML-String zu bereinigen und einzufügen.

### Grundlegende Verwendung mit dem Standard-Sanitizer

Verwendung des Standard-Sanitizers:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.replaceWithHTML(unsanitizedString);
// Result is that the element is replaced with the following:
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
target.replaceWithHTML(unsanitizedString, { sanitizer: mySanitizer });
// Result is that the element is replaced with the following:
// <p> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers mit `removeElements`

Verwendung einer benutzerdefinierten `SanitizerConfig`, die nur das {{htmlelement("i")}}-Element entfernt, zusätzlich zu anderen XSS-unsicheren Elementen und Attributen, die von dieser Methode immer entfernt werden.

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.replaceWithHTML(unsanitizedString, {
  sanitizer: { removeElements: ["i"] },
});
// Result is that the element is replaced with the following:
// <p> def</p>
// The <i> is removed by the custom setting, and the <script> is removed by default.
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Element.replaceWithHTMLUnsafe()`](/de/docs/Web/API/Element/replaceWithHTMLUnsafe)
- [`CharacterData.replaceWithHTML()`](/de/docs/Web/API/CharacterData/replaceWithHTML) und [`CharacterData.replaceWithHTMLUnsafe()`](/de/docs/Web/API/CharacterData/replaceWithHTMLUnsafe)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
