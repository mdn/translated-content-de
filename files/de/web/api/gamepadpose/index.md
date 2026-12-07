---
title: GamepadPose
slug: Web/API/GamepadPose
l10n:
  sourceCommit: 2eb93d648e77aba083dff71b6a2e3fa115fc41e3
---

{{APIRef("Gamepad API")}}{{non-standard_header}}

Das **`GamepadPose`**-Interface der [Gamepad API](/de/docs/Web/API/Gamepad_API) repräsentiert die Pose eines [WebVR](/de/docs/Web/API/WebVR_API)-Controllers zu einem bestimmten Zeitstempel. Dazu gehören Informationen über Ausrichtung, Position, Geschwindigkeit und Beschleunigung.

Auf dieses Interface kann über die Eigenschaft [`Gamepad.pose`](/de/docs/Web/API/Gamepad/pose) zugegriffen werden.

## Instanzeigenschaften

- [`GamepadPose.hasOrientation`](/de/docs/Web/API/GamepadPose/hasOrientation) {{ReadOnlyInline}} {{deprecated_inline}}
  - : Gibt einen booleschen Wert zurück, der angibt, ob das Gamepad Informationen zur Ausrichtung zurückgeben kann (`true`) oder nicht (`false`).
- [`GamepadPose.hasPosition`](/de/docs/Web/API/GamepadPose/hasPosition) {{ReadOnlyInline}} {{deprecated_inline}}
  - : Gibt einen booleschen Wert zurück, der angibt, ob das Gamepad Informationen zur Position zurückgeben kann (`true`) oder nicht (`false`).
- [`GamepadPose.position`](/de/docs/Web/API/GamepadPose/position) {{ReadOnlyInline}} {{deprecated_inline}}
  - : Gibt die Position des [`Gamepad`](/de/docs/Web/API/Gamepad) als 3D-Vektor zurück.
- [`GamepadPose.linearVelocity`](/de/docs/Web/API/GamepadPose/linearVelocity) {{ReadOnlyInline}} {{deprecated_inline}}
  - : Gibt die lineare Geschwindigkeit des [`Gamepad`](/de/docs/Web/API/Gamepad) in Metern pro Sekunde zurück.
- [`GamepadPose.linearAcceleration`](/de/docs/Web/API/GamepadPose/linearAcceleration) {{ReadOnlyInline}} {{deprecated_inline}}
  - : Gibt die lineare Beschleunigung des [`Gamepad`](/de/docs/Web/API/Gamepad) in Metern pro Sekunde zum Quadrat zurück.
- [`GamepadPose.orientation`](/de/docs/Web/API/GamepadPose/orientation) {{ReadOnlyInline}} {{deprecated_inline}}
  - : Gibt die Ausrichtung des [`Gamepad`](/de/docs/Web/API/Gamepad) als Quaternion zurück.
- [`GamepadPose.angularVelocity`](/de/docs/Web/API/GamepadPose/angularVelocity) {{ReadOnlyInline}} {{deprecated_inline}}
  - : Gibt die Winkelgeschwindigkeit des [`Gamepad`](/de/docs/Web/API/Gamepad) in Radiant pro Sekunde zurück.
- [`GamepadPose.angularAcceleration`](/de/docs/Web/API/GamepadPose/angularAcceleration) {{ReadOnlyInline}} {{deprecated_inline}}
  - : Gibt die Winkelbeschleunigung des [`Gamepad`](/de/docs/Web/API/Gamepad) in Metern pro Sekunde zum Quadrat zurück.

## Beispiele

Noch zu ergänzen.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [WebVR API](/de/docs/Web/API/WebVR_API)
- [Gamepad API](/de/docs/Web/API/Gamepad_API)
