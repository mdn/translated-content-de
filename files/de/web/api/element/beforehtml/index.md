---
title: "Element: beforeHTML()-Methode"
short-title: beforeHTML()
slug: Web/API/Element/beforeHTML
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

Die **`beforeHTML()`**-Methode der [`Element`](/de/docs/Web/API/Element)-Schnittstelle ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie verwendet die [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API), um einen HTML-String zu parsen, zu bereinigen und in ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) umzuwandeln. Dieses wird in die Liste der Kindelemente des übergeordneten Elements von `Element` eingefügt, unmittelbar vor dem Element.

## Syntax

```js-nolint
beforeHTML(input)
beforeHTML(input, options)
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
  - : Wird ausgelöst, wenn an `options.sanitizer` einer der folgenden Werte übergeben wird:
    - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
      Beispielsweise eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
    - Ein String, dessen Wert nicht `"default"` ist.
    - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer) noch eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) noch ein String ist.

- `HierarchyRequestError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der übergeordnete Knoten ein [`Document`](/de/docs/Web/API/Document), ein {{HTMLElement("html")}}-Element, ein {{HTMLElement("template")}}-Element oder ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) ohne Host ist. Dies unterscheidet sich von [`Element.insertAdjacentHTML`](/de/docs/Web/API/Element/insertAdjacentHTML), das bei einem [`Document`](/de/docs/Web/API/Document) als übergeordnetem Knoten einen `NoModificationAllowedError` auslöst.

## Beschreibung

**`beforeHTML()`** ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie verwendet die [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API), um einen HTML-String zu parsen, zu bereinigen und in ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) umzuwandeln. Dieses wird in die Liste der Kindelemente des übergeordneten Elements von `Element` eingefügt, unmittelbar vor dem Element.

Die Methode verwendet dieselbe Bereinigungslogik wie alle anderen [XSS-sicheren Methoden zum Setzen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Wenn der Knoten kein übergeordnetes Element hat oder das übergeordnete Element ein {{HTMLElement("script")}}-Element ist, geschieht nichts (Entsprechendes gilt für SVG-{{SVGElement("script")}}-Elemente).

Verwenden Sie diese Methode anstelle von [`Element.beforeHTMLUnsafe()`](/de/docs/Web/API/Element/beforeHTMLUnsafe), sofern Sie nicht ausdrücklich unsichere Elemente und Attribute zulassen müssen.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTML()`](/de/docs/Web/API/Element/setHTML#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel. Sie zeigen eine ähnliche Verwendung wie bei `beforeHTML()`.

Diese Beispiele zeigen einige Möglichkeiten, mit `beforeHTML()` einen HTML-String zu bereinigen und einzufügen.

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

Verwendung eines benutzerdefinierten `Sanitizer`, der nur die Elemente {{htmlelement("div")}}, {{htmlelement("p")}}, {{htmlelement("button")}} und {{htmlelement("script")}} zulässt. Beachten Sie, dass {{htmlelement("script")}} XSS-unsicher ist und daher trotzdem entfernt wird:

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

Verwendung einer benutzerdefinierten `SanitizerConfig`, die nur das {{htmlelement("i")}}-Element entfernt, zusätzlich zu den anderen XSS-unsicheren Elementen und Attributen, die diese Methode immer entfernt.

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
