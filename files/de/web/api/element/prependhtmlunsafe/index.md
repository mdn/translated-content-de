---
title: "Element: Methode prependHTMLUnsafe()"
short-title: prependHTMLUnsafe()
slug: Web/API/Element/prependHTMLUnsafe
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

> [!WARNING]
> Diese Methode parst ihre Eingabe als HTML und schreibt das Ergebnis in das DOM.
> APIs wie diese werden als [Injection Sinks](/de/docs/Web/API/Trusted_Types_API#concepts_and_usage) bezeichnet. Wenn die Eingabe ursprünglich von einem Angreifer stammt, können sie einen Angriffsvektor für [Cross-Site-Scripting (XSS)](/de/docs/Web/Security/Attacks/XSS) darstellen.
>
> Sie können dieses Risiko verringern, indem Sie stets `TrustedHTML`-Objekte statt Zeichenfolgen übergeben und [Trusted Types erzwingen](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types).
> Weitere Informationen finden Sie unter [Sicherheitsaspekte der unsicheren Methoden](/de/docs/Web/API/HTML_Sanitizer_API#security_considerations_of_the_unsafe_methods).

> [!NOTE]
> Statt dieser Methode sollten Sie nach Möglichkeit fast immer [`Element.prependHTML()`](/de/docs/Web/API/Element/prependHTML) verwenden, da diese Methode stets [XSS-sicher](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods) ist.

Die Methode **`prependHTMLUnsafe()`** der Schnittstelle [`Element`](/de/docs/Web/API/Element) parst eine HTML-Eingabe zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt es vor dem ersten Kindelement in das Element ein. Optional kann die Methode die Eingabe während des Parsens [bereinigen](/de/docs/Web/API/HTML_Sanitizer_API).

## Syntax

```js-nolint
prependHTMLUnsafe(input)
prependHTMLUnsafe(input, options)
```

### Parameter

- `input` {{experimental_inline}}
  - : Eine [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Instanz oder eine Zeichenfolge, die das zu parsende HTML enthält.
- `options` {{optional_inline}} {{experimental_inline}}
  - : Ein Optionsobjekt mit den folgenden optionalen Parametern:
    - `sanitizer` {{optional_inline}} {{experimental_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Elemente, Attribute, Kommentare und Verarbeitungsanweisungen der Eingabe zugelassen oder entfernt werden.
        Der Wert kann auch die Zeichenfolge `"default"` sein. In diesem Fall wird ein `Sanitizer` mit der (XSS-sicheren) [Standardkonfiguration für Sanitizer](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration) angewendet.
        Wird der Parameter nicht angegeben, wird kein Sanitizer verwendet.

        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist es voraussichtlich effizienter, einen `Sanitizer` zu verwenden und ihn bei Bedarf anzupassen.
    - `runScripts` {{optional_inline}} {{experimental_inline}}
      - : Ein boolescher Wert, der angibt, ob Skripte im neu eingefügten HTML nach dem Einfügen ausgeführt werden sollen. Der Standardwert ist `false`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird in folgenden Fällen ausgelöst:
    - Für `input` wird eine Zeichenfolge übergeben, während [Trusted Types](/de/docs/Web/API/Trusted_Types_API) [durch eine CSP erzwungen werden](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types) und keine Standardrichtlinie definiert ist.
    - Für `options.sanitizer` wird Folgendes übergeben:
      - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
        Ein Beispiel ist eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
      - Eine Zeichenfolge, deren Wert nicht `"default"` ist.
      - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer), eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) noch eine Zeichenfolge ist.
    - `options.runScripts` ist `true` oder `options.sanitizer` ist angegeben, während Trusted Types erzwungen werden und keine Standardrichtlinie `createParserOptions` definiert – selbst wenn `input` ein `TrustedHTML` ist. (Die Übergabe von `TrustedHTMLParserOptions` als Optionen vermeidet dies.)

- `HierarchyRequestError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn das Element ein {{HTMLElement("html")}}-Element ist.

## Beschreibung

Die Methode **`prependHTMLUnsafe()`** parst eine HTML-Eingabe zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt es vor dem ersten Kindelement in das Element ein. Optional kann die Methode die Eingabe während des Parsens [bereinigen](/de/docs/Web/API/HTML_Sanitizer_API).

Bei {{HTMLElement("template")}}-Elementen wird das HTML in den Inhalt des Templates (das `DocumentFragment` des Templates) eingefügt, statt als direkte Kindelemente.

Die Methode verwendet kontextabhängiges HTML-Parsing. Dabei können Elemente je nach Parsing-Kontext verworfen oder neu angeordnet werden (beispielsweise ein {{htmlelement("col")}}-Element außerhalb eines {{htmlelement("table")}}-Elements).

Wie alle [_unsicheren_ Methoden zum Setzen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#unsafe_methods) entfernt sie keine zusätzlichen Bestandteile aus ihrer Eingabe, es sei denn, ihr wird ein Sanitizer übergeben, der sie entfernt. Skripte werden jedoch standardmäßig nicht ausgeführt, sofern nicht `runScripts: true` als Option angegeben wird.

Anders als bei [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) werden [deklarative Shadow Roots](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) in der Eingabe in das DOM geparst.
Wenn die HTML-Zeichenfolge mehr als einen [deklarativen Shadow Root](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) für einen bestimmten Shadow Host definiert, wird nur der erste [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) erstellt. Nachfolgende Deklarationen werden innerhalb dieses Shadow Roots als `<template>`-Elemente geparst.

### Sicherheitsaspekte

Der Zusatz „Unsafe“ im Methodennamen weist darauf hin, dass die Methode nicht erzwingt, dass alle hinsichtlich XSS unsicheren HTML-Elemente und -Attribute entfernt werden. Daraus ergeben sich zusätzliche Sicherheitsaspekte, die in den Abschnitten [„Sicherheitsaspekte der unsicheren Methoden“](/de/docs/Web/API/HTML_Sanitizer_API#security_considerations_of_the_unsafe_methods) und [„Wann sollten die unsicheren Methoden verwendet werden?“](/de/docs/Web/API/HTML_Sanitizer_API#when_should_the_unsafe_methods_be_used) der Sanitizer-API beschrieben werden.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel, die auch die Verwendung von `prependHTMLUnsafe()` veranschaulichen.

### `prependHTMLUnsafe()` mit Trusted Types

Um das XSS-Risiko zu verringern, erstellen wir zunächst aus der Zeichenfolge mit dem HTML ein `TrustedHTML`-Objekt und übergeben dieses dann an `prependHTMLUnsafe()`.
Da Trusted Types noch nicht von allen Browsern unterstützt werden, definieren wir den [Trusted-Types-Tinyfill](/de/docs/Web/API/Trusted_Types_API#trusted_types_tinyfill).
Dieser dient als transparenter Ersatz für die Trusted Types JavaScript API:

```js
if (typeof trustedTypes === "undefined")
  trustedTypes = { createPolicy: (n, rules) => rules };
```

Als Nächstes erstellen wir eine [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy), die eine [`createHTML()`](/de/docs/Web/API/TrustedTypePolicy/createHTML)-Methode definiert, um eine Eingabezeichenfolge in [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Instanzen umzuwandeln.
Implementierungen von `createHTML()` verwenden häufig eine Bibliothek wie [DOMPurify](https://github.com/cure53/DOMPurify), um die Eingabe wie unten gezeigt zu bereinigen:

```js
const policy = trustedTypes.createPolicy("my-policy", {
  createHTML: (input) => DOMPurify.sanitize(input),
});
```

Anschließend verwenden wir dieses `policy`-Objekt, um aus der potenziell unsicheren Eingabezeichenfolge ein `TrustedHTML`-Objekt zu erstellen:

```js
// The potentially malicious string
const untrustedString = "abc <script>alert(1)<" + "/script> def";
// Create a TrustedHTML instance using the policy
const trustedHTML = policy.createHTML(untrustedString);
```

Nachdem wir `trustedHTML` erstellt haben, zeigt der folgende Code, wie Sie es mit `prependHTMLUnsafe()` verwenden können.
Die Eingabe wurde bereits durch die Transformationsfunktion verarbeitet, daher übergeben wir der Methode keinen Sanitizer.

```js
// Get the target Element with id "target"
const target = document.getElementById("target");

// prependHTMLUnsafe() with no sanitizer
target.prependHTMLUnsafe(trustedHTML);
```

### `prependHTMLUnsafe()` ohne Trusted Types verwenden

Dieses Beispiel zeigt den Fall, in dem wir keine Trusted Types verwenden und deshalb Sanitizer-Argumente übergeben.

Der Code erstellt eine nicht vertrauenswürdige Zeichenfolge und zeigt mehrere Möglichkeiten, der Methode einen Sanitizer zu übergeben.

```js
// The potentially malicious string
const untrustedString = "abc <script>alert(1)<" + "/script> def";

// Get the target Element with id "target"
const target = document.getElementById("target");

// Define custom Sanitizer and use in prependHTMLUnsafe()
// This allows only elements: div, p, button, script
const sanitizer1 = new Sanitizer({
  elements: ["div", "p", "button", "script"],
});
target.prependHTMLUnsafe(untrustedString, { sanitizer: sanitizer1 });

// Define custom SanitizerConfig within prependHTMLUnsafe()
// Removes the <script> element but allows other potentially unsafe elements and attributes.
target.prependHTMLUnsafe(untrustedString, {
  sanitizer: { removeElements: ["script"] },
});
```

### `prependHTMLUnsafe()` mit `runScripts` verwenden

Dieses Beispiel zeigt, wie Sie mithilfe der Option `runScripts` die Ausführung von Skripten zulassen. Verwenden Sie diese Option mit Vorsicht.

```js
// HTML from a trusted source
const htmlString = "<script src='example.js'></script><p>Other content</p>";

// Get the target Element with id "target"
const target = document.getElementById("target");

// No sanitizer is passed, so the <script> element is kept
// The runScripts option is set, so the script is executed after insertion.
target.prependHTMLUnsafe(htmlString, {
  runScripts: true,
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Element.prependHTML()`](/de/docs/Web/API/Element/prependHTML)
- [`ShadowRoot.prependHTML()`](/de/docs/Web/API/ShadowRoot/prependHTML) und [`ShadowRoot.prependHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/prependHTMLUnsafe)
- [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe)
- [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
