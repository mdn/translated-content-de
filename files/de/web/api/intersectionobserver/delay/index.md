---
title: "IntersectionObserver: delay-Eigenschaft"
short-title: delay
slug: Web/API/IntersectionObserver/delay
l10n:
  sourceCommit: 832482e02d94d0a0fa864620c922366c09522ae1
---

{{APIRef("Intersection Observer API")}}

Die schreibgeschützte Eigenschaft **`delay`** des Interfaces [`IntersectionObserver`](/de/docs/Web/API/IntersectionObserver) gibt den Mindestabstand zwischen Benachrichtigungen dieses Observers an.

Die Verzögerung begrenzt, wie häufig Benachrichtigungen beim [Verfolgen der Sichtbarkeit](/de/docs/Web/API/IntersectionObserver/trackVisibility) gesendet werden, da dies rechenintensiv ist. Beim Verfolgen der Sichtbarkeit wird empfohlen, die Verzögerung auf den größten noch akzeptablen Wert festzulegen.

## Wert

Eine positive Zahl in Millisekunden.

Der Wert wird über das Argument [`option.delay`](/de/docs/Web/API/IntersectionObserver/IntersectionObserver#delay) des Konstruktors `IntersectionObserver()` festgelegt. Wenn [`trackVisibility`](/de/docs/Web/API/IntersectionObserver/trackVisibility) `true` ist, wird der Wert auf mindestens 100 begrenzt; andernfalls beträgt der Standardwert 0.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Sichtbarkeitsdauer von Elementen mit der Intersection Observer API messen](/de/docs/Web/API/Intersection_Observer_API/Timing_element_visibility)
