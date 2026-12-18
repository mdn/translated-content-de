---
title: WorkletPerformance
slug: Web/API/WorkletPerformance
l10n:
  sourceCommit: 0b2661ac2d31bc9b55943989c2e4937423c63aef
---

{{APIRef("Performance API")}}

Die **`WorkletPerformance`**-Schnittstelle der [Performance API](/de/docs/Web/API/Performance_API) stellt Code, der in einem Audio-Worklet ausgeführt wird, hochauflösende Zeitstempel bereit.

## Instanzmethoden

- [`WorkletPerformance.now()`](/de/docs/Web/API/WorkletPerformance/now) {{Experimental_Inline}}
  - : Gibt einen [`DOMHighResTimeStamp`](/de/docs/Web/API/DOMHighResTimeStamp) zurück, der die Anzahl der Millisekunden seit dem Zeitursprung des Fensters angibt, das das Worklet erstellt hat.

## Beschreibung

Audio-Worklet-Code erhält sein `WorkletPerformance`-Objekt über die Eigenschaft [`AudioWorkletGlobalScope.performance`](/de/docs/Web/API/AudioWorkletGlobalScope/performance).
Da diese Eigenschaft zum globalen Gültigkeitsbereich des Worklets gehört, kann der Code die Methode als `performance.now()` aufrufen.

## Beispiele

Beispiele finden Sie unter [`AudioWorkletGlobalScope.performance`](/de/docs/Web/API/AudioWorkletGlobalScope/performance) und [`WorkletPerformance.now()`](/de/docs/Web/API/WorkletPerformance/now).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`AudioWorkletGlobalScope.performance`](/de/docs/Web/API/AudioWorkletGlobalScope/performance)
- [`Performance`](/de/docs/Web/API/Performance)
- [Hochpräzise Zeitmessung](/de/docs/Web/API/Performance_API/High_precision_timing)
- [Hintergrundverarbeitung von Audio mit AudioWorklet](/de/docs/Web/API/Web_Audio_API/Using_AudioWorklet)
