---
title: Intl.Locale.prototype.script
short-title: script
slug: Web/JavaScript/Reference/Global_Objects/Intl/Locale/script
l10n:
  sourceCommit: cd2ae2c77d77edf7ff31c9b331ad45a428c59043
---

Die **`script`**-Zugriffseigenschaft von {{jsxref("Intl.Locale")}}-Instanzen gibt das Schriftsystem zurück, mit dem die Sprache dieser Locale geschrieben wird.

## Beschreibung

Das Schriftsystem, auch Schrift genannt, ist eines der grundlegenden Merkmale einer Locale. Es bezeichnet die Menge von Zeichen oder Glyphen, mit denen eine bestimmte Sprache geschrieben wird. Beispielsweise wird Englisch in lateinischer Schrift geschrieben, während Koreanisch üblicherweise in Hangul geschrieben wird. In vielen Fällen muss das Schriftsystem nicht ausdrücklich angegeben werden, da die Sprache (die angegeben werden muss) nur in einem einzigen Schriftsystem geschrieben wird. Es gibt jedoch Ausnahmen. Wenn mehrere Schriftsysteme infrage kommen, ist die Angabe wichtig.

Der Wert der Eigenschaft `script` wird beim Erstellen festgelegt: entweder durch den Teil des Locale-Bezeichners nach `language` oder durch die Option `script` des Konstruktors {{jsxref("Intl/Locale/Locale", "Intl.Locale()")}}. Sind beide vorhanden, hat die Option Vorrang. Ist keiner vorhanden, hat die Eigenschaft den Wert `undefined` (abgesehen von bestimmten Kanonisierungen).

Der Set-Accessor von `script` ist `undefined`. Sie können diese Eigenschaft nicht direkt ändern.

## Beispiele

Wie andere Locale-Subtags kann das Schriftsystem dem {{jsxref("Intl.Locale")}}-Objekt über den Locale-String oder über ein Konfigurationsobjekt als Argument für den Konstruktor hinzugefügt werden.

### Schriftsystem über den Locale-String hinzufügen

Falls vorhanden, ist das Schriftsystem der zweite Teil eines gültigen Unicode-Sprachbezeichners. Es kann dem anfänglichen Locale-Bezeichner hinzugefügt werden, der an den Konstruktor {{jsxref("Intl/Locale/Locale", "Intl.Locale()")}} übergeben wird. Beachten Sie, dass das Schriftsystem kein erforderlicher Bestandteil eines Locale-Bezeichners ist.

```js
const locale = new Intl.Locale("en-Latn-US");
console.log(locale.script); // "Latn"
```

### Schriftsystem über das Konfigurationsobjekt hinzufügen

Der Konstruktor {{jsxref("Intl/Locale/Locale", "Intl.Locale()")}} akzeptiert optional ein Konfigurationsobjekt als Argument. Setzen Sie dessen Eigenschaft `script` auf das gewünschte Schriftsystem und übergeben Sie das Objekt anschließend an den Konstruktor.

```js
const locale = new Intl.Locale("fr-FR", { script: "Latn" });
console.log(locale.script); // "Latn"
```

### Schriftsystem durch Kanonisierung hinzufügen

Der ältere Sprach-Tag `sh` für Serbokroatisch wird zu `sr-Latn` kanonisiert (Serbisch in lateinischer Schrift).

```js
const locale = new Intl.Locale("sh");
console.log(locale.script); // "Latn"
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("Intl.Locale")}}
- [Unicode-Schriftsystem-Subtag](https://www.unicode.org/reports/tr35/#unicode_script_subtag_validity) in der Spezifikation der Unicode Locale Data Markup Language
