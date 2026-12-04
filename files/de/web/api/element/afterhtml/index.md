---
title: "Element: afterHTML()-Methode"
short-title: afterHTML()
slug: Web/API/Element/afterHTML
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

Die **`afterHTML()`**-Methode der [`Element`](/de/docs/Web/API/Element)-Schnittstelle ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie verwendet die [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API), um einen HTML-String zu parsen und zu bereinigen, und fügt das Ergebnis als [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) in die Liste der Kindknoten des übergeordneten Knotens von `Element` ein – unmittelbar nach `Element`.

## Syntax

```js-nolint
afterHTML(input)
afterHTML(input, options)
```

### Parameter

- `input` {{experimental_inline}}
  - : Ein String mit dem HTML, das bereinigt und eingefügt werden soll.
- `options` {{optional_inline}} {{experimental_inline}}
  - : Ein Optionsobjekt mit den folgenden optionalen Parametern:
    - `sanitizer` {{optional_inline}} {{experimental_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Bestandteile der Eingabe entfernt werden, oder der String `"default"` für die [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).

        Wenn diese Option weggelassen wird, kommt die Standardkonfiguration des Sanitizers zum Einsatz.
        Beachten Sie, dass ein `Sanitizer` wahrscheinlich effizienter ist als eine `SanitizerConfig`, wenn Sie dieselbe Konfiguration mehrfach verwenden.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird ausgelöst, wenn für `options.sanitizer` einer der folgenden Werte übergeben wird:
    - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
      Beispielsweise eine Konfiguration, die sowohl die Einstellungen `elements` als auch `removeElements` enthält.
    - Ein String, dessen Wert nicht `"default"` ist.
    - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer), eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) noch ein String ist.

- `HierarchyRequestError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der übergeordnete Knoten ein [`Document`](/de/docs/Web/API/Document), ein {{HTMLElement("html")}}-Element, ein {{HTMLElement("template")}}-Element oder ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) ohne Host ist. Dies unterscheidet sich von [`Element.insertAdjacentHTML`](/de/docs/Web/API/Element/insertAdjacentHTML), das bei einem [`Document`](/de/docs/Web/API/Document) als übergeordnetem Knoten `NoModificationAllowedError` auslöst.

## Beschreibung

**`afterHTML()`** ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie verwendet die [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API), um einen HTML-String zu parsen und zu bereinigen, und fügt das Ergebnis als [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) in die Liste der Kindknoten des übergeordneten Knotens von `Element` ein – unmittelbar nach dem Element.

Die Methode verwendet dieselbe Bereinigungslogik wie alle anderen [XSS-sicheren HTML-Setter](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Wenn der Knoten keinen übergeordneten Knoten hat oder der übergeordnete Knoten ein {{HTMLElement("script")}}-Element ist, geschieht nichts. Dasselbe gilt für SVG-{{SVGElement("script")}}-Elemente.

Verwenden Sie `afterHTML()` anstelle von [`Element.afterHTMLUnsafe()`](/de/docs/Web/API/Element/afterHTMLUnsafe), sofern es nicht ausdrücklich erforderlich ist, unsichere Elemente und Attribute zuzulassen.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTML()`](/de/docs/Web/API/Element/setHTML#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel, die zeigen, wie `afterHTML()` verwendet werden kann.

Diese Beispiele zeigen einige Möglichkeiten, `afterHTML()` zum Bereinigen und Einfügen eines HTML-Strings zu verwenden.

### Grundlegende Verwendung mit dem Standard-Sanitizer

Verwendung des Standard-Sanitizers:

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.afterHTML(unsanitizedString);
// Result is that the following is added after the current element:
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
target.afterHTML(unsanitizedString, { sanitizer: mySanitizer });
// Result is that the following is added after the current element:
// <p> def</p>
```

### Verwendung eines benutzerdefinierten Sanitizers mit `removeElements`

Verwendung einer benutzerdefinierten `SanitizerConfig`, die nur das {{htmlelement("i")}}-Element entfernt, zusätzlich zu anderen XSS-unsicheren Elementen und Attributen, die von dieser Methode immer entfernt werden.

```js
const unsanitizedString = "<p><i>abc</i><script>alert(1)<" + "/script> def</p>";
const target = document.getElementById("target");

target.afterHTML(unsanitizedString, {
  sanitizer: { removeElements: ["i"] },
});
// Result is that the following is added after the current element:
// <p> def</p>
// The <i> is removed by the custom setting, and the <script> is removed by default.
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Element.afterHTMLUnsafe()`](/de/docs/Web/API/Element/afterHTMLUnsafe)
- [`CharacterData.afterHTML()`](/de/docs/Web/API/CharacterData/afterHTML) und [`CharacterData.afterHTMLUnsafe()`](/de/docs/Web/API/CharacterData/afterHTMLUnsafe)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
