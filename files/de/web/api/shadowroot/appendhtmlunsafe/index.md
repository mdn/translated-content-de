---
title: "ShadowRoot: Methode appendHTMLUnsafe()"
short-title: appendHTMLUnsafe()
slug: Web/API/ShadowRoot/appendHTMLUnsafe
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

> [!WARNING]
> Diese Methode parst ihre Eingabe als HTML und schreibt das Ergebnis in das DOM.
> APIs wie diese werden als [Injection-Sinks](/de/docs/Web/API/Trusted_Types_API#concepts_and_usage) bezeichnet und können einen Angriffsvektor für [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) darstellen, wenn die Eingabe ursprünglich von einem Angreifer stammt.
>
> Sie können dieses Risiko verringern, indem Sie statt Strings immer `TrustedHTML`-Objekte übergeben und [Trusted Types erzwingen](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types).
> Weitere Informationen finden Sie unter [Sicherheitsaspekte der unsicheren Methoden](/de/docs/Web/API/HTML_Sanitizer_API#security_considerations_of_the_unsafe_methods).

> [!NOTE]
> Statt dieser Methode sollten Sie fast immer [`ShadowRoot.appendHTML()`](/de/docs/Web/API/ShadowRoot/appendHTML) verwenden, sofern sie unterstützt wird, da sie stets [XSS-sicher](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods) ist.

Die Methode **`appendHTMLUnsafe()`** der Schnittstelle [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) parst eine HTML-Eingabe in ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt es nach dem letzten Kindknoten des `ShadowRoot` ein. Optional kann die Methode die Eingabe während des Parsens [bereinigen](/de/docs/Web/API/HTML_Sanitizer_API).

## Syntax

```js-nolint
appendHTMLUnsafe(input)
appendHTMLUnsafe(input, options)
```

### Parameter

- `input` {{experimental_inline}}
  - : Eine [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Instanz oder ein String, der das zu parsende HTML enthält.
- `options` {{optional_inline}} {{experimental_inline}}
  - : Ein Optionsobjekt mit den folgenden optionalen Parametern:
    - `sanitizer` {{optional_inline}} {{experimental_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Elemente, Attribute, Kommentare und Verarbeitungsanweisungen der Eingabe zugelassen oder entfernt werden.
        Alternativ kann dies ein String mit dem Wert `"default"` sein. Dadurch wird ein `Sanitizer` mit der (XSS-sicheren) [Standardkonfiguration für Sanitizer](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration) angewendet.
        Wenn der Parameter nicht angegeben wird, wird kein Sanitizer verwendet.

        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist es voraussichtlich effizienter, einen `Sanitizer` zu verwenden und ihn bei Bedarf anzupassen.
    - `runScripts` {{optional_inline}} {{experimental_inline}}
      - : Ein boolescher Wert, der angibt, ob im neu eingefügten HTML enthaltene Skripte nach dem Einfügen ausgeführt werden sollen. Der Standardwert ist `false`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird in folgenden Fällen ausgelöst:
    - An `input` wird ein String übergeben, obwohl [Trusted Types](/de/docs/Web/API/Trusted_Types_API) [durch eine CSP erzwungen werden](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types) und keine Standardrichtlinie definiert ist.
    - An `options.sanitizer` wird Folgendes übergeben:
      - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
        Ein Beispiel dafür ist eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
      - Ein String, dessen Wert nicht `"default"` ist.
      - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer) noch eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) noch ein String ist.
    - `options.runScripts` ist `true` oder `options.sanitizer` ist angegeben, während Trusted Types erzwungen werden und keine Standardrichtlinie `createParserOptions` definiert – selbst wenn `input` ein `TrustedHTML` ist. (Wenn Sie ein `TrustedHTMLParserOptions` als Optionen übergeben, wird dies vermieden.)

## Beschreibung

Die Methode **`appendHTMLUnsafe()`** parst eine HTML-Eingabe in ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) und fügt es nach dem letzten Kindknoten des `ShadowRoot` ein. Optional kann die Methode die Eingabe während des Parsens [bereinigen](/de/docs/Web/API/HTML_Sanitizer_API).

Die Methode verwendet kontextabhängiges HTML-Parsing. Dabei können Elemente je nach Parsing-Kontext verworfen oder umgeordnet werden (beispielsweise ein {{htmlelement("col")}}-Element außerhalb eines {{htmlelement("table")}}-Elements).

Wie alle [_unsicheren_ Methoden zum Setzen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#unsafe_methods) entfernt sie keine weiteren Bestandteile aus der Eingabe, sofern ihr kein Sanitizer übergeben wird, der diese entfernt. Standardmäßig führt sie jedoch keine Skripte aus, es sei denn, `runScripts: true` wird als Option angegeben.

Anders als bei [`ShadowRoot.innerHTML`](/de/docs/Web/API/ShadowRoot/innerHTML) werden [deklarative Shadow Roots](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) in der Eingabe in das DOM geparst.
Wenn der HTML-String für einen bestimmten Shadow Host mehr als einen [deklarativen Shadow Root](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) definiert, wird nur der erste [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) erstellt. Nachfolgende Deklarationen werden als `<template>`-Elemente innerhalb dieses Shadow Roots geparst.

### Sicherheitsaspekte

Das Suffix „Unsafe“ im Methodennamen weist darauf hin, dass die Methode nicht das Entfernen aller im Hinblick auf XSS unsicheren HTML-Elemente und -Attribute erzwingt. Daraus ergeben sich zusätzliche Sicherheitsaspekte, die in den Abschnitten [„Sicherheitsaspekte der unsicheren Methoden“](/de/docs/Web/API/HTML_Sanitizer_API#security_considerations_of_the_unsafe_methods) und [„Wann sollten die unsicheren Methoden verwendet werden?“](/de/docs/Web/API/HTML_Sanitizer_API#when_should_the_unsafe_methods_be_used) der Sanitizer-API erläutert werden.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel. Diese ähneln der Verwendung von `appendHTMLUnsafe()`.

### `appendHTMLUnsafe()` mit Trusted Types

Um das XSS-Risiko zu verringern, erstellen wir zunächst aus dem String mit dem HTML ein `TrustedHTML`-Objekt und übergeben dieses anschließend an `appendHTMLUnsafe()`.
Da Trusted Types noch nicht von allen Browsern unterstützt werden, definieren wir das [Trusted Types Tinyfill](/de/docs/Web/API/Trusted_Types_API#trusted_types_tinyfill).
Es dient als transparenter Ersatz für die Trusted Types JavaScript API:

```js
if (typeof trustedTypes === "undefined")
  trustedTypes = { createPolicy: (n, rules) => rules };
```

Als Nächstes erstellen wir eine [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy), die eine [`createHTML()`](/de/docs/Web/API/TrustedTypePolicy/createHTML)-Funktion definiert, um einen Eingabestring in [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Instanzen umzuwandeln.
Implementierungen von `createHTML()` verwenden üblicherweise eine Bibliothek wie [DOMPurify](https://github.com/cure53/DOMPurify), um die Eingabe wie unten gezeigt zu bereinigen:

```js
const policy = trustedTypes.createPolicy("my-policy", {
  createHTML: (input) => DOMPurify.sanitize(input),
});
```

Anschließend verwenden wir dieses `policy`-Objekt, um aus dem potenziell unsicheren Eingabestring ein `TrustedHTML`-Objekt zu erstellen:

```js
// The potentially malicious string
const untrustedString = "abc <script>alert(1)<" + "/script> def";
// Create a TrustedHTML instance using the policy
const trustedHTML = policy.createHTML(untrustedString);
```

Nachdem wir `trustedHTML` erstellt haben, zeigt der folgende Code, wie Sie es mit `appendHTMLUnsafe()` verwenden können.
Die Eingabe wurde bereits von der Transformationsfunktion verarbeitet. Deshalb übergeben wir der Methode keinen Sanitizer.

```js
// Get the target Element with id "target"
const target = document.getElementById("target");

// appendHTMLUnsafe() with no sanitizer
target.appendHTMLUnsafe(trustedHTML);
```

### `appendHTMLUnsafe()` ohne Trusted Types verwenden

Dieses Beispiel zeigt die Verwendung ohne Trusted Types. Daher übergeben wir Argumente für den Sanitizer.

Der Code erstellt einen nicht vertrauenswürdigen String und zeigt verschiedene Möglichkeiten, der Methode einen Sanitizer zu übergeben.

```js
// The potentially malicious string
const untrustedString = "abc <script>alert(1)<" + "/script> def";

// Get the target Element with id "target"
const target = document.getElementById("target");

// Define custom Sanitizer and use in appendHTMLUnsafe()
// This allows only elements: div, p, button, script
const sanitizer1 = new Sanitizer({
  elements: ["div", "p", "button", "script"],
});
target.appendHTMLUnsafe(untrustedString, { sanitizer: sanitizer1 });

// Define custom SanitizerConfig within appendHTMLUnsafe()
// Removes the <script> element but allows other potentially unsafe elements and attributes.
target.appendHTMLUnsafe(untrustedString, {
  sanitizer: { removeElements: ["script"] },
});
```

### `appendHTMLUnsafe()` mit `runScripts` verwenden

Dieses Beispiel zeigt, wie Sie mit der Option `runScripts` die Ausführung von Skripten zulassen. Verwenden Sie diese Option mit Vorsicht.

```js
// HTML from a trusted source
const htmlString = "<script src='example.js'></script><p>Other content</p>";

// Get the target Element with id "target"
const target = document.getElementById("target");

// No sanitizer is passed, so the <script> element is kept
// and also executes the script after insertion.
target.appendHTMLUnsafe(htmlString, {
  runScripts: true,
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`ShadowRoot.appendHTML()`](/de/docs/Web/API/ShadowRoot/appendHTML)
- [`ShadowRoot.appendHTML()`](/de/docs/Web/API/ShadowRoot/appendHTML) und [`ShadowRoot.appendHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/appendHTMLUnsafe)
- [`ShadowRoot.setHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/setHTMLUnsafe)
- [`ShadowRoot.innerHTML`](/de/docs/Web/API/ShadowRoot/innerHTML)
- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) und [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
