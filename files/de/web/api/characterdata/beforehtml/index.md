---
title: "CharacterData: Methode beforeHTML()"
short-title: beforeHTML()
slug: Web/API/CharacterData/beforeHTML
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

Die Methode **`beforeHTML()`** der Schnittstelle [`CharacterData`](/de/docs/Web/API/CharacterData) ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie verwendet die [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API), um einen HTML-String zu parsen und zu bereinigen und daraus ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) zu erzeugen. Dieses wird in die Liste der Kindknoten des übergeordneten Knotens von `CharacterData` eingefügt, unmittelbar vor `CharacterData`.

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
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Bestandteile der Eingabe entfernt werden, oder der String `"default"` für die [standardmäßige Sanitizer-Konfiguration](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).

        Wird diese Option weggelassen, kommt die standardmäßige Sanitizer-Konfiguration zum Einsatz.
        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist ein `Sanitizer` wahrscheinlich effizienter als ein `SanitizerConfig`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird ausgelöst, wenn an `options.sanitizer` Folgendes übergeben wird:
    - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
      Beispielsweise eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
    - Ein String, dessen Wert nicht `"default"` ist.
    - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- noch ein [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt oder ein String ist.

- `HierarchyRequestError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der übergeordnete Knoten ein [`Document`](/de/docs/Web/API/Document), ein {{HTMLElement("html")}}-Element, ein {{HTMLElement("template")}}-Element oder ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) ohne Host ist.

## Beschreibung

**`beforeHTML()`** ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie verwendet die [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API), um einen HTML-String zu parsen und zu bereinigen und daraus ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) zu erzeugen. Dieses wird in die Liste der Kindknoten des übergeordneten Knotens von `CharacterData` eingefügt, unmittelbar vor `CharacterData`.

Die Methode verwendet dieselbe Bereinigungslogik wie alle anderen [XSS-sicheren HTML-Setter](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Wenn der Knoten keinen übergeordneten Knoten hat oder der übergeordnete Knoten ein {{HTMLElement("script")}}-Element ist, geschieht nichts (das Gleiche gilt für SVG-{{SVGElement("script")}}-Elemente).

Verwenden Sie diese Methode anstelle von [`CharacterData.beforeHTMLUnsafe()`](/de/docs/Web/API/CharacterData/beforeHTMLUnsafe), es sei denn, unsichere Elemente und Attribute müssen ausdrücklich zugelassen werden.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTML()`](/de/docs/Web/API/Element/setHTML#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel, die auch die Verwendung von `beforeHTML()` veranschaulichen.

Diese Beispiele zeigen einige Möglichkeiten, wie Sie mit `beforeHTML()` einen HTML-String bereinigen und einfügen können.

### Grundlegende Verwendung mit dem standardmäßigen Sanitizer

Verwendung des standardmäßigen Sanitizers:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const myText = document.getElementById("myText").firstChild;

myText.beforeHTML(unsanitizedString);
// Result is that the following is added before the current text:
// <p><i>abc</i> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers

Verwendung eines benutzerdefinierten `Sanitizer`, der nur die Elemente {{htmlelement("div")}}, {{htmlelement("p")}}, {{htmlelement("button")}} und {{htmlelement("script")}} zulässt. Beachten Sie, dass {{htmlelement("script")}} ein XSS-Risiko darstellt und daher trotzdem entfernt wird:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const myText = document.getElementById("myText").firstChild;

const mySanitizer = new Sanitizer({
  elements: ["div", "p", "button", "script"],
});
myText.beforeHTML(unsanitizedString, { sanitizer: mySanitizer });
// Result is that the following is added before the current text:
// <p> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers mit `removeElements`

Verwendung einer benutzerdefinierten `SanitizerConfig`, die nur das Element {{htmlelement("i")}} entfernt. Daneben entfernt diese Methode wie immer weitere Elemente und Attribute, die ein XSS-Risiko darstellen.

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const myText = document.getElementById("myText").firstChild;

myText.beforeHTML(unsanitizedString, {
  sanitizer: { removeElements: ["i"] },
});
// Result is that the following is added before the current text:
// <p> def</p>
// The <i> is removed by the custom setting, and the <script> is removed by default.
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`CharacterData.beforeHTMLUnsafe()`](/de/docs/Web/API/CharacterData/beforeHTMLUnsafe)
- [`Element.beforeHTML()`](/de/docs/Web/API/Element/beforeHTML) und [`Element.beforeHTMLUnsafe()`](/de/docs/Web/API/Element/beforeHTMLUnsafe)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
