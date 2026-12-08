---
title: RTCAudioSourceStats
slug: Web/API/RTCAudioSourceStats
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("WebRTC")}}

Das **`RTCAudioSourceStats`**-Dictionary der [WebRTC-API](/de/docs/Web/API/WebRTC_API) stellt Statistiken zu einem Audiotrack ([`MediaStreamTrack`](/de/docs/Web/API/MediaStreamTrack)) bereit, der einem oder mehreren Sendern ([`RTCRtpSender`](/de/docs/Web/API/RTCRtpSender)) zugeordnet ist.

Sie können diese Statistiken abrufen, indem Sie den von [`RTCRtpSender.getStats()`](/de/docs/Web/API/RTCRtpSender/getStats) oder [`RTCPeerConnection.getStats()`](/de/docs/Web/API/RTCPeerConnection/getStats) zurückgegebenen [`RTCStatsReport`](/de/docs/Web/API/RTCStatsReport) durchlaufen, bis Sie einen Bericht mit dem [`type`](/de/docs/Web/API/RTCAudioSourceStats/type) `media-source` und dem [`kind`](/de/docs/Web/API/RTCAudioSourceStats/kind) `audio` finden.

> [!NOTE]
> Informationen zu Audiotracks, die von einer entfernten Quelle empfangen werden, finden Sie unter [`RTCInboundRtpStreamStats`](/de/docs/Web/API/RTCInboundRtpStreamStats).

## Instanzeigenschaften

- [`audioLevel`](/de/docs/Web/API/RTCAudioSourceStats/audioLevel){{optional_inline}}
  - : Eine Zahl, die den Audiopegel der Medienquelle angibt.
- [`totalAudioEnergy`](/de/docs/Web/API/RTCAudioSourceStats/totalAudioEnergy){{optional_inline}}
  - : Eine Zahl, die die gesamte Audioenergie der Medienquelle über die Lebensdauer des Statistikobjekts angibt.
- [`totalSamplesDuration`](/de/docs/Web/API/RTCAudioSourceStats/totalSamplesDuration){{optional_inline}}
  - : Eine Zahl, die die Gesamtdauer aller von der Medienquelle erzeugten Samples über die Lebensdauer des Statistikobjekts angibt.

### Gemeinsame Eigenschaften von Medienquellen

Die folgenden Eigenschaften sind sowohl in `RTCAudioSourceStats` als auch in [`RTCVideoSourceStats`](/de/docs/Web/API/RTCVideoSourceStats) vorhanden: <!-- RTCMediaSourceStats  -->

- [`trackIdentifier`](/de/docs/Web/API/RTCAudioSourceStats/trackIdentifier)
  - : Ein String mit dem Wert von [`id`](/de/docs/Web/API/MediaStreamTrack/id) des [`MediaStreamTrack`](/de/docs/Web/API/MediaStreamTrack), der der Audioquelle zugeordnet ist.
- [`kind`](/de/docs/Web/API/RTCAudioSourceStats/kind)
  - : Ein String, der angibt, ob dieses Objekt Statistiken für eine Videoquelle oder eine Medienquelle repräsentiert. Bei einem `RTCAudioSourceStats` ist der Wert immer `audio`.

### Gemeinsame Instanzeigenschaften

Die folgenden Eigenschaften sind allen Statistikobjekten gemeinsam. <!-- RTCStats -->

- [`id`](/de/docs/Web/API/RTCAudioSourceStats/id)
  - : Ein String, der das Objekt, das zur Erstellung dieser Statistiken überwacht wird, eindeutig identifiziert.
- [`timestamp`](/de/docs/Web/API/RTCAudioSourceStats/timestamp)
  - : Ein [`DOMHighResTimeStamp`](/de/docs/Web/API/DOMHighResTimeStamp)-Objekt, das den Zeitpunkt angibt, zu dem die Messung für dieses Statistikobjekt erfolgte.
- [`type`](/de/docs/Web/API/RTCAudioSourceStats/type)
  - : Ein String mit dem Wert `"media-source"`, der angibt, dass das Objekt eine Instanz von `RTCAudioSourceStats` oder [`RTCVideoSourceStats`](/de/docs/Web/API/RTCVideoSourceStats) ist.

## Beschreibung

Das Interface stellt Statistiken zu einer Audio-Medienquelle bereit, die einem oder mehreren Sendern zugeordnet ist.
Dazu gehört der aktuelle Audiopegel, gemittelt über einen kurzen, von der Implementierung abhängigen Zeitraum.

Die Statistiken enthalten außerdem die aufsummierte Gesamtenergie und die Gesamtdauer der Samples zu einem bestimmten Zeitpunkt.
Anhand dieser Gesamtwerte lässt sich der durchschnittliche Audiopegel über die Lebensdauer des Statistikobjekts ermitteln.
Mit der folgenden Formel können Sie einen quadratischen Mittelwert (RMS) in denselben Einheiten wie `audioLevel` berechnen:

<!-- prettier-ignore-start -->
<math display="block">
  <semantics><msqrt><mfrac><mi>totalAudioEnergy</mi><mi>totalSamplesDuration</mi></mfrac></msqrt><annotation encoding="TeX">\sqrt{\frac{totalAudioEnergy}{totalSamplesDuration}}</annotation></semantics>
</math>
<!-- prettier-ignore-end -->

Sie können die aufsummierten Gesamtwerte auch verwenden, um den durchschnittlichen Audiopegel über einen beliebigen Zeitraum zu berechnen.

Die gesamte Audioenergie des Statistikobjekts wird berechnet, indem die Energie jedes Samples über die Lebensdauer des Statistikobjekts addiert wird. Die Gesamtdauer ergibt sich entsprechend aus der Addition der Dauer jedes Samples.
Die Energie jedes Samples wird mit der folgenden Formel bestimmt. Dabei ist `sample_level` der Pegel des Samples, `max_level` der höchste kodierbare Intensitätswert und `duration` die Dauer des Samples in Sekunden:

<!-- prettier-ignore-start -->
<math display="block">
  <semantics><mrow><mi>duration</mi><mo>×</mo><msup><mrow><mo>(</mo><mfrac><mi>sample_level</mi><mi>max_level</mi></mfrac><mo>)</mo></mrow><mn>2</mn></msup></mrow><annotation encoding="TeX">duration \times⁢ \left(\left(\right. \frac{sample{\_}level}{max{\_}level} \left.\right)\right)^{2}</annotation></semantics>
</math>
<!-- prettier-ignore-end -->

Der durchschnittliche Audiopegel zwischen zwei verschiedenen `getStats()`-Aufrufen lässt sich für einen beliebigen Zeitraum mit der folgenden Gleichung berechnen:

<!-- prettier-ignore-start -->
<math display="block">
  <semantics><msqrt><mfrac><mrow><msub><mi>totalAudioEnergy</mi><mn>2</mn></msub><mo>-</mo><msub><mi>totalAudioEnergy</mi><mn>1</mn></msub></mrow><mrow><msub><mi>totalSamplesDuration</mi><mn>2</mn></msub><mo>-</mo><msub><mi>totalSamplesDuration</mi><mn>1</mn></msub></mrow></mfrac></msqrt><annotation encoding="TeX">\sqrt{\frac{\left(totalAudioEnergy\right)_{2} - \left(totalAudioEnergy\right)_{1}}{\left(totalSamplesDuration\right)_{2} - \left(totalSamplesDuration\right)_{1}}}</annotation></semantics>
</math>
<!-- prettier-ignore-end -->

## Beispiele

Dieses Beispiel zeigt, wie Sie das von `RTCRtpSender.getStats()` zurückgegebene Statistikobjekt durchlaufen können, um die Statistiken der Audioquelle abzurufen und anschließend `audioLevel` auszulesen.

```js
// where sender is an RTCRtpSender
const stats = await sender.getStats();
let audioSourceStats = null;

for (const report of stats.values()) {
  if (report.type === "media-source" && report.kind === "audio") {
    audioSourceStats = report;
    break;
  }
}

const audioLevel = audioSourceStats?.audioLevel;
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
