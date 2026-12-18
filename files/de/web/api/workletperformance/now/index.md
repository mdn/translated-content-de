---
title: "WorkletPerformance: now()-Methode"
short-title: now()
slug: Web/API/WorkletPerformance/now
l10n:
  sourceCommit: 0b2661ac2d31bc9b55943989c2e4937423c63aef
---

{{APIRef("Performance API")}}

Die **`now()`**-Methode der [`WorkletPerformance`](/de/docs/Web/API/WorkletPerformance)-Schnittstelle gibt einen hochauflösenden Zeitstempel zurück. Er gibt die Anzahl der Millisekunden seit dem Zeitursprung des Fensters an, das das Audio-Worklet erstellt hat.

## Syntax

```js-nolint
now()
```

### Parameter

Keine.

### Rückgabewert

Ein [`DOMHighResTimeStamp`](/de/docs/Web/API/DOMHighResTimeStamp) in Millisekunden.

## Beschreibung

Audio-Worklet-Code ruft diese Methode als `performance.now()` auf, da die Eigenschaft [`AudioWorkletGlobalScope.performance`](/de/docs/Web/API/AudioWorkletGlobalScope/performance) das `WorkletPerformance`-Objekt des Worklets zurückgibt.

### Zeitursprung

Der Zeitursprung eines Audio-Worklets ist derselbe wie der [`timeOrigin`](/de/docs/Web/API/Performance/timeOrigin) des Fensters, das es erstellt hat.
Ein Zeitstempel von `now()` im Worklet und ein Zeitstempel von [`performance.now()`](/de/docs/Web/API/Performance/now) im Fenster werden daher vom selben Ausgangspunkt aus gemessen.
Sie können die Zeitstempel direkt vergleichen oder voneinander subtrahieren, ohne sie zuvor an unterschiedliche Ausgangspunkte anpassen zu müssen.

Die Zeitstempel stammen von einer monotonen Uhr. Das bedeutet, dass die Zeit nie rückwärts läuft und Änderungen an der Systemuhr des Computers keinen Einfluss darauf haben.

### Reduzierte Genauigkeit

Der Browser verringert die Genauigkeit der Zeitstempel durch Runden, genauso wie bei `performance.now()` im Fenster.
Dies schützt Benutzer vor {{Glossary("Fingerprinting", "Fingerprinting")}} und [Timing-Angriffen](https://en.wikipedia.org/wiki/Timing_attack).

Die Auflösung hängt davon ab, ob das Fenster, das das Worklet erstellt hat, [Cross-Origin-isoliert](/de/docs/Web/API/Window/crossOriginIsolated) ist.
Falls nicht, werden die Zeitstempel auf mindestens 100 Mikrosekunden gerundet. Das ist zu ungenau, um sehr kurze Vorgänge zu messen.
Falls es isoliert ist, können sie eine Genauigkeit von bis zu 5 Mikrosekunden erreichen.
Um eine Seite Cross-Origin-isoliert zu machen, stellen Sie sie mit den Headern {{HTTPHeader("Cross-Origin-Opener-Policy")}} und {{HTTPHeader("Cross-Origin-Embedder-Policy")}} bereit.
Die Permissions-Policy {{HTTPHeader("Permissions-Policy/cross-origin-isolated", "cross-origin-isolated")}} muss dies ebenfalls zulassen.
Der globale Gültigkeitsbereich des Audio-Worklets hat keine `crossOriginIsolated`-Eigenschaft. Prüfen Sie daher stattdessen [`Window.crossOriginIsolated`](/de/docs/Web/API/Window/crossOriginIsolated) im Fenster.

Weitere Informationen finden Sie im Abschnitt [Reduzierte Genauigkeit](/de/docs/Web/API/Performance_API/High_precision_timing#reduced_precision) des Leitfadens _Hochpräzise Zeitmessung_.

## Beispiele

### Messen, wann die Audioverarbeitung beginnt

Dieses Beispiel misst die Zeit zwischen dem Erstellen eines [`AudioWorkletNode`](/de/docs/Web/API/AudioWorkletNode) im Hauptthread und dem ersten Aufruf der Methode [`process()`](/de/docs/Web/API/AudioWorkletProcessor/process) seines [`AudioWorkletProcessor`](/de/docs/Web/API/AudioWorkletProcessor).
Das funktioniert, weil das Worklet und das Fenster denselben Zeitursprung haben.

Der Prozessor sendet über seinen [`port`](/de/docs/Web/API/AudioWorkletProcessor/port) den Zeitpunkt seines ersten `process()`-Aufrufs an den Hauptthread.

```js
// start-time-processor.js
class StartTimeProcessor extends AudioWorkletProcessor {
  process(inputs, outputs, parameters) {
    // Send the time of the first call, then stop processing
    this.port.postMessage(performance.now());
    return false;
  }
}

registerProcessor("start-time-processor", StartTimeProcessor);
```

Das Hauptskript erfasst den Zeitpunkt unmittelbar vor dem Erstellen des Knotens.
Wenn die Nachricht eintrifft, subtrahiert es diesen Zeitpunkt von dem Zeitpunkt, den der Prozessor gesendet hat.

```js
const audioContext = new AudioContext();
await audioContext.audioWorklet.addModule("start-time-processor.js");

const createdAt = performance.now();
const startTimeNode = new AudioWorkletNode(
  audioContext,
  "start-time-processor",
);

startTimeNode.port.onmessage = (event) => {
  const delay = event.data - createdAt;
  console.log(`Processing started ${delay.toFixed(1)} ms after node creation`);
};

startTimeNode.connect(audioContext.destination);
```

Browser lassen einen [`AudioContext`](/de/docs/Web/API/AudioContext) normalerweise erst starten, nachdem der Benutzer mit der Seite interagiert hat (siehe den [Leitfaden zur automatischen Wiedergabe](/de/docs/Web/Media/Guides/Autoplay)).
In der Praxis würden Sie diesen Code daher in einem Event-Handler ausführen, beispielsweise in einem Handler für das [`click`](/de/docs/Web/API/Element/click_event)-Ereignis einer Schaltfläche.
Wenn der Kontext stattdessen im Zustand `suspended` startet, trifft keine Nachricht ein, bis Code [`resume()`](/de/docs/Web/API/AudioContext/resume) aufruft. Die gemessene Verzögerung umfasst dann auch die Zeit bis zu diesem Aufruf.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`AudioWorkletGlobalScope.performance`](/de/docs/Web/API/AudioWorkletGlobalScope/performance)
- [`Performance.now()`](/de/docs/Web/API/Performance/now)
- [Hochpräzise Zeitmessung](/de/docs/Web/API/Performance_API/High_precision_timing)
