---
title: "RTCInboundRtpStreamStats: Eigenschaft freezeCount"
short-title: freezeCount
slug: Web/API/RTCInboundRtpStreamStats/freezeCount
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("WebRTC")}}

Die Eigenschaft **`freezeCount`** des Dictionaries [`RTCInboundRtpStreamStats`](/de/docs/Web/API/RTCInboundRtpStreamStats) gibt an, wie oft das Video bei diesem Empfänger insgesamt eingefroren ist.

Ein Einfrieren wird gezählt, wenn der Abstand zwischen zwei gerenderten Frames mindestens so groß ist wie der größere der beiden Werte „das Dreifache der durchschnittlichen Dauer“ und „die durchschnittliche Dauer + 150 ms“. Dadurch wird sichergestellt, dass die Verzögerung, ab der der Zähler erhöht wird, angemessen mit der Bildrate skaliert.

> [!NOTE]
> Für Audiostreams ist der Wert undefiniert.

## Wert

Eine positive Ganzzahl.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`totalFreezesDuration`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalFreezesDuration)
