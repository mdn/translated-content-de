---
title: "CharacterData: Methode beforeHTML()"
short-title: beforeHTML()
slug: Web/API/CharacterData/beforeHTML
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("DOM")}}{{SeeCompatTable}}

Die Methode **`beforeHTML()`** der Schnittstelle [`CharacterData`](/de/docs/Web/API/CharacterData) ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt ihn in die Liste der Kindknoten des übergeordneten Knotens von `CharacterData` ein, unmittelbar vor `CharacterData`.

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

        Wenn diese Option weggelassen wird, kommt die Standardkonfiguration des Sanitizers zum Einsatz.
        Beachten Sie: Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist ein `Sanitizer` wahrscheinlich effizienter als eine `SanitizerConfig`.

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

**`beforeHTML()`** ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt ihn in die Liste der Kindknoten des übergeordneten Knotens von `CharacterData` ein, unmittelbar vor `CharacterData`.

Sie verwendet dieselbe Bereinigungslogik wie alle anderen [XSS-sicheren HTML-Setter](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Wenn der Knoten keinen übergeordneten Knoten hat oder dieser ein {{HTMLElement("script")}}-Element ist, geschieht nichts. Dasselbe gilt für SVG-{{SVGElement("script")}}-Elemente.

Verwenden Sie diese Methode anstelle von [`CharacterData.beforeHTMLUnsafe()`](/de/docs/Web/API/CharacterData/beforeHTMLUnsafe), sofern es keinen besonderen Grund gibt, unsichere Elemente und Attribute zuzulassen.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTML()`](/de/docs/Web/API/Element/setHTML#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel. Die Verwendung von `beforeHTML()` ist ähnlich.

Diese Beispiele zeigen einige Möglichkeiten, wie Sie mit `beforeHTML()` einen HTML-String bereinigen und einfügen können.

### Grundlegende Verwendung mit dem Standard-Sanitizer

Verwendung des Standard-Sanitizers:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const myText = document.getElementById("myText").firstChild;

myText.beforeHTML(unsanitizedString);
// Result is that the following is added before the current text:
// <p><i>abc</i> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers

Verwendung eines benutzerdefinierten `Sanitizer`, der nur die Elemente {{htmlelement("div")}}, {{htmlelement("p")}}, {{htmlelement("button")}} und {{htmlelement("script")}} zulässt. Beachten Sie, dass {{htmlelement("script")}} XSS-unsicher ist und daher trotzdem entfernt wird:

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

Verwendung einer benutzerdefinierten `SanitizerConfig`, die nur das {{htmlelement("i")}}-Element entfernt – zusätzlich zu anderen XSS-unsicheren Elementen und Attributen, die diese Methode immer entfernt.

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
