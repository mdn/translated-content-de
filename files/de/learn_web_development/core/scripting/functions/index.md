---
title: Funktionen – wiederverwendbare Codeblöcke
short-title: Functions
slug: Learn_web_development/Core/Scripting/Functions
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

{{PreviousMenuNext("Learn_web_development/Core/Scripting/Test_your_skills/Loops","Learn_web_development/Core/Scripting/Build_your_own_function", "Learn_web_development/Core/Scripting")}}

Ein weiteres grundlegendes Konzept beim Programmieren sind **Funktionen**. Sie ermöglichen es Ihnen, Code für eine bestimmte Aufgabe in einem definierten Block zu speichern und ihn bei Bedarf mit einem einzigen kurzen Aufruf auszuführen – statt denselben Code immer wieder schreiben zu müssen. In diesem Artikel befassen wir uns mit grundlegenden Konzepten rund um Funktionen: ihrer Syntax, ihrer Definition und ihrem Aufruf sowie Gültigkeitsbereichen und Parametern.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>Kenntnisse in <a href="/de/docs/Learn_web_development/Core/Structuring_content">HTML</a> und den <a href="/de/docs/Learn_web_development/Core/Styling_basics">Grundlagen von CSS</a> sowie Vertrautheit mit den JavaScript-Grundlagen aus den vorherigen Lektionen.</td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Der Zweck von Funktionen: wiederverwendbare Codeblöcke erstellen, die bei Bedarf aufgerufen werden können.</li>
          <li>Funktionen werden in JavaScript überall verwendet.</li>
          <li>Einige Funktionen sind im Browser integriert, andere werden selbst definiert.</li>
          <li>Der Unterschied zwischen Funktionen und Methoden.</li>
          <li>Funktionen aufrufen.</li>
          <li>Anonyme Funktionen und Arrow-Funktionen.</li>
          <li>Funktionsparameter definieren und beim Aufruf Argumente übergeben.</li>
          <li>Globaler Gültigkeitsbereich und Gültigkeitsbereich von Funktionen und Blöcken.</li>
          <li>Verstehen, was Callback-Funktionen sind.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Wo finde ich Funktionen?

In JavaScript begegnen Ihnen Funktionen überall. Tatsächlich haben wir im bisherigen Kurs bereits durchgehend Funktionen verwendet, aber noch kaum darüber gesprochen. Jetzt ist es an der Zeit, Funktionen ausdrücklich zu behandeln und ihre Syntax kennenzulernen.

Fast immer, wenn Sie eine JavaScript-Konstruktion mit einem Klammerpaar – `()` – verwenden und es sich **nicht** um eine gängige Sprachkonstruktion wie eine [for-Schleife](/de/docs/Learn_web_development/Core/Scripting/Loops#the_standard_for_loop), eine [while- oder do...while-Schleife](/de/docs/Learn_web_development/Core/Scripting/Loops#while_and_do...while) oder eine [if...else-Anweisung](/de/docs/Learn_web_development/Core/Scripting/Conditionals#if...else_statements) handelt, verwenden Sie eine Funktion.

## Im Browser integrierte Funktionen

In diesem Kurs haben wir bereits häufig im Browser integrierte Funktionen verwendet.

Jedes Mal, wenn wir beispielsweise eine Zeichenfolge bearbeitet haben:

```js
const myText = "I am a string";
const newString = myText.replace("string", "sausage");
console.log(newString);
// the replace() string function takes a source string,
// and a target string and replaces the source string,
// with the target string, and returns the newly formed string
```

Oder jedes Mal, wenn wir ein Array bearbeitet haben:

```js
const myArray = ["I", "love", "chocolate", "frogs"];
const madeAString = myArray.join(" ");
console.log(madeAString);
// the join() function takes an array, joins
// all the array items together into a single
// string, and returns this new string
```

Oder jedes Mal, wenn wir eine Zufallszahl erzeugt haben:

```js
const myNumber = Math.random();
// the random() function generates a random number between
// 0 and up to but not including 1, and returns that number
```

Haben wir eine _Funktion_ verwendet!

> [!NOTE]
> Sie können diese Zeilen in die JavaScript-Konsole Ihres Browsers eingeben, um sich bei Bedarf ihre Funktionsweise noch einmal anzusehen.

Die JavaScript-Sprache verfügt über viele integrierte Funktionen, mit denen Sie nützliche Aufgaben erledigen können, ohne den gesamten Code selbst schreiben zu müssen. Tatsächlich ließe sich ein Teil des Codes, der beim **Aufrufen** einer integrierten Browserfunktion ausgeführt wird, gar nicht in JavaScript schreiben. Viele dieser Funktionen greifen auf Teile des zugrunde liegenden Browsercodes zu. Dieser ist größtenteils in systemnahen Sprachen wie C++ geschrieben, nicht in Websprachen wie JavaScript.

Beachten Sie, dass nicht alle integrierten Browserfunktionen zur JavaScript-Kernsprache gehören. Einige sind Bestandteil von Browser-APIs, die die Standardsprache um weitere Funktionen ergänzen (weitere Erläuterungen finden Sie in [diesem früheren Abschnitt unseres Kurses](/de/docs/Learn_web_development/Core/Scripting/What_is_JavaScript#so_what_can_it_really_do)). In einem späteren Modul werden wir uns eingehender mit Browser-APIs beschäftigen.

## Funktionen und Methoden

**Funktionen**, die zu Objekten gehören, heißen **Methoden**. Objekte lernen Sie später in diesem Modul kennen. Zunächst möchten wir lediglich mögliche Unklarheiten über den Unterschied zwischen Methoden und Funktionen beseitigen – in weiterführenden Webressourcen werden Ihnen wahrscheinlich beide Begriffe begegnen.

Der bisher verwendete integrierte Code umfasst sowohl **Funktionen** als auch **Methoden**. Eine vollständige Liste der integrierten Funktionen sowie der integrierten Objekte und ihrer Methoden finden Sie [in unserer JavaScript-Referenz](/de/docs/Web/JavaScript/Reference/Global_Objects).

Im bisherigen Kurs haben Sie auch viele **selbst definierte Funktionen** gesehen – Funktionen, die in Ihrem Code und nicht im Browser definiert sind. Immer wenn auf einen selbst gewählten Namen unmittelbar Klammern folgten, haben Sie eine selbst definierte Funktion verwendet. Im Beispiel mit den [100 zufälligen Kreisen](/de/docs/Learn_web_development/Core/Scripting/Loops#looping_code_example) aus unserem Artikel über Schleifen haben wir eine selbst definierte Funktion `draw()` verwendet, die so aussieht:

```js
function draw() {
  ctx.clearRect(0, 0, WIDTH, HEIGHT);
  for (let i = 0; i < 100; i++) {
    ctx.beginPath();
    ctx.fillStyle = "rgb(255 0 0 / 50%)";
    ctx.arc(random(WIDTH), random(HEIGHT), random(50), 0, 2 * Math.PI);
    ctx.fill();
  }
}
```

Diese Funktion zeichnet 100 zufällige Kreise in ein {{htmlelement("canvas")}}-Element. Jedes Mal, wenn wir das tun möchten, können wir die Funktion wie folgt aufrufen, statt den gesamten Code erneut zu schreiben:

```js
draw();
```

Funktionen können beliebigen Code enthalten, auch Aufrufe anderer Funktionen. Die oben gezeigte Funktion `draw()` ruft beispielsweise die Funktion `random()` dreimal auf. `random()` ist durch folgenden Code definiert:

```js
function random(number) {
  return Math.floor(Math.random() * number);
}
```

Wir benötigten diese Funktion, weil die im Browser integrierte Funktion [`Math.random()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Math/random) nur eine zufällige Dezimalzahl zwischen 0 und 1 erzeugt. Wir wollten dagegen eine zufällige ganze Zahl zwischen 0 und einer angegebenen Zahl.

## Funktionen aufrufen

Wahrscheinlich ist Ihnen das inzwischen klar. Der Vollständigkeit halber: Damit Sie eine definierte Funktion verwenden können, müssen Sie sie ausführen – oder **aufrufen**. Dazu schreiben Sie den Funktionsnamen an der entsprechenden Stelle im Code, gefolgt von Klammern.

```js
function myFunction() {
  alert("hello");
}

myFunction();
// calls the function once
```

> [!NOTE]
> Diese Art, eine Funktion zu erstellen, wird auch als _Funktionsdeklaration_ bezeichnet. Sie wird immer vorgezogen („hoisted“). Das bedeutet, dass Sie die Funktion bereits vor ihrer Definition aufrufen können.

## Funktionsargumente und -parameter

Einige Funktionen benötigen beim Aufruf **Argumente** – Werte, die Sie innerhalb der Funktionsklammern angeben müssen, damit die Funktion ihre Aufgabe erfüllen kann.

Sie werden auch den Begriff **Parameter** hören, der häufig mit _Argumenten_ gleichgesetzt wird. In informellen Gesprächen ist das oft unproblematisch, technisch bezeichnen die Begriffe jedoch Unterschiedliches: Parameter sind die Variablen, die in einer Funktionsdefinition aufgeführt sind. Argumente sind die Werte, die beim Funktionsaufruf für diese Parameter übergeben werden.

Sehen wir uns einige Beispiele an. Die Funktion [`Math.random()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Math/random) benötigt keine Argumente. Bei jedem Aufruf gibt sie eine Zufallszahl zwischen 0 und 1 zurück:

```js
const myNumber = Math.random();
```

Die Funktion [`replace()`](/de/docs/Web/JavaScript/Reference/Global_Objects/String/replace) für Zeichenfolgen benötigt dagegen zwei Argumente: die Teilzeichenfolge, nach der in der ursprünglichen Zeichenfolge gesucht werden soll, und die Teilzeichenfolge, durch die sie ersetzt werden soll:

```js
const myText = "I am a string";
const newString = myText.replace("string", "sausage");
```

> [!NOTE]
> Wenn Sie mehrere Parameter oder Argumente angeben, trennen Sie sie durch Kommas.

### Optionale Parameter

Manche Parameter sind optional. Für sie müssen Sie beim Funktionsaufruf kein Argument angeben. Wenn Sie keines angeben, verwendet die Funktion normalerweise einen Standardwert. Beispielsweise ist der Parameter der Array-Funktion [`join()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Array/join) optional:

```js
const myArray = ["I", "love", "chocolate", "frogs"];
const madeAString = myArray.join(" ");
console.log(madeAString);
// returns 'I love chocolate frogs'

const madeAnotherString = myArray.join();
console.log(madeAnotherString);
// returns 'I,love,chocolate,frogs'
```

Wenn Sie kein Argument für ein Verbindungs- oder Trennzeichen angeben, wird standardmäßig ein Komma verwendet.

### Standardwerte für Parameter

Wenn Sie selbst eine Funktion schreiben und optionale Parameter definieren möchten, können Sie Standardwerte festlegen. Schreiben Sie dazu nach dem Parameternamen `=`, gefolgt vom Standardwert:

```js
function hello(name = "Chris") {
  console.log(`Hello ${name}!`);
}

hello("Ari"); // Hello Ari!
hello(); // Hello Chris!
```

## Anonyme Funktionen und Arrow-Funktionen

Bisher haben wir Funktionen so erstellt:

```js
function myFunction() {
  alert("hello");
}
```

Sie können aber auch eine Funktion ohne Namen erstellen:

```js
(function () {
  alert("hello");
});
```

Eine solche Funktion heißt **anonyme Funktion**, weil sie keinen Namen hat. Anonyme Funktionen begegnen Ihnen häufig, wenn eine Funktion eine andere Funktion als Argument erwartet. In diesem Fall wird die anonyme Funktion oft als Argument übergeben.

> [!NOTE]
> Diese Art, eine Funktion zu erstellen, wird auch als _Funktionsausdruck_ bezeichnet. Anders als Funktionsdeklarationen werden Funktionsausdrücke nicht vorgezogen („hoisted“).

### Beispiel für eine anonyme Funktion

Angenommen, Sie möchten Code ausführen, wenn eine Person etwas in ein Textfeld eingibt. Dazu können Sie die Funktion [`addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener) des Textfelds aufrufen. Diese Funktion erwartet mindestens zwei Argumente:

- Den Namen des Events, auf das reagiert werden soll – in diesem Fall [`keydown`](/de/docs/Web/API/Element/keydown_event).
- Eine Funktion, die ausgeführt wird, wenn das Event eintritt.

Wenn eine Taste gedrückt wird, ruft der Browser die übergebene Funktion auf und übergibt ihr einen Parameter mit Informationen zum Event, einschließlich der gedrückten Taste:

```js
function logKey(event) {
  console.log(`You pressed "${event.key}".`);
}

textBox.addEventListener("keydown", logKey);
```

Statt eine separate Funktion `logKey()` zu definieren, können Sie eine anonyme Funktion an `addEventListener()` übergeben:

```js
textBox.addEventListener("keydown", function (event) {
  console.log(`You pressed "${event.key}".`);
});
```

### Arrow-Funktionen

Wenn Sie eine solche anonyme Funktion übergeben, können Sie alternativ eine **Arrow-Funktion** verwenden. Statt `function(event)` schreiben Sie `(event) =>`:

```js
textBox.addEventListener("keydown", (event) => {
  console.log(`You pressed "${event.key}".`);
});
```

Wenn die Funktion nur ein Argument entgegennimmt, können Sie die Klammern darum weglassen:

```js-nolint
textBox.addEventListener("keydown", event => {
  console.log(`You pressed "${event.key}".`);
});
```

Wenn Ihre Funktion nur aus einer einzigen Zeile mit einer `return`-Anweisung besteht, können Sie außerdem die geschweiften Klammern und das Schlüsselwort `return` weglassen. Der Ausdruck wird dann implizit zurückgegeben. Im folgenden Beispiel verwenden wir die Methode {{jsxref("Array.prototype.map()","map()")}} von `Array`, um jeden Wert im ursprünglichen Array zu verdoppeln:

```js-nolint
const originals = [1, 2, 3];

const doubled = originals.map(item => item * 2);

console.log(doubled); // [2, 4, 6]
```

Die Methode `map()` übergibt jedes Element des Arrays an die angegebene Funktion. Anschließend übernimmt sie deren Rückgabewert in ein neues Array.

Die Arrow-Funktion ist sehr kompakt. Mit einer regulären anonymen Callback-Funktion sähe unser `map()`-Code so aus:

```js
const doubled = originals.map(function (item) {
  return item * 2;
});
```

Mit derselben kompakten Arrow-Funktionssyntax können Sie auch das Beispiel mit `addEventListener()` umschreiben:

```js-nolint
textBox.addEventListener("keydown", (event) =>
  console.log(`You pressed "${event.key}".`)
);
```

In diesem Fall wird der Wert von `console.log()` – also `undefined` – implizit aus der Callback-Funktion zurückgegeben.

Wir empfehlen Arrow-Funktionen, da sie Ihren Code kürzer und lesbarer machen können. Weitere Informationen finden Sie im [Abschnitt über Arrow-Funktionen im JavaScript-Leitfaden](/de/docs/Web/JavaScript/Guide/Functions#arrow_functions) und auf unserer [Referenzseite zu Arrow-Funktionen](/de/docs/Web/JavaScript/Reference/Functions/Arrow_functions).

> [!NOTE]
> Zwischen Arrow-Funktionen und regulären Funktionen gibt es einige feine Unterschiede. Sie gehen über den Rahmen dieses einführenden Tutorials hinaus und dürften für die hier besprochenen Fälle keine Rolle spielen. Weitere Informationen finden Sie in der [Referenzdokumentation zu Arrow-Funktionen](/de/docs/Web/JavaScript/Reference/Functions/Arrow_functions).

### Interaktives Beispiel für eine Arrow-Funktion

Hier ist eine vollständige, funktionsfähige Version des oben besprochenen `keydown`-Beispiels:

Das HTML:

```html
<input id="textBox" type="text" />
<div id="output"></div>
```

Das JavaScript:

```js
const textBox = document.querySelector("#textBox");
const output = document.querySelector("#output");

textBox.addEventListener("keydown", (event) => {
  output.textContent = `You pressed "${event.key}".`;
});
```

```css hidden
div {
  margin: 0.5rem 0;
}
```

Das Ergebnis – geben Sie etwas in das Textfeld ein und sehen Sie sich die Ausgabe an:

{{EmbedLiveSample("Arrow function live sample", 100, 100)}}

## Gültigkeitsbereiche von Funktionen und Namenskonflikte

Sprechen wir nun über den {{Glossary("scope", "Gültigkeitsbereich")}} – ein wichtiges Konzept im Zusammenhang mit Funktionen. Wenn Sie eine Funktion erstellen, befinden sich die darin definierten Variablen und anderen Elemente in einem eigenen **Gültigkeitsbereich**. Sie sind damit gewissermaßen in einem separaten Bereich eingeschlossen und für Code außerhalb der Funktion nicht erreichbar.

Der Bereich außerhalb sämtlicher Funktionen auf der obersten Ebene heißt **globaler Gültigkeitsbereich**. Werte, die dort definiert sind, können überall im Code verwendet werden.

JavaScript funktioniert vor allem aus Gründen der Sicherheit und der Organisation so. Manchmal sollen Variablen nicht von überall im Code aus zugänglich sein. Externe Skripte könnten Ihren Code beeinträchtigen und Probleme verursachen, wenn sie dieselben Variablennamen verwenden. Das kann absichtlich oder versehentlich geschehen.

Angenommen, eine HTML-Datei bindet zwei externe JavaScript-Dateien ein, die beide eine Variable und eine Funktion mit demselben Namen definieren:

```html
<!-- Excerpt from the HTML -->
<script src="first.js"></script>
<script src="second.js"></script>
<script>
  greeting();
</script>
```

```js
// first.js
const name = "Chris";
function greeting() {
  alert(`Hello ${name}: welcome to our company.`);
}
```

```js
// second.js
const name = "Zaptec";
function greeting() {
  alert(`Our company is called ${name}.`);
}
```

Sie können sich dieses Beispiel [live auf GitHub ansehen](https://mdn.github.io/learning-area/javascript/building-blocks/functions/conflict.html) (siehe auch den [Quellcode](https://github.com/mdn/learning-area/tree/main/javascript/building-blocks/functions)). Öffnen Sie es in einem separaten Browser-Tab, bevor Sie die folgende Erklärung lesen.

- Wenn das Beispiel im Browser angezeigt wird, erscheint zunächst ein Hinweisfenster mit `Hello Chris: welcome to our company.` Das bedeutet, dass der Aufruf von `greeting()` im internen Skript die Funktion `greeting()` aus der ersten Skriptdatei ausgeführt hat.

- Das zweite Skript wird dagegen überhaupt nicht geladen und ausgeführt. In der Konsole erscheint der Fehler `Uncaught SyntaxError: Identifier 'name' has already been declared`. Der Grund: Die Konstante `name` wurde bereits in `first.js` deklariert. Dieselbe Konstante kann im selben Gültigkeitsbereich nicht zweimal deklariert werden. Weil das zweite Skript nicht geladen wurde, steht die Funktion `greeting()` aus `second.js` nicht zum Aufrufen zur Verfügung.

- Wenn wir die Zeile `const name = "Zaptec";` aus `second.js` entfernen und die Seite neu laden, werden beide Skripte ausgeführt. Im Hinweisfenster steht dann `Our company is called Chris.` Wird eine Funktion _erneut deklariert_, gilt die letzte Deklaration in der Reihenfolge des Quellcodes. Die vorherigen Deklarationen werden damit praktisch überschrieben.

Wenn Sie Teile Ihres Codes in Funktionen kapseln, vermeiden Sie solche Probleme. Das gilt als bewährte Vorgehensweise.

Das lässt sich mit einem Wohnhaus vergleichen:

- Jede Wohnung ist den Menschen vorbehalten, die dort wohnen. Ähnlich verhält es sich mit dem Gültigkeitsbereich einer Funktion: Code innerhalb der Funktion kann auf die darin definierten Variablen und Funktionen zugreifen, Code außerhalb dagegen nicht. Wenn alle Zugang zu jeder Wohnung hätten, könnte es Probleme geben – Gegenstände könnten verschoben, beschädigt oder gestohlen werden!

- Das Gebäude kann auch Gemeinschaftsbereiche haben, etwa einen Pool, einen Fitnessraum oder einen Aufenthaltsraum, die allen zugänglich sind. Das entspricht dem globalen Gültigkeitsbereich: Alles, was dort deklariert ist, steht jeder Funktion zur Verfügung. Alle können die gemeinsam genutzten Bereiche verwenden.

### Mit Gültigkeitsbereichen experimentieren

Sehen wir uns ein konkretes Beispiel für Gültigkeitsbereiche an.

1. Erstellen Sie zunächst eine neue HTML-Datei auf Ihrem lokalen Dateisystem und fügen Sie folgenden Code ein:

   ```html
   <!doctype html>
   <html lang="en-US">
     <head>
       <meta charset="utf-8" />
       <meta name="viewport" content="width=device-width" />
       <title>Function scope example</title>
     </head>
     <body>
       <script>
         const x = 1;

         function a() {
           const y = 2;
         }

         function b() {
           const z = 3;
         }

         function output(value) {
           const para = document.createElement("p");
           document.body.appendChild(para);
           para.textContent = `Value: ${value}`;
         }
       </script>
     </body>
   </html>
   ```

   Der Code enthält zwei Funktionen namens `a()` und `b()` sowie drei Variablen – `x`, `y` und `z`. Zwei der Variablen sind innerhalb der Funktionen definiert, eine im globalen Gültigkeitsbereich. Außerdem enthält der Code eine dritte Funktion namens `output()`, die ein Argument entgegennimmt und es in einem Absatz auf der Seite ausgibt.

2. Öffnen Sie das Beispiel in einem Browser und in Ihrem Texteditor.

3. Öffnen Sie die JavaScript-Konsole in den Entwicklertools Ihres Browsers. Geben Sie dort folgenden Befehl ein:

   ```js
   output(x);
   ```

   Der Wert der Variablen `x` sollte im Browserfenster ausgegeben werden.

4. Geben Sie nun Folgendes in die Konsole ein:

   ```js
   output(y);
   output(z);
   ```

   Beide Aufrufe sollten in der Konsole einen Fehler wie „[ReferenceError: y is not defined](/de/docs/Web/JavaScript/Reference/Errors/Not_defined)“ auslösen. Warum? Wegen des Gültigkeitsbereichs der Funktionen: `y` und `z` sind innerhalb der Funktionen `a()` beziehungsweise `b()` eingeschlossen. Wenn `output()` aus dem globalen Gültigkeitsbereich aufgerufen wird, kann es nicht auf sie zugreifen.

5. Was passiert aber, wenn `output()` innerhalb einer anderen Funktion aufgerufen wird? Ändern Sie `a()` und `b()` so, dass sie wie folgt aussehen:

   ```js
   function a() {
     const y = 2;
     output(y);
   }

   function b() {
     const z = 3;
     output(z);
   }
   ```

   Speichern Sie den Code, laden Sie die Seite im Browser neu und rufen Sie dann `a()` und `b()` über die JavaScript-Konsole auf:

   ```js
   a();
   b();
   ```

   Die Werte von `y` und `z` sollten im Browserfenster ausgegeben werden. Das funktioniert, weil `output()` innerhalb der anderen Funktionen aufgerufen wird – in demselben Gültigkeitsbereich, in dem die auszugebenden Variablen definiert sind. `output()` selbst ist überall verfügbar, da die Funktion im globalen Gültigkeitsbereich definiert ist.

6. Ändern Sie Ihren Code nun wie folgt:

   ```js
   function a() {
     const y = 2;
     output(x);
   }

   function b() {
     const z = 3;
     output(x);
   }
   ```

7. Speichern Sie die Datei, laden Sie die Seite erneut und geben Sie noch einmal Folgendes in die JavaScript-Konsole ein:

   ```js
   a();
   b();
   ```

   Sowohl `a()` als auch `b()` sollten den Wert von `x` im Browserfenster ausgeben. Das funktioniert, obwohl die Aufrufe von `output()` nicht in demselben Gültigkeitsbereich stehen wie die Definition von `x`: `x` ist eine globale Variable und daher überall im Code verfügbar.

8. Ändern Sie Ihren Code abschließend wie folgt:

   ```js
   function a() {
     const y = 2;
     output(z);
   }

   function b() {
     const z = 3;
     output(y);
   }
   ```

9. Speichern Sie die Datei, laden Sie die Seite erneut und geben Sie noch einmal Folgendes in die JavaScript-Konsole ein:

   ```js
   a();
   b();
   ```

   Diesmal lösen die Aufrufe von `a()` und `b()` in der Konsole den lästigen Fehler [ReferenceError: _variable name_ is not defined](/de/docs/Web/JavaScript/Reference/Errors/Not_defined) aus. Die Aufrufe von `output()` befinden sich nicht in denselben Funktionsgültigkeitsbereichen wie die Variablen, die sie ausgeben sollen. Für diese Aufrufe sind die Variablen daher nicht sichtbar.

> [!NOTE]
> Der Fehler [ReferenceError: "x" is not defined](/de/docs/Web/JavaScript/Reference/Errors/Not_defined) gehört zu den häufigsten Fehlern, denen Sie begegnen werden. Wenn er auftritt und Sie sicher sind, dass Sie die betreffende Variable definiert haben, prüfen Sie ihren Gültigkeitsbereich.

#### Ein Exkurs zu Gültigkeitsbereichen in Schleifen und Bedingungen

Auch Werte, die mit `let` oder `const` innerhalb von [Bedingungen](/de/docs/Learn_web_development/Core/Scripting/Conditionals) und [Schleifen](/de/docs/Learn_web_development/Core/Scripting/Loops) deklariert werden, sind auf den jeweiligen Block beschränkt. Das funktioniert ähnlich wie der Gültigkeitsbereich einer Funktion. Wenn Sie dem obigen Beispiel etwa folgende Blöcke hinzufügen:

```js
if (x === 1) {
  const c = 4;
  let d = 5;
}

for (let i = 0; i <= 1; i++) {
  const e = 6;
  let f = 7;
}
```

Dann würden die Aufrufe `output(c)`, `output(d)`, `output(e)` und `output(f)` denselben Fehler **„ReferenceError: [variable-name] is not defined“** auslösen wie zuvor. Die Funktion `output()` kann auf diese Variablen nicht zugreifen, weil sie auf ihre jeweiligen Gültigkeitsbereiche beschränkt sind.

Das ältere Schlüsselwort `var` verhält sich anders. Würden `c`, `d`, `e` und `f` mit `var` deklariert:

```js
if (x === 1) {
  var c = 4;
  var d = 5;
}

for (let i = 0; i <= 1; i++) {
  var e = 6;
  var f = 7;
}
```

Dann würden sie in den globalen Gültigkeitsbereich vorgezogen. Sie könnten daher beispielsweise mit `output(c)` ausgegeben werden. Variablen, die mit `var` innerhalb von Funktionen deklariert werden, bleiben allerdings auf die jeweilige Funktion beschränkt.

Diese Uneinheitlichkeit kann zu Verwirrung und Fehlern führen. Sie ist ein weiterer Grund, `let` und `const` statt `var` zu verwenden.

## Zusammenfassung

In diesem Artikel haben Sie die grundlegenden Konzepte hinter Funktionen kennengelernt. Damit sind Sie auf den nächsten Artikel vorbereitet, in dem wir praktisch vorgehen und Schritt für Schritt eine eigene Funktion erstellen.

## Siehe auch

- [Ausführlicher Leitfaden zu Funktionen](/de/docs/Web/JavaScript/Guide/Functions) – behandelt einige fortgeschrittene Funktionen, die hier nicht berücksichtigt wurden.
- [Referenz zu Funktionen](/de/docs/Web/JavaScript/Reference/Functions)
- [Mit Funktionen weniger Code schreiben](https://scrimba.com/frontend-path-c0j/~04g?via=mdn), Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> – eine interaktive Lektion mit einer hilfreichen Einführung in Funktionen.

{{PreviousMenuNext("Learn_web_development/Core/Scripting/Test_your_skills/Loops","Learn_web_development/Core/Scripting/Build_your_own_function", "Learn_web_development/Core/Scripting")}}
