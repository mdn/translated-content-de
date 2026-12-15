---
title: async function
slug: Web/JavaScript/Reference/Statements/async_function
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die Deklaration **`async function`** erstellt eine {{Glossary("binding", "Bindung")}} einer neuen asynchronen Funktion an einen bestimmten Namen. Das Schlüsselwort `await` darf im Funktionskörper verwendet werden. Dadurch lässt sich asynchrones, Promise-basiertes Verhalten übersichtlicher schreiben, ohne Promise-Ketten ausdrücklich konfigurieren zu müssen.

Sie können asynchrone Funktionen auch mit dem [`async function`-Ausdruck](/de/docs/Web/JavaScript/Reference/Operators/async_function) definieren.

{{InteractiveExample("JavaScript Demo: async function declaration", "taller")}}

```js interactive-example
function resolveAfter2Seconds() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("resolved");
    }, 2000);
  });
}

async function asyncCall() {
  console.log("calling");
  // Expected output: "calling"
  const result = await resolveAfter2Seconds();
  console.log(result);
  // Expected output: "resolved"
}

asyncCall();
```

## Syntax

```js-nolint
async function name(param0) {
  statements
}
async function name(param0, param1) {
  statements
}
async function name(param0, param1, /* …, */ paramN) {
  statements
}
```

> [!NOTE]
> Zwischen `async` und `function` darf kein Zeilenumbruch stehen. Andernfalls wird [automatisch ein Semikolon eingefügt](/de/docs/Web/JavaScript/Reference/Lexical_grammar#automatic_semicolon_insertion), wodurch `async` zu einem Bezeichner und der Rest zu einer `function`-Deklaration wird.

### Parameter

- `name`
  - : Der Name der Funktion.
- `param` {{optional_inline}}
  - : Der Name eines formalen Parameters der Funktion. Informationen zur Parametersyntax finden Sie in der [Referenz zu Funktionen](/de/docs/Web/JavaScript/Guide/Functions#function_parameters).
- `statements` {{optional_inline}}
  - : Die Anweisungen, aus denen der Funktionskörper besteht. Der `await`-Mechanismus kann verwendet werden.

## Beschreibung

Eine `async function`-Deklaration erstellt ein {{jsxref("AsyncFunction")}}-Objekt. Bei jedem Aufruf einer asynchronen Funktion gibt sie ein neues {{jsxref("Promise")}} zurück. Dieses wird mit dem von der asynchronen Funktion zurückgegebenen Wert erfüllt oder wegen einer innerhalb der Funktion nicht abgefangenen Ausnahme zurückgewiesen.

Asynchrone Funktionen können beliebig viele {{jsxref("Operators/await", "await")}}-Ausdrücke enthalten. Await-Ausdrücke lassen Funktionen, die Promises zurückgeben, wie synchrone Funktionen erscheinen: Sie unterbrechen die Ausführung, bis das zurückgegebene Promise erfüllt oder zurückgewiesen wird. Der Wert, mit dem das Promise erfüllt wurde, wird als Rückgabewert des Await-Ausdrucks behandelt. Mit `async` und `await` können Sie gewöhnliche `try`- und `catch`-Blöcke für asynchronen Code verwenden.

> [!NOTE]
> Das Schlüsselwort `await` ist in regulärem JavaScript-Code nur innerhalb asynchroner Funktionen zulässig. Wenn Sie es außerhalb des Körpers einer asynchronen Funktion verwenden, erhalten Sie einen {{jsxref("SyntaxError")}}.
>
> In [JavaScript-Modulen](/de/docs/Web/JavaScript/Guide/Modules) kann `await` auch eigenständig verwendet werden.

> [!NOTE]
> `async`/`await` soll die Syntax für die Verwendung Promise-basierter APIs vereinfachen. Das Verhalten von `async`/`await` ähnelt einer Kombination aus [Generatoren](/de/docs/Web/JavaScript/Guide/Iterators_and_generators) und Promises.

Asynchrone Funktionen geben immer ein Promise zurück. Ist der Rückgabewert einer asynchronen Funktion nicht ausdrücklich ein Promise, wird er implizit in eines verpackt.

Betrachten Sie beispielsweise den folgenden Code:

```js
async function foo() {
  return 1;
}
```

Er ähnelt diesem Code:

```js
function foo() {
  return Promise.resolve(1);
}
```

Beachten Sie: Obwohl sich der Rückgabewert einer asynchronen Funktion so verhält, als würde er mit `Promise.resolve` verpackt, sind die beiden Fälle nicht gleichwertig. Eine asynchrone Funktion gibt eine andere _Referenz_ zurück, während `Promise.resolve` dieselbe Referenz zurückgibt, wenn der übergebene Wert ein Promise ist. Das kann problematisch sein, wenn Sie ein Promise mit dem Rückgabewert einer asynchronen Funktion auf Gleichheit prüfen möchten.

```js
const p = new Promise((res, rej) => {
  res(1);
});

async function asyncReturn() {
  return p;
}

function basicReturn() {
  return Promise.resolve(p);
}

console.log(p === basicReturn()); // true
console.log(p === asyncReturn()); // false
```

Der Körper einer asynchronen Funktion lässt sich gedanklich durch beliebig viele Await-Ausdrücke in Abschnitte unterteilen. Der Code auf der obersten Ebene bis einschließlich des ersten Await-Ausdrucks (sofern vorhanden) wird synchron ausgeführt. Eine asynchrone Funktion ohne Await-Ausdruck wird daher synchron ausgeführt. Enthält der Funktionskörper jedoch einen Await-Ausdruck, wird die asynchrone Funktion immer asynchron abgeschlossen.

Zum Beispiel:

```js
async function foo() {
  await 1;
}
```

Dies ist auch gleichwertig mit:

```js
function foo() {
  return Promise.resolve(1).then(() => undefined);
}
```

Der Code nach jedem Await-Ausdruck lässt sich als Teil eines `.then`-Callbacks betrachten. So wird mit jedem erneuten Eintritt in die Funktion schrittweise eine Promise-Kette aufgebaut. Der Rückgabewert bildet das letzte Glied dieser Kette.

Im folgenden Beispiel warten wir nacheinander auf zwei Promises. Die Ausführung von `foo` erfolgt in drei Phasen:

1. Die erste Zeile des Funktionskörpers von `foo` wird synchron ausgeführt. Dabei wird der Await-Ausdruck für das noch ausstehende Promise eingerichtet. Anschließend wird die Ausführung von `foo` unterbrochen und die Kontrolle an die Funktion zurückgegeben, die `foo` aufgerufen hat.
2. Sobald das erste Promise erfüllt oder zurückgewiesen wurde, wird die Ausführung von `foo` fortgesetzt. Der Wert, mit dem das erste Promise erfüllt wurde (sofern es nicht zurückgewiesen wurde), wird vom Await-Ausdruck zurückgegeben. Hier wird `1` der Variablen `result1` zugewiesen. Die Ausführung wird fortgesetzt und der zweite Await-Ausdruck ausgewertet. Danach wird `foo` erneut unterbrochen und die Kontrolle abgegeben.
3. Sobald das zweite Promise erfüllt oder zurückgewiesen wurde, wird die Ausführung von `foo` erneut fortgesetzt. Der Wert, mit dem das zweite Promise erfüllt wurde, wird vom zweiten Await-Ausdruck zurückgegeben. Hier wird `2` der Variablen `result2` zugewiesen. Anschließend wird der Rückgabeausdruck ausgewertet, sofern einer vorhanden ist. Der standardmäßige Rückgabewert `undefined` wird als Wert zurückgegeben, mit dem das aktuelle Promise erfüllt wird.

```js
async function foo() {
  const result1 = await new Promise((resolve) =>
    setTimeout(() => resolve("1")),
  );
  const result2 = await new Promise((resolve) =>
    setTimeout(() => resolve("2")),
  );
}
foo();
```

Beachten Sie, dass die Promise-Kette nicht auf einmal aufgebaut wird. Stattdessen entsteht sie schrittweise, während die asynchrone Funktion wiederholt die Kontrolle abgibt und zurückerhält. Bei nebenläufigen asynchronen Vorgängen müssen Sie daher besonders auf die Fehlerbehandlung achten.

Im folgenden Code tritt beispielsweise ein Fehler wegen einer nicht behandelten Promise-Zurückweisung auf, obwohl weiter hinten in der Promise-Kette ein `.catch`-Handler eingerichtet ist. Der Grund dafür ist, dass `p2` erst dann in die Promise-Kette eingebunden wird, wenn die Ausführung nach `p1` fortgesetzt wird.

```js
async function foo() {
  const p1 = new Promise((resolve) => setTimeout(() => resolve("1"), 1000));
  const p2 = new Promise((_, reject) =>
    setTimeout(() => reject(new Error("failed")), 500),
  );
  const results = [await p1, await p2]; // Do not do this! Use Promise.all or Promise.allSettled instead.
}
foo().catch(() => {}); // Attempt to swallow all errors...
```

`async function`-Deklarationen verhalten sich ähnlich wie {{jsxref("Statements/function", "function")}}-Deklarationen: Sie werden an den Anfang ihres Gültigkeitsbereichs {{Glossary("Hoisting", "verschoben")}} und können überall innerhalb dieses Bereichs aufgerufen werden. Eine erneute Deklaration ist nur in bestimmten Kontexten möglich.

## Beispiele

### Asynchrone Funktionen und Ausführungsreihenfolge

```js
function resolveAfter2Seconds() {
  console.log("starting slow promise");
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("slow");
      console.log("slow promise is done");
    }, 2000);
  });
}

function resolveAfter1Second() {
  console.log("starting fast promise");
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("fast");
      console.log("fast promise is done");
    }, 1000);
  });
}

async function sequentialStart() {
  console.log("== sequentialStart starts ==");

  // 1. Start a timer, log after it's done
  const slow = resolveAfter2Seconds();
  console.log(await slow);

  // 2. Start the next timer after waiting for the previous one
  const fast = resolveAfter1Second();
  console.log(await fast);

  console.log("== sequentialStart done ==");
}

async function sequentialWait() {
  console.log("== sequentialWait starts ==");

  // 1. Start two timers without waiting for each other
  const slow = resolveAfter2Seconds();
  const fast = resolveAfter1Second();

  // 2. Wait for the slow timer to complete, and then log the result
  console.log(await slow);
  // 3. Wait for the fast timer to complete, and then log the result
  console.log(await fast);

  console.log("== sequentialWait done ==");
}

async function concurrent1() {
  console.log("== concurrent1 starts ==");

  // 1. Start two timers concurrently and wait for both to complete
  const results = await Promise.all([
    resolveAfter2Seconds(),
    resolveAfter1Second(),
  ]);
  // 2. Log the results together
  console.log(results[0]);
  console.log(results[1]);

  console.log("== concurrent1 done ==");
}

async function concurrent2() {
  console.log("== concurrent2 starts ==");

  // 1. Start two timers concurrently, log immediately after each one is done
  await Promise.all([
    (async () => console.log(await resolveAfter2Seconds()))(),
    (async () => console.log(await resolveAfter1Second()))(),
  ]);
  console.log("== concurrent2 done ==");
}

sequentialStart(); // after 2 seconds, logs "slow", then after 1 more second, "fast"

// wait above to finish
setTimeout(sequentialWait, 4000); // after 2 seconds, logs "slow" and then "fast"

// wait again
setTimeout(concurrent1, 7000); // same as sequentialWait

// wait again
setTimeout(concurrent2, 10000); // after 1 second, logs "fast", then after 1 more second, "slow"
```

#### await und Nebenläufigkeit

In `sequentialStart` wird die Ausführung beim ersten `await` für 2 Sekunden und beim zweiten `await` für eine weitere Sekunde unterbrochen. Der zweite Timer wird erst erstellt, nachdem der erste ausgelöst wurde. Daher ist der Code nach 3 Sekunden abgeschlossen.

In `sequentialWait` werden beide Timer erstellt, bevor mit `await` auf sie gewartet wird. Die Timer laufen nebenläufig, sodass der Code nach 2 statt 3 Sekunden abgeschlossen ist – also nach Ablauf des langsameren Timers. Die `await`-Aufrufe werden jedoch weiterhin nacheinander ausgeführt. Das zweite `await` wartet daher, bis das erste abgeschlossen ist. In diesem Fall wird das Ergebnis des schnelleren Timers erst nach dem des langsameren verarbeitet.

Wenn Sie nach Abschluss von zwei oder mehr nebenläufig ausgeführten Vorgängen sicher weitere Aufgaben ausführen möchten, müssen Sie zuvor auf einen Aufruf von {{jsxref("Promise.all()")}} oder {{jsxref("Promise.allSettled()")}} warten.

> [!WARNING]
> Die Funktionen `sequentialWait` und `concurrent1` sind funktional nicht gleichwertig.
>
> Wenn in `sequentialWait` das Promise `fast` zurückgewiesen wird, bevor `slow` erfüllt ist, tritt ein Fehler wegen einer nicht behandelten Promise-Zurückweisung auf – unabhängig davon, ob der aufrufende Code eine catch-Klausel eingerichtet hat.
>
> In `concurrent1` baut `Promise.all` die Promise-Kette auf einmal auf. Dadurch schlägt der Vorgang unabhängig von der Reihenfolge der Promise-Zurückweisungen sofort fehl. Der Fehler tritt stets innerhalb der eingerichteten Promise-Kette auf und kann auf übliche Weise abgefangen werden.

### Eine Promise-Kette mit einer asynchronen Funktion umschreiben

Eine API, die ein {{jsxref("Promise")}} zurückgibt, führt zu einer Promise-Kette und teilt die Funktion in viele Abschnitte auf. Betrachten Sie den folgenden Code:

```js
function getProcessedData(url) {
  return downloadData(url) // returns a promise
    .catch((e) => downloadFallbackData(url)) // returns a promise
    .then((v) => processDataInWorker(v)); // returns a promise
}
```

Er lässt sich wie folgt mit einer einzigen asynchronen Funktion umschreiben:

```js
async function getProcessedData(url) {
  let v;
  try {
    v = await downloadData(url);
  } catch (e) {
    v = await downloadFallbackData(url);
  }
  return processDataInWorker(v);
}
```

Alternativ können Sie `catch()` an die Promise-Kette anhängen:

```js
async function getProcessedData(url) {
  const v = await downloadData(url).catch((e) => downloadFallbackData(url));
  return processDataInWorker(v);
}
```

Beachten Sie, dass in beiden umgeschriebenen Versionen nach dem Schlüsselwort `return` kein `await` steht, obwohl dies ebenfalls zulässig wäre: Der Rückgabewert einer asynchronen Funktion wird implizit mit {{jsxref("Promise.resolve")}} verpackt, sofern er nicht bereits selbst ein Promise ist (wie in den Beispielen).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Leitfaden zu Funktionen](/de/docs/Web/JavaScript/Guide/Functions)
- [Leitfaden zur Verwendung von Promises](/de/docs/Web/JavaScript/Guide/Using_promises)
- [Funktionen](/de/docs/Web/JavaScript/Reference/Functions)
- {{jsxref("AsyncFunction")}}
- [`async function`-Ausdruck](/de/docs/Web/JavaScript/Reference/Operators/async_function)
- {{jsxref("Statements/function", "function")}}
- {{jsxref("Statements/function*", "function*")}}
- {{jsxref("Statements/async_function*", "async function*")}}
- {{jsxref("Operators/await", "await")}}
- {{jsxref("Promise")}}
- [Asynchrone JavaScript-Funktionen dekorieren](https://innolitics.com/10x/javascript-decorators-for-promise-returning-functions/) auf innolitics.com (2016)
