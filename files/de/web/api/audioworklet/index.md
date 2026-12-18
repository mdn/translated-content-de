---
title: AudioWorklet
slug: Web/API/AudioWorklet
l10n:
  sourceCommit: 0b2661ac2d31bc9b55943989c2e4937423c63aef
---

{{APIRef("Web Audio API")}}{{securecontext_header}}

Die **`AudioWorklet`**-Schnittstelle der [Web Audio API](/de/docs/Web/API/Web_Audio_API) dient dazu, benutzerdefinierte Skripte zur Audioverarbeitung bereitzustellen. Diese werden in einem separaten Thread ausgeführt und ermöglichen so eine Audioverarbeitung mit sehr geringer Latenz.

Der Code des Worklets wird im globalen Ausführungskontext [`AudioWorkletGlobalScope`](/de/docs/Web/API/AudioWorkletGlobalScope) ausgeführt. Dafür wird ein separater Web-Audio-Thread verwendet, den sich das Worklet mit anderen Audioknoten teilt.

Auf die `AudioWorklet`-Instanz eines Audiokontexts greifen Sie über die Eigenschaft [`BaseAudioContext.audioWorklet`](/de/docs/Web/API/BaseAudioContext/audioWorklet) zu.

{{InheritanceDiagram}}

## Instanzeigenschaften

_Diese Schnittstelle erbt außerdem Eigenschaften von ihrer übergeordneten Schnittstelle [`Worklet`](/de/docs/Web/API/Worklet)._

- [`port`](/de/docs/Web/API/AudioWorklet/port) {{ReadOnlyInline}}
  - : Gibt einen [`MessagePort`](/de/docs/Web/API/MessagePort) für die benutzerdefinierte, asynchrone Kommunikation zwischen Code im Hauptthread und dem globalen Gültigkeitsbereich eines Audio-Worklets zurück.
    Damit können benutzerdefinierte Nachrichten gesendet werden, beispielsweise um Steuerdaten oder globale Einstellungen zu senden und zu empfangen.

## Instanzmethoden

_Diese Schnittstelle erbt Methoden von [`Worklet`](/de/docs/Web/API/Worklet). Die `AudioWorklet`-Schnittstelle definiert keine eigenen Methoden._

## Ereignisse

_`AudioWorklet` hat keine Ereignisse, auf die es reagiert._

## Beispiele

Vollständige Beispiele für die Erstellung benutzerdefinierter Audioknoten finden Sie unter [`AudioWorkletNode`](/de/docs/Web/API/AudioWorkletNode).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`AudioWorkletGlobalScope`](/de/docs/Web/API/AudioWorkletGlobalScope) — der globale Ausführungskontext eines `AudioWorklet`
- [Web Audio API](/de/docs/Web/API/Web_Audio_API)
- [Verwendung der Web Audio API](/de/docs/Web/API/Web_Audio_API/Using_Web_Audio_API)
- [Audioverarbeitung im Hintergrund mit AudioWorklet](/de/docs/Web/API/Web_Audio_API/Using_AudioWorklet)
