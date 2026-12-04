---
title: "CharacterData: Methode beforeHTMLUnsafe()"
short-title: beforeHTMLUnsafe()
slug: Web/API/CharacterData/beforeHTMLUnsafe
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

> [!WARNING]
> Diese Methode parst ihre Eingabe als HTML und schreibt das Ergebnis in das DOM.
> APIs wie diese werden als [Injection Sinks](/de/docs/Web/API/Trusted_Types_API#concepts_and_usage) bezeichnet. Sie können einen Angriffsweg für [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) bieten, wenn die Eingabe ursprünglich von einem Angreifer stammt.
>
> Sie können dieses Risiko verringern, indem Sie statt Zeichenfolgen immer `TrustedHTML`-Objekte übergeben und die [Verwendung von Trusted Types erzwingen](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types).
> Weitere Informationen finden Sie unter [Sicherheitsaspekte der unsicheren Methoden](/de/docs/Web/API/HTML_Sanitizer_API#security_considerations_of_the_unsafe_methods).

> [!NOTE]
> Statt dieser Methode sollten Sie fast immer [`CharacterData.beforeHTML()`](/de/docs/Web/API/CharacterData/beforeHTML) verwenden, sofern sie unterstützt wird, da sie immer [XSS-sicher](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods) ist.

Die Methode **`beforeHTMLUnsafe()`** der Schnittstelle [`CharacterData`](/de/docs/Web/API/CharacterData) parst eine HTML-Eingabe in ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt dieses in die Liste der Kindknoten des übergeordneten Knotens von `CharacterData` ein, unmittelbar vor `CharacterData`. Optional kann die Methode die Eingabe während des Parsens [bereinigen](/de/docs/Web/API/HTML_Sanitizer_API).

## Syntax

```js-nolint
beforeHTMLUnsafe(input)
beforeHTMLUnsafe(input, options)
```

### Parameter

- `input` {{experimental_inline}}
  - : Eine [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Instanz oder eine Zeichenfolge mit dem zu parsenden HTML.
- `options` {{optional_inline}} {{experimental_inline}}
  - : Ein Optionsobjekt mit den folgenden optionalen Parametern:
    - `sanitizer` {{optional_inline}} {{experimental_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Elemente, Attribute, Kommentare und Verarbeitungsanweisungen der Eingabe zugelassen oder entfernt werden.
        Der Wert kann auch die Zeichenfolge `"default"` sein. In diesem Fall wird ein `Sanitizer` mit der (XSS-sicheren) [Standardkonfiguration für die Bereinigung](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration) angewendet.
        Wenn kein Wert angegeben wird, findet keine Bereinigung statt.

        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist es voraussichtlich effizienter, einen `Sanitizer` zu verwenden und ihn bei Bedarf anzupassen.
    - `runScripts` {{optional_inline}} {{experimental_inline}}
      - : Ein boolescher Wert, der angibt, ob Skripte im neu eingefügten HTML nach dem Einfügen ausgeführt werden sollen. Der Standardwert ist `false`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird ausgelöst, wenn:
    - für `input` eine Zeichenfolge übergeben wird, obwohl [Trusted Types](/de/docs/Web/API/Trusted_Types_API) [durch eine CSP erzwungen werden](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types) und keine Standardrichtlinie definiert ist.
    - für `options.sanitizer` Folgendes übergeben wird:
      - eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
        Ein Beispiel ist eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
      - eine Zeichenfolge, deren Wert nicht `"default"` ist.
      - ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer) noch eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) oder eine Zeichenfolge ist.
    - `options.runScripts` den Wert `true` hat oder `options.sanitizer` angegeben ist, während Trusted Types erzwungen werden und keine Standardrichtlinie `createParserOptions` definiert – selbst wenn die Eingabe ein `TrustedHTML` ist. (Dies lässt sich vermeiden, indem Sie ein `TrustedHTMLParserOptions`-Objekt als Optionen übergeben.)

- `HierarchyRequestError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der übergeordnete Knoten ein [`Document`](/de/docs/Web/API/Document), ein {{HTMLElement("html")}}-Element, ein {{HTMLElement("template")}}-Element oder ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) ohne Host ist.

## Beschreibung

Die Methode **`beforeHTMLUnsafe()`** parst eine HTML-Eingabe in ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt dieses in die Liste der Kindknoten des übergeordneten Knotens von `CharacterData` ein, unmittelbar vor `CharacterData`. Optional kann die Methode die Eingabe während des Parsens [bereinigen](/de/docs/Web/API/HTML_Sanitizer_API).

Die Methode bewirkt nichts, wenn der Knoten keinen übergeordneten Knoten hat.

Die Methode verwendet kontextabhängiges HTML-Parsing. Dabei können Elemente je nach Parsing-Kontext verworfen oder umgeordnet werden (beispielsweise ein {{htmlelement("col")}}-Element außerhalb eines {{htmlelement("table")}}-Elements).

Wie alle [_unsicheren_ Methoden zum Setzen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#unsafe_methods) entfernt sie keine zusätzlichen Bestandteile aus der Eingabe, sofern ihr kein `sanitizer` übergeben wird, der diese entfernt. Standardmäßig führt sie jedoch keine Skripte aus, es sei denn, `runScripts: true` wird als Option angegeben.

Anders als bei [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) werden [deklarative Shadow Roots](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) aus der Eingabe in das DOM geparst.
Wenn die HTML-Zeichenfolge für einen bestimmten Shadow Host mehr als einen [deklarativen Shadow Root](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) definiert, wird nur der erste [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) erstellt. Nachfolgende Deklarationen werden als `<template>`-Elemente innerhalb dieses Shadow Roots geparst.

### Sicherheitsaspekte

Der Zusatz „Unsafe“ im Methodennamen weist darauf hin, dass die Methode nicht das Entfernen aller HTML-Elemente und -Attribute erzwingt, die im Hinblick auf XSS unsicher sind. Daraus ergeben sich zusätzliche Sicherheitsaspekte, die in den Abschnitten [„Sicherheitsaspekte der unsicheren Methoden“](/de/docs/Web/API/HTML_Sanitizer_API#security_considerations_of_the_unsafe_methods) und [„Wann sollten die unsicheren Methoden verwendet werden?“](/de/docs/Web/API/HTML_Sanitizer_API#when_should_the_unsafe_methods_be_used) der Sanitizer-API beschrieben werden.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel. Sie zeigen ähnliche Verwendungsmöglichkeiten wie bei `beforeHTMLUnsafe()`.

### `beforeHTMLUnsafe()` mit Trusted Types

Um das XSS-Risiko zu verringern, erstellen wir zunächst aus der Zeichenfolge mit dem HTML ein `TrustedHTML`-Objekt und übergeben dieses anschließend an `beforeHTMLUnsafe()`.
Da Trusted Types noch nicht von allen Browsern unterstützt werden, definieren wir das [Trusted Types Tinyfill](/de/docs/Web/API/Trusted_Types_API#trusted_types_tinyfill).
Es dient als transparenter Ersatz für die Trusted Types JavaScript-API:

```js
if (typeof trustedTypes === "undefined")
  trustedTypes = { createPolicy: (n, rules) => rules };
```

Als Nächstes erstellen wir eine [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy), die eine [`createHTML()`](/de/docs/Web/API/TrustedTypePolicy/createHTML)-Methode definiert, um eine Eingabezeichenfolge in [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Instanzen umzuwandeln.
Implementierungen von `createHTML()` verwenden üblicherweise eine Bibliothek wie [DOMPurify](https://github.com/cure53/DOMPurify), um die Eingabe wie unten gezeigt zu bereinigen:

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

Nachdem wir `trustedHTML` erstellt haben, zeigt der folgende Code, wie Sie es mit `beforeHTMLUnsafe()` verwenden können.
Die Eingabe wurde bereits durch die Transformationsfunktion verarbeitet. Deshalb übergeben wir der Methode keinen `sanitizer`.

```js
// Get the myText child from the id "myText"
const myText = document.getElementById("myText").firstChild;

// beforeHTMLUnsafe() with no sanitizer
myText.beforeHTMLUnsafe(trustedHTML);
```

### `beforeHTMLUnsafe()` ohne Trusted Types verwenden

Dieses Beispiel zeigt den Fall, dass wir keine Trusted Types verwenden und daher Argumente zur Bereinigung übergeben.

Der Code erstellt eine nicht vertrauenswürdige Zeichenfolge und zeigt verschiedene Möglichkeiten, der Methode einen `sanitizer` zu übergeben.

```js
// The potentially malicious string
const untrustedString = "abc <script>alert(1)<" + "/script> def";

// Get the myText child from the id "myText"
const myText = document.getElementById("myText").firstChild;

// Define custom Sanitizer and use in beforeHTMLUnsafe()
// This allows only elements: div, p, button, script
const sanitizer1 = new Sanitizer({
  elements: ["div", "p", "button", "script"],
});
myText.beforeHTMLUnsafe(untrustedString, { sanitizer: sanitizer1 });

// Define custom SanitizerConfig within beforeHTMLUnsafe()
// Removes the <script> element but allows other potentially unsafe elements and attributes.
myText.beforeHTMLUnsafe(untrustedString, {
  sanitizer: { removeElements: ["script"] },
});
```

### `runScripts` mit `beforeHTMLUnsafe()` verwenden

Dieses Beispiel zeigt, wie wir mit der Option `runScripts` die Ausführung von Skripten zulassen. Verwenden Sie diese Option mit Vorsicht.

```js
// HTML from a trusted source
const htmlString = "<script src='example.js'></script><p>Other content</p>";

// Get the myText child from the id "myText"
const myText = document.getElementById("myText").firstChild;

// No sanitizer is passed, so the <script> element is kept
// and also executes the script after insertion.
myText.beforeHTMLUnsafe(htmlString, {
  runScripts: true,
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`CharacterData.beforeHTML()`](/de/docs/Web/API/CharacterData/beforeHTML)
- [`Element.beforeHTML()`](/de/docs/Web/API/Element/beforeHTML) und [`Element.beforeHTMLUnsafe()`](/de/docs/Web/API/Element/beforeHTMLUnsafe)
- [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe)
- [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
