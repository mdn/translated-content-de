---
title: Date.prototype.setHours()
short-title: setHours()
slug: Web/JavaScript/Reference/Global_Objects/Date/setHours
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die Methode **`setHours()`** von {{jsxref("Date")}}-Instanzen ändert die Stunden, Minuten, Sekunden und/oder Millisekunden dieses Datums gemäß der Ortszeit.

{{InteractiveExample("JavaScript Demo: Date.prototype.setHours()")}}

```js interactive-example
const event = new Date("August 19, 1975 23:15:30");
event.setHours(20);

console.log(event);
// Expected output: Tue Aug 19 1975 20:15:30 GMT+0200 (CEST)
// Note: your timezone may vary

event.setHours(20, 21, 22);

console.log(event);
// Expected output: Tue Aug 19 1975 20:21:22 GMT+0200 (CEST)
```

## Syntax

```js-nolint
setHours(hoursValue)
setHours(hoursValue, minutesValue)
setHours(hoursValue, minutesValue, secondsValue)
setHours(hoursValue, minutesValue, secondsValue, msValue)
```

### Parameter

- `hoursValue`
  - : Eine Ganzzahl zwischen 0 und 23, die die Stunden angibt.
- `minutesValue` {{optional_inline}}
  - : Eine Ganzzahl zwischen 0 und 59, die die Minuten angibt.
- `secondsValue` {{optional_inline}}
  - : Eine Ganzzahl zwischen 0 und 59, die die Sekunden angibt. Wenn Sie `secondsValue` angeben, müssen Sie auch `minutesValue` angeben.
- `msValue` {{optional_inline}}
  - : Eine Ganzzahl zwischen 0 und 999, die die Millisekunden angibt. Wenn Sie `msValue` angeben, müssen Sie auch `minutesValue` und `secondsValue` angeben.

### Rückgabewert

Ändert das {{jsxref("Date")}}-Objekt direkt und gibt seinen neuen [Zeitstempel](/de/docs/Web/JavaScript/Reference/Global_Objects/Date#the_epoch_timestamps_and_invalid_date) zurück. Wenn ein Parameter `NaN` ist (oder ein anderer Wert, der wie `undefined` durch [Typumwandlung](/de/docs/Web/JavaScript/Reference/Global_Objects/Number#number_coercion) zu `NaN` wird), wird das Datum auf [Invalid Date](/de/docs/Web/JavaScript/Reference/Global_Objects/Date#the_epoch_timestamps_and_invalid_date) gesetzt und `NaN` zurückgegeben.

## Beschreibung

Wenn Sie die Parameter `minutesValue`, `secondsValue` und `msValue` nicht angeben, werden dieselben Werte verwendet, die {{jsxref("Date/getMinutes", "getMinutes()")}}, {{jsxref("Date/getSeconds", "getSeconds()")}} und {{jsxref("Date/getMilliseconds", "getMilliseconds()")}} zurückgeben.

Wenn ein angegebener Parameter außerhalb des erwarteten Bereichs liegt, werden die anderen Parameter und die Datumsinformationen im {{jsxref("Date")}}-Objekt entsprechend angepasst. Wenn Sie beispielsweise für `secondsValue` den Wert 100 angeben, werden die Minuten um 1 erhöht (`minutesValue + 1`) und für die Sekunden wird 40 verwendet.

Da `setHours()` mit der Ortszeit arbeitet, kann beim Überschreiten einer Zeitumstellung die verstrichene Zeit anders ausfallen als erwartet. Wenn durch das Setzen der Stunden beispielsweise eine Umstellung auf die Sommerzeit überschritten wird (bei der eine Stunde entfällt), ist die Differenz zwischen dem neuen und dem alten Zeitstempel eine Stunde kleiner als die nominelle Stundendifferenz. Umgekehrt führt das Überschreiten einer Umstellung zurück auf die Normalzeit (bei der eine Stunde hinzukommt) zu einer zusätzlichen Stunde. Wenn Sie das Datum um eine feste Zeitspanne ändern müssen, verwenden Sie stattdessen {{jsxref("Date/setUTCHours", "setUTCHours()")}} oder {{jsxref("Date/setTime", "setTime()")}}.

Wenn die neue Ortszeit in den Bereich einer Zeitumstellung fällt, wird der genaue Zeitpunkt nach denselben Regeln bestimmt wie bei der Option [`disambiguation: "compatible"`](/de/docs/Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime#ambiguity_and_gaps_from_local_time_to_utc_time) von `Temporal`. Das heißt: Wenn die Ortszeit zwei Zeitpunkten entspricht, wird der frühere gewählt. Wenn die Ortszeit nicht existiert (weil eine Lücke besteht), wird die Zeit um die Dauer der Lücke nach vorn verschoben.

## Beispiele

### Verwendung von setHours()

```js
const theBigDay = new Date();
theBigDay.setHours(7);
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("Date.prototype.getHours()")}}
- {{jsxref("Date.prototype.setUTCHours()")}}
