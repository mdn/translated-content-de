---
title: Funktionen
slug: Web/JavaScript/Guide/Functions
l10n:
  sourceCommit: cacb9bf254e3f25bcc1dfc4f6c8635a8b5230dfb
---

{{PreviousNext("Web/JavaScript/Guide/Loops_and_iteration", "Web/JavaScript/Guide/Expressions_and_operators")}}

Funktionen gehören zu den grundlegenden Bausteinen von JavaScript. Eine Funktion besteht aus einer Reihe von Anweisungen, die einen Wert berechnen und/oder eine Aufgabe ausführen. In manchen Sprachen würde man Letzteres stattdessen als „Prozedur“ bezeichnen. Eine Funktion kann keine, ein oder mehrere Argumente entgegennehmen und einen Wert an den aufrufenden Code zurückgeben.

Weitere Einzelheiten finden Sie im [ausführlichen Referenzkapitel zu JavaScript-Funktionen](/de/docs/Web/JavaScript/Reference/Functions).

## Funktionen definieren

### Funktionsdeklarationen

Eine **Funktionsdeklaration** besteht aus dem Schlüsselwort [`function`](/de/docs/Web/JavaScript/Reference/Statements/function), gefolgt von:

- dem Namen der Funktion;
- einer in Klammern eingeschlossenen, durch Kommas getrennten Liste ihrer Parameter;
- den JavaScript-Anweisungen, die die Funktion definieren, eingeschlossen in geschweifte Klammern: `{ /* … */ }`.

Der folgende Code definiert beispielsweise eine Funktion namens `square`:

```js
function square(number) {
  return number * number;
}
```

Die Funktion `square` nimmt einen Parameter namens `number` entgegen. Sie besteht aus einer Anweisung, die den Parameter der Funktion – also `number` – mit sich selbst multipliziert zurückgibt. Die Anweisung [`return`](/de/docs/Web/JavaScript/Reference/Statements/return) legt den Rückgabewert der Funktion fest, hier `number * number`.

Parameter werden an Funktionen grundsätzlich **als Wert** übergeben. Wenn der Code im Funktionskörper einem übergebenen Parameter einen völlig neuen Wert zuweist, **wirkt sich diese Änderung weder global noch im aufrufenden Code aus**.

Wenn Sie ein Objekt als Parameter übergeben und die Funktion dessen Eigenschaften ändert, ist diese Änderung außerhalb der Funktion sichtbar, wie das folgende Beispiel zeigt:

```js
function myFunc(theObject) {
  theObject.make = "Toyota";
}

const myCar = {
  make: "Honda",
  model: "Accord",
  year: 1998,
};

console.log(myCar.make); // "Honda"
myFunc(myCar);
console.log(myCar.make); // "Toyota"
```

Wenn Sie ein Array als Parameter übergeben und die Funktion einen seiner Werte ändert, ist auch diese Änderung außerhalb der Funktion sichtbar:

```js
function myFunc(theArr) {
  theArr[0] = 30;
}

const arr = [45];

console.log(arr[0]); // 45
myFunc(arr);
console.log(arr[0]); // 30
```

Funktionsdeklarationen und Funktionsausdrücke können verschachtelt werden. Dadurch entsteht eine _Scope-Kette_. Zum Beispiel:

```js
function addSquares(a, b) {
  function square(x) {
    return x * x;
  }
  return square(a) + square(b);
}
```

Weitere Informationen finden Sie unter [Funktions-Scopes und Closures](#funktions-scopes_und_closures).

### Funktionsausdrücke

Sie können eine Funktion auch mit einem [Funktionsausdruck](/de/docs/Web/JavaScript/Reference/Operators/function) erstellen.

Eine solche Funktion kann **anonym** sein; sie benötigt keinen Namen. Die Funktion `square` hätte beispielsweise auch so definiert werden können:

```js
const square = function (number) {
  return number * number;
};

console.log(square(4)); // 16
```

Einem Funktionsausdruck _kann_ jedoch ein Name gegeben werden. Dadurch kann die Funktion auf sich selbst verweisen und lässt sich in Stack-Traces eines Debuggers leichter identifizieren:

```js
const factorial = function fac(n) {
  return n < 2 ? 1 : n * fac(n - 1);
};

console.log(factorial(3)); // 6
```

Funktionsausdrücke sind praktisch, wenn eine Funktion als Argument an eine andere Funktion übergeben wird. Das folgende Beispiel definiert eine Funktion `map`, die als erstes Argument eine Funktion und als zweites Argument ein Array erhalten soll. Anschließend wird sie mit einer durch einen Funktionsausdruck definierten Funktion aufgerufen:

```js
function map(f, a) {
  const result = new Array(a.length);
  for (let i = 0; i < a.length; i++) {
    result[i] = f(a[i]);
  }
  return result;
}

const numbers = [0, 1, 2, 5, 10];
const cubedNumbers = map(function (x) {
  return x * x * x;
}, numbers);
console.log(cubedNumbers); // [0, 1, 8, 125, 1000]
```

In JavaScript kann eine Funktion abhängig von einer Bedingung definiert werden. Die folgende Funktionsdefinition definiert `myFunc` beispielsweise nur dann, wenn `num` gleich `0` ist:

```js
let myFunc;
if (num === 0) {
  myFunc = function (theObject) {
    theObject.make = "Toyota";
  };
}
```

Neben den hier beschriebenen Möglichkeiten können Sie mit dem Konstruktor {{jsxref("Function")}} zur Laufzeit Funktionen aus einem String erstellen, ähnlich wie mit {{jsxref("Global_Objects/eval", "eval()")}}.

Eine **Methode** ist eine Funktion, die eine Eigenschaft eines Objekts ist. Weitere Informationen zu Objekten und Methoden finden Sie unter [Arbeiten mit Objekten](/de/docs/Web/JavaScript/Guide/Working_with_objects).

## Funktionen aufrufen

Eine Funktion zu _definieren_ bedeutet nicht, sie _auszuführen_. Die Definition legt fest, was beim Aufruf der Funktion geschehen soll.

Erst der **Aufruf** der Funktion führt die festgelegten Aktionen mit den angegebenen Parametern aus. Wenn Sie beispielsweise die Funktion `square` definiert haben, können Sie sie so aufrufen:

```js
square(5);
```

Diese Anweisung ruft die Funktion mit dem Argument `5` auf. Die Funktion führt ihre Anweisungen aus und gibt den Wert `25` zurück.

Funktionen müssen beim Aufruf _im Scope_ sein. Eine Funktionsdeklaration kann jedoch durch [Hoisting](#function_hoisting) vorgezogen werden und daher im selben Scope unterhalb eines Funktionsaufrufs stehen. Funktionsdeklarationen auf oberster Ebene haben einen globalen Scope, wenn sie in einem Skript stehen, oder einen Modul-Scope, wenn sie in einem Modul stehen. Funktionen können außerdem auf andere Funktionen oder, im Strict Mode, auf Blöcke beschränkt sein.

Die Argumente einer Funktion sind nicht auf Strings und Zahlen beschränkt. Sie können auch ganze Objekte an eine Funktion übergeben. Die Funktion `showProps()` (definiert unter [Arbeiten mit Objekten](/de/docs/Web/JavaScript/Guide/Working_with_objects#enumerating_properties)) ist ein Beispiel für eine Funktion, die ein Objekt als Argument entgegennimmt.

Eine Funktion kann sich selbst aufrufen. Die folgende Funktion berechnet beispielsweise Fakultäten rekursiv:

```js
function factorial(n) {
  if (n === 0 || n === 1) {
    return 1;
  }
  return n * factorial(n - 1);
}
```

Damit können Sie die Fakultäten der Zahlen `1` bis `5` wie folgt berechnen:

```js
console.log(factorial(1)); // 1
console.log(factorial(2)); // 2
console.log(factorial(3)); // 6
console.log(factorial(4)); // 24
console.log(factorial(5)); // 120
```

Es gibt weitere Möglichkeiten, Funktionen aufzurufen. Häufig muss eine Funktion dynamisch aufgerufen werden, die Anzahl ihrer Argumente variiert oder der Kontext des Funktionsaufrufs muss auf ein bestimmtes, zur Laufzeit ermitteltes Objekt gesetzt werden.

_Funktionen sind selbst Objekte_ – und diese Objekte haben wiederum Methoden. Siehe das Objekt {{jsxref("Function")}}. Mit den Methoden [`call()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Function/call) und [`apply()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Function/apply) lässt sich dies erreichen.

### Function Hoisting

Betrachten Sie das folgende Beispiel:

```js
console.log(square(5)); // 25

function square(n) {
  return n * n;
}
```

Dieser Code wird ohne Fehler ausgeführt, obwohl `square()` vor seiner Deklaration aufgerufen wird. Der Grund ist, dass der JavaScript-Interpreter die gesamte Funktionsdeklaration an den Anfang des aktuellen Scopes vorzieht. Der obige Code entspricht daher:

```js
// All function declarations are effectively at the top of the scope
function square(n) {
  return n * n;
}

console.log(square(5)); // 25
```

Function Hoisting funktioniert nur bei Funktions_deklarationen_, nicht bei Funktions_ausdrücken_. Der folgende Code funktioniert nicht:

```js example-bad
console.log(square(5)); // ReferenceError: Cannot access 'square' before initialization
const square = function (n) {
  return n * n;
};
```

### Rekursion

Eine Funktion kann auf sich selbst verweisen und sich selbst aufrufen. Dies kann über den Namen des Funktionsausdrucks oder der Funktionsdeklaration geschehen oder über eine beliebige Variable im Scope, die auf das Funktionsobjekt verweist. Betrachten Sie beispielsweise diese Funktionsdefinition:

```js
const foo = function bar() {
  // statements go here
};
```

Innerhalb des Funktionskörpers können Sie sowohl mit `bar` als auch mit `foo` auf die Funktion selbst verweisen und sie mit `bar()` oder `foo()` aufrufen.

Eine Funktion, die sich selbst aufruft, heißt _rekursive Funktion_. Rekursion ähnelt in mancher Hinsicht einer Schleife. Beide führen denselben Code mehrfach aus und benötigen eine Bedingung, um eine Endlosschleife beziehungsweise eine unendliche Rekursion zu vermeiden.

Betrachten Sie beispielsweise die folgende Schleife:

```js
let x = 0;
// "x < 10" is the loop condition
while (x < 10) {
  // do stuff
  x++;
}
```

Sie lässt sich in eine rekursive Funktionsdeklaration mit anschließendem Funktionsaufruf umwandeln:

```js
function loop(x) {
  // "x >= 10" is the exit condition (equivalent to "!(x < 10)")
  if (x >= 10) {
    return;
  }
  // do stuff
  loop(x + 1); // the recursive call
}
loop(0);
```

Manche Algorithmen lassen sich nur schwer als iterative Schleifen ausdrücken. Beispielsweise ist es einfacher, alle Knoten einer Baumstruktur wie des [DOM](/de/docs/Web/API/Document_Object_Model) rekursiv zu erfassen:

```js
function walkTree(node) {
  if (node === null) {
    return;
  }
  // do something with node
  for (const child of node.childNodes) {
    walkTree(child);
  }
}
```

Während `loop` pro Aufruf höchstens einen rekursiven Aufruf ausführt, führt `walkTree` so viele rekursive Aufrufe aus, wie untergeordnete Knoten vorhanden sind.

Jeder rekursive Algorithmus kann in einen nicht rekursiven umgewandelt werden. Die Logik ist dann jedoch oft erheblich komplexer und kann einen expliziten Stack erfordern.

Tatsächlich verwendet die Rekursion selbst einen Stack: den Funktions-Stack. Dieses Verhalten lässt sich am folgenden Beispiel erkennen:

```js
function foo(i) {
  if (i < 0) {
    return;
  }
  console.log(`begin: ${i}`);
  foo(i - 1);
  console.log(`end: ${i}`);
}
foo(3);

// Logs:
// begin: 3
// begin: 2
// begin: 1
// begin: 0
// end: 0
// end: 1
// end: 2
// end: 3
```

### Sofort aufgerufene Funktionsausdrücke (IIFE)

Ein {{Glossary("IIFE", "sofort aufgerufener Funktionsausdruck (IIFE)")}} ist ein Codemuster, bei dem eine als Ausdruck definierte Funktion direkt aufgerufen wird. Es sieht so aus:

```js
(function () {
  // Do something
})();

const value = (function () {
  // Do something
  return someValue;
})();
```

Statt die Funktion in einer Variablen zu speichern, wird sie sofort aufgerufen. Das ist fast gleichbedeutend damit, nur den Funktionskörper zu schreiben, bietet aber einige besondere Vorteile:

- Es entsteht ein zusätzlicher [Scope](#funktions-scopes_und_closures) für Variablen. So lassen sich Variablen auf den Bereich beschränken, in dem sie benötigt werden.
- Der Code ist nun ein _Ausdruck_ statt einer Folge von _Anweisungen_. Dadurch können Sie beim Initialisieren von Variablen komplexe Berechnungslogik verwenden.

Weitere Informationen finden Sie im Glossareintrag zu {{Glossary("IIFE", "IIFE")}}.

## Funktions-Scopes und Closures

Funktionen bilden einen {{Glossary("Scope", "Scope")}} für Variablen. Das bedeutet, dass auf Variablen, die innerhalb einer Funktion definiert wurden, von außerhalb der Funktion nicht zugegriffen werden kann. Ein Funktions-Scope erbt von allen übergeordneten Scopes. Eine im globalen Scope definierte Funktion kann beispielsweise auf alle dort definierten Variablen zugreifen. Eine innerhalb einer anderen Funktion definierte Funktion kann auch auf alle Variablen ihrer übergeordneten Funktion sowie auf alle weiteren Variablen zugreifen, auf die diese übergeordnete Funktion Zugriff hat. Umgekehrt kann die übergeordnete Funktion – ebenso wie jeder andere übergeordnete Scope – _nicht_ auf Variablen und Funktionen zugreifen, die innerhalb der inneren Funktion definiert wurden. Dadurch werden die Variablen der inneren Funktion gewissermaßen gekapselt.

```js
// The following variables are defined in the global scope
const num1 = 20;
const num2 = 3;
const name = "Chamakh";

// This function is defined in the global scope
function multiply() {
  return num1 * num2;
}

console.log(multiply()); // 60

// A nested function example
function getScore() {
  const num1 = 2;
  const num2 = 3;

  function add() {
    return `${name} scored ${num1 + num2}`;
  }

  return add();
}

console.log(getScore()); // "Chamakh scored 5"
```

### Closures

Auch den Funktionskörper bezeichnen wir als _Closure_. Eine Closure ist ein beliebiger Teil des Quellcodes – meist eine Funktion –, der auf Variablen verweist und sich diese Variablen „merkt“, selbst nachdem der Scope, in dem sie deklariert wurden, verlassen wurde.

Closures werden gewöhnlich anhand verschachtelter Funktionen veranschaulicht: Sie zeigen, dass Variablen über die Lebensdauer ihres übergeordneten Scopes hinaus erhalten bleiben. Tatsächlich sind verschachtelte Funktionen dafür aber nicht erforderlich. Technisch gesehen bilden alle Funktionen in JavaScript Closures – manche erfassen lediglich keine Variablen. Closures müssen nicht einmal Funktionen sein. Für eine _nützliche_ Closure sind folgende Bestandteile entscheidend:

- Ein übergeordneter Scope, der Variablen oder Funktionen definiert. Seine Lebensdauer sollte begrenzt sein, das heißt, seine Ausführung sollte irgendwann enden. Jeder Scope außer dem globalen Scope erfüllt diese Voraussetzung, darunter Blöcke, Funktionen und Module.
- Ein innerhalb des übergeordneten Scopes definierter innerer Scope, der auf dort definierte Variablen oder Funktionen verweist.
- Der innere Scope bleibt über die Lebensdauer des übergeordneten Scopes hinaus bestehen. Beispielsweise wird er in einer Variablen außerhalb des übergeordneten Scopes gespeichert oder aus diesem zurückgegeben, wenn es sich um eine Funktion handelt.
- Wenn Sie anschließend die Funktion außerhalb des übergeordneten Scopes aufrufen, können Sie weiterhin auf die dort definierten Variablen oder Funktionen zugreifen, obwohl die Ausführung des übergeordneten Scopes bereits beendet ist.

Das folgende Beispiel zeigt eine typische Closure:

```js
// The outer function defines a variable called "name"
const pet = function (name) {
  const getName = function () {
    // The inner function has access to the "name" variable of the outer function
    return name;
  };
  return getName; // Return the inner function, thereby exposing it to outer scopes
};
const myPet = pet("Vivie");

console.log(myPet()); // "Vivie"
```

Eine Closure kann wesentlich komplexer sein als der obige Code. Beispielsweise kann ein Objekt zurückgegeben werden, dessen Methoden die inneren Variablen der äußeren Funktion bearbeiten.

```js
const createPet = function (name) {
  let sex;

  const pet = {
    // setName(newName) is equivalent to setName: function (newName)
    // in this context
    setName(newName) {
      name = newName;
    },

    getName() {
      return name;
    },

    getSex() {
      return sex;
    },

    setSex(newSex) {
      if (
        typeof newSex === "string" &&
        (newSex.toLowerCase() === "male" || newSex.toLowerCase() === "female")
      ) {
        sex = newSex;
      }
    },
  };

  return pet;
};

const pet = createPet("Vivie");
console.log(pet.getName()); // Vivie

pet.setName("Oliver");
pet.setSex("male");
console.log(pet.getSex()); // male
console.log(pet.getName()); // Oliver
```

Im obigen Code können die inneren Funktionen auf die Variable `name` der äußeren Funktion zugreifen. Auf die inneren Variablen kann nur über die inneren Funktionen zugegriffen werden. Diese Variablen dienen als geschützter Speicher für die Argumente und Variablen der äußeren Funktion. Sie halten „dauerhafte“ und „gekapselte“ Daten vor, mit denen die inneren Funktionen arbeiten. Die Funktionen müssen weder einer Variablen zugewiesen werden noch einen Namen haben.

```js
const getCode = (function () {
  const apiCode = "0]Eal(eh&2"; // A code we do not want outsiders to be able to modify…

  return function () {
    return apiCode;
  };
})();

console.log(getCode()); // "0]Eal(eh&2"
```

Im obigen Code verwenden wir das [IIFE](#immediately_invoked_function_expressions_iife)-Muster. Innerhalb dieses IIFE-Scopes gibt es zwei Werte: die Variable `apiCode` und eine unbenannte Funktion, die zurückgegeben und der Variablen `getCode` zugewiesen wird. `apiCode` liegt im Scope der zurückgegebenen unbenannten Funktion, aber in keinem anderen Teil des Programms. Daher lässt sich der Wert von `apiCode` nur über die Funktion `getCode` auslesen.

### Mehrfach verschachtelte Funktionen

Funktionen können mehrfach ineinander verschachtelt sein. Zum Beispiel:

- Eine Funktion (`A`) enthält eine Funktion (`B`), die wiederum eine Funktion (`C`) enthält.
- Sowohl `B` als auch `C` bilden hier Closures. Daher kann `B` auf `A` zugreifen und `C` auf `B`.
- Da `C` auf `B` zugreifen kann und `B` auf `A`, kann `C` außerdem auf `A` zugreifen.

Closures können somit mehrere Scopes umfassen: Sie umfassen rekursiv die Scopes der Funktionen, die sie umgeben. Dies wird als _Scope-Verkettung_ bezeichnet. Betrachten Sie das folgende Beispiel:

```js
function A(x) {
  function B(y) {
    function C(z) {
      console.log(x + y + z);
    }
    C(3);
  }
  B(2);
}
A(1); // Logs 6 (which is 1 + 2 + 3)
```

In diesem Beispiel greift `C` auf `y` aus `B` und auf `x` aus `A` zu. Das ist aus folgenden Gründen möglich:

1. `B` bildet eine Closure, die `A` umfasst. Das heißt, `B` kann auf die Argumente und Variablen von `A` zugreifen.
2. `C` bildet eine Closure, die `B` umfasst.
3. Da die Closure von `C` `B` umfasst und die Closure von `B` wiederum `A`, umfasst die Closure von `C` auch `A`. Somit kann `C` auf die Argumente und Variablen von _sowohl_ `B` _als auch_ `A` zugreifen. Anders ausgedrückt: `C` _verkettet_ die Scopes von `B` und `A` – _in dieser Reihenfolge_.

Umgekehrt gilt das nicht. `A` kann nicht auf `C` zugreifen, weil `A` keinen Zugriff auf die Argumente oder Variablen von `B` hat und `C` eine Variable von `B` ist. `C` bleibt damit ausschließlich für `B` zugänglich.

### Namenskonflikte

Wenn zwei Argumente oder Variablen in den Scopes einer Closure denselben Namen haben, entsteht ein _Namenskonflikt_. Stärker verschachtelte Scopes haben Vorrang. Der innerste Scope hat also die höchste, der äußerste die niedrigste Priorität. Das ist die Scope-Kette: An ihrem Anfang steht der innerste Scope, an ihrem Ende der äußerste. Betrachten Sie Folgendes:

```js
function outside() {
  const x = 5;
  function inside(x) {
    return x * 2;
  }
  return inside;
}

console.log(outside()(10)); // 20 (instead of 10)
```

Der Namenskonflikt tritt bei der Anweisung `return x * 2` zwischen dem Parameter `x` von `inside` und der Variablen `x` von `outside` auf. Die Scope-Kette lautet hier `inside` => `outside` => globales Objekt. Daher hat `x` aus `inside` Vorrang vor `x` aus `outside`, und es wird `20` (`x` aus `inside`) statt `10` (`x` aus `outside`) zurückgegeben.

## Das arguments-Objekt verwenden

Innerhalb einer Funktion, die keine Arrow-Funktion ist, können Sie über das Array-ähnliche Objekt [`arguments`](/de/docs/Web/JavaScript/Reference/Functions/arguments) auf die übergebenen Argumente zugreifen:

```js
arguments[i];
```

Dabei bezeichnet `i` die Position des Arguments, beginnend bei `0`. Das erste an eine Funktion übergebene Argument ist also `arguments[0]`. Die Gesamtzahl der Argumente steht in `arguments.length`.

Mit dem Objekt `arguments` können Sie eine Funktion definieren, die sich mit mehr Argumenten aufrufen lässt, als in ihrer Deklaration vorgesehen sind. Das ist häufig nützlich, wenn Sie vorab nicht wissen, wie viele Argumente übergeben werden. Mit `arguments.length` können Sie die Anzahl der tatsächlich übergebenen Argumente ermitteln und anschließend über das Objekt `arguments` auf jedes einzelne zugreifen.

Betrachten Sie beispielsweise eine Funktion, die mehrere Strings verkettet. Ihr einziger formaler Parameter ist ein String, der die Zeichen festlegt, mit denen die zu verkettenden Elemente voneinander getrennt werden. Die Funktion ist wie folgt definiert:

```js
function myConcat(separator) {
  let result = ""; // initialize list
  // iterate through arguments
  for (let i = 1; i < arguments.length; i++) {
    result += arguments[i] + separator;
  }
  return result;
}
```

Sie können dieser Funktion beliebig viele Argumente übergeben. Sie verkettet die Argumente zu einer String-„Liste“:

```js
console.log(myConcat(", ", "red", "orange", "blue"));
// "red, orange, blue, "

console.log(myConcat("; ", "elephant", "giraffe", "lion", "cheetah"));
// "elephant; giraffe; lion; cheetah; "

console.log(myConcat(". ", "sage", "basil", "oregano", "pepper", "parsley"));
// "sage. basil. oregano. pepper. parsley. "
```

> [!NOTE]
> Die Variable `arguments` ist „Array-ähnlich“, aber kein Array. Sie ist Array-ähnlich, weil sie nummerierte Indizes und eine Eigenschaft `length` besitzt. Allerdings verfügt sie _nicht_ über alle Methoden zur Bearbeitung von Arrays.

Weitere Informationen finden Sie beim Objekt {{jsxref("Function")}} in der JavaScript-Referenz.

## Funktionsparameter

Es gibt zwei besondere Arten der Parametersyntax: _Default-Parameter_ und _Rest-Parameter_.

### Default-Parameter

In JavaScript haben Funktionsparameter standardmäßig den Wert `undefined`. In manchen Situationen ist jedoch ein anderer Standardwert sinnvoll. Genau dafür gibt es Default-Parameter.

Früher wurden Standardwerte üblicherweise festgelegt, indem man die Parameterwerte im Funktionskörper prüfte und ihnen einen Wert zuwies, falls sie `undefined` waren.

Wenn im folgenden Beispiel für `b` kein Wert angegeben wird, hat `b` bei der Auswertung von `a*b` den Wert `undefined`. Ein Aufruf von `multiply` würde normalerweise `NaN` zurückgeben. Die zweite Zeile des Beispiels verhindert das jedoch:

```js
function multiply(a, b) {
  b = typeof b !== "undefined" ? b : 1;
  return a * b;
}

console.log(multiply(5)); // 5
```

Mit _Default-Parametern_ ist eine manuelle Prüfung im Funktionskörper nicht mehr nötig. Sie können `1` direkt in der Funktionsdeklaration als Standardwert für `b` festlegen:

```js
function multiply(a, b = 1) {
  return a * b;
}

console.log(multiply(5)); // 5
```

Weitere Einzelheiten finden Sie unter [Default-Parameter](/de/docs/Web/JavaScript/Reference/Functions/Default_parameters) in der Referenz.

### Rest-Parameter

Mit der Syntax für [Rest-Parameter](/de/docs/Web/JavaScript/Reference/Functions/rest_parameters) lässt sich eine unbestimmte Anzahl von Argumenten als Array darstellen.

Im folgenden Beispiel verwendet die Funktion `multiply` _Rest-Parameter_, um alle Argumente ab dem zweiten zu erfassen. Anschließend multipliziert sie diese mit dem ersten Argument.

```js
function multiply(multiplier, ...theArgs) {
  return theArgs.map((x) => multiplier * x);
}

const arr = multiply(2, 1, 2, 3);
console.log(arr); // [2, 4, 6]
```

## Arrow-Funktionen

Ein [Arrow-Funktionsausdruck](/de/docs/Web/JavaScript/Reference/Functions/Arrow_functions) – zur Unterscheidung von einer hypothetischen künftigen JavaScript-Syntax `->` auch _Fat Arrow_ genannt – hat eine kürzere Syntax als ein Funktionsausdruck und besitzt kein eigenes [`this`](/de/docs/Web/JavaScript/Reference/Operators/this), [`arguments`](/de/docs/Web/JavaScript/Reference/Functions/arguments), [`super`](/de/docs/Web/JavaScript/Reference/Operators/super) oder [`new.target`](/de/docs/Web/JavaScript/Reference/Operators/new.target). Arrow-Funktionen sind immer anonym.

Zwei Faktoren waren ausschlaggebend für die Einführung von Arrow-Funktionen: _kürzere Funktionen_ und die _fehlende eigene Bindung_ von `this`.

### Kürzere Funktionen

Bei manchen funktionalen Mustern sind kürzere Funktionen von Vorteil. Vergleichen Sie:

```js
const a = ["Hydrogen", "Helium", "Lithium", "Beryllium"];

const a2 = a.map(function (s) {
  return s.length;
});

console.log(a2); // [8, 6, 7, 9]

const a3 = a.map((s) => s.length);

console.log(a3); // [8, 6, 7, 9]
```

### Kein eigenes this

Vor der Einführung von Arrow-Funktionen legte jede neue Funktion ihren eigenen Wert für [`this`](/de/docs/Web/JavaScript/Reference/Operators/this) fest: ein neues Objekt bei einem Konstruktor, `undefined` bei Funktionsaufrufen im [Strict Mode](/de/docs/Web/JavaScript/Reference/Strict_mode), das Basisobjekt beim Aufruf als „Objektmethode“ und so weiter. Bei einem objektorientierten Programmierstil erwies sich das als wenig geeignet.

```js
function Person() {
  // The Person() constructor defines `this` as itself.
  this.age = 0;

  setInterval(function growUp() {
    // In nonstrict mode, the growUp() function defines `this`
    // as the global object, which is different from the `this`
    // defined by the Person() constructor.
    this.age++;
  }, 1000);
}

const p = new Person();
```

In ECMAScript 3/5 ließ sich dieses Problem beheben, indem der Wert von `this` einer Variablen zugewiesen wurde, die von einer Closure erfasst werden konnte.

```js
function Person() {
  // Some choose `that` instead of `self`.
  // Choose one and be consistent.
  const self = this;
  self.age = 0;

  setInterval(function growUp() {
    // The callback refers to the `self` variable of which
    // the value is the expected object.
    self.age++;
  }, 1000);
}
```

Alternativ konnte eine [gebundene Funktion](/de/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) erstellt werden, damit die Funktion `growUp()` den richtigen `this`-Wert erhielt.

Eine Arrow-Funktion hat kein eigenes `this`; sie verwendet den `this`-Wert des umschließenden Ausführungskontexts. Im folgenden Code hat `this` innerhalb der an `setInterval` übergebenen Funktion daher denselben Wert wie `this` in der umschließenden Funktion:

```js
function Person() {
  this.age = 0;

  setInterval(() => {
    this.age++; // `this` properly refers to the person object
  }, 1000);
}

const p = new Person();
```

{{PreviousNext("Web/JavaScript/Guide/Loops_and_iteration", "Web/JavaScript/Guide/Expressions_and_operators")}}
