---
title: "Dokument: Statische Methode parseHTML()"
short-title: parseHTML()
slug: Web/API/Document/parseHTML_static
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

Die statische Methode **`parseHTML()`** des [`Document`](/de/docs/Web/API/Document)-Objekts ist eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods). Sie parst und bereinigt einen HTML-String mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) und erstellt daraus eine neue [`Document`](/de/docs/Web/API/Document)-Instanz.

## Syntax

```js-nolint
Document.parseHTML(input)
Document.parseHTML(input, options)
```

### Parameter

- `input`
  - : Ein String mit HTML, das bereinigt und in die Shadow Root eingefügt werden soll.
- `options` {{optional_inline}}
  - : Ein Optionsobjekt mit den folgenden optionalen Parametern:
    - `sanitizer`
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Elemente der Eingabe zugelassen oder entfernt werden, oder der String `"default"` für die [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).
        Die Methode entfernt alle XSS-unsicheren Elemente und Attribute, selbst wenn der Sanitizer sie zulässt.
        Wenn nichts angegeben wird, kommt die Standardkonfiguration von `Sanitizer` zum Einsatz.

        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist es voraussichtlich effizienter, einen `Sanitizer` zu verwenden und ihn bei Bedarf anzupassen.

### Rückgabewert

Ein [`Document`](/de/docs/Web/API/Document).

### Ausnahmen

- {{jsxref("TypeError")}}
  - : Wird ausgelöst, wenn für `options.sanitizer` einer der folgenden Werte übergeben wird:
    - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
      Beispielsweise eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
    - Ein String mit einem anderen Wert als `"default"`.
    - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- noch ein [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt und auch kein String ist.

## Beschreibung

Die Methode **`parseHTML()`** parst und bereinigt einen HTML-String mithilfe der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API), um eine neue XSS-sichere [`Document`](/de/docs/Web/API/Document)-Instanz zu erstellen.

Das resultierende `Document` hat den [Inhaltstyp](/de/docs/Web/API/Document/contentType) „text/html“, den [Zeichensatz](/de/docs/Web/API/Document/characterSet) UTF-8 und die URL „about:blank“.

Die Methode verwendet dieselbe Bereinigungslogik wie alle anderen [XSS-sicheren HTML-Setter](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Das eingegebene HTML kann [deklarative Shadow Roots](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) enthalten. Wenn der HTML-String mehr als eine [deklarative Shadow Root](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) für einen bestimmten Shadow Host definiert, wird nur die erste [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) erstellt. Nachfolgende Deklarationen werden als {{htmlelement("template")}}-Elemente innerhalb dieser Shadow Root geparst.

Verwenden Sie `parseHTML()` anstelle von [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static), sofern Sie nicht ausdrücklich unsichere Elemente und Attribute zulassen müssen.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [`Element.setHTML()`](/de/docs/Web/API/Element/setHTML) und [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe)
- [`ShadowRoot.setHTML()`](/de/docs/Web/API/ShadowRoot/setHTML) und [`ShadowRoot.setHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/setHTMLUnsafe)
- [`DOMParser.parseFromString()`](/de/docs/Web/API/DOMParser/parseFromString) zum Parsen von HTML oder XML in einen DOM-Baum
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
