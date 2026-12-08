---
title: "RTCAudioSourceStats: Eigenschaft totalAudioEnergy"
short-title: totalAudioEnergy
slug: Web/API/RTCAudioSourceStats/totalAudioEnergy
l10n:
  sourceCommit: 4c23de03632aa63d3de45b736aff5fb86ec42bda
---

{{APIRef("WebRTC")}}

Die Eigenschaft **`totalAudioEnergy`** des [`RTCAudioSourceStats`](/de/docs/Web/API/RTCAudioSourceStats)-Dictionaries gibt die gesamte Audioenergie der Medienquelle während der Lebensdauer dieses Statistikobjekts an.

> [!NOTE]
> Informationen zur Audioenergie von Tracks aus entfernten Quellen finden Sie unter [`RTCInboundRtpStreamStats.totalAudioEnergy`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalAudioEnergy).

## Wert

Eine Zahl.

## Beschreibung

Der Wert von `totalAudioEnergy` ist die Summe der Energie aller Audiosamples (jeweils eine einzelne Messung des Schallpegels), die die Medienquelle während der Lebensdauer dieses Statistikobjekts erzeugt hat.

Um die Energie eines Samples zu berechnen, teilen Sie dessen Wert durch den größten darstellbaren Amplitudenwert, also den höchsten Wert, den das Audioformat darstellen kann. Quadrieren Sie anschließend das Ergebnis und multiplizieren Sie es mit der Dauer des Samples in Sekunden. In der folgenden Gleichung steht `sample_level` für den Wert des Samples, `max_level` für den größten darstellbaren Amplitudenwert und `duration` für die Dauer des Samples in Sekunden:

<!-- prettier-ignore-start -->
<math display="block">
  <semantics><mrow><mi>duration</mi><mo>×</mo><msup><mrow><mo>(</mo><mfrac><mi>sample_level</mi><mi>max_level</mi></mfrac><mo>)</mo></mrow><mn>2</mn></msup></mrow><annotation encoding="TeX">duration \times⁢ \left(\left(\right. \frac{sample{\_}level}{max{\_}level} \left.\right)\right)^{2}</annotation></semantics>
</math>
<!-- prettier-ignore-end -->

Wenn das Audio mehr als einen Kanal hat, entspricht die Energie eines Samples dem höchsten Energiewert unter seinen Kanälen.

Da es sich um einen fortlaufend aufsummierten Wert handelt, können Sie die Energie für einen bestimmten Zeitraum ermitteln, indem Sie die Werte aus zwei verschiedenen Aufrufen von [`getStats()`](/de/docs/Web/API/RTCPeerConnection/getStats) voneinander subtrahieren. Zusammen mit [`totalSamplesDuration`](/de/docs/Web/API/RTCAudioSourceStats/totalSamplesDuration) können Sie den Wert außerdem verwenden, um den durchschnittlichen Audiopegel während der Lebensdauer des Statistikobjekts oder zwischen zwei Aufrufen von `getStats()` zu berechnen. Die Formeln finden Sie in der [Beschreibung von `RTCAudioSourceStats`](/de/docs/Web/API/RTCAudioSourceStats#description).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
