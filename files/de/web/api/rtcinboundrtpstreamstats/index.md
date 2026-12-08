---
title: RTCInboundRtpStreamStats
slug: Web/API/RTCInboundRtpStreamStats
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("WebRTC")}}

Das **`RTCInboundRtpStreamStats`**-Dictionary der [WebRTC-API](/de/docs/Web/API/WebRTC_API) dient dazu, Statistiken über den Empfang eines RTP-Streams auf der lokalen Seite einer [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) bereitzustellen.

Sie können diese Statistiken abrufen, indem Sie über den [`RTCStatsReport`](/de/docs/Web/API/RTCStatsReport) iterieren, den [`RTCPeerConnection.getStats()`](/de/docs/Web/API/RTCPeerConnection/getStats) oder [`RTCRtpReceiver.getStats()`](/de/docs/Web/API/RTCRtpReceiver/getStats) zurückgibt, bis Sie einen Bericht finden, dessen [`type`](/de/docs/Web/API/RTCInboundRtpStreamStats/type) `inbound-rtp` ist.

## Instanzeigenschaften

- [`audioLevel`](/de/docs/Web/API/RTCInboundRtpStreamStats/audioLevel)
  - : Eine Zahl, die den Audiopegel des empfangenen Tracks angibt.
    _Für Videostreams nicht definiert._
- [`bytesReceived`](/de/docs/Web/API/RTCInboundRtpStreamStats/bytesReceived)
  - : Eine positive ganze Zahl, die angibt, wie viele Bytes für diese Medienquelle bisher insgesamt empfangen wurden.
- [`concealedSamples`](/de/docs/Web/API/RTCInboundRtpStreamStats/concealedSamples)
  - : Eine positive ganze Zahl, die angibt, wie viele Samples ersetzt werden mussten, weil die Pakete, in denen sie enthalten waren, verloren gingen oder zu spät für die Wiedergabe eintrafen.
    _Für Videostreams nicht definiert._
- [`concealmentEvents`](/de/docs/Web/API/RTCInboundRtpStreamStats/concealmentEvents)
  - : Eine positive ganze Zahl, die angibt, wie viele Concealment-Ereignisse aufgetreten sind. Dabei werden alle unmittelbar auf ein nicht ersetztes Sample folgenden, aufeinanderfolgenden ersetzten Samples als ein Ereignis gezählt.
    _Für Videostreams nicht definiert._
- [`estimatedPlayoutTimestamp`](/de/docs/Web/API/RTCInboundRtpStreamStats/estimatedPlayoutTimestamp) {{experimental_inline}}
  - : Ein [`DOMHighResTimeStamp`](/de/docs/Web/API/DOMHighResTimeStamp), der den geschätzten Wiedergabezeitpunkt des Tracks dieses Receivers angibt.
- [`fecPacketsDiscarded`](/de/docs/Web/API/RTCInboundRtpStreamStats/fecPacketsDiscarded)
  - : Eine positive ganze Zahl, die angibt, wie viele RTP-Pakete für Forward Error Correction (FEC) für diese Quelle empfangen wurden, deren Fehlerkorrektur-Nutzdaten jedoch verworfen wurden.
- [`fecPacketsReceived`](/de/docs/Web/API/RTCInboundRtpStreamStats/fecPacketsReceived)
  - : Eine positive ganze Zahl, die angibt, wie viele Pakete für Forward Error Correction (FEC) für diese Quelle insgesamt empfangen wurden.
- [`frameHeight`](/de/docs/Web/API/RTCInboundRtpStreamStats/frameHeight)
  - : Eine positive ganze Zahl, die die Höhe des zuletzt dekodierten Frames in Pixeln angibt.
    _Für Audiostreams und vor dem Dekodieren des ersten Frames nicht definiert._
- [`framesAssembledFromMultiplePackets`](/de/docs/Web/API/RTCInboundRtpStreamStats/framesAssembledFromMultiplePackets) {{experimental_inline}}
  - : Eine positive ganze Zahl, die angibt, wie viele korrekt dekodierte Frames dieses RTP-Streams insgesamt aus mehr als einem RTP-Paket bestehen.
    _Für Audiostreams nicht definiert._
- [`framesDecoded`](/de/docs/Web/API/RTCInboundRtpStreamStats/framesDecoded)
  - : Eine große ganze Zahl, die angibt, wie viele Videoframes für diese Medienquelle bisher insgesamt korrekt dekodiert wurden. Dies ist die Anzahl der Frames, die dargestellt worden wären, wenn keiner verworfen worden wäre.
    _Für Audiostreams nicht definiert._
- [`framesPerSecond`](/de/docs/Web/API/RTCInboundRtpStreamStats/framesPerSecond)
  - : Eine positive ganze Zahl, die angibt, wie viele Frames in der letzten Sekunde dekodiert wurden.
    _Für Audiostreams nicht definiert._
- [`framesReceived`](/de/docs/Web/API/RTCInboundRtpStreamStats/framesReceived)
  - : Eine positive ganze Zahl, die angibt, wie viele vollständige Frames über diesen RTP-Stream insgesamt empfangen wurden.
    _Für Audiostreams nicht definiert._
- [`frameWidth`](/de/docs/Web/API/RTCInboundRtpStreamStats/frameWidth)
  - : Eine positive ganze Zahl, die die Breite des zuletzt dekodierten Frames in Pixeln angibt.
    _Für Audiostreams und vor dem Dekodieren des ersten Frames nicht definiert._
- [`freezeCount`](/de/docs/Web/API/RTCInboundRtpStreamStats/freezeCount)
  - : Eine positive ganze Zahl, die angibt, wie oft das Video bei diesem Receiver insgesamt eingefroren ist.
    _Für Audiostreams nicht definiert._
- [`headerBytesReceived`](/de/docs/Web/API/RTCInboundRtpStreamStats/headerBytesReceived)
  - : Eine positive ganze Zahl, die angibt, wie viele Bytes an RTP-Headern und Padding für diese SSRC insgesamt empfangen wurden, einschließlich erneuter Übertragungen.
- [`insertedSamplesForDeceleration`](/de/docs/Web/API/RTCInboundRtpStreamStats/insertedSamplesForDeceleration)
  - : Eine positive ganze Zahl, die angibt, wie viele Samples eingefügt wurden, um die Wiedergabe aus dem Jitter-Puffer zu verlangsamen.
    _Für Videostreams nicht definiert._
- [`jitterBufferDelay`](/de/docs/Web/API/RTCInboundRtpStreamStats/jitterBufferDelay)
  - : Eine Zahl, die die aufsummierte Verweildauer aller Audiosamples und vollständigen Videoframes im Jitter-Puffer in Sekunden angibt.
- [`jitterBufferEmittedCount`](/de/docs/Web/API/RTCInboundRtpStreamStats/jitterBufferEmittedCount)
  - : Eine positive ganze Zahl, die angibt, wie viele Audiosamples und/oder Videoframes den Jitter-Puffer insgesamt verlassen haben.
- [`jitterBufferMinimumDelay`](/de/docs/Web/API/RTCInboundRtpStreamStats/jitterBufferMinimumDelay)
  - : Eine Zahl, die die minimale Verzögerung angibt, die allein aufgrund von Netzwerkeigenschaften wie Jitter und Paketverlust erreichbar sein könnte.
- [`jitterBufferTargetDelay`](/de/docs/Web/API/RTCInboundRtpStreamStats/jitterBufferTargetDelay)
  - : Eine Zahl, die die aufsummierte Zielverzögerung des Jitter-Puffers angibt.
- [`keyFramesDecoded`](/de/docs/Web/API/RTCInboundRtpStreamStats/keyFramesDecoded)
  - : Eine positive ganze Zahl, die angibt, wie viele Keyframes für diesen RTP-Medienstream insgesamt erfolgreich dekodiert wurden.
    _Für Audiostreams nicht definiert._
- [`lastPacketReceivedTimestamp`](/de/docs/Web/API/RTCInboundRtpStreamStats/lastPacketReceivedTimestamp)
  - : Ein [`DOMHighResTimeStamp`](/de/docs/Web/API/DOMHighResTimeStamp), der angibt, wann das letzte Paket für diese Quelle empfangen wurde.
    Die Eigenschaft [`timestamp`](/de/docs/Web/API/RTCInboundRtpStreamStats/timestamp) gibt dagegen an, wann das Statistikobjekt erstellt wurde.
- [`mid`](/de/docs/Web/API/RTCInboundRtpStreamStats/mid)
  - : Ein String, der die Zuordnung von Quelle und Ziel des Transceiver-Streams eindeutig identifiziert.
    Dies ist der Wert der entsprechenden Eigenschaft [`RTCRtpTransceiver.mid`](/de/docs/Web/API/RTCRtpTransceiver/mid). Ist dieser Wert null, ist die Statistikeigenschaft nicht vorhanden.
- [`packetsDiscarded`](/de/docs/Web/API/RTCInboundRtpStreamStats/packetsDiscarded)
  - : Eine positive ganze Zahl, die angibt, wie viele RTP-Pakete der Jitter-Puffer aufgrund zu früher oder zu später Ankunft insgesamt verworfen hat.
- [`pauseCount`](/de/docs/Web/API/RTCInboundRtpStreamStats/pauseCount)
  - : Eine positive ganze Zahl, die angibt, wie viele Videopausen bei diesem Receiver aufgetreten sind.
    _Für Audiostreams nicht definiert._
- [`playoutId`](/de/docs/Web/API/RTCInboundRtpStreamStats/playoutId) {{experimental_inline}}
  - : Ein String, der die zugehörigen [`RTCAudioPlayoutStats`](/de/docs/Web/API/RTCAudioPlayoutStats) für einen Audiostream identifiziert.
    _Für Videostreams nicht definiert._
- [`remoteId`](/de/docs/Web/API/RTCInboundRtpStreamStats/remoteId)
  - : Ein String, der das [`RTCRemoteOutboundRtpStreamStats`](/de/docs/Web/API/RTCRemoteOutboundRtpStreamStats)-Objekt identifiziert, das Statistiken für die Gegenstelle zu derselben SSRC bereitstellt.
    Diese ID bleibt über mehrere Aufrufe von `getStats()` hinweg unverändert.
- [`removedSamplesForAcceleration`](/de/docs/Web/API/RTCInboundRtpStreamStats/removedSamplesForAcceleration)
  - : Eine positive ganze Zahl, die angibt, wie viele Samples entfernt wurden, um die Wiedergabe aus dem Jitter-Puffer zu beschleunigen.
    _Für Videostreams nicht definiert._
- [`silentConcealedSamples`](/de/docs/Web/API/RTCInboundRtpStreamStats/silentConcealedSamples)
  - : Eine positive ganze Zahl, die angibt, wie viele Samples durch Stille ersetzt wurden.
    _Für Videostreams nicht definiert._
- [`totalAssemblyTime`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalAssemblyTime) {{experimental_inline}}
  - : Eine Zahl, die die Gesamtzeit in Sekunden angibt, die für das Zusammensetzen erfolgreich dekodierter Videoframes aufgewendet wurde, die in mehreren RTP-Paketen übertragen wurden.
    _Für Audiostreams nicht definiert._
- [`totalAudioEnergy`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalAudioEnergy)
  - : Eine Zahl, die die gesamte Audioenergie des empfangenen Tracks über die Lebensdauer des Statistikobjekts angibt.
    _Für Videostreams nicht definiert._
- [`totalDecodeTime`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalDecodeTime)
  - : Eine Zahl, die die insgesamt für das Dekodieren von Frames in diesem Stream aufgewendete Zeit in Sekunden angibt.
    _Für Audiostreams nicht definiert._
- [`totalFreezesDuration`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalFreezesDuration)
  - : Eine positive Zahl, die die Gesamtdauer in Sekunden angibt, während der das Bild des Streams eingefroren war.
    _Für Audiostreams nicht definiert._
- [`totalInterFrameDelay`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalInterFrameDelay)
  - : Eine positive Zahl, die die aufsummierte Zeit zwischen aufeinanderfolgend dargestellten Frames angibt. Sie wird jeweils unmittelbar nach der Darstellung eines Frames erfasst.
    _Für Audiostreams nicht definiert._
- [`totalPausesDuration`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalPausesDuration)
  - : Eine positive Zahl, die die Gesamtdauer der Videopausen im Stream in Sekunden angibt.
    _Für Audiostreams nicht definiert._
- [`totalProcessingDelay`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalProcessingDelay)
  - : Eine positive Zahl, die die insgesamt für die Verarbeitung von Audio- oder Videosamples aufgewendete Zeit in Sekunden angibt.
- [`totalSamplesDuration`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalSamplesDuration)
  - : Eine positive Zahl, die die Gesamtdauer aller empfangenen Samples in Sekunden angibt.
    _Für Videostreams nicht definiert._
- [`totalSamplesReceived`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalSamplesReceived)
  - : Eine positive ganze Zahl, die angibt, wie viele Samples über diesen Stream insgesamt empfangen wurden.
    _Für Videostreams nicht definiert._
- [`totalSquaredInterFrameDelay`](/de/docs/Web/API/RTCInboundRtpStreamStats/totalSquaredInterFrameDelay)
  - : Eine positive Zahl, die die Summe der quadrierten Verzögerungen zwischen aufeinanderfolgend dargestellten Frames angibt. Sie wird jeweils unmittelbar nach der Darstellung eines Frames erfasst.
    _Für Audiostreams nicht definiert._
- [`trackIdentifier`](/de/docs/Web/API/RTCInboundRtpStreamStats/trackIdentifier)
  - : Ein String mit dem Wert der Eigenschaft [`id`](/de/docs/Web/API/MediaStreamTrack/id) des `MediaStreamTrack`, der dem eingehenden Stream zugeordnet ist.

### Ausschließlich lokal erhobene Messwerte

Diese Eigenschaften werden lokal berechnet und sind nur auf dem Gerät verfügbar, das den Medienstream empfängt.
Sie dienen hauptsächlich dazu, die Robustheit der Verbindung gegenüber Fehlern zu untersuchen, da sie Informationen über verlorene Pakete, verlorene Frames und den Komprimierungsgrad der Daten liefern.

- [`nackCount`](/de/docs/Web/API/RTCInboundRtpStreamStats/nackCount)
  - : Eine Zahl, die angibt, wie oft der Receiver den Sender durch Senden eines Negative-ACKnowledgement-Pakets (NACK, auch „Generic NACK“ genannt) darüber informiert hat, dass ein oder mehrere RTP-Pakete verloren gegangen sind. Dieser Wert ist nur für den Receiver verfügbar.
- [`qpSum`](/de/docs/Web/API/RTCInboundRtpStreamStats/qpSum)
  - : Eine positive ganze Zahl, die die Summe der QP-Werte aller Frames angibt, die dieser RTP-Receiver bisher auf dem von diesem Statistikobjekt beschriebenen Videotrack dekodiert hat.
    _Nur für Videostreams gültig._

### Am Receiver eines RTP-Streams erhobene Statistiken

<!-- RTCReceivedRtpStreamStats -->

Diese Statistiken werden am Empfangsende eines RTP-Streams erhoben, unabhängig davon, ob es sich um die lokale Seite oder die Gegenstelle handelt.

- [`packetsReceived`](/de/docs/Web/API/RTCInboundRtpStreamStats/packetsReceived)
  - : Die Gesamtzahl der für diese [Synchronisierungsquelle (SSRC)](/de/docs/Web/API/RTCInboundRtpStreamStats/ssrc) empfangenen RTP-Pakete, einschließlich erneuter Übertragungen.
- [`packetsLost`](/de/docs/Web/API/RTCInboundRtpStreamStats/packetsLost)
  - : Die Gesamtzahl der für diese [Synchronisierungsquelle (SSRC)](/de/docs/Web/API/RTCInboundRtpStreamStats/ssrc) verlorenen RTP-Pakete.
    Beachten Sie, dass dieser Wert negativ sein kann, da mehr Pakete empfangen werden können, als der Receiver erwartet.
- [`jitter`](/de/docs/Web/API/RTCInboundRtpStreamStats/jitter)
  - : Der Paket-Jitter für diese [Synchronisierungsquelle (SSRC)](/de/docs/Web/API/RTCInboundRtpStreamStats/ssrc), gemessen in Sekunden.

### Allgemeine RTP-Stream-Statistiken

<!-- RTCRtpStreamStats -->

- [`codecId`](/de/docs/Web/API/RTCInboundRtpStreamStats/codecId)
  - : Ein String, der das Objekt eindeutig identifiziert, das zur Erstellung des mit diesem {{Glossary("RTP", "RTP")}}-Stream verknüpften [`RTCCodecStats`](/de/docs/Web/API/RTCCodecStats)-Objekts untersucht wurde.
- [`kind`](/de/docs/Web/API/RTCInboundRtpStreamStats/kind)
  - : Ein String, der angibt, ob der mit dem Stream verknüpfte [`MediaStreamTrack`](/de/docs/Web/API/MediaStreamTrack) ein Audio- oder ein Videotrack ist.
- [`ssrc`](/de/docs/Web/API/RTCInboundRtpStreamStats/ssrc)
  - : Die 32-Bit-Ganzzahl, die die Quelle der RTP-Pakete identifiziert, über die dieses Objekt Auskunft gibt.
    Dieser Wert wird gemäß der Spezifikation {{RFC(3550)}} erzeugt.
- [`transportId`](/de/docs/Web/API/RTCInboundRtpStreamStats/transportId)
  - : Ein String, der das Objekt eindeutig identifiziert, das zur Erstellung des mit diesem RTP-Stream verknüpften [`RTCTransportStats`](/de/docs/Web/API/RTCTransportStats)-Objekts untersucht wurde.

### Allgemeine Instanzeigenschaften

Die folgenden Eigenschaften sind allen WebRTC-Statistikobjekten gemeinsam.

<!-- RTCStats -->

- [`id`](/de/docs/Web/API/RTCInboundRtpStreamStats/id)
  - : Ein String, der das überwachte Objekt, für das diese Statistiken erstellt werden, eindeutig identifiziert.
- [`timestamp`](/de/docs/Web/API/RTCInboundRtpStreamStats/timestamp)
  - : Ein [`DOMHighResTimeStamp`](/de/docs/Web/API/DOMHighResTimeStamp)-Objekt, das angibt, wann die Messung für dieses Statistikobjekt durchgeführt wurde.
- [`type`](/de/docs/Web/API/RTCInboundRtpStreamStats/type)
  - : Ein String mit dem Wert `"inbound-rtp"`, der die Art der im Objekt enthaltenen Statistiken angibt.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`RTCStatsReport`](/de/docs/Web/API/RTCStatsReport)
