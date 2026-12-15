---
title: Intl.Locale.prototype.variants
short-title: variants
slug: Web/JavaScript/Reference/Global_Objects/Intl/Locale/variants
l10n:
  sourceCommit: cd2ae2c77d77edf7ff31c9b331ad45a428c59043
---

Die **`variants`**-Accessor-Eigenschaft von {{jsxref("Intl.Locale")}}-Instanzen gibt die Varianten zurück, die diesem Gebietsschema zugeordnet sind. Sie werden als Zeichenfolge aus alphabetisch sortierten Bezeichnern zurückgegeben, die durch Bindestriche (`-`) getrennt sind.

## Beschreibung

Varianten sind Teil der primären Sprachkennung. Sie unterscheiden Ausprägungen einer Sprache, die sich durch die Kombination aus Sprache, Region und Schrift nicht unterscheiden lassen. In der Regel stehen sie für dieselbe Sprache in verschiedenen Epochen oder mit unterschiedlichen Rechtschreibungen. Beispielsweise gibt es für Deutsch die Rechtschreibvarianten `1901` und `1996`, die als `de-1901` und `de-1996` geschrieben werden. Die Variante „Frühneuenglisch (1500–1700)“ wird als `en-emodeng` geschrieben. Der Subtag kann mehrere durch Bindestriche (`-`) getrennte Bezeichner enthalten. Technisch gesehen haben diese Bezeichner keine feste Reihenfolge, auch wenn sie in der Praxis oft eine inhaltliche Hierarchie bilden. Beispielsweise wird der Resian-Dialekt des Slowenischen als `sl-rozaj` geschrieben und der San-Giorgio-/Bila-Dialekt des Resian als `sl-rozaj-biske`. `Intl.Locale` kanonisiert jedoch die Kennung und sortiert dabei die Varianten alphabetisch. Aus `sl-rozaj-biske` wird daher `sl-biske-rozaj`.

Der Wert der Eigenschaft `variants` wird beim Erstellen des Objekts festgelegt: entweder durch den Teil der Gebietsschemakennung nach `region` oder durch die Option `variants` des Konstruktors {{jsxref("Intl/Locale/Locale", "Intl.Locale()")}}. Wenn beides vorhanden ist, hat die Option Vorrang. Ist keines von beidem vorhanden, hat die Eigenschaft den Wert `undefined`.

Der Set-Accessor von `variants` ist `undefined`. Sie können diese Eigenschaft nicht direkt ändern.

## Beispiele

Wie andere Gebietsschema-Subtags können Varianten dem {{jsxref("Intl.Locale")}}-Objekt über die Gebietsschema-Zeichenfolge oder über ein Konfigurationsobjekt als Argument des Konstruktors hinzugefügt werden.

### Varianten über die Gebietsschema-Zeichenfolge hinzufügen

Falls Varianten vorhanden sind, bilden sie die letzten Teile einer gültigen Unicode-Sprachkennung. Sie können der ursprünglichen Gebietsschemakennung hinzugefügt werden, die an den Konstruktor {{jsxref("Intl/Locale/Locale", "Intl.Locale()")}} übergeben wird. Varianten sind kein erforderlicher Bestandteil einer Gebietsschemakennung.

```js
const locale = new Intl.Locale("sl-rozaj-biske");
console.log(locale.variants); // "biske-rozaj"
```

### Varianten über das Konfigurationsobjekt hinzufügen

Der Konstruktor {{jsxref("Intl/Locale/Locale", "Intl.Locale()")}} akzeptiert optional ein Konfigurationsobjekt als Argument. Setzen Sie dessen Eigenschaft `variants` auf die gewünschten Varianten und übergeben Sie es anschließend an den Konstruktor.

```js
const locale = new Intl.Locale("sl", { variants: "rozaj-biske" });
console.log(locale.variants); // "biske-rozaj"
```

### Entfernen einer Variante durch Kanonisierung

Der Åland-Varianten-Subtag `aaland`, wie in `sv-aaland`, wird zum Regions-Subtag `AX` kanonisiert, wie in `sv-AX`. Wenn bereits eine Region vorhanden ist, wird der Varianten-Subtag entfernt.

```js
const locale = new Intl.Locale("sv-aaland");
console.log(locale.baseName); // "sv-AX"
console.log(locale.variants); // undefined

const locale2 = new Intl.Locale("sv-FI-aaland");
console.log(locale2.baseName); // "sv-FI"
console.log(locale2.variants); // undefined
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("Intl.Locale")}}
- [Unicode-Varianten-Subtag](https://www.unicode.org/reports/tr35/#unicode_variant_subtag_validity) in der Spezifikation der Unicode Locale Data Markup Language
- [IANA-Register für Sprach-Subtags](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry)
