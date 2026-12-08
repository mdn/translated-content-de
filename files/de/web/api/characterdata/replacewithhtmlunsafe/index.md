---
title: "CharacterData: Methode replaceWithHTMLUnsafe()"
short-title: replaceWithHTMLUnsafe()
slug: Web/API/CharacterData/replaceWithHTMLUnsafe
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("DOM")}}{{SeeCompatTable}}

> [!WARNING]
> Diese Methode parst ihre Eingabe als HTML und schreibt das Ergebnis in das DOM.
> APIs wie diese gelten als [Injection-Sinks](/de/docs/Web/API/Trusted_Types_API#concepts_and_usage) und können für [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) genutzt werden, wenn die Eingabe ursprünglich von einem Angreifer stammt.
>
> Sie können dieses Risiko verringern, indem Sie stets `TrustedHTML`-Objekte statt Zeichenfolgen übergeben und [Trusted Types erzwingen](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types).
> Weitere Informationen finden Sie unter [Sicherheitsaspekte der unsicheren Methoden](/de/docs/Web/API/HTML_Sanitizer_API#security_considerations_of_the_unsafe_methods).

> [!NOTE]
> Statt dieser Methode sollte nach Möglichkeit fast immer [`CharacterData.replaceWithHTML()`](/de/docs/Web/API/CharacterData/replaceWithHTML) verwendet werden, da diese Methode stets [XSS-sicher](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods) ist.

Die Methode **`replaceWithHTMLUnsafe()`** der Schnittstelle [`CharacterData`](/de/docs/Web/API/CharacterData) parst eine HTML-Eingabe zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und ersetzt damit die vorhandenen `CharacterData`. Die Methode kann die Eingabe während des Parsens optional [bereinigen](/de/docs/Web/API/HTML_Sanitizer_API).

## Syntax

```js-nolint
replaceWithHTMLUnsafe(input)
replaceWithHTMLUnsafe(input, options)
```

### Parameter

- `input` {{experimental_inline}}
  - : Eine [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Instanz oder eine Zeichenfolge, die das zu parsende HTML enthält.
- `options` {{optional_inline}} {{experimental_inline}}
  - : Ein Optionsobjekt mit den folgenden optionalen Parametern:
    - `sanitizer` {{optional_inline}} {{experimental_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Elemente, Attribute, Kommentare und Verarbeitungsanweisungen der Eingabe zulässig sind oder entfernt werden.
        Der Wert kann auch die Zeichenfolge `"default"` sein. Dadurch wird ein `Sanitizer` mit der (XSS-sicheren) [Standardkonfiguration für die Bereinigung](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration) angewendet.
        Wird kein Wert angegeben, erfolgt keine Bereinigung.

        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist es voraussichtlich effizienter, einen `Sanitizer` zu verwenden und ihn bei Bedarf anzupassen.
    - `runScripts` {{optional_inline}} {{experimental_inline}}
      - : Ein boolescher Wert, der angibt, ob Skripte im neu eingefügten HTML nach dem Einfügen ausgeführt werden sollen. Der Standardwert ist `false`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird ausgelöst, wenn:
    - für `input` eine Zeichenfolge übergeben wird, während [Trusted Types](/de/docs/Web/API/Trusted_Types_API) [durch eine CSP erzwungen werden](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types) und keine Standardrichtlinie definiert ist.
    - für `options.sanitizer` einer der folgenden Werte übergeben wird:
      - eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
        Dies gilt beispielsweise für eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
      - eine Zeichenfolge, deren Wert nicht `"default"` ist.
      - ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer) noch eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) oder eine Zeichenfolge ist.
    - `options.runScripts` den Wert `true` hat oder `options.sanitizer` angegeben ist, während Trusted Types erzwungen werden und keine Standardrichtlinie `createParserOptions` definiert – selbst wenn die Eingabe ein `TrustedHTML` ist. (Wenn Sie ein `TrustedHTMLParserOptions`-Objekt als Optionen übergeben, wird dies vermieden.)

- `HierarchyRequestError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der übergeordnete Knoten ein [`Document`](/de/docs/Web/API/Document), ein {{HTMLElement("html")}}-Element, ein {{HTMLElement("template")}}-Element oder ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) ohne Host ist.

## Beschreibung

Die Methode **`replaceWithHTMLUnsafe()`** parst eine HTML-Eingabe zu einem [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und ersetzt damit die vorhandenen `CharacterData`. Die Methode kann die Eingabe während des Parsens optional [bereinigen](/de/docs/Web/API/HTML_Sanitizer_API).

Die Methode bewirkt nichts, wenn der Knoten keinen übergeordneten Knoten hat.

Die Methode verwendet kontextabhängiges HTML-Parsing. Dabei können Elemente je nach Parsing-Kontext verworfen oder neu angeordnet werden (beispielsweise ein {{htmlelement("col")}}-Element außerhalb eines {{htmlelement("table")}}-Elements).

Wie alle [_unsicheren_ Methoden zum Setzen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#unsafe_methods) entfernt sie keine zusätzlichen Bestandteile aus der Eingabe, sofern ihr nicht ein `Sanitizer` übergeben wird, der diese entfernt. Standardmäßig führt sie jedoch keine Skripte aus, es sei denn, `runScripts: true` wird als Option angegeben.

Anders als bei [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) werden [deklarative Shadow Roots](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) in der Eingabe in das DOM geparst.
Wenn die HTML-Zeichenfolge für einen bestimmten Shadow-Host mehr als einen [deklarativen Shadow Root](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) definiert, wird nur die erste [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) erstellt. Nachfolgende Deklarationen werden innerhalb dieses Shadow Roots als `<template>`-Elemente geparst.

### Sicherheitsaspekte

Das Suffix „Unsafe“ im Methodennamen weist darauf hin, dass die Methode nicht erzwingt, dass alle im Hinblick auf XSS unsicheren HTML-Elemente und Attribute entfernt werden. Daraus ergeben sich zusätzliche Sicherheitsaspekte, die in den Abschnitten [„Sicherheitsaspekte der unsicheren Methoden“](/de/docs/Web/API/HTML_Sanitizer_API#security_considerations_of_the_unsafe_methods) und [„Wann sollten die unsicheren Methoden verwendet werden?“](/de/docs/Web/API/HTML_Sanitizer_API#when_should_the_unsafe_methods_be_used) der Sanitizer-API beschrieben werden.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel. Sie zeigen ähnliche Verwendungsmöglichkeiten wie für `replaceWithHTMLUnsafe()`.

### `replaceWithHTMLUnsafe()` mit Trusted Types

Um das XSS-Risiko zu verringern, erstellen wir zunächst aus der HTML-Zeichenfolge ein `TrustedHTML`-Objekt und übergeben dieses Objekt anschließend an `replaceWithHTMLUnsafe()`.
Da Trusted Types noch nicht von allen Browsern unterstützt werden, definieren wir den [Trusted-Types-Tinyfill](/de/docs/Web/API/Trusted_Types_API#trusted_types_tinyfill).
Dieser dient als transparenter Ersatz für die Trusted Types JavaScript-API:

```js
if (typeof trustedTypes === "undefined")
  trustedTypes = { createPolicy: (n, rules) => rules };
```

Als Nächstes erstellen wir eine [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy), die eine [`createHTML()`](/de/docs/Web/API/TrustedTypePolicy/createHTML)-Funktion definiert, um eine Eingabezeichenfolge in [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Instanzen umzuwandeln.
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

Nachdem wir `trustedHTML` erstellt haben, zeigt der folgende Code, wie Sie es mit `replaceWithHTMLUnsafe()` verwenden können.
Die Eingabe wurde bereits von der Umwandlungsfunktion verarbeitet. Daher übergeben wir der Methode keinen `Sanitizer`.

```js
// Get the myText child from the id "myText"
const myText = document.getElementById("myText").firstChild;

// replaceWithHTMLUnsafe() with no sanitizer
myText.replaceWithHTMLUnsafe(trustedHTML);
```

### `replaceWithHTMLUnsafe()` ohne Trusted Types verwenden

Dieses Beispiel zeigt den Fall, dass wir keine Trusted Types verwenden und daher Argumente für die Bereinigung übergeben.

Der Code erstellt eine nicht vertrauenswürdige Zeichenfolge und zeigt mehrere Möglichkeiten, der Methode einen `Sanitizer` zu übergeben.

```js
// The potentially malicious string
const untrustedString = "abc <script>alert(1)<" + "/script> def";

// Get the myText child from the id "myText"
const myText = document.getElementById("myText").firstChild;

// Define custom Sanitizer and use in replaceWithHTMLUnsafe()
// This allows only elements: div, p, button, script
const sanitizer1 = new Sanitizer({
  elements: ["div", "p", "button", "script"],
});
myText.replaceWithHTMLUnsafe(untrustedString, { sanitizer: sanitizer1 });

// Define custom SanitizerConfig within replaceWithHTMLUnsafe()
// Removes the <script> element but allows other potentially unsafe elements and attributes.
myText.replaceWithHTMLUnsafe(untrustedString, {
  sanitizer: { removeElements: ["script"] },
});
```

### `runScripts` mit `replaceWithHTMLUnsafe()` verwenden

Dieses Beispiel zeigt, wie wir mit der Option `runScripts` die Ausführung von Skripten zulassen. Diese Option sollte mit Vorsicht verwendet werden.

```js
// HTML from a trusted source
const htmlString = "<script src='example.js'></script><p>Other content</p>";

// Get the myText child from the id "myText"
const myText = document.getElementById("myText").firstChild;

// No sanitizer is passed, so the <script> element is kept
// and also executes the script after insertion.
myText.replaceWithHTMLUnsafe(htmlString, {
  runScripts: true,
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`CharacterData.replaceWithHTML()`](/de/docs/Web/API/CharacterData/replaceWithHTML)
- [`Element.replaceWithHTML()`](/de/docs/Web/API/Element/replaceWithHTML) und [`Element.replaceWithHTMLUnsafe()`](/de/docs/Web/API/Element/replaceWithHTMLUnsafe)
- [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe)
- [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
