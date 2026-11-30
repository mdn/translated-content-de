---
title: Gruppen und Rückverweise
slug: Web/JavaScript/Guide/Regular_expressions/Groups_and_backreferences
l10n:
  sourceCommit: d6269fe413cf1c8c16db981afb9ad2d97f64f226
---

Gruppen fassen mehrere Muster zu einer Einheit zusammen. Erfassende Gruppen liefern zusätzliche Informationen über Teilübereinstimmungen, wenn ein regulärer Ausdruck mit einer Zeichenfolge abgeglichen wird. Rückverweise beziehen sich auf eine zuvor erfasste Gruppe innerhalb desselben regulären Ausdrucks.

{{InteractiveExample("JavaScript Demo: RegExp Groups and backreferences")}}

```js interactive-example
// Groups
const imageDescription = "This image has a resolution of 1440×900 pixels.";
const regexpSize = /(\d+)×(\d+)/;
const match = imageDescription.match(regexpSize);
console.log(`Width: ${match[1]} / Height: ${match[2]}.`);
// Expected output: "Width: 1440 / Height: 900."

// Backreferences
const findDuplicates = "foo foo bar";
const regex = /\b(\w+)\s+\1\b/g;
console.log(findDuplicates.match(regex));
// Expected output: Array ["foo foo"]
```

## Typen

<table class="standard-table">
  <thead>
    <tr>
      <th scope="col">Zeichen</th>
      <th scope="col">Bedeutung</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>(<em>x</em>)</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Capturing_group"><strong>Erfassende Gruppe:</strong></a>
          Stimmt mit <code><em>x</em></code> überein und
          speichert die Übereinstimmung. Beispielsweise stimmt <code>/(foo)/</code> mit
          „foo“ in „foo bar“ überein und speichert diese Übereinstimmung.
        </p>
        <p>
          Ein regulärer Ausdruck kann mehrere erfassende Gruppen enthalten. In den Ergebnissen
          werden Übereinstimmungen mit erfassenden Gruppen normalerweise in einem Array zurückgegeben,
          dessen Elemente in derselben Reihenfolge stehen wie die öffnenden Klammern
          der erfassenden Gruppen. Dies ist wichtig, wenn erfassende Gruppen verschachtelt sind.
          Auf die Übereinstimmungen wird über die Indizes der Ergebniselemente (<code
            >[1], …, [n]</code
          >) oder über die Eigenschaften des vordefinierten <code>RegExp</code>-Objekts
          (<code>$1, …, $9</code>) zugegriffen.
        </p>
        <p>
          Erfassende Gruppen verursachen einen Leistungsaufwand. Wenn Sie die
          übereinstimmende Teilzeichenfolge nicht später abrufen müssen, verwenden Sie
          vorzugsweise nicht erfassende Klammern (siehe unten).
        </p>
        <p>
          <code
            ><a
              href="/de/docs/Web/JavaScript/Reference/Global_Objects/String/match"
              >String.prototype.match()</a
            ></code
          >
          gibt keine Gruppen zurück, wenn das Flag <code>/.../g</code> gesetzt ist.
          Sie können jedoch
          <code
            ><a
              href="/de/docs/Web/JavaScript/Reference/Global_Objects/String/matchAll"
              >String.prototype.matchAll()</a
            ></code
          >
          verwenden, um alle Übereinstimmungen zu erhalten.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>(?&#x3C;Name>x)</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group"><strong>Benannte erfassende Gruppe:</strong></a>
          Stimmt mit „x“ überein und speichert die Übereinstimmung unter dem durch
          <code>&#x3C;Name></code> angegebenen Namen in der Eigenschaft
          <code>groups</code> der zurückgegebenen Übereinstimmungen. Die spitzen Klammern
          (<code>&#x3C;</code> und <code>></code>) sind für den Gruppennamen erforderlich.
        </p>
        <p>
          Um beispielsweise die Vorwahl aus einer US-amerikanischen Telefonnummer zu
          extrahieren, können wir <code>/\((?&#x3C;area>\d\d\d)\)/</code> verwenden.
          Die erfasste Nummer ist dann unter <code>matches.groups.area</code> verfügbar.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>(?:<em>x</em>)</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Non-capturing_group"><strong>Nicht erfassende Gruppe:</strong></a>
          Stimmt mit „x“ überein, speichert die Übereinstimmung aber nicht.
          Die übereinstimmende Teilzeichenfolge kann weder über die Elemente des
          Ergebnis-Arrays (<code>[1], …, [n]</code>) noch über die Eigenschaften
          des vordefinierten <code>RegExp</code>-Objekts (<code>$1, …, $9</code>)
          abgerufen werden.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>(?<em>flags</em>:<em>x</em>)</code>, <code>(?<em>flags</em>-<em>flags</em>:<em>x</em>)</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Modifier"><strong>Modifikator:</strong></a>
          Aktiviert oder deaktiviert die angegebenen Flags nur für das eingeschlossene Muster.
          In einem Modifikator können nur die Flags <code>i</code>, <code>m</code> und <code>s</code> verwendet werden.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code>\<em>n</em></code>
      </td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Backreference"><strong>Rückverweis:</strong></a>
          Dabei ist „n“ eine positive ganze Zahl. Stimmt mit derselben Teilzeichenfolge
          überein wie die n-te erfassende Gruppe im regulären Ausdruck
          (gezählt anhand der öffnenden Klammern). Beispielsweise stimmt
          <code>/apple(,)\sorange\1/</code> mit „apple, orange,“ in „apple,
          orange, cherry, peach“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\k&#x3C;Name></code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Named_backreference"><strong>Benannter Rückverweis:</strong></a>
          Ein Rückverweis auf die letzte Teilzeichenfolge, die mit der durch
          <code>&#x3C;Name></code> angegebenen <strong>benannten erfassenden Gruppe</strong>
          übereinstimmt.
        </p>
        <p>
          Beispielsweise stimmt
          <code>/(?&#x3C;title>\w+), yes \k&#x3C;title>/</code> mit „Sir,
          yes Sir“ in „Do you copy? Sir, yes Sir!“ überein.
        </p>
        <div class="notecard note">
          <p>
            <strong>Hinweis:</strong> <code>\k</code> wird hier wörtlich verwendet,
            um den Beginn eines Rückverweises auf eine benannte erfassende Gruppe anzugeben.
          </p>
        </div>
      </td>
    </tr>
  </tbody>
</table>

## Beispiele

### Gruppen verwenden

In diesem Beispiel gleichen wir zwei Wörter in einem strukturierten Format ab und speichern sie mithilfe erfassender Gruppen. `\w+` stimmt mit einem oder mehreren Wortzeichen überein, und die Klammern `()` bilden eine erfassende Gruppe. Das Flag `g` wird verwendet, um alle Vorkommen abzugleichen.

```js
const personList = `First_Name: John, Last_Name: Doe
First_Name: Jane, Last_Name: Smith`;

const regexpNames = /First_Name: (\w+), Last_Name: (\w+)/g;
for (const match of personList.matchAll(regexpNames)) {
  console.log(`Hello ${match[1]} ${match[2]}`);
}
```

Weitere Beispiele finden Sie in der Referenz zu [erfassenden Gruppen](/de/docs/Web/JavaScript/Reference/Regular_expressions/Capturing_group).

### Benannte Gruppen verwenden

Dieses Beispiel entspricht dem vorherigen, verwendet aber benannte erfassende Gruppen, um die übereinstimmenden Wörter zu speichern. So können wir anhand ihrer Bedeutung auf die Wörter zugreifen.

```js
const personList = `First_Name: John, Last_Name: Doe
First_Name: Jane, Last_Name: Smith`;

const regexpNames =
  /First_Name: (?<firstName>\w+), Last_Name: (?<lastName>\w+)/g;
for (const match of personList.matchAll(regexpNames)) {
  console.log(`Hello ${match.groups.firstName} ${match.groups.lastName}`);
}
```

Weitere Beispiele finden Sie in der Referenz zu [benannten erfassenden Gruppen](/de/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group).

### Gruppen und Rückverweise verwenden

In diesem Beispiel gleichen wir zunächst mit `['"]` ein einfaches oder doppeltes Anführungszeichen ab und speichern es. Anschließend gleichen wir mit `.*?` eine beliebige Anzahl von Zeichen ab (`*?` ist ein [nicht gieriger Quantifizierer](/de/docs/Web/JavaScript/Guide/Regular_expressions/Quantifiers)), bis wir mit `\1` erneut auf das gespeicherte Anführungszeichen treffen. `\1` ist ein Rückverweis auf die erste erfassende Gruppe und stimmt daher mit derselben Art von Anführungszeichen überein. Das Ergebnis sind somit zwei Zeichenfolgen: `"'"` und `'"'`.

```js
const quote = `Single quote "'" and double quote '"'`;
const regexpQuotes = /(['"]).*?\1/g;
for (const match of quote.matchAll(regexpQuotes)) {
  console.log(match[0]);
}
```

Weitere Beispiele finden Sie in der Referenz zu [Rückverweisen](/de/docs/Web/JavaScript/Reference/Regular_expressions/Backreference).

### Gruppen und Übereinstimmungsindizes verwenden

Mit dem Flag `d` enthält das Ergebnis die Indizes jeder erfassenden Gruppe. Das ist besonders nützlich, wenn Sie jede übereinstimmende Gruppe dem Originaltext zuordnen möchten – beispielsweise für Diagnosemeldungen eines Compilers.

```js
const code = `function add(x, y) {
  return x + y;
}`;
const functionRegexp =
  /(function\s+)(?<name>[$_\p{ID_Start}][$\p{ID_Continue}]*)/du;
const match = functionRegexp.exec(code);
const lines = code.split("\n");
lines.splice(
  1,
  0,
  " ".repeat(match.indices[1][1] - match.indices[1][0]) +
    "^".repeat(match.indices.groups.name[1] - match.indices.groups.name[0]),
);
console.log(lines.join("\n"));
// function add(x, y) {
//          ^^^
//   return x + y;
// }
```

## Siehe auch

- Leitfaden zu [regulären Ausdrücken](/de/docs/Web/JavaScript/Guide/Regular_expressions)
- Leitfaden zu [Zeichenklassen](/de/docs/Web/JavaScript/Guide/Regular_expressions/Character_classes)
- Leitfaden zu [Zusicherungen](/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions)
- Leitfaden zu [Quantifizierern](/de/docs/Web/JavaScript/Guide/Regular_expressions/Quantifiers)
- [`RegExp`](/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp)
- Referenz zu [regulären Ausdrücken](/de/docs/Web/JavaScript/Reference/Regular_expressions)
- [Rückverweis: `\1`, `\2`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Backreference)
- [Erfassende Gruppe: `(...)`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Capturing_group)
- [Benannter Rückverweis: `\k<name>`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Named_backreference)
- [Benannte erfassende Gruppe: `(?<name>...)`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group)
- [Nicht erfassende Gruppe: `(?:...)`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Non-capturing_group)
