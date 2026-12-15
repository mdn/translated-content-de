---
title: eval()
slug: Web/JavaScript/Reference/Global_Objects/eval
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

> [!WARNING]
> Das an diese Funktion übergebene Argument wird dynamisch als JavaScript geparst und ausgeführt.
> APIs wie diese werden als [Injection Sinks](/de/docs/Web/API/Trusted_Types_API#concepts_and_usage) bezeichnet und können einen Angriffsvektor für [Cross-Site-Scripting (XSS)](/de/docs/Web/Security/Attacks/XSS) darstellen.
>
> Sie können dieses Risiko verringern, indem Sie statt Zeichenfolgen stets [`TrustedScript`](/de/docs/Web/API/TrustedScript)-Objekte übergeben und die [Verwendung von Trusted Types erzwingen](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types).
>
> Weitere Informationen finden Sie unter [Sicherheitsaspekte](#sicherheitsaspekte).

Die Funktion **`eval()`** wertet JavaScript-Code aus, der als Zeichenfolge vorliegt, und gibt dessen Ergebniswert zurück. Der Quelltext wird als Skript geparst.

{{InteractiveExample("JavaScript Demo: eval()")}}

```js interactive-example
console.log(eval("2 + 2"));
// Expected output: 4

console.log(eval(new String("2 + 2")));
// Expected output: String { "2 + 2" }

console.log(eval("2 + 2") === eval("4"));
// Expected output: true

console.log(eval("2 + 2") === eval(new String("2 + 2")));
// Expected output: false
```

## Syntax

```js-nolint
eval(script)
```

### Parameter

- `script`
  - : Eine [`TrustedScript`](/de/docs/Web/API/TrustedScript)-Instanz oder eine Zeichenfolge, die einen JavaScript-Ausdruck, eine Anweisung oder eine Folge von Anweisungen darstellt. Der Ausdruck kann Variablen und Eigenschaften vorhandener Objekte enthalten. Er wird als Skript geparst; daher sind [`import`](/de/docs/Web/JavaScript/Reference/Statements/import)-Deklarationen, die nur in Modulen vorkommen dürfen, nicht zulässig.

### Rückgabewert

Der Ergebniswert der Auswertung des angegebenen Codes. Ist der Ergebniswert leer, wird {{jsxref("undefined")}} zurückgegeben. Wenn `script` weder ein [`TrustedScript`](/de/docs/Web/API/TrustedScript) noch eine primitive Zeichenfolge ist, gibt `eval()` das Argument unverändert zurück.

### Ausnahmen

- {{jsxref("SyntaxError")}}
  - : Der Parameter `script` kann nicht als Skript geparst werden.
- {{jsxref("TypeError")}}
  - : `script` ist eine Zeichenfolge, während [Trusted Types](/de/docs/Web/API/Trusted_Types_API) [durch eine CSP erzwungen werden](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types) und keine Standardrichtlinie definiert ist.

Die Methode löst außerdem jede Ausnahme aus, die bei der Auswertung des Codes auftritt.

## Beschreibung

`eval()` ist eine Funktionseigenschaft des globalen Objekts.

Das Argument der Funktion `eval()` ist eine Zeichenfolge. Die Funktion wertet diese als Skriptkörper aus. Daher sind sowohl Anweisungen als auch Ausdrücke zulässig. Sie gibt den Ergebniswert des Codes zurück. Bei Ausdrücken ist dies der Wert, zu dem der Ausdruck ausgewertet wird. Auch viele Anweisungen und Deklarationen haben Ergebniswerte. Diese können jedoch überraschend sein: Beispielsweise ist der Ergebniswert einer Zuweisung der zugewiesene Wert, während der Ergebniswert von [`let`](/de/docs/Web/JavaScript/Reference/Statements/let) `undefined` ist. Es empfiehlt sich daher, sich nicht auf die Ergebniswerte von Anweisungen zu verlassen.

Im Strict Mode führt die Deklaration einer Variablen namens `eval` oder eine erneute Zuweisung an `eval` zu einem {{jsxref("SyntaxError")}}.

```js-nolint example-bad
"use strict";

const eval = 1; // SyntaxError: Unexpected eval or arguments in strict mode
```

Wenn das Argument von `eval()` weder ein [`TrustedScript`](/de/docs/Web/API/TrustedScript) noch eine primitive Zeichenfolge ist, gibt `eval()` das Argument unverändert zurück. Im folgenden Beispiel führt die Übergabe eines `String`-Objekts anstelle eines primitiven Werts dazu, dass `eval()` das `String`-Objekt zurückgibt, statt die Zeichenfolge auszuwerten.

```js
eval(new String("2 + 2")); // returns a String object containing "2 + 2"
eval("2 + 2"); // returns 4
```

Um dieses Problem allgemein zu umgehen, können Sie das Argument selbst [in eine Zeichenfolge umwandeln](/de/docs/Web/JavaScript/Reference/Global_Objects/String#string_coercion), bevor Sie es an `eval()` übergeben.

```js
const expression = new String("2 + 2");
eval(String(expression)); // returns 4
```

### Direkte und indirekte Auswertung mit eval

Es gibt zwei Arten von `eval()`-Aufrufen: _direktes_ und _indirektes_ eval. Direktes eval bezeichnet, wie der Name schon sagt, den _direkten_ Aufruf der globalen Funktion `eval` mit `eval(...)`. Alle anderen Aufrufarten sind indirekt. Dazu zählen Aufrufe über eine Aliasvariable, über einen Eigenschaftszugriff oder einen anderen Ausdruck sowie über den Operator [`?.`](/de/docs/Web/JavaScript/Reference/Operators/Optional_chaining) für Optional Chaining.

```js
// Direct call
eval("x + y");

// Indirect call using the comma operator to return eval
(0, eval)("x + y");

// Indirect call through optional chaining
eval?.("x + y");

// Indirect call using a variable to store and return eval
const myEval = eval;
myEval("x + y");

// Indirect call through member access
const obj = { eval };
obj.eval("x + y");
```

Indirektes eval lässt sich so verstehen, als würde der Code innerhalb eines separaten `<script>`-Tags ausgewertet. Das bedeutet:

- Indirektes eval wird im globalen Gültigkeitsbereich statt im lokalen Gültigkeitsbereich ausgeführt. Der ausgewertete Code hat keinen Zugriff auf lokale Variablen des Gültigkeitsbereichs, in dem der Aufruf erfolgt.

  ```js
  function test() {
    const x = 2;
    const y = 4;
    // Direct call, uses local scope
    console.log(eval("x + y")); // Result is 6
    // Indirect call, uses global scope
    console.log(eval?.("x + y")); // Throws because x is not defined in global scope
  }
  ```

- Indirektes `eval` übernimmt den Strict Mode nicht aus dem umgebenden Kontext. Es wird nur dann im [Strict Mode](/de/docs/Web/JavaScript/Reference/Strict_mode) ausgeführt, wenn die Quellzeichenfolge selbst eine `"use strict"`-Direktive enthält.

  ```js
  function nonStrictContext() {
    eval?.(`with (Math) console.log(PI);`);
  }
  function strictContext() {
    "use strict";
    eval?.(`with (Math) console.log(PI);`);
  }
  function strictContextStrictEval() {
    "use strict";
    eval?.(`"use strict"; with (Math) console.log(PI);`);
  }
  nonStrictContext(); // Logs 3.141592653589793
  strictContext(); // Logs 3.141592653589793
  strictContextStrictEval(); // Uncaught SyntaxError: Strict mode code may not include a with statement
  ```

  Direktes eval übernimmt dagegen den Strict Mode des aufrufenden Kontexts.

  ```js
  function nonStrictContext() {
    eval(`with (Math) console.log(PI);`);
  }
  function strictContext() {
    "use strict";
    eval(`with (Math) console.log(PI);`);
  }
  function strictContextStrictEval() {
    "use strict";
    eval(`"use strict"; with (Math) console.log(PI);`);
  }
  nonStrictContext(); // Logs 3.141592653589793
  strictContext(); // Uncaught SyntaxError: Strict mode code may not include a with statement
  strictContextStrictEval(); // Uncaught SyntaxError: Strict mode code may not include a with statement
  ```

- Mit `var` deklarierte Variablen und [Funktionsdeklarationen](/de/docs/Web/JavaScript/Reference/Statements/function) gelangen in den umgebenden Gültigkeitsbereich, sofern die Quellzeichenfolge nicht im Strict Mode interpretiert wird. Bei indirektem eval werden sie zu globalen Variablen. Erfolgt ein direkter eval-Aufruf in einem Strict-Mode-Kontext oder befindet sich die `eval`-Quellzeichenfolge selbst im Strict Mode, gelangen `var`- und Funktionsdeklarationen nicht in den umgebenden Gültigkeitsbereich.

  ```js
  // Neither context nor source string is strict,
  // so var creates a variable in the surrounding scope
  eval("var a = 1;");
  console.log(a); // 1
  // Context is not strict, but eval source is strict,
  // so b is scoped to the evaluated script
  eval("'use strict'; var b = 1;");
  console.log(b); // ReferenceError: b is not defined

  function strictContext() {
    "use strict";
    // Context is strict, but this is indirect and the source
    // string is not strict, so c is still global
    eval?.("var c = 1;");
    // Direct eval in a strict context, so d is scoped
    eval("var d = 1;");
  }
  strictContext();
  console.log(c); // 1
  console.log(d); // ReferenceError: d is not defined
  ```

  Deklarationen mit [`let`](/de/docs/Web/JavaScript/Reference/Statements/let) und [`const`](/de/docs/Web/JavaScript/Reference/Statements/const) innerhalb der ausgewerteten Zeichenfolge sind stets auf dieses Skript beschränkt.

- Direktes eval kann auf zusätzliche kontextabhängige Ausdrücke zugreifen. Beispielsweise lässt sich im Körper einer Funktion [`new.target`](/de/docs/Web/JavaScript/Reference/Operators/new.target) verwenden:

  ```js
  function Ctor() {
    eval("console.log(new.target)");
  }
  new Ctor(); // [Function: Ctor]
  ```

### Verwenden Sie niemals direktes eval()!

Die Verwendung von direktem `eval()` bringt mehrere Probleme mit sich:

- `eval()` führt den übergebenen Code mit den Berechtigungen des Aufrufers aus. Wenn Sie `eval()` mit einer Zeichenfolge aufrufen, die von einem Angreifer beeinflusst werden kann, wird möglicherweise schädlicher Code mit den Berechtigungen Ihrer Webseite oder Erweiterung auf dem Gerät der nutzenden Person ausgeführt. Vor allem kann der Zugriff von Drittanbieter-Code auf den Gültigkeitsbereich, in dem `eval()` aufgerufen wurde – sofern es sich um direktes eval handelt –, Angriffe ermöglichen, die lokale Variablen lesen oder verändern. Ansätze zur Verringerung dieser Risiken finden Sie unter [Sicherheitsaspekte](#sicherheitsaspekte).
- `eval()` ist langsamer als die Alternativen, da es den JavaScript-Interpreter aufrufen muss, während viele andere Konstrukte von modernen JS-Engines optimiert werden.
- Moderne JavaScript-Interpreter wandeln JavaScript in Maschinencode um. Dabei gehen Informationen über Variablennamen verloren. Jede Verwendung von `eval()` zwingt den Browser daher zu aufwendigen Suchvorgängen nach Variablennamen, um die Variable im Maschinencode zu finden und ihren Wert zu setzen. Darüber hinaus können Variablen durch `eval()` neue Eigenschaften erhalten, etwa einen anderen Typ. Dies zwingt den Browser, den gesamten erzeugten Maschinencode erneut zu prüfen und entsprechend anzupassen.
- Minifier verzichten auf die Minifizierung eines Gültigkeitsbereichs, wenn dieser mittelbar von `eval()` abhängt. Andernfalls könnte `eval()` zur Laufzeit nicht auf die richtige Variable zugreifen.

In vielen Fällen lässt sich die Verwendung von `eval()` oder verwandten Methoden optimieren oder ganz vermeiden.

#### Indirektes eval() verwenden

Betrachten Sie diesen Code:

```js
function looseJsonParse(obj) {
  return eval(`(${obj})`);
}
console.log(looseJsonParse("{ a: 4 - 1, b: function () {}, c: new Map() }"));
```

Bereits die Verwendung von indirektem eval zusammen mit dem erzwungenen Strict Mode kann den Code deutlich verbessern:

```js
function looseJsonParse(obj) {
  return eval?.(`"use strict";(${obj})`);
}
console.log(looseJsonParse("{ a: 4 - 1, b: function () {}, c: new Map() }"));
```

Die beiden obigen Codebeispiele scheinen möglicherweise gleich zu funktionieren. Das tun sie jedoch nicht: Das erste Beispiel mit direktem eval bringt mehrere Probleme mit sich.

- Es ist aufgrund zusätzlicher Prüfungen von Gültigkeitsbereichen deutlich langsamer. Beachten Sie `c: new Map()` in der ausgewerteten Zeichenfolge. Bei indirektem eval wird das Objekt im globalen Gültigkeitsbereich ausgewertet. Der Interpreter kann daher davon ausgehen, dass sich `Map` auf den globalen Konstruktor `Map()` und nicht auf eine lokale Variable namens `Map` bezieht. Bei direktem eval ist diese Annahme nicht möglich. Im folgenden Code bezieht sich `Map` in der ausgewerteten Zeichenfolge beispielsweise nicht auf `window.Map()`.

  ```js
  function looseJsonParse(obj) {
    class Map {}
    return eval(`(${obj})`);
  }
  console.log(looseJsonParse(`{ a: 4 - 1, b: function () {}, c: new Map() }`));
  ```

  In der Variante mit `eval()` muss der Browser daher aufwendig prüfen, ob eine lokale Variable namens `Map()` existiert.

- Ohne Strict Mode werden `var`-Deklarationen im `eval()`-Quelltext zu Variablen im umgebenden Gültigkeitsbereich. Stammen die Zeichenfolgen aus einer externen Eingabe, kann dies zu schwer zu debuggenden Problemen führen – insbesondere, wenn bereits eine gleichnamige Variable vorhanden ist.
- Direktes eval kann Bindungen im umgebenden Gültigkeitsbereich lesen und verändern. Dadurch können externe Eingaben lokale Daten beschädigen.
- Bei direktem `eval` müssen die Engine und Build-Tools alle Optimierungen im Zusammenhang mit Inlining deaktivieren. Dies gilt besonders dann, wenn nicht sichergestellt ist, dass der ausgewertete Quelltext im Strict Mode ausgeführt wird: Der `eval()`-Quelltext kann von jedem Variablennamen im umgebenden Gültigkeitsbereich abhängen.

Bei indirektem `eval()` können dem ausgewerteten Quelltext allerdings keine zusätzlichen Bindungen außer vorhandenen globalen Variablen zur Verfügung gestellt werden. Wenn der ausgewertete Quelltext Zugriff auf weitere Variablen benötigt, sollten Sie den Konstruktor `Function()` verwenden.

#### Den Konstruktor Function() verwenden

Der Konstruktor [`Function()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Function) ähnelt dem obigen Beispiel mit indirektem eval: Auch er wertet den übergebenen JavaScript-Quelltext im globalen Gültigkeitsbereich aus, ohne lokale Bindungen zu lesen oder zu verändern. Dadurch können Engines mehr Optimierungen vornehmen als bei direktem `eval()`.

Der Unterschied zwischen `eval()` und `Function()` besteht darin, dass die an `Function()` übergebene Quellzeichenfolge als Funktionskörper und nicht als Skript geparst wird. Daraus ergeben sich einige Besonderheiten: Beispielsweise können `return`-Anweisungen auf der obersten Ebene eines Funktionskörpers stehen, nicht aber auf der obersten Ebene eines Skripts.

Der Konstruktor `Function()` ist nützlich, wenn Sie lokale Bindungen innerhalb des auszuwertenden Quelltexts bereitstellen möchten, indem Sie Variablen als Parameterbindungen übergeben.

```js
function add(a, b) {
  return a + b;
}
function runCodeWithAddFunction(obj) {
  return Function("add", `"use strict";return (${obj});`)(add);
}
console.log(runCodeWithAddFunction("add(5, 7)")); // 12
```

Sowohl `eval()` als auch `Function()` werten implizit beliebigen Code aus und sind bei strengen [CSP](/de/docs/Web/HTTP/Guides/CSP)-Einstellungen verboten. Für häufige Anwendungsfälle gibt es außerdem weitere, sicherere (und schnellere!) Alternativen zu `eval()` oder `Function()`.

#### Zugriff auf Eigenschaften mit eckigen Klammern

Sie sollten `eval()` nicht verwenden, um dynamisch auf Eigenschaften zuzugreifen. Betrachten Sie das folgende Beispiel, in dem erst zur Laufzeit bekannt ist, auf welche Eigenschaft des Objekts zugegriffen werden soll. Dies ist mit `eval()` möglich:

```js
const obj = { a: 20, b: 30 };
const propName = getPropName(); // returns "a" or "b"

const result = eval(`obj.${propName}`);
```

Hier ist `eval()` jedoch nicht erforderlich. Es ist sogar fehleranfälliger: Wenn `propName` kein gültiger Bezeichner ist, entsteht ein Syntaxfehler. Wenn Sie außerdem keine Kontrolle über die Funktion `getPropName` haben, kann dies zur Ausführung beliebigen Codes führen. Verwenden Sie stattdessen die [Operatoren für den Eigenschaftszugriff](/de/docs/Web/JavaScript/Reference/Operators/Property_accessors), die wesentlich schneller und sicherer sind:

```js
const obj = { a: 20, b: 30 };
const propName = getPropName(); // returns "a" or "b"
const result = obj[propName]; // obj["a"] is the same as obj.a
```

Mit dieser Methode können Sie auch auf verschachtelte Eigenschaften zugreifen. Mit `eval()` sähe das so aus:

```js
const obj = { a: { b: { c: 0 } } };
const propPath = getPropPath(); // suppose it returns "a.b.c"

const result = eval(`obj.${propPath}`); // 0
```

Um hier `eval()` zu vermeiden, können Sie den Eigenschaftspfad aufteilen und die einzelnen Eigenschaften nacheinander durchlaufen:

```js
function getDescendantProp(obj, desc) {
  const arr = desc.split(".");
  while (arr.length) {
    obj = obj[arr.shift()];
  }
  return obj;
}

const obj = { a: { b: { c: 0 } } };
const propPath = getPropPath(); // suppose it returns "a.b.c"
const result = getDescendantProp(obj, propPath); // 0
```

Das Setzen einer Eigenschaft funktioniert auf ähnliche Weise:

```js
function setDescendantProp(obj, desc, value) {
  const arr = desc.split(".");
  while (arr.length > 1) {
    obj = obj[arr.shift()];
  }
  return (obj[arr[0]] = value);
}

const obj = { a: { b: { c: 0 } } };
const propPath = getPropPath(); // suppose it returns "a.b.c"
const result = setDescendantProp(obj, propPath, 1); // obj.a.b.c is now 1
```

Beachten Sie jedoch, dass auch der Zugriff mit eckigen Klammern bei uneingeschränkten Eingaben nicht sicher ist: Er kann zu [Object-Injection-Angriffen](https://github.com/eslint-community/eslint-plugin-security/blob/main/docs/the-dangers-of-square-bracket-notation.md) führen.

#### Callbacks verwenden

In JavaScript sind {{Glossary("First-class_Function", "Funktionen First-Class-Objekte")}}. Das bedeutet, dass Sie Funktionen als Argumente an andere APIs übergeben und in Variablen oder Objekteigenschaften speichern können. Viele DOM-APIs sind dafür ausgelegt. Sie können (und sollten) daher Folgendes schreiben:

```js
// Instead of setTimeout("…", 1000) use:
setTimeout(() => {
  // …
}, 1000);

// Instead of elt.setAttribute("onclick", "…") use:
elt.addEventListener("click", () => {
  // …
});
```

Auch [Closures](/de/docs/Web/JavaScript/Guide/Closures) helfen dabei, parametrisierte Funktionen zu erstellen, ohne Zeichenfolgen aneinanderzufügen.

#### JSON verwenden

Wenn die Zeichenfolge, die Sie mit `eval()` auswerten, Daten statt Code enthält – beispielsweise ein Array wie `"[1, 2, 3]"` –, sollten Sie {{Glossary("JSON", "JSON")}} verwenden. Damit können Daten als Zeichenfolge in einer Teilmenge der JavaScript-Syntax dargestellt werden.

Beachten Sie, dass die JSON-Syntax gegenüber der JavaScript-Syntax eingeschränkt ist. Viele gültige JavaScript-Literale lassen sich daher nicht als JSON parsen. Beispielsweise sind nachgestellte Kommas in JSON nicht zulässig, und Eigenschaftsnamen (Schlüssel) in Objektliteralen müssen in Anführungszeichen stehen. Verwenden Sie einen JSON-Serializer, um Zeichenfolgen zu erzeugen, die später als JSON geparst werden sollen.

Grundsätzlich ist es sinnvoll, sorgfältig eingeschränkte Daten statt beliebigen Codes zu übergeben. Beispielsweise könnten die Regeln einer Erweiterung zum Auslesen von Webseiteninhalten in [XPath](/de/docs/Web/XML/XPath) statt in JavaScript-Code definiert werden.

### Sicherheitsaspekte

Mit der Methode lassen sich beliebige Eingaben mit den Berechtigungen des Aufrufers ausführen. Wenn die Eingabe eine potenziell unsichere, von einer nutzenden Person bereitgestellte Zeichenfolge ist, kann dies ein Angriffsvektor für [Cross-Site-Scripting (XSS)](/de/docs/Web/Security/Attacks/XSS) sein.

Der folgende Code zeigt beispielsweise, wie `eval()` das von einer nutzenden Person bereitgestellte `untrustedCode` ausführen könnte:

```js example-bad
const untrustedCode = "alert('Potentially evil code!');";
const adder = eval(untrustedCode);
```

Websites mit einer [Content Security Policy (CSP)](/de/docs/Web/HTTP/Guides/CSP), die [`script-src`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src) oder [`default-src`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/default-src) festlegt, verhindern standardmäßig die Ausführung solchen Codes. Wenn Sie die Ausführung von Skripten über `eval()` zulassen müssen, können Sie die Risiken verringern, indem Sie statt einer Zeichenfolge stets eine [`TrustedScript`](/de/docs/Web/API/TrustedScript)-Instanz übergeben und mithilfe der CSP-Direktive [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) die [Verwendung von Trusted Types erzwingen](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types). Dadurch wird sichergestellt, dass die Eingabe eine Transformationsfunktion durchläuft.

Damit `eval()` ausgeführt werden kann, müssen Sie zusätzlich das [Schlüsselwort `trusted-types-eval`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#trusted-types-eval) in Ihrer CSP-Direktive `script-src` angeben. Das Schlüsselwort [`unsafe-eval`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#unsafe-eval) erlaubt `eval()` ebenfalls, ist aber deutlich weniger sicher als `trusted-types-eval`, da es die Ausführung auch in Browsern zulässt, die Trusted Types nicht unterstützen.

Die erforderliche CSP für Ihre Website könnte beispielsweise so aussehen:

```http
Content-Security-Policy: require-trusted-types-for 'script'; script-src '<your_allowlist>' 'trusted-types-eval'
```

Wie sich die in Ihrer Trusted-Types-Richtlinie implementierte Transformationsfunktion verhalten sollte, hängt vom konkreten Anwendungsfall ab, der ein von einer nutzenden Person bereitgestelltes Skript erfordert. Beschränken Sie die zulässigen Skripte nach Möglichkeit genau auf den Code, dessen Ausführung Sie vertrauen. Ist das nicht möglich, können Sie die Verwendung bestimmter Funktionen innerhalb der bereitgestellten Eingabe erlauben oder blockieren.

## Beispiele

Das erste Beispiel zeigt, wie Sie die Methode mit Trusted Types verwenden. In den übrigen Beispielen wird dieser Schritt der Kürze halber ausgelassen.

### TrustedScript verwenden

Um das XSS-Risiko zu verringern, sollten wir dem Parameter `script` stets `TrustedScript`-Instanzen übergeben. Dies ist auch erforderlich, wenn wir Trusted Types aus anderen Gründen erzwingen und bestimmte Skriptquellen zulassen möchten, die durch `CSP: script-src` erlaubt wurden.

Trusted Types werden noch nicht von allen Browsern unterstützt. Daher definieren wir zunächst den [Trusted-Types-Tinyfill](/de/docs/Web/API/Trusted_Types_API#trusted_types_tinyfill). Er dient als transparenter Ersatz für die Trusted Types JavaScript API:

```js
if (typeof trustedTypes === "undefined")
  trustedTypes = { createPolicy: (n, rules) => rules };
```

Anschließend erstellen wir eine [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy), die eine Methode [`createScript()`](/de/docs/Web/API/TrustedTypePolicy/createScript) definiert, um Eingabezeichenfolgen in [`TrustedScript`](/de/docs/Web/API/TrustedScript)-Instanzen umzuwandeln.

Für dieses Beispiel nehmen wir an, dass eine Funktion `transformedScript()` unsere Transformations- und Filterlogik definiert.

```js
const policy = trustedTypes.createPolicy("script-policy", {
  createScript(input) {
    const transformed = transformedScript(input); // Our filter method
    return transformed;
  },
});
```

Dann verwenden wir das Objekt `policy`, um aus einer potenziell unsicheren Eingabezeichenfolge ein `TrustedScript`-Objekt zu erstellen:

```js
// The potentially malicious string
const untrustedScript = "alert('Potentially evil code!');";

// Create a TrustedScript instance using the policy
const trustedScript = policy.createScript(untrustedScript);
```

Das `TrustedScript`-Objekt kann nun an `eval()` übergeben werden:

```js
eval(trustedScript);
```

### eval() verwenden

Im folgenden Code geben beide Anweisungen, die `eval()` enthalten, den Wert 42 zurück.
Die erste wertet die Zeichenfolge `"x + y + 1"` aus, die zweite die Zeichenfolge
`"42"`.

```js
const x = 2;
const y = 39;
const z = "42";
eval("x + y + 1"); // 42
eval(z); // 42
```

### eval() gibt den Ergebniswert von Anweisungen zurück

`eval()` gibt den Ergebniswert von Anweisungen zurück. Bei `if` ist dies der zuletzt ausgewertete Ausdruck beziehungsweise die zuletzt ausgewertete Anweisung.

```js
const str = "if (a) { 1 + 1 } else { 1 + 2 }";
let a = true;
let b = eval(str);

console.log(`b is: ${b}`); // b is: 2

a = false;
b = eval(str);

console.log(`b is: ${b}`); // b is: 3
```

Im folgenden Beispiel wird `eval()` verwendet, um die Zeichenfolge `str` auszuwerten. Diese Zeichenfolge besteht aus JavaScript-Anweisungen, die `z` den Wert 42 zuweisen, wenn `x` den Wert fünf hat, und andernfalls `z` den Wert 0 zuweisen. Bei der Ausführung der zweiten Anweisung führt `eval()` diese Anweisungen aus und gibt außerdem den `z` zugewiesenen Wert zurück, da der Ergebniswert einer Zuweisung der zugewiesene Wert ist.

```js
const x = 5;
const str = `if (x === 5) {
  console.log("z is 42");
  z = 42;
} else {
  z = 0;
}`;

console.log("z is ", eval(str)); // z is 42  z is 42
```

Wenn Sie mehrere Werte zuweisen, wird der letzte Wert zurückgegeben.

```js
let x = 5;
const str = `if (x === 5) {
  console.log("z is 42");
  z = 42;
  x = 420;
} else {
  z = 0;
}`;

console.log("x is", eval(str)); // z is 42  x is 420
```

### eval() mit einer Zeichenfolge, die eine Funktion definiert, benötigt „(“ als Präfix und „)“ als Suffix

```js
// This is a function declaration
const fctStr1 = "function a() {}";
// This is a function expression
const fctStr2 = "(function b() {})";
const fct1 = eval(fctStr1); // return undefined, but `a` is available as a global function now
const fct2 = eval(fctStr2); // return the function `b`
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Operatoren für den Eigenschaftszugriff](/de/docs/Web/JavaScript/Reference/Operators/Property_accessors)
- [WebExtensions: eval in Content Scripts verwenden](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts#using_eval_in_content_scripts)
