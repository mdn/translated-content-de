---
title: "CharacterData: Methode afterHTMLUnsafe()"
short-title: afterHTMLUnsafe()
slug: Web/API/CharacterData/afterHTMLUnsafe
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

> [!WARNING]
> Diese Methode interpretiert ihre Eingabe als HTML und schreibt das Ergebnis in das DOM.
> APIs wie diese werden als [Injection Sinks](/de/docs/Web/API/Trusted_Types_API#concepts_and_usage) bezeichnet. Wenn die Eingabe ursprünglich von einem Angreifer stammt, können sie für [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) ausgenutzt werden.
>
> Sie können dieses Risiko verringern, indem Sie stets `TrustedHTML`-Objekte anstelle von Zeichenfolgen übergeben und [Trusted Types erzwingen](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types).
> Weitere Informationen finden Sie unter [Sicherheitsaspekte der unsicheren Methoden](/de/docs/Web/API/HTML_Sanitizer_API#security_considerations_of_the_unsafe_methods).

> [!NOTE]
> Statt dieser Methode sollte nach Möglichkeit fast immer [`CharacterData.afterHTML()`](/de/docs/Web/API/CharacterData/afterHTML) verwendet werden, da sie [vor XSS schützt](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods).

Die Methode **`afterHTMLUnsafe()`** der Schnittstelle [`CharacterData`](/de/docs/Web/API/CharacterData) interpretiert eine HTML-Eingabe und fügt das daraus erzeugte [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) unmittelbar nach dem `CharacterData`-Knoten in die Liste der Kindknoten seines Elternknotens ein. Optional kann die Methode die Eingabe während der Verarbeitung [bereinigen](/de/docs/Web/API/HTML_Sanitizer_API).

## Syntax

```js-nolint
afterHTMLUnsafe(input)
afterHTMLUnsafe(input, options)
```

### Parameter

- `input` {{experimental_inline}}
  - : Eine [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Instanz oder eine Zeichenfolge mit dem zu verarbeitenden HTML.
- `options` {{optional_inline}} {{experimental_inline}}
  - : Ein Optionsobjekt mit den folgenden optionalen Parametern:
    - `sanitizer` {{optional_inline}} {{experimental_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Elemente, Attribute, Kommentare und Verarbeitungsanweisungen aus der Eingabe zugelassen oder entfernt werden.
        Der Wert kann auch die Zeichenfolge `"default"` sein. In diesem Fall wird ein `Sanitizer` mit der [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration) verwendet, die vor XSS schützt.
        Wird der Parameter nicht angegeben, wird kein Sanitizer verwendet.

        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist es voraussichtlich effizienter, einen `Sanitizer` zu verwenden und ihn bei Bedarf anzupassen.
    - `runScripts` {{optional_inline}} {{experimental_inline}}
      - : Ein boolescher Wert, der angibt, ob im neu eingefügten HTML enthaltene Skripte nach dem Einfügen ausgeführt werden sollen. Der Standardwert ist `false`.

### Rückgabewert

Keiner (`undefined`).

### Ausnahmen

- {{jsxref("TypeError")}} {{experimental_inline}}
  - : Wird in folgenden Fällen ausgelöst:
    - Für `input` wird eine Zeichenfolge übergeben, obwohl [Trusted Types](/de/docs/Web/API/Trusted_Types_API) [durch eine CSP erzwungen werden](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types) und keine Standardrichtlinie definiert ist.
    - Für `options.sanitizer` wird einer der folgenden Werte übergeben:
      - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
        Ein Beispiel ist eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
      - Eine Zeichenfolge, deren Wert nicht `"default"` ist.
      - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer) noch eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) oder eine Zeichenfolge ist.
    - `options.runScripts` ist `true` oder `options.sanitizer` ist angegeben, während Trusted Types erzwungen werden und keine Standardrichtlinie `createParserOptions` definiert – selbst wenn `input` ein `TrustedHTML` ist. (Dies lässt sich vermeiden, indem Sie ein `TrustedHTMLParserOptions`-Objekt als `options` übergeben.)

- `HierarchyRequestError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der Elternknoten ein [`Document`](/de/docs/Web/API/Document), ein {{HTMLElement("html")}}-Element, ein {{HTMLElement("template")}}-Element oder ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) ohne Host ist.

## Beschreibung

Die Methode **`afterHTMLUnsafe()`** interpretiert eine HTML-Eingabe und fügt das daraus erzeugte [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) unmittelbar nach dem `CharacterData`-Knoten in die Liste der Kindknoten seines Elternknotens ein. Optional kann die Methode die Eingabe während der Verarbeitung [bereinigen](/de/docs/Web/API/HTML_Sanitizer_API).

Wenn der Knoten keinen Elternknoten hat, bewirkt die Methode nichts.

Die Methode verarbeitet HTML unter Berücksichtigung des Kontexts. Je nach Kontext können Elemente dabei verworfen oder anders angeordnet werden, beispielsweise ein {{htmlelement("col")}}-Element außerhalb eines {{htmlelement("table")}}-Elements.

Wie alle [_unsicheren_ Methoden zum Einfügen von HTML](/de/docs/Web/API/HTML_Sanitizer_API#unsafe_methods) entfernt sie keine zusätzlichen Bestandteile aus der Eingabe, sofern ihr kein Sanitizer übergeben wird, der diese entfernt. Standardmäßig führt sie jedoch keine Skripte aus, es sei denn, `runScripts: true` wird als Option übergeben.

Anders als bei [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) werden [deklarative Shadow Roots](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) aus der Eingabe in das DOM übernommen.
Definiert die HTML-Zeichenfolge mehr als einen [deklarativen Shadow Root](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) für einen bestimmten Shadow Host, wird nur der erste [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) erstellt. Nachfolgende Deklarationen werden innerhalb dieses Shadow Roots als `<template>`-Elemente verarbeitet.

### Sicherheitsaspekte

Der Zusatz „Unsafe“ im Methodennamen weist darauf hin, dass die Methode nicht erzwingt, dass alle im Hinblick auf XSS unsicheren HTML-Elemente und -Attribute entfernt werden. Daraus ergeben sich zusätzliche Sicherheitsaspekte, die in den Abschnitten [„Sicherheitsaspekte der unsicheren Methoden“](/de/docs/Web/API/HTML_Sanitizer_API#security_considerations_of_the_unsafe_methods) und [„Wann sollten die unsicheren Methoden verwendet werden?“](/de/docs/Web/API/HTML_Sanitizer_API#when_should_the_unsafe_methods_be_used) der Sanitizer-API beschrieben werden.

## Beispiele

> [!NOTE]
> Die Seite zu [`setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe#examples) enthält weitere Beispiele, darunter ein interaktives Beispiel, die sich auch auf die Verwendung von `afterHTMLUnsafe()` übertragen lassen.

### `afterHTMLUnsafe()` mit Trusted Types

Um das XSS-Risiko zu verringern, erstellen wir zunächst aus der Zeichenfolge mit dem HTML ein `TrustedHTML`-Objekt und übergeben dieses anschließend an `afterHTMLUnsafe()`.
Da Trusted Types noch nicht von allen Browsern unterstützt werden, definieren wir den [Trusted Types Tinyfill](/de/docs/Web/API/Trusted_Types_API#trusted_types_tinyfill).
Dieser dient als transparenter Ersatz für die Trusted Types JavaScript-API:

```js
if (typeof trustedTypes === "undefined")
  trustedTypes = { createPolicy: (n, rules) => rules };
```

Als Nächstes erstellen wir eine [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy), die eine [`createHTML()`](/de/docs/Web/API/TrustedTypePolicy/createHTML)-Funktion definiert, um eine Eingabezeichenfolge in [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Instanzen umzuwandeln.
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

Nachdem wir `trustedHTML` erstellt haben, zeigt der folgende Code, wie Sie es mit `afterHTMLUnsafe()` verwenden können.
Da die Eingabe bereits durch die Umwandlungsfunktion verarbeitet wurde, übergeben wir der Methode keinen Sanitizer.

```js
// Get the myText child from the id "myText"
const myText = document.getElementById("myText").firstChild;

// afterHTMLUnsafe() with no sanitizer
myText.afterHTMLUnsafe(trustedHTML);
```

### `afterHTMLUnsafe()` ohne Trusted Types verwenden

Dieses Beispiel zeigt die Verwendung ohne Trusted Types. Deshalb übergeben wir Sanitizer-Argumente.

Der Code erstellt eine nicht vertrauenswürdige Zeichenfolge und zeigt mehrere Möglichkeiten, der Methode einen Sanitizer zu übergeben.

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

Dieses Beispiel zeigt, wie Skripte mithilfe der Option `runScripts` ausgeführt werden können. Verwenden Sie diese Möglichkeit mit Bedacht.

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
