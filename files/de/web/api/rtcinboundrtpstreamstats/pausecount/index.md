---
title: "RTCInboundRtpStreamStats: Eigenschaft pauseCount"
short-title: pauseCount
slug: Web/API/RTCInboundRtpStreamStats/pauseCount
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("WebRTC")}}

Die Eigenschaft **`pauseCount`** des [`RTCRemoteInboundRtpStreamStats`](/de/docs/Web/API/RTCRemoteInboundRtpStreamStats)-Dictionary gibt die Gesamtzahl der Pausen an, die bei diesem Empfänger aufgetreten sind.

Eine Pause wird gezählt, wenn ein neuer Frame mehr als 5 Sekunden nach dem zuletzt gerenderten Frame gerendert wird.

Die durchschnittliche Pausendauer kann mit `totalPausesDuration / pauseCount` berechnet werden.

> [!NOTE]
> Für Audiostreams ist die Eigenschaft nicht definiert.

## Wert

Eine positive Ganzzahl.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`totalPausesDuration`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalPausesDuration)
