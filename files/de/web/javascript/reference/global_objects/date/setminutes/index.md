---
title: Date.prototype.setMinutes()
short-title: setMinutes()
slug: Web/JavaScript/Reference/Global_Objects/Date/setMinutes
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

Die Methode **`setMinutes()`** von {{jsxref("Date")}}-Instanzen ändert die Minuten dieses Datums gemäß der Ortszeit.

{{InteractiveExample("JavaScript Demo: Date.prototype.setMinutes()")}}

```js interactive-example
const event = new Date("August 19, 1975 23:15:30");

event.setMinutes(45);

console.log(event.getMinutes());
// Expected output: 45

console.log(event);
// Expected output: Tue Aug 19 1975 23:45:30 GMT+0200 (CEST)
// Note: your timezone may vary
```

## Syntax

```js-nolint
setMinutes(minutesValue)
setMinutes(minutesValue, secondsValue)
setMinutes(minutesValue, secondsValue, msValue)
```

### Parameter

- `minutesValue`
  - : Eine ganze Zahl zwischen 0 und 59, die die Minuten angibt.
- `secondsValue` {{optional_inline}}
  - : Eine ganze Zahl zwischen 0 und 59, die die Sekunden angibt. Wenn Sie `secondsValue` angeben, müssen Sie auch `minutesValue` angeben.
- `msValue` {{optional_inline}}
  - : Eine ganze Zahl zwischen 0 und 999, die die Millisekunden angibt. Wenn Sie `msValue` angeben, müssen Sie auch `minutesValue` und `secondsValue` angeben.

### Rückgabewert

Ändert das {{jsxref("Date")}}-Objekt direkt und gibt seinen neuen [Zeitstempel](/de/docs/Web/JavaScript/Reference/Global_Objects/Date#the_epoch_timestamps_and_invalid_date) zurück. Wenn ein Parameter `NaN` ist (oder ein anderer Wert, der [in `NaN` umgewandelt](/de/docs/Web/JavaScript/Reference/Global_Objects/Number#number_coercion) wird, etwa `undefined`), wird das Datum auf [Invalid Date](/de/docs/Web/JavaScript/Reference/Global_Objects/Date#the_epoch_timestamps_and_invalid_date) gesetzt und `NaN` zurückgegeben.

## Beschreibung

Wenn Sie die Parameter `secondsValue` und `msValue` nicht angeben, werden dieselben Werte verwendet, die {{jsxref("Date/getSeconds", "getSeconds()")}} und {{jsxref("Date/getMilliseconds", "getMilliseconds()")}} zurückgeben.

Wenn ein angegebener Parameter außerhalb des erwarteten Bereichs liegt, werden andere Parameter und die Datumsangaben im {{jsxref("Date")}}-Objekt entsprechend angepasst. Wenn Sie beispielsweise für `secondsValue` den Wert 100 angeben, werden die Minuten um 1 erhöht (`minutesValue + 1`) und für die Sekunden wird 40 verwendet.

Da `setMinutes()` mit der Ortszeit arbeitet, kann das Überschreiten einer Grenze der Sommerzeit (Daylight Saving Time, DST) zu einer anderen verstrichenen Zeit als erwartet führen. Wenn durch das Setzen der Minuten beispielsweise die Umstellung auf die Sommerzeit überschritten wird (wobei eine Stunde entfällt), ist die Differenz zwischen den Zeitstempeln des neuen und des alten Datums eine Stunde kürzer als die nominelle Zeitdifferenz. Umgekehrt führt das Überschreiten der Umstellung auf die Normalzeit (wobei eine Stunde hinzukommt) zu einer zusätzlichen Stunde. Wenn Sie das Datum um eine feste Zeitspanne verschieben müssen, sollten Sie {{jsxref("Date/setUTCMinutes", "setUTCMinutes()")}} oder {{jsxref("Date/setTime", "setTime()")}} verwenden.

Wenn die neue Ortszeit in einen Bereich fällt, in dem sich der UTC-Offset ändert, wird die genaue Zeit nach demselben Verhalten bestimmt wie bei der Option [`disambiguation: "compatible"`](/de/docs/Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime#ambiguity_and_gaps_from_local_time_to_utc_time) von `Temporal`. Das bedeutet: Entspricht die Ortszeit zwei Zeitpunkten, wird der frühere gewählt. Existiert die Ortszeit nicht (es gibt eine Lücke), wird die Zeit um die Dauer dieser Lücke vorwärts verschoben.

## Beispiele

### Verwendung von setMinutes()

```js
const theBigDay = new Date();
theBigDay.setMinutes(45);
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("Date.prototype.getMinutes()")}}
- {{jsxref("Date.prototype.setUTCMinutes()")}}
