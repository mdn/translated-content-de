---
title: "AudioWorklet: port"
short-title: port
slug: Web/API/AudioWorklet/port
l10n:
  sourceCommit: 0b2661ac2d31bc9b55943989c2e4937423c63aef
---

{{APIRef("Web Audio API")}}

Die schreibgeschützte Eigenschaft **`port`** der Schnittstelle [`AudioWorklet`](/de/docs/Web/API/AudioWorklet) gibt ein [`MessagePort`](/de/docs/Web/API/MessagePort)-Objekt zurück, mit dem Nachrichten zwischen dem Hauptthread und dem zugehörigen [`AudioWorkletGlobalScope`](/de/docs/Web/API/AudioWorkletGlobalScope) gesendet und empfangen werden können.

Dies ermöglicht eine benutzerdefinierte, asynchrone Kommunikation zwischen Code im Hauptthread und dem globalen Gültigkeitsbereich eines Audio Worklets, etwa um Steuerdaten oder globale Einstellungen zu empfangen.

## Wert

Das [`MessagePort`](/de/docs/Web/API/MessagePort)-Objekt, das das `AudioWorklet` mit seinem zugehörigen `AudioWorkletGlobalScope` verbindet.

## Beispiele

Weitere Beispiele finden Sie unter [`AudioWorkletNode.port`](/de/docs/Web/API/AudioWorkletNode/port#examples).

### Einen Port für globale Nachrichten verwenden

Im folgenden Beispiel können wir mit `port.onmessage` Daten empfangen und mit `port.postMessage` Daten senden:

```js
const context = new AudioContext();
// Load the module that contains worklet code
await context.audioWorklet.addModule("processor.js");

// Listener for messages from AudioWorkletGlobalScope
context.audioWorklet.port.onmessage = (event) => {
  console.log("Message from global worklet:", event.data);
};

// Set a global config, for example:
context.audioWorklet.port.postMessage({
  volume: 0.8,
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`AudioWorkletGlobalScope`](/de/docs/Web/API/AudioWorkletGlobalScope) — der globale Ausführungskontext eines `AudioWorklet`
- [Web Audio API](/de/docs/Web/API/Web_Audio_API)
- [Die Web Audio API verwenden](/de/docs/Web/API/Web_Audio_API/Using_Web_Audio_API)
- [Audioverarbeitung im Hintergrund mit AudioWorklet](/de/docs/Web/API/Web_Audio_API/Using_AudioWorklet)
