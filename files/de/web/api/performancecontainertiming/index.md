---
title: PerformanceContainerTiming
slug: Web/API/PerformanceContainerTiming
l10n:
  sourceCommit: 54134480731aef3ceae9145dc52010ec6007704e
---

{{APIRef("Performance API")}}{{SeeCompatTable}}

Die Schnittstelle **`PerformanceContainerTiming`** der [Performance API](/de/docs/Web/API/Performance_API) stellt eine einzelne Aktualisierung der Zeitinformationen für das Zeichnen von Elementen innerhalb eines Containers dar.
Entwickler können eine Folge dieser Objekte beobachten, um das Rendering-Verhalten einer aus mehreren Elementen aufgebauten Komponente zu analysieren.

`PerformanceContainerTiming` erbt von [`PerformanceEntry`](/de/docs/Web/API/PerformanceEntry).

{{InheritanceDiagram}}

## Instanzeigenschaften

Diese Schnittstelle definiert direkt die folgenden Eigenschaften:

- [`PerformanceContainerTiming.firstRenderTime`](/de/docs/Web/API/PerformanceContainerTiming/firstRenderTime) {{ReadOnlyInline}} {{Experimental_Inline}} {{deprecated_inline}}
  - : Gibt einen [`DOMHighResTimeStamp`](/de/docs/Web/API/DOMHighResTimeStamp) zurück, der den Zeitpunkt des ersten Zeichenvorgangs angibt, der Inhalt zu diesem Container beigetragen hat.
- [`PerformanceContainerTiming.identifier`](/de/docs/Web/API/PerformanceContainerTiming/identifier) {{ReadOnlyInline}} {{Experimental_Inline}}
  - : Gibt den Wert des Attributs `containertiming` am Wurzelelement des Containers zurück.
- [`PerformanceContainerTiming.intersectionRect`](/de/docs/Web/API/PerformanceContainerTiming/intersectionRect) {{ReadOnlyInline}} {{Experimental_Inline}} {{deprecated_inline}}
  - : Gibt ein [`DOMRectReadOnly`](/de/docs/Web/API/DOMRectReadOnly) zurück, das das umschließende Rechteck aller Inhalte innerhalb des Viewports beschreibt, die im Container gezeichnet wurden, seit er als Containerwurzel registriert wurde.
- [`PerformanceContainerTiming.lastPaintedElement`](/de/docs/Web/API/PerformanceContainerTiming/lastPaintedElement) {{ReadOnlyInline}} {{Experimental_Inline}} {{deprecated_inline}}
  - : Gibt das [`HTMLElement`](/de/docs/Web/API/HTMLElement) zurück, das im Frame, der diesen Eintrag erzeugt hat, die größte neu gezeichnete Fläche beigetragen hat, oder `null`, falls es keines gibt.
- [`PerformanceContainerTiming.paintTime`](/de/docs/Web/API/PerformanceContainerTiming/paintTime) {{ReadOnlyInline}} {{Experimental_Inline}}
  - : Gibt den [`Zeitstempel`](/de/docs/Web/API/DOMHighResTimeStamp) zurück, zu dem die Rendering-Phase endete und die Zeichenphase begann.
    Er eignet sich zum Vergleich von Ergebnissen zwischen Browsern.
- [`PerformanceContainerTiming.presentationTime`](/de/docs/Web/API/PerformanceContainerTiming/presentationTime) {{ReadOnlyInline}} {{Experimental_Inline}}
  - : Gibt den [`Zeitstempel`](/de/docs/Web/API/DOMHighResTimeStamp) zurück, zu dem der neu gezeichnete Inhalt des Containers tatsächlich auf dem Bildschirm dargestellt wurde.
    Der Wert hängt von der Implementierung ab und eignet sich daher vor allem zum Vergleich von Ergebnissen desselben Browsers.
- [`PerformanceContainerTiming.rootElement`](/de/docs/Web/API/PerformanceContainerTiming/rootElement) {{ReadOnlyInline}} {{Experimental_Inline}}
  - : Gibt das [`HTMLElement`](/de/docs/Web/API/HTMLElement) zurück, das die Containerwurzel bildet, oder `null`.
    Dies ist das Element, auf das das Attribut [`containertiming`](/de/docs/Web/HTML/Reference/Global_attributes/containertiming) angewendet wurde.
- [`PerformanceContainerTiming.size`](/de/docs/Web/API/PerformanceContainerTiming/size) {{ReadOnlyInline}} {{Experimental_Inline}}
  - : Gibt eine Ganzzahl zurück, die die kumulierte Fläche aller Inhalte angibt, die im Container gezeichnet wurden, seit er als Containerwurzel registriert wurde. Die Einheit ist CSS-Quadratpixel.

Für diese geerbten Eigenschaften von [`PerformanceEntry`](/de/docs/Web/API/PerformanceEntry) gelten die folgenden Einschränkungen:

- [`PerformanceEntry.duration`](/de/docs/Web/API/PerformanceEntry/duration) {{ReadOnlyInline}} {{Experimental_Inline}}
  - : Gibt `0` zurück (`duration` ist auf diese Schnittstelle nicht anwendbar).
- [`PerformanceEntry.entryType`](/de/docs/Web/API/PerformanceEntry/entryType) {{ReadOnlyInline}} {{Experimental_Inline}}
  - : Gibt die Zeichenfolge `"container"` zurück.
- [`PerformanceEntry.name`](/de/docs/Web/API/PerformanceEntry/name) {{ReadOnlyInline}} {{Experimental_Inline}}
  - : Gibt die leere Zeichenfolge (`""`) zurück.
- [`PerformanceEntry.startTime`](/de/docs/Web/API/PerformanceEntry/startTime) {{ReadOnlyInline}} {{Experimental_Inline}}
  - : Gibt den Wert von [`paintTime`](/de/docs/Web/API/PerformanceContainerTiming/paintTime) dieses Eintrags zurück.

## Instanzmethoden

- [`PerformanceContainerTiming.toJSON()`](/de/docs/Web/API/PerformanceContainerTiming/toJSON) {{Experimental_Inline}}
  - : Überschreibt die Methode [`PerformanceEntry.toJSON()`](/de/docs/Web/API/PerformanceEntry/toJSON), um eine JSON-Darstellung des Objekts `PerformanceContainerTiming` zurückzugeben.

## Beschreibung

Diese Schnittstelle bietet Webentwicklern Werkzeuge, um Rendering-Zeitstempel für Gruppen von Elementen innerhalb eines Containers zu messen.
Damit lässt sich messen, wann eine aus mehreren verschachtelten Elementen aufgebaute Komponente, etwa ein UI-Widget, als Ganzes gerendert wurde.
Beobachter, die die Zeichenzeit einzelner Elemente oder das Laden der gesamten Seite erfassen, können dies nicht zuverlässig messen.

Ein Container, dessen verschachtelte Elemente über mehrere Frames hinweg gezeichnet werden, erzeugt eine Folge von `PerformanceContainerTiming`-Einträgen: höchstens einen pro Rendering-Frame.
Die Folge endet, wenn der Benutzer scrollt oder mit der Seite interagiert (siehe [Die Meldung endet nach dem Scrollen oder nach Benutzereingaben](#die_meldung_endet_nach_dem_scrollen_oder_nach_benutzereingaben)).

Jeder Eintrag in der Folge steht für einen anderen Zeichenvorgang. Daher ändern sich [`paintTime`](/de/docs/Web/API/PerformanceContainerTiming/paintTime) und der geerbte Wert [`startTime`](/de/docs/Web/API/PerformanceEntry/startTime) von Eintrag zu Eintrag.
[`firstRenderTime`](/de/docs/Web/API/PerformanceContainerTiming/firstRenderTime) ist für alle Einträge gleich, die seit der Registrierung dieser Containerwurzel gemeldet wurden.
[`intersectionRect`](/de/docs/Web/API/PerformanceContainerTiming/intersectionRect) und [`size`](/de/docs/Web/API/PerformanceContainerTiming/size) beschreiben den [kumulierten gezeichneten Bereich](#when_are_entries_generated) des Containers seit seiner Registrierung. [`lastPaintedElement`](/de/docs/Web/API/PerformanceContainerTiming/lastPaintedElement) gibt dagegen an, welches Element am meisten zum aktuellen Eintrag beigetragen hat.

Anhand dieser Informationen können Entwickler nachvollziehen, wann welcher Teil des Containers in welchem Frame gerendert wurde.

### Einen Container registrieren

Um Einträge eines Containers zu beobachten, fügen Sie dem Element das Attribut [`containertiming`](/de/docs/Web/HTML/Reference/Global_attributes/containertiming) hinzu und geben damit eine Kennung für den Container an.
Das Element wird dadurch zum _Wurzelelement des Containers_, kurz zur „Containerwurzel“.
Zeichenvorgänge, bei denen die verschachtelten Elemente neue sichtbare Bereiche zeichnen – nicht jedoch Zeichenvorgänge des Wurzelelements selbst –, tragen anschließend zu den Zeitinformationen des Containers bei.

Sie können jedes HTML-Element als Container festlegen, jedoch keine SVG- oder MathML-Elemente.
Beachten Sie allerdings, dass einige Elemente, etwa `<hr>` und `<img>`, keine weiteren Elemente enthalten können.
Sie können sie als Containerwurzeln kennzeichnen, aber sie erzeugen keine Zeiteinträge.

Das folgende HTML zeigt, wie ein Container registriert wird.
Es definiert eine kartenartige Komponente aus einem {{htmlelement("article")}}-Element, das mehrere weitere Elemente enthält:

```html
<article containertiming="cool-card">
  <header>
    <img src="avatar.jpg" alt="" />
    <span class="username">@username</span>
  </header>
  <p>Chat text.</p>
  <div containertimingignore>
    <!-- third-party "suggested for you" widget -->
  </div>
</article>
```

Durch sein Attribut `containertiming` wird das `<article>`-Element zur Containerwurzel mit der Kennung `"cool-card"`.
Zeichenvorgänge für das Avatarbild, den Benutzernamen und den Chattext tragen zu den Aktualisierungen der Zeitinformationen des Containers bei.

Das verschachtelte `<div>` besitzt das Attribut [`containertimingignore`](/de/docs/Web/HTML/Reference/Global_attributes/containertimingignore). Es verhindert, dass Zeichenvorgänge dieses Elements und seiner Nachfahren zu den Aktualisierungen der Zeitinformationen beitragen.
Damit können Sie Inhalte aus der Zeitmessung des Containers ausschließen, die für ihn nicht wesentlich sind, etwa eine Werbung innerhalb der Karte: Die Karte ist unabhängig davon nutzbar, ob die Werbung bereits gezeichnet wurde.

Containerwurzeln können verschachtelt sein.
Ein Zeichenvorgang innerhalb einer inneren Containerwurzel trägt sowohl zu deren Zeitinformationen als auch zu denen aller übergeordneten Containerwurzeln bei.
Wenn die innere Containerwurzel zusätzlich das Attribut `containertimingignore` besitzt, tragen ihre Zeichenvorgänge nur zu ihren eigenen Zeitinformationen bei.

### Containereinträge beobachten

Sie können die Einträge von `"cool-card"` mit einem [`PerformanceObserver`](/de/docs/Web/API/PerformanceObserver) beobachten, genau wie bei anderen Eintragstypen der Performance API.
Beachten Sie, dass dieser Codeausschnitt zunächst prüft, ob die Funktion unterstützt wird, indem er testet, ob [`PerformanceObserver.supportedEntryTypes`](/de/docs/Web/API/PerformanceObserver/supportedEntryTypes_static) den Wert `"container"` enthält. Außerdem übergibt er `{ type: "container" }` an [`observe()`](/de/docs/Web/API/PerformanceObserver/observe), damit nur Einträge zu Container-Zeitinformationen empfangen werden:

```js
if (PerformanceObserver.supportedEntryTypes.includes("container")) {
  // PerformanceContainerTiming supported
  const observer = new PerformanceObserver((list) => {
    for (const entry of list.getEntries()) {
      console.log(
        `Container "${entry.identifier}" total painted area ${entry.size}px² at ${entry.startTime.toFixed(1)}ms`,
      );
    }
  });
  observer.observe({ type: "container", buffered: true });
} else {
  console.log("This feature is not supported by your browser.");
}
```

### Wann werden Einträge erzeugt?

Pro Container und Rendering-Frame wird höchstens ein Eintrag erzeugt.
Einträge werden nur für Aktualisierungen durch verschachtelte Elemente im visuellen Viewport erzeugt und nur für Zeichenvorgänge, die neue Bereiche zeichnen.
Für Elemente, die durch `containertimingignore` ausgeschlossen sind, werden keine Einträge erzeugt.
Ebenso werden keine Einträge für Elemente erzeugt, die nicht gezeichnet werden – etwa solche mit `display: none` –, oder für das Wurzelelement des Containers selbst.

Der Browser führt einen Datensatz, der hier als „kumulierter gezeichneter Bereich“ bezeichnet wird. Damit ermittelt er, ob das Zeichnen eines Elements einen Eintrag zu den Container-Zeitinformationen erzeugen soll.
Dieser Datensatz ist von der Rendering-Pipeline getrennt.
Wenn ein Element in einem Container zum ersten Mal gerendert wird, beschränkt der Browser die gezeichnete Fläche auf den visuellen Viewport und nimmt sie in den kumulierten gezeichneten Bereich auf.
Wenn der kumulierte gezeichnete Bereich wächst, also eine neue Fläche gezeichnet wird, erzeugt der Browser einen Eintrag zu den Container-Zeitinformationen.
Die Eigenschaft [`PerformanceContainerTiming.intersectionRect`](/de/docs/Web/API/PerformanceContainerTiming/intersectionRect) gibt das umschließende Rechteck dieses Bereichs zurück; [`PerformanceContainerTiming.size`](/de/docs/Web/API/PerformanceContainerTiming/size) gibt seine gezeichnete Fläche zurück.
Die Fläche von `intersectionRect` ist immer größer oder gleich `size`, da das Rechteck Lücken zwischen gezeichneten Flächen enthalten kann.

Änderungen, durch die der kumulierte gezeichnete Bereich nicht wächst, lösen keinen neuen Eintrag aus.
Dazu gehören:

- Ein Zeichenvorgang, der vollständig abgeschnitten wird
- Das Zeichnen einer Fläche, die bereits zum Bereich gehört
- Das erneute Zeichnen eines Elements nach seinem ersten Zeichenvorgang

Darüber hinaus werden für Inhalte innerhalb eines [Shadow Trees](/de/docs/Web/API/Web_components/Using_shadow_DOM) keine Einträge erzeugt, selbst wenn sich die Containerwurzel selbst in diesem Shadow Tree befindet.
Die Erfassung von Container-Zeitinformationen überschreitet auch keine Frame-Grenzen: Inhalte innerhalb eines {{htmlelement("iframe")}} sind für eine Containerwurzel im übergeordneten Frame nicht sichtbar.

Nachdem der Benutzer gescrollt oder mit der Seite interagiert hat, werden überhaupt keine Einträge mehr erzeugt, wie unter [Die Meldung endet nach dem Scrollen oder nach Benutzereingaben](#die_meldung_endet_nach_dem_scrollen_oder_nach_benutzereingaben) beschrieben.

### Die Meldung endet nach dem Scrollen oder nach Benutzereingaben

Einträge werden nur gemeldet, bis der Benutzer zum ersten Mal scrollt oder mit der Seite interagiert, etwa durch einen Klick oder einen Tastendruck.
Dazu zählt sowohl das Scrollen eines beliebigen scrollbareren Elements auf der Seite als auch das Scrollen der Seite selbst.
Danach werden keine weiteren Einträge erzeugt.

Der Grund dafür ist, dass die API messen soll, wie lange es dauert, bis Inhalte während des Ladens erscheinen.
Sobald der Benutzer mit der Seite interagiert hat, enthalten die ab dem [Zeitursprung](/de/docs/Web/API/Performance/timeOrigin) gemessenen Zeiten auch Zeit, die der Benutzer aufgewendet hat. Sie sind daher kein aussagekräftiges Maß mehr für die Rendering-Leistung.

Das bedeutet auch, dass der kumulierte gezeichnete Bereich nur Inhalte umfasst, die innerhalb des Viewports gezeichnet wurden, bevor der Benutzer gescrollt hat.
Inhalte, die sich beim Zeichnen außerhalb des Viewports befinden, etwa weiter unten auf der Seite, werden nie gemeldet, selbst wenn der Benutzer sie später in den sichtbaren Bereich scrollt.
[`intersectionRect`](/de/docs/Web/API/PerformanceContainerTiming/intersectionRect) und [`size`](/de/docs/Web/API/PerformanceContainerTiming/size) geben daher an, wie viel des Containers innerhalb des Viewports gerendert wurde, und nicht, wie viel vom gesamten Container gerendert wurde.

### Lebenszyklus eines Containers

Eine Containerwurzel wird registriert, sobald ein Element mit dem Attribut `containertiming` mit dem Dokument verbunden wird.
Wird das Attribut entfernt oder das Element vom Dokument getrennt, wird die Registrierung der Containerwurzel aufgehoben und alles bisher Erfasste verworfen.
Wenn das Attribut später erneut hinzugefügt wird – oder das Element erneut verbunden wird, während das Attribut noch vorhanden ist –, wird die Containerwurzel mit einem leeren gezeichneten Bereich neu registriert. Beim nächsten Zeichenvorgang erhält sie einen neuen Wert für [`firstRenderTime`](/de/docs/Web/API/PerformanceContainerTiming/firstRenderTime).
Das Attribut `containertiming` sollte daher gesetzt werden, bevor das Element dem Dokument hinzugefügt wird, damit die Einträge des Containers alle seine Zeichenvorgänge erfassen.

Der gezeichnete Bereich eines Containers wird außerdem in Viewport-Koordinaten erfasst: Wenn die Containerwurzel später verschoben wird, etwa durch eine Layoutänderung, werden die bereits für sie erfassten Rechtecke nicht nachträglich an die neue Position angepasst.

## Beispiele

### Rendering-Zeiten von Containern beobachten

In diesem Beispiel werden zwei Container durch Hinzufügen des Attributs [`containertiming`](/de/docs/Web/HTML/Reference/Global_attributes/containertiming) zur Beobachtung markiert.
Ein [`PerformanceObserver`](/de/docs/Web/API/PerformanceObserver) wird registriert, um alle Performance-Einträge des Typs `"container"` zu empfangen. Mit dem Flag `buffered` wird auf Daten zugegriffen, die vor der Erstellung des Beobachters erfasst wurden.

#### HTML

Zunächst definieren wir zwei Elemente, die mit dem Attribut `containertiming` als Containerwurzeln mit den Kennungen `"hero"` beziehungsweise `"product-list"` markiert sind.

```html
<section containertiming="hero">
  <h2>Hero content</h2>
</section>
<div containertiming="product-list">
  <p>Product list content</p>
</div>
```

Beachten Sie, dass es auch verborgenes HTML und Code zur Anzeige von Protokollinformationen gibt.

```html hidden
<pre id="log"></pre>
```

```css hidden
#log {
  height: 50px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText = `${logElement.innerText}${text}\n`;
  logElement.scrollTop = logElement.scrollHeight;
}
```

#### JavaScript

Der folgende Code prüft zunächst, ob der Browser Einträge des Typs `"container"` unterstützt. Falls nicht, protokolliert er, dass die Funktion nicht unterstützt wird.
Anschließend erstellt er einen [`PerformanceObserver`](/de/docs/Web/API/PerformanceObserver), der für jeden Eintrag `identifier`, `size` und [`startTime`](/de/docs/Web/API/PerformanceEntry/startTime) protokolliert.

```js
if (PerformanceObserver.supportedEntryTypes.includes("container")) {
  const observer = new PerformanceObserver((list) => {
    for (const entry of list.getEntries()) {
      log(
        `Container "${entry.identifier}" total painted area ${entry.size}px² at ${entry.startTime.toFixed(1)}ms`,
      );
    }
  });
  observer.observe({ type: "container", buffered: true });
} else {
  log("This feature is not supported by your browser.");
}
```

#### Ergebnis

Das folgende Protokoll zeigt die für die beiden Container gemeldeten Werte von `identifier`, `size` und `startTime`.

{{EmbedLiveSample("Observing container render times", "100%", 200)}}

### Beobachten, wie sich Einträge ändern, wenn ein Container wächst

Dieses Beispiel protokolliert die Eigenschaften jedes Eintrags für einen einzelnen Container, der wächst, während ihm zeitgesteuert neue Inhalte hinzugefügt werden.

#### HTML

Zunächst definieren wir ein {{htmlelement("section")}}-Element, das durch sein Attribut `containertiming` als Containerwurzel mit der Kennung `"hero"` markiert ist, sowie eine Schaltfläche zum Zurücksetzen des Beispiels.

```html
<button id="reset">Reset</button>
<section containertiming="hero">
  <h2>Hero content</h2>
</section>
```

Beachten Sie, dass es auch verborgenes HTML und Code zur Anzeige von Protokollinformationen gibt.
Neue Protokolleinträge werden am Anfang des Protokolls eingefügt.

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

Der folgende Code prüft zunächst, ob der Browser Einträge des Typs `"container"` unterstützt. Falls nicht, protokolliert er, dass die Funktion nicht unterstützt wird.
Anschließend erstellt er einen [`PerformanceObserver`](/de/docs/Web/API/PerformanceObserver), der für jeden Eintrag und dessen Eigenschaften eine nummerierte Gruppe von Zeilen protokolliert.
`presentationTime` hängt von der Implementierung ab. Deshalb protokolliert der Code `n/a`, wenn der Browser keinen Wert bereitstellt, die Eigenschaft also `null` ist.

```js
const container = document.querySelector("section");
let entryNumber = 0;

const formatTime = (time) => (time ? time.toFixed(1) : "n/a");
const formatElement = (element) =>
  element ? `<${element.localName}>` : "null";

if (PerformanceObserver.supportedEntryTypes.includes("container")) {
  const observer = new PerformanceObserver((list) => {
    for (const entry of list.getEntries()) {
      const rect = entry.intersectionRect;
      log(
        [
          `#${++entryNumber} id: ${entry.identifier}, rootElement: ${formatElement(entry.rootElement)}, firstRenderTime: ${formatTime(entry.firstRenderTime)}`,
          `  paintTime: ${formatTime(entry.paintTime)}`,
          `  presentationTime: ${formatTime(entry.presentationTime)}`,
          `  size: ${entry.size}`,
          `  intersectionRect: ${rect.width.toFixed(1)}(w) x ${rect.height.toFixed(1)}(h)`,
          `  lastPaintedElement: ${formatElement(entry.lastPaintedElement)}`,
        ].join("\n"),
      );
    }
  });
  observer.observe({ type: "container", buffered: true });
} else {
  log("This feature is not supported by your browser.");
}
```

Danach verwenden wir [`setInterval()`](/de/docs/Web/API/Window/setInterval), um dem Container jede Sekunde einen neuen Absatz hinzuzufügen. Nach fünf Absätzen wird dies beendet.
Jeder Absatz löst einen neuen Zeichenvorgang und einen neuen Zeiteintrag aus.
Die Absätze enthalten zunehmend mehr Text, sodass die gezeichnete Fläche jedes Mal unterschiedlich stark wächst.

Beachten Sie, dass wir Inhalte zeitgesteuert hinzufügen und nicht beim Klicken auf eine Schaltfläche, da nach einer Benutzerinteraktion mit der Seite keine Einträge mehr gemeldet werden.

```js
const maxParagraphs = 5;
let count = 0;

const timer = setInterval(() => {
  count++;
  const paragraph = document.createElement("p");
  paragraph.textContent = `New paragraph ${count}. ${"Text. ".repeat(count * 3)}`;
  container.appendChild(paragraph);
  if (count >= maxParagraphs) {
    clearInterval(timer);
  }
}, 1000);
```

Zum Schluss fügen wir einen Click-Event-Handler hinzu, der das Beispiel durch Neuladen der Seite zurücksetzt.

```js
document.querySelector("#reset").addEventListener("click", () => {
  window.location.reload();
});
```

#### Ergebnis

Jede Sekunde wird ein neuer Absatz hinzugefügt. Vergleichen Sie die Werte in den einzelnen Protokolleinträgen, während der Container wächst.
Klicken Sie auf die Schaltfläche **Zurücksetzen**, um das Beispiel neu zu starten.

Beachten Sie, dass keine weiteren Einträge gemeldet werden, wenn Sie innerhalb des Beispiels klicken, eine Taste drücken oder scrollen – bis Sie das Beispiel zurücksetzen.

{{EmbedLiveSample("Observing how entries change as a container grows", "100%", 600)}}

### Beobachten, dass Scrollen die Meldung beendet

Dieses Beispiel zeigt, dass nach dem Scrollen keine Einträge für einen Container mehr gemeldet werden, obwohl weiterhin neue Inhalte darin gezeichnet werden.

#### HTML

Zunächst definieren wir ein kleines scrollbareres {{htmlelement("div")}}, eine Schaltfläche zum Zurücksetzen des Beispiels und ein {{htmlelement("section")}}-Element, das durch sein Attribut `containertiming` als Containerwurzel mit der Kennung `"hero"` markiert ist.

```html
<div id="scroll-box">
  <p>Scroll this box to stop reporting.</p>
  <p>Keep scrolling…</p>
  <p>…nearly there…</p>
  <p>…end of the box.</p>
</div>
<button id="reset">Reset</button>
<section containertiming="hero">
  <h2>Hero content</h2>
</section>
```

#### CSS

Das CSS gibt dem `<div>` eine feste Höhe und macht seinen Inhalt scrollbar.

```css
#scroll-box {
  width: 250px;
  height: 3rem;
  overflow: auto;
  border: 1px solid black;
}

section p {
  margin: 0;
}
```

Beachten Sie, dass es auch verborgenes HTML und Code zur Anzeige von Protokollinformationen gibt.
Neue Protokolleinträge werden am Anfang des Protokolls eingefügt.

```html hidden
<pre id="log"></pre>
```

```css hidden
#log {
  height: 150px;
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

Der folgende Code prüft zunächst, ob der Browser Einträge des Typs `"container"` unterstützt. Falls nicht, protokolliert er, dass die Funktion nicht unterstützt wird.
Anschließend erstellt er einen [`PerformanceObserver`](/de/docs/Web/API/PerformanceObserver), der `size` und `paintTime` jedes Eintrags protokolliert.

```js
const container = document.querySelector("section");

if (PerformanceObserver.supportedEntryTypes.includes("container")) {
  const observer = new PerformanceObserver((list) => {
    for (const entry of list.getEntries()) {
      log(
        `Entry: size: ${entry.size}, paintTime: ${entry.paintTime.toFixed(1)}`,
      );
    }
  });
  observer.observe({ type: "container", buffered: true });
} else {
  log("This feature is not supported by your browser.");
}
```

Danach verwenden wir [`setInterval()`](/de/docs/Web/API/Window/setInterval), um dem Container jede Sekunde einen neuen Absatz hinzuzufügen. Nach zehn Absätzen wird dies beendet.
Jeder Absatz wird beim Hinzufügen protokolliert, damit Sie sehen können, ob darauf ein neuer Eintrag folgt.

```js
const maxParagraphs = 10;
let count = 0;

const timer = setInterval(() => {
  count++;
  const paragraph = document.createElement("p");
  paragraph.textContent = `New paragraph ${count}`;
  container.appendChild(paragraph);
  log(`Added paragraph ${count}`);
  if (count >= maxParagraphs) {
    clearInterval(timer);
  }
}, 1000);
```

Als Nächstes protokollieren wir, wann der Benutzer zum ersten Mal im scrollbareren `<div>` scrollt. So können Sie erkennen, wann die Meldung endet.

```js
document.querySelector("#scroll-box").addEventListener(
  "scroll",
  () => {
    log("Scrolled: no further entries expected");
  },
  { once: true },
);
```

Zum Schluss fügen wir einen Click-Event-Handler hinzu, der das Beispiel durch Neuladen der Seite zurücksetzt.

```js
document.querySelector("#reset").addEventListener("click", () => {
  window.location.reload();
});
```

#### Ergebnis

Anfangs folgt auf jeden hinzugefügten Absatz ein neuer Eintrag.
Scrollen Sie jederzeit im Feld: Danach werden weiterhin Absätze hinzugefügt, aber keine weiteren Einträge protokolliert.
Klicken Sie auf die Schaltfläche **Zurücksetzen**, um das Beispiel neu zu starten.

{{EmbedLiveSample("Observing that scrolling stops reporting", "100%", 550)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`PerformanceElementTiming`](/de/docs/Web/API/PerformanceElementTiming)
- [`PerformanceObserver`](/de/docs/Web/API/PerformanceObserver)
- HTML-Attribut [`containertiming`](/de/docs/Web/HTML/Reference/Global_attributes/containertiming)
- HTML-Attribut [`containertimingignore`](/de/docs/Web/HTML/Reference/Global_attributes/containertimingignore)
- [`HTMLElement.containerTiming`](/de/docs/Web/API/HTMLElement/containerTiming)
- [`HTMLElement.containerTimingIgnore`](/de/docs/Web/API/HTMLElement/containerTimingIgnore)
