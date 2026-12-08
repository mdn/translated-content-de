---
title: "CharacterData: Methode afterHTMLUnsafe()"
short-title: afterHTMLUnsafe()
slug: Web/API/CharacterData/afterHTMLUnsafe
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("DOM")}}{{SeeCompatTable}}

> [!WARNING]
> Diese Methode parst ihre Eingabe als HTML und schreibt das Ergebnis in das DOM.
> APIs wie diese gelten als [Injektionsstellen](/de/docs/Web/API/Trusted_Types_API#concepts_and_usage) und können ein Einfallstor für [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) sein, wenn die Eingabe ursprünglich von einem Angreifer stammt.
>
> Sie können dieses Risiko verringern, indem Sie stets `TrustedHTML`-Objekte statt Zeichenfolgen übergeben und [Trusted Types erzwingen](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types).
> Weitere Informationen finden Sie unter [Sicherheitsaspekte der unsicheren Methoden](/de/docs/Web/API/HTML_Sanitizer_API#security_considerations_of_the_unsafe_methods).

> [!NOTE]
> Sofern unterstützt, sollte fast immer [`CharacterData.afterHTML()`](/de/docs/Web/API/CharacterData/afterHTML) statt dieser Methode verwendet werden, da sie stets [XSS-sicher](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods) ist.

Die Methode **`afterHTMLUnsafe()`** der Schnittstelle [`CharacterData`](/de/docs/Web/API/CharacterData) parst eine HTML-Eingabe in ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt dieses direkt nach dem `CharacterData`-Knoten in die Liste der Kindknoten seines Elternknotens ein. Die Methode kann die Eingabe während des Parsens optional [bereinigen](/de/docs/Web/API/HTML_Sanitizer_API).

## Syntax

```js-nolint
afterHTMLUnsafe(input)
afterHTMLUnsafe(input, options)
```

### Parameter

- `input` {{experimental_inline}}
  - : Eine [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Instanz oder eine Zeichenfolge mit dem zu parsenden HTML.
- `options` {{optional_inline}} {{experimental_inline}}
  - : Ein Optionsobjekt mit den folgenden optionalen Parametern:
    - `sanitizer` {{optional_inline}} {{experimental_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Elemente, Attribute, Kommentare und Verarbeitungsanweisungen der Eingabe zugelassen oder entfernt werden.
        Der Wert kann auch die Zeichenfolge `"default"` sein. Dadurch wird ein `Sanitizer` mit der (XSS-sicheren) [Standardkonfiguration für die Bereinigung](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration) angewendet.
        Wird kein Wert angegeben, erfolgt keine Bereinigung.

        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist es voraussichtlich effizienter, einen `Sanitizer` zu verwenden und ihn bei Bedarf anzupassen.
    - `runScripts` {{optional_inline}} {{experimental_inline}}
      - : Ein boolescher Wert, der angibt, ob Skripte im neu eingefügten HTML nach dem Einfügen ausgeführt werden sollen. Der Standardwert ist `false`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird in folgenden Fällen ausgelöst:
    - An `input` wird eine Zeichenfolge übergeben, obwohl [Trusted Types](/de/docs/Web/API/Trusted_Types_API) [durch eine CSP erzwungen werden](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types) und keine Standardrichtlinie definiert ist.
    - An `options.sanitizer` wird einer der folgenden Werte übergeben:
      - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
        Beispielsweise eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
      - Eine Zeichenfolge mit einem anderen Wert als `"default"`.
      - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer) noch eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) oder eine Zeichenfolge ist.
    - `options.runScripts` ist `true` oder `options.sanitizer` ist angegeben, während Trusted Types erzwungen werden und keine Standardrichtlinie `createParserOptions` definiert – selbst wenn `input` ein `TrustedHTML` ist. (Durch die Übergabe von `TrustedHTMLParserOptions` als Optionen lässt sich dies vermeiden.)

- `HierarchyRequestError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der Elternknoten ein [`Document`](/de/docs/Web/API/Document), ein {{HTMLElement("html")}}-Element, ein {{HTMLElement("template")}}-Element oder ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) ohne Host ist.

## Beschreibung

Die Methode **`afterHTMLUnsafe()`** parst eine HTML-Eingabe in ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt dieses direkt nach dem `CharacterData`-Knoten in die Liste der Kindknoten seines Elternknotens ein. Die Methode kann die Eingabe während des Parsens optional [bereinigen](/de/docs/Web/API/HTML_Sanitizer_API).

Wenn der Knoten keinen Elternknoten hat, bewirkt die Methode nichts.

Die Methode verwendet kontextabhängiges HTML-Parsing. Dabei können Elemente je nach Parsing-Kontext verworfen oder neu angeordnet werden (beispielsweise ein {{htmlelement("col")}}-Element außerhalb eines {{htmlelement("table")}}-Elements).

Wie alle [_unsicheren_ Methoden zum Einfügen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#unsafe_methods) entfernt sie keine zusätzlichen Bestandteile aus ihrer Eingabe, sofern ihr nicht ein `Sanitizer` übergeben wird, der diese entfernt. Skripte werden jedoch standardmäßig nicht ausgeführt, es sei denn, `runScripts: true` wird als Option angegeben.

Anders als bei [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) werden [deklarative Shadow Roots](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) in der Eingabe in das DOM geparst.
Wenn die HTML-Zeichenfolge für einen bestimmten Shadow-Host mehr als einen [deklarativen Shadow Root](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) definiert, wird nur der erste [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) erstellt. Nachfolgende Deklarationen werden als `<template>`-Elemente innerhalb dieses Shadow Roots geparst.

### Sicherheitsaspekte

Der Namenszusatz „Unsafe“ weist darauf hin, dass die Methode nicht dafür sorgt, dass alle im Hinblick auf XSS unsicheren HTML-Elemente und -Attribute entfernt werden. Daraus ergeben sich zusätzliche Sicherheitsaspekte, die in den Abschnitten [„Sicherheitsaspekte der unsicheren Methoden“](/de/docs/Web/API/HTML_Sanitizer_API#security_considerations_of_the_unsafe_methods) und [„Wann sollten die unsicheren Methoden verwendet werden?“](/de/docs/Web/API/HTML_Sanitizer_API#when_should_the_unsafe_methods_be_used) der Sanitizer-API erläutert werden.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel. Sie zeigen eine ähnliche Verwendung wie bei `afterHTMLUnsafe()`.

### `afterHTMLUnsafe()` mit Trusted Types

Um das XSS-Risiko zu verringern, erstellen wir zunächst aus der HTML-Zeichenfolge ein `TrustedHTML`-Objekt und übergeben dieses anschließend an `afterHTMLUnsafe()`.
Da Trusted Types noch nicht von allen Browsern unterstützt werden, definieren wir das [Trusted-Types-Tinyfill](/de/docs/Web/API/Trusted_Types_API#trusted_types_tinyfill).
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

Nachdem wir `trustedHTML` erstellt haben, zeigt der folgende Code, wie Sie es mit `afterHTMLUnsafe()` verwenden können.
Die Eingabe wurde bereits von der Transformationsfunktion verarbeitet, daher übergeben wir der Methode keinen `Sanitizer`.

```js
// Get the myText child from the id "myText"
const myText = document.getElementById("myText").firstChild;

// afterHTMLUnsafe() with no sanitizer
myText.afterHTMLUnsafe(trustedHTML);
```

### `afterHTMLUnsafe()` ohne Trusted Types verwenden

Dieses Beispiel zeigt den Fall, dass wir keine Trusted Types verwenden und daher Argumente zur Bereinigung übergeben.

Der Code erstellt eine nicht vertrauenswürdige Zeichenfolge und zeigt verschiedene Möglichkeiten, der Methode einen `Sanitizer` zu übergeben.

```js
// The potentially malicious string
const untrustedString = "abc <script>alert(1)<" + "/script> def";

// Get the myText child from the id "myText"
const myText = document.getElementById("myText").firstChild;

// Define custom Sanitizer and use in afterHTMLUnsafe()
// This allows only elements: div, p, button, script
const sanitizer1 = new Sanitizer({
  elements: ["div", "p", "button", "script"],
});
myText.afterHTMLUnsafe(untrustedString, { sanitizer: sanitizer1 });

// Define custom SanitizerConfig within afterHTMLUnsafe()
// Removes the <script> element but allows other potentially unsafe elements and attributes.
myText.afterHTMLUnsafe(untrustedString, {
  sanitizer: { removeElements: ["script"] },
});
```

### `afterHTMLUnsafe()` mit `runScripts` verwenden

Dieses Beispiel zeigt, wie mit der Option `runScripts` die Ausführung von Skripten zugelassen wird. Diese Option sollte mit Vorsicht verwendet werden.

```js
// HTML from a trusted source
const htmlString = "<script src='example.js'></script><p>Other content</p>";

// Get the myText child from the id "myText"
const myText = document.getElementById("myText").firstChild;

// No sanitizer is passed, so the <script> element is kept
// and also executes the script after insertion.
myText.afterHTMLUnsafe(htmlString, {
  runScripts: true,
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`CharacterData.afterHTML()`](/de/docs/Web/API/CharacterData/afterHTML)
- [`Element.afterHTML()`](/de/docs/Web/API/Element/afterHTML) und [`Element.afterHTMLUnsafe()`](/de/docs/Web/API/Element/afterHTMLUnsafe)
- [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe)
- [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
