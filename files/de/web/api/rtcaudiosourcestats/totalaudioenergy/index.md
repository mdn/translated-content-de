---
title: "RTCAudioSourceStats: totalAudioEnergy-Eigenschaft"
short-title: totalAudioEnergy
slug: Web/API/RTCAudioSourceStats/totalAudioEnergy
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("WebRTC")}}

Die **`totalAudioEnergy`**-Eigenschaft des [`RTCAudioSourceStats`](/de/docs/Web/API/RTCAudioSourceStats)-Dictionary gibt die gesamte Audioenergie der Medienquelle über die Lebensdauer dieses Statistikobjekts an.

Die Gesamtenergie über einen bestimmten Zeitraum lässt sich ermitteln, indem die Werte dieser Eigenschaft aus zwei verschiedenen `getStats()`-Aufrufen voneinander subtrahiert werden.

> [!NOTE]
> Informationen zur Audioenergie von Tracks aus entfernten Quellen finden Sie unter [`RTCInboundRtpStreamStats.totalAudioEnergy`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalAudioEnergy).

## Wert

Eine Zahl, die durch Summieren der Energie jedes Samples über die Lebensdauer dieses Statistikobjekts berechnet wird.

Die Energie jedes Samples wird berechnet, indem sein Wert durch den höchsten darstellbaren Intensitätswert geteilt, das Ergebnis quadriert und anschließend mit der Dauer des Samples in Sekunden multipliziert wird.
Dies wird durch die folgende Gleichung dargestellt:

<!-- prettier-ignore-start -->
<math display="block">
  <semantics><mrow><mi>duration</mi><mo>×</mo><msup><mrow><mo>(</mo><mfrac><mi>sample_level</mi><mi>max_level</mi></mfrac><mo>)</mo></mrow><mn>2</mn></msup></mrow><annotation encoding="TeX">duration \times⁢ \left(\left(\right. \frac{sample{\_}level}{max{\_}level} \left.\right)\right)^{2}</annotation></semantics>
</math>
<!-- prettier-ignore-end -->

Wenn mehrere Audiokanäle verwendet werden, bezieht sich die Audioenergie eines Samples auf die höchste Energie aller Kanäle.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
