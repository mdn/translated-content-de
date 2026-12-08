---
title: AudioWorklet
slug: Web/API/AudioWorklet
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("Web Audio API")}}{{securecontext_header}}

Das **`AudioWorklet`**-Interface der [Web Audio API](/de/docs/Web/API/Web_Audio_API) wird verwendet, um benutzerdefinierte Skripte zur Audioverarbeitung bereitzustellen. Diese werden in einem separaten Thread ausgeführt und ermöglichen so eine Audioverarbeitung mit sehr geringer Latenz.

Der Code des Worklets wird im globalen Ausführungskontext [`AudioWorkletGlobalScope`](/de/docs/Web/API/AudioWorkletGlobalScope) ausgeführt. Dafür wird ein separater Web-Audio-Thread verwendet, den sich das Worklet mit anderen Audioknoten teilt.

Auf die `AudioWorklet`-Instanz eines Audiokontexts greifen Sie über die Eigenschaft [`BaseAudioContext.audioWorklet`](/de/docs/Web/API/BaseAudioContext/audioWorklet) zu.

{{InheritanceDiagram}}

## Instanzeigenschaften

_Dieses Interface erbt auch Eigenschaften von seinem übergeordneten Interface [`Worklet`](/de/docs/Web/API/Worklet)._

- [`port`](/de/docs/Web/API/AudioWorklet/port) {{ReadOnlyInline}}
  - : Gibt einen [`MessagePort`](/de/docs/Web/API/MessagePort) für die benutzerdefinierte, asynchrone Kommunikation zwischen Code im Haupt-Thread und dem globalen Gültigkeitsbereich eines Audio-Worklets zurück.
    Damit können benutzerdefinierte Nachrichten ausgetauscht werden, etwa um Steuerdaten oder globale Einstellungen zu senden und zu empfangen.

## Instanzmethoden

_Dieses Interface erbt Methoden von [`Worklet`](/de/docs/Web/API/Worklet). Das `AudioWorklet`-Interface definiert keine eigenen Methoden._

## Ereignisse

_`AudioWorklet` hat keine Ereignisse, auf die es reagiert._

## Beispiele

Vollständige Beispiele für die Erstellung benutzerdefinierter Audioknoten finden Sie unter [`AudioWorkletNode`](/de/docs/Web/API/AudioWorkletNode).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`AudioWorkletGlobalScope`](/de/docs/Web/API/AudioWorkletGlobalScope) – der globale Ausführungskontext eines `AudioWorklet`
- [Web Audio API](/de/docs/Web/API/Web_Audio_API)
- [Verwendung der Web Audio API](/de/docs/Web/API/Web_Audio_API/Using_Web_Audio_API)
- [Verwendung von AudioWorklet](/de/docs/Web/API/Web_Audio_API/Using_AudioWorklet)
