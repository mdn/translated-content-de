---
title: Vibration API
slug: Web/API/Vibration_API
l10n:
  sourceCommit: 1529219f77173c07df568b8aa55caab4ae1f3cce
---

{{DefaultAPISidebar("Vibration API")}}

Die meisten modernen Mobilgeräte verfügen über Vibrationshardware. Damit kann Software durch Vibrieren des Geräts eine spürbare Rückmeldung geben. Die **Vibration API** ermöglicht Web-Apps den Zugriff auf diese Hardware, sofern sie vorhanden ist. Unterstützt das Gerät keine Vibration, bewirkt die API nichts.

## Konzepte und Verwendung

Eine Vibration wird als Muster aus abwechselnden Vibrations- und Pausenphasen beschrieben, deren Dauer variieren kann. Das Muster kann aus einer einzelnen Ganzzahl bestehen, die die Vibrationsdauer in Millisekunden angibt, oder aus einem Array von Ganzzahlen, das ein Muster aus Vibrationen und Pausen beschreibt. Gesteuert wird die Vibration mit einer einzigen Methode: [`Navigator.vibrate()`](/de/docs/Web/API/Navigator/vibrate).

### Eine einzelne Vibration

Sie können die Vibrationshardware einmal aktivieren, indem Sie entweder einen einzelnen Wert oder ein Array mit nur einem Wert angeben:

```js
navigator.vibrate(200);
navigator.vibrate([200]);
```

In beiden Beispielen vibriert das Gerät 200 ms lang.

### Vibrationsmuster

Ein Array von Werten beschreibt abwechselnde Phasen, in denen das Gerät vibriert und nicht vibriert. Jeder Wert im Array wird in eine Ganzzahl umgewandelt und dann abwechselnd als Dauer der Vibration beziehungsweise der Pause in Millisekunden interpretiert. Zum Beispiel:

```js
navigator.vibrate([200, 100, 200]);
```

Dadurch vibriert das Gerät 200 ms lang, pausiert dann 100 ms und vibriert anschließend erneut 200 ms lang.

Sie können beliebig viele Vibrations- und Pausenphasen angeben. Die Anzahl der Einträge kann gerade oder ungerade sein. Ein abschließender Eintrag für eine Pause ist nicht erforderlich, da die Vibration am Ende der letzten Vibrationsphase automatisch stoppt.

### Laufende Vibrationen abbrechen

Wenn Sie [`Navigator.vibrate()`](/de/docs/Web/API/Navigator/vibrate) mit dem Wert `0`, einem leeren Array oder einem Array aufrufen, das ausschließlich Nullen enthält, wird ein gerade laufendes Vibrationsmuster abgebrochen.

### Andauernde Vibrationen

Mit `setInterval` und `clearInterval` können Sie eine andauernde Vibration erzeugen:

```js
let vibrateInterval;

// Starts vibration for the passed-in duration
function startVibrate(duration) {
  navigator.vibrate(duration);
}

// Stops vibration
function stopVibrate() {
  // Clear interval and stop persistent vibrating
  if (vibrateInterval) clearInterval(vibrateInterval);
  navigator.vibrate(0);
}

// Start persistent vibration at given duration and interval
// Assumes a number value is given
function startPersistentVibrate(duration, interval) {
  vibrateInterval = setInterval(() => {
    startVibrate(duration);
  }, interval);
}
```

Der obige Codeausschnitt berücksichtigt allerdings keine Vibrationsmuster, die als Array angegeben werden. Für eine andauernde Vibration auf Basis eines Arrays müssen Sie die Summe der Array-Einträge berechnen und auf Grundlage dieses Werts ein Intervall festlegen – wahrscheinlich mit einer zusätzlichen Verzögerung.

## Schnittstellen

### Erweiterungen anderer Schnittstellen

- [`Navigator.vibrate()`](/de/docs/Web/API/Navigator/vibrate)
  - : Löst auf Geräten, die Vibration unterstützen, eine Vibration aus. Ist keine Unterstützung verfügbar, bewirkt die Methode nichts.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Navigator.vibrate()`](/de/docs/Web/API/Navigator/vibrate)
