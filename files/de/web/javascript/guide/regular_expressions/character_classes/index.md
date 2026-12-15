---
title: Zeichenklassen
slug: Web/JavaScript/Guide/Regular_expressions/Character_classes
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Zeichenklassen unterscheiden verschiedene Arten von Zeichen, beispielsweise Buchstaben und Ziffern.

{{InteractiveExample("JavaScript Demo: RegExp Character classes")}}

```js interactive-example
const chessStory = "He played the King in a8 and she moved her Queen in c2.";
const regexpCoordinates = /\w\d/g;
console.log(chessStory.match(regexpCoordinates));
// Expected output: Array ["a8", "c2"]

const moods = "happy 🙂, confused 😕, sad 😢";
const regexpEmoticons = /[\u{1F600}-\u{1F64F}]/gu;
console.log(moods.match(regexpEmoticons));
// Expected output: Array ["🙂", "😕", "😢"]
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
      <td>
        <code>[xyz]<br />[a-c]</code>
      </td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class"><strong>Zeichenklasse:</strong></a>
          Entspricht einem beliebigen der eingeschlossenen Zeichen. Sie können
          mit einem Bindestrich einen Zeichenbereich angeben. Steht der Bindestrich
          jedoch als erstes oder letztes Zeichen innerhalb der eckigen Klammern,
          wird er als wörtlicher Bindestrich und damit als normales Zeichen der
          Zeichenklasse behandelt.
        </p>
        <p>
          Beispielsweise ist <code>[abcd]</code> dasselbe wie <code>[a-d]</code>.
          Beide finden das „b“ in „brisket“ und das „c“ in „chop“.
        </p>
        <p>
          Beispielsweise finden <code>[abcd-]</code> und <code>[-abcd]</code> das
          „b“ in „brisket“, das „c“ in „chop“ und den Bindestrich „-“ in
          „non-profit“.
        </p>
        <p>
          Beispielsweise ist <code>[\w-]</code> dasselbe wie
          <code>[A-Za-z0-9_-]</code>. Beide finden das „b“ in „brisket“, das
          „c“ in „chop“ und das „n“ in „non-profit“.
        </p>
        <p>
          Wenn das <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicodeSets"><code>unicodeSets</code></a>-Flag (<code>v</code>) aktiviert ist, bietet die Zeichenklasse einige zusätzliche Funktionen. Weitere Informationen finden Sie in der Referenz zur <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class">Zeichenklasse</a>.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <p>
          <code>[^xyz]<br />[^a-c]</code>
        </p>
      </td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class"><strong>Negierte Zeichenklasse:</strong></a>
          Entspricht jedem Zeichen, das nicht in den eckigen Klammern enthalten ist. Sie können
          mit einem Bindestrich einen Zeichenbereich angeben. Steht der Bindestrich
          jedoch als erstes Zeichen nach dem <code>^</code> oder als letztes Zeichen
          innerhalb der eckigen Klammern, wird er als wörtlicher Bindestrich und
          damit als normales Zeichen der Zeichenklasse behandelt. Beispielsweise
          ist <code>[^abc]</code> dasselbe wie <code>[^a-c]</code>. Beide finden
          als erstes Zeichen das „o“ in „bacon“ und das „h“ in „chop“.
        </p>
        <div class="notecard note">
          <p>
            <strong>Hinweis:</strong> Das Zeichen ^ kann auch den
            <a
              href="/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions"
              >Anfang der Eingabe</a
            > kennzeichnen.
          </p>
        </div>
      </td>
    </tr>
    <tr>
      <td><code>.</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Wildcard"><strong>Platzhalter:</strong></a>
          Entspricht einem beliebigen einzelnen Zeichen <em>außer</em> Zeilenendezeichen:
          <code>\n</code>, <code>\r</code>, <code>\u2028</code> oder
          <code>\u2029</code>. Beispielsweise findet <code>/.y/</code> in
          „yes make my day“ die Zeichenfolgen „my“ und „ay“, aber nicht „yes“,
          da vor dem „y“ in „yes“ kein Zeichen steht. Wenn das <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/dotAll"><code>dotAll</code></a>-Flag (s) aktiviert ist, werden auch Zeilenendezeichen gefunden.
          Innerhalb einer Zeichenklasse verliert der Punkt seine besondere Bedeutung
          und entspricht einem wörtlichen Punkt.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\d</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Escape-Sequenz für die Ziffern-Zeichenklasse:</strong></a>
          Entspricht einer beliebigen ASCII-Ziffer. Gleichbedeutend mit <code>[0-9]</code>.
          Beispielsweise findet <code>/\d/</code> oder <code>/[0-9]/</code> die „2“ in
          „B2 is the suite number“.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\D</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Escape-Sequenz für die Nicht-Ziffern-Zeichenklasse:</strong></a>
          Entspricht jedem Zeichen, das keine ASCII-Ziffer ist. Gleichbedeutend
          mit <code>[^0-9]</code>. Beispielsweise findet <code>/\D/</code> oder
          <code>/[^0-9]/</code> das „B“ in „B2 is the suite number“.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\w</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Escape-Sequenz für die Wortzeichen-Zeichenklasse:</strong></a>
          Entspricht einem beliebigen ASCII-Buchstaben, einer Ziffer oder einem
          Unterstrich. Beim Abgleich ohne Berücksichtigung der Groß- und Kleinschreibung
          im Unicode-bewussten Modus umfasst dies auch Zeichen, deren
          Groß-/Kleinschreibungszuordnung zu einem dieser Buchstaben führt.
          Gleichbedeutend mit <code>[A-Za-z0-9_]</code>. Beispielsweise findet
          <code>/\w/</code> das „a“ in „apple“, die „5“ in „$5.28“, die „3“
          in „3D“ und das „m“ in „Émanuel“.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\W</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Escape-Sequenz für die Nicht-Wortzeichen-Zeichenklasse:</strong></a>
          Entspricht jedem Zeichen, das <code>\w</code> nicht findet.
          Gleichbedeutend mit <code>[^A-Za-z0-9_]</code>. Beispielsweise finden
          <code>/\W/</code> oder <code>/[^A-Za-z0-9_]/</code> das „%“ in „50%“
          und das „É“ in „Émanuel“.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\s</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Escape-Sequenz für die Whitespace-Zeichenklasse:</strong></a>
          Entspricht einem einzelnen Whitespace-Zeichen, darunter Leerzeichen,
          Tabulatoren, Seitenvorschübe, Zeilenvorschübe und weitere
          Unicode-Leerzeichen. Gleichbedeutend mit
          <code>[\f\n\r\t\v\u0020\u00a0\u1680\u2000-\u200a\u2028\u2029\u202f\u205f\u3000\ufeff]</code>. Beispielsweise findet <code>/\s\w*/</code> „ bar“ in „foo bar“.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\S</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Escape-Sequenz für die Nicht-Whitespace-Zeichenklasse:</strong></a>
          Entspricht einem einzelnen Zeichen, das kein Whitespace-Zeichen ist.
          Gleichbedeutend mit
          <code>[^\f\n\r\t\v\u0020\u00a0\u1680\u2000-\u200a\u2028\u2029\u202f\u205f\u3000\ufeff]</code>. Beispielsweise findet <code>/\S\w*/</code> „foo“ in „foo bar“.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\t</code></td>
      <td>Entspricht einem horizontalen Tabulator.</td>
    </tr>
    <tr>
      <td><code>\r</code></td>
      <td>Entspricht einem Wagenrücklauf.</td>
    </tr>
    <tr>
      <td><code>\n</code></td>
      <td>Entspricht einem Zeilenvorschub.</td>
    </tr>
    <tr>
      <td><code>\v</code></td>
      <td>Entspricht einem vertikalen Tabulator.</td>
    </tr>
    <tr>
      <td><code>\f</code></td>
      <td>Entspricht einem Seitenvorschub.</td>
    </tr>
    <tr>
      <td><code>[\b]</code></td>
      <td>
        Entspricht einem Rückschrittzeichen. Wenn Sie nach der
        Wortgrenzen-Assertion (<code>\b</code>) suchen, lesen Sie
        <a
          href="/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions"
          >Assertions</a
        >.
      </td>
    </tr>
    <tr>
      <td><code>\0</code></td>
      <td>Entspricht einem NUL-Zeichen. Darauf darf keine weitere Ziffer folgen.</td>
    </tr>
    <tr>
      <td>
        <code>\c<em>X</em></code>
      </td>
      <td>
        <p>
          Entspricht einem Steuerzeichen in
          <a href="https://en.wikipedia.org/wiki/Caret_notation"
            >Caret-Notation</a
          >, wobei „X“ ein Buchstabe von A–Z oder a–z ist (entsprechend den
          Codepunkten <code>U+0001</code><em>–</em><code>U+001A</code>).
          Beispielsweise findet <code>/\cM\cJ/</code> „\r\n“.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code>\x<em>hh</em></code>
      </td>
      <td>
        <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape"><strong>Hex-Escape-Sequenz:</strong></a>
        Entspricht dem Zeichen mit dem Code <code><em>hh</em></code> (zwei
        hexadezimale Ziffern).
      </td>
    </tr>
    <tr>
      <td>
        <code>\u<em>HHHH</em></code>
      </td>
      <td>
        <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape"><strong>Unicode-Escape-Sequenz:</strong></a>
        Entspricht einer UTF-16-Codeeinheit mit dem Wert <code><em>HHHH</em></code> (vier hexadezimale Ziffern).
      </td>
    </tr>
    <tr>
      <td>
        <code>\u{<em>H…H</em>}</code>
      </td>
      <td>
        <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape"><strong>Unicode-Codepunkt-Escape-Sequenz:</strong></a>
        Entspricht dem Zeichen mit dem Unicode-Wert <code>U+<em>H…H</em></code> (eine oder mehrere hexadezimale Ziffern mit einem Wert von höchstens <code>0x10FFFF</code>).
        Nur im <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#unicode-aware_mode">Unicode-bewussten Modus</a> gültig.
      </td>
    </tr>
    <tr>
      <td>
        <code>\p{<em>UnicodeProperty</em>}</code>,
        <code>\P{<em>UnicodeProperty</em>}</code>
      </td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Unicode_character_class_escape"><strong>Unicode-Zeichenklassen-Escape-Sequenz:</strong></a>
          Entspricht einem Zeichen anhand seiner Unicode-Zeicheneigenschaften, beispielsweise ob es ein Emoji ist oder zur Katakana-Schrift gehört.
          Mit dem <code>v</code>-Flag kann <code>\p</code> mithilfe einer Unicode-Eigenschaft von Zeichenfolgen auch einer endlichen Zeichenfolge entsprechen.
          Nur im <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#unicode-aware_mode">Unicode-bewussten Modus</a> gültig.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\</code></td>
      <td>
        <p>
          Gibt an, dass das folgende Zeichen besonders behandelt, also
          „escaped“ werden soll. Dabei gibt es zwei Möglichkeiten.
        </p>
        <ul>
          <li>
            Bei Zeichen, die normalerweise wörtlich behandelt werden, gibt es an,
            dass das nächste Zeichen eine besondere Bedeutung hat und nicht
            wörtlich interpretiert werden soll. Beispielsweise findet
            <code>/b/</code> das Zeichen „b“. Wird dem „b“ ein Backslash
            vorangestellt, also <code>/\b/</code> verwendet, hat die Sequenz
            die besondere Bedeutung, einer Wortgrenze zu entsprechen.
          </li>
          <li>
            Bei Zeichen, die normalerweise eine besondere Bedeutung haben, gibt es
            an, dass das nächste Zeichen keine besondere Bedeutung hat und
            wörtlich interpretiert werden soll. Beispielsweise ist „*“ ein
            Sonderzeichen, das angibt, dass das vorhergehende Zeichen 0-mal oder
            häufiger vorkommen kann; <code>/a*/</code> entspricht beispielsweise
            0 oder mehr „a“-Zeichen. Um <code>*</code> wörtlich zu finden, stellen
            Sie einen Backslash voran; beispielsweise findet <code>/a\*/</code>
            die Zeichenfolge „a*“.
          </li>
        </ul>
        <div class="notecard note">
          <p>
            <strong>Hinweis:</strong> Um dieses Zeichen wörtlich zu finden,
            escapen Sie es mit sich selbst. Verwenden Sie also
            <code>/\\/</code>, um nach <code>\</code> zu suchen.
          </p>
        </div>
      </td>
    </tr>
    <tr>
      <td>
        <code><em>x</em>|<em>y</em></code>
      </td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Disjunction"><strong>Disjunktion:</strong></a>
          Entspricht entweder „x“ oder „y“. Jede durch einen senkrechten Strich (<code>|</code>) getrennte Komponente wird als <em>Alternative</em> bezeichnet. Beispielsweise findet
          <code>/green|red/</code> „green“ in „green apple“ und „red“ in
          „red apple“.
        </p>
        <div class="notecard note">
          <p>
            <strong>Hinweis:</strong> Eine Disjunktion ist eine weitere Möglichkeit, „eine Auswahl“ anzugeben, aber keine Zeichenklasse. Disjunktionen sind keine Atome – Sie müssen eine <a href="/de/docs/Web/JavaScript/Guide/Regular_expressions/Groups_and_backreferences">Gruppe</a> verwenden, um eine Disjunktion in ein größeres Muster einzubinden. <code>[abc]</code> ist funktional gleichbedeutend mit <code>(?:a|b|c)</code>.
          </p>
        </div>
      </td>
    </tr>
  </tbody>
</table>

## Beispiele

### Nach einer Folge von Ziffern suchen

In diesem Beispiel finden wir mit `\d{4}` eine Folge von 4 Ziffern. `\b` kennzeichnet eine [Wortgrenze](/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions) (d.h. die Übereinstimmung soll nicht mitten in einer Ziffernfolge beginnen oder enden).

```js
const randomData = "015 354 8787 687351 3512 8735";
const regexpFourDigits = /\b\d{4}\b/g;

console.table(randomData.match(regexpFourDigits));
// ['8787', '3512', '8735']
```

Weitere Beispiele finden Sie in der Referenz zu [Zeichenklassen-Escape-Sequenzen](/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape).

### Nach einem Wort (aus dem lateinischen Alphabet) suchen, das mit A beginnt

In diesem Beispiel finden wir ein Wort, das mit dem Buchstaben A beginnt. `\b` kennzeichnet eine [Wortgrenze](/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions) (d.h. die Übereinstimmung soll nicht mitten in einem Wort beginnen). `[aA]` steht für den Buchstaben „a“ oder „A“. `\w*` entspricht null oder mehr Wortzeichen (ASCII-Buchstaben, Ziffern oder Unterstrichen). Der `*`-[Quantifizierer](/de/docs/Web/JavaScript/Guide/Regular_expressions/Quantifiers) ermöglicht es, dass das Muster auch „a“ oder „A“ allein findet. Da das Muster bereits so lange Zeichen findet, bis keine weiteren Wortzeichen mehr folgen, ist eine abschließende `\b`-Wortgrenze nicht erforderlich.

```js
const aliceExcerpt =
  "I'm sure I'm not Ada,' she said, 'for her hair goes in such long ringlets, and mine doesn't go in ringlets at all.";
const regexpWordStartingWithA = /\b[aA]\w*/g;

console.table(aliceExcerpt.match(regexpWordStartingWithA));
// ['Ada', 'and', 'at', 'all']
```

Weitere Beispiele finden Sie in der Referenz zu [Zeichenklassen-Escape-Sequenzen](/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape).

### Nach einem Wort (aus Unicode-Zeichen) suchen

Statt des lateinischen Alphabets können wir einen Bereich von Unicode-Zeichen verwenden, um ein Wort zu erkennen (und so auch Text in anderen Sprachen wie Russisch oder Arabisch verarbeiten). Die „Basic Multilingual Plane“ von Unicode enthält die meisten weltweit verwendeten Zeichen. Mit Zeichenklassen und Zeichenbereichen können wir Wörter finden, die mit diesen Zeichen geschrieben sind.

```js
const nonEnglishText = "Приключения Алисы в Стране чудес";
const regexpBMPWord = /([\u0000-\u0019\u0021-\uFFFF])+/gu;
// BMP goes through U+0000 to U+FFFF but space is U+0020

console.table(nonEnglishText.match(regexpBMPWord));
// ["Приключения", "Алисы", "в", "Стране", "чудес"]
```

Weitere Beispiele finden Sie in der Referenz zu [Unicode-Zeichenklassen-Escape-Sequenzen](/de/docs/Web/JavaScript/Reference/Regular_expressions/Unicode_character_class_escape).

### Vokale zählen

In diesem Beispiel zählen wir die Vokale (A, E, I, O, U, Y) in einem Text. Das `g`-Flag wird verwendet, um alle Vorkommen des Musters im Text zu finden. Das `i`-Flag sorgt dafür, dass das Muster die Groß- und Kleinschreibung nicht berücksichtigt und somit sowohl Groß- als auch Kleinbuchstaben findet.

```js
const aliceExcerpt =
  "There was a long silence after this, and Alice could only hear whispers now and then.";
const regexpVowels = /[aeiouy]/gi;

console.log("Number of vowels:", aliceExcerpt.match(regexpVowels).length);
// Number of vowels: 26
```

## Siehe auch

- Leitfaden zu [regulären Ausdrücken](/de/docs/Web/JavaScript/Guide/Regular_expressions)
- Leitfaden zu [Assertions](/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions)
- Leitfaden zu [Quantifizierern](/de/docs/Web/JavaScript/Guide/Regular_expressions/Quantifiers)
- Leitfaden zu [Gruppen und Rückverweisen](/de/docs/Web/JavaScript/Guide/Regular_expressions/Groups_and_backreferences)
- [`RegExp`](/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp)
- Referenz zu [regulären Ausdrücken](/de/docs/Web/JavaScript/Reference/Regular_expressions)
- [Zeichenklasse: `[...]`, `[^...]`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class)
- [Zeichenklassen-Escape-Sequenz: `\d`, `\D`, `\w`, `\W`, `\s`, `\S`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape)
- [Zeichen-Escape-Sequenz: `\n`, `\u{...}`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape)
- [Disjunktion: `|`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Disjunction)
- [Unicode-Zeichenklassen-Escape-Sequenz: `\p{...}`, `\P{...}`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Unicode_character_class_escape)
- [Platzhalter: `.`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Wildcard)
