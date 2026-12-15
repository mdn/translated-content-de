---
title: Intl.Locale.prototype.language
short-title: language
slug: Web/JavaScript/Reference/Global_Objects/Intl/Locale/language
l10n:
  sourceCommit: cd2ae2c77d77edf7ff31c9b331ad45a428c59043
---

Die **`language`**-Zugriffseigenschaft von {{jsxref("Intl.Locale")}}-Instanzen gibt die Sprache zurück, die dieser Locale zugeordnet ist.

## Beschreibung

Die Sprache ist eines der zentralen Merkmale einer Locale. Die Unicode-Spezifikation betrachtet den Sprachbezeichner einer Locale als Kombination aus Sprache und Region (um beispielsweise zwischen britischem und amerikanischem Englisch zu unterscheiden). Die `language`-Eigenschaft einer {{jsxref("Intl.Locale")}} gibt dagegen ausschließlich den Sprach-Subtag der Locale zurück.

Der Wert der `language`-Eigenschaft wird bei der Erstellung festgelegt: entweder durch den ersten Teil des Locale-Bezeichners oder durch die `language`-Option des {{jsxref("Intl/Locale/Locale", "Intl.Locale()")}}-Konstruktors. Sind beide vorhanden, hat die Option Vorrang.

Der Set-Accessor von `language` ist `undefined`. Sie können diese Eigenschaft nicht direkt ändern.

## Beispiele

Wie andere Locale-Subtags kann auch die Sprache dem {{jsxref("Intl.Locale")}}-Objekt über den Locale-String oder über ein Konfigurationsobjekt als Argument des Konstruktors hinzugefügt werden.

### Sprache über den Locale-String festlegen

Damit ein String ein gültiger Unicode-Locale-Bezeichner ist, muss er mit dem Sprach-Subtag beginnen. Das Hauptargument des {{jsxref("Intl/Locale/Locale", "Intl.Locale()")}}-Konstruktors muss ein gültiger Unicode-Locale-Bezeichner sein. Daher muss dem Konstruktor bei jeder Verwendung ein Bezeichner mit einem Sprach-Subtag übergeben werden.

```js
const locale = new Intl.Locale("en-Latn-US");
console.log(locale.language); // "en"
```

### Sprache über das Konfigurationsobjekt überschreiben

Obwohl der Sprach-Subtag angegeben werden muss, akzeptiert der {{jsxref("Intl/Locale/Locale", "Intl.Locale()")}}-Konstruktor optional ein Konfigurationsobjekt, mit dem der Sprach-Subtag überschrieben werden kann.

```js
const locale = new Intl.Locale("en-Latn-US", { language: "es" });
console.log(locale.language); // "es"
```

### Änderung der Sprache durch Kanonisierung

Der Sprach-Tag `swc` für Kongo-Swahili wird zu `sw-CD` kanonisiert.

```js
const locale = new Intl.Locale("swc");
console.log(locale.language); // "sw"
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("Intl.Locale")}}
- [Unicode-Sprach-Subtag](https://www.unicode.org/reports/tr35/#unicode_language_subtag_validity) in der Spezifikation der Unicode Locale Data Markup Language
