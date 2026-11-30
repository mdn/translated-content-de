---
title: Quantifizierer
slug: Web/JavaScript/Guide/Regular_expressions/Quantifiers
l10n:
  sourceCommit: d6269fe413cf1c8c16db981afb9ad2d97f64f226
---

Quantifizierer geben an, wie oft Zeichen oder Ausdrücke übereinstimmen müssen.

{{InteractiveExample("JavaScript Demo: RegExp quantifiers", "taller")}}

```js interactive-example
const ghostSpeak = "booh boooooooh";
const regexpSpooky = /bo{3,}h/;
console.log(ghostSpeak.match(regexpSpooky));
// Expected output: Array ["boooooooh"]

const modifiedQuote = "[He] ha[s] to go read this novel [Alice in Wonderland].";
const regexpModifications = /\[.*?\]/g;
console.log(modifiedQuote.match(regexpModifications));
// Expected output: Array ["[He]", "[s]", "[Alice in Wonderland]"]

const regexpTooGreedy = /\[.*\]/g;
console.log(modifiedQuote.match(regexpTooGreedy));
// Expected output: Array ["[He] ha[s] to go read this novel [Alice in Wonderland]"]
```

## Typen

> [!NOTE]
> Im Folgenden bezeichnet _Element_ nicht nur einzelne Zeichen, sondern umfasst auch [Zeichenklassen](/de/docs/Web/JavaScript/Guide/Regular_expressions/Character_classes) sowie [Gruppen und Rückverweise](/de/docs/Web/JavaScript/Guide/Regular_expressions/Groups_and_backreferences).

<table class="standard-table">
  <thead>
    <tr>
      <th scope="col">Zeichen</th>
      <th scope="col">Bedeutung</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <code><em>x</em>*</code>
      </td>
      <td>
        <p>
          Stimmt mit dem vorangehenden Element „x“ 0-mal oder öfter überein. Beispielsweise
          findet <code>/bo*/</code> „boooo“ in „A ghost booooed“ und „b“ in „A
          bird warbled“, aber keine Übereinstimmung in „A goat grunted“.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code><em>x</em>+</code>
      </td>
      <td>
        <p>
          Stimmt mit dem vorangehenden Element „x“ 1-mal oder öfter überein. Entspricht
          <code>{1,}</code>. Beispielsweise findet <code>/a+/</code> das „a“ in
          „candy“ und alle „a“ in „caaaaaaandy“.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code><em>x</em>?</code>
      </td>
      <td>
        <p>
          Stimmt mit dem vorangehenden Element „x“ 0- oder 1-mal überein. Beispielsweise
          findet <code>/e?le?/</code> „el“ in „angel“ und „le“ in
          „angle“.
        </p>
        <p>
          Wird es unmittelbar nach einem der Quantifizierer <code>*</code>,
          <code>+</code>, <code>?</code> oder <code>{}</code> verwendet, macht es den
          Quantifizierer nicht-gierig (er sucht möglichst wenige Übereinstimmungen).
          Standardmäßig sind Quantifizierer dagegen gierig (sie suchen möglichst viele
          Übereinstimmungen).
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code><em>x</em>{<em>n</em>}</code>
      </td>
      <td>
        <p>
          Wenn „n“ eine nichtnegative ganze Zahl ist, stimmt der Ausdruck mit genau „n“
          Vorkommen des vorangehenden Elements „x“ überein. Beispielsweise findet
          <code>/a{2}/</code> keine Übereinstimmung mit dem „a“ in „candy“, aber
          beide „a“ in „caandy“ und die ersten beiden „a“ in „caaandy“.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code><em>x</em>{<em>n</em>,}</code>
      </td>
      <td>
        <p>
          Wenn „n“ eine nichtnegative ganze Zahl ist, stimmt der Ausdruck mit mindestens
          „n“ Vorkommen des vorangehenden Elements „x“ überein. Beispielsweise
          findet <code>/a{2,}/</code> keine Übereinstimmung mit dem „a“ in „candy“,
          aber alle „a“ in „caandy“ und „caaaaaaandy“.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code><em>x</em>{<em>n</em>,<em>m</em>}</code>
      </td>
      <td>
        <!-- cSpell:ignore cndy -->
        <p>
          Wenn „n“ und „m“ nichtnegative ganze Zahlen sind und <code>m >= n</code>
          gilt, stimmt der Ausdruck mit mindestens „n“ und höchstens „m“ Vorkommen
          des vorangehenden Elements „x“ überein. Beispielsweise findet
          <code>/a{1,3}/</code> keine Übereinstimmung in „cndy“, das „a“ in
          „candy“, die beiden „a“ in „caandy“ und die ersten drei „a“ in
          „caaaaaaandy“. Beachten Sie, dass die Übereinstimmung bei „caaaaaaandy“
          „aaa“ lautet, obwohl die ursprüngliche Zeichenfolge weitere „a“ enthält.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <p>
          <code><em>x</em>*?</code><br /><code><em>x</em>+?</code><br /><code
            ><em>x</em>??</code
          ><br /><code><em>x</em>{n}?</code><br /><code><em>x</em>{n,}?</code
          ><br /><code><em>x</em>{n,m}?</code>
        </p>
      </td>
      <td>
        <p>
          Quantifizierer wie <code>*</code> und <code>+</code> sind standardmäßig
          „gierig“: Sie versuchen, möglichst viele Übereinstimmungen zu finden.
          Das Zeichen <code>?</code> nach einem Quantifizierer macht ihn
          „nicht-gierig“: Er stoppt, sobald die Mindestanzahl an Übereinstimmungen
          erreicht ist. Gegeben sei beispielsweise die Zeichenfolge
          „some &#x3C;foo> &#x3C;bar> new &#x3C;/bar> &#x3C;/foo> thing“:
        </p>
        <ul>
          <li>
            <code>/&#x3C;.*>/</code> findet „&#x3C;foo> &#x3C;bar> new
            &#x3C;/bar> &#x3C;/foo>“
          </li>
          <li><code>/&#x3C;.*?>/</code> findet „&#x3C;foo>“</li>
        </ul>
        <div class="notecard note">
          <p>
            <strong>Hinweis:</strong> Das Anhängen von <code>?</code> an <code>{n}</code>
            ist syntaktisch gültig, aber praktisch nutzlos. Da <code>{n}</code>
            immer mit genau n Vorkommen übereinstimmt, verhält sich
            <code>x{n}?</code> genauso wie <code>x{n}</code>.
          </p>
        </div>
      </td>
    </tr>
  </tbody>
</table>

## Beispiele

### Wiederholtes Muster

In diesem Beispiel suchen wir zunächst mit `\w+` nach einem oder mehreren Wortzeichen, dann mit `a+` nach einem oder mehreren „a“ und schließen schließlich mit `\b` an einer Wortgrenze ab.

```js
const wordEndingWithAs = /\w+a+\b/;
const delicateMessage = "This is Spartaaaaaaa";

console.table(delicateMessage.match(wordEndingWithAs)); // [ "Spartaaaaaaa" ]
```

### Zeichen zählen

In diesem Beispiel suchen wir nach Wörtern mit genau einem Buchstaben, Wörtern mit 2 bis 6 Buchstaben und Wörtern mit mindestens 13 Buchstaben.

```js
const singleLetterWord = /\b\w\b/g;
const notSoLongWord = /\b\w{2,6}\b/g;
const longWord = /\b\w{13,}\b/g;

const sentence = "Why do I have to learn multiplication table?";

console.table(sentence.match(singleLetterWord)); // ["I"]
console.table(sentence.match(notSoLongWord)); // [ "Why", "do", "have", "to", "learn", "table" ]
console.table(sentence.match(longWord)); // ["multiplication"]
```

### Optionales Zeichen

In diesem Beispiel suchen wir nach Wörtern, die entweder auf „our“ oder auf „or“ enden.

<!-- cSpell:ignore neighbour -->

```js
const britishText = "He asked his neighbour a favour.";
const americanText = "He asked his neighbor a favor.";

const regexpEnding = /\b\w*ou?r\b/g;
// \b  Start at a word boundary
// \w* match zero or more word characters,
// o   followed by an "o",
// u?  optionally followed by a "u"
// r   followed by an "r"
// \b  at the end of the word

console.table(britishText.match(regexpEnding));
// ["neighbour", "favour"]

console.table(americanText.match(regexpEnding));
// ["neighbor", "favor"]
```

### Gierig und nicht-gierig

In diesem Beispiel suchen wir mit `[\w ]+` und `[\w ]+?` nach einem oder mehreren Wortzeichen oder Leerzeichen. Der erste Ausdruck ist gierig, der zweite nicht-gierig. Beachten Sie, dass der zweite Ausdruck stoppt, sobald die Mindestanforderung erfüllt ist.

```js
const text = "I must be getting somewhere near the center of the earth.";
const greedyRegexp = /[\w ]+/;

console.log(text.match(greedyRegexp)[0]);
// "I must be getting somewhere near the center of the earth"
// almost all of the text matches (leaves out the dot character)

const nonGreedyRegexp = /[\w ]+?/; // Notice the question mark
console.log(text.match(nonGreedyRegexp)[0]);
// "I"
// The match is the smallest one possible
```

## Siehe auch

- Leitfaden zu [regulären Ausdrücken](/de/docs/Web/JavaScript/Guide/Regular_expressions)
- Leitfaden zu [Zeichenklassen](/de/docs/Web/JavaScript/Guide/Regular_expressions/Character_classes)
- Leitfaden zu [Assertions](/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions)
- Leitfaden zu [Gruppen und Rückverweisen](/de/docs/Web/JavaScript/Guide/Regular_expressions/Groups_and_backreferences)
- [`RegExp`](/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp)
- Referenz zu [regulären Ausdrücken](/de/docs/Web/JavaScript/Reference/Regular_expressions)
- [Quantifizierer: `*`, `+`, `?`, `{n}`, `{n,}`, `{n,m}`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Quantifier)
