---
title: "GamepadHapticActuator: pulse()-Methode"
short-title: pulse()
slug: Web/API/GamepadHapticActuator/pulse
l10n:
  sourceCommit: 2eb93d648e77aba083dff71b6a2e3fa115fc41e3
---

{{APIRef("Gamepad API")}}{{non-standard_header}}

Die **`pulse()`**-Methode des [`GamepadHapticActuator`](/de/docs/Web/API/GamepadHapticActuator)-Interfaces lässt die Hardware für eine bestimmte Dauer mit einer bestimmten Intensität vibrieren.

## Syntax

```js-nolint
pulse(value, duration)
```

### Parameter

- `value`
  - : Ein Double-Wert, der die Intensität des Impulses angibt. Der mögliche Wertebereich hängt vom Hardwaretyp ab, liegt aber im Allgemeinen zwischen 0.0 (keine Intensität) und 1.0 (volle Intensität).
- `duration`
  - : Ein Double-Wert, der die Dauer des Impulses in Millisekunden angibt.

> [!NOTE]
> Wiederholte Aufrufe von `pulse()` überschreiben vorherige Aufrufe, sofern diese noch laufen.

### Rückgabewert

Ein Promise, das mit dem Wert `true` erfüllt wird, wenn der Impuls erfolgreich abgeschlossen wurde.

## Beispiele

```js
const gamepad = navigator.getGamepads()[0];

gamepad.hapticActuators[0].pulse(1.0, 200);
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Gamepad API](/de/docs/Web/API/Gamepad_API)
