---
title: "AudioWorkletGlobalScope: port"
short-title: port
slug: Web/API/AudioWorkletGlobalScope/port
l10n:
  sourceCommit: 0b2661ac2d31bc9b55943989c2e4937423c63aef
---

{{APIRef("Web Audio API")}}{{SeeCompatTable}}

Die schreibgeschützte Eigenschaft **`port`** des Interfaces [`AudioWorkletGlobalScope`](/de/docs/Web/API/AudioWorkletGlobalScope) gibt ein [`MessagePort`](/de/docs/Web/API/MessagePort)-Objekt zurück, mit dem Nachrichten zwischen dem Hauptthread und dem zugehörigen [`AudioWorklet`](/de/docs/Web/API/AudioWorklet) gesendet und empfangen werden können.

Dies ermöglicht eine benutzerdefinierte, asynchrone Kommunikation zwischen dem Code im Hauptthread und dem globalen Gültigkeitsbereich eines Audio-Worklets, beispielsweise zum Senden von Steuerdaten oder globalen Einstellungen.

## Wert

Das [`MessagePort`](/de/docs/Web/API/MessagePort)-Objekt, das das `AudioWorklet` mit dem zugehörigen `AudioWorkletGlobalScope` verbindet.

## Beispiele

Beispiele finden Sie unter [`AudioWorkletNode.port`](/de/docs/Web/API/AudioWorkletNode/port#examples).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Web Audio API](/de/docs/Web/API/Web_Audio_API)
- [Verwendung der Web Audio API](/de/docs/Web/API/Web_Audio_API/Using_Web_Audio_API)
- [Audioverarbeitung im Hintergrund mit AudioWorklet](/de/docs/Web/API/Web_Audio_API/Using_AudioWorklet)
