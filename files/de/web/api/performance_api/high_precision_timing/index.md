---
title: Hochpräzise Zeitmessung
slug: Web/API/Performance_API/High_precision_timing
l10n:
  sourceCommit: 0b2661ac2d31bc9b55943989c2e4937423c63aef
---

{{DefaultAPISidebar("Performance API")}}

Die Performance API ermöglicht hochpräzise Zeitmessungen mit potenzieller Auflösung im Submillisekundenbereich. Sie verwendet eine stabile monotone Uhr, die weder durch Abweichungen noch durch Anpassungen der Systemuhr beeinflusst wird.
Für genaue Benchmarks sind diese hochauflösenden Zeitgeber besser geeignet als die weniger präzisen und nicht monotonen Zeitstempel von {{jsxref("Date")}}.

Diese Seite gibt einen Überblick darüber, wie hochpräzise Zeitmessung innerhalb der Performance API funktioniert und wie sie sich von Zeitstempeln von {{jsxref("Date")}} unterscheidet.

## `DOMHighResTimeStamp`

Hochpräzise Zeitmessung wird durch die Verwendung des Typs [`DOMHighResTimeStamp`](/de/docs/Web/API/DOMHighResTimeStamp) für Zeitwerte erreicht. Die Einheit ist Millisekunden; die Werte sollten auf 5 µs (Mikrosekunden) genau sein. Kann der Browser keinen auf 5 Mikrosekunden genauen Zeitwert bereitstellen, kann er den Wert jedoch als eine auf eine Millisekunde genaue Zeit in Millisekunden darstellen. Dies kann auf Einschränkungen der Hardware oder Software sowie auf Sicherheits- oder Datenschutzgründe zurückzuführen sein. Weitere Informationen finden Sie unten im Abschnitt zur [reduzierten Genauigkeit](#reduzierte_genauigkeit).

Alle Zeitstempel in der Performance API verwenden den Typ [`DOMHighResTimeStamp`](/de/docs/Web/API/DOMHighResTimeStamp). Früher verwendeten die Performance API und andere Web-APIs den Typ `EpochTimeStamp` (zuvor als `DOMTimeStamp` bezeichnet). Von der Verwendung dieser Typen wird inzwischen abgeraten.

## `Performance.now()` vs. `Date.now()`

JavaScript definiert {{jsxref("Date.now()")}} als die Anzahl der Millisekunden, die seit der [Epoche](/de/docs/Web/JavaScript/Reference/Global_Objects/Date#the_epoch_timestamps_and_invalid_date) vergangen sind. Diese beginnt am 1. Januar 1970 um 00:00 Uhr UTC. Die Methode `performance.now()` bezieht sich dagegen auf die Eigenschaft [`Performance.timeOrigin`](/de/docs/Web/API/Performance/timeOrigin). Weitere Informationen finden Sie unten im Abschnitt zu den [Zeitursprüngen](#zeitursprünge).

Zeitwerte von JavaScript-`Date` können durch Abweichungen oder Anpassungen der Systemuhr beeinflusst werden. Daher steigen sie nicht unbedingt immer monoton an. `Date`-Objekte dienen hauptsächlich dazu, Benutzern Zeit- und Datumsangaben anzuzeigen. Viele Betriebssysteme verwenden deshalb einen Daemon, der die Uhrzeit regelmäßig synchronisiert. Dabei kann die Uhr mehrmals pro Stunde um einige Millisekunden angepasst werden.

Die Methode `performance.now()` und alle anderen `DOMHighResTimeStamp`-Werte liefern monoton ansteigende Zeitwerte und werden nicht durch Anpassungen der Uhr beeinflusst. Ein `DOMHighResTimeStamp`-Wert ist somit garantiert mindestens so groß wie der zuletzt abgerufene Wert.

```js
Date.now(); // 1678889977578
performance.now(); // 233936
```

Verwenden Sie zum Messen der Performance, zum Berechnen präziser Bildraten (FPS), für Animationsschleifen usw. die monoton ansteigende, hochauflösende Zeit von [`Performance.now()`](/de/docs/Web/API/Performance/now) anstelle von {{jsxref("Date.now()")}} aus JavaScript.

Zusammenfassung:

| -                                     | [`Performance.now()`](/de/docs/Web/API/Performance/now)             | {{jsxref("Date.now()")}}          |
| ------------------------------------- | ------------------------------------------------------------------- | --------------------------------- |
| Auflösung                             | Submillisekunden                                                    | Millisekunden                     |
| Ursprung                              | [`Performance.timeOrigin`](/de/docs/Web/API/Performance/timeOrigin) | Unix-Epoche (1. Januar 1970, UTC) |
| Durch Anpassungen der Uhr beeinflusst | Nein                                                                | Ja                                |
| Monoton ansteigend                    | Ja                                                                  | Nein                              |

## Zeitursprünge

Die Performance API verwendet die Eigenschaft [`Performance.timeOrigin`](/de/docs/Web/API/Performance/timeOrigin), um den Ausgangspunkt für Performance-bezogene Zeitstempel festzulegen. Alle `DOMHighResTimeStamp`-Zeitwerte sind relativ zur Eigenschaft `timeOrigin`.

In Window-Kontexten ist dieser Zeitursprung der Zeitpunkt, zu dem die Navigation begonnen hat. In [`Worker`](/de/docs/Web/API/Worker)- und [`ServiceWorker`](/de/docs/Web/API/ServiceWorker)-Kontexten ist es der Zeitpunkt, zu dem der Worker gestartet wird. Bei Audio-Worklets entspricht der Zeitursprung dem des Fensters, das das Worklet erstellt hat. Daher gibt [`WorkletPerformance.now()`](/de/docs/Web/API/WorkletPerformance/now) Zeitwerte zurück, die vom selben Ausgangspunkt aus gemessen werden wie `performance.now()` im Fenster.

In der früheren Version der Spezifikation (Level 1) bezog sich die Methode `performance.now()` auf die Eigenschaft [`performance.timing.navigationStart`](/de/docs/Web/API/PerformanceTiming/navigationStart) aus der Navigation-Timing-Spezifikation. Dies wurde in einer späteren Version der Spezifikation (Level 2) geändert. `performance.now()` bezieht sich nun auf [`Performance.timeOrigin`](/de/docs/Web/API/Performance/timeOrigin). Dadurch werden Risiken durch Änderungen der Uhr beim Vergleich von Zeitstempeln über Webseiten hinweg vermieden.

```js
// Level 1 (clock change risks)
currentTime = performance.timing.navigationStart + performance.now();

// Level 2 (no clock change risks)
currentTime = performance.timeOrigin + performance.now();
```

### Zeitursprünge zwischen Kontexten synchronisieren

Da Fenster- und Worker-Kontexte unterschiedliche Zeitursprünge haben, sollten Sie Zeitstempel aus Worker-Skripten mithilfe der Eigenschaft `timeOrigin` umrechnen. So lassen sich die Zeitmessungen für die gesamte Anwendung synchronisieren. Beispielcode zur Synchronisierung finden Sie im Abschnitt mit Beispielen auf der Seite zu [`Performance.timeOrigin`](/de/docs/Web/API/Performance/timeOrigin).

Zeitstempel aus Audio-Worklets müssen nicht umgerechnet werden, da ein Audio-Worklet denselben Zeitursprung wie sein Fenster hat.

## Reduzierte Genauigkeit

Zum Schutz vor Timing-Angriffen und {{Glossary("Fingerprinting", "Fingerprinting")}} wird die Genauigkeit von `DOMHighResTimeStamp`-Werten abhängig vom Isolationsstatus der Website verringert.

- Auflösung in isolierten Kontexten: 5 Mikrosekunden
- Auflösung in nicht isolierten Kontexten: 100 Mikrosekunden

Um Cross-Origin-Isolation für Ihre Website zu aktivieren, verwenden Sie die Header {{HTTPHeader("Cross-Origin-Opener-Policy")}} (COOP) und
{{HTTPHeader("Cross-Origin-Embedder-Policy")}} (COEP):

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Diese Header stellen sicher, dass ein Dokument auf oberster Ebene keine Browsing-Kontextgruppe mit
Cross-Origin-Dokumenten teilt. {{HTTPHeader("Cross-Origin-Opener-Policy")}} isoliert Ihr Dokument auf Prozessebene. Dadurch können potenzielle Angreifer
nicht auf Ihr globales Objekt zugreifen, wenn sie das Dokument in einem Popup öffnen. So wird eine Reihe von
Cross-Origin-Angriffen verhindert, die als [XS-Leaks](https://github.com/xsleaks/xsleaks) bezeichnet werden.

## Siehe auch

- [`DOMHighResTimeStamp`](/de/docs/Web/API/DOMHighResTimeStamp)
- [`Performance.timeOrigin`](/de/docs/Web/API/Performance/timeOrigin)
- [`Performance.now()`](/de/docs/Web/API/Performance/now) / {{jsxref("Date.now()")}}
