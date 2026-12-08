---
title: Gamepad
slug: Web/API/Gamepad
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("Gamepad API")}}

Die **`Gamepad`**-Schnittstelle der [Gamepad API](/de/docs/Web/API/Gamepad_API) definiert ein einzelnes Gamepad oder einen anderen Controller und ermöglicht den Zugriff auf Informationen wie Tastendrücke, Achsenpositionen und die ID.

Ein Gamepad-Objekt kann auf zwei Arten abgerufen werden: über die `gamepad`-Eigenschaft der Ereignisse [`gamepadconnected`](/de/docs/Web/API/Window/gamepadconnected_event) und [`gamepaddisconnected`](/de/docs/Web/API/Window/gamepaddisconnected_event) oder über einen Eintrag im Array, das die Methode [`Navigator.getGamepads()`](/de/docs/Web/API/Navigator/getGamepads) zurückgibt.

> [!NOTE]
> Die Unterstützung von Gamepad-Funktionen variiert je nach Kombination aus Plattform und Controller. Selbst wenn ein Controller eine bestimmte Funktion unterstützt (beispielsweise haptisches Feedback), wird diese Funktion für den Controller möglicherweise nicht von der Plattform unterstützt.

## Instanzeigenschaften

- [`Gamepad.axes`](/de/docs/Web/API/Gamepad/axes) {{ReadOnlyInline}}
  - : Ein Array, das die am Gerät vorhandenen Achsensteuerungen darstellt (z. B. analoge Thumbsticks).
- [`Gamepad.buttons`](/de/docs/Web/API/Gamepad/buttons) {{ReadOnlyInline}}
  - : Ein Array von [`gamepadButton`](/de/docs/Web/API/GamepadButton)-Objekten, das die am Gerät vorhandenen Tasten darstellt.
- [`Gamepad.connected`](/de/docs/Web/API/Gamepad/connected) {{ReadOnlyInline}}
  - : Ein boolescher Wert, der angibt, ob das Gamepad noch mit dem System verbunden ist.
- [`Gamepad.displayId`](/de/docs/Web/API/Gamepad/displayId) {{ReadOnlyInline}} {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : Gibt die [`VRDisplay.displayId`](/de/docs/Web/API/VRDisplay/displayId) eines zugehörigen [`VRDisplay`](/de/docs/Web/API/VRDisplay) zurück (falls zutreffend) – des `VRDisplay`, dessen angezeigte Szene das Gamepad steuert.
- [`Gamepad.hand`](/de/docs/Web/API/Gamepad/hand) {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : Ein Enum, das angibt, in welcher Hand der Controller gehalten wird oder höchstwahrscheinlich gehalten wird.
- [`Gamepad.hapticActuators`](/de/docs/Web/API/Gamepad/hapticActuators) {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : Ein Array mit [`GamepadHapticActuator`](/de/docs/Web/API/GamepadHapticActuator)-Objekten, die jeweils eine im Controller verfügbare Hardwarekomponente für haptisches Feedback darstellen.
- [`Gamepad.vibrationActuator`](/de/docs/Web/API/Gamepad/vibrationActuator) {{ReadOnlyInline}}
  - : Ein [`GamepadHapticActuator`](/de/docs/Web/API/GamepadHapticActuator)-Objekt, das eine im Controller verfügbare Hardwarekomponente für haptisches Feedback darstellt.
- [`Gamepad.id`](/de/docs/Web/API/Gamepad/id) {{ReadOnlyInline}}
  - : Eine Zeichenfolge mit Informationen zur Identifizierung des Controllers.
- [`Gamepad.index`](/de/docs/Web/API/Gamepad/index) {{ReadOnlyInline}}
  - : Eine Ganzzahl, die automatisch erhöht wird, sodass sie für jedes aktuell mit dem System verbundene Gerät eindeutig ist.
- [`Gamepad.mapping`](/de/docs/Web/API/Gamepad/mapping) {{ReadOnlyInline}}
  - : Eine Zeichenfolge, die angibt, ob der Browser die Bedienelemente des Geräts einem bekannten Layout zugeordnet hat.
- [`Gamepad.pose`](/de/docs/Web/API/Gamepad/pose) {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : Ein [`GamepadPose`](/de/docs/Web/API/GamepadPose)-Objekt, das die Positions- und Orientierungsinformationen eines WebVR-Controllers darstellt (z. B. seine Position und Ausrichtung im dreidimensionalen Raum).
- [`Gamepad.timestamp`](/de/docs/Web/API/Gamepad/timestamp) {{ReadOnlyInline}}
  - : Ein [`DOMHighResTimeStamp`](/de/docs/Web/API/DOMHighResTimeStamp), der angibt, wann die Daten für dieses Gamepad zuletzt aktualisiert wurden.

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
