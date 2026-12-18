---
title: "PerformanceContainerTiming: lastPaintedElement-Eigenschaft"
short-title: lastPaintedElement
slug: Web/API/PerformanceContainerTiming/lastPaintedElement
l10n:
  sourceCommit: 54134480731aef3ceae9145dc52010ec6007704e
---

{{APIRef("Performance API")}}{{non-standard_header}}

Die schreibgeschützte Eigenschaft **`lastPaintedElement`** des Interfaces [`PerformanceContainerTiming`](/de/docs/Web/API/PerformanceContainerTiming) gibt das Element zurück, das in dem Frame, der diesen Eintrag erzeugt hat, die größte neu gezeichnete Fläche beigetragen hat.

## Wert

Ein [`HTMLElement`](/de/docs/Web/API/HTMLElement) oder `null`, wenn keines vorhanden ist.

## Beschreibung

Das `lastPaintedElement` wird für jeden Eintrag separat aus den Elementen ausgewählt, die in dem Rendering-Frame gezeichnet wurden, der den Eintrag erzeugt hat.
Für jedes dieser Elemente ermittelt der Browser, wie viel _neue_ Fläche durch das Zeichnen zur [akkumulierten gezeichneten Fläche](/de/docs/Web/API/PerformanceContainerTiming#when_are_entries_generated) des Containers hinzukommt: also den Teil der gezeichneten Fläche, der noch nicht darin enthalten ist.
Das Element, das die größte neue Fläche hinzufügt, ist das `lastPaintedElement`.

Die Eigenschaft gibt daher nicht unbedingt das zuletzt gezeichnete Element oder das größte im Frame gezeichnete Element an.

Wenn Container-Wurzelelemente ineinander verschachtelt sind, tragen Zeichenvorgänge innerhalb des inneren Container-Wurzelelements auch zum äußeren bei. Daher kann sich das `lastPaintedElement` eines Eintrags für den äußeren Container innerhalb eines inneren Container-Wurzelelements befinden.

Die Eigenschaft kann beim Debuggen verwendet werden, um festzustellen, welcher konkrete Inhalt dazu führt, dass ein großer oder komplexer Container weiterhin Einträge erzeugt.

## Beispiele

### Das zuletzt gezeichnete Element eines Containers protokollieren

Dieses Beispiel zeigt, wie `lastPaintedElement` in jedem Frame das Element identifiziert, das für die größte neu gezeichnete Fläche verantwortlich ist.

#### HTML

Zunächst definieren wir ein {{htmlelement("section")}}-Element, das durch sein `containertiming`-Attribut als Container-Wurzelelement mit der Kennung `"hero"` markiert ist, sowie eine Schaltfläche zum Zurücksetzen des Beispiels.

```html
<button id="reset">Reset</button>
<section containertiming="hero">
  <h2>Hero content</h2>
</section>
```

Beachten Sie, dass es außerdem verborgenes HTML (und Code) zur Anzeige von Protokollinformationen gibt.
Neue Protokolleinträge werden am Anfang des Protokolls hinzugefügt.

```html hidden
<pre id="log"></pre>
```

```css hidden
#log {
  height: 250px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText = `${text}\n${logElement.innerText}`;
}
```

#### JavaScript

Der folgende Code prüft zunächst, ob der Browser `"container"`-Einträge unterstützt. Falls nicht, protokolliert er, dass die Funktion nicht unterstützt wird.
Anschließend erstellt er einen [`PerformanceObserver`](/de/docs/Web/API/PerformanceObserver), der das `lastPaintedElement` jedes Eintrags protokolliert.

```js
const container = document.querySelector("section");

if (PerformanceObserver.supportedEntryTypes.includes("container")) {
  const observer = new PerformanceObserver((list) => {
    for (const entry of list.getEntries()) {
      log(
        `lastPaintedElement: ${entry.lastPaintedElement?.outerHTML ?? "null"}`,
      );
    }
  });
  observer.observe({ type: "container", buffered: true });
} else {
  log("This feature is not supported by your browser.");
}
```

Danach fügen wir mit [`setInterval()`](/de/docs/Web/API/Window/setInterval) jede Sekunde einen neuen Absatz zum Container hinzu und stoppen nach fünf Absätzen.
Jeder Absatz löst einen neuen Zeichenvorgang und einen neuen Timing-Eintrag aus.
Beachten Sie, dass wir den Inhalt zeitgesteuert hinzufügen und nicht erst, wenn jemand auf eine Schaltfläche klickt, da nach einer Interaktion mit der Seite keine Einträge mehr gemeldet werden (siehe [Meldung endet nach dem Scrollen oder einer Benutzereingabe](/de/docs/Web/API/PerformanceContainerTiming#reporting_stops_after_scrolling_or_user_input)).

```js
const maxParagraphs = 5;
let count = 0;

const timer = setInterval(() => {
  count++;
  const paragraph = document.createElement("p");
  paragraph.textContent = `New paragraph ${count}`;
  container.appendChild(paragraph);
  if (count >= maxParagraphs) {
    clearInterval(timer);
  }
}, 1000);
```

Zum Schluss fügen wir einen Click-Event-Handler hinzu, der das Beispiel durch erneutes Laden der Seite zurücksetzt.

```js
document.querySelector("#reset").addEventListener("click", () => {
  window.location.reload();
});
```

#### Ergebnis

Jede Sekunde wird ein neuer Absatz hinzugefügt.
Jeder Absatz sollte einen neuen Protokolleintrag auslösen, der zeigt, dass der neu hinzugefügte Absatz das `lastPaintedElement` für diesen Eintrag ist.
Klicken Sie auf die Schaltfläche **Zurücksetzen**, um das Beispiel neu zu starten.

{{EmbedLiveSample("Logging the last painted element of a container", "100%", 550)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`PerformanceContainerTiming.rootElement`](/de/docs/Web/API/PerformanceContainerTiming/rootElement)
