---
title: String.prototype.normalize()
short-title: normalize()
slug: Web/JavaScript/Reference/Global_Objects/String/normalize
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die Methode **`normalize()`** von {{jsxref("String")}}-Werten gibt die Unicode-Normalisierungsform dieses Strings zurück.

{{InteractiveExample("JavaScript Demo: String.prototype.normalize()", "taller")}}

```js interactive-example
const name1 = "\u0041\u006d\u00e9\u006c\u0069\u0065";
const name2 = "\u0041\u006d\u0065\u0301\u006c\u0069\u0065";

console.log(`${name1}, ${name2}`);
// Expected output: "Amélie, Amélie"
console.log(name1 === name2);
// Expected output: false
console.log(name1.length === name2.length);
// Expected output: false

const name1NFC = name1.normalize("NFC");
const name2NFC = name2.normalize("NFC");

console.log(`${name1NFC}, ${name2NFC}`);
// Expected output: "Amélie, Amélie"
console.log(name1NFC === name2NFC);
// Expected output: true
console.log(name1NFC.length === name2NFC.length);
// Expected output: true
```

## Syntax

```js-nolint
normalize()
normalize(form)
```

### Parameter

- `form` {{optional_inline}}
  - : Einer der Werte `"NFC"`, `"NFD"`, `"NFKC"` oder `"NFKD"`, der die Unicode-Normalisierungsform angibt. Wird der Parameter weggelassen oder ist er {{jsxref("undefined")}}, wird `"NFC"` verwendet.

    Die Werte haben folgende Bedeutung:
    - `"NFC"`
      - : Kanonische Zerlegung, gefolgt von kanonischer Zusammensetzung.
    - `"NFD"`
      - : Kanonische Zerlegung.
    - `"NFKC"`
      - : Kompatibilitätszerlegung, gefolgt von kanonischer Zusammensetzung.
    - `"NFKD"`
      - : Kompatibilitätszerlegung.

### Rückgabewert

Ein String, der die Unicode-Normalisierungsform des angegebenen Strings enthält.

### Ausnahmen

- {{jsxref("RangeError")}}
  - : Wird ausgelöst, wenn `form` keiner der oben genannten Werte ist.

## Beschreibung

Unicode weist jedem Zeichen einen eindeutigen numerischen Wert zu, den sogenannten _Codepunkt_. Der Codepunkt für `"A"` lautet beispielsweise U+0041. Manchmal können jedoch mehrere Codepunkte oder Folgen von Codepunkten dasselbe abstrakte Zeichen darstellen. Das Zeichen `"ñ"` kann beispielsweise auf zwei Arten dargestellt werden:

- Durch den einzelnen Codepunkt U+00F1.
- Durch den Codepunkt für `"n"` (U+006E), gefolgt vom Codepunkt für die kombinierende Tilde (U+0303).

```js
const string1 = "\u00F1";
const string2 = "\u006E\u0303";

console.log(string1); // ñ
console.log(string2); // ñ
```

Da sich die Codepunkte unterscheiden, werden die Strings bei einem Vergleich jedoch nicht als gleich behandelt. Und da die Anzahl der Codepunkte in den beiden Varianten unterschiedlich ist, haben sie sogar unterschiedliche Längen.

```js
const string1 = "\u00F1"; // ñ
const string2 = "\u006E\u0303"; // ñ

console.log(string1 === string2); // false
console.log(string1.length); // 1
console.log(string2.length); // 2
```

Die Methode `normalize()` hilft, dieses Problem zu lösen: Sie wandelt einen String in eine normalisierte Form um, die für alle Folgen von Codepunkten gleich ist, die dieselben Zeichen darstellen. Es gibt zwei Hauptformen der Normalisierung: Eine basiert auf **kanonischer Äquivalenz**, die andere auf **Kompatibilität**.

### Normalisierung nach kanonischer Äquivalenz

In Unicode sind zwei Folgen von Codepunkten kanonisch äquivalent, wenn sie dieselben abstrakten Zeichen darstellen und stets dasselbe visuelle Erscheinungsbild und Verhalten haben sollten. Beispielsweise sollten sie immer auf dieselbe Weise sortiert werden.

Sie können `normalize()` mit dem Argument `"NFD"` oder `"NFC"` verwenden, um eine Form des Strings zu erzeugen, die für alle kanonisch äquivalenten Strings gleich ist. Im folgenden Beispiel normalisieren wir zwei Darstellungen des Zeichens `"ñ"`:

```js
let string1 = "\u00F1"; // ñ
let string2 = "\u006E\u0303"; // ñ

string1 = string1.normalize("NFD");
string2 = string2.normalize("NFD");

console.log(string1 === string2); // true
console.log(string1.length); // 2
console.log(string2.length); // 2
```

#### Zusammengesetzte und zerlegte Formen

Beachten Sie, dass die Länge der mit `"NFD"` normalisierten Form `2` beträgt. Der Grund dafür ist, dass `"NFD"` die **zerlegte** Variante der kanonischen Form liefert, bei der einzelne Codepunkte in mehrere kombinierbare Codepunkte aufgeteilt werden. Die zerlegte kanonische Form von `"ñ"` ist `"\u006E\u0303"`.

Mit `"NFC"` erhalten Sie die **zusammengesetzte** kanonische Form, bei der mehrere Codepunkte nach Möglichkeit durch einzelne Codepunkte ersetzt werden. Die zusammengesetzte kanonische Form von `"ñ"` ist `"\u00F1"`:

```js
let string1 = "\u00F1"; // ñ
let string2 = "\u006E\u0303"; // ñ

string1 = string1.normalize("NFC");
string2 = string2.normalize("NFC");

console.log(string1 === string2); // true
console.log(string1.length); // 1
console.log(string2.length); // 1
console.log(string2.codePointAt(0).toString(16)); // f1
```

### Kompatibilitätsnormalisierung

In Unicode sind zwei Folgen von Codepunkten kompatibel, wenn sie dieselben abstrakten Zeichen darstellen und in manchen Anwendungen – aber nicht unbedingt in allen – gleich behandelt werden sollten.

Alle kanonisch äquivalenten Folgen sind auch kompatibel, aber nicht umgekehrt.

Beispiele:

- Der Codepunkt U+FB00 steht für die {{Glossary("Ligature", "Ligatur")}} `"ﬀ"`. Sie ist mit zwei aufeinanderfolgenden U+0066-Codepunkten (`"ff"`) kompatibel.
- Der Codepunkt U+24B9 steht für das Symbol `"Ⓓ"`. Es ist mit dem Codepunkt U+0044 (`"D"`) kompatibel.

In mancher Hinsicht, etwa bei der Sortierung, sollten sie als gleichwertig behandelt werden, in anderer Hinsicht, etwa beim visuellen Erscheinungsbild, jedoch nicht. Daher sind sie nicht kanonisch äquivalent.

Sie können `normalize()` mit dem Argument `"NFKD"` oder `"NFKC"` verwenden, um eine Form des Strings zu erzeugen, die für alle kompatiblen Strings gleich ist:

```js
let string1 = "\uFB00";
let string2 = "\u0066\u0066";

console.log(string1); // ﬀ
console.log(string2); // ff
console.log(string1 === string2); // false
console.log(string1.length); // 1
console.log(string2.length); // 2

string1 = string1.normalize("NFKD");
string2 = string2.normalize("NFKD");

console.log(string1); // ff <- visual appearance changed
console.log(string2); // ff
console.log(string1 === string2); // true
console.log(string1.length); // 2
console.log(string2.length); // 2
```

Bei der Kompatibilitätsnormalisierung ist es wichtig zu berücksichtigen, wofür Sie die Strings verwenden möchten, da die normalisierte Form nicht für alle Anwendungen geeignet sein muss. Im obigen Beispiel ist die Normalisierung für die Suche geeignet, weil ein Benutzer den String dadurch über eine Suche nach `"f"` finden kann. Für die Anzeige ist sie möglicherweise nicht geeignet, weil sich die visuelle Darstellung unterscheidet.

Wie bei der kanonischen Normalisierung können Sie eine zerlegte oder zusammengesetzte kompatible Form anfordern, indem Sie `"NFKD"` beziehungsweise `"NFKC"` übergeben.

## Beispiele

### normalize() verwenden

```js
// Initial string

// U+1E9B: LATIN SMALL LETTER LONG S WITH DOT ABOVE
// U+0323: COMBINING DOT BELOW
const str = "\u1E9B\u0323";

// Canonically-composed form (NFC)

// U+1E9B: LATIN SMALL LETTER LONG S WITH DOT ABOVE
// U+0323: COMBINING DOT BELOW
str.normalize("NFC"); // '\u1E9B\u0323'
str.normalize(); // same as above

// Canonically-decomposed form (NFD)

// U+017F: LATIN SMALL LETTER LONG S
// U+0323: COMBINING DOT BELOW
// U+0307: COMBINING DOT ABOVE
str.normalize("NFD"); // '\u017F\u0323\u0307'

// Compatibly-composed (NFKC)

// U+1E69: LATIN SMALL LETTER S WITH DOT BELOW AND DOT ABOVE
str.normalize("NFKC"); // '\u1E69'

// Compatibly-decomposed (NFKD)

// U+0073: LATIN SMALL LETTER S
// U+0323: COMBINING DOT BELOW
// U+0307: COMBINING DOT ABOVE
str.normalize("NFKD"); // '\u0073\u0323\u0307'
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Unicode Standard Annex #15, Unicode-Normalisierungsformen](https://www.unicode.org/reports/tr15/)
- [Unicode-Äquivalenz](https://en.wikipedia.org/wiki/Unicode_equivalence) auf Wikipedia
