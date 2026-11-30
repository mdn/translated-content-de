---
title: Reguläre Ausdrücke
slug: Web/JavaScript/Guide/Regular_expressions
l10n:
  sourceCommit: d6269fe413cf1c8c16db981afb9ad2d97f64f226
---

{{PreviousNext("Web/JavaScript/Guide/Representing_dates_times", "Web/JavaScript/Guide/Indexed_collections")}}

Reguläre Ausdrücke sind Muster, mit denen Zeichenkombinationen in Zeichenfolgen gefunden werden.
In JavaScript sind reguläre Ausdrücke außerdem Objekte. Diese Muster werden mit den Methoden {{jsxref("RegExp/exec", "exec()")}} und {{jsxref("RegExp/test", "test()")}} von {{jsxref("RegExp")}} sowie mit den Methoden {{jsxref("String/match", "match()")}}, {{jsxref("String/matchAll", "matchAll()")}}, {{jsxref("String/replace", "replace()")}}, {{jsxref("String/replaceAll", "replaceAll()")}}, {{jsxref("String/search", "search()")}} und {{jsxref("String/split", "split()")}} von {{jsxref("String")}} verwendet.
Dieses Kapitel beschreibt reguläre Ausdrücke in JavaScript. Es bietet einen kurzen Überblick über jedes Syntaxelement. Eine ausführliche Erklärung der jeweiligen Semantik finden Sie in der Referenz zu [regulären Ausdrücken](/de/docs/Web/JavaScript/Reference/Regular_expressions).

## Einen regulären Ausdruck erstellen

Sie können einen regulären Ausdruck auf zwei Arten erstellen:

- Mit einem Literal für reguläre Ausdrücke, das aus einem von Schrägstrichen umschlossenen Muster besteht:

  ```js
  const re = /ab+c/;
  ```

  Die Syntax eines Literals für reguläre Ausdrücke wird beim Parsen des Skripts überprüft.
  Wenn der reguläre Ausdruck unverändert bleibt, ist diese Form kürzer und statisch analysierbar.

- Oder durch Aufruf der Konstruktorfunktion des {{jsxref("RegExp")}}-Objekts:

  ```js
  const re = new RegExp("ab+c");
  ```

  Der Konstruktor überprüft das Muster, wenn er aufgerufen wird.
  Verwenden Sie die Konstruktorfunktion, wenn ein Teil des Musters von einer externen Datenquelle wie einer Benutzereingabe abhängt und daher nicht explizit im Quellcode angegeben werden kann.

## Ein Muster für reguläre Ausdrücke schreiben

Ein Muster für reguläre Ausdrücke besteht aus einfachen Zeichen wie `/abc/` oder aus einer Kombination einfacher und spezieller Zeichen wie `/ab*c/` oder `/Chapter (\d+)\.\d*/`.

### Einfache Muster verwenden

Einfache Muster bestehen aus Zeichen, für die Sie eine direkte Übereinstimmung finden möchten. Das Muster `/abc/` findet beispielsweise nur dann eine Übereinstimmung in einer Zeichenfolge, wenn die exakte Zeichenfolge `"abc"` vorkommt (alle Zeichen zusammen und in dieser Reihenfolge).
In den Zeichenfolgen `"Hi, do you know your abc's?"` und `"The latest airplane designs evolved from slabcraft."` wird eine solche Übereinstimmung gefunden.
In beiden Fällen ist die Teilzeichenfolge `"abc"` die Übereinstimmung.
In der Zeichenfolge `"Grab crab"` wird keine Übereinstimmung gefunden: Sie enthält zwar die Teilzeichenfolge `"ab c"`, aber nicht die exakte Teilzeichenfolge `"abc"`.

> [!NOTE]
> Code, der einfache Regex-Muster verwendet, kann häufig stattdessen String-Methoden wie {{jsxref("String.prototype.includes()")}} oder {{jsxref("String.prototype.startsWith()")}} verwenden. Diese Methoden nehmen Zeichenfolgen direkt entgegen, sodass Sie sich keine Gedanken über das [Escapen](#escaping) spezieller Zeichen machen müssen.

### Spezielle Zeichen verwenden

Wenn bei der Suche mehr als eine direkte Übereinstimmung erforderlich ist, etwa um ein oder mehrere b-Zeichen oder Leerraum zu finden, können Sie spezielle Zeichen in das Muster aufnehmen.
Um beispielsweise _ein einzelnes `"a"`, gefolgt von null oder mehr `"b"`-Zeichen und anschließend einem `"c"`_ zu finden, verwenden Sie das Muster `/ab*c/`: Das `*` nach `"b"` bedeutet „0 oder mehr Vorkommen des vorangehenden Elements“.
In der Zeichenfolge `"cbbabbbbcdebc"` findet dieses Muster die Teilzeichenfolge `"abbbbc"`.

Die folgenden Seiten enthalten Listen der verschiedenen speziellen Zeichen jeder Kategorie sowie Beschreibungen und Beispiele.

- Leitfaden zu [Assertions](/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions)
  - : Assertions umfassen Begrenzungen, die den Anfang und das Ende von Eingaben, Zeilen und Wörtern kennzeichnen, sowie Lookahead- und Lookbehind-Assertions, die den umgebenden Text prüfen.
- Leitfaden zu [Zeichenklassen](/de/docs/Web/JavaScript/Guide/Regular_expressions/Character_classes)
  - : Unterscheiden verschiedene Zeichentypen, beispielsweise Buchstaben und Ziffern.
- Leitfaden zu [Gruppen und Rückverweisen](/de/docs/Web/JavaScript/Guide/Regular_expressions/Groups_and_backreferences)
  - : Gruppen fassen mehrere Muster zu einer Einheit zusammen. Capturing Groups liefern zusätzliche Informationen über Teilübereinstimmungen, wenn mit einem regulären Ausdruck nach Übereinstimmungen in einer Zeichenfolge gesucht wird. Rückverweise beziehen sich auf eine zuvor erfasste Gruppe innerhalb desselben regulären Ausdrucks.
- Leitfaden zu [Quantifizierern](/de/docs/Web/JavaScript/Guide/Regular_expressions/Quantifiers)
  - : Geben an, wie oft Zeichen oder Ausdrücke übereinstimmen sollen.

Die folgende Tabelle fasst die Syntax zusammen, die in den einzelnen Leitfäden behandelt wird:

<table class="standard-table">
  <caption>
    Spezielle Zeichen in regulären Ausdrücken.
  </caption>
  <thead>
    <tr>
      <th scope="col">Zeichen / Konstrukte</th>
      <th scope="col">Zugehöriger Artikel</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <code>[xyz]</code>, <code>[^xyz]</code>, <code>.</code>,
        <code>\d</code>, <code>\D</code>, <code>\w</code>, <code>\W</code>,
        <code>\s</code>, <code>\S</code>, <code>\t</code>, <code>\r</code>,
        <code>\n</code>, <code>\v</code>, <code>\f</code>, <code>[\b]</code>,
        <code>\0</code>, <code>\c<em>X</em></code>, <code>\x<em>HH</em></code>,
        <code>\u<em>HHHH</em></code>, <code>\u<em>{H…H}</em></code>,
        <code><em>x</em>|<em>y</em></code>
      </td>
      <td>
        <p>
          <a
            href="/de/docs/Web/JavaScript/Guide/Regular_expressions/Character_classes"
            >Zeichenklassen</a
          >
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code>^</code>, <code>$</code>, <code>\b</code>, <code>\B</code>,
        <code>x(?=y)</code>, <code>x(?!y)</code>, <code>(?&#x3C;=y)x</code>,
        <code>(?&#x3C;!y)x</code>
      </td>
      <td>
        <p>
          <a
            href="/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions"
            >Assertions</a
          >
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code>(<em>x</em>)</code>, <code>(?&#x3C;Name>x)</code>, <code>(?:<em>x</em>)</code>,
        <code>\<em>n</em></code>, <code>\k&#x3C;Name></code>
      </td>
      <td>
        <p>
          <a
            href="/de/docs/Web/JavaScript/Guide/Regular_expressions/Groups_and_backreferences"
            >Gruppen und Rückverweise</a
          >
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code><em>x</em>*</code>, <code><em>x</em>+</code>, <code><em>x</em>?</code>,
        <code><em>x</em>{<em>n</em>}</code>, <code><em>x</em>{<em>n</em>,}</code>,
        <code><em>x</em>{<em>n</em>,<em>m</em>}</code>
      </td>
      <td>
        <p>
          <a
            href="/de/docs/Web/JavaScript/Guide/Regular_expressions/Quantifiers"
            >Quantifizierer</a
          >
        </p>
      </td>
    </tr>
  </tbody>
</table>

> [!NOTE]
> [Eine umfangreichere Kurzübersicht ist ebenfalls verfügbar](/de/docs/Web/JavaScript/Guide/Regular_expressions/Cheatsheet) (sie fasst lediglich Teile der einzelnen Artikel zusammen).

### Escaping

Wenn Sie eines der speziellen Zeichen wörtlich verwenden müssen (etwa um tatsächlich nach einem `"*"` zu suchen), sollten Sie es mit einem vorangestellten Backslash escapen. Um beispielsweise nach `"a"`, gefolgt von `"*"` und danach `"b"`, zu suchen, verwenden Sie `/a\*b/` – der Backslash „escapt“ das `"*"`, sodass es wörtlich statt als spezielles Zeichen interpretiert wird.

> [!NOTE]
> Wenn Sie ein spezielles Zeichen finden möchten, können Sie es in vielen Fällen alternativ zum Escapen in eine [Zeichenklasse](/de/docs/Web/JavaScript/Guide/Regular_expressions/Character_classes) einschließen, beispielsweise `/a[*]b/`.

Wenn Sie ein Literal für reguläre Ausdrücke schreiben und einen Schrägstrich ("/") außerhalb einer Zeichenklasse finden möchten, müssen Sie ihn ebenfalls escapen (andernfalls beendet er das Muster).
Um beispielsweise nach der Zeichenfolge "/example/" zu suchen, auf die ein oder mehrere alphabetische Zeichen folgen, verwenden Sie `/\/example\/[a-z]+/i` – die Backslashes vor den Schrägstrichen sorgen dafür, dass diese wörtlich interpretiert werden.

Um einen wörtlichen Backslash zu finden, müssen Sie den Backslash escapen.
Um beispielsweise die Zeichenfolge "C:\\" zu finden, wobei "C" ein beliebiger ASCII-Großbuchstabe sein kann, verwenden Sie `/[A-Z]:\\/` – der erste Backslash escapt den darauf folgenden, sodass der Ausdruck nach einem einzelnen wörtlichen Backslash sucht.

Wenn Sie den `RegExp`-Konstruktor mit einem String-Literal verwenden, beachten Sie, dass der Backslash in String-Literalen ein Escape-Zeichen ist. Damit er im regulären Ausdruck verwendet werden kann, müssen Sie ihn daher auf der Ebene des String-Literals escapen.
`/a\*b/` und `new RegExp("a\\*b")` erzeugen denselben Ausdruck, der nach "a", gefolgt von einem wörtlichen "\*" und danach "b", sucht.

Die Funktion {{jsxref("RegExp.escape()")}} gibt eine neue Zeichenfolge zurück, in der alle speziellen Zeichen der Regex-Syntax escaped sind. So können Sie mit `new RegExp(RegExp.escape("a*b"))` einen regulären Ausdruck erstellen, der die wörtliche Teilzeichenfolge `"a*b"` findet.

## Reguläre Ausdrücke in JavaScript verwenden

Reguläre Ausdrücke werden mit den {{jsxref("RegExp")}}-Methoden {{jsxref("RegExp/test", "test()")}} und {{jsxref("RegExp/exec", "exec()")}} sowie mit den {{jsxref("String")}}-Methoden {{jsxref("String/match", "match()")}}, {{jsxref("String/matchAll", "matchAll()")}}, {{jsxref("String/replace", "replace()")}}, {{jsxref("String/replaceAll", "replaceAll()")}}, {{jsxref("String/search", "search()")}} und {{jsxref("String/split", "split()")}} verwendet.

| Methode                                         | Beschreibung                                                                                                                    |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| {{jsxref("RegExp/exec", "exec()")}}             | Sucht in einer Zeichenfolge nach einer Übereinstimmung. Gibt bei Erfolg ein Array mit Informationen zurück, andernfalls `null`. |
| {{jsxref("RegExp/test", "test()")}}             | Prüft, ob eine Übereinstimmung in einer Zeichenfolge vorliegt. Gibt `true` oder `false` zurück.                                 |
| {{jsxref("String/match", "match()")}}           | Gibt ein Array mit allen Übereinstimmungen einschließlich der Capturing Groups zurück oder `null`, wenn keine gefunden wird.    |
| {{jsxref("String/matchAll", "matchAll()")}}     | Gibt einen Iterator mit allen Übereinstimmungen einschließlich der Capturing Groups zurück.                                     |
| {{jsxref("String/search", "search()")}}         | Prüft, ob eine Übereinstimmung in einer Zeichenfolge vorliegt. Gibt deren Index zurück oder `-1`, wenn die Suche fehlschlägt.   |
| {{jsxref("String/replace", "replace()")}}       | Sucht in einer Zeichenfolge nach einer Übereinstimmung und ersetzt die gefundene Teilzeichenfolge durch eine andere.            |
| {{jsxref("String/replaceAll", "replaceAll()")}} | Sucht in einer Zeichenfolge nach allen Übereinstimmungen und ersetzt die gefundenen Teilzeichenfolgen durch eine andere.        |
| {{jsxref("String/split", "split()")}}           | Zerlegt eine Zeichenfolge mithilfe eines regulären Ausdrucks oder einer festen Zeichenfolge in ein Array von Teilzeichenfolgen. |

Wenn Sie wissen möchten, ob ein Muster in einer Zeichenfolge vorkommt, verwenden Sie `test()`. Um seine Position zu finden, verwenden Sie `search()`. Um den übereinstimmenden Text zu erhalten, verwenden Sie `exec()` oder `match()`.
Bei einer erfolgreichen Suche geben `exec()` und `match()` ein Array zurück und können die [veralteten statischen Eigenschaften von `RegExp`](/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp#static_properties) aktualisieren.
Wenn keine Übereinstimmung gefunden wird, gibt die Methode `exec()` `null` zurück (was zu `false` konvertiert wird).

Im folgenden Beispiel verwendet das Skript die Methode `exec()`, um eine Übereinstimmung in einer Zeichenfolge zu finden.

```js
const myRe = /d(b+)d/g;
const myArray = myRe.exec("cdbbdbsbz");
```

Wenn Sie nicht auf die Eigenschaften des regulären Ausdrucks zugreifen müssen, können Sie `myArray` alternativ mit diesem Skript erstellen:

```js
const myArray = /d(b+)d/g.exec("cdbbdbsbz");
// similar to 'cdbbdbsbz'.match(/d(b+)d/g); however,
// 'cdbbdbsbz'.match(/d(b+)d/g) outputs [ "dbbd" ]
// while /d(b+)d/g.exec('cdbbdbsbz') outputs [ 'dbbd', 'bb', index: 1, input: 'cdbbdbsbz' ]
```

(Weitere Informationen zu den unterschiedlichen Verhaltensweisen finden Sie unter [Das globale Such-Flag mit `exec()` verwenden](#using_the_global_search_flag_with_exec).)

Wenn Sie den regulären Ausdruck aus einer Zeichenfolge erstellen möchten, ist dieses Skript eine weitere Alternative:

```js
const myRe = new RegExp("d(b+)d", "g");
const myArray = myRe.exec("cdbbdbsbz");
```

Bei diesen Skripten ist die Suche erfolgreich: Sie geben das Array zurück und aktualisieren die in der folgenden Tabelle aufgeführten Eigenschaften.

<table class="standard-table">
  <caption>
    Ergebnisse der Ausführung eines regulären Ausdrucks.
  </caption>
  <thead>
    <tr>
      <th scope="col">Objekt</th>
      <th scope="col">Eigenschaft oder Index</th>
      <th scope="col">Beschreibung</th>
      <th scope="col">In diesem Beispiel</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4"><code>myArray</code></td>
      <td></td>
      <td>Die gefundene Zeichenfolge und alle erfassten Teilzeichenfolgen.</td>
      <td><code>['dbbd', 'bb', index: 1, input: 'cdbbdbsbz']</code></td>
    </tr>
    <tr>
      <td><code>index</code></td>
      <td>Der nullbasierte Index der Übereinstimmung in der Eingabezeichenfolge.</td>
      <td><code>1</code></td>
    </tr>
    <tr>
      <td><code>input</code></td>
      <td>Die ursprüngliche Zeichenfolge.</td>
      <td><code>'cdbbdbsbz'</code></td>
    </tr>
    <tr>
      <td><code>[0]</code></td>
      <td>Die zuletzt gefundenen Zeichen.</td>
      <td><code>'dbbd'</code></td>
    </tr>
    <tr>
      <td rowspan="2"><code>myRe</code></td>
      <td><code>lastIndex</code></td>
      <td>Der Index, ab dem die nächste Suche beginnt. Die Methode <code>exec()</code> aktualisiert diese Eigenschaft nur, wenn der reguläre Ausdruck das Flag <code>g</code> oder <code>y</code> verwendet, wie unter <a href="#advanced_searching_with_flags">Erweiterte Suche mit Flags</a> beschrieben.
      </td>
      <td><code>5</code></td>
    </tr>
    <tr>
      <td><code>source</code></td>
      <td>
        Der Text des Musters. Er wird beim Erstellen des regulären Ausdrucks festgelegt, nicht bei dessen Ausführung.
      </td>
      <td><code>'d(b+)d'</code></td>
    </tr>
  </tbody>
</table>

Wie die zweite Variante dieses Beispiels zeigt, können Sie ein Literal für reguläre Ausdrücke verwenden, ohne es einer Variablen zuzuweisen.
Dabei ist jedoch jedes Vorkommen ein neuer regulärer Ausdruck.
Wenn Sie diese Form ohne Zuweisung zu einer Variablen verwenden, können Sie daher später nicht auf die Eigenschaften dieses regulären Ausdrucks zugreifen.
Angenommen, Sie haben dieses Skript:

```js
const myRe = /d(b+)d/g;
const myArray = myRe.exec("cdbbdbsbz");
console.log(`The value of lastIndex is ${myRe.lastIndex}`);

// "The value of lastIndex is 5"
```

Wenn Sie hingegen dieses Skript haben:

```js
const myArray = /d(b+)d/g.exec("cdbbdbsbz");
console.log(`The value of lastIndex is ${/d(b+)d/g.lastIndex}`);

// "The value of lastIndex is 0"
```

Die Vorkommen von `/d(b+)d/g` in den beiden Anweisungen sind unterschiedliche Objekte für reguläre Ausdrücke und haben daher unterschiedliche Werte für ihre Eigenschaft `lastIndex`.
Wenn Sie später auf die Eigenschaften desselben regulären Ausdrucks zugreifen müssen, sollten Sie ihn zuerst einer Variablen zuweisen.

### Erweiterte Suche mit Flags

Reguläre Ausdrücke verfügen über optionale Flags, die Funktionen wie die globale Suche und die Suche ohne Berücksichtigung der Groß- und Kleinschreibung ermöglichen.
Jedes Flag kann einmal und in beliebiger Reihenfolge vorkommen. Die Flags `u` und `v` schließen sich gegenseitig aus.

| Flag | Beschreibung                                                                                          | Zugehörige Eigenschaft                          |
| ---- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| `d`  | Erzeugt Indizes für Übereinstimmungen von Teilzeichenfolgen.                                          | {{jsxref("RegExp/hasIndices", "hasIndices")}}   |
| `g`  | Globale Suche.                                                                                        | {{jsxref("RegExp/global", "global")}}           |
| `i`  | Suche ohne Berücksichtigung der Groß- und Kleinschreibung.                                            | {{jsxref("RegExp/ignoreCase", "ignoreCase")}}   |
| `m`  | Bewirkt, dass `^` und `$` den Anfang und das Ende jeder Zeile statt der gesamten Zeichenfolge finden. | {{jsxref("RegExp/multiline", "multiline")}}     |
| `s`  | Ermöglicht, dass `.` auch Zeilenumbruchzeichen findet.                                                | {{jsxref("RegExp/dotAll", "dotAll")}}           |
| `u`  | „Unicode“; behandelt ein Muster als Folge von Unicode-Codepunkten.                                    | {{jsxref("RegExp/unicode", "unicode")}}         |
| `v`  | Eine Erweiterung des `u`-Modus mit zusätzlichen Unicode-Funktionen.                                   | {{jsxref("RegExp/unicodeSets", "unicodeSets")}} |
| `y`  | Führt eine „sticky“-Suche durch, die an der aktuellen Position in der Zielzeichenfolge beginnt.       | {{jsxref("RegExp/sticky", "sticky")}}           |

Um einem regulären Ausdruck ein Flag hinzuzufügen, verwenden Sie folgende Syntax:

```js
const re = /pattern/flags;
```

oder

```js
const re = new RegExp("pattern", "flags");
```

Beachten Sie, dass Flags ein fester Bestandteil eines regulären Ausdrucks sind. Sie können später weder hinzugefügt noch entfernt werden.

Beispielsweise erstellt `re = /\w+\s/g` einen regulären Ausdruck, der nach einem oder mehreren Wortzeichen gefolgt von einem Leerraumzeichen sucht – und zwar in der gesamten Zeichenfolge.

```js
const re = /\w+\s/g;
const str = "fee fi fo fum";
const myArray = str.match(re);
console.log(myArray);

// ["fee ", "fi ", "fo "]
```

Sie könnten die folgende Zeile:

```js
const re = /\w+\s/g;
```

durch diese ersetzen:

```js
const re = new RegExp("\\w+\\s", "g");
```

und dasselbe Ergebnis erhalten.

Mit dem Flag `m` legen Sie fest, dass eine mehrzeilige Eingabezeichenfolge als mehrere Zeilen behandelt wird.
Wenn das Flag `m` verwendet wird, finden `^` und `$` den Anfang beziehungsweise das Ende einer beliebigen Zeile innerhalb der Eingabezeichenfolge statt des Anfangs beziehungsweise Endes der gesamten Zeichenfolge.

Die Flags `i`, `m` und `s` können mithilfe der [Modifier-Syntax](/de/docs/Web/JavaScript/Reference/Regular_expressions/Modifier) für bestimmte Teile eines regulären Ausdrucks aktiviert oder deaktiviert werden.

#### Das globale Such-Flag mit exec() verwenden

Die Methode {{jsxref("RegExp.prototype.exec()")}} gibt mit dem Flag `g` nacheinander jede Übereinstimmung und ihre Position zurück.

```js
const str = "fee fi fo fum";
const re = /\w+\s/g;

console.log(re.exec(str)); // ["fee ", index: 0, input: "fee fi fo fum"]
console.log(re.exec(str)); // ["fi ", index: 4, input: "fee fi fo fum"]
console.log(re.exec(str)); // ["fo ", index: 7, input: "fee fi fo fum"]
console.log(re.exec(str)); // null
```

Im Gegensatz dazu gibt die Methode {{jsxref("String.prototype.match()")}} alle Übereinstimmungen auf einmal zurück, jedoch ohne ihre Positionen.

```js
console.log(str.match(re)); // ["fee ", "fi ", "fo "]
```

#### Reguläre Unicode-Ausdrücke verwenden

Die Flags `u` und `v` aktivieren den Unicode-bewussten Modus, der die Eingabe als Folge von Unicode-Codepunkten behandelt. In diesem Modus können Sie [Unicode-Property-Escapes](/de/docs/Web/JavaScript/Reference/Regular_expressions/Unicode_character_class_escape) verwenden. Der folgende reguläre Ausdruck könnte beispielsweise verwendet werden, um ein beliebiges Unicode-„Wort“ zu finden:

```js
/\p{L}+/u;
```

Reguläre Unicode-Ausdrücke unterscheiden sich auch in ihrem Verhalten bei der Ausführung. [`RegExp.prototype.unicode`](/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode) enthält weitere Erläuterungen dazu.

## Beispiele

> [!NOTE]
> Weitere Beispiele finden Sie auch:
>
> - auf den Referenzseiten zu {{jsxref("RegExp/exec", "exec()")}}, {{jsxref("RegExp/test", "test()")}}, {{jsxref("String/match", "match()")}}, {{jsxref("String/matchAll", "matchAll()")}}, {{jsxref("String/search", "search()")}}, {{jsxref("String/replace", "replace()")}}, {{jsxref("String/split", "split()")}}
> - in den Leitfäden zu [Zeichenklassen](/de/docs/Web/JavaScript/Guide/Regular_expressions/Character_classes), [Assertions](/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions), [Gruppen und Rückverweisen](/de/docs/Web/JavaScript/Guide/Regular_expressions/Groups_and_backreferences) sowie [Quantifizierern](/de/docs/Web/JavaScript/Guide/Regular_expressions/Quantifiers)

### Eingaben mithilfe spezieller Zeichen überprüfen

Im folgenden Beispiel wird erwartet, dass der Benutzer eine Telefonnummer eingibt.
Wenn der Benutzer auf die Schaltfläche „Check“ klickt, prüft das Skript, ob die Nummer gültig ist.
Wenn die Nummer gültig ist (also mit der durch den regulären Ausdruck festgelegten Zeichenfolge übereinstimmt), zeigt das Skript eine Nachricht an, die dem Benutzer dankt und die Nummer bestätigt.
Wenn die Nummer ungültig ist, teilt das Skript dem Benutzer mit, dass die Telefonnummer nicht gültig ist.

Der reguläre Ausdruck sucht nach:

1. dem Anfang der Datenzeile: `^`
2. gefolgt von drei Ziffern `\d{3}` ODER `|` einer öffnenden Klammer `\(`, gefolgt von drei Ziffern `\d{3}` und einer schließenden Klammer `\)`; dies steht in einer nicht erfassenden Gruppe `(?:)`
3. gefolgt von einem Bindestrich, Schrägstrich oder Punkt in einer Capturing Group `()`
4. gefolgt von drei Ziffern `\d{3}`
5. gefolgt von der in der (ersten) Capturing Group erfassten Übereinstimmung `\1`
6. gefolgt von vier Ziffern `\d{4}`
7. gefolgt vom Ende der Datenzeile: `$`

#### HTML

```html
<p>
  Enter your phone number (with area code) and then click "Check".
  <br />
  The expected format is like ###-###-####.
</p>
<form id="form">
  <input id="phone" />
  <button type="submit">Check</button>
</form>
<p id="output"></p>
```

#### JavaScript

```js
const form = document.querySelector("#form");
const input = document.querySelector("#phone");
const output = document.querySelector("#output");

const re = /^(?:\d{3}|\(\d{3}\))([-/.])\d{3}\1\d{4}$/;

function testInfo(phoneInput) {
  const ok = re.exec(phoneInput.value);

  output.textContent = ok
    ? `Thanks, your phone number is ${ok[0]}`
    : `${phoneInput.value} isn't a phone number with area code!`;
}

form.addEventListener("submit", (event) => {
  event.preventDefault();
  testInfo(input);
});
```

#### Ergebnis

{{EmbedLiveSample("Using_special_characters_to_verify_input")}}

## Werkzeuge

- [RegExr](https://regexr.com/)
  - : Ein Online-Werkzeug zum Erlernen, Erstellen und Testen regulärer Ausdrücke.
- [Regex tester](https://regex101.com/)
  - : Ein Online-Werkzeug zum Erstellen und Debuggen regulärer Ausdrücke.
- [Regex interactive tutorial](https://regexlearn.com/)
  - : Interaktive Online-Tutorials, eine Kurzübersicht und eine Testumgebung.
- [Regex visualizer](https://extendsclass.com/regex-tester.html)
  - : Ein visuelles Online-Werkzeug zum Testen regulärer Ausdrücke.

{{PreviousNext("Web/JavaScript/Guide/Representing_dates_times", "Web/JavaScript/Guide/Indexed_collections")}}
