---
title: Temporal.ZonedDateTime.prototype.since()
short-title: since()
slug: Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime/since
l10n:
  sourceCommit: 7103c7e6f52b954bf415419b33a961999b430f4d
---

Die Methode **`since()`** von {{jsxref("Temporal.ZonedDateTime")}}-Instanzen gibt ein neues {{jsxref("Temporal.Duration")}}-Objekt zurück, das die Dauer von einem anderen Datum mit Uhrzeit (in einer Form, die durch {{jsxref("Temporal/ZonedDateTime/from", "Temporal.ZonedDateTime.from()")}} konvertiert werden kann) bis zu diesem Datum mit Uhrzeit darstellt. Die Dauer ist positiv, wenn das andere Datum mit Uhrzeit vor diesem liegt, und negativ, wenn es danach liegt.

Diese Methode berechnet `this - other`. Um `other - this` zu berechnen, verwenden Sie die Methode {{jsxref("Temporal/ZonedDateTime/until", "until()")}}.

## Syntax

```js-nolint
since(other)
since(other, options)
```

### Parameter

- `other`
  - : Ein String, ein Objekt oder eine {{jsxref("Temporal.ZonedDateTime")}}-Instanz, die ein Datum mit Uhrzeit darstellt, das von diesem Datum mit Uhrzeit subtrahiert werden soll. Der Wert wird mit demselben Algorithmus wie bei {{jsxref("Temporal/ZonedDateTime/from", "Temporal.ZonedDateTime.from()")}} in ein `Temporal.ZonedDateTime`-Objekt umgewandelt. Er muss denselben Kalender wie `this` haben.
- `options` {{optional_inline}}
  - : Ein Objekt mit den Optionen für {{jsxref("Temporal/Duration/round", "Temporal.Duration.prototype.round()")}}, darunter `largestUnit`, `roundingIncrement`, `roundingMode` und `smallestUnit`. `largestUnit` und `smallestUnit` akzeptieren alle möglichen Einheiten. Für `largestUnit` bedeutet der Standardwert `"auto"` entweder `"hours"` oder `smallestUnit`, je nachdem, welche Einheit größer ist. Für `smallestUnit` ist der Standardwert `"nanoseconds"`. Das aktuelle Datum wird als Option `relativeTo` verwendet. Beachten Sie, dass die Verwendung von [Einheiten größer als `"hours"`](/de/docs/Web/JavaScript/Reference/Global_Objects/Temporal/Duration#calendar_durations) dazu führen kann, dass die Dauer nicht auf andere Kalender, Daten oder Zeitzonen übertragbar ist.

### Rückgabewert

Ein neues {{jsxref("Temporal.Duration")}}-Objekt, das die Dauer von `other` bis zu diesem Datum mit Uhrzeit darstellt. Die Dauer ist positiv, wenn `other` davor liegt, und negativ, wenn `other` danach liegt.

### Ausnahmen

- {{jsxref("RangeError")}}
  - : Wird in einem der folgenden Fälle ausgelöst:
    - `other` hat einen anderen Kalender als `this`.
    - Eine der Optionen ist ungültig.
    - `other` hat eine andere Zeitzone als `this`, und `largestUnit` ist `"days"` oder eine größere Einheit.

## Beschreibung

Die zurückgegebene Dauer ist eine „hybride“ Dauer. Das bedeutet, dass ihr Datumsanteil volle Kalendertage darstellt, wie sie {{jsxref("Temporal/PlainDateTime/since", "Temporal.PlainDateTime.prototype.since()")}} zurückgeben würde, während ihr Zeitanteil die tatsächlich verstrichene Zeit darstellt, wie sie {{jsxref("Temporal/Instant/since", "Temporal.Instant.prototype.since()")}} zurückgeben würde. Dieser Ansatz berücksichtigt automatisch Umstellungen zwischen Sommer- und Normalzeit und entspricht weitverbreiteten Industriestandards wie [RFC 5545 (iCalendar)](https://datatracker.ietf.org/doc/html/rfc5545). Beispiele finden Sie weiter unten.

## Beispiele

### Zeitumstellungen

Bei einer Zeitumstellung kann ein Tag mehr oder weniger als 24 Stunden haben.

```js
const start = Temporal.ZonedDateTime.from(
  "2024-11-03T01:00:00-04:00[America/New_York]",
);
const end = Temporal.ZonedDateTime.from(
  "2024-11-04T01:00:00-05:00[America/New_York]",
);
console.log(end.since(start).toString()); // PT25H
console.log(end.since(start, { largestUnit: "days" }).toString()); // P1D

const start2 = Temporal.ZonedDateTime.from(
  "2024-03-10T01:00:00-05:00[America/New_York]",
);
const end2 = Temporal.ZonedDateTime.from(
  "2024-03-11T01:00:00-04:00[America/New_York]",
);
console.log(end2.since(start2).toString()); // PT23H
console.log(end2.since(start2, { largestUnit: "days" }).toString()); // P1D
```

Deshalb besteht die zurückgegebene Dauer standardmäßig nur aus einem Zeitanteil und enthält keinen Datumsanteil. So bleibt sie eindeutig.

### Unterschiedliche Zeitzonen

Der Zeitanteil der zurückgegebenen Dauer basiert ausschließlich auf Zeitpunkten und wird nicht von Zeitzonen beeinflusst. Wenn Sie jedoch Datumseinheiten wie `day` einbeziehen möchten, müssen Anfang und Ende in derselben Zeitzone liegen.

```js
const start = Temporal.ZonedDateTime.from(
  "2024-11-03T01:00:00-04:00[America/New_York]",
);
// Peru does not use DST so its offset remains -05:00 year-round
const end = Temporal.ZonedDateTime.from(
  "2024-11-04T01:00:00-05:00[America/Lima]",
);

end.since(start); // PT25H
end.since(start, { largestUnit: "days" }); // RangeError: time zones "America/Lima" and "America/New_York" aren't compatible

end.withTimeZone("America/New_York").since(start, { largestUnit: "days" }); // P1D
end.since(start.withTimeZone("America/Lima"), { largestUnit: "days" }); // P1D1H
```

Weitere Beispiele zur Verwendung von `since()`, insbesondere mit Rundung, finden Sie unter {{jsxref("Temporal/PlainDate/since", "Temporal.PlainDate.prototype.since()")}} und {{jsxref("Temporal/PlainTime/since", "Temporal.PlainTime.prototype.since()")}}.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("Temporal.ZonedDateTime")}}
- {{jsxref("Temporal.Duration")}}
- {{jsxref("Temporal/ZonedDateTime/add", "Temporal.ZonedDateTime.prototype.add()")}}
- {{jsxref("Temporal/ZonedDateTime/subtract", "Temporal.ZonedDateTime.prototype.subtract()")}}
- {{jsxref("Temporal/ZonedDateTime/until", "Temporal.ZonedDateTime.prototype.until()")}}
