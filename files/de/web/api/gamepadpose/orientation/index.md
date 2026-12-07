---
title: "GamepadPose: orientation-Eigenschaft"
short-title: orientation
slug: Web/API/GamepadPose/orientation
l10n:
  sourceCommit: 2eb93d648e77aba083dff71b6a2e3fa115fc41e3
---

{{APIRef("WebVR API")}}{{non-standard_header}}

Die schreibgeschützte Eigenschaft **`orientation`** der Schnittstelle [`GamepadPose`](/de/docs/Web/API/GamepadPose) gibt die Ausrichtung des [`Gamepad`](/de/docs/Web/API/Gamepad) als Quaternion-Wert zurück.

Der Wert ist ein {{jsxref("Float32Array")}} und besteht aus den folgenden Werten:

- pitch — Drehung um die X-Achse.
- yaw — Drehung um die Y-Achse.
- roll — Drehung um die Z-Achse.
- w — die vierte Dimension (normalerweise 1).

Der yaw-Wert der Ausrichtung (Drehung um die Y-Achse) ist relativ zum anfänglichen yaw-Wert des Sensors, als dieser zum ersten Mal ausgelesen wurde.

## Wert

Ein {{jsxref("Float32Array")}} oder `null`, wenn der VR-Sensor keine Ausrichtungsdaten bereitstellen kann.

## Beispiele

Noch zu ergänzen.

> [!NOTE]
> Eine Ausrichtung von `{ x: 0, y: 0, z: 0, w: 1 }` gilt als „nach vorne“ gerichtet.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [WebVR API](/de/docs/Web/API/WebVR_API)
- [Gamepad API](/de/docs/Web/API/Gamepad_API)
