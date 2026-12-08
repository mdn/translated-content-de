---
title: "RTCAudioSourceStats: Eigenschaft totalSamplesDuration"
short-title: totalSamplesDuration
slug: Web/API/RTCAudioSourceStats/totalSamplesDuration
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("WebRTC")}}

Die Eigenschaft **`totalSamplesDuration`** des Dictionaries [`RTCAudioSourceStats`](/de/docs/Web/API/RTCAudioSourceStats) gibt die Gesamtdauer aller Samples an, die die Medienquelle während der Lebensdauer dieses Statistikobjekts erzeugt hat, in Sekunden.
Samples, die verworfen wurden, bevor sie diese Medienquelle erreichten, sind nicht enthalten. <!-- Dropped samples in `droppedSamplesDuration`; not implemented -->

Zusammen mit [`totalAudioEnergy`](/de/docs/Web/API/RTCAudioSourceStats/totalAudioEnergy) kann dieser Wert verwendet werden, um einen [durchschnittlichen Audiopegel über verschiedene Zeitintervalle](/de/docs/Web/API/RTCAudioSourceStats#description) zu berechnen.

> [!NOTE]
> Informationen zur Audiodauer von Tracks aus entfernten Quellen finden Sie unter [`RTCInboundRtpStreamStats.totalSamplesDuration`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalSamplesDuration).

## Wert

Eine Zahl, die die Gesamtdauer aller Samples angibt, die diese Quelle während der Lebensdauer dieses Statistikobjekts erzeugt hat, in Sekunden.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
