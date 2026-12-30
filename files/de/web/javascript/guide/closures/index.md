---
title: Closures
slug: Web/JavaScript/Guide/Closures
l10n:
  sourceCommit: 7dedd04d31588c45a0b4bf296122ee7cea947592
---

Eine **Closure** ist die Kombination aus einer Funktion und den eingeschlossenen Referenzen auf ihren umgebenden Zustand (die **lexikalische Umgebung**). Anders ausgedrückt: Eine Closure ermöglicht einer Funktion den Zugriff auf ihren äußeren Gültigkeitsbereich. In JavaScript wird bei jeder Erstellung einer Funktion eine Closure erzeugt.

## Lexikalischer Gültigkeitsbereich

Betrachten Sie das folgende Codebeispiel:

```js
function init() {
  var name = "Mozilla"; // name is a local variable created by init
  function displayName() {
    // displayName() is the inner function that forms a closure
    console.log(name); // use variable declared in the parent function
  }
  displayName();
}
init();
```

`init()` erstellt eine lokale Variable namens `name` und eine Funktion namens `displayName()`. Die Funktion `displayName()` ist eine innere Funktion, die innerhalb von `init()` definiert ist und nur im Rumpf der Funktion `init()` zur Verfügung steht. Beachten Sie, dass die Funktion `displayName()` keine eigenen lokalen Variablen hat. Da innere Funktionen jedoch auf Variablen äußerer Gültigkeitsbereiche zugreifen können, kann `displayName()` auf die Variable `name` zugreifen, die in der übergeordneten Funktion `init()` deklariert ist.

Wenn Sie diesen Code in Ihrer Konsole ausführen, sehen Sie, dass die `console.log()`-Anweisung innerhalb der Funktion `displayName()` den Wert der Variablen `name` ausgibt, die in der übergeordneten Funktion deklariert ist. Dies ist ein Beispiel für den _lexikalischen Gültigkeitsbereich_. Er beschreibt, wie ein Parser Variablennamen auflöst, wenn Funktionen ineinander verschachtelt sind. Das Wort _lexikalisch_ bezieht sich darauf, dass die Position einer Variablendeklaration im Quellcode bestimmt, wo die Variable verfügbar ist. Verschachtelte Funktionen haben Zugriff auf Variablen, die in ihrem äußeren Gültigkeitsbereich deklariert sind.

### Gültigkeitsbereiche mit let und const

Mit `var` deklarierte Variablen haben entweder einen _Funktionsgültigkeitsbereich_ oder einen _globalen beziehungsweise Modul-Gültigkeitsbereich_, je nachdem, ob sie innerhalb oder außerhalb einer Funktion deklariert werden. Das kann tückisch sein, da die Blöcke einer `if...else`-Anweisung für `var` keinen eigenen Gültigkeitsbereich schaffen.

```js
if (Math.random() > 0.5) {
  var x = 1;
} else {
  var x = 2;
}
console.log(x);
```

Wenn Sie mit Sprachen vertraut sind, in denen Blöcke eigene Gültigkeitsbereiche schaffen (z. B. C oder Java), erwarten Sie möglicherweise, dass der obige Code in der `console.log`-Zeile einen Fehler auslöst, weil sie außerhalb beider Blöcke steht. In einem klassischen Skript beziehen sich jedoch beide `var`-Deklarationen auf dieselbe globale Variable. Daher gibt `console.log(x)` entweder `1` oder `2` aus. Ein weiter unten vorgestelltes [praktisches Beispiel](#creating_closures_in_loops_a_common_mistake) zeigt außerdem, wie dies in Verbindung mit Closures zu tatsächlichen Fehlern führen kann.

Mit den Deklarationen `let` und `const` können Sie unter anderem Variablen mit Blockgültigkeitsbereich erstellen; sie bringen auch [temporäre tote Zonen](/de/docs/Web/JavaScript/Reference/Statements/let#temporal_dead_zone_tdz) mit sich.

```js
if (Math.random() > 0.5) {
  const x = 1;
} else {
  const x = 2;
}
console.log(x); // ReferenceError: x is not defined
```

Die beiden `const`-Deklarationen erstellen separate Variablen namens `x`. Keine von ihnen liegt beim Aufruf von `console.log()` im Gültigkeitsbereich. Zusammen mit `let` und `const` wurden in ES6 auch [Module](/de/docs/Web/JavaScript/Guide/Modules) eingeführt. Darin haben selbst `var`-Deklarationen auf oberster Ebene einen _Modul-Gültigkeitsbereich_. Wie wir später sehen werden, können Closures Variablen in all diesen Gültigkeitsbereichen erfassen.

## Closure

Betrachten Sie das folgende Codebeispiel:

```js
function makeFunc() {
  const name = "Mozilla";
  function displayName() {
    console.log(name);
  }
  return displayName;
}

const myFunc = makeFunc();
myFunc();
```

Die Ausführung dieses Codes hat genau denselben Effekt wie das vorherige Beispiel mit der Funktion `init()`. Anders – und interessant – ist, dass die innere Funktion `displayName()` von der äußeren Funktion zurückgegeben wird, _bevor sie ausgeführt wird_.

Auf den ersten Blick mag es überraschend erscheinen, dass dieser Code dennoch funktioniert. In manchen Programmiersprachen existieren die lokalen Variablen einer Funktion nur während ihrer Ausführung. Sobald die Ausführung von `makeFunc()` abgeschlossen ist, könnten Sie erwarten, dass die Variable `name` nicht mehr zugänglich ist. Da der Code aber weiterhin funktioniert, ist das in JavaScript offensichtlich nicht der Fall.

Der Grund dafür ist, dass Funktionen in JavaScript Closures bilden. Eine _Closure_ ist die Kombination aus einer Funktion und der lexikalischen Umgebung, in der diese Funktion deklariert wurde. Diese Umgebung umfasst alle Variablen, die zum Zeitpunkt der Erstellung der Closure im Gültigkeitsbereich lagen. In diesem Fall ist `myFunc` eine Referenz auf die Instanz der Funktion `displayName`, die bei der Ausführung von `makeFunc` erstellt wird. Diese Instanz von `displayName` behält eine Referenz auf ihre lexikalische Umgebung, in der die Variable `name` existiert. Deshalb ist `name` beim Aufruf von `myFunc` weiterhin verfügbar, und „Mozilla“ wird an `console.log` übergeben.

Hier ist ein etwas interessanteres Beispiel – eine Funktion `makeAdder`:

```js
function makeAdder(x) {
  return function (y) {
    return x + y;
  };
}

const add5 = makeAdder(5);
const add10 = makeAdder(10);

console.log(add5(2)); // 7
console.log(add10(2)); // 12
```

In diesem Beispiel haben wir eine Funktion `makeAdder(x)` definiert, die ein einzelnes Argument `x` entgegennimmt und eine neue Funktion zurückgibt. Die zurückgegebene Funktion nimmt ein einzelnes Argument `y` entgegen und gibt die Summe von `x` und `y` zurück.

Im Grunde ist `makeAdder` eine Funktionsfabrik. Sie erstellt Funktionen, die zu ihrem Argument einen bestimmten Wert addieren können. Im obigen Beispiel erstellt die Funktionsfabrik zwei neue Funktionen: Eine addiert fünf zu ihrem Argument, die andere 10.

`add5` und `add10` bilden beide Closures. Sie haben dieselbe Funktionsdefinition, speichern aber unterschiedliche lexikalische Umgebungen. In der lexikalischen Umgebung von `add5` ist `x` gleich 5, in der von `add10` ist `x` gleich 10.

## Closures in der Praxis

Closures sind nützlich, weil Sie damit Daten (die lexikalische Umgebung) mit einer Funktion verknüpfen können, die diese Daten verarbeitet. Das weist deutliche Parallelen zur objektorientierten Programmierung auf: Dort ermöglichen Objekte die Verknüpfung von Daten (den Eigenschaften des Objekts) mit einer oder mehreren Methoden.

Sie können daher überall dort eine Closure verwenden, wo Sie normalerweise ein Objekt mit nur einer einzigen Methode einsetzen würden.

Solche Situationen sind besonders im Web häufig. Ein großer Teil des Frontend-JavaScript-Codes ist ereignisbasiert. Sie definieren ein Verhalten und verknüpfen es dann mit einem Ereignis, das durch eine Benutzeraktion ausgelöst wird, etwa einen Klick oder einen Tastendruck. Der Code wird als Callback eingebunden – als einzelne Funktion, die als Reaktion auf das Ereignis ausgeführt wird.

Angenommen, wir möchten einer Seite Schaltflächen zum Anpassen der Textgröße hinzufügen. Eine Möglichkeit besteht darin, die Schriftgröße des `body`-Elements in Pixeln festzulegen und die Größe der anderen Elemente auf der Seite (etwa Überschriften) mit der relativen Einheit `em` anzugeben:

```css
body {
  font-family: "Helvetica", "Arial", sans-serif;
  font-size: 12px;
}

h1 {
  font-size: 1.5em;
}

h2 {
  font-size: 1.2em;
}
```

Interaktive Schaltflächen für die Textgröße können dann die Eigenschaft `font-size` des `body`-Elements ändern. Dank der relativen Einheiten übernehmen die anderen Elemente auf der Seite diese Anpassung.

Hier ist der JavaScript-Code:

```js
function makeSizer(size) {
  return () => {
    document.body.style.fontSize = `${size}px`;
  };
}

const size12 = makeSizer(12);
const size14 = makeSizer(14);
const size16 = makeSizer(16);
```

`size12`, `size14` und `size16` sind nun Funktionen, die die Textgröße des `body`-Elements auf 12, 14 beziehungsweise 16 Pixel setzen. Sie können sie mit Schaltflächen verknüpfen, wie das folgende Codebeispiel zeigt.

```js
document.getElementById("size-12").onclick = size12;
document.getElementById("size-14").onclick = size14;
document.getElementById("size-16").onclick = size16;
```

```html
<button id="size-12">12</button>
<button id="size-14">14</button>
<button id="size-16">16</button>
<p>This is some text that will change size when you click the buttons above.</p>
```

{{EmbedLiveSample("practical closures", "", "200")}}

## Private Methoden mit Closures nachbilden

In Sprachen wie Java können Sie Methoden als privat deklarieren. Das bedeutet, dass sie nur innerhalb der Klasse aufgerufen werden können.

Vor der Einführung von [Klassen](/de/docs/Web/JavaScript/Reference/Classes) gab es in JavaScript keine integrierte Möglichkeit, [private Methoden](/de/docs/Web/JavaScript/Reference/Classes/Private_elements#private_methods) zu deklarieren. Mit Closures ließen sie sich jedoch nachbilden. Private Methoden sind nicht nur nützlich, um den Zugriff auf Code einzuschränken. Sie bieten auch eine wirksame Möglichkeit, den globalen Namensraum zu verwalten.

Der folgende Code zeigt, wie Sie mit Closures öffentliche Funktionen definieren, die auf private Funktionen und Variablen zugreifen können. Beachten Sie, dass diese Closures dem [Modul-Entwurfsmuster](https://www.google.com/search?q=javascript+module+pattern) folgen.

```js
const counter = (function () {
  let privateCounter = 0;
  function changeBy(val) {
    privateCounter += val;
  }

  return {
    increment() {
      changeBy(1);
    },

    decrement() {
      changeBy(-1);
    },

    value() {
      return privateCounter;
    },
  };
})();

console.log(counter.value()); // 0.

counter.increment();
counter.increment();
console.log(counter.value()); // 2.

counter.decrement();
console.log(counter.value()); // 1.
```

In den bisherigen Beispielen hatte jede Closure ihre eigene lexikalische Umgebung. Hier gibt es dagegen eine einzige lexikalische Umgebung, die von drei Funktionen gemeinsam genutzt wird: `counter.increment`, `counter.decrement` und `counter.value`.

Die gemeinsame lexikalische Umgebung wird im Rumpf einer anonymen Funktion erstellt, _die unmittelbar nach ihrer Definition ausgeführt wird_ (auch als {{Glossary("IIFE", "IIFE")}} bezeichnet). Sie enthält zwei private Elemente: eine Variable namens `privateCounter` und eine Funktion namens `changeBy`. Auf keines dieser privaten Elemente können Sie von außerhalb der anonymen Funktion direkt zugreifen. Stattdessen greifen Sie indirekt über die drei öffentlichen Funktionen darauf zu, die von der umschließenden anonymen Funktion zurückgegeben werden.

Diese drei öffentlichen Funktionen bilden Closures, die dieselbe lexikalische Umgebung teilen. Dank des lexikalischen Gültigkeitsbereichs in JavaScript können sie alle auf die Variable `privateCounter` und die Funktion `changeBy` zugreifen.

```js
function makeCounter() {
  let privateCounter = 0;
  function changeBy(val) {
    privateCounter += val;
  }
  return {
    increment() {
      changeBy(1);
    },

    decrement() {
      changeBy(-1);
    },

    value() {
      return privateCounter;
    },
  };
}

const counter1 = makeCounter();
const counter2 = makeCounter();

console.log(counter1.value()); // 0.

counter1.increment();
counter1.increment();
console.log(counter1.value()); // 2.

counter1.decrement();
console.log(counter1.value()); // 1.
console.log(counter2.value()); // 0.
```

Beachten Sie, dass die beiden Zähler voneinander unabhängig bleiben. Jeder Aufruf von `makeCounter()` erstellt eine eigene Variable `privateCounter`, die von den drei Zählermethoden innerhalb derselben Closure gemeinsam genutzt wird. Änderungen am Variablenwert in einer Closure wirken sich nicht auf den Wert in der anderen Closure aus.

> [!NOTE]
> Die Verwendung von Closures auf diese Weise bietet Vorteile, die normalerweise mit objektorientierter Programmierung verbunden sind, insbesondere _Datenverbergung_ und _Kapselung_.

## Kette von Closure-Gültigkeitsbereichen

Der Zugriff einer verschachtelten Funktion auf den Gültigkeitsbereich ihrer äußeren Funktion umfasst auch den umgebenden Gültigkeitsbereich dieser äußeren Funktion. So entsteht eine Kette von Funktionsgültigkeitsbereichen. Das folgende Codebeispiel veranschaulicht dies.

```js
// global scope
const e = 10;
function sum(a) {
  return function (b) {
    return function (c) {
      // outer functions' scopes
      return function (d) {
        // local scope
        return a + b + c + d + e;
      };
    };
  };
}

console.log(sum(1)(2)(3)(4)); // 20
```

Sie können dieses Beispiel auch ohne anonyme Funktionen schreiben.

```js
// global scope
const e = 10;
function sum(a) {
  return function sum2(b) {
    return function sum3(c) {
      // outer functions' scopes
      return function sum4(d) {
        // local scope
        return a + b + c + d + e;
      };
    };
  };
}

const sum2 = sum(1);
const sum3 = sum2(2);
const sum4 = sum3(3);
const result = sum4(4);
console.log(result); // 20
```

Im obigen Beispiel gibt es eine Reihe verschachtelter Funktionen, die alle auf die Gültigkeitsbereiche der äußeren Funktionen zugreifen können. In diesem Zusammenhang können wir sagen, dass Closures Zugriff auf _alle_ äußeren Gültigkeitsbereiche haben.

Closures können auch Variablen mit Block- oder Modul-Gültigkeitsbereich erfassen. Das folgende Beispiel erstellt etwa eine Closure über die Variable `y`, die einen Blockgültigkeitsbereich hat:

```js
function outer() {
  let getY;
  {
    const y = 6;
    getY = () => y;
  }
  console.log(typeof y); // undefined
  console.log(getY()); // 6
}

outer();
```

Closures über Module können noch interessanter sein.

```js
// myModule.js
let x = 5;
export const getX = () => x;
export const setX = (val) => {
  x = val;
};
```

Hier exportiert das Modul ein Paar aus Getter- und Setter-Funktion, die eine Closure über die Variable `x` mit Modul-Gültigkeitsbereich bilden. Auch wenn `x` aus anderen Modulen nicht direkt zugänglich ist, kann die Variable mithilfe dieser Funktionen gelesen und geschrieben werden.

```js
import { getX, setX } from "./myModule.js";

console.log(getX()); // 5
setX(6);
console.log(getX()); // 6
```

Closures können auch importierte Werte erfassen. Diese gelten als _Live-{{Glossary("binding", "Bindungen")}}_, da sich der importierte Wert entsprechend ändert, wenn sich der ursprüngliche Wert ändert.

```js
// myModule.js
export let x = 1;
export const setX = (val) => {
  x = val;
};
```

```js
// closureCreator.js
import { x } from "./myModule.js";

export const getX = () => x; // Close over an imported live binding
```

```js
import { getX } from "./closureCreator.js";
import { setX } from "./myModule.js";

console.log(getX()); // 1
setX(2);
console.log(getX()); // 2
```

## Closures in Schleifen erstellen: Ein häufiger Fehler

Vor der Einführung des Schlüsselworts [`let`](/de/docs/Web/JavaScript/Reference/Statements/let) trat häufig ein Problem mit Closures auf, wenn sie innerhalb einer Schleife erstellt wurden. Das folgende Codebeispiel veranschaulicht dies.

```html live-sample___closures_bad
<p id="help">Helpful notes will appear here</p>
<p>Email: <input type="text" id="email" name="email" /></p>
<p>Name: <input type="text" id="name" name="name" /></p>
<p>Age: <input type="text" id="age" name="age" /></p>
```

```js example-bad live-sample___closures_bad
function showHelp(help) {
  document.getElementById("help").textContent = help;
}

function setupHelp() {
  var helpText = [
    { id: "email", help: "Your email address" },
    { id: "name", help: "Your full name" },
    { id: "age", help: "Your age (you must be over 16)" },
  ];

  for (var i = 0; i < helpText.length; i++) {
    // Culprit is the use of `var` on this line
    var item = helpText[i];
    document.getElementById(item.id).onfocus = function () {
      showHelp(item.help);
    };
  }
}

setupHelp();
```

{{EmbedLiveSample("closures_bad", "", "200")}}

Das Array `helpText` definiert drei Hilfetexte, die jeweils der ID eines Eingabefelds im Dokument zugeordnet sind. Die Schleife durchläuft diese Definitionen und verknüpft jedes Feld mit einem `onfocus`-Ereignis, das den zugehörigen Hilfetext anzeigt.

Wenn Sie den Code ausprobieren, werden Sie feststellen, dass er nicht wie erwartet funktioniert. Unabhängig davon, welches Feld Sie auswählen, wird die Meldung zu Ihrem Alter angezeigt.

Die `onfocus` zugewiesenen Funktionen bilden Closures. Da `item` mit `var` deklariert ist, gehört es zum Gültigkeitsbereich der Funktion `setupHelp`. Alle drei Closures nutzen dieselbe Variable `item`, der bei jedem Schleifendurchlauf ein neuer Wert zugewiesen wird. Der Wert von `item.help` wird erst bei der Ausführung der `onfocus`-Callbacks ermittelt. Zu diesem Zeitpunkt ist die Schleife beendet, und `item` verweist auf den letzten Eintrag im Array `helpText`.

Eine Lösung besteht darin, weitere Closures zu verwenden – genauer gesagt eine Funktionsfabrik, wie sie zuvor beschrieben wurde:

```html hidden live-sample___closures_factory
<p id="help">Helpful notes will appear here</p>
<p>Email: <input type="text" id="email" name="email" /></p>
<p>Name: <input type="text" id="name" name="name" /></p>
<p>Age: <input type="text" id="age" name="age" /></p>
```

```js live-sample___closures_factory
function showHelp(help) {
  document.getElementById("help").textContent = help;
}

function makeHelpCallback(help) {
  return function () {
    showHelp(help);
  };
}

function setupHelp() {
  var helpText = [
    { id: "email", help: "Your email address" },
    { id: "name", help: "Your full name" },
    { id: "age", help: "Your age (you must be over 16)" },
  ];

  for (var i = 0; i < helpText.length; i++) {
    var item = helpText[i];
    document.getElementById(item.id).onfocus = makeHelpCallback(item.help);
  }
}

setupHelp();
```

{{EmbedLiveSample("closures_factory", "", "200")}}

Damit funktioniert der Code wie erwartet. Statt dass alle Callbacks eine einzige lexikalische Umgebung teilen, erstellt die Funktion `makeHelpCallback` für jeden Callback _eine neue lexikalische Umgebung_. Darin verweist `help` auf die entsprechende Zeichenfolge aus dem Array `helpText`.

Eine weitere Möglichkeit, das obige Beispiel mit anonymen Closures zu schreiben, ist:

```js
function showHelp(help) {
  document.getElementById("help").textContent = help;
}

function setupHelp() {
  var helpText = [
    { id: "email", help: "Your email address" },
    { id: "name", help: "Your full name" },
    { id: "age", help: "Your age (you must be over 16)" },
  ];

  for (var i = 0; i < helpText.length; i++) {
    (function () {
      var item = helpText[i];
      document.getElementById(item.id).onfocus = function () {
        showHelp(item.help);
      };
    })(); // Each callback retains access to its own item after the loop finishes
  }
}

setupHelp();
```

Wenn Sie keine zusätzlichen Closures verwenden möchten, können Sie die Schlüsselwörter [`let`](/de/docs/Web/JavaScript/Reference/Statements/let) oder [`const`](/de/docs/Web/JavaScript/Reference/Statements/const) einsetzen:

```js
function showHelp(help) {
  document.getElementById("help").textContent = help;
}

function setupHelp() {
  const helpText = [
    { id: "email", help: "Your email address" },
    { id: "name", help: "Your full name" },
    { id: "age", help: "Your age (you must be over 16)" },
  ];

  for (let i = 0; i < helpText.length; i++) {
    const item = helpText[i];
    document.getElementById(item.id).onfocus = () => {
      showHelp(item.help);
    };
  }
}

setupHelp();
```

In diesem Beispiel erstellt die `const`-Deklaration bei jedem Schleifendurchlauf eine neue Variable `item` mit Blockgültigkeitsbereich. Jeder Callback erfasst sein eigenes `item`, sodass keine zusätzlichen Closures erforderlich sind.

Wenn Sie ohnehin modernes JavaScript schreiben, können Sie auch Alternativen zur einfachen `for`-Schleife in Betracht ziehen: etwa eine {{jsxref("Statements/for...of", "for...of")}}-Schleife, in der Sie `item` mit `let` oder `const` deklarieren, oder die Methode {{jsxref("Array/forEach", "forEach()")}}. Beide vermeiden das Closure-Problem.

```js
for (const item of helpText) {
  document.getElementById(item.id).onfocus = () => {
    showHelp(item.help);
  };
}

helpText.forEach((item) => {
  document.getElementById(item.id).onfocus = () => {
    showHelp(item.help);
  };
});
```

## Überlegungen zur Performance

Wie bereits erwähnt, verwaltet jede Funktionsinstanz ihren eigenen Gültigkeitsbereich und ihre eigene Closure. Wenn Closures für eine bestimmte Aufgabe nicht benötigt werden, ist es daher nicht ratsam, unnötigerweise Funktionen innerhalb anderer Funktionen zu erstellen. Das kann die Performance des Skripts sowohl hinsichtlich der Ausführungsgeschwindigkeit als auch des Speicherverbrauchs beeinträchtigen.

Beim Erstellen eines neuen Objekts beziehungsweise einer neuen Klasse sollten Methoden beispielsweise normalerweise dem Prototyp des Objekts zugeordnet werden, statt sie im Konstruktor direkt auf dem Objekt zu definieren. Andernfalls würde bei jedem Aufruf des Konstruktors – also für jedes neu erstellte Objekt – ein neuer Satz von Methodenobjekten erzeugt.

Betrachten Sie das folgende Beispiel:

```js
function MyObject(name, message) {
  this.name = name.toString();
  this.message = message.toString();
  this.getName = function () {
    return this.name;
  };

  this.getMessage = function () {
    return this.message;
  };
}
```

Da der vorherige Code in diesem Fall die Vorteile von Closures nicht nutzt, könnten wir ihn stattdessen wie folgt umschreiben und dabei Closures vermeiden:

```js
function MyObject(name, message) {
  this.name = name.toString();
  this.message = message.toString();
}
MyObject.prototype = {
  getName() {
    return this.name;
  },
  getMessage() {
    return this.message;
  },
};
```

Es wird jedoch nicht empfohlen, den Prototyp neu zu definieren. Das folgende Beispiel ergänzt stattdessen den vorhandenen Prototyp:

```js
function MyObject(name, message) {
  this.name = name.toString();
  this.message = message.toString();
}
MyObject.prototype.getName = function () {
  return this.name;
};
MyObject.prototype.getMessage = function () {
  return this.message;
};
```

In den beiden vorherigen Beispielen können sich alle Objekte den geerbten Prototyp teilen, und die Methoden müssen nicht bei jeder Objekterstellung neu definiert werden. Weitere Informationen finden Sie unter [Vererbung und die Prototypenkette](/de/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain).
