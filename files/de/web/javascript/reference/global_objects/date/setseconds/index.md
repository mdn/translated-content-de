---
title: Date.prototype.setSeconds()
short-title: setSeconds()
slug: Web/JavaScript/Reference/Global_Objects/Date/setSeconds
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die Methode **`setSeconds()`** von {{jsxref("Date")}}-Instanzen ändert die Sekunden und/oder Millisekunden dieses Datums entsprechend der Ortszeit.

{{InteractiveExample("JavaScript Demo: Date.prototype.setSeconds()")}}

```js interactive-example
const event = new Date("August 19, 1975 23:15:30");

event.setSeconds(42);

console.log(event.getSeconds());
// Expected output: 42

console.log(event);
// Expected output: Tue Aug 19 1975 23:15:42 GMT+0100 (CET)
// Note: your timezone may vary
```

## Syntax

```js-nolint
setSeconds(secondsValue)
setSeconds(secondsValue, msValue)
```

### Parameter

- `secondsValue`
  - : Eine Ganzzahl zwischen 0 und 59, die die Sekunden angibt.
- `msValue` {{optional_inline}}
  - : Eine Ganzzahl zwischen 0 und 999, die die Millisekunden angibt.

### Rückgabewert

Ändert das {{jsxref("Date")}}-Objekt direkt und gibt seinen neuen [Zeitstempel](/de/docs/Web/JavaScript/Reference/Global_Objects/Date#the_epoch_timestamps_and_invalid_date) zurück. Wenn ein Parameter `NaN` ist (oder ein anderer Wert, der zu `NaN` [konvertiert](/de/docs/Web/JavaScript/Reference/Global_Objects/Number#number_coercion) wird, etwa `undefined`), wird das Datum auf [Invalid Date](/de/docs/Web/JavaScript/Reference/Global_Objects/Date#the_epoch_timestamps_and_invalid_date) gesetzt und `NaN` zurückgegeben.

## Beschreibung

Wenn Sie den Parameter `msValue` nicht angeben, wird der von der Methode {{jsxref("Date/getMilliseconds", "getMilliseconds()")}} zurückgegebene Wert verwendet.

Wenn ein angegebener Parameter außerhalb des erwarteten Bereichs liegt, versucht `setSeconds()`, die Datumsangaben im {{jsxref("Date")}}-Objekt entsprechend anzupassen. Wenn Sie beispielsweise 100 als `secondsValue` angeben, werden die im {{jsxref("Date")}}-Objekt gespeicherten Minuten um 1 erhöht und für die Sekunden wird 40 verwendet.

Da `setSeconds()` mit der Ortszeit arbeitet, kann beim Überschreiten einer Grenze der Sommerzeit (Daylight Saving Time, DST) eine andere Zeitspanne vergehen als erwartet. Wenn durch das Setzen der Sekunden beispielsweise eine Umstellung auf die Sommerzeit überschritten wird, bei der eine Stunde entfällt, ist die Differenz zwischen dem neuen und dem alten Zeitstempel eine Stunde kleiner als die nominelle Zeitdifferenz. Umgekehrt führt das Überschreiten einer Umstellung auf die Normalzeit, bei der eine Stunde hinzukommt, zu einer zusätzlichen Stunde. Wenn Sie das Datum um eine feste Zeitspanne ändern müssen, verwenden Sie stattdessen {{jsxref("Date/setUTCSeconds", "setUTCSeconds()")}} oder {{jsxref("Date/setTime", "setTime()")}}.

Wenn die neue Ortszeit in eine Zeitumstellung fällt, wird der genaue Zeitpunkt nach denselben Regeln wie bei der Option [`disambiguation: "compatible"`](/de/docs/Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime#ambiguity_and_gaps_from_local_time_to_utc_time) von `Temporal` bestimmt. Entspricht die Ortszeit zwei Zeitpunkten, wird der frühere gewählt. Existiert die Ortszeit nicht, weil eine Lücke besteht, wird die Zeit um die Dauer der Lücke vorwärts verschoben.

## Beispiele

### setSeconds() verwenden

```js
const theBigDay = new Date();
theBigDay.setSeconds(30);
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("Date.prototype.getSeconds()")}}
- {{jsxref("Date.prototype.setUTCSeconds()")}}
