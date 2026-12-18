---
title: "AudioWorkletGlobalScope: performance-Eigenschaft"
short-title: performance
slug: Web/API/AudioWorkletGlobalScope/performance
l10n:
  sourceCommit: 0b2661ac2d31bc9b55943989c2e4937423c63aef
---

{{APIRef("Performance API")}}

Die schreibgeschützte Eigenschaft **`performance`** der Schnittstelle [`AudioWorkletGlobalScope`](/de/docs/Web/API/AudioWorkletGlobalScope) gibt ein [`WorkletPerformance`](/de/docs/Web/API/WorkletPerformance)-Objekt zurück, mit dem Audio-Worklet-Code hochauflösende Zeitstempel abrufen kann.

## Wert

Ein [`WorkletPerformance`](/de/docs/Web/API/WorkletPerformance)-Objekt.

## Beschreibung

Code in einem Audio-Worklet wird auf dem Audio-Rendering-Thread ausgeführt, getrennt vom Hauptthread des Fensters.
Die Eigenschaft `performance` stellt diesem Code ein [`WorkletPerformance`](/de/docs/Web/API/WorkletPerformance)-Objekt zur Verfügung. Dessen einzige Methode [`now()`](/de/docs/Web/API/WorkletPerformance/now) gibt einen hochauflösenden Zeitstempel in Millisekunden zurück.

Die Zeitstempel werden vom selben Ausgangspunkt aus gemessen wie bei [`performance.now()`](/de/docs/Web/API/Performance/now) im Fenster, das das Worklet erstellt hat.
Sie können daher Zeitstempel aus dem Worklet direkt mit denen aus dem Fenster vergleichen.

Mit dieser Eigenschaft lässt sich messen, wie lange ein [`AudioWorkletProcessor`](/de/docs/Web/API/AudioWorkletProcessor) für die Audioverarbeitung benötigt.
Wenn bei der Wiedergabe Klickgeräusche oder Aussetzer zu hören sind, können Sie damit prüfen, ob die Verarbeitung länger als erwartet dauert.

Zum Schutz der Privatsphäre und Sicherheit der Benutzer rundet der Browser die Zeitstempel.
Auf einer Seite, die nicht [Cross-Origin-isoliert](/de/docs/Web/API/Window/crossOriginIsolated) ist, sind sie zu ungenau, um sehr kurze Vorgänge zu messen.
Weitere Informationen, auch dazu, wie Sie präzisere Zeitstempel erhalten, finden Sie im Abschnitt [Reduzierte Genauigkeit](/de/docs/Web/API/WorkletPerformance/now#reduced_precision) auf der Seite zu [`WorkletPerformance.now()`](/de/docs/Web/API/WorkletPerformance/now).

## Beispiele

### Messen der Ausführungsdauer von `process()`

Dieses Beispiel misst, wie lange jeder Aufruf der Methode [`process()`](/de/docs/Web/API/AudioWorkletProcessor/process) eines Audioprozessors dauert.
Einmal pro Sekunde Audiomaterial sendet der Prozessor die längste gemessene Dauer an den Hauptthread.

Jeder Aufruf von `process()` muss abgeschlossen sein, bevor der nächste Audioblock benötigt wird. Andernfalls sind Klickgeräusche und Aussetzer zu hören.
Bei Blöcken mit 128 Frames und einer Abtastrate von 48000 Hz stehen dafür etwa 2,7 Millisekunden zur Verfügung.

Damit `performance.now()` etwas messen kann, führt der Prozessor für jedes Sample absichtlich eine langsame Berechnung durch.
Er setzt jedes Ausgabe-Sample auf den Durchschnitt der letzten `SAMPLES_TO_AVERAGE` Eingabe-Samples und berechnet dabei jedes Mal den gesamten Durchschnitt neu. Dies glättet den Klang, ähnlich wie ein einfacher Tiefpassfilter.
Die protokollierten Zeiten hängen vom Gerät und vom Browser ab.
Wenn Sie `SAMPLES_TO_AVERAGE` erhöhen, steigen die Zeiten, und Sie können hören, was passiert, wenn sie sich dem Grenzwert nähern.

Der Prozessor verwendet die Eigenschaften [`currentFrame`](/de/docs/Web/API/AudioWorkletGlobalScope/currentFrame) und [`sampleRate`](/de/docs/Web/API/AudioWorkletGlobalScope/sampleRate) des globalen Gültigkeitsbereichs, um festzustellen, wann eine Sekunde Audiomaterial verstrichen ist.
Anschließend sendet er das Ergebnis über seinen [`port`](/de/docs/Web/API/AudioWorkletProcessor/port) an den Hauptthread.

```js
// timing-processor.js
const SAMPLES_TO_AVERAGE = 2048;

class TimingProcessor extends AudioWorkletProcessor {
  constructor() {
    super();
    this.history = new Float32Array(SAMPLES_TO_AVERAGE); // Recent input samples
    this.position = 0;
    this.longest = 0;
    this.nextReportFrame = currentFrame + sampleRate;
  }

  process(inputs, outputs, parameters) {
    const start = performance.now();

    // Filter the first channel of the first input
    const input = inputs[0][0];
    const output = outputs[0][0];
    if (input) {
      for (let i = 0; i < input.length; i++) {
        // Replace the oldest sample in the history with the new one
        this.history[this.position] = input[i];
        this.position = (this.position + 1) % SAMPLES_TO_AVERAGE;

        // Average the recent samples
        let sum = 0;
        for (let j = 0; j < SAMPLES_TO_AVERAGE; j++) {
          sum += this.history[j];
        }
        output[i] = sum / SAMPLES_TO_AVERAGE;
      }
    }

    const duration = performance.now() - start;
    this.longest = Math.max(this.longest, duration);

    // Report the longest call about once per second of audio
    if (currentFrame >= this.nextReportFrame) {
      this.port.postMessage(this.longest);
      this.longest = 0;
      this.nextReportFrame = currentFrame + sampleRate;
    }

    // Keep running only while the input is active
    return false;
  }
}

registerProcessor("timing-processor", TimingProcessor);
```

Das Hauptskript lädt den Prozessor und erstellt einen [`AudioWorkletNode`](/de/docs/Web/API/AudioWorkletNode), der ihn verwendet.
Es protokolliert jede Nachricht, die es über den [`port`](/de/docs/Web/API/AudioWorkletNode/port) des Nodes empfängt, und spielt dann fünf Sekunden lang einen Ton von einem [`OscillatorNode`](/de/docs/Web/API/OscillatorNode) über den Node ab.

```js
const audioContext = new AudioContext();
await audioContext.audioWorklet.addModule("timing-processor.js");
const timingNode = new AudioWorkletNode(audioContext, "timing-processor");

timingNode.port.onmessage = (event) => {
  console.log(`Longest process() call: ${event.data.toFixed(3)} ms`);
};

const oscillator = new OscillatorNode(audioContext);
oscillator.connect(timingNode).connect(audioContext.destination);
oscillator.start();
oscillator.stop(audioContext.currentTime + 5);
```

Browser lassen den Start eines [`AudioContext`](/de/docs/Web/API/AudioContext) normalerweise erst zu, nachdem der Benutzer mit der Seite interagiert hat (siehe den [Leitfaden zur automatischen Wiedergabe](/de/docs/Web/Media/Guides/Autoplay)).
In der Praxis würden Sie diesen Code daher in einem Event-Handler ausführen, beispielsweise in einem Handler für das [`click`](/de/docs/Web/API/Element/click_event)-Ereignis einer Schaltfläche.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`WorkletPerformance`](/de/docs/Web/API/WorkletPerformance)
- [`Window.performance`](/de/docs/Web/API/Window/performance)
- [`WorkerGlobalScope.performance`](/de/docs/Web/API/WorkerGlobalScope/performance)
- [Audioverarbeitung im Hintergrund mit AudioWorklet](/de/docs/Web/API/Web_Audio_API/Using_AudioWorklet)
