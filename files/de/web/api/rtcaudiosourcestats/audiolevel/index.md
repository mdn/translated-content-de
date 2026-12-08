---
title: "RTCAudioSourceStats: audioLevel-Eigenschaft"
short-title: audioLevel
slug: Web/API/RTCAudioSourceStats/audioLevel
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("WebRTC")}}

Die **`audioLevel`**-Eigenschaft des [`RTCAudioSourceStats`](/de/docs/Web/API/RTCAudioSourceStats)-Dictionary gibt den Audiopegel der Medienquelle an.

Der Pegel wird über ein kurzes, von der Implementierung abhängiges Intervall gemittelt. Alternativ können Sie den durchschnittlichen Audiopegel über eine beliebige Dauer mit dem Algorithmus berechnen, der in der [Beschreibung von `RTCAudioSourceStats`](/de/docs/Web/API/RTCAudioSourceStats#description) erläutert wird.

> [!NOTE]
> Informationen zu den Audiopegeln von Tracks aus entfernten Quellen finden Sie unter [`RTCInboundRtpStreamStats.audioLevel`](/de/docs/Web/API/RTCInboundRtpStreamStats/audioLevel).

## Wert

Eine Zahl zwischen 0 und 1 (lineare Skala). Dabei entspricht 1,0 einem Pegel von 0 dBov ([Dezibel relativ zum digitalen Vollaussteuerungspegel (DBFS)](https://en.wikipedia.org/wiki/DBFS)), 0 entspricht Stille und 0,5 entspricht einer Änderung des [Schalldruckpegels](https://en.wikipedia.org/wiki/Sound_pressure#Sound_pressure_level) um etwa 6 dB SPL gegenüber 0 dBov.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
