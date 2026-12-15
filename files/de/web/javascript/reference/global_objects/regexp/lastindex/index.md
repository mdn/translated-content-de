---
title: "RegExp: lastIndex"
short-title: lastIndex
slug: Web/JavaScript/Reference/Global_Objects/RegExp/lastIndex
l10n:
  sourceCommit: e410d71bf40d25c290f03434cc9eb656a3451348
---

Die Dateneigenschaft **`lastIndex`** einer {{jsxref("RegExp")}}-Instanz gibt den Index an, an dem die Suche nach der nächsten Übereinstimmung beginnt.

{{InteractiveExample("JavaScript Demo: RegExp: lastIndex")}}

```js interactive-example
const regex = /foo/g;
const str = "table football, foosball";

regex.test(str);

console.log(regex.lastIndex);
// Expected output: 9

regex.test(str);

console.log(regex.lastIndex);
// Expected output: 19
```

## Wert

Eine nicht negative Ganzzahl.

{{js_property_attributes(1, 0, 0)}}

## Beschreibung

Diese Eigenschaft wird nur gesetzt, wenn die Instanz des regulären Ausdrucks das `g`-Flag für eine globale Suche oder das `y`-Flag für eine Sticky-Suche verwendet. Wenn {{jsxref("RegExp/exec", "exec()")}} für eine bestimmte Eingabe aufgerufen wird, gelten die folgenden Regeln:

- Wenn `lastIndex` größer als die Länge der Eingabe ist, findet `exec()` keine Übereinstimmung und `lastIndex` wird auf 0 gesetzt.
- Wenn `lastIndex` kleiner oder gleich der Länge der Eingabe ist, versucht `exec()`, ab `lastIndex` eine Übereinstimmung in der Eingabe zu finden.
  - Wenn `exec()` eine Übereinstimmung findet, wird `lastIndex` auf die Position nach dem Ende der übereinstimmenden Zeichenfolge in der Eingabe gesetzt.
  - Wenn `exec()` keine Übereinstimmung findet, wird `lastIndex` auf 0 gesetzt.

Andere Methoden für reguläre Ausdrücke, etwa {{jsxref("RegExp.prototype.test()")}}, {{jsxref("String.prototype.match()")}} und {{jsxref("String.prototype.replace()")}}, rufen intern `exec()` auf und haben daher unterschiedliche Auswirkungen auf `lastIndex`. Einzelheiten finden Sie auf den jeweiligen Seiten.

## Beispiele

### lastIndex verwenden

Betrachten Sie die folgende Abfolge von Anweisungen:

```js
const re = /(hi)?/g;
```

Findet eine Übereinstimmung mit der leeren Zeichenfolge.

```js
console.log(re.exec("hi"));
console.log(re.lastIndex);
```

Gibt `["hi", "hi"]` zurück, wobei `lastIndex` gleich 2 ist.

```js
console.log(re.exec("hi"));
console.log(re.lastIndex);
```

Gibt `["", undefined]` zurück, wobei die Übereinstimmung an Index 0 die leere Zeichenfolge ist. Das liegt daran, dass `lastIndex` gleich 2 war (und weiterhin 2 ist) und `hi` die Länge 2 hat.

### lastIndex mit Sticky-RegExps verwenden

Die Eigenschaft `lastIndex` ist schreibbar. Sie können sie setzen, damit der reguläre Ausdruck seine nächste Suche an einem bestimmten Index beginnt.

Beim `y`-Flag muss `lastIndex` fast immer gesetzt werden. Eine Übereinstimmung wird ausschließlich an `lastIndex` gesucht, nicht an späteren Positionen. Dies ist in der Regel beim Schreiben von Parsern nützlich, wenn Tokens nur an der aktuellen Position erkannt werden sollen.

```js
const stringPattern = /"[^"]*"/y;
const input = `const message = "Hello world";`;

stringPattern.lastIndex = 6;
console.log(stringPattern.exec(input)); // null

stringPattern.lastIndex = 16;
console.log(stringPattern.exec(input)); // ['"Hello world"']
```

### lastIndex zurücksetzen

Auch beim `g`-Flag ist es nützlich, `lastIndex` zu setzen. Ein häufiger Anwendungsfall ist die Änderung der Zeichenfolge während einer globalen Suche. Wird die Zeichenfolge dabei verkürzt, kann eine bestimmte Übereinstimmung übersehen werden. Das lässt sich vermeiden, indem `lastIndex` zurückgesetzt wird.

```js
const mdLinkPattern = /\[[^[\]]+\]\((?<link>[^()\s]+)\)/dg;

function resolveMDLink(line) {
  let match;
  let modifiedLine = line;
  while ((match = mdLinkPattern.exec(modifiedLine))) {
    const originalLink = match.groups.link;
    const resolvedLink = originalLink.replaceAll(/^files|\/index\.md$/g, "");
    modifiedLine =
      modifiedLine.slice(0, match.indices.groups.link[0]) +
      resolvedLink +
      modifiedLine.slice(match.indices.groups.link[1]);
    // Rewind the pattern to the end of the resolved link
    mdLinkPattern.lastIndex += resolvedLink.length - originalLink.length;
  }
  return modifiedLine;
}

console.log(
  resolveMDLink(
    "[`lastIndex`](files/en-us/web/javascript/reference/global_objects/regexp/lastindex/index.md)",
  ),
); // [`lastIndex`](/en-us/web/javascript/reference/global_objects/regexp/lastindex)
console.log(
  resolveMDLink(
    "[`ServiceWorker`](files/en-us/web/api/serviceworker/index.md) and [`SharedWorker`](files/en-us/web/api/sharedworker/index.md)",
  ),
); // [`ServiceWorker`](/en-us/web/api/serviceworker) and [`SharedWorker`](/en-us/web/api/sharedworker)
```

Versuchen Sie, die Zeile `mdLinkPattern.lastIndex += resolvedLink.length - originalLink.length` zu löschen und das zweite Beispiel auszuführen. Sie werden feststellen, dass der zweite Link nicht korrekt ersetzt wird: Nach dem Kürzen der Zeichenfolge liegt `lastIndex` bereits hinter dem Index des Links.

> [!WARNING]
> Dieses Beispiel dient nur zur Veranschaulichung. Um Markdown zu verarbeiten, sollten Sie statt eines regulären Ausdrucks nach Möglichkeit eine Parsing-Bibliothek verwenden.

### Die Suche optimieren

Sie können die Suche optimieren, indem Sie `lastIndex` auf eine Position setzen, vor der mögliche Übereinstimmungen ignoriert werden können. Statt beispielsweise Folgendes zu verwenden:

```js
const stringPattern = /"[^"]*"/g;
const input = `const message = "Hello " + "world";`;

// Pretend we've already dealt with the previous parts of the string
let offset = 26;
const remainingInput = input.slice(offset);
const nextString = stringPattern.exec(remainingInput);
console.log(nextString[0]); // '"world"'
offset += nextString.index + nextString[0].length;
```

können Sie Folgendes verwenden:

```js
stringPattern.lastIndex = offset;
const nextString = stringPattern.exec(input);
console.log(nextString[0]); // '"world"'
offset = stringPattern.lastIndex;
```

Dies ist potenziell performanter, da kein Teilstück der Zeichenfolge erstellt werden muss.

### Seiteneffekte vermeiden

Die von `exec()` verursachten Seiteneffekte können verwirrend sein, insbesondere wenn bei jedem Aufruf von `exec()` eine andere Eingabe verwendet wird.

```js
const re = /foo/g;
console.log(re.test("foo bar")); // true
console.log(re.test("foo baz")); // false, because lastIndex is non-zero
```

Noch verwirrender wird es, wenn Sie `lastIndex` manuell ändern. Um die Seiteneffekte zu begrenzen, sollten Sie `lastIndex` zurücksetzen, nachdem eine Eingabe vollständig verarbeitet wurde.

```js
const re = /foo/g;
console.log(re.test("foo bar")); // true
re.lastIndex = 0;
console.log(re.test("foo baz")); // true
```

Mit einer geeigneten Abstraktion können Sie sicherstellen, dass `lastIndex` vor jedem Aufruf von `exec()` auf einen bestimmten Wert gesetzt wird.

```js
function createMatcher(pattern) {
  // Create a copy, so that the original regex is never updated
  const regex = new RegExp(pattern, "g");
  return (input, offset) => {
    regex.lastIndex = offset;
    return regex.exec(input);
  };
}

const matchFoo = createMatcher(/foo/);
console.log(matchFoo("foo bar", 0)[0]); // "foo"
console.log(matchFoo("foo baz", 0)[0]); // "foo"
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("RegExp.prototype.dotAll")}}
- {{jsxref("RegExp.prototype.global")}}
- {{jsxref("RegExp.prototype.hasIndices")}}
- {{jsxref("RegExp.prototype.ignoreCase")}}
- {{jsxref("RegExp.prototype.multiline")}}
- {{jsxref("RegExp.prototype.source")}}
- {{jsxref("RegExp.prototype.sticky")}}
- {{jsxref("RegExp.prototype.unicode")}}
