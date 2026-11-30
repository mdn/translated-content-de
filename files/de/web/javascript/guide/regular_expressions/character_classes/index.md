---
title: Zeichenklassen
slug: Web/JavaScript/Guide/Regular_expressions/Character_classes
l10n:
  sourceCommit: d6269fe413cf1c8c16db981afb9ad2d97f64f226
---

Zeichenklassen unterscheiden verschiedene Arten von Zeichen, beispielsweise Buchstaben und Ziffern.

{{InteractiveExample("JavaScript Demo: RegExp Character classes")}}

```js interactive-example
const chessStory = "He played the King in a8 and she moved her Queen in c2.";
const regexpCoordinates = /\w\d/g;
console.log(chessStory.match(regexpCoordinates));
// Expected output: Array [ 'a8', 'c2']

const moods = "happy 🙂, confused 😕, sad 😢";
const regexpEmoticons = /[\u{1F600}-\u{1F64F}]/gu;
console.log(moods.match(regexpEmoticons));
// Expected output: Array ['🙂', '😕', '😢']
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
          Stimmt mit einem beliebigen der eingeschlossenen Zeichen überein. Sie können
          mit einem Bindestrich einen Zeichenbereich angeben. Steht der Bindestrich
          jedoch als erstes oder letztes Zeichen innerhalb der eckigen Klammern,
          wird er als gewöhnliches Zeichen in die Zeichenklasse aufgenommen.
        </p>
        <p>
          Beispielsweise ist <code>[abcd]</code> gleichbedeutend mit <code>[a-d]</code>.
          Beide stimmen mit „b“ in „brisket“ und „c“ in „chop“ überein.
        </p>
        <p>
          Beispielsweise stimmen <code>[abcd-]</code> und <code>[-abcd]</code> mit
          „b“ in „brisket“, „c“ in „chop“ und dem Bindestrich „-“ in
          „non-profit“ überein.
        </p>
        <p>
          Beispielsweise ist <code>[\w-]</code> gleichbedeutend mit
          <code>[A-Za-z0-9_-]</code>. Beide stimmen mit „b“ in „brisket“,
          „c“ in „chop“ und „n“ in „non-profit“ überein.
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
          Stimmt mit jedem Zeichen überein, das nicht in den eckigen Klammern enthalten ist. Sie können
          mit einem Bindestrich einen Zeichenbereich angeben. Steht der Bindestrich jedoch
          als erstes Zeichen nach <code>^</code> oder als letztes Zeichen innerhalb der eckigen Klammern,
          wird er als gewöhnliches Zeichen in die Zeichenklasse aufgenommen. Beispielsweise ist
          <code>[^abc]</code> gleichbedeutend mit <code>[^a-c]</code>. Beide stimmen
          zuerst mit „o“ in „bacon“ und „h“ in „chop“ überein.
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
          Stimmt mit einem beliebigen einzelnen Zeichen überein, <em>außer</em> mit Zeilenendezeichen:
          <code>\n</code>, <code>\r</code>, <code>\u2028</code> oder
          <code>\u2029</code>. Beispielsweise stimmt <code>/.y/</code> mit „my“ und
          „ay“ in „yes make my day“ überein, aber nicht mit „yes“, da vor dem „y“ in „yes“ kein Zeichen steht. Ist das <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/dotAll"><code>dotAll</code></a>-Flag (s) aktiviert, stimmt der Platzhalter auch mit Zeilenendezeichen überein.
          Innerhalb einer Zeichenklasse verliert der Punkt seine besondere Bedeutung und
          stimmt mit einem tatsächlichen Punkt überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\d</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Zeichenklassen-Escape für Ziffern:</strong></a>
          Stimmt mit jeder ASCII-Ziffer überein. Gleichbedeutend mit <code>[0-9]</code>.
          Beispielsweise stimmt <code>/\d/</code> oder <code>/[0-9]/</code> mit „2“ in
          „B2 is the suite number“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\D</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Zeichenklassen-Escape für Nichtziffern:</strong></a>
          Stimmt mit jedem Zeichen überein, das keine ASCII-Ziffer ist. Gleichbedeutend
          mit <code>[^0-9]</code>. Beispielsweise stimmt <code>/\D/</code> oder
          <code>/[^0-9]/</code> mit „B“ in „B2 is the suite number“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\w</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Zeichenklassen-Escape für Wortzeichen:</strong></a>
          Stimmt mit jedem ASCII-Buchstaben, jeder Ziffer und jedem Unterstrich überein. Bei einem Abgleich
          ohne Berücksichtigung der Groß- und Kleinschreibung im Unicode-Modus gehören dazu auch Zeichen,
          die durch Case-Folding einem dieser Buchstaben entsprechen. Gleichbedeutend mit <code>[A-Za-z0-9_]</code>.
          Beispielsweise stimmt <code>/\w/</code> mit „a“ in „apple“, „5“ in „$5.28“, „3“
          in „3D“ und „m“ in „Émanuel“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\W</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Zeichenklassen-Escape für Nicht-Wortzeichen:</strong></a>
          Stimmt mit jedem Zeichen überein, mit dem <code>\w</code> nicht übereinstimmt.
          Gleichbedeutend mit <code>[^A-Za-z0-9_]</code>. Beispielsweise stimmt
          <code>/\W/</code> oder <code>/[^A-Za-z0-9_]/</code> mit „%“ in „50%“
          und „É“ in „Émanuel“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\s</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Zeichenklassen-Escape für Leerraumzeichen:</strong></a>
          Stimmt mit einem einzelnen Leerraumzeichen überein, darunter Leerzeichen, horizontale
          Tabulatoren, Seitenvorschübe, Zeilenvorschübe und andere Unicode-Leerraumzeichen. Gleichbedeutend mit
          <code>[\f\n\r\t\v\u0020\u00a0\u1680\u2000-\u200a\u2028\u2029\u202f\u205f\u3000\ufeff]</code>. Beispielsweise stimmt <code>/\s\w*/</code> mit „ bar“ in „foo bar“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\S</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Zeichenklassen-Escape für Nicht-Leerraumzeichen:</strong></a>
          Stimmt mit einem einzelnen Zeichen überein, das kein Leerraumzeichen ist. Gleichbedeutend mit
          <code>[^\f\n\r\t\v\u0020\u00a0\u1680\u2000-\u200a\u2028\u2029\u202f\u205f\u3000\ufeff]</code>. Beispielsweise stimmt <code>/\S\w*/</code> mit „foo“ in „foo bar“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\t</code></td>
      <td>Stimmt mit einem horizontalen Tabulator überein.</td>
    </tr>
    <tr>
      <td><code>\r</code></td>
      <td>Stimmt mit einem Wagenrücklauf überein.</td>
    </tr>
    <tr>
      <td><code>\n</code></td>
      <td>Stimmt mit einem Zeilenvorschub überein.</td>
    </tr>
    <tr>
      <td><code>\v</code></td>
      <td>Stimmt mit einem vertikalen Tabulator überein.</td>
    </tr>
    <tr>
      <td><code>\f</code></td>
      <td>Stimmt mit einem Seitenvorschub überein.</td>
    </tr>
    <tr>
      <td><code>[\b]</code></td>
      <td>
        Stimmt mit einem Rückschrittzeichen überein. Wenn Sie nach der
        Wortgrenzen-Assertion (<code>\b</code>) suchen, lesen Sie
        <a
          href="/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions"
          >Assertions</a
        >.
      </td>
    </tr>
    <tr>
      <td><code>\0</code></td>
      <td>Stimmt mit einem NUL-Zeichen überein. Lassen Sie darauf keine weitere Ziffer folgen.</td>
    </tr>
    <tr>
      <td>
        <code>\c<em>X</em></code>
      </td>
      <td>
        <p>
          Stimmt mit einem Steuerzeichen überein, das durch
          <a href="https://en.wikipedia.org/wiki/Caret_notation"
            >Caret-Notation</a
          > angegeben wird. Dabei ist „X“ ein Buchstabe von A–Z oder a–z (entsprechend den Codepunkten
          <code>U+0001</code><em>–</em><code>U+001A</code>). Beispielsweise stimmt
          <code>/\cM\cJ/</code> mit „\r\n“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code>\x<em>hh</em></code>
      </td>
      <td>
        <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape"><strong>Hex-Escape:</strong></a>
        Stimmt mit dem Zeichen mit dem Code <code><em>hh</em></code> überein (zwei
        Hexadezimalziffern).
      </td>
    </tr>
    <tr>
      <td>
        <code>\u<em>HHHH</em></code>
      </td>
      <td>
        <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape"><strong>Unicode-Escape:</strong></a>
        Stimmt mit einer UTF-16-Codeeinheit mit dem Wert <code><em>HHHH</em></code> überein (vier Hexadezimalziffern).
      </td>
    </tr>
    <tr>
      <td>
        <code>\u{<em>H…H</em>}</code>
      </td>
      <td>
        <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape"><strong>Unicode-Codepunkt-Escape:</strong></a>
        Stimmt mit dem Zeichen mit dem Unicode-Wert <code>U+<em>H…H</em></code> überein (eine oder mehrere Hexadezimalziffern mit einem Wert von höchstens <code>0x10FFFF</code>).
        Nur im <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#unicode-aware_mode">Unicode-Modus</a> gültig.
      </td>
    </tr>
    <tr>
      <td>
        <code>\p{<em>UnicodeProperty</em>}</code>,
        <code>\P{<em>UnicodeProperty</em>}</code>
      </td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Unicode_character_class_escape"><strong>Unicode-Zeichenklassen-Escape:</strong></a>
          Stimmt mit einem Zeichen anhand seiner Unicode-Zeicheneigenschaften überein, etwa ob es ein Emoji ist oder zur Katakana-Schrift gehört.
          Mit dem <code>v</code>-Flag kann <code>\p</code> anhand einer Unicode-Eigenschaft von Zeichenfolgen auch mit einer endlichen Folge von Zeichen übereinstimmen.
          Nur im <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#unicode-aware_mode">Unicode-Modus</a> gültig.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\</code></td>
      <td>
        <p>
          Gibt an, dass das folgende Zeichen speziell behandelt beziehungsweise
          „escaped“ werden soll. Das geschieht auf eine von zwei Arten.
        </p>
        <ul>
          <li>
            Bei Zeichen, die normalerweise wörtlich interpretiert werden, gibt es an,
            dass das nächste Zeichen eine besondere Bedeutung hat und nicht wörtlich zu interpretieren ist.
            Beispielsweise stimmt <code>/b/</code> mit dem Zeichen „b“ überein. Wird
            „b“ ein Backslash vorangestellt, also <code>/\b/</code> verwendet, erhält
            die Zeichenfolge die besondere Bedeutung, mit einer Wortgrenze übereinzustimmen.
          </li>
          <li>
            Bei Zeichen, die normalerweise eine besondere Bedeutung haben, gibt es an,
            dass das nächste Zeichen keine besondere Bedeutung hat und wörtlich zu interpretieren ist.
            Beispielsweise ist „*“ ein Sonderzeichen: Es bedeutet, dass mit 0 oder
            mehr Vorkommen des vorhergehenden Zeichens übereingestimmt werden soll.
            <code>/a*/</code> bedeutet also, mit 0 oder mehr „a“ übereinzustimmen. Um
            mit <code>*</code> als tatsächlichem Zeichen übereinzustimmen, stellen Sie einen Backslash voran.
            Beispielsweise stimmt <code>/a\*/</code> mit „a*“ überein.
          </li>
        </ul>
        <div class="notecard note">
          <p>
            <strong>Hinweis:</strong> Um mit diesem Zeichen als tatsächlichem Zeichen übereinzustimmen,
            escapen Sie es mit sich selbst. Verwenden Sie also <code>/\\/</code>,
            um nach <code>\</code> zu suchen.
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
          Stimmt entweder mit „x“ oder mit „y“ überein. Jede durch einen senkrechten Strich (<code>|</code>) getrennte Komponente wird als <em>Alternative</em> bezeichnet. Beispielsweise stimmt
          <code>/green|red/</code> mit „green“ in „green apple“ und „red“ in
          „red apple“ überein.
        </p>
        <div class="notecard note">
          <p>
            <strong>Hinweis:</strong> Eine Disjunktion ist eine weitere Möglichkeit, eine „Auswahl von Möglichkeiten“ anzugeben, aber keine Zeichenklasse. Disjunktionen sind keine Atome – Sie müssen eine <a href="/de/docs/Web/JavaScript/Guide/Regular_expressions/Groups_and_backreferences">Gruppe</a> verwenden, um sie zum Bestandteil eines größeren Musters zu machen. <code>[abc]</code> ist funktional gleichbedeutend mit <code>(?:a|b|c)</code>.
          </p>
        </div>
      </td>
    </tr>
  </tbody>
</table>

## Beispiele

### Nach einer Folge von Ziffern suchen

In diesem Beispiel finden wir mit `\d{4}` eine Folge von 4 Ziffern. `\b` kennzeichnet eine [Wortgrenze](/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions) (das heißt, die Übereinstimmung darf nicht mitten in einer Ziffernfolge beginnen oder enden).

```js
const randomData = "015 354 8787 687351 3512 8735";
const regexpFourDigits = /\b\d{4}\b/g;

console.table(randomData.match(regexpFourDigits));
// ['8787', '3512', '8735']
```

Weitere Beispiele finden Sie in der Referenz zum [Zeichenklassen-Escape](/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape).

### Nach einem Wort (aus dem lateinischen Alphabet) suchen, das mit A beginnt

In diesem Beispiel finden wir ein Wort, das mit dem Buchstaben A beginnt. `\b` kennzeichnet eine [Wortgrenze](/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions) (das heißt, die Übereinstimmung darf nicht mitten in einem Wort beginnen). `[aA]` steht für den Buchstaben „a“ oder „A“. `\w*` stimmt mit null oder mehr Wortzeichen überein (ASCII-Buchstaben, Ziffern oder Unterstrichen). Der [Quantifizierer](/de/docs/Web/JavaScript/Guide/Regular_expressions/Quantifiers) `*` ermöglicht es dem Muster, auch mit einem einzelnen „a“ oder „A“ übereinzustimmen. Da das Muster bereits so lange übereinstimmt, bis keine weiteren Wortzeichen mehr folgen, ist ein abschließendes `\b` nicht erforderlich.

```js
const aliceExcerpt =
  "I'm sure I'm not Ada,' she said, 'for her hair goes in such long ringlets, and mine doesn't go in ringlets at all.";
const regexpWordStartingWithA = /\b[aA]\w*/g;

console.table(aliceExcerpt.match(regexpWordStartingWithA));
// ['Ada', 'and', 'at', 'all']
```

Weitere Beispiele finden Sie in der Referenz zum [Zeichenklassen-Escape](/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape).

### Nach einem Wort (aus Unicode-Zeichen) suchen

Statt des lateinischen Alphabets können wir einen Bereich von Unicode-Zeichen verwenden, um ein Wort zu erkennen. So lassen sich auch Texte in anderen Sprachen wie Russisch oder Arabisch verarbeiten. Die „Basic Multilingual Plane“ von Unicode enthält die meisten weltweit verwendeten Zeichen. Mit Zeichenklassen und Zeichenbereichen können wir Wörter finden, die mit diesen Zeichen geschrieben sind.

```js
const nonEnglishText = "Приключения Алисы в Стране чудес";
const regexpBMPWord = /([\u0000-\u0019\u0021-\uFFFF])+/gu;
// BMP goes through U+0000 to U+FFFF but space is U+0020

console.table(nonEnglishText.match(regexpBMPWord));
// ["Приключения", "Алисы", "в", "Стране", "чудес"]
```

Weitere Beispiele finden Sie in der Referenz zum [Unicode-Zeichenklassen-Escape](/de/docs/Web/JavaScript/Reference/Regular_expressions/Unicode_character_class_escape).

### Vokale zählen

In diesem Beispiel zählen wir die Vokale (A, E, I, O, U, Y) in einem Text. Das `g`-Flag sorgt dafür, dass alle Vorkommen des Musters im Text gefunden werden. Das `i`-Flag bewirkt, dass beim Abgleich die Groß- und Kleinschreibung nicht berücksichtigt wird, sodass sowohl Groß- als auch Kleinbuchstaben gefunden werden.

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
- [Zeichenklassen-Escape: `\d`, `\D`, `\w`, `\W`, `\s`, `\S`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape)
- [Zeichen-Escape: `\n`, `\u{...}`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape)
- [Disjunktion: `|`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Disjunction)
- [Unicode-Zeichenklassen-Escape: `\p{...}`, `\P{...}`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Unicode_character_class_escape)
- [Platzhalter: `.`](/de/docs/Web/JavaScript/Reference/Regular_expressions/Wildcard)
