---
title: GamepadHapticActuator
slug: Web/API/GamepadHapticActuator
l10n:
  sourceCommit: 2eb93d648e77aba083dff71b6a2e3fa115fc41e3
---

{{APIRef("Gamepad API")}}

Die **`GamepadHapticActuator`**-Schnittstelle der [Gamepad API](/de/docs/Web/API/Gamepad_API) repräsentiert Hardware im Controller, die dem Benutzer haptisches Feedback gibt (sofern vorhanden), meist in Form von Vibrationen.

Auf diese Schnittstelle kann über die Eigenschaft [`Gamepad.hapticActuators`](/de/docs/Web/API/Gamepad/hapticActuators) zugegriffen werden.

## Instanzeigenschaften

- [`GamepadHapticActuator.effects`](/de/docs/Web/API/GamepadHapticActuator/effects) {{ReadOnlyInline}} {{experimental_inline}}
  - : Gibt ein Array mit Aufzählungswerten zurück, die die verschiedenen vom Aktuator unterstützten haptischen Effekte repräsentieren.
- [`GamepadHapticActuator.type`](/de/docs/Web/API/GamepadHapticActuator/type) {{deprecated_inline}} {{ReadOnlyInline}} {{non-standard_inline}}
  - : Gibt einen Aufzählungswert zurück, der den Typ der haptischen Hardware repräsentiert. Diese Eigenschaft ist veraltet: Verwenden Sie `GamepadHapticActuator.effects`, um die Unterstützung für Effekte zu ermitteln.

## Instanzmethoden

- [`GamepadHapticActuator.playEffect()`](/de/docs/Web/API/GamepadHapticActuator/playEffect)
  - : Veranlasst die Hardware, einen bestimmten Vibrationseffekt wiederzugeben.
- [`GamepadHapticActuator.pulse()`](/de/docs/Web/API/GamepadHapticActuator/pulse) {{deprecated_inline}}
  - : Lässt die Hardware für eine festgelegte Dauer mit einer bestimmten Intensität vibrieren.
- [`GamepadHapticActuator.reset()`](/de/docs/Web/API/GamepadHapticActuator/reset)
  - : Stoppt einen aktiven Vibrationseffekt der Hardware.

## Beispiele

```js
const gamepad = navigator.getGamepads()[0];

gamepad.hapticActuators[0].pulse(1.0, 200);

gamepad.vibrationActuator.playEffect("dual-rumble", {
  startDelay: 0,
  duration: 200,
  weakMagnitude: 1.0,
  strongMagnitude: 1.0,
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Gamepad API](/de/docs/Web/API/Gamepad_API)
