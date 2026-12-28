---
title: "GPUDeviceLostInfo: reason-Eigenschaft"
short-title: reason
slug: Web/API/GPUDeviceLostInfo/reason
l10n:
  sourceCommit: 12b3a59ab7fd10d840c9b5e398066e4b73f6041d
---

{{APIRef("WebGPU API")}}{{SecureContext_Header}}{{AvailableInWorkers}}

Die schreibgeschützte Eigenschaft **`reason`** der Schnittstelle [`GPUDeviceLostInfo`](/de/docs/Web/API/GPUDeviceLostInfo) gibt eine Zeichenfolge zurück, die angibt, warum das Gerät verloren ging.

## Wert

Ein Aufzählungswert, der einer der folgenden sein kann:

- `"destroyed"`
  - : Das Gerät wurde durch einen Aufruf von [`GPUDevice.destroy()`](/de/docs/Web/API/GPUDevice/destroy) zerstört.
- `"unknown"`
  - : Das Gerät ging aus einem anderen Grund verloren. Dazu gehört auch der Fall, dass das von [`GPUAdapter.requestDevice()`](/de/docs/Web/API/GPUAdapter/requestDevice) zurückgegebene Promise mit einem Gerät erfüllt wird, das bereits verloren ist.

## Beispiele

Ein Beispiel finden Sie auf der Seite zu [`GPUDevice.lost`](/de/docs/Web/API/GPUDevice/lost#examples).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Die [WebGPU API](/de/docs/Web/API/WebGPU_API)
