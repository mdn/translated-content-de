---
title: "CharacterData: Methode replaceWithHTML()"
short-title: replaceWithHTML()
slug: Web/API/CharacterData/replaceWithHTML
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("DOM")}}{{SeeCompatTable}}

Die Methode **`replaceWithHTML()`** der Schnittstelle [`CharacterData`](/de/docs/Web/API/CharacterData) ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und ersetzt damit die vorhandenen `CharacterData`.

## Syntax

```js-nolint
replaceWithHTML(input)
replaceWithHTML(input, options)
```

### Parameter

- `input` {{experimental_inline}}
  - : Ein HTML-String, der bereinigt werden und das Element ersetzen soll.
- `options` {{optional_inline}} {{experimental_inline}}
  - : Ein Optionsobjekt mit dem folgenden optionalen Parameter:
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
    - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- noch ein [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt oder ein String ist.

- `HierarchyRequestError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der Elternknoten ein [`Document`](/de/docs/Web/API/Document), ein {{HTMLElement("html")}}-Element, ein {{HTMLElement("template")}}-Element oder ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) ohne Host ist.

## Beschreibung

**`replaceWithHTML()`** ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und ersetzt damit die vorhandenen `CharacterData`.

Sie verwendet dieselbe Bereinigungslogik wie alle anderen [XSS-sicheren HTML-Setter](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Die Methode hat keine Wirkung, wenn der Knoten keinen Elternknoten hat oder der Elternknoten ein {{HTMLElement("script")}}-Element ist. Entsprechendes gilt für {{SVGElement("script")}}-Elemente in SVG.

Verwenden Sie die Methode anstelle von [`CharacterData.replaceWithHTMLUnsafe()`](/de/docs/Web/API/CharacterData/replaceWithHTMLUnsafe), sofern es keinen besonderen Grund gibt, unsichere Elemente und Attribute zuzulassen.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTML()`](/de/docs/Web/API/Element/setHTML#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel, die zeigen, wie sich `replaceWithHTML()` auf ähnliche Weise verwenden lässt.

Diese Beispiele zeigen einige Möglichkeiten, wie Sie mit `replaceWithHTML()` einen HTML-String bereinigen und einfügen können.

### Grundlegende Verwendung mit dem Standard-Sanitizer

Verwendung des Standard-Sanitizers:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const myText = document.getElementById("myText").firstChild;

myText.replaceWithHTML(unsanitizedString);
// Result is that the following replaces the current text:
// <p><i>abc</i> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers

Verwendung eines benutzerdefinierten `Sanitizer`, der nur die Elemente {{htmlelement("div")}}, {{htmlelement("p")}}, {{htmlelement("button")}} und {{htmlelement("script")}} zulässt. Beachten Sie, dass {{htmlelement("script")}} nicht XSS-sicher ist und daher trotzdem entfernt wird:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const myText = document.getElementById("myText").firstChild;

const mySanitizer = new Sanitizer({
  elements: ["div", "p", "button", "script"],
});
myText.replaceWithHTML(unsanitizedString, { sanitizer: mySanitizer });
// Result is that the following replaces the current text:
// <p> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers mit `removeElements`

Verwendung einer benutzerdefinierten `SanitizerConfig`, die nur das Element {{htmlelement("i")}} entfernt – zusätzlich zu anderen nicht XSS-sicheren Elementen und Attributen, die diese Methode immer entfernt.

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const myText = document.getElementById("myText").firstChild;

myText.replaceWithHTML(unsanitizedString, {
  sanitizer: { removeElements: ["i"] },
});
// Result is that the following replaces the current text:
// <p> def</p>
// The <i> is removed by the custom setting, and the <script> is removed by default.
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`CharacterData.replaceWithHTMLUnsafe()`](/de/docs/Web/API/CharacterData/replaceWithHTMLUnsafe)
- [`Element.replaceWithHTML()`](/de/docs/Web/API/Element/replaceWithHTML) und [`Element.replaceWithHTMLUnsafe()`](/de/docs/Web/API/Element/replaceWithHTMLUnsafe)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
