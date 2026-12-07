---
title: Gamepad
slug: Web/API/Gamepad
l10n:
  sourceCommit: 2eb93d648e77aba083dff71b6a2e3fa115fc41e3
---

{{APIRef("Gamepad API")}}

Das **`Gamepad`**-Interface der [Gamepad API](/de/docs/Web/API/Gamepad_API) repräsentiert ein einzelnes Gamepad oder einen anderen Controller und ermöglicht den Zugriff auf Informationen wie Tastendrücke, Achsenpositionen und die ID.

Ein Gamepad-Objekt kann auf zwei Arten abgerufen werden: über die `gamepad`-Eigenschaft der Ereignisse [`gamepadconnected`](/de/docs/Web/API/Window/gamepadconnected_event) und [`gamepaddisconnected`](/de/docs/Web/API/Window/gamepaddisconnected_event) oder über einen Eintrag im Array, das die Methode [`Navigator.getGamepads()`](/de/docs/Web/API/Navigator/getGamepads) zurückgibt.

> [!NOTE]
> Die Unterstützung von Gamepad-Funktionen variiert je nach Kombination aus Plattform und Controller. Selbst wenn ein Controller eine bestimmte Funktion unterstützt (z. B. haptisches Feedback), wird sie von der Plattform für diesen Controller möglicherweise nicht unterstützt.

## Instanzeigenschaften

- [`Gamepad.axes`](/de/docs/Web/API/Gamepad/axes) {{ReadOnlyInline}}
  - : Ein Array, das die Achsensteuerungen des Geräts repräsentiert (z. B. analoge Steuersticks).
- [`Gamepad.buttons`](/de/docs/Web/API/Gamepad/buttons) {{ReadOnlyInline}}
  - : Ein Array von [`gamepadButton`](/de/docs/Web/API/GamepadButton)-Objekten, die die Tasten des Geräts repräsentieren.
- [`Gamepad.connected`](/de/docs/Web/API/Gamepad/connected) {{ReadOnlyInline}}
  - : Ein boolescher Wert, der angibt, ob das Gamepad noch mit dem System verbunden ist.
- [`Gamepad.displayId`](/de/docs/Web/API/Gamepad/displayId) {{ReadOnlyInline}} {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : Gibt die [`VRDisplay.displayId`](/de/docs/Web/API/VRDisplay/displayId) eines zugehörigen [`VRDisplay`](/de/docs/Web/API/VRDisplay) zurück (falls zutreffend) – des `VRDisplay`, dessen angezeigte Szene vom Gamepad gesteuert wird.
- [`Gamepad.hand`](/de/docs/Web/API/Gamepad/hand) {{ReadOnlyInline}} {{deprecated_inline}}
  - : Ein Enum-Wert, der angibt, in welcher Hand der Controller gehalten wird oder wahrscheinlich gehalten wird.
- [`Gamepad.hapticActuators`](/de/docs/Web/API/Gamepad/hapticActuators) {{ReadOnlyInline}} {{deprecated_inline}}
  - : Ein Array von [`GamepadHapticActuator`](/de/docs/Web/API/GamepadHapticActuator)-Objekten, die jeweils eine auf dem Controller verfügbare Hardwarekomponente für haptisches Feedback repräsentieren.
- [`Gamepad.vibrationActuator`](/de/docs/Web/API/Gamepad/vibrationActuator) {{ReadOnlyInline}}
  - : Ein [`GamepadHapticActuator`](/de/docs/Web/API/GamepadHapticActuator)-Objekt, das eine auf dem Controller verfügbare Hardwarekomponente für haptisches Feedback repräsentiert.
- [`Gamepad.id`](/de/docs/Web/API/Gamepad/id) {{ReadOnlyInline}}
  - : Eine Zeichenfolge mit Informationen zur Identifizierung des Controllers.
- [`Gamepad.index`](/de/docs/Web/API/Gamepad/index) {{ReadOnlyInline}}
  - : Eine Ganzzahl, die automatisch erhöht wird, sodass sie für jedes aktuell mit dem System verbundene Gerät eindeutig ist.
- [`Gamepad.mapping`](/de/docs/Web/API/Gamepad/mapping) {{ReadOnlyInline}}
  - : Eine Zeichenfolge, die angibt, ob der Browser die Steuerelemente des Geräts einem bekannten Layout zugeordnet hat.
- [`Gamepad.pose`](/de/docs/Web/API/Gamepad/pose) {{ReadOnlyInline}} {{deprecated_inline}}
  - : Ein [`GamepadPose`](/de/docs/Web/API/GamepadPose)-Objekt, das die Positions- und Orientierungsdaten eines WebVR-Controllers repräsentiert (z. B. seine Position und Ausrichtung im dreidimensionalen Raum).
- [`Gamepad.timestamp`](/de/docs/Web/API/Gamepad/timestamp) {{ReadOnlyInline}}
  - : Ein [`DOMHighResTimeStamp`](/de/docs/Web/API/DOMHighResTimeStamp), der angibt, wann die Daten dieses Gamepads zuletzt aktualisiert wurden.

## Beispiel

```js
window.addEventListener("gamepadconnected", (e) => {
  console.log(
    "Gamepad connected at index %d: %s. %d buttons, %d axes.",
    e.gamepad.index,
    e.gamepad.id,
    e.gamepad.buttons.length,
    e.gamepad.axes.length,
  );
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Verwendung der Gamepad API](/de/docs/Web/API/Gamepad_API/Using_the_Gamepad_API)
- [Gamepad API](/de/docs/Web/API/Gamepad_API)
