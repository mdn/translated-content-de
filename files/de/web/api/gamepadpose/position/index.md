---
title: "GamepadPose: position-Eigenschaft"
short-title: position
slug: Web/API/GamepadPose/position
l10n:
  sourceCommit: 2eb93d648e77aba083dff71b6a2e3fa115fc41e3
---

{{APIRef("WebVR API")}}{{non-standard_header}}

Die schreibgeschützte Eigenschaft **`position`** der Schnittstelle [`GamepadPose`](/de/docs/Web/API/GamepadPose) gibt die Position des [`Gamepad`](/de/docs/Web/API/Gamepad) als 3D-Vektor zurück.

Das Koordinatensystem ist wie folgt definiert:

- Die positive X-Richtung zeigt nach rechts aus Sicht der Person.
- Die positive Y-Richtung zeigt nach oben.
- Die positive Z-Richtung zeigt hinter die Person.

Positionen werden in Metern von einem Ursprungspunkt aus gemessen – dieser Punkt entspricht der Position, an der der Sensor zum ersten Mal ausgelesen wurde.

## Wert

Ein {{jsxref("Float32Array")}} oder `null`, wenn das Gamepad keine Positionsdaten bereitstellen kann.

> [!NOTE]
> User Agents können durch bestimmte Techniken emulierte Positionswerte bereitstellen. In diesem Fall sollten sie [`GamepadPose.hasPosition`](/de/docs/Web/API/GamepadPose/hasPosition) dennoch als false melden.

## Beispiele

Noch festzulegen

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [WebVR API](/de/docs/Web/API/WebVR_API)
- [Gamepad API](/de/docs/Web/API/Gamepad_API)
