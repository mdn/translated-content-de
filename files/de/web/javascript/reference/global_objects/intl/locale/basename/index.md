---
title: Intl.Locale.prototype.baseName
short-title: baseName
slug: Web/JavaScript/Reference/Global_Objects/Intl/Locale/baseName
l10n:
  sourceCommit: cd2ae2c77d77edf7ff31c9b331ad45a428c59043
---

Die **`baseName`**-Accessor-Eigenschaft von {{jsxref("Intl.Locale")}}-Instanzen gibt einen Teilstring der String-Darstellung dieses Gebietsschemas zurück. Er enthält grundlegende Informationen über das Gebietsschema, darunter Sprache, Schrift, Region und Varianten, sofern vorhanden.

## Beschreibung

`baseName` gibt die Teilsequenz `language ["-" script] ["-" region] *("-" variant)` der [unicode_language_id-Grammatik](https://www.unicode.org/reports/tr35/#Identifiers) zurück. Sie enthält nur Informationen, die beim Aufruf des Konstruktors ausdrücklich angegeben wurden (abgesehen von bestimmten Kanonisierungen), entweder über den Gebietsschema-Bezeichner als String oder über das Optionsobjekt.

Der Set-Accessor von `baseName` ist `undefined`. Sie können diese Eigenschaft nicht direkt ändern.

## Beispiele

### Einfaches Beispiel

```js
const myLoc = new Intl.Locale("fr-Latn-CA"); // Sets locale to Canadian French
console.log(myLoc.toString()); // "fr-Latn-CA"
console.log(myLoc.baseName); // "fr-Latn-CA"
```

### Beispiel mit Erweiterungs-Tags im Eingabestring

```js
// Sets language to Japanese, region to Japan,
// calendar to Gregorian, hour cycle to 24 hours
const japan = new Intl.Locale("ja-JP-u-ca-gregory-hc-h24");
console.log(japan.toString()); // "ja-JP-u-ca-gregory-hc-h24"
console.log(japan.baseName); // "ja-JP"
```

### Beispiel mit Optionen, die den Eingabestring überschreiben

```js
// Input string indicates language as Dutch and region as Belgium,
// but options object overrides the region and sets it to the Netherlands
const dutch = new Intl.Locale("nl-Latn-BE", { region: "NL" });

console.log(dutch.baseName); // "nl-Latn-NL"
```

### Kanonisierung, die den Basisnamen verändert

Das Sprachtag `swc` für Kongo-Swahili wird zu `sw-CD` kanonisiert.

```js
const locale = new Intl.Locale("swc");
console.log(locale.baseName); // "sw-CD"
```

Weitere Beispiele finden Sie bei Eigenschaften wie {{jsxref("Intl/Locale/script", "script")}} und {{jsxref("Intl/Locale/variants", "variants")}}.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("Intl.Locale")}}
