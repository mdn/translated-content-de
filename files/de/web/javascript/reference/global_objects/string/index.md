---
title: String
slug: Web/JavaScript/Reference/Global_Objects/String
l10n:
  sourceCommit: 199cd27836629da8adca0fc32d10aefc2ec3ccab
---

Das **`String`**-Objekt wird verwendet, um eine Zeichenfolge darzustellen und zu bearbeiten.

## Beschreibung

Strings eignen sich zum Speichern von Daten, die sich als Text darstellen lassen. Zu den häufigsten Operationen mit Strings gehören das Prüfen ihrer {{jsxref("String/length", "length")}}, das Erstellen und Verketten mithilfe der [String-Operatoren `+` und `+=`](/de/docs/Web/JavaScript/Guide/Expressions_and_operators#string_operators), das Suchen nach Teilstrings mit der Methode {{jsxref("String/indexOf", "indexOf()")}} sowie das Extrahieren von Teilstrings mit der Methode {{jsxref("String/substring", "substring()")}}.

### Strings erstellen

Strings können als primitive Werte aus String-Literalen oder mithilfe des Konstruktors {{jsxref("String/String", "String()")}} als Objekte erstellt werden:

```js-nolint
const string1 = "A string primitive";
const string2 = 'Also a string primitive';
const string3 = `Yet another string primitive`;
```

```js
const string4 = new String("A String object");
```

Primitive String-Werte und String-Objekte haben viele gemeinsame Verhaltensweisen, unterscheiden sich aber auch in wichtigen Punkten. Siehe unten „[Primitive String-Werte und String-Objekte](#primitive_string-werte_und_string-objekte)“.

String-Literale können mit einfachen oder doppelten Anführungszeichen angegeben werden, die gleich behandelt werden, oder mit dem Backtick-Zeichen <kbd>`</kbd>. Die letzte Form bezeichnet ein [Template-Literal](/de/docs/Web/JavaScript/Reference/Template_literals), in das Sie Ausdrücke einfügen können. Weitere Informationen zur Syntax von String-Literalen finden Sie unter [Lexikalische Grammatik](/de/docs/Web/JavaScript/Reference/Lexical_grammar#string_literals).

### Auf Zeichen zugreifen

Es gibt zwei Möglichkeiten, auf ein einzelnes Zeichen in einem String zuzugreifen. Die erste ist die Methode {{jsxref("String/charAt", "charAt()")}}:

```js
"cat".charAt(1); // gives value "a"
```

Die andere Möglichkeit besteht darin, den String als arrayähnliches Objekt zu behandeln, bei dem einzelne Zeichen einem numerischen Index entsprechen:

```js
"cat"[1]; // gives value "a"
```

Wenn Sie für den Zeichenzugriff die Klammernotation verwenden, können Sie diese Eigenschaften weder löschen noch ihnen einen Wert zuweisen. Die betreffenden Eigenschaften sind weder beschreibbar noch konfigurierbar. (Weitere Informationen finden Sie unter {{jsxref("Object.defineProperty()")}}.)

### Strings vergleichen

Verwenden Sie die [Kleiner-als- und Größer-als-Operatoren](/de/docs/Web/JavaScript/Reference/Operators), um Strings zu vergleichen:

```js
const a = "a";
const b = "b";
if (a < b) {
  // true
  console.log(`${a} is less than ${b}`);
} else if (a > b) {
  console.log(`${a} is greater than ${b}`);
} else {
  console.log(`${a} and ${b} are equal.`);
}
```

Beachten Sie, dass alle Vergleichsoperatoren, einschließlich [`===`](/de/docs/Web/JavaScript/Reference/Operators/Strict_equality) und [`==`](/de/docs/Web/JavaScript/Reference/Operators/Equality), Strings unter Berücksichtigung der Groß- und Kleinschreibung vergleichen. Eine gängige Methode für einen Vergleich ohne Berücksichtigung der Groß- und Kleinschreibung besteht darin, beide Strings vor dem Vergleich in dieselbe Schreibweise (Groß- oder Kleinbuchstaben) umzuwandeln.

```js
function areEqualCaseInsensitive(str1, str2) {
  return str1.toUpperCase() === str2.toUpperCase();
}
```

Ob Sie dafür [`toUpperCase()`](/de/docs/Web/JavaScript/Reference/Global_Objects/String/toUpperCase) oder [`toLowerCase()`](/de/docs/Web/JavaScript/Reference/Global_Objects/String/toLowerCase) verwenden, ist weitgehend beliebig. Keine der beiden Methoden ist jedoch vollständig zuverlässig, wenn Zeichen außerhalb des lateinischen Alphabets berücksichtigt werden. Beispielsweise werden sowohl der deutsche Kleinbuchstabe `ß` als auch `ss` durch `toUpperCase()` in `SS` umgewandelt. Der türkische Buchstabe `ı` würde dagegen von `toLowerCase()` fälschlicherweise als ungleich `I` bewertet, sofern nicht ausdrücklich [`toLocaleLowerCase("tr")`](/de/docs/Web/JavaScript/Reference/Global_Objects/String/toLocaleLowerCase) verwendet wird.

```js
const areEqualInUpperCase = (str1, str2) =>
  str1.toUpperCase() === str2.toUpperCase();
const areEqualInLowerCase = (str1, str2) =>
  str1.toLowerCase() === str2.toLowerCase();

areEqualInUpperCase("ß", "ss"); // true; should be false
areEqualInLowerCase("ı", "I"); // false; should be true
```

Eine gebietsschemabewusste und zuverlässige Lösung zum Prüfen auf Gleichheit ohne Berücksichtigung der Groß- und Kleinschreibung ist die API {{jsxref("Intl.Collator")}} oder die Methode [`localeCompare()`](/de/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare) des Strings. Beide haben dieselbe Schnittstelle. Setzen Sie dabei die Option [`sensitivity`](/de/docs/Web/JavaScript/Reference/Global_Objects/Intl/Collator/Collator#sensitivity) auf `"accent"` oder `"base"`.

```js
const areEqual = (str1, str2, locale = "en-US") =>
  str1.localeCompare(str2, locale, { sensitivity: "accent" }) === 0;

areEqual("ß", "ss", "de"); // false
areEqual("ı", "I", "tr"); // true
```

Die Methode `localeCompare()` ermöglicht String-Vergleiche ähnlich wie `strcmp()` und erlaubt es, Strings gebietsschemabewusst zu sortieren.

### Primitive String-Werte und String-Objekte

Beachten Sie, dass JavaScript zwischen `String`-Objekten und {{Glossary("Primitive", "primitiven String-Werten")}} unterscheidet. (Dasselbe gilt für {{jsxref("Boolean")}} und {{jsxref("Number", "Numbers")}}.)

String-Literale (mit doppelten oder einfachen Anführungszeichen) und Strings, die von `String`-Aufrufen ohne Verwendung als Konstruktor zurückgegeben werden (also ohne das Schlüsselwort {{jsxref("new")}}), sind primitive Strings. Wenn eine Methode auf einem primitiven String aufgerufen oder eine Eigenschaft abgefragt wird, umhüllt JavaScript den primitiven String-Wert automatisch und führt den Methodenaufruf beziehungsweise die Eigenschaftsabfrage stattdessen auf dem Wrapper-Objekt aus.

```js
const strPrim = "foo"; // A literal is a string primitive
const strPrim2 = String(1); // Coerced into the string primitive "1"
const strPrim3 = String(true); // Coerced into the string primitive "true"
const strObj = new String(strPrim); // String with new returns a string wrapper object.

console.log(typeof strPrim); // "string"
console.log(typeof strPrim2); // "string"
console.log(typeof strPrim3); // "string"
console.log(typeof strObj); // "object"
```

> [!WARNING]
> Sie sollten `String` nur selten als Konstruktor verwenden.

Primitive String-Werte und `String`-Objekte liefern auch bei Verwendung von {{jsxref("Global_Objects/eval", "eval()")}} unterschiedliche Ergebnisse. An `eval` übergebene primitive Strings werden als Quellcode behandelt; `String`-Objekte werden wie andere Objekte behandelt und als Objekt zurückgegeben. Zum Beispiel:

```js
const s1 = "2 + 2"; // creates a string primitive
const s2 = new String("2 + 2"); // creates a String object
console.log(eval(s1)); // returns the number 4
console.log(eval(s2)); // returns the string "2 + 2"
```

Aus diesen Gründen kann Code fehlschlagen, wenn er auf `String`-Objekte trifft, obwohl er einen primitiven String erwartet. Im Allgemeinen müssen sich Entwickler jedoch nicht um diesen Unterschied kümmern.

Ein `String`-Objekt kann mit der Methode {{jsxref("String/valueOf", "valueOf()")}} jederzeit in den entsprechenden primitiven Wert umgewandelt werden.

```js
console.log(eval(s2.valueOf())); // returns the number 4
```

### Umwandlung in Strings

Viele integrierte Operationen, die Strings erwarten, wandeln ihre Argumente zunächst in Strings um. Das ist ein wesentlicher Grund dafür, dass sich `String`-Objekte ähnlich wie primitive String-Werte verhalten. [Die Operation](https://tc39.es/ecma262/multipage/abstract-operations.html#sec-tostring) lässt sich wie folgt zusammenfassen:

- Strings werden unverändert zurückgegeben.
- [`undefined`](/de/docs/Web/JavaScript/Reference/Global_Objects/undefined) wird zu `"undefined"`.
- [`null`](/de/docs/Web/JavaScript/Reference/Operators/null) wird zu `"null"`.
- `true` wird zu `"true"`; `false` wird zu `"false"`.
- Zahlen werden mit demselben Algorithmus wie bei [`toString(10)`](/de/docs/Web/JavaScript/Reference/Global_Objects/Number/toString) umgewandelt.
- [BigInts](/de/docs/Web/JavaScript/Reference/Global_Objects/BigInt) werden mit demselben Algorithmus wie bei [`toString(10)`](/de/docs/Web/JavaScript/Reference/Global_Objects/BigInt/toString) umgewandelt.
- [Symbols](/de/docs/Web/JavaScript/Reference/Global_Objects/Symbol) lösen einen {{jsxref("TypeError")}} aus.
- Objekte werden zuerst [in einen primitiven Wert umgewandelt](/de/docs/Web/JavaScript/Guide/Data_structures#primitive_coercion), indem ihre Methoden [`[Symbol.toPrimitive]()`](/de/docs/Web/JavaScript/Reference/Global_Objects/Symbol/toPrimitive) (mit `"string"` als Hinweis), `toString()` und `valueOf()` in dieser Reihenfolge aufgerufen werden. Der resultierende primitive Wert wird anschließend in einen String umgewandelt.

In JavaScript gibt es mehrere Möglichkeiten, nahezu denselben Effekt zu erzielen.

- [Template-Literal](/de/docs/Web/JavaScript/Reference/Template_literals): `` `${x}` `` führt für den eingebetteten Ausdruck genau die oben beschriebenen Schritte zur Umwandlung in einen String aus.
- Die Funktion [`String()`](/de/docs/Web/JavaScript/Reference/Global_Objects/String/String): `String(x)` verwendet denselben Algorithmus, um `x` umzuwandeln. Anders als oben beschrieben lösen [Symbols](/de/docs/Web/JavaScript/Reference/Global_Objects/Symbol) dabei jedoch keinen {{jsxref("TypeError")}} aus. Stattdessen wird `"Symbol(description)"` zurückgegeben, wobei `description` die [Beschreibung](/de/docs/Web/JavaScript/Reference/Global_Objects/Symbol/description) des Symbols ist.
- Verwendung des [`+`-Operators](/de/docs/Web/JavaScript/Reference/Operators/Addition): `"" + x` wandelt seinen Operanden in einen _primitiven Wert_ statt in einen _String_ um und verhält sich bei manchen Objekten völlig anders als die normale Umwandlung in einen String. Weitere Informationen finden Sie auf der [Referenzseite](/de/docs/Web/JavaScript/Reference/Operators/Addition).

Je nach Anwendungsfall können Sie `` `${x}` `` verwenden (um das Verhalten integrierter Operationen nachzubilden) oder `String(x)` (um Symbol-Werte ohne Fehler zu verarbeiten). `"" + x` sollten Sie nicht verwenden.

### UTF-16-Zeichen, Unicode-Codepunkte und Graphemcluster

Strings werden grundsätzlich als Folgen von [UTF-16-Codeeinheiten](https://en.wikipedia.org/wiki/UTF-16) dargestellt. Bei der UTF-16-Kodierung ist jede Codeeinheit genau 16 Bit lang. Damit können höchstens 2<sup>16</sup>, also 65536, verschiedene Zeichen durch jeweils eine einzelne UTF-16-Codeeinheit dargestellt werden. Dieser Zeichenbereich wird als [Basic Multilingual Plane (BMP)](<https://en.wikipedia.org/wiki/Plane_(Unicode)#Basic_Multilingual_Plane>) bezeichnet und umfasst die gebräuchlichsten Zeichen, darunter die des lateinischen, griechischen und kyrillischen Alphabets sowie viele ostasiatische Zeichen. Jede Codeeinheit kann in einem String durch `\u` gefolgt von genau vier Hexadezimalziffern geschrieben werden.

Der gesamte Unicode-Zeichenbestand ist jedoch sehr viel größer als 65536 Zeichen. Die zusätzlichen Zeichen werden in UTF-16 als _Surrogatpaare_ gespeichert: Paare von 16-Bit-Codeeinheiten, die gemeinsam ein einzelnes Zeichen darstellen. Um Mehrdeutigkeiten zu vermeiden, müssen beide Teile des Paars im Bereich von `0xD800` bis `0xDFFF` liegen; diese Codeeinheiten werden nicht zur Kodierung von Zeichen verwendet, die nur eine Codeeinheit benötigen. (Genauer gesagt liegen führende Surrogate, auch High-Surrogate-Codeeinheiten genannt, einschließlich der Grenzwerte zwischen `0xD800` und `0xDBFF`. Nachfolgende Surrogate, auch Low-Surrogate-Codeeinheiten genannt, liegen einschließlich der Grenzwerte zwischen `0xDC00` und `0xDFFF`.) Jedes Unicode-Zeichen, das aus einer oder zwei UTF-16-Codeeinheiten besteht, wird auch als _Unicode-Codepunkt_ bezeichnet. Jeder Unicode-Codepunkt kann in einem String als `\u{xxxxxx}` geschrieben werden, wobei `xxxxxx` für 1 bis 6 Hexadezimalziffern steht.

Ein „isoliertes Surrogat“ ist eine 16-Bit-Codeeinheit, auf die eine der folgenden Beschreibungen zutrifft:

- Sie liegt einschließlich der Grenzwerte im Bereich `0xD800`–`0xDBFF` (ist also ein führendes Surrogat), ist jedoch die letzte Codeeinheit im String, oder die nächste Codeeinheit ist kein nachfolgendes Surrogat.
- Sie liegt einschließlich der Grenzwerte im Bereich `0xDC00`–`0xDFFF` (ist also ein nachfolgendes Surrogat), ist jedoch die erste Codeeinheit im String, oder die vorherige Codeeinheit ist kein führendes Surrogat.

Isolierte Surrogate stellen kein Unicode-Zeichen dar. Obwohl die meisten integrierten JavaScript-Methoden sie korrekt verarbeiten, da sie auf UTF-16-Codeeinheiten basieren, sind isolierte Surrogate bei der Interaktion mit anderen Systemen häufig keine gültigen Werte. Beispielsweise löst [`encodeURI()`](/de/docs/Web/JavaScript/Reference/Global_Objects/encodeURI) bei isolierten Surrogaten einen {{jsxref("URIError")}} aus, da die URI-Kodierung UTF-8 verwendet und UTF-8 keine Kodierung für isolierte Surrogate bietet. Strings ohne isolierte Surrogate werden als _wohlgeformte_ Strings bezeichnet und können sicher mit Funktionen verwendet werden, die nicht mit UTF-16 arbeiten (etwa `encodeURI()` oder [`TextEncoder`](/de/docs/Web/API/TextEncoder)). Mit der Methode {{jsxref("String/isWellFormed", "isWellFormed()")}} können Sie prüfen, ob ein String wohlgeformt ist. Mit der Methode {{jsxref("String/toWellFormed", "toWellFormed()")}} können Sie isolierte Surrogate ersetzen.

Neben einzelnen Unicode-Zeichen gibt es bestimmte Folgen von Unicode-Zeichen, die als eine visuelle Einheit behandelt werden sollten. Diese werden als _Graphemcluster_ bezeichnet. Der häufigste Fall sind Emojis: Viele Emojis mit unterschiedlichen Varianten bestehen tatsächlich aus mehreren Emojis, die üblicherweise durch das Zeichen \<ZWJ> (`U+200D`) verbunden sind.

Achten Sie darauf, auf welcher Zeichenebene Sie iterieren. Beispielsweise teilt [`split("")`](/de/docs/Web/JavaScript/Reference/Global_Objects/String/split) einen String nach UTF-16-Codeeinheiten auf und trennt dabei Surrogatpaare. Auch String-Indizes beziehen sich jeweils auf eine UTF-16-Codeeinheit. Dagegen iteriert [`[Symbol.iterator]()`](/de/docs/Web/JavaScript/Reference/Global_Objects/String/Symbol.iterator) über Unicode-Codepunkte. Für die Iteration über Graphemcluster ist eigener Code erforderlich.

```js
"😄".split(""); // ['\ud83d', '\ude04']; splits into two lone surrogates

// "Backhand Index Pointing Right: Dark Skin Tone"
[..."👉🏿"]; // ['👉', '🏿']
// splits into the basic "Backhand Index Pointing Right" emoji and
// the "Dark skin tone" emoji

// "Family: Man, Boy"
[..."👨‍👦"]; // [ '👨', '‍', '👦' ]
// splits into the "Man" and "Boy" emoji, joined by a ZWJ

// The United Nations flag
[..."🇺🇳"]; // [ '🇺', '🇳' ]
// splits into two "region indicator" letters "U" and "N".
// All flag emojis are formed by joining two region indicator letters
```

### Das String.prototype-Objekt

Aus Gründen der Abwärtskompatibilität ist `String.prototype` ein `String`-Objekt, das den Wert `""` umhüllt. Seine Eigenschaft {{jsxref("String/length", "length")}} hat den Wert `0`.

```js
console.log(String.prototype.valueOf()); // "" (expected to throw error)
console.log(String(String.prototype)); // "" (expected [object Object] for plain objects)
console.log(String.prototype.length); // 0
```

## Konstruktor

- {{jsxref("String/String", "String()")}}
  - : Erstellt `String`-Objekte. Beim Aufruf als Funktion gibt der Konstruktor primitive Werte vom Typ String zurück.

## Statische Methoden

- {{jsxref("String.fromCharCode()")}}
  - : Gibt einen String zurück, der aus der angegebenen Folge von Unicode-Werten erstellt wurde.
- {{jsxref("String.fromCodePoint()")}}
  - : Gibt einen String zurück, der aus der angegebenen Folge von Codepunkten erstellt wurde.
- {{jsxref("String.raw()")}}
  - : Gibt einen String zurück, der aus einem rohen Template-String erstellt wurde.

## Instanzeigenschaften

Diese Eigenschaften sind auf `String.prototype` definiert und werden von allen `String`-Instanzen gemeinsam genutzt.

- {{jsxref("Object/constructor", "String.prototype.constructor")}}
  - : Die Konstruktorfunktion, die das Instanzobjekt erstellt hat. Bei `String`-Instanzen ist der Anfangswert der Konstruktor {{jsxref("String/String", "String")}}.

Diese Eigenschaften sind eigene Eigenschaften jeder `String`-Instanz.

- {{jsxref("String/length", "length")}}
  - : Gibt die `length` des Strings an. Schreibgeschützt.

## Instanzmethoden

- {{jsxref("String.prototype.at()")}}
  - : Gibt das Zeichen (genau eine UTF-16-Codeeinheit) am angegebenen `index` zurück. Akzeptiert negative Ganzzahlen, die vom letzten Zeichen des Strings aus rückwärts zählen.
- {{jsxref("String.prototype.charAt()")}}
  - : Gibt das Zeichen (genau eine UTF-16-Codeeinheit) am angegebenen `index` zurück.
- {{jsxref("String.prototype.charCodeAt()")}}
  - : Gibt eine Zahl zurück, die dem Wert der UTF-16-Codeeinheit am angegebenen `index` entspricht.
- {{jsxref("String.prototype.codePointAt()")}}
  - : Gibt eine nicht negative Ganzzahl zurück, die dem Wert des UTF-16-kodierten Codepunkts entspricht, der an der angegebenen Position `pos` beginnt.
- {{jsxref("String.prototype.concat()")}}
  - : Verknüpft den Text von zwei oder mehr Strings und gibt einen neuen String zurück.
- {{jsxref("String.prototype.endsWith()")}}
  - : Ermittelt, ob ein String mit den Zeichen des Strings `searchString` endet.
- {{jsxref("String.prototype.includes()")}}
  - : Ermittelt, ob der aufrufende String `searchString` enthält.
- {{jsxref("String.prototype.indexOf()")}}
  - : Gibt den Index des ersten Vorkommens von `searchValue` in diesem String zurück oder `-1`, falls kein Vorkommen gefunden wird.
- {{jsxref("String.prototype.isWellFormed()")}}
  - : Gibt einen booleschen Wert zurück, der angibt, ob dieser String [isolierte Surrogate](#utf-16_characters_unicode_code_points_and_grapheme_clusters) enthält.
- {{jsxref("String.prototype.lastIndexOf()")}}
  - : Gibt den Index des letzten Vorkommens von `searchValue` in diesem String zurück oder `-1`, falls kein Vorkommen gefunden wird.
- {{jsxref("String.prototype.localeCompare()")}}
  - : Gibt eine Zahl zurück, die angibt, ob dieser String in der Sortierreihenfolge vor, nach oder gleichwertig mit dem angegebenen String ist.
- {{jsxref("String.prototype.match()")}}
  - : Wird verwendet, um den regulären Ausdruck `regexp` mit einem String abzugleichen.
- {{jsxref("String.prototype.matchAll()")}}
  - : Gibt einen Iterator über alle Übereinstimmungen mit `regexp` zurück.
- {{jsxref("String.prototype.normalize()")}}
  - : Gibt die Unicode-Normalisierungsform des aufrufenden String-Werts zurück.
- {{jsxref("String.prototype.padEnd()")}}
  - : Füllt den aktuellen String am Ende mit einem angegebenen String auf und gibt einen neuen String mit der Länge `targetLength` zurück.
- {{jsxref("String.prototype.padStart()")}}
  - : Füllt den aktuellen String am Anfang mit einem angegebenen String auf und gibt einen neuen String mit der Länge `targetLength` zurück.
- {{jsxref("String.prototype.repeat()")}}
  - : Gibt einen String zurück, der aus den `count`-mal wiederholten Elementen des Objekts besteht.
- {{jsxref("String.prototype.replace()")}}
  - : Wird verwendet, um Vorkommen von `searchFor` durch `replaceWith` zu ersetzen. `searchFor` kann ein String oder ein regulärer Ausdruck sein; `replaceWith` kann ein String oder eine Funktion sein.
- {{jsxref("String.prototype.replaceAll()")}}
  - : Wird verwendet, um alle Vorkommen von `searchFor` durch `replaceWith` zu ersetzen. `searchFor` kann ein String oder ein regulärer Ausdruck sein; `replaceWith` kann ein String oder eine Funktion sein.
- {{jsxref("String.prototype.search()")}}
  - : Sucht nach einer Übereinstimmung zwischen dem regulären Ausdruck `regexp` und dem aufrufenden String.
- {{jsxref("String.prototype.slice()")}}
  - : Extrahiert einen Abschnitt eines Strings und gibt einen neuen String zurück.
- {{jsxref("String.prototype.split()")}}
  - : Gibt ein Array von Strings zurück, das durch Aufteilen des aufrufenden Strings an den Vorkommen des Teilstrings `sep` entsteht.
- {{jsxref("String.prototype.startsWith()")}}
  - : Ermittelt, ob der aufrufende String mit den Zeichen des Strings `searchString` beginnt.
- {{jsxref("String.prototype.substr()")}} {{deprecated_inline}}
  - : Gibt einen Teil des Strings zurück, der am angegebenen Index beginnt und sich über die angegebene Anzahl nachfolgender Zeichen erstreckt.
- {{jsxref("String.prototype.substring()")}}
  - : Gibt einen neuen String zurück, der die Zeichen des aufrufenden Strings ab dem angegebenen Index beziehungsweise zwischen den angegebenen Indizes enthält.
- {{jsxref("String.prototype.toLocaleLowerCase()")}}
  - : Wandelt die Zeichen eines Strings unter Berücksichtigung des aktuellen Gebietsschemas in Kleinbuchstaben um.

    Für die meisten Sprachen liefert dies dasselbe Ergebnis wie {{jsxref("String/toLowerCase", "toLowerCase()")}}.

- {{jsxref("String.prototype.toLocaleUpperCase()")}}
  - : Wandelt die Zeichen eines Strings unter Berücksichtigung des aktuellen Gebietsschemas in Großbuchstaben um.

    Für die meisten Sprachen liefert dies dasselbe Ergebnis wie {{jsxref("String/toUpperCase", "toUpperCase()")}}.

- {{jsxref("String.prototype.toLowerCase()")}}
  - : Gibt den aufrufenden String-Wert in Kleinbuchstaben zurück.
- {{jsxref("String.prototype.toString()")}}
  - : Gibt einen String zurück, der das angegebene Objekt darstellt. Überschreibt die Methode {{jsxref("Object.prototype.toString()")}}.
- {{jsxref("String.prototype.toUpperCase()")}}
  - : Gibt den aufrufenden String-Wert in Großbuchstaben zurück.
- {{jsxref("String.prototype.toWellFormed()")}}
  - : Gibt einen String zurück, in dem alle [isolierten Surrogate](#utf-16_characters_unicode_code_points_and_grapheme_clusters) dieses Strings durch das Unicode-Ersatzzeichen U+FFFD ersetzt wurden.
- {{jsxref("String.prototype.trim()")}}
  - : Entfernt Leerraum am Anfang und Ende des Strings.
- {{jsxref("String.prototype.trimEnd()")}}
  - : Entfernt Leerraum am Ende des Strings.
- {{jsxref("String.prototype.trimStart()")}}
  - : Entfernt Leerraum am Anfang des Strings.
- {{jsxref("String.prototype.valueOf()")}}
  - : Gibt den primitiven Wert des angegebenen Objekts zurück. Überschreibt die Methode {{jsxref("Object.prototype.valueOf()")}}.
- [`String.prototype[Symbol.iterator]()`](/de/docs/Web/JavaScript/Reference/Global_Objects/String/Symbol.iterator)
  - : Gibt ein neues Iterator-Objekt zurück, das über die Codepunkte eines String-Werts iteriert und jeden Codepunkt als String-Wert zurückgibt.

### HTML-Wrapper-Methoden

> [!WARNING]
> Veraltet. Vermeiden Sie diese Methoden.
>
> Sie sind nur eingeschränkt nützlich, da sie auf einem sehr alten HTML-Standard basieren und nur eine Teilmenge der heute verfügbaren HTML-Tags und -Attribute bereitstellen. Viele von ihnen erzeugen heute veraltetes oder nicht standardkonformes Markup. Außerdem verketten sie Strings ohne jegliche Validierung oder Bereinigung. Dadurch können sie ein Sicherheitsrisiko darstellen, wenn das Ergebnis direkt über [`innerHTML`](/de/docs/Web/API/Element/innerHTML) eingefügt wird. Verwenden Sie stattdessen [DOM-APIs](/de/docs/Web/API/Document_Object_Model) wie [`document.createElement()`](/de/docs/Web/API/Document/createElement).

- {{jsxref("String.prototype.anchor()")}} {{deprecated_inline}}
  - : [`<a name="name">`](/de/docs/Web/HTML/Reference/Elements/a#name) (Hypertext-Ziel)
- {{jsxref("String.prototype.big()")}} {{deprecated_inline}}
  - : {{HTMLElement("big")}}
- {{jsxref("String.prototype.blink()")}} {{deprecated_inline}}
  - : `<blink>`
- {{jsxref("String.prototype.bold()")}} {{deprecated_inline}}
  - : {{HTMLElement("b")}}
- {{jsxref("String.prototype.fixed()")}} {{deprecated_inline}}
  - : {{HTMLElement("tt")}}
- {{jsxref("String.prototype.fontcolor()")}} {{deprecated_inline}}
  - : [`<font color="color">`](/de/docs/Web/HTML/Reference/Elements/font#color)
- {{jsxref("String.prototype.fontsize()")}} {{deprecated_inline}}
  - : [`<font size="size">`](/de/docs/Web/HTML/Reference/Elements/font#size)
- {{jsxref("String.prototype.italics()")}} {{deprecated_inline}}
  - : {{HTMLElement("i")}}
- {{jsxref("String.prototype.link()")}} {{deprecated_inline}}
  - : [`<a href="url">`](/de/docs/Web/HTML/Reference/Elements/a#href) (Link zu einer URL)
- {{jsxref("String.prototype.small()")}} {{deprecated_inline}}
  - : {{HTMLElement("small")}}
- {{jsxref("String.prototype.strike()")}} {{deprecated_inline}}
  - : {{HTMLElement("strike")}}
- {{jsxref("String.prototype.sub()")}} {{deprecated_inline}}
  - : {{HTMLElement("sub")}}
- {{jsxref("String.prototype.sup()")}} {{deprecated_inline}}
  - : {{HTMLElement("sup")}}

Beachten Sie, dass diese Methoden nicht prüfen, ob der String selbst HTML-Tags enthält. Daher kann ungültiges HTML entstehen:

```js
"</b>".bold(); // <b></b></b>
```

Die einzige Escaping-Maßnahme dieser Methoden besteht darin, `"` in Attributwerten (bei {{jsxref("String/anchor", "anchor()")}}, {{jsxref("String/fontcolor", "fontcolor()")}}, {{jsxref("String/fontsize", "fontsize()")}} und {{jsxref("String/link", "link()")}}) durch `&quot;` zu ersetzen.

```js
"foo".anchor('"Hello"'); // <a name="&quot;Hello&quot;">foo</a>
```

## Beispiele

### Umwandlung in einen String

Die Funktion `String()` ist eine zuverlässigere Möglichkeit, Werte in Strings umzuwandeln, als die Methode `toString()` des Werts aufzurufen. Erstere funktioniert auch mit [`null`](/de/docs/Web/JavaScript/Reference/Operators/null) und {{jsxref("undefined")}}. Zum Beispiel:

```js
// You cannot access properties on null or undefined

const nullVar = null;
nullVar.toString(); // TypeError: Cannot read properties of null
String(nullVar); // "null"

const undefinedVar = undefined;
undefinedVar.toString(); // TypeError: Cannot read properties of undefined
String(undefinedVar); // "undefined"
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Leitfaden [Zahlen und Strings](/de/docs/Web/JavaScript/Guide/Numbers_and_strings)
- {{jsxref("RegExp")}}
