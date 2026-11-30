---
title: Spickzettel zur Syntax regulärer Ausdrücke
slug: Web/JavaScript/Guide/Regular_expressions/Cheatsheet
l10n:
  sourceCommit: d6269fe413cf1c8c16db981afb9ad2d97f64f226
---

Dieser Spickzettel fasst die im `RegExp`-Leitfaden behandelte Syntax zusammen. Weitere Informationen zu einem bestimmten Thema finden Sie über den Link unter der jeweiligen Überschrift oder im [Leitfaden](/de/docs/Web/JavaScript/Guide/Regular_expressions).

## Zeichenklassen

[Zeichenklassen](/de/docs/Web/JavaScript/Guide/Regular_expressions/Character_classes) unterscheiden verschiedene Arten von Zeichen, beispielsweise Buchstaben und Ziffern.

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
          jedoch an erster oder letzter Stelle innerhalb der eckigen Klammern,
          wird er als wörtlicher Bindestrich behandelt und wie ein gewöhnliches
          Zeichen in die Zeichenklasse aufgenommen.
        </p>
        <p>
          Beispielsweise ist <code>[abcd]</code> dasselbe wie <code>[a-d]</code>.
          Beide stimmen mit „b“ in „brisket“ und „c“ in „chop“ überein.
        </p>
        <p>
          Beispielsweise stimmen <code>[abcd-]</code> und <code>[-abcd]</code> mit
          „b“ in „brisket“, „c“ in „chop“ und „-“ (Bindestrich) in
          „non-profit“ überein.
        </p>
        <p>
          Beispielsweise ist <code>[\w-]</code> dasselbe wie
          <code>[A-Za-z0-9_-]</code>. Beide stimmen mit „b“ in „brisket“, „c“
          in „chop“ und „n“ in „non-profit“ überein.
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
          Stimmt mit jedem Zeichen überein, das nicht in den eckigen Klammern
          enthalten ist. Sie können mit einem Bindestrich einen Zeichenbereich
          angeben. Steht der Bindestrich jedoch unmittelbar nach <code>^</code>
          oder an letzter Stelle innerhalb der eckigen Klammern, wird er als
          wörtlicher Bindestrich behandelt und wie ein gewöhnliches Zeichen in
          die Zeichenklasse aufgenommen. Beispielsweise ist <code>[^abc]</code>
          dasselbe wie <code>[^a-c]</code>. Beide stimmen als Erstes mit „o“ in
          „bacon“ und „h“ in „chop“ überein.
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
          Stimmt mit einem beliebigen einzelnen Zeichen <em>außer</em>
          Zeilenendezeichen überein: <code>\n</code>, <code>\r</code>,
          <code>\u2028</code> oder <code>\u2029</code>. Beispielsweise stimmt
          <code>/.y/</code> mit „my“ und „ay“ überein, aber nicht mit „yes“
          in „yes make my day“, da vor dem „y“ in „yes“ kein Zeichen steht.
          Wenn das <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/dotAll"><code>dotAll</code></a>-Flag (s) aktiviert ist, stimmt der Platzhalter auch mit Zeilenendezeichen überein.
          Innerhalb einer Zeichenklasse verliert der Punkt seine besondere
          Bedeutung und stimmt mit einem wörtlichen Punkt überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\d</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Zeichenklassen-Escape für Ziffern:</strong></a>
          Stimmt mit jeder ASCII-Ziffer überein. Entspricht <code>[0-9]</code>.
          Beispielsweise stimmt <code>/\d/</code> oder <code>/[0-9]/</code> mit
          „2“ in „B2 is the suite number“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\D</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Zeichenklassen-Escape für Nichtziffern:</strong></a>
          Stimmt mit jedem Zeichen überein, das keine ASCII-Ziffer ist.
          Entspricht <code>[^0-9]</code>. Beispielsweise stimmt <code>/\D/</code>
          oder <code>/[^0-9]/</code> mit „B“ in „B2 is the suite number“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\w</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Zeichenklassen-Escape für Wortzeichen:</strong></a>
          Stimmt mit jedem ASCII-Buchstaben, jeder ASCII-Ziffer und dem
          Unterstrich überein. Bei einem Abgleich ohne Berücksichtigung der
          Groß- und Kleinschreibung im Unicode-bewussten Modus sind auch Zeichen
          eingeschlossen, deren Fallfaltung einem dieser Buchstaben entspricht.
          Entspricht <code>[A-Za-z0-9_]</code>. Beispielsweise stimmt
          <code>/\w/</code> mit „a“ in „apple“, „5“ in „$5.28“, „3“ in
          „3D“ und „m“ in „Émanuel“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\W</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Zeichenklassen-Escape für Nichtwortzeichen:</strong></a>
          Stimmt mit jedem Zeichen überein, mit dem <code>\w</code> nicht
          übereinstimmt. Entspricht <code>[^A-Za-z0-9_]</code>. Beispielsweise
          stimmt <code>/\W/</code> oder <code>/[^A-Za-z0-9_]/</code> mit „%“
          in „50%“ und „É“ in „Émanuel“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\s</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Zeichenklassen-Escape für Leerraumzeichen:</strong></a>
          Stimmt mit einem einzelnen Leerraumzeichen überein, einschließlich
          Leerzeichen, Tabulatoren, Seitenvorschub, Zeilenvorschub und weiteren
          Unicode-Leerzeichen. Entspricht
          <code>[\f\n\r\t\v\u0020\u00a0\u1680\u2000-\u200a\u2028\u2029\u202f\u205f\u3000\ufeff]</code>. Beispielsweise stimmt <code>/\s\w*/</code> mit „ bar“ in „foo bar“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\S</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape"><strong>Zeichenklassen-Escape für Nicht-Leerraumzeichen:</strong></a>
          Stimmt mit einem einzelnen Zeichen überein, das kein Leerraumzeichen
          ist. Entspricht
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
        Stimmt mit einem Rückschrittzeichen überein. Wenn Sie die
        Wortgrenzen-Assertion (<code>\b</code>) suchen, lesen Sie
        <a
          href="/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions"
          >Assertionen</a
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
          Stimmt mit einem Steuerzeichen überein, das in
          <a href="https://en.wikipedia.org/wiki/Caret_notation"
            >Caret-Notation</a
          > angegeben ist. Dabei ist „X“ ein Buchstabe von A–Z oder a–z
          (entsprechend den Codepunkten <code>U+0001</code><em>–</em><code>U+001A</code>).
          Beispielsweise stimmt <code>/\cM\cJ/</code> mit „\r\n“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code>\x<em>hh</em></code>
      </td>
      <td>
        <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape"><strong>Hexadezimales Escape:</strong></a>
        Stimmt mit dem Zeichen überein, dessen Code <code><em>hh</em></code>
        lautet (zwei hexadezimale Ziffern).
      </td>
    </tr>
    <tr>
      <td>
        <code>\u<em>HHHH</em></code>
      </td>
      <td>
        <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape"><strong>Unicode-Escape:</strong></a>
        Stimmt mit einer UTF-16-Codeeinheit mit dem Wert <code><em>HHHH</em></code>
        überein (vier hexadezimale Ziffern).
      </td>
    </tr>
    <tr>
      <td>
        <code>\u{<em>H…H</em>}</code>
      </td>
      <td>
        <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape"><strong>Unicode-Codepunkt-Escape:</strong></a>
        Stimmt mit dem Zeichen mit dem Unicode-Wert <code>U+<em>H…H</em></code>
        überein (eine oder mehrere hexadezimale Ziffern mit einem Wert von
        höchstens <code>0x10FFFF</code>). Nur im
        <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#unicode-aware_mode">Unicode-bewussten Modus</a> gültig.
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
          Stimmt anhand seiner Unicode-Zeicheneigenschaften mit einem Zeichen
          überein, beispielsweise danach, ob es ein Emoji ist oder zur
          Katakana-Schrift gehört. Mit dem Flag <code>v</code> kann <code>\p</code>
          über eine Unicode-Eigenschaft von Zeichenfolgen auch mit einer
          endlichen Zeichenfolge übereinstimmen. Nur im
          <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#unicode-aware_mode">Unicode-bewussten Modus</a> gültig.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\</code></td>
      <td>
        <p>
          Zeigt an, dass das folgende Zeichen besonders behandelt, also
          „escaped“, werden soll. Dies kann auf zwei Arten geschehen.
        </p>
        <ul>
          <li>
            Bei Zeichen, die normalerweise wörtlich behandelt werden, zeigt es
            an, dass das nächste Zeichen eine besondere Bedeutung hat und nicht
            wörtlich interpretiert werden soll. Beispielsweise stimmt
            <code>/b/</code> mit dem Zeichen „b“ überein. Wird „b“ ein
            Backslash vorangestellt, also <code>/\b/</code> verwendet, erhält
            es die besondere Bedeutung, mit einer Wortgrenze übereinzustimmen.
          </li>
          <li>
            Bei Zeichen, die normalerweise eine besondere Bedeutung haben,
            zeigt es an, dass das nächste Zeichen nicht besonders behandelt,
            sondern wörtlich interpretiert werden soll. Beispielsweise ist „*“
            ein Sonderzeichen, das bedeutet, dass das vorangehende Zeichen
            0-mal oder öfter vorkommen soll; <code>/a*/</code> bedeutet also,
            mit 0 oder mehr „a“ übereinzustimmen. Um mit <code>*</code>
            wörtlich übereinzustimmen, stellen Sie ihm einen Backslash voran:
            <code>/a\*/</code> stimmt beispielsweise mit „a*“ überein.
          </li>
        </ul>
        <div class="notecard note">
          <p>
            <strong>Hinweis:</strong> Um mit diesem Zeichen wörtlich
            übereinzustimmen, stellen Sie ihm dasselbe Zeichen als Escape
            voran. Verwenden Sie also <code>/\\/</code>, um nach <code>\</code>
            zu suchen.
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
          Stimmt entweder mit „x“ oder mit „y“ überein. Jede durch einen
          senkrechten Strich (<code>|</code>) getrennte Komponente wird als
          <em>Alternative</em> bezeichnet. Beispielsweise stimmt
          <code>/green|red/</code> mit „green“ in „green apple“ und „red“
          in „red apple“ überein.
        </p>
        <div class="notecard note">
          <p>
            <strong>Hinweis:</strong> Eine Disjunktion ist eine weitere
            Möglichkeit, eine Auswahl von Alternativen anzugeben, aber keine
            Zeichenklasse. Disjunktionen sind keine Atome – Sie müssen eine
            <a href="/de/docs/Web/JavaScript/Guide/Regular_expressions/Groups_and_backreferences">Gruppe</a>
            verwenden, um sie in ein größeres Muster einzubinden.
            <code>[abc]</code> ist funktional gleichwertig mit
            <code>(?:a|b|c)</code>.
          </p>
        </div>
      </td>
    </tr>
  </tbody>
</table>

## Assertionen

[Assertionen](/de/docs/Web/JavaScript/Guide/Regular_expressions/Assertions) umfassen Grenzen, die den Anfang und das Ende von Eingaben, Zeilen und Wörtern kennzeichnen, sowie Lookahead- und Lookbehind-Assertionen, die den umgebenden Text prüfen.

### Grenz-Assertionen

<table class="standard-table">
  <thead>
    <tr>
      <th scope="col">Zeichen</th>
      <th scope="col">Bedeutung</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>^</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Input_boundary_assertion"><strong>Assertion für den Anfang der Eingabe:</strong></a>
          Stimmt mit dem Anfang der Eingabe überein. Wenn das
          <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/multiline"><code>multiline</code></a>-Flag (m) aktiviert ist, stimmt sie auch unmittelbar nach einem Zeilenumbruchzeichen überein. Beispielsweise stimmt <code>/^A/</code> nicht mit dem „A“ in „an A“ überein, wohl aber mit dem ersten „A“ in „An A“.
        </p>
        <div class="notecard note">
          <p>
            <strong>Hinweis:</strong> Dieses Zeichen hat eine andere Bedeutung,
            wenn es am Anfang einer
            <a
              href="/de/docs/Web/JavaScript/Guide/Regular_expressions/Character_classes"
              >Zeichenklasse</a
            > steht.
          </p>
        </div>
      </td>
    </tr>
    <tr>
      <td><code>$</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Input_boundary_assertion"><strong>Assertion für das Ende der Eingabe:</strong></a>
          Stimmt mit dem Ende der Eingabe überein. Wenn das
          <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/multiline"><code>multiline</code></a>-Flag (m) aktiviert ist, stimmt sie auch unmittelbar vor einem Zeilenumbruchzeichen überein. Beispielsweise stimmt <code>/t$/</code> nicht mit dem „t“ in „eater“ überein, wohl aber mit dem „t“ in „eat“.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\A</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Buffer_boundary_assertion"><strong>Assertion für den Anfang des Puffers:</strong></a> Stimmt mit dem Anfang der gesamten Zeichenfolge überein, unabhängig davon, ob das Flag <code>m</code> gesetzt ist.
          Nur im <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#unicode-aware_mode">Unicode-bewussten Modus</a> gültig.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\z</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Buffer_boundary_assertion"><strong>Assertion für das Ende des Puffers:</strong></a> Stimmt mit dem Ende der gesamten Zeichenfolge überein, unabhängig davon, ob das Flag <code>m</code> gesetzt ist.
          Nur im <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#unicode-aware_mode">Unicode-bewussten Modus</a> gültig.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\Z</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Buffer_boundary_assertion"><strong>Assertion für das Ende des Puffers mit optionalem Zeilenumbruch:</strong></a> Stimmt mit dem Ende der gesamten Zeichenfolge überein, lässt aber eine optionale abschließende Zeilenumbruchsequenz zu (entweder ein <a href="/de/docs/Web/JavaScript/Reference/Lexical_grammar#line_terminators">Zeilenendezeichen</a> oder eine <code>\r\n</code>-Sequenz).
          Nur im <a href="/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#unicode-aware_mode">Unicode-bewussten Modus</a> gültig.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\b</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Word_boundary_assertion"><strong>Wortgrenzen-Assertion:</strong></a>
          Stimmt mit einer Wortgrenze überein. Dies ist eine Position, an der
          auf ein Wortzeichen kein weiteres Wortzeichen folgt oder an der einem
          Wortzeichen kein weiteres Wortzeichen vorangeht, etwa zwischen einem
          Buchstaben und einem Leerzeichen oder vor dem ersten Buchstaben der
          Eingabe.
        </p>
        <p>Beispiele:</p>
        <ul>
          <li><code>/\bm/</code> stimmt mit dem „m“ in „moon“ überein.</li>
          <li>
            <code>/oo\b/</code> stimmt nicht mit „oo“ in „moon“ überein,
            weil auf „oo“ das Wortzeichen „n“ folgt.
          </li>
          <li>
            <code>/oon\b/</code> stimmt mit „oon“ in „moon“ überein, weil
            „oon“ am Ende der Zeichenfolge steht und somit kein Wortzeichen
            darauf folgt.
          </li>
          <li>
            <code>/\w\b\w/</code> kann mit nichts übereinstimmen, da auf ein
            Wortzeichen nicht zugleich ein Nichtwortzeichen und ein
            Wortzeichen folgen können.
          </li>
        </ul>
        <p>
          Informationen zum Abgleich eines Rückschrittzeichens
          (<code>[\b]</code>) finden Sie unter
          <a
            href="/de/docs/Web/JavaScript/Guide/Regular_expressions/Character_classes"
            >Zeichenklassen</a
          >.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\B</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Word_boundary_assertion"><strong>Nicht-Wortgrenzen-Assertion:</strong></a>
          Stimmt mit einer Position überein, die keine Wortgrenze ist. An dieser
          Position sind das vorhergehende und das nächste Zeichen vom gleichen
          Typ: Entweder sind beide Wortzeichen oder beide Nichtwortzeichen,
          beispielsweise zwischen zwei Buchstaben oder zwei Leerzeichen. Der
          Anfang und das Ende einer Zeichenfolge gelten als Nichtwortzeichen.
          Wie eine übereinstimmende Wortgrenze ist auch eine übereinstimmende
          Nichtwortgrenze nicht Teil des Suchergebnisses. Beispielsweise stimmt
          <code>/\Bon/</code> mit „on“ in „at noon“ und <code>/ye\B/</code>
          mit „ye“ in „possibly yesterday“ überein.
        </p>
      </td>
    </tr>
  </tbody>
</table>

### Weitere Assertionen

> [!NOTE]
> Das Zeichen `?` kann auch als Quantifizierer verwendet werden.

<table class="standard-table">
  <thead>
    <tr>
      <th scope="col">Zeichen</th>
      <th scope="col">Bedeutung</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>x(?=y)</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Lookahead_assertion"><strong>Lookahead-Assertion:</strong></a>
          Stimmt nur dann mit „x“ überein, wenn darauf „y“ folgt.
          Beispielsweise stimmt <code>/Jack(?=Sprat)/</code> nur dann mit „Jack“
          überein, wenn darauf „Sprat“ folgt.<br /><code
            >/Jack(?=Sprat|Frost)/</code
          >
          stimmt nur dann mit „Jack“ überein, wenn darauf „Sprat“ oder „Frost“
          folgt. Weder „Sprat“ noch „Frost“ ist jedoch Teil des Suchergebnisses.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>x(?!y)</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Lookahead_assertion"><strong>Negative Lookahead-Assertion:</strong></a>
          Stimmt nur dann mit „x“ überein, wenn darauf nicht „y“ folgt.
          Beispielsweise stimmt <code>/\d+(?!\.)/</code> mit einer Ziffernfolge
          überein, auf die kein Dezimalpunkt folgt. <code
            >/\d+(?!\.)/.exec("3.141")</code
          >
          stimmt mit „141“ überein, aber nicht mit „3“.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>(?&#x3C;=y)x</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Lookbehind_assertion"><strong>Lookbehind-Assertion:</strong></a>
          Stimmt nur dann mit „x“ überein, wenn „y“ davorsteht.
          Beispielsweise stimmt <code>/(?&#x3C;=Jack)Sprat/</code> nur dann mit
          „Sprat“ überein, wenn „Jack“ davorsteht.
          <code>/(?&#x3C;=Jack|Tom)Sprat/</code> stimmt nur dann mit „Sprat“
          überein, wenn „Jack“ oder „Tom“ davorsteht. Weder „Jack“ noch
          „Tom“ ist jedoch Teil des Suchergebnisses.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>(?&#x3C;!y)x</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Lookbehind_assertion"><strong>Negative Lookbehind-Assertion:</strong></a>
          Stimmt nur dann mit „x“ überein, wenn „y“ nicht davorsteht.
          Beispielsweise stimmt <code>/(?&#x3C;!-)\d+/</code> mit einer
          Ziffernfolge überein, vor der kein Minuszeichen steht.
          <code>/(?&#x3C;!-)\d+/.exec("3")</code> stimmt mit „3“ überein.
          Bei <code>/(?&#x3C;!-)\d+/.exec("-3")</code> wird keine Übereinstimmung
          gefunden, weil vor der einzigen Ziffer ein Minuszeichen steht.
        </p>
      </td>
    </tr>
  </tbody>
</table>

## Gruppen und Rückverweise

[Gruppen und Rückverweise](/de/docs/Web/JavaScript/Guide/Regular_expressions/Groups_and_backreferences) kennzeichnen Gruppen von Ausdruckszeichen.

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
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Capturing_group"><strong>Erfassungsgruppe:</strong></a>
          Stimmt mit <code><em>x</em></code> überein und speichert die
          Übereinstimmung. Beispielsweise stimmt <code>/(foo)/</code> mit „foo“
          in „foo bar“ überein und speichert es.
        </p>
        <p>
          Ein regulärer Ausdruck kann mehrere Erfassungsgruppen enthalten. In
          den Ergebnissen werden Übereinstimmungen mit Erfassungsgruppen
          üblicherweise in einem Array zurückgegeben. Dessen Elemente stehen
          in derselben Reihenfolge wie die öffnenden Klammern der
          Erfassungsgruppen. Dies ist wichtig, wenn Erfassungsgruppen
          verschachtelt sind. Auf die Übereinstimmungen wird über den Index der
          Ergebniselemente (<code
            >[1], …, [n]</code
          >) oder über die Eigenschaften des vordefinierten <code>RegExp</code>-Objekts
          (<code>$1, …, $9</code>) zugegriffen.
        </p>
        <p>
          Erfassungsgruppen verursachen einen gewissen Performance-Aufwand.
          Wenn Sie die übereinstimmende Teilzeichenfolge nicht später abrufen
          müssen, sollten Sie nicht erfassende Klammern bevorzugen (siehe unten).
        </p>
        <p>
          <code
            ><a
              href="/de/docs/Web/JavaScript/Reference/Global_Objects/String/match"
              >String.prototype.match()</a
            ></code
          >
          gibt keine Gruppen zurück, wenn das Flag <code>/.../g</code> gesetzt
          ist. Sie können jedoch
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
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group"><strong>Benannte Erfassungsgruppe:</strong></a>
          Stimmt mit „x“ überein und speichert die Übereinstimmung unter dem
          mit <code>&#x3C;Name></code> angegebenen Namen in der Eigenschaft
          <code>groups</code> der zurückgegebenen Übereinstimmungen. Die
          spitzen Klammern (<code>&#x3C;</code> und <code>></code>) sind für den
          Gruppennamen erforderlich.
        </p>
        <p>
          Um beispielsweise die Ortsvorwahl aus einer US-amerikanischen
          Telefonnummer zu extrahieren, könnten Sie
          <code>/\((?&#x3C;area>\d\d\d)\)/</code> verwenden. Die ermittelte
          Nummer wäre dann unter <code>matches.groups.area</code> verfügbar.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>(?:<em>x</em>)</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Non-capturing_group"><strong>Nicht erfassende Gruppe:</strong></a>
          Stimmt mit „x“ überein, speichert die Übereinstimmung aber nicht.
          Die übereinstimmende Teilzeichenfolge kann weder über die Elemente
          des Ergebnis-Arrays (<code>[1], …, [n]</code>) noch über die
          Eigenschaften des vordefinierten <code>RegExp</code>-Objekts
          (<code>$1, …, $9</code>) abgerufen werden.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>(?<em>flags</em>:<em>x</em>)</code>, <code>(?<em>flags</em>-<em>flags</em>:<em>x</em>)</code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Modifier"><strong>Modifikator:</strong></a>
          Aktiviert oder deaktiviert die angegebenen Flags nur für das
          eingeschlossene Muster. In einem Modifikator können nur die Flags
          <code>i</code>, <code>m</code> und <code>s</code> verwendet werden.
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
          Dabei ist „n“ eine positive ganze Zahl. Stimmt mit derselben
          Teilzeichenfolge überein, die von der n-ten Erfassungsgruppe im
          regulären Ausdruck erfasst wurde (gezählt anhand der öffnenden
          Klammern). Beispielsweise stimmt <code>/apple(,)\sorange\1/</code>
          mit „apple, orange,“ in „apple, orange, cherry, peach“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\k&#x3C;Name></code></td>
      <td>
        <p>
          <a href="/de/docs/Web/JavaScript/Reference/Regular_expressions/Named_backreference"><strong>Benannter Rückverweis:</strong></a>
          Ein Rückverweis auf die letzte Teilzeichenfolge, die mit der durch
          <code>&#x3C;Name></code> angegebenen <strong>benannten
          Erfassungsgruppe</strong> übereinstimmt.
        </p>
        <p>
          Beispielsweise stimmt
          <code>/(?&#x3C;title>\w+), yes \k&#x3C;title>/</code> mit „Sir,
          yes Sir“ in „Do you copy? Sir, yes Sir!“ überein.
        </p>
        <div class="notecard note">
          <p>
            <strong>Hinweis:</strong> <code>\k</code> wird hier wörtlich
            verwendet, um den Anfang eines Rückverweises auf eine benannte
            Erfassungsgruppe anzuzeigen.
          </p>
        </div>
      </td>
    </tr>
  </tbody>
</table>

## Quantifizierer

[Quantifizierer](/de/docs/Web/JavaScript/Guide/Regular_expressions/Quantifiers) geben an, wie oft Zeichen oder Ausdrücke übereinstimmen sollen.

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
          Stimmt mit dem vorangehenden Element „x“ 0-mal oder öfter überein.
          Beispielsweise stimmt <code>/bo*/</code> mit „boooo“ in „A ghost
          booooed“ und „b“ in „A bird warbled“ überein, findet aber in „A
          goat grunted“ keine Übereinstimmung.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code><em>x</em>+</code>
      </td>
      <td>
        <p>
          Stimmt mit dem vorangehenden Element „x“ 1-mal oder öfter überein.
          Entspricht <code>{1,}</code>. Beispielsweise stimmt <code>/a+/</code>
          mit dem „a“ in „candy“ und allen „a“ in „caaaaaaandy“ überein.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code><em>x</em>?</code>
      </td>
      <td>
        <p>
          Stimmt mit dem vorangehenden Element „x“ 0- oder 1-mal überein.
          Beispielsweise stimmt <code>/e?le?/</code> mit „el“ in „angel“
          und „le“ in „angle.“ überein.
        </p>
        <p>
          Wenn es unmittelbar nach einem der Quantifizierer <code>*</code>,
          <code>+</code>, <code>?</code> oder <code>{}</code> verwendet wird,
          macht es den Quantifizierer nicht-gierig: Er stimmt dann so selten
          wie möglich überein. Standardmäßig ist ein Quantifizierer hingegen
          gierig und stimmt so oft wie möglich überein.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code><em>x</em>{<em>n</em>}</code>
      </td>
      <td>
        <p>
          Wenn „n“ eine nichtnegative ganze Zahl ist, stimmt der Ausdruck
          mit genau „n“ Vorkommen des vorangehenden Elements „x“ überein.
          Beispielsweise stimmt <code>/a{2}/</code> nicht mit dem „a“ in
          „candy“ überein, wohl aber mit beiden „a“ in „caandy“ und den
          ersten beiden „a“ in „caaandy“.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code><em>x</em>{<em>n</em>,}</code>
      </td>
      <td>
        <p>
          Wenn „n“ eine nichtnegative ganze Zahl ist, stimmt der Ausdruck
          mit mindestens „n“ Vorkommen des vorangehenden Elements „x“
          überein. Beispielsweise stimmt <code>/a{2,}/</code> nicht mit dem
          „a“ in „candy“ überein, wohl aber mit allen „a“ in „caandy“
          und „caaaaaaandy“.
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
          Wenn „n“ und „m“ nichtnegative ganze Zahlen sind und
          <code>m >= n</code> gilt, stimmt der Ausdruck mit mindestens „n“
          und höchstens „m“ Vorkommen des vorangehenden Elements „x“
          überein. Beispielsweise findet <code>/a{1,3}/</code> in „cndy“
          keine Übereinstimmung, stimmt aber mit dem „a“ in „candy“, den
          beiden „a“ in „caandy“ und den ersten drei „a“ in
          „caaaaaaandy“ überein. Beachten Sie, dass die Übereinstimmung in
          „caaaaaaandy“ „aaa“ lautet, obwohl die ursprüngliche Zeichenfolge
          weitere „a“ enthält.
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
          Quantifizierer wie <code>*</code> und <code>+</code> sind
          standardmäßig „gierig“: Sie versuchen, so oft wie möglich
          übereinzustimmen. Das Zeichen <code>?</code> nach dem Quantifizierer
          macht diesen „nicht-gierig“: Er hört auf, sobald er die
          Mindestanzahl an Übereinstimmungen gefunden hat. Bei einer
          Zeichenfolge wie „some &#x3C;foo> &#x3C;bar>
          new &#x3C;/bar> &#x3C;/foo> thing“ gilt beispielsweise:
        </p>
        <ul>
          <li>
            <code>/&#x3C;.*>/</code> stimmt mit „&#x3C;foo> &#x3C;bar> new
            &#x3C;/bar> &#x3C;/foo>“ überein.
          </li>
          <li><code>/&#x3C;.*?>/</code> stimmt mit „&#x3C;foo>“ überein.</li>
        </ul>
        <div class="notecard note">
          <p>
            <strong>Hinweis:</strong> Ein <code>?</code> nach <code>{n}</code>
            ist syntaktisch gültig, aber praktisch nutzlos. Da
            <code>{n}</code> immer genau n-mal übereinstimmt, verhält sich
            <code>x{n}?</code> genauso wie <code>x{n}</code>.
          </p>
        </div>
      </td>
    </tr>
  </tbody>
</table>
