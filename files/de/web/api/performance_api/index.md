---
title: Performance APIs
slug: Web/API/Performance_API
l10n:
  sourceCommit: 0b2661ac2d31bc9b55943989c2e4937423c63aef
---

{{DefaultAPISidebar("Performance API")}}{{AvailableInWorkers}}

Die Performance API ist eine Gruppe von Standards zur Messung der Leistung von Webanwendungen.

## Konzepte und Verwendung

Damit Webanwendungen schnell sind, ist es wichtig, verschiedene Leistungskennzahlen zu messen und zu analysieren. Die Performance API bietet wichtige integrierte Kennzahlen sowie die Möglichkeit, eigene Messungen zur Performance-Timeline des Browsers hinzuzufügen. Die Performance-Timeline enthält hochpräzise Zeitstempel und kann in den Entwicklerwerkzeugen angezeigt werden. Sie können ihre Daten auch an Analyse-Endpunkte senden, um Leistungskennzahlen über längere Zeiträume zu erfassen.

Jede Leistungskennzahl wird durch einen einzelnen [`PerformanceEntry`](/de/docs/Web/API/PerformanceEntry) dargestellt. Ein Performance-Eintrag hat einen `name`, eine `duration`, eine `startTime` und einen `type`. Alle Leistungskennzahlen erweitern das `PerformanceEntry`-Interface und spezifizieren es weiter.

Die meisten Performance-Einträge werden ohne Ihr Zutun erfasst und sind anschließend entweder über [`Performance.getEntries()`](/de/docs/Web/API/Performance/getEntries) oder – vorzugsweise – über [`PerformanceObserver`](/de/docs/Web/API/PerformanceObserver) zugänglich. Beispielsweise werden [`PerformanceEventTiming`](/de/docs/Web/API/PerformanceEventTiming)-Einträge für Ereignisse erfasst, die länger als ein festgelegter Schwellenwert dauern. Mit der Performance API können Sie aber auch eigene Ereignisse definieren und erfassen, indem Sie die Interfaces [`PerformanceMark`](/de/docs/Web/API/PerformanceMark) und [`PerformanceMeasure`](/de/docs/Web/API/PerformanceMeasure) verwenden.

Das zentrale [`Performance`](/de/docs/Web/API/Performance)-Interface ist sowohl im globalen Gültigkeitsbereich von [`Window`](/de/docs/Web/API/Window/performance) als auch von [`Worker`](/de/docs/Web/API/WorkerGlobalScope/performance) verfügbar. Damit können Sie benutzerdefinierte Performance-Einträge hinzufügen, Performance-Einträge löschen und Performance-Einträge abrufen. Audio Worklets verwenden stattdessen das [`WorkletPerformance`](/de/docs/Web/API/WorkletPerformance)-Interface, das über [`AudioWorkletGlobalScope.performance`](/de/docs/Web/API/AudioWorkletGlobalScope/performance) ausschließlich hochauflösende Zeitstempel bereitstellt.

Mit dem [`PerformanceObserver`](/de/docs/Web/API/PerformanceObserver)-Interface können Sie verschiedene Arten von Performance-Einträgen beobachten, während sie erfasst werden.

Weitere konzeptionelle Informationen finden Sie unten in den [Leitfäden zur Performance API](#leitfäden).

![UML-Diagramm der Performance-APIs](diagram.svg)

## Referenz

Die folgenden Interfaces gehören zur Performance API:

- [`EventCounts`](/de/docs/Web/API/EventCounts)
  - : Eine schreibgeschützte Map, die von [`performance.eventCounts`](/de/docs/Web/API/Performance/eventCounts) zurückgegeben wird und die Anzahl der ausgelösten Ereignisse pro Ereignistyp enthält.
- [`InteractionContentfulPaint`](/de/docs/Web/API/InteractionContentfulPaint) {{Experimental_Inline}}
  - : Misst die Rendering-Zeit von {{Glossary("contentful_paint", "Contentful Paints")}}, die einer Interaktion zugeordnet sind.
- [`LargestContentfulPaint`](/de/docs/Web/API/LargestContentfulPaint)
  - : Misst die Rendering-Zeit des größten im Viewport sichtbaren Bildes oder Textblocks, ausgehend vom Beginn des Seitenladevorgangs.
- [`LayoutShift`](/de/docs/Web/API/LayoutShift) {{Experimental_Inline}}
  - : Liefert anhand der Bewegungen von Elementen auf der Seite Informationen über die Layout-Stabilität von Webseiten.
- [`LayoutShiftAttribution`](/de/docs/Web/API/LayoutShiftAttribution) {{Experimental_Inline}}
  - : Liefert Debugging-Informationen über Elemente, die sich verschoben haben. Diese sind über [`LayoutShift`](/de/docs/Web/API/LayoutShift)-Einträge verfügbar.
- [`NotRestoredReasonDetails`](/de/docs/Web/API/NotRestoredReasonDetails) {{Experimental_Inline}}
  - : Stellt einen einzelnen Grund dar, weshalb eine aufgerufene Seite den Vorwärts-/Rückwärts-Cache ({{Glossary("bfcache", "bfcache")}}) nicht nutzen konnte. Dieser ist über [`NotRestoredReasons`](/de/docs/Web/API/NotRestoredReasons)-Einträge verfügbar.
- [`NotRestoredReasons`](/de/docs/Web/API/NotRestoredReasons) {{Experimental_Inline}}
  - : Stellt Berichtsdaten mit Gründen bereit, weshalb das aktuelle Dokument bei einer Navigation den Vorwärts-/Rückwärts-Cache ({{Glossary("bfcache", "bfcache")}}) nicht nutzen konnte. Diese sind über [`PerformanceNavigationTiming`](/de/docs/Web/API/PerformanceNavigationTiming)-Einträge verfügbar.
- [`Performance`](/de/docs/Web/API/Performance)
  - : Zentrales Interface für den Zugriff auf Leistungsmessungen. In Window- und Worker-Kontexten über [`Window.performance`](/de/docs/Web/API/Window/performance) beziehungsweise [`WorkerGlobalScope.performance`](/de/docs/Web/API/WorkerGlobalScope/performance) verfügbar.
- [`PerformanceContainerTiming`](/de/docs/Web/API/PerformanceContainerTiming) {{Experimental_Inline}}
  - : Misst Rendering-Zeitstempel bestimmter Container, die mehrere Elemente enthalten.
- [`PerformanceElementTiming`](/de/docs/Web/API/PerformanceElementTiming) {{Experimental_Inline}}
  - : Misst Rendering-Zeitstempel bestimmter Elemente.
- [`PerformanceEntry`](/de/docs/Web/API/PerformanceEntry)
  - : Ein Eintrag auf der Performance-Timeline, der eine einzelne Leistungskennzahl umfasst. Alle Leistungskennzahlen erben von diesem Interface.
- [`PerformanceEventTiming`](/de/docs/Web/API/PerformanceEventTiming)
  - : Misst die Latenz von Ereignissen und {{Glossary("Interaction_to_Next_Paint", "Interaction to Next Paint")}} (INP).
- [`PerformanceLongAnimationFrameTiming`](/de/docs/Web/API/PerformanceLongAnimationFrameTiming) {{Experimental_Inline}}
  - : Liefert Kennzahlen zu [langen Animationsframes (LoAFs)](/de/docs/Web/API/Performance_API/Long_animation_frame_timing#what_is_a_long_animation_frame), die Rendering-Zeit beanspruchen und die Ausführung anderer Aufgaben blockieren.
- [`PerformanceLongTaskTiming`](/de/docs/Web/API/PerformanceLongTaskTiming) {{Experimental_Inline}}
  - : Liefert Kennzahlen zu {{Glossary("Long_task", "langen Aufgaben")}}, die Rendering-Zeit beanspruchen und die Ausführung anderer Aufgaben blockieren.
- [`PerformanceMark`](/de/docs/Web/API/PerformanceMark)
  - : Benutzerdefinierte Markierung für einen eigenen Eintrag auf der Performance-Timeline.
- [`PerformanceMeasure`](/de/docs/Web/API/PerformanceMeasure)
  - : Benutzerdefinierte Zeitmessung zwischen zwei Performance-Einträgen.
- [`PerformanceNavigationTiming`](/de/docs/Web/API/PerformanceNavigationTiming)
  - : Misst Ereignisse bei der Navigation zu einem Dokument, beispielsweise die Zeit, die zum Laden des Dokuments benötigt wird.
- [`PerformanceObserver`](/de/docs/Web/API/PerformanceObserver)
  - : Beobachtet neue Performance-Einträge, während sie auf der Performance-Timeline erfasst werden.
- [`PerformanceObserverEntryList`](/de/docs/Web/API/PerformanceObserverEntryList)
  - : Liste der Einträge, die von einem Performance Observer beobachtet wurden.
- [`PerformancePaintTiming`](/de/docs/Web/API/PerformancePaintTiming)
  - : Misst Rendering-Vorgänge während des Aufbaus einer Webseite.
- [`PerformanceResourceTiming`](/de/docs/Web/API/PerformanceResourceTiming)
  - : Misst Netzwerk-Ladezeiten, etwa Start- und Endzeiten von Weiterleitungen, den Beginn des Abrufs, Start- und Endzeiten der DNS-Auflösung sowie Start- und Endzeiten der Antwort für Ressourcen wie Bilder, Skripte und Fetch-Aufrufe.
- [`PerformanceScriptTiming`](/de/docs/Web/API/PerformanceScriptTiming) {{Experimental_Inline}}
  - : Liefert Kennzahlen zu einzelnen Skripten, die [lange Animationsframes (LoAFs)](/de/docs/Web/API/Performance_API/Long_animation_frame_timing#what_is_a_long_animation_frame) verursachen.
- [`PerformanceServerTiming`](/de/docs/Web/API/PerformanceServerTiming)
  - : Macht Serverkennzahlen zugänglich, die mit der Antwort im {{HTTPHeader("Server-Timing")}}-HTTP-Header gesendet werden. Diese sind über [`PerformanceNavigationTiming`](/de/docs/Web/API/PerformanceNavigationTiming)- und [`PerformanceResourceTiming`](/de/docs/Web/API/PerformanceResourceTiming)-Einträge verfügbar.
- [`PerformanceSoftNavigation`](/de/docs/Web/API/PerformanceSoftNavigation) {{Experimental_Inline}}
  - : Misst, wann {{Glossary("Soft_Navigation", "Soft Navigations")}} auftreten.
- [`TaskAttributionTiming`](/de/docs/Web/API/TaskAttributionTiming) {{Experimental_Inline}}
  - : Identifiziert die Art der Aufgabe und den Container, der für eine {{Glossary("long_task", "lange Aufgabe")}} verantwortlich ist. Diese Informationen sind über [`PerformanceLongTaskTiming`](/de/docs/Web/API/PerformanceLongTaskTiming)-Einträge verfügbar.
- [`VisibilityStateEntry`](/de/docs/Web/API/VisibilityStateEntry)
  - : Misst den Zeitpunkt von Änderungen des Sichtbarkeitsstatus einer Seite, etwa wenn ein Tab vom Vordergrund in den Hintergrund wechselt oder umgekehrt.
- [`WorkletPerformance`](/de/docs/Web/API/WorkletPerformance) {{Experimental_Inline}}
  - : Stellt Code, der in einem Audio Worklet ausgeführt wird, hochauflösende Zeitstempel bereit. Diese sind über [`AudioWorkletGlobalScope.performance`](/de/docs/Web/API/AudioWorkletGlobalScope/performance) verfügbar.

## Leitfäden

Die folgenden Leitfäden helfen Ihnen, zentrale Konzepte der Performance API zu verstehen, und geben einen Überblick über ihre Möglichkeiten:

- [Performance-Daten](/de/docs/Web/API/Performance_API/Performance_data): Leistungsdaten erfassen, abrufen und verarbeiten.
- [Hochpräzise Zeitmessung](/de/docs/Web/API/Performance_API/High_precision_timing): Messungen mit hochpräzisen Zeitangaben und monotonen Uhren durchführen.
- [Zeitmessung für Ressourcen](/de/docs/Web/API/Performance_API/Resource_timing): Netzwerkzeiten für abgerufene Ressourcen wie Bilder, CSS und JavaScript messen.
- [Zeitmessung für Navigationen](/de/docs/Web/API/Performance_API/Navigation_timing): Die Navigationszeiten eines Dokuments messen.
- [Benutzerdefinierte Zeitmessung](/de/docs/Web/API/Performance_API/User_timing): Anwendungsspezifische Leistungsdaten messen und erfassen.
- [Serverseitige Zeitmessung](/de/docs/Web/API/Performance_API/Server_timing): Serverseitige Kennzahlen erfassen.
- [Zeitmessung für lange Animationsframes](/de/docs/Web/API/Performance_API/Long_animation_frame_timing): Kennzahlen zu langen Animationsframes (LoAFs) und deren Ursachen erfassen.
- [Gründe für die Blockierung des bfcache überwachen](/de/docs/Web/API/Performance_API/Monitoring_bfcache_blocking_reasons): Ermitteln, weshalb das aktuelle Dokument den Vorwärts-/Rückwärts-Cache ({{Glossary("bfcache", "bfcache")}}) nicht nutzen konnte.

## Spezifikationen

{{Specifications}}

## Siehe auch

- [Web-Performance](/de/docs/Web/Performance)
- [Lernen: Web-Performance](/de/docs/Learn_web_development/Extensions/Performance)
