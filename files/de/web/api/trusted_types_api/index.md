---
title: Trusted Types API
slug: Web/API/Trusted_Types_API
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{DefaultAPISidebar("Trusted Types API")}}{{AvailableInWorkers}}

Die **Trusted Types API** ermöglicht es Webentwicklern sicherzustellen, dass Eingaben eine benutzerdefinierte Transformationsfunktion durchlaufen haben, bevor sie an eine API übergeben werden, die diese Eingaben möglicherweise ausführt. Dies kann vor clientseitigen [Cross-Site-Scripting-Angriffen (XSS)](/de/docs/Web/Security/Attacks/XSS) schützen. In den meisten Fällen [bereinigt](/de/docs/Web/Security/Attacks/XSS#sanitization) die Transformationsfunktion die Eingaben.

## Konzepte und Verwendung

Clientseitige oder DOM-basierte XSS-Angriffe entstehen, wenn von Angreifern präparierte Daten an eine Browser-API übergeben werden, die diese Daten als Code ausführt. Solche APIs werden als [_Injection Sinks_](#injection-sink-schnittstellen) bezeichnet.

Die Trusted Types API unterscheidet drei Arten von Injection Sinks:

- **HTML Sinks**: APIs, die ihre Eingaben als HTML interpretieren, etwa [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) oder [`document.write()`](/de/docs/Web/API/Document/write). Diese APIs können JavaScript ausführen, wenn es in das HTML eingebettet ist, beispielsweise in {{htmlelement("script")}}-Tags oder Event-Handler-Attributen.
- **JavaScript Sinks**: APIs, die ihre Eingaben als JavaScript interpretieren, etwa {{jsxref("Global_Objects/eval", "eval()")}} oder [`HTMLScriptElement.text`](/de/docs/Web/API/HTMLScriptElement/text).
- **JavaScript-URL-Sinks**: APIs, die ihre Eingaben als URL eines Skripts interpretieren, etwa [`HTMLScriptElement.src`](/de/docs/Web/API/HTMLScriptElement/src).

Eine der wichtigsten Schutzmaßnahmen gegen DOM-basierte XSS-Angriffe besteht darin, Eingaben abzusichern, bevor sie an einen Injection Sink übergeben werden.

Bei der Trusted Types API definieren Entwickler ein _Policy-Objekt_. Dieses enthält Methoden, die Eingaben für einen Injection Sink so transformieren, dass sie sicher sind. Die Policy kann für die verschiedenen Arten von Sinks unterschiedliche Methoden definieren:

- Bei HTML Sinks [bereinigt](/de/docs/Web/Security/Attacks/XSS#sanitization) die Transformationsfunktion die Eingaben üblicherweise, beispielsweise mithilfe einer Bibliothek wie [DOMPurify](https://github.com/cure53/DOMPurify).
- Bei JavaScript Sinks und JavaScript-URL-Sinks kann die Policy die Sinks vollständig deaktivieren oder bestimmte vordefinierte Eingaben zulassen, beispielsweise bestimmte URLs.

Die Trusted Types API stellt anschließend sicher, dass Eingaben die passende Transformationsfunktion durchlaufen, bevor sie an den Sink übergeben werden.

Sie können Ihre Policy also an einer zentralen Stelle definieren und sicher sein, dass alle an einen Injection Sink übergebenen Daten die Policy durchlaufen haben.

> [!NOTE]
>
> Die Trusted Types API stellt selbst _keine_ Policy und keine Transformationsfunktionen bereit: Entwickler definieren ihre eigene Policy mit den gewünschten Transformationen.

Die API besteht aus zwei Hauptteilen:

- Eine JavaScript-API ermöglicht es Entwicklern, Daten zu bereinigen, bevor sie an einen Injection Sink übergeben werden.
- Zwei [CSP](/de/docs/Web/HTTP/Guides/CSP)-Direktiven erzwingen und steuern die Verwendung der JavaScript-API.

### Die JavaScript-API von Trusted Types

In der Trusted Types API gilt:

- Die globale Eigenschaft `trustedTypes`, die sowohl in [`Window`](/de/docs/Web/API/Window/trustedTypes)- als auch in [`Worker`](/de/docs/Web/API/WorkerGlobalScope/trustedTypes)-Kontexten verfügbar ist, wird zum Erstellen von [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy)-Objekten verwendet.
- Ein [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy)-Objekt wird verwendet, um Trusted-Type-Objekte zu erstellen. Dazu werden die Daten durch eine Transformationsfunktion geleitet.
- Trusted-Type-Objekte repräsentieren Daten, die die Policy durchlaufen haben und daher sicher an einen Injection Sink übergeben werden können. Es gibt drei Arten von Trusted Types, entsprechend den verschiedenen Arten von Injection Sinks:
  - [`TrustedHTML`](/de/docs/Web/API/TrustedHTML) ist für die Übergabe an einen Sink vorgesehen, der die Daten als HTML darstellt.
  - [`TrustedScript`](/de/docs/Web/API/TrustedScript) ist für die Übergabe an einen Sink vorgesehen, der die Daten als JavaScript ausführt.
  - [`TrustedScriptURL`](/de/docs/Web/API/TrustedScriptURL) ist für die Übergabe an einen Sink vorgesehen, der die Daten als URL eines Skripts parst.

Mit dieser API übergeben Sie an einen Injection Sink wie `innerHTML` nicht direkt einen String. Stattdessen erstellen Sie mithilfe einer `TrustedTypePolicy` aus dem String ein `TrustedHTML`-Objekt und übergeben dieses an den Sink. So können Sie sicher sein, dass der String eine Transformationsfunktion durchlaufen hat.

Der folgende Code erstellt beispielsweise eine `TrustedTypePolicy`, die `TrustedHTML`-Objekte erzeugen kann, indem sie die Eingabe-Strings mit der Bibliothek [DOMPurify](https://github.com/cure53/DOMPurify) bereinigt:

```js
const policy = trustedTypes.createPolicy("my-policy", {
  createHTML: (input) => DOMPurify.sanitize(input),
});
```

Anschließend können Sie mit diesem `policy`-Objekt ein `TrustedHTML`-Objekt erstellen und es an den Injection Sink übergeben:

```js
const userInput = "<p>I might be XSS</p>";
const element = document.querySelector("#container");

const trustedHTML = policy.createHTML(userInput);
element.innerHTML = trustedHTML;
```

### Trusted Types mit einer CSP erzwingen

Die oben beschriebene API ermöglicht es Ihnen, Daten zu bereinigen. Sie stellt jedoch nicht sicher, dass Ihr Code Eingaben niemals direkt an einen Injection Sink übergibt: Sie hindert Sie also nicht daran, einen String an `innerHTML` zu übergeben.

Um zu erzwingen, dass stets ein Trusted Type übergeben werden muss, fügen Sie die Direktive {{CSP("require-trusted-types-for")}} in Ihre [CSP](/de/docs/Web/HTTP/Guides/CSP) ein.
Wenn diese Direktive gesetzt ist, führt die Übergabe von Strings an Injection Sinks zu einer `TypeError`-Ausnahme:

```js example-bad
const userInput = "<p>I might be XSS</p>";
const element = document.querySelector("#container");

element.innerHTML = userInput; // Throws a TypeError
```

Mit der CSP-Direktive {{CSP("trusted-types")}} können Sie außerdem steuern, welche Policies Ihr Code erstellen darf. Beim Erstellen einer Policy mit [`trustedTypes.createPolicy()`](/de/docs/Web/API/TrustedTypePolicyFactory/createPolicy) geben Sie einen Namen für die Policy an. Die CSP-Direktive `trusted-types` listet zulässige Policy-Namen auf. Daher löst `createPolicy()` eine Ausnahme aus, wenn ein Name übergeben wird, der nicht in `trusted-types` aufgeführt ist. So wird verhindert, dass Code in Ihrer Webanwendung eine unerwartete Policy erstellt.

### Die Standard-Policy

In der Trusted Types API können Sie eine _Standard-Policy_ definieren. Sie hilft Ihnen dabei, Stellen in Ihrem Code zu finden, an denen Sie noch Strings an Injection Sinks übergeben. Anschließend können Sie den Code so umschreiben, dass er stattdessen Trusted Types erstellt und übergibt.

Wenn Sie eine Policy mit dem Namen `"default"` erstellen und Ihre CSP die Verwendung von Trusted Types erzwingt, wird jedes String-Argument, das an einen Injection Sink übergeben wird, automatisch an diese Policy übergeben. Angenommen, Sie erstellen eine Policy wie diese:

```js
trustedTypes.createPolicy("default", {
  createHTML(value) {
    console.log("Please refactor this code");
    return sanitize(value);
  },
});
```

Wenn Ihr Code mit dieser Policy `innerHTML` einen String zuweist, ruft der Browser die Methode `createHTML()` der Policy auf und weist deren Ergebnis dem Sink zu:

```js
const userInput = "<p>I might be XSS</p>";
const element = document.querySelector("#container");

element.innerHTML = userInput;
// Logs "Please refactor this code"
// Assigns the result of sanitize(userInput)
```

Wenn die Standard-Policy `null` oder `undefined` zurückgibt, löst der Browser beim Zuweisen des Ergebnisses an den Sink einen `TypeError` aus:

```js
trustedTypes.createPolicy("default", {
  createHTML(value) {
    console.log("Please refactor this code");
    return null;
  },
});

const userInput = "<p>I might be XSS</p>";
const element = document.querySelector("#container");

element.innerHTML = userInput;
// Logs "Please refactor this code"
// Throws a TypeError
```

> [!NOTE]
> Es wird empfohlen, die Standard-Policy nur während der Umstellung von älterem Code, der Eingaben direkt an Injection Sinks übergibt, auf Code zu verwenden, der Trusted Types ausdrücklich einsetzt.

### Injection-Sink-Schnittstellen

Dieser Abschnitt enthält eine Liste „direkter“ Injection-Sink-Schnittstellen.

Dabei handelt es sich um API-Eigenschaften und -Methoden, die bei ihrer Auswertung Trusted-Type-Prüfungen durchführen.
Ihnen können sowohl Trusted Types (`TrustedHTML`, `TrustedScript` oder `TrustedScriptURL`) als auch Strings übergeben werden. Wenn die Verwendung von Trusted Types erzwungen wird und keine Standard-Policy definiert ist, müssen ihnen Trusted Types übergeben werden.

#### TrustedHTML

- [`Document.execCommand()`](/de/docs/Web/API/Document/execCommand) mit einem `commandName` von [`"insertHTML"`](/de/docs/Web/API/Document/execCommand#inserthtml)
- [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [`Document.write()`](/de/docs/Web/API/Document/write)
- [`Document.writeln()`](/de/docs/Web/API/Document/writeln)
- [`DOMParser.parseFromString()`](/de/docs/Web/API/DOMParser/parseFromString)
- [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML)
- [`Element.insertAdjacentHTML`](/de/docs/Web/API/Element/insertAdjacentHTML)
- [`Element.outerHTML`](/de/docs/Web/API/Element/outerHTML)
- [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe)
- [`Element.appendHTMLUnsafe()`](/de/docs/Web/API/Element/appendHTMLUnsafe)
- [`Element.prependHTMLUnsafe()`](/de/docs/Web/API/Element/prependHTMLUnsafe)
- [`Element.afterHTMLUnsafe()`](/de/docs/Web/API/Element/afterHTMLUnsafe)
- [`Element.beforeHTMLUnsafe()`](/de/docs/Web/API/Element/beforeHTMLUnsafe)
- [`Element.replaceWithHTMLUnsafe()`](/de/docs/Web/API/Element/replaceWithHTMLUnsafe)
- [`HTMLIFrameElement.srcdoc`](/de/docs/Web/API/HTMLIFrameElement/srcdoc)
- [`Range.createContextualFragment()`](/de/docs/Web/API/Range/createContextualFragment)
- [`ShadowRoot.innerHTML`](/de/docs/Web/API/ShadowRoot/innerHTML)
- [`ShadowRoot.setHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/setHTMLUnsafe)
- [`ShadowRoot.appendHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/appendHTMLUnsafe)
- [`ShadowRoot.prependHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/prependHTMLUnsafe)
- [`CharacterData.afterHTMLUnsafe()`](/de/docs/Web/API/CharacterData/afterHTMLUnsafe)
- [`CharacterData.beforeHTMLUnsafe()`](/de/docs/Web/API/CharacterData/beforeHTMLUnsafe)
- [`CharacterData.replaceWithHTMLUnsafe()`](/de/docs/Web/API/CharacterData/replaceWithHTMLUnsafe)

#### TrustedScript

- [`AsyncFunction()`-Konstruktor](/de/docs/Web/JavaScript/Reference/Global_Objects/AsyncFunction/AsyncFunction)
- [`AsyncGeneratorFunction()`-Konstruktor](/de/docs/Web/JavaScript/Reference/Global_Objects/AsyncGeneratorFunction/AsyncGeneratorFunction)
- {{jsxref("Global_Objects/eval", "eval()")}}
- [`Element.setAttribute()`](/de/docs/Web/API/Element/setAttribute#value) (Argument `value`)
- [`Element.setAttributeNS()`](/de/docs/Web/API/Element/setAttributeNS#value) (Argument `value`)
- [`Function()`-Konstruktor](/de/docs/Web/JavaScript/Reference/Global_Objects/Function/Function)
- [`GeneratorFunction()`-Konstruktor](/de/docs/Web/JavaScript/Reference/Global_Objects/GeneratorFunction/GeneratorFunction)
- [`HTMLScriptElement.innerText`](/de/docs/Web/API/HTMLScriptElement/innerText)
- [`HTMLScriptElement.textContent`](/de/docs/Web/API/HTMLScriptElement/textContent)
- [`HTMLScriptElement.text`](/de/docs/Web/API/HTMLScriptElement/text)
- [`window.setTimeout()`](/de/docs/Web/API/Window/setTimeout#code) und [`WorkerGlobalScope.setTimeout()`](/de/docs/Web/API/WorkerGlobalScope/setTimeout#code) (Argument `code`)
- [`window.setInterval()`](/de/docs/Web/API/Window/setInterval#code) und [`WorkerGlobalScope.setInterval()`](/de/docs/Web/API/WorkerGlobalScope/setInterval#code) (Argument `code`)

#### TrustedScriptURL

- [`HTMLScriptElement.src`](/de/docs/Web/API/HTMLScriptElement/src)
- [`ServiceWorkerContainer.register()`](/de/docs/Web/API/ServiceWorkerContainer/register)
- [`SvgAnimatedString.baseVal`](/de/docs/Web/API/SVGAnimatedString/baseVal)
- [`WorkerGlobalScope.importScripts()`](/de/docs/Web/API/WorkerGlobalScope/importScripts)
- Argument `url` des [`Worker()`-Konstruktors](/de/docs/Web/API/Worker/Worker#url)
- Argument `url` des [`SharedWorker()`-Konstruktors](/de/docs/Web/API/SharedWorker/SharedWorker#url)

### Indirekte Injection Sinks

_Indirekte Injection Sinks_ sind Sinks, bei denen nicht vertrauenswürdige Strings über einen Zwischenschritt in das DOM eingefügt werden, der Trusted Types weder akzeptiert noch erzwingt.
Sie unterscheiden sich von den im vorherigen Abschnitt aufgeführten „direkten“ [Injection-Sink-Schnittstellen](#injection-sink-schnittstellen), die beim Aufruf Trusted-Type-Prüfungen für eingefügte Strings durchführen.

Der folgende Code legt beispielsweise die Quelle eines Skriptelements indirekt fest.
Zunächst wird aus einem von einem Benutzer bereitgestellten String ein Textknoten erstellt. Dann wird ein {{htmlelement("script")}}-Element erstellt und der Textknoten als Kindelement angehängt.
Anschließend wird das Skriptelement dem Dokument als Kindelement des {{htmlelement("body")}}-Elements hinzugefügt. Ab diesem Zeitpunkt können Skripte ausgeführt werden, die im ursprünglichen String definiert sind.

```js
// Create a text node
const untrustedString =
  "console.log('A potentially malicious script from an untrusted source!');";
const textNode = document.createTextNode(untrustedString);

// Create a script element and append the text node
const script = document.createElement("script");
script.appendChild(textNode);

// Add the script into the document, where it can run
document.body.appendChild(script);
```

Beim Erstellen des Textknotens hat der Browser keinen Grund anzunehmen, dass er als Quelle für einen Trusted Type verwendet werden soll. Daher werden Trusted Types zu Strings serialisiert und nicht erzwungen.

Stattdessen führen Browser die Prüfungen durch, sobald das Skriptelement ausführbar wird – in diesem Beispiel also, wenn `document.body.appendChild(script)` aufgerufen wird, um das Skriptelement dem Dokument hinzuzufügen.

Der Browser prüft zunächst, ob der als Skriptinhalt verwendete String vertrauenswürdig ist.
Jede Operation, die eine Änderung des Textinhalts eines {{htmlelement("script")}}-Elements erlaubt, ohne ausdrücklich ein [`TrustedScript`](/de/docs/Web/API/TrustedScript) zu setzen, macht ihn nicht vertrauenswürdig.
Die oben verwendete Methode [`Node.appendChild()`](/de/docs/Web/API/Node/appendChild) ist nur ein Beispiel. Weitere sind in den WPT-Live-Tests unter <https://wpt.live/trusted-types/script-enforcement-001.html> aufgeführt.

Wenn der String nicht vertrauenswürdig ist und Trusted Types erzwungen werden, versucht der Browser stattdessen, aus einer [Standard-Policy](#die_standard-policy) ein `TrustedScript` für den Skriptinhalt zu erhalten.
Ist keine Standard-Policy definiert oder gibt sie kein `TrustedScript` zurück, löst die Operation eine Ausnahme aus.

### Trusted Types Tinyfill

Das _Trusted Types Tinyfill_ hilft Ihnen bei der Unterstützung von Browsern, die die Trusted Types API selbst nicht unterstützen.

Das Tinyfill besteht lediglich aus Folgendem:

```js
if (typeof trustedTypes === "undefined")
  trustedTypes = { createPolicy: (n, rules) => rules };
```

Es stellt also eine Implementierung von `trustedTypes.createPolicy()` bereit, die einfach das übergebene [`policyOptions`](/de/docs/Web/API/TrustedTypePolicyFactory/createPolicy#policyoptions)-Objekt zurückgibt. Das `policyOptions`-Objekt definiert Funktionen zur Bereinigung von Daten; diese Funktionen sollen Strings zurückgeben.

Angenommen, Sie erstellen nach Einbindung dieses Tinyfills eine Policy:

```js
const policy = trustedTypes.createPolicy("my-policy", {
  createHTML: (input) => DOMPurify.sanitize(input),
});
```

In Browsern, die Trusted Types unterstützen, wird dadurch eine `TrustedTypePolicy` zurückgegeben. Diese erstellt ein `TrustedHTML`-Objekt, wenn `policy.createHTML()` aufgerufen wird. Das `TrustedHTML`-Objekt kann anschließend an einen Injection Sink übergeben werden. Dabei lässt sich erzwingen, dass der Sink einen Trusted Type statt eines Strings erhält.

In Browsern, die Trusted Types nicht unterstützen, gibt dieser Code ein Objekt mit einer `createHTML()`-Funktion zurück, die ihre Eingabe bereinigt und als String zurückgibt. Der bereinigte String kann anschließend an einen Injection Sink übergeben werden.

```js
const userInput = "I might be XSS";
const element = document.querySelector("#container");

const trustedHTML = policy.createHTML(userInput);
// In supporting browsers, trustedHTML is a TrustedHTML object.
// In non-supporting browsers, trustedHTML is a string.

element.innerHTML = trustedHTML;
// In supporting browsers, this will throw if trustedHTML
// is not a TrustedHTML object.
```

In beiden Fällen erhält der Injection Sink bereinigte Daten. Da wir die Verwendung der Policy in einem Browser mit Unterstützung erzwingen können, wissen wir außerdem, dass dieser Codepfad auch in einem Browser ohne Unterstützung die Bereinigungsfunktion durchläuft.

Wenn Sie Ihren Code in einem Browser mit Unterstützung und der CSP-Direktive `require-trusted-types-for` getestet haben, reicht das Tinyfill somit aus, um denselben Schutz auch in Browsern ohne Unterstützung für die Trusted Types API zu bieten.

Der Grund dafür ist, dass Sie durch die erzwungene Verwendung Ihren Code so umgestalten müssen, dass alle Daten die Trusted Types API – und damit eine Bereinigungsfunktion – durchlaufen, bevor sie an einen Injection Sink übergeben werden.
Führen Sie den umgestalteten Code anschließend in einem anderen Browser ohne erzwungene Verwendung aus, durchläuft er weiterhin dieselben Codepfade und bietet denselben Schutz.

## Schnittstellen

- [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)
  - : Repräsentiert einen String, der in einen Injection Sink eingefügt werden soll, der ihn als HTML darstellt.
- [`TrustedScript`](/de/docs/Web/API/TrustedScript)
  - : Repräsentiert einen String, der in einen Injection Sink eingefügt werden soll, was zur Ausführung des Skripts führen könnte.
- [`TrustedScriptURL`](/de/docs/Web/API/TrustedScriptURL)
  - : Repräsentiert einen String, der in einen Injection Sink eingefügt werden soll, der ihn als URL einer externen Skriptressource parst.
- [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy)
  - : Definiert die Funktionen, mit denen die oben genannten Trusted-Type-Objekte erstellt werden.
- [`TrustedTypePolicyFactory`](/de/docs/Web/API/TrustedTypePolicyFactory)
  - : Erstellt Policies und überprüft, ob Instanzen von Trusted-Type-Objekten mithilfe einer dieser Policies erstellt wurden.

### Erweiterungen anderer Schnittstellen

- [`Window.trustedTypes`](/de/docs/Web/API/Window/trustedTypes)
  - : Gibt das [`TrustedTypePolicyFactory`](/de/docs/Web/API/TrustedTypePolicyFactory)-Objekt zurück, das dem globalen Objekt im Hauptthread zugeordnet ist.
    Dies ist der Einstiegspunkt für die Verwendung der API im Window-Thread.
- [`WorkerGlobalScope.trustedTypes`](/de/docs/Web/API/WorkerGlobalScope/trustedTypes).
  - : Gibt das [`TrustedTypePolicyFactory`](/de/docs/Web/API/TrustedTypePolicyFactory)-Objekt zurück, das dem globalen Objekt in einem Worker zugeordnet ist.

### Erweiterungen von HTTP

#### `Content-Security-Policy`-Direktiven

- {{CSP("require-trusted-types-for")}}
  - : Erzwingt die Übergabe von Trusted Types an DOM-XSS-[Injection Sinks](#konzepte_und_verwendung).
- {{CSP("trusted-types")}}
  - : Dient zum Festlegen einer Liste zulässiger Namen für Trusted-Types-Policies.

#### `Content-Security-Policy`-Schlüsselwörter

- [`trusted-types-eval`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#trusted-types-eval)
  - : Erlaubt die Verwendung von [`eval()`](/de/docs/Web/JavaScript/Reference/Global_Objects/eval) und ähnlichen Funktionen, aber nur, wenn Trusted Types unterstützt und erzwungen werden.

## Beispiele

Im folgenden Beispiel erstellen Sie mithilfe von [`TrustedTypePolicyFactory.createPolicy()`](/de/docs/Web/API/TrustedTypePolicyFactory/createPolicy) eine Policy, die [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Objekte erzeugt. Anschließend können Sie mit [`TrustedTypePolicy.createHTML()`](/de/docs/Web/API/TrustedTypePolicy/createHTML) einen bereinigten HTML-String erstellen, der in das Dokument eingefügt werden soll.

Der bereinigte Wert kann anschließend mit [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) verwendet werden, um sicherzustellen, dass keine neuen HTML-Elemente eingeschleust werden können.

```html
<div id="myDiv"></div>
```

```js
const escapeHTMLPolicy = trustedTypes.createPolicy("myEscapePolicy", {
  createHTML: (string) =>
    string
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/"/g, "&quot;")
      .replace(/'/g, "&apos;"),
});

let el = document.getElementById("myDiv");
const escaped = escapeHTMLPolicy.createHTML("<img src=x onerror=alert(1)>");
console.log(escaped instanceof TrustedHTML); // true
el.innerHTML = escaped;
```

Im Artikel [DOM-basierte Cross-Site-Scripting-Schwachstellen mit Trusted Types verhindern](https://web.dev/articles/trusted-types) erfahren Sie mehr über dieses Beispiel und weitere Möglichkeiten zur Bereinigung von Eingaben.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [DOM-basierte Cross-Site-Scripting-Schwachstellen mit Trusted Types verhindern](https://web.dev/articles/trusted-types)
