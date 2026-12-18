---
title: AudioWorkletGlobalScope
slug: Web/API/AudioWorkletGlobalScope
l10n:
  sourceCommit: 0b2661ac2d31bc9b55943989c2e4937423c63aef
---

{{APIRef("Web Audio API")}}

Die Schnittstelle **`AudioWorkletGlobalScope`** der [Web Audio API](/de/docs/Web/API/Web_Audio_API) stellt einen globalen Ausführungskontext für vom Benutzer bereitgestellten Code dar, in dem benutzerdefinierte Klassen definiert werden, die von [`AudioWorkletProcessor`](/de/docs/Web/API/AudioWorkletProcessor) abgeleitet sind.

Für jeden [`BaseAudioContext`](/de/docs/Web/API/BaseAudioContext) steht über die Eigenschaft [`audioWorklet`](/de/docs/Web/API/BaseAudioContext/audioWorklet) ein einzelnes [`AudioWorklet`](/de/docs/Web/API/AudioWorklet) zur Verfügung. Dessen Code wird in einem einzigen `AudioWorkletGlobalScope` ausgeführt.

Da der globale Ausführungskontext innerhalb des jeweiligen `BaseAudioContext` gemeinsam genutzt wird, können Sie neben der Definition von Klassen, die von `AudioWorkletProcessor` abgeleitet sind, auch andere Variablen definieren und alle in Worklets zulässigen Aktionen ausführen.

{{InheritanceDiagram}}

## Instanzeigenschaften

_Diese Schnittstelle erbt außerdem die Eigenschaften ihrer übergeordneten Schnittstelle [`WorkletGlobalScope`](/de/docs/Web/API/WorkletGlobalScope)._

- [`currentFrame`](/de/docs/Web/API/AudioWorkletGlobalScope/currentFrame) {{ReadOnlyInline}}
  - : Gibt eine Ganzzahl zurück, die den fortlaufend steigenden aktuellen Sample-Frame des verarbeiteten Audioblocks angibt. Nach der Verarbeitung jedes Audioblocks wird der Wert um 128 erhöht (die Größe eines Render-Quantums).
- [`currentTime`](/de/docs/Web/API/AudioWorkletGlobalScope/currentTime) {{ReadOnlyInline}}
  - : Gibt eine Gleitkommazahl zurück, die die fortlaufend steigende Kontextzeit des verarbeiteten Audioblocks angibt. Sie entspricht der Eigenschaft [`currentTime`](/de/docs/Web/API/BaseAudioContext/currentTime) des [`BaseAudioContext`](/de/docs/Web/API/BaseAudioContext), zu dem das Worklet gehört.
- [`sampleRate`](/de/docs/Web/API/AudioWorkletGlobalScope/sampleRate) {{ReadOnlyInline}}
  - : Gibt eine Gleitkommazahl zurück, die die Abtastrate des zugehörigen [`BaseAudioContext`](/de/docs/Web/API/BaseAudioContext) angibt.
- [`performance`](/de/docs/Web/API/AudioWorkletGlobalScope/performance) {{ReadOnlyInline}} {{experimental_inline}}
  - : Gibt ein [`WorkletPerformance`](/de/docs/Web/API/WorkletPerformance)-Objekt zurück, das über seine Methode [`now()`](/de/docs/Web/API/WorkletPerformance/now) hochauflösende Zeitstempel bereitstellt.
- [`port`](/de/docs/Web/API/AudioWorkletGlobalScope/port) {{ReadOnlyInline}} {{experimental_inline}}
  - : Gibt einen [`MessagePort`](/de/docs/Web/API/MessagePort) für die benutzerdefinierte, asynchrone Kommunikation zwischen Code im Hauptthread und dem globalen Gültigkeitsbereich eines Audio-Worklets zurück.
    So können benutzerdefinierte Nachrichten gesendet und empfangen werden, etwa Steuerdaten oder globale Einstellungen.

## Instanzmethoden

_Diese Schnittstelle erbt außerdem die Methoden ihrer übergeordneten Schnittstelle [`WorkletGlobalScope`](/de/docs/Web/API/WorkletGlobalScope)._

- [`registerProcessor()`](/de/docs/Web/API/AudioWorkletGlobalScope/registerProcessor)
  - : Registriert eine von der Schnittstelle [`AudioWorkletProcessor`](/de/docs/Web/API/AudioWorkletProcessor) abgeleitete Klasse. Anschließend kann die Klasse verwendet werden, indem ein [`AudioWorkletNode`](/de/docs/Web/API/AudioWorkletNode) mit ihrem registrierten Namen erstellt wird.

## Beispiele

In diesem Beispiel geben wir im Konstruktor eines benutzerdefinierten [`AudioWorkletProcessor`](/de/docs/Web/API/AudioWorkletProcessor) alle globalen Eigenschaften in der Konsole aus.

Zunächst müssen wir den Prozessor definieren und registrieren. Beachten Sie, dass dies in einer separaten Datei erfolgen sollte.

```js
// AudioWorkletProcessor defined in : test-processor.js
class TestProcessor extends AudioWorkletProcessor {
  constructor() {
    super();

    // Logs the current sample-frame and time at the moment of instantiation.
    // They are accessible from the AudioWorkletGlobalScope.
    console.log(currentFrame);
    console.log(currentTime);
  }

  // The process method is required - output silence,
  // which the outputs are already filled with.
  process(inputs, outputs, parameters) {
    return true;
  }
}

// Logs the sample rate, that is not going to change ever,
// because it's a read-only property of a BaseAudioContext
// and is set only during its instantiation.
console.log(sampleRate);

// You can declare any variables and use them in your processors
// for example it may be an ArrayBuffer with a wavetable
const usefulVariable = 42;
console.log(usefulVariable);

registerProcessor("test-processor", TestProcessor);
```

Anschließend laden wir den Prozessor in unserer Hauptskriptdatei, erstellen eine Instanz von [`AudioWorkletNode`](/de/docs/Web/API/AudioWorkletNode) – wobei wir ihr den Namen des Prozessors übergeben – und verbinden den Node mit einem Audiographen. Die Ausgaben der Aufrufe von [`console.log()`](/de/docs/Web/API/console/log_static) sollten in der Konsole erscheinen:

```js
const audioContext = new AudioContext();
await audioContext.audioWorklet.addModule("test-processor.js");
const testNode = new AudioWorkletNode(audioContext, "test-processor");
testNode.connect(audioContext.destination);
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Web Audio API](/de/docs/Web/API/Web_Audio_API)
- [Verwendung der Web Audio API](/de/docs/Web/API/Web_Audio_API/Using_Web_Audio_API)
- [Hintergrundverarbeitung von Audio mit AudioWorklet](/de/docs/Web/API/Web_Audio_API/Using_AudioWorklet)
