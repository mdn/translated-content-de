---
title: Date.prototype.setMonth()
short-title: setMonth()
slug: Web/JavaScript/Reference/Global_Objects/Date/setMonth
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die Methode **`setMonth()`** von {{jsxref("Date")}}-Instanzen ändert den Monat und/oder den Tag des Monats für dieses Datum gemäß der lokalen Zeit.

{{InteractiveExample("JavaScript Demo: Date.prototype.setMonth()")}}

```js interactive-example
const event = new Date("August 19, 1975 23:15:30");

event.setMonth(3);

console.log(event.getMonth());
// Expected output: 3

console.log(event);
// Expected output: Sat Apr 19 1975 23:15:30 GMT+0100 (CET)
// Note: your timezone may vary
```

## Syntax

```js-nolint
setMonth(monthValue)
setMonth(monthValue, dateValue)
```

### Parameter

- `monthValue`
  - : Eine Ganzzahl, die den Monat angibt: 0 für Januar, 1 für Februar und so weiter.
- `dateValue` {{optional_inline}}
  - : Eine Ganzzahl von 1 bis 31, die den Tag des Monats angibt.

### Rückgabewert

Ändert das {{jsxref("Date")}}-Objekt direkt und gibt seinen neuen [Zeitstempel](/de/docs/Web/JavaScript/Reference/Global_Objects/Date#the_epoch_timestamps_and_invalid_date) zurück. Wenn ein Parameter `NaN` ist (oder ein anderer Wert, der [in `NaN` umgewandelt](/de/docs/Web/JavaScript/Reference/Global_Objects/Number#number_coercion) wird, etwa `undefined`), wird das Datum auf [Invalid Date](/de/docs/Web/JavaScript/Reference/Global_Objects/Date#the_epoch_timestamps_and_invalid_date) gesetzt und `NaN` zurückgegeben.

## Beschreibung

Wenn Sie den Parameter `dateValue` nicht angeben, wird derselbe Wert verwendet, den {{jsxref("Date/getDate", "getDate()")}} zurückgibt.

Wenn ein angegebener Parameter außerhalb des erwarteten Bereichs liegt, werden andere Parameter und die Datumsangaben im {{jsxref("Date")}}-Objekt entsprechend angepasst. Wenn Sie beispielsweise für `monthValue` den Wert 15 angeben, wird das Jahr um 1 erhöht und als Monat 3 verwendet.

Der aktuelle Tag des Monats beeinflusst das Verhalten dieser Methode. Vereinfacht gesagt wird die Anzahl der Tage, die dem aktuellen Tag des Monats minus eins entspricht, zum ersten Tag des als Parameter angegebenen neuen Monats addiert. Daraus ergibt sich das neue Datum. Wenn das aktuelle Datum beispielsweise der 31. Januar 2016 ist, ergibt ein Aufruf von `setMonth()` mit dem Wert 1 den 2. März 2016. Das liegt daran, dass der Februar im Jahr 2016 29 Tage hatte.

Da `setMonth()` mit der lokalen Zeit arbeitet, kann beim Überschreiten einer Zeitumstellung die tatsächlich verstrichene Zeit von der erwarteten abweichen. Wenn die Änderung des Monats beispielsweise eine Umstellung auf Sommerzeit umfasst (bei der eine Stunde entfällt), ist die Differenz zwischen dem neuen und dem alten Zeitstempel um eine Stunde geringer als die nominelle Tagesdifferenz multipliziert mit 24 Stunden. Umgekehrt ergibt sich beim Überschreiten einer Umstellung auf Normalzeit (bei der eine Stunde hinzukommt) eine zusätzliche Stunde. Wenn Sie das Datum um eine feste Zeitspanne verschieben müssen, verwenden Sie stattdessen {{jsxref("Date/setUTCMonth", "setUTCMonth()")}} oder {{jsxref("Date/setTime", "setTime()")}}.

Wenn die neue lokale Zeit in eine Zeitumstellung fällt, wird der genaue Zeitpunkt nach denselben Regeln bestimmt wie bei der Option [`disambiguation: "compatible"`](/de/docs/Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime#ambiguity_and_gaps_from_local_time_to_utc_time) von `Temporal`. Entspricht die lokale Zeit zwei Zeitpunkten, wird der frühere gewählt. Existiert die lokale Zeit nicht (es gibt eine Lücke), wird die Zeit um die Dauer der Lücke vorwärts verschoben.

## Beispiele

### Verwendung von setMonth()

```js
const theBigDay = new Date();
theBigDay.setMonth(6);

// Watch out for end of month transitions
const endOfMonth = new Date(2016, 7, 31);
endOfMonth.setMonth(1);
console.log(endOfMonth); // Wed Mar 02 2016 00:00:00
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("Date.prototype.getMonth()")}}
- {{jsxref("Date.prototype.setUTCMonth()")}}
