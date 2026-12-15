---
title: Intl.Locale
slug: Web/JavaScript/Reference/Global_Objects/Intl/Locale
l10n:
  sourceCommit: cd2ae2c77d77edf7ff31c9b331ad45a428c59043
---

Das **`Intl.Locale`**-Objekt ist eine standardmäßig integrierte Eigenschaft des Intl-Objekts, die einen Unicode-Locale-Bezeichner repräsentiert.

{{InteractiveExample("JavaScript Demo: Intl.Locale")}}

```js interactive-example
const korean = new Intl.Locale("ko", {
  script: "Kore",
  region: "KR",
  hourCycle: "h23",
  calendar: "gregory",
});

const japanese = new Intl.Locale("ja-Jpan-JP-u-ca-japanese-hc-h12");

console.log(korean.baseName, japanese.baseName);
// Expected output: "ko-Kore-KR" "ja-Jpan-JP"

console.log(korean.hourCycle, japanese.hourCycle);
// Expected output: "h23" "h12"
```

## Beschreibung

Das **`Intl.Locale`**-Objekt wurde entwickelt, um die Arbeit mit Unicode-Locales zu erleichtern. Unicode stellt Locales durch Zeichenfolgen dar, die als _Locale-Bezeichner_ bezeichnet werden. Ein Locale-Bezeichner besteht aus einem _Sprachbezeichner_ und _Erweiterungs-Tags_. Sprachbezeichner bilden den Kern einer Locale und bestehen aus den Subtags _Sprache_, _Schrift_, _Region_ und _Varianten_. Zusätzliche Informationen über die Locale werden in den optionalen _Erweiterungs-Tags_ gespeichert. Diese enthalten Informationen über Aspekte wie Kalendertyp, Uhrzeitformat und Zahlensystem.

Traditionell verwendete die Intl-API wie Unicode Zeichenfolgen, um Locales darzustellen. Das ist eine einfache und ressourcenschonende Lösung, die gut funktioniert. Eine Locale-Klasse erleichtert jedoch das Parsen und Ändern von Sprache, Schrift, Region und Erweiterungs-Tags. Die folgenden Eigenschaften von `Intl.Locale` entsprechen Subtags eines Unicode-Locale-Bezeichners:

| Eigenschaft                                                  | Entsprechender Subtag                  |
| ------------------------------------------------------------ | -------------------------------------- |
| {{jsxref("Intl/Locale/language", "language")}}               | Sprachbezeichner, erster Teil          |
| {{jsxref("Intl/Locale/script", "script")}}                   | Sprachbezeichner, Teil nach `language` |
| {{jsxref("Intl/Locale/region", "region")}}                   | Sprachbezeichner, Teil nach `script`   |
| {{jsxref("Intl/Locale/variants", "variants")}}               | Sprachbezeichner, Teil nach `region`   |
| {{jsxref("Intl/Locale/calendar", "calendar")}}               | `ca` (Erweiterung)                     |
| {{jsxref("Intl/Locale/caseFirst", "caseFirst")}}             | `kf` (Erweiterung)                     |
| {{jsxref("Intl/Locale/collation", "collation")}}             | `co` (Erweiterung)                     |
| {{jsxref("Intl/Locale/firstDayOfWeek", "firstDayOfWeek")}}   | `fw` (Erweiterung)                     |
| {{jsxref("Intl/Locale/hourCycle", "hourCycle")}}             | `hc` (Erweiterung)                     |
| {{jsxref("Intl/Locale/numberingSystem", "numberingSystem")}} | `nu` (Erweiterung)                     |
| {{jsxref("Intl/Locale/numeric", "numeric")}}                 | `kn` (Erweiterung)                     |

Die obigen Informationen entsprechen im Allgemeinen der Eingabe beim Erstellen des `Locale`-Objekts (abgesehen von bestimmten Kanonisierungen), ohne dass die Standardeinstellungen der Locale abgefragt werden. Das `Intl.Locale`-Objekt stellt außerdem Methoden bereit, die Informationen über die tatsächlich gebräuchlichen Konventionen einer Locale zurückgeben, etwa verfügbare Kalender, Sortierregeln und Zahlensysteme.

### Regionale Einstellungen

Die Methoden {{jsxref("Intl/Locale/getCalendars", "getCalendars()")}}, {{jsxref("Intl/Locale/getHourCycles", "getHourCycles()")}} und {{jsxref("Intl/Locale/getWeekInfo", "getWeekInfo()")}} geben Datums- und Uhrzeitkonventionen zurück, die von der Region der Locale abhängen (und manchmal auch von der Sprache; beispielsweise können für englisches Kanada `en-CA` und französisches Kanada `fr-CA` unterschiedliche Konventionen gelten). Die Region wird wie folgt bestimmt:

- Falls ein gültiger `rg`-Erweiterungs-Subtag vorhanden ist, wird dieser zuerst berücksichtigt. Sein Wert besteht aus einem Regionscode, gefolgt von 1 bis 4 alphanumerischen Zeichen. Der `Intl`-Parser wertet diese nachgestellten Zeichen nicht aus. Gemäß Unicode sollten sie jedoch `"zzzz"` lauten, um eine gesamte Region zu bezeichnen, oder einer [Unterregions-ID](https://github.com/unicode-org/cldr/blob/main/common/validity/subdivision.xml) entsprechen. Beispielsweise führen die Tags `"en-US-u-rg-gbzzzz"` und `"en-US-u-rg-gbsct"` (`gbsct` bezeichnet die Unterregion Schottland) dazu, dass die meisten Lokalisierungsmethoden amerikanisches Englisch und US-Konventionen auswählen. Die drei Methoden für Datums- und Uhrzeitkonventionen verwenden dagegen britische Konventionen.
- Wenn `rg` nicht vorhanden oder ungültig ist oder für die angegebene Region keine Konventionsdaten vorliegen, wird der Regions-Subtag verwendet, sofern er vorhanden ist. Dies dürfte der häufigste Fall sein, etwa `en-US` für die USA oder `zh-CN` für China.
- Wenn kein Regions-Subtag vorhanden ist, wird der `sd`-Erweiterungs-Subtag verwendet, sofern er vorhanden und gültig ist. Für ihn gilt dieselbe Syntax wie für den `rg`-Erweiterungs-Subtag. Gemäß Unicode sollte er eine Unterregions-ID sein, die mit einem gegebenenfalls vorhandenen Regions-Subtag übereinstimmt. Für `Intl` benötigen Sie `sd` jedoch im Allgemeinen nicht, wenn bereits eine Region angegeben ist, da diese ohnehin Vorrang hat. Beispielsweise führt der Tag `"en-u-sd-gbsct"` dazu, dass die meisten Lokalisierungsmethoden amerikanisches Englisch und US-Konventionen auswählen (`en` wird gewöhnlich wie `en-US` behandelt). Die drei Methoden für Datums- und Uhrzeitkonventionen verwenden dagegen britische Konventionen.
- Wenn die `sd`-Erweiterung nicht vorhanden oder ungültig ist, wird die [wahrscheinlichste Region](/de/docs/Web/JavaScript/Reference/Global_Objects/Intl/Locale/maximize) der Locale verwendet. Falls auch diese nicht ermittelt werden kann, wird auf die Weltregion (`"001"`) zurückgegriffen.

Vergleichen Sie die folgenden Beispiele:

```js
new Intl.Locale("en").getHourCycles(); // ["h12"]; US convention

new Intl.Locale("en-GB").getHourCycles(); // ["h23"]; UK convention
new Intl.Locale("en-u-rg-gbzzzz").getHourCycles(); // ["h23"]
new Intl.Locale("en-u-sd-gbsct").getHourCycles(); // ["h23"]

new Intl.Locale("en-US-u-rg-gbzzzz").getHourCycles(); // ["h23"]
new Intl.Locale("en-US-u-sd-gbsct").getHourCycles(); // ["h12"]
```

Weder `rg` noch `sd` werden durch eine Eigenschaft von `Intl.Locale` bereitgestellt; sie können auch nicht über eine Konstruktoroption angepasst werden. Die von diesen Methoden zurückgegebenen Werte können zudem durch andere Erweiterungs-Subtags beeinflusst werden, wie auf den jeweiligen Seiten beschrieben.

## Konstruktor

- {{jsxref("Intl/Locale/Locale", "Intl.Locale()")}}
  - : Erstellt ein neues `Locale`-Objekt.

## Instanzeigenschaften

Diese Eigenschaften sind auf `Intl.Locale.prototype` definiert und werden von allen `Intl.Locale`-Instanzen gemeinsam genutzt.

- {{jsxref("Intl/Locale/baseName", "Intl.Locale.prototype.baseName")}}
  - : Gibt grundlegende Informationen über die `Locale` als Teilzeichenfolge der vollständigen Locale-Zeichenfolge zurück.
- {{jsxref("Intl/Locale/calendar", "Intl.Locale.prototype.calendar")}}
  - : Gibt den Teil der `Locale` zurück, der ihren Kalendertyp angibt.
- {{jsxref("Intl/Locale/caseFirst", "Intl.Locale.prototype.caseFirst")}}
  - : Gibt an, ob nach den Sortierregeln der Locale Groß- oder Kleinbuchstaben zuerst sortiert werden.
- {{jsxref("Intl/Locale/collation", "Intl.Locale.prototype.collation")}}
  - : Gibt den Sortiertyp der `Locale` zurück, der verwendet wird, um Zeichenfolgen nach den Regeln der Locale zu ordnen.
- {{jsxref("Object/constructor", "Intl.Locale.prototype.constructor")}}
  - : Die Konstruktorfunktion, die das Instanzobjekt erstellt hat. Für `Intl.Locale`-Instanzen ist der Anfangswert der {{jsxref("Intl/Locale/Locale", "Intl.Locale")}}-Konstruktor.
- {{jsxref("Intl/Locale/firstDayOfWeek", "Intl.Locale.prototype.firstDayOfWeek")}}
  - : Gibt den für die Locale festgelegten ersten Wochentag zurück.
- {{jsxref("Intl/Locale/hourCycle", "Intl.Locale.prototype.hourCycle")}}
  - : Gibt das von der Locale verwendete Uhrzeitformat zurück.
- {{jsxref("Intl/Locale/language", "Intl.Locale.prototype.language")}}
  - : Gibt die mit der Locale verknüpfte Sprache zurück.
- {{jsxref("Intl/Locale/numberingSystem", "Intl.Locale.prototype.numberingSystem")}}
  - : Gibt das von der Locale verwendete Zahlensystem zurück.
- {{jsxref("Intl/Locale/numeric", "Intl.Locale.prototype.numeric")}}
  - : Gibt an, ob die Locale Ziffern bei der Sortierung besonders behandelt.
- {{jsxref("Intl/Locale/region", "Intl.Locale.prototype.region")}}
  - : Gibt die mit der Locale verknüpfte Region der Welt zurück (gewöhnlich ein Land).
- {{jsxref("Intl/Locale/script", "Intl.Locale.prototype.script")}}
  - : Gibt die Schrift zurück, in der die Sprache der Locale geschrieben wird.
- {{jsxref("Intl/Locale/variants", "Intl.Locale.prototype.variants")}}
  - : Gibt die mit der Locale verknüpften Varianten-Subtags zurück (etwa für unterschiedliche Rechtschreibweisen).
- `Intl.Locale.prototype[Symbol.toStringTag]`
  - : Der Anfangswert der Eigenschaft [`[Symbol.toStringTag]`](/de/docs/Web/JavaScript/Reference/Global_Objects/Symbol/toStringTag) ist die Zeichenfolge `"Intl.Locale"`. Diese Eigenschaft wird von {{jsxref("Object.prototype.toString()")}} verwendet.

## Instanzmethoden

- {{jsxref("Intl/Locale/getCalendars", "Intl.Locale.prototype.getCalendars()")}}
  - : Gibt ein {{jsxref("Array")}} mit den gemäß den Regeln der Locale verfügbaren Kalenderbezeichnern zurück.
- {{jsxref("Intl/Locale/getCollations", "Intl.Locale.prototype.getCollations()")}}
  - : Gibt ein {{jsxref("Array")}} mit den Sortiertypen für die `Locale` zurück.
- {{jsxref("Intl/Locale/getHourCycles", "Intl.Locale.prototype.getHourCycles()")}}
  - : Gibt ein {{jsxref("Array")}} mit Bezeichnern für Uhrzeitformate zurück: für das 12-Stunden-Format ("h12"), das japanische 12-Stunden-Format ("h11"), das 24-Stunden-Format ("h23") oder das nicht verwendete Format "h24".
- {{jsxref("Intl/Locale/getNumberingSystems", "Intl.Locale.prototype.getNumberingSystems()")}}
  - : Gibt ein {{jsxref("Array")}} mit den gemäß den Regeln der Locale verfügbaren Zahlensystem-Bezeichnern zurück.
- {{jsxref("Intl/Locale/getTextInfo", "Intl.Locale.prototype.getTextInfo()")}}
  - : Gibt Informationen zur Schreibrichtung der Zeichen zurück: `ltr` (von links nach rechts) oder `rtl` (von rechts nach links).
- {{jsxref("Intl/Locale/getTimeZones", "Intl.Locale.prototype.getTimeZones()")}}
  - : Gibt ein {{jsxref("Array")}} mit den der `Locale` zugeordneten Zeitzonenbezeichnern zurück.
- {{jsxref("Intl/Locale/getWeekInfo", "Intl.Locale.prototype.getWeekInfo()")}}
  - : Gibt die [Wochenangaben aus UTS 35](https://www.unicode.org/reports/tr35/tr35-dates.html#Date_Patterns_Week_Elements) gemäß den Regeln der Locale zurück.
- {{jsxref("Intl/Locale/maximize", "Intl.Locale.prototype.maximize()")}}
  - : Ermittelt anhand der vorhandenen Werte die wahrscheinlichsten Werte für Sprache, Schrift und Region der Locale.
- {{jsxref("Intl/Locale/minimize", "Intl.Locale.prototype.minimize()")}}
  - : Versucht, Informationen über die Locale zu entfernen, die durch einen Aufruf von {{jsxref("Intl/Locale/maximize", "maximize()")}} hinzugefügt würden.
- {{jsxref("Intl/Locale/toString", "Intl.Locale.prototype.toString()")}}
  - : Gibt die vollständige Locale-Bezeichner-Zeichenfolge der Locale zurück.

## Beispiele

### Grundlegende Verwendung

Im einfachsten Fall nimmt der {{jsxref("Intl/Locale/Locale", "Intl.Locale()")}}-Konstruktor eine Locale-Bezeichner-Zeichenfolge als Argument entgegen:

```js
const us = new Intl.Locale("en-US");
```

### Verwendung des Locale-Konstruktors mit einem Optionsobjekt

Der Konstruktor nimmt außerdem ein optionales Konfigurationsobjekt entgegen, das verschiedene Erweiterungstypen enthalten kann. Setzen Sie beispielsweise die Eigenschaft {{jsxref("Intl/Locale/hourCycle", "hourCycle")}} des Konfigurationsobjekts auf das gewünschte Uhrzeitformat und übergeben Sie das Objekt anschließend an den Konstruktor:

```js
const us12hour = new Intl.Locale("en-US", { hourCycle: "h12" });
console.log(us12hour.hourCycle); // Prints "h12"
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Polyfill für `Intl.Locale` in FormatJS](https://formatjs.github.io/docs/polyfills/intl-locale/)
- {{jsxref("Intl")}}
- [Kanonische Unicode-Locale-Bezeichner](https://www.unicode.org/reports/tr35/#Canonical_Unicode_Locale_Identifiers) in der Spezifikation der Unicode Locale Data Markup Language
