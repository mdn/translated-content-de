---
title: Promise.prototype.finally()
short-title: finally()
slug: Web/JavaScript/Reference/Global_Objects/Promise/finally
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die Methode **`finally()`** von {{jsxref("Promise")}}-Instanzen plant die Ausführung einer Funktion ein, sobald das Promise abgeschlossen ist (entweder erfüllt oder zurückgewiesen). Sie gibt sofort ein weiteres {{jsxref("Promise")}}-Objekt zurück, sodass Sie Aufrufe anderer Promise-Methoden [verketten](/de/docs/Web/JavaScript/Guide/Using_promises#chaining) können.

Wie der [`finally`](/de/docs/Web/JavaScript/Reference/Statements/try...catch#the_finally_block)-Block ist diese Methode in der Regel für Bereinigungsaktionen gedacht, unabhängig vom Ergebnis des Promise. Dadurch müssen Sie Code nicht sowohl im {{jsxref("Promise/then", "then()")}}- als auch im {{jsxref("Promise/catch", "catch()")}}-Handler des Promise duplizieren.

{{InteractiveExample("JavaScript Demo: Promise.prototype.finally()", "taller")}}

```js interactive-example
function checkMail() {
  return new Promise((resolve, reject) => {
    if (Math.random() > 0.5) {
      resolve("Mail has arrived");
    } else {
      reject(new Error("Failed to arrive"));
    }
  });
}

checkMail()
  .then((mail) => {
    console.log(mail);
    // Expected output (if fulfilled): "Mail has arrived"
  })
  .catch((err) => {
    console.error(err);
    // Expected output (if rejected): Error: Failed to arrive
  })
  .finally(() => {
    console.log("Experiment completed");
    // Expected output: "Experiment completed"
  });
```

## Syntax

```js-nolint
promiseInstance.finally(onFinally)
```

### Parameter

- `onFinally`
  - : Eine Funktion, die asynchron ausgeführt wird, sobald dieses Promise abgeschlossen ist. Wenn die Funktion ein Promise zurückgibt, wartet das resultierende Promise, bis dieses Promise abgeschlossen ist, bevor es fortfährt. Wird das zurückgegebene Promise zurückgewiesen, wird das resultierende Promise aus demselben Grund zurückgewiesen. Jeder andere Rückgabewert sowie der Erfüllungswert des zurückgegebenen Promise werden ignoriert.

### Rückgabewert

Gibt sofort ein neues {{jsxref("Promise")}} zurück. Dieses neue Promise ist bei der Rückgabe immer noch ausstehend, unabhängig vom Status des aktuellen Promise. Wenn `onFinally` einen Fehler auslöst oder ein zurückgewiesenes Promise zurückgibt, wird das neue Promise mit diesem Wert zurückgewiesen. Andernfalls nimmt das neue Promise denselben Zustand wie das aktuelle Promise an.

## Beschreibung

Die Methode `finally()` kann nützlich sein, wenn Sie nach Abschluss des Promise etwas verarbeiten oder bereinigen möchten, unabhängig von dessen Ergebnis.

Die Methode `finally()` ist einem Aufruf von {{jsxref("Promise/then", "then(onFinally, onFinally)")}} sehr ähnlich. Es gibt jedoch einige Unterschiede:

- Wenn Sie eine Funktion direkt an der Aufrufstelle erstellen, können Sie sie einmal übergeben, statt sie zweimal angeben oder eine Variable dafür erstellen zu müssen.
- Der `onFinally`-Callback erhält kein Argument. Er ist für Fälle gedacht, in denen Sie den Grund für die Zurückweisung oder den Erfüllungswert _nicht benötigen_. Daher muss dieser Wert auch nicht übergeben werden.
- Ein Aufruf von `finally()` ist normalerweise transparent und spiegelt den letztendlichen Zustand des ursprünglichen Promise wider. Zum Beispiel:
  - Anders als `Promise.resolve(2).then(() => 77, () => 77)`, das ein Promise zurückgibt, das schließlich mit dem Wert `77` erfüllt wird, gibt `Promise.resolve(2).finally(() => 77)` ein Promise zurück, das schließlich mit dem Wert `2` erfüllt wird.
  - Ebenso gibt `Promise.reject(3).finally(() => 88)` ein Promise zurück, das schließlich mit dem Grund `3` zurückgewiesen wird – anders als `Promise.reject(3).then(() => 88, () => 88)`, das ein Promise zurückgibt, das schließlich mit dem Wert `88` erfüllt wird.

> [!NOTE]
> Ein `throw` (oder die Rückgabe eines zurückgewiesenen Promise) im `finally`-Callback führt dennoch dazu, dass das zurückgegebene Promise zurückgewiesen wird. Beispielsweise wird das zurückgegebene Promise sowohl bei `Promise.reject(3).finally(() => { throw 99; })` als auch bei `Promise.reject(3).finally(() => Promise.reject(99))` mit dem Grund `99` zurückgewiesen.

Wie {{jsxref("Promise/catch", "catch()")}} ruft `finally()` intern die Methode `then` auf dem Objekt auf, für das es aufgerufen wurde. Wenn `onFinally` keine Funktion ist, wird `then()` mit `onFinally` als beiden Argumenten aufgerufen. Bei {{jsxref("Promise.prototype.then()")}} bedeutet das, dass kein nutzbarer Handler angehängt wird. Andernfalls wird `then()` mit zwei intern erstellten Funktionen aufgerufen, die sich wie folgt verhalten:

> [!WARNING]
> Dies dient nur zur Veranschaulichung und ist kein Polyfill.

```js
promise.then(
  (value) => Promise.resolve(onFinally()).then(() => value),
  (reason) =>
    Promise.resolve(onFinally()).then(() => {
      throw reason;
    }),
);
```

Da `finally()` die Methode `then()` aufruft, unterstützt es Unterklassen. Beachten Sie außerdem den obigen Aufruf von {{jsxref("Promise.resolve()")}}: Tatsächlich wird der Rückgabewert von `onFinally()` mit demselben Algorithmus wie bei `Promise.resolve()` verarbeitet. Als Konstruktor für das dabei erzeugte Promise wird jedoch die Unterklasse verwendet. `finally()` erhält diesen Konstruktor über [`promise.constructor[Symbol.species]`](/de/docs/Web/JavaScript/Reference/Global_Objects/Promise/Symbol.species).

## Beispiele

### Verwendung von finally()

```js
let isLoading = true;

fetch(myRequest)
  .then((response) => {
    const contentType = response.headers.get("content-type");
    if (contentType && contentType.includes("application/json")) {
      return response.json();
    }
    throw new TypeError("Oops, we haven't got JSON!");
  })
  .then((json) => {
    /* process your JSON further */
  })
  .catch((error) => {
    console.error(error); // this line can also throw, e.g. when console = {}
  })
  .finally(() => {
    isLoading = false;
  });
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Polyfill für `Promise.prototype.finally` in `core-js`](https://core-js.io/docs/features/ecmascript/promise)
- [es-shims-Polyfill für `Promise.prototype.finally`](https://www.npmjs.com/package/promise.prototype.finally)
- {{jsxref("Promise")}}
- {{jsxref("Promise.prototype.then()")}}
- {{jsxref("Promise.prototype.catch()")}}
