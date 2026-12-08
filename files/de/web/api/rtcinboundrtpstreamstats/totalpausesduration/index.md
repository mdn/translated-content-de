---
title: "RTCInboundRtpStreamStats: Eigenschaft totalPausesDuration"
short-title: totalPausesDuration
slug: Web/API/RTCInboundRtpStreamStats/totalPausesDuration
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("WebRTC")}}

Die Eigenschaft **`totalPausesDuration`** des Dictionary [`RTCRemoteInboundRtpStreamStats`](/de/docs/Web/API/RTCRemoteInboundRtpStreamStats) gibt in Sekunden an, wie lange das Video in diesem Stream insgesamt pausiert hat.

Eine Pause wird gezählt, wenn ein neuer Frame mehr als 5 Sekunden nach dem vorherigen Frame gerendert wird. Die Zeit zwischen diesen Frames wird zu `totalPausesDuration` addiert.

Die durchschnittliche Pausendauer kann mit `totalPausesDuration / pauseCount` berechnet werden.

> [!NOTE]
> Für Audio-Streams ist die Eigenschaft undefiniert.

## Wert

Eine positive Zahl in Sekunden.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`pauseCount`](/de/docs/Web/API/RTCInboundRtpStreamStats/pauseCount)
