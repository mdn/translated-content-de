---
title: "RTCInboundRtpStreamStats: Eigenschaft totalFreezesDuration"
short-title: totalFreezesDuration
slug: Web/API/RTCInboundRtpStreamStats/totalFreezesDuration
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("WebRTC")}}

Die Eigenschaft **`totalFreezesDuration`** des Dictionaries [`RTCRemoteInboundRtpStreamStats`](/de/docs/Web/API/RTCRemoteInboundRtpStreamStats) gibt in Sekunden an, wie lange das Video in diesem Stream insgesamt eingefroren war.

Ein Einfrieren wird gezählt, wenn das Intervall zwischen zwei gerenderten Frames mindestens so groß ist wie der größere der beiden Werte „das Dreifache der durchschnittlichen Dauer“ und „die durchschnittliche Dauer + 150 ms“. Die Zeit zwischen den Frames wird zu `totalFreezesDuration` addiert.

Die durchschnittliche Dauer eines Einfrierens lässt sich mit `totalFreezesDuration / freezeCount` berechnen.

> [!NOTE]
> Für Audiostreams ist diese Eigenschaft nicht definiert.

## Wert

Eine positive Zahl in Sekunden.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`freezeCount`](/de/docs/Web/API/RTCInboundRtpStreamStats/freezeCount)
