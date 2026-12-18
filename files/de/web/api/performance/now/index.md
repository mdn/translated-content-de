---
title: "Performance: now()-Methode"
short-title: now()
slug: Web/API/Performance/now
l10n:
  sourceCommit: 0b2661ac2d31bc9b55943989c2e4937423c63aef
---

{{APIRef("Performance API")}}{{AvailableInWorkers}}

Die Methode **`performance.now()`** gibt einen hochauflösenden Zeitstempel in Millisekunden zurück. Er gibt die seit [`Performance.timeOrigin`](/de/docs/Web/API/Performance/timeOrigin) vergangene Zeit an (dem Zeitpunkt, zu dem in Window-Kontexten die Navigation beginnt oder in [`Worker`](/de/docs/Web/API/Worker)- und [`ServiceWorker`](/de/docs/Web/API/ServiceWorker)-Kontexten der Worker ausgeführt wird).

## Syntax

```js-nolint
now()
```

### Parameter

Keine.

### Rückgabewert

Gibt einen in Millisekunden gemessenen [`DOMHighResTimeStamp`](/de/docs/Web/API/DOMHighResTimeStamp) zurück.

## Beschreibung

### `Performance.now` im Vergleich zu `Date.now`

Anders als bei [`Date.now`](/de/docs/Web/JavaScript/Reference/Global_Objects/Date/now) ist die Auflösung der von `performance.now()` zurückgegebenen Zeitstempel nicht auf eine Millisekunde begrenzt. Stattdessen stellen sie Zeiten als Gleitkommazahlen mit einer Genauigkeit von bis zu einer Mikrosekunde dar.

Außerdem kann `Date.now()` durch Anpassungen der System- oder Benutzeruhr, Uhrabweichungen und Ähnliches beeinflusst werden, da es sich auf die Unix-Epoche (1970-01-01T00:00:00Z) bezieht und von der Systemuhr abhängt.
Die Methode `performance.now()` bezieht sich dagegen auf die Eigenschaft `timeOrigin`, die eine [monotone Uhr](https://w3c.github.io/hr-time/#dfn-monotonic-clock) verwendet: Ihr aktueller Zeitwert nimmt nie ab und unterliegt keinen Anpassungen.

### Änderungen an der Spezifikation von `performance.now`

Die Semantik der Methode `performance.now()` wurde zwischen High Resolution Time Level 1 und Level 2 geändert.

| Änderungen            | Level 1                                                                                    | Level 2                                                                                                                                                                                                              |
| --------------------- | ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bezugszeitpunkt       | [`performance.timing.navigationStart`](/de/docs/Web/API/PerformanceTiming/navigationStart) | [`Performance.timeOrigin`](/de/docs/Web/API/Performance/timeOrigin)                                                                                                                                                  |
| Auslösende Ereignisse | Abruf des Dokuments oder Aufforderung beim Verlassen der Seite (falls vorhanden).          | Erstellung des Browsing-Kontexts (wenn noch kein Dokument vorhanden ist), Aufforderung beim Verlassen der Seite (falls vorhanden) oder Beginn der Navigation (wie in HTML definiert, einige Schritte vor dem Abruf). |

Die Methode `performance.now()` bezog sich früher auf die Eigenschaft [`performance.timing.navigationStart`](/de/docs/Web/API/PerformanceTiming/navigationStart) aus der Navigation-Timing-Spezifikation. Das hat sich geändert: `performance.now()` bezieht sich jetzt auf [`Performance.timeOrigin`](/de/docs/Web/API/Performance/timeOrigin). Dadurch werden Risiken durch Änderungen der Systemuhr beim Vergleich von Zeitstempeln verschiedener Webseiten vermieden.

```js
// Level 1 (clock change risks)
currentTime = performance.timing.navigationStart + performance.now();

// Level 2 (no clock change risks)
currentTime = performance.timeOrigin + performance.now();
```

### Weiterlaufen während des Ruhezustands

Die Spezifikation (Level 2) verlangt, dass die Zeit für `performance.now()` weiterläuft, wenn sich das Betriebssystem im Ruhezustand befindet oder der Browserprozess auf andere Weise angehalten wird. Offenbar läuft sie nur bei Browsern unter Windows während des Ruhezustands weiter. Relevante Browser-Bugs für andere Betriebssysteme:

- Chrome/Chromium ([Bug](https://crbug.com/1206450))
- Firefox ([Bug](https://bugzil.la/1709767))
- Safari/WebKit ([Bug](https://webkit.org/b/225610))

Je nach Anwendungsfall kann diese Abweichung bedeutsam sein oder nicht. Wenn Sie beispielsweise die Dauer kurzer Vorgänge wie das Laden eines Bildes messen, während derer das System wahrscheinlich nicht in den Ruhezustand wechselt, verursacht sie möglicherweise keine Probleme. Wenn Sie die Dauer eines langen Vorgangs messen, ist {{jsxref("Date.now()")}} möglicherweise besser geeignet, um diese Einschränkungen zu vermeiden, da die hohe Genauigkeit von `performance.now()` dabei ohnehin weniger wichtig sein dürfte.

Weitere Einzelheiten finden Sie auch im Spezifikations-Issue [hr-time#115](https://github.com/w3c/hr-time/issues/115#issuecomment-1172985601).

## Sicherheitsanforderungen

Zum Schutz vor Timing-Angriffen und {{Glossary("Fingerprinting", "Fingerprinting")}} wird die Auflösung von `performance.now()` abhängig davon verringert, ob das Dokument [cross-origin-isoliert](/de/docs/Web/API/Window/crossOriginIsolated) ist.

- Auflösung in isolierten Kontexten: 5 Mikrosekunden
- Auflösung in nicht isolierten Kontexten: 100 Mikrosekunden

Mit den Eigenschaften [`Window.crossOriginIsolated`](/de/docs/Web/API/Window/crossOriginIsolated) und [`WorkerGlobalScope.crossOriginIsolated`](/de/docs/Web/API/WorkerGlobalScope/crossOriginIsolated) können Sie prüfen, ob das Dokument cross-origin-isoliert ist:

```js
if (crossOriginIsolated) {
  // Use measureUserAgentSpecificMemory
}
```

## Beispiele

### `performance.now()` verwenden

Um zu bestimmen, wie viel Zeit seit einer bestimmten Stelle in Ihrem Code vergangen ist, können Sie beispielsweise Folgendes tun:

```js
const t0 = performance.now();
doSomething();
const t1 = performance.now();
console.log(`Call to doSomething took ${t1 - t0} milliseconds.`);
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Performance.timeOrigin`](/de/docs/Web/API/Performance/timeOrigin)
- [`WorkletPerformance.now()`](/de/docs/Web/API/WorkletPerformance/now)
