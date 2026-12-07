---
title: "Gamepad: hapticActuators-Eigenschaft"
short-title: hapticActuators
slug: Web/API/Gamepad/hapticActuators
l10n:
  sourceCommit: 2eb93d648e77aba083dff71b6a2e3fa115fc41e3
---

{{APIRef("Gamepad")}}{{non-standard_header}}

Die schreibgeschützte Eigenschaft **`hapticActuators`** des [`Gamepad`](/de/docs/Web/API/Gamepad)-Interfaces gibt ein Array mit [`GamepadHapticActuator`](/de/docs/Web/API/GamepadHapticActuator)-Objekten zurück. Jedes dieser Objekte repräsentiert Hardware für haptisches Feedback, die auf dem Controller verfügbar ist.

## Wert

Ein Array mit [`GamepadHapticActuator`](/de/docs/Web/API/GamepadHapticActuator)-Objekten.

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
