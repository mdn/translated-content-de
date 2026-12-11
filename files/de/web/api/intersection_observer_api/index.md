---
title: Intersection Observer API
slug: Web/API/Intersection_Observer_API
l10n:
  sourceCommit: 832482e02d94d0a0fa864620c922366c09522ae1
---

{{DefaultAPISidebar("Intersection Observer API")}}

Die Intersection Observer API bietet eine Möglichkeit, Änderungen an der Überschneidung eines Zielelements mit einem übergeordneten Element oder mit dem {{Glossary("viewport", "Viewport")}} eines Dokuments der obersten Ebene asynchron zu beobachten.

## Überblick

In der Vergangenheit war es schwierig, die Sichtbarkeit eines Elements oder die relative Sichtbarkeit zweier Elemente zueinander zu ermitteln. Die verfügbaren Lösungen waren unzuverlässig und konnten dazu führen, dass der Browser und die besuchten Websites träge reagierten. Mit der Weiterentwicklung des Webs ist der Bedarf an solchen Informationen gestiegen. Informationen über Überschneidungen werden aus vielen Gründen benötigt, zum Beispiel:

- Um Bilder oder andere Inhalte erst beim Scrollen einer Seite zu laden (Lazy Loading).
- Um Websites mit „unendlichem Scrollen“ umzusetzen, bei denen beim Scrollen immer weitere Inhalte geladen und dargestellt werden, sodass Benutzer nicht zwischen Seiten wechseln müssen.
- Um die Sichtbarkeit von Werbung zu erfassen und Werbeeinnahmen zu berechnen.
- Um anhand der Frage, ob Benutzer das Ergebnis sehen werden, zu entscheiden, ob Aufgaben oder Animationen ausgeführt werden sollen.

Früher wurden zur Erkennung von Überschneidungen Event-Handler und Schleifen eingesetzt, die Methoden wie [`Element.getBoundingClientRect()`](/de/docs/Web/API/Element/getBoundingClientRect) aufriefen, um die benötigten Informationen für jedes betroffene Element zu ermitteln. Da all dieser Code auf dem Haupt-Thread ausgeführt wird, kann schon eine einzige solche Routine Leistungsprobleme verursachen. Wenn eine Website viele dieser Prüfungen durchführt, kann die Situation besonders problematisch werden.

Stellen Sie sich eine Webseite mit unendlichem Scrollen vor. Sie verwendet eine Bibliothek eines Drittanbieters, um regelmäßig auf der Seite platzierte Werbung zu verwalten, enthält hier und da animierte Grafiken und nutzt eine eigene Bibliothek, die Benachrichtigungsfelder und Ähnliches zeichnet. Jede dieser Komponenten hat eigene Routinen zur Erkennung von Überschneidungen, die alle auf dem Haupt-Thread laufen. Den Entwicklern der Website ist das möglicherweise nicht einmal bewusst, da sie die interne Funktionsweise der verwendeten Bibliotheken kaum kennen. Während Benutzer durch die Seite scrollen, werden diese Routinen im Rahmen der Scroll-Verarbeitung ständig ausgeführt. Das Ergebnis kann eine frustrierende Erfahrung mit dem Browser, der Website und dem Computer sein.

Mit der Intersection Observer API kann Code eine Callback-Funktion registrieren, die ausgeführt wird, wenn ein bestimmtes Element eine Überschneidung mit einem anderen Element (oder dem {{Glossary("viewport", "Viewport")}}) beginnt oder beendet oder wenn sich die Überschneidung zweier Elemente um einen festgelegten Betrag ändert. Websites müssen diese Überschneidungen dadurch nicht mehr selbst auf dem Haupt-Thread überwachen. Stattdessen kann der Browser ihre Verwaltung nach eigenem Ermessen optimieren.

Eines kann die Intersection Observer API nicht: Logik anhand der exakten Anzahl überlappender Pixel oder anhand der konkreten Pixel auslösen. Sie deckt nur den häufigen Anwendungsfall ab: „Wenn sie sich ungefähr um _N_ % überschneiden, muss ich etwas tun.“

## Konzepte und Verwendung

Mit der Intersection Observer API können Sie eine Callback-Funktion konfigurieren, die unter einer der folgenden Bedingungen aufgerufen wird:

- Ein **Zielelement** überschneidet sich mit dem Viewport des Geräts oder mit einem angegebenen Element. Das angegebene Element wird im Kontext der Intersection Observer API als **Root-Element** oder **Root** bezeichnet.
- Der Observer wird erstmals angewiesen, ein Zielelement zu beobachten.

In der Regel möchten Sie Änderungen der Überschneidung relativ zum nächsten scrollbaren Vorfahren des Zielelements beobachten. Wenn das Zielelement kein Nachfahre eines scrollbaren Elements ist, verwenden Sie stattdessen den Viewport des Geräts. Um Überschneidungen relativ zum Viewport des Geräts zu beobachten, geben Sie für die Option `root` den Wert `null` an. Eine ausführlichere Erläuterung der Optionen für Intersection Observer folgt weiter unten.

Unabhängig davon, ob Sie den Viewport oder ein anderes Element als Root verwenden, funktioniert die API gleich: Sie führt die von Ihnen bereitgestellte Callback-Funktion aus, wenn sich die Sichtbarkeit des Zielelements so ändert, dass festgelegte Überschneidungsgrade mit dem Root über- oder unterschritten werden.

Der Grad der Überschneidung zwischen dem Zielelement und seinem Root ist das **Überschneidungsverhältnis**. Es gibt den sichtbaren Anteil des Zielelements als Wert zwischen 0,0 und 1,0 an.

### Einen Intersection Observer erstellen

Erstellen Sie einen Intersection Observer, indem Sie seinen Konstruktor aufrufen und ihm eine Callback-Funktion übergeben. Diese wird ausgeführt, sobald ein Schwellenwert in die eine oder andere Richtung überschritten wird:

```js
const options = {
  root: document.querySelector("#scrollArea"),
  rootMargin: "0px",
  scrollMargin: "0px",
  threshold: 1.0,
};

const observer = new IntersectionObserver(callback, options);
```

Ein Schwellenwert von 1,0 bedeutet, dass der Callback aufgerufen wird, wenn das Ziel innerhalb des durch die Option `root` angegebenen Elements zu 100 % sichtbar ist.

#### Optionen für Intersection Observer

Mit dem `options`-Objekt, das an den Konstruktor [`IntersectionObserver()`](/de/docs/Web/API/IntersectionObserver/IntersectionObserver) übergeben wird, steuern Sie, unter welchen Bedingungen der Callback des Observers aufgerufen wird. Es besitzt folgende Felder:

- `root`
  - : Das Element, das als Viewport zur Prüfung der Sichtbarkeit des Ziels verwendet wird. Es muss ein Vorfahre des Ziels sein. Wenn es nicht angegeben wird oder `null` ist, wird standardmäßig der Browser-Viewport verwendet.
- `rootMargin`
  - : Ein Rand um den Root. Eine Zeichenfolge mit einem bis vier Werten, ähnlich der CSS-Eigenschaft {{cssxref("margin")}}, zum Beispiel `"10px 20px 30px 40px"` (oben, rechts, unten, links). Die Werte dürfen nur in Pixeln (`px`) oder Prozent (`%`) angegeben werden. Mit diesen Werten werden die Seiten des Begrenzungsrechtecks des Root-Elements vor der Berechnung von Überschneidungen erweitert oder verkleinert. Negative Werte verkleinern das Begrenzungsrechteck des Root-Elements, positive Werte vergrößern es. Wenn kein Wert angegeben wird, lautet der Standardwert `"0px 0px 0px 0px"`.
- `scrollMargin`
  - : Ein Rand um verschachtelte {{Glossary("scroll_container", "Scroll-Container")}}. Er akzeptiert dieselben Werte und hat denselben Standardwert wie `rootMargin`.
    Die Ränder werden vor der Berechnung von Überschneidungen auf verschachtelte scrollbare Container angewendet.
    Positive Werte vergrößern das Clipping-Rechteck des Containers, sodass sich Ziele bereits überschneiden können, bevor sie sichtbar werden. Negative Werte verkleinern das Clipping-Rechteck.
- `threshold`
  - : Eine einzelne Zahl oder ein Array von Zahlen, die angeben, bei welchem sichtbaren Anteil des Ziels der Callback des Observers ausgeführt werden soll. Wenn Sie nur erkennen möchten, wann die Sichtbarkeit die 50-%-Marke überschreitet, können Sie den Wert 0,5 verwenden. Soll der Callback bei jedem weiteren Schritt von 25 % ausgeführt werden, geben Sie das Array \[0, 0.25, 0.5, 0.75, 1] an. Der Standardwert ist 0. Das bedeutet, dass der Callback ausgeführt wird, sobald sich das Zielelement mit dem Root überschneidet oder dessen Grenze berührt, selbst wenn noch keine Pixel sichtbar sind. Bei einem Wert von 1,0 gilt der Schwellenwert erst dann als überschritten, wenn jedes Pixel sichtbar ist.
- `delay`
  - : Wenn die Sichtbarkeit von Zielen verfolgt wird ([trackVisibility](#trackvisibility) ist `true`), lässt sich damit die Mindestverzögerung zwischen Benachrichtigungen dieses Observers in Millisekunden festlegen.
    Eine Begrenzung der Benachrichtigungshäufigkeit ist sinnvoll, da die Berechnung der Sichtbarkeit rechenintensiv ist.
    Wird die Sichtbarkeit verfolgt, werden Werte unter 100 auf 100 gesetzt. Sie sollten den höchsten noch vertretbaren Wert verwenden.
    Standardmäßig beträgt der Wert 0.
- `trackVisibility` {{experimental_inline}}
  - : Ein boolescher Wert, der angibt, ob dieser `IntersectionObserver` Änderungen der Sichtbarkeit eines Ziels verfolgt.

    Bei `false` meldet der Browser Überschneidungen, wenn das Zielelement in den Viewport des Root-Elements scrollt.
    Bei `true` prüft der Browser zusätzlich, ob das Ziel tatsächlich sichtbar ist und weder von anderen Elementen verdeckt noch möglicherweise durch einen Filter, verringerte Deckkraft oder eine Transformation verzerrt oder verborgen wurde.
    Der Standardwert ist `false`, da die Verfolgung der Sichtbarkeit rechenintensiv ist.
    Wenn diese Option aktiviert ist, sollte auch ein [`delay`](#delay) festgelegt werden.

#### Callbacks bei Änderungen der Überschneidung

Der an den Konstruktor `IntersectionObserver()` übergebene Callback erhält eine Liste von [`IntersectionObserverEntry`](/de/docs/Web/API/IntersectionObserverEntry)-Objekten und den Observer:

```js
const callback = (entries, observer) => {
  entries.forEach((entry) => {
    // Each entry describes an intersection change for one observed
    // target element:
    //   entry.boundingClientRect
    //   entry.intersectionRatio
    //   entry.intersectionRect
    //   entry.isIntersecting
    //   entry.rootBounds
    //   entry.target
    //   entry.time
  });
};
```

Die Liste, die der Callback erhält, enthält für jedes Ereignis, bei dem ein Schwellenwert überschritten wird, ein [`IntersectionObserverEntry`](/de/docs/Web/API/IntersectionObserverEntry)-Objekt. Mehrere Einträge können gleichzeitig eingehen, entweder von mehreren Zielen oder von einem einzelnen Ziel, das innerhalb kurzer Zeit mehrere Schwellenwerte überschreitet. Die Einträge werden über eine Warteschlange übermittelt und sollten daher nach ihrem Entstehungszeitpunkt geordnet sein. Verwenden Sie für eine korrekte Sortierung jedoch vorzugsweise [`IntersectionObserverEntry.time`](/de/docs/Web/API/IntersectionObserverEntry/time). Jeder Eintrag beschreibt unter anderem, wie stark sich ein bestimmtes Element mit dem Root-Element überschneidet und ob das Element als sich überschneidend gilt. Ein Eintrag enthält nur Informationen zu diesem konkreten Zeitpunkt. Wenn Sie Informationen benötigen, die eine Beobachtung über einen längeren Zeitraum erfordern, etwa Scrollrichtung und -geschwindigkeit, müssen Sie diese gegebenenfalls selbst berechnen, indem Sie zuvor empfangene Einträge speichern.

Beachten Sie, dass Ihr Callback auf dem Haupt-Thread ausgeführt wird. Er sollte so schnell wie möglich arbeiten. Wenn zeitaufwendige Arbeiten erforderlich sind, verwenden Sie [`Window.requestIdleCallback()`](/de/docs/Web/API/Window/requestIdleCallback).

Der folgende Codeausschnitt zeigt einen Callback, der zählt, wie oft Elemente vom Zustand ohne Überschneidung mit dem Root in einen Zustand mit mindestens 75 % Überschneidung wechseln. Bei einem Schwellenwert von 0,0 (dem Standardwert) wird der Callback ungefähr dann aufgerufen, wenn sich der boolesche Wert von [`isIntersecting`](/de/docs/Web/API/IntersectionObserverEntry/isIntersecting) ändert. Daher prüft der Codeausschnitt zunächst, ob es sich um einen Übergang in den Zustand mit Überschneidung handelt. Anschließend ermittelt er, ob [`intersectionRatio`](/de/docs/Web/API/IntersectionObserverEntry/intersectionRatio) über 75 % liegt, und erhöht gegebenenfalls den Zähler.

```js
const intersectionCallback = (entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      let elem = entry.target;

      if (entry.intersectionRatio >= 0.75) {
        intersectionCounter++;
      }
    }
  });
};
```

#### Ein zu beobachtendes Element festlegen

Nachdem Sie den Observer erstellt haben, müssen Sie ihm ein Zielelement zur Beobachtung übergeben:

```js
const target = document.querySelector("#listItem");
observer.observe(target);

// the callback we set up for the observer will be executed now for the first time
// it waits until we assign a target to our observer (even if the target is currently not visible)
```

Sobald das Ziel einen für den `IntersectionObserver` festgelegten Schwellenwert erreicht, wird der Callback aufgerufen.

Beachten Sie außerdem: Wenn Sie die Option `root` angegeben haben, muss das Ziel ein Nachfahre des Root-Elements sein.

### Wie Überschneidungen berechnet werden

Alle von der Intersection Observer API berücksichtigten Flächen sind Rechtecke. Bei unregelmäßig geformten Elementen wird das kleinste Rechteck zugrunde gelegt, das sämtliche Teile des Elements umschließt. Ist der sichtbare Teil eines Elements nicht rechteckig, gilt entsprechend das kleinste Rechteck, das alle sichtbaren Teile des Elements enthält, als dessen Überschneidungsrechteck.

Es ist hilfreich zu verstehen, wie die verschiedenen Eigenschaften von [`IntersectionObserverEntry`](/de/docs/Web/API/IntersectionObserverEntry) eine Überschneidung beschreiben.

#### Der Intersection Root und der Root-Rand

Bevor wir die Überschneidung eines Elements mit einem Container verfolgen können, müssen wir wissen, welcher Container gemeint ist. Dieser Container ist der **Intersection Root** oder das **Root-Element**. Das kann ein bestimmtes Element im Dokument sein, das ein Vorfahre des zu beobachtenden Elements ist. Alternativ kann `null` angegeben werden, um den Viewport des Dokuments als Container zu verwenden.

Das **_Überschneidungsrechteck des Root_** ist das Rechteck, mit dem das Ziel oder die Ziele verglichen werden. Es wird folgendermaßen bestimmt:

- Ist der Intersection Root der implizite Root, also das [`Document`](/de/docs/Web/API/Document) der obersten Ebene, entspricht das Überschneidungsrechteck des Root dem Rechteck des Viewports.
- Hat der Intersection Root einen Overflow-Clip, entspricht das Überschneidungsrechteck des Root dem Inhaltsbereich des Root-Elements.
- Andernfalls entspricht das Überschneidungsrechteck des Root dessen begrenzendem Client-Rechteck, wie es ein Aufruf von [`getBoundingClientRect()`](/de/docs/Web/API/Element/getBoundingClientRect) zurückgibt.

Das Überschneidungsrechteck des Root kann zusätzlich angepasst werden, indem beim Erstellen des [`IntersectionObserver`](/de/docs/Web/API/IntersectionObserver) der **Root-Rand** `rootMargin` festgelegt wird. Die Werte in `rootMargin` definieren Abstände, die den jeweiligen Seiten des Begrenzungsrechtecks des Intersection Root hinzugefügt werden. So entstehen die endgültigen Grenzen des Root-Rechtecks, die beim Ausführen des Callbacks in [`IntersectionObserverEntry.rootBounds`](/de/docs/Web/API/IntersectionObserverEntry/rootBounds) bereitgestellt werden. Positive Werte vergrößern das Rechteck, negative verkleinern es. Jeder Abstandswert kann nur in Pixeln (px) oder Prozent (%) angegeben werden.

Durch das Vergrößern des Rechtecks mithilfe des Root-Rands können Ziele, die über den sichtbaren Bereich hinausragen, den Root bereits überschneiden, bevor sie sichtbar werden.
So können beispielsweise Bilder schon kurz vor dem Zeitpunkt geladen werden, an dem sie ins Blickfeld kommen, statt erst dann, wenn sie sichtbar werden.

Im folgenden Beispiel gibt es ein scrollbares Feld und ein Element, das anfangs außerhalb des sichtbaren Bereichs liegt.
Sie können den rechten Root-Rand anpassen und Folgendes beobachten:

- Ist der Rand positiv, gilt das rote Element als sich mit dem Root überschneidend, obwohl es nicht sichtbar ist, weil es sich mit dem Randbereich des Root überschneidet.
- Ist der Rand negativ, gilt das rote Element selbst dann noch nicht als sich mit dem Root überschneidend, wenn es bereits sichtbar wird. Der Grund ist das verkleinerte Begrenzungsrechteck des Root.

```html hidden
<div class="demo">
  <div id="container">
    <div id="elem"></div>
    <div id="gutter"></div>
  </div>
  <div id="marginIndicator"></div>
</div>
<div class="controls">
  <label>
    Set the right margin of the root:
    <input id="margin" type="number" value="0" step="5" />px
  </label>
  <label>
    You can also use this slider to scroll the container:
    <input id="scrollAmount" type="range" min="0" max="300" value="0" />
  </label>
  <p>Current intersection ratio: <span id="output"></span></p>
</div>
```

```css hidden
.demo {
  display: flex;
}

.controls {
  display: flex;
  flex-direction: column;
}

#container {
  position: relative;
  width: 200px;
  height: 100px;
  overflow-x: scroll;
  border: 1px solid black;
}

#marginIndicator {
  position: relative;
  height: 100px;
  background-color: blue;
  opacity: 0.5;
}

#elem {
  background-color: red;
  width: 100px;
  height: 100px;
  position: absolute;
  left: 200px;
}

#gutter {
  width: 500px;
  height: 100px;
}
```

```js hidden
let observer;
function createObserver() {
  if (observer) {
    observer.disconnect();
  }
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        output.textContent = entry.intersectionRatio.toFixed(2);
      });
    },
    {
      threshold: Array.from({ length: 1000 }, (_, i) => i / 1000),
      root: container,
      rootMargin: `0px ${margin.value}px 0px 0px`,
    },
  );
  if (margin.valueAsNumber < 0) {
    marginIndicator.style.width = `${-margin.valueAsNumber}px`;
    marginIndicator.style.left = `${margin.valueAsNumber}px`;

    marginIndicator.style.backgroundColor = "blue";
  } else {
    marginIndicator.style.width = `${margin.valueAsNumber}px`;
    marginIndicator.style.left = "0px";
    marginIndicator.style.backgroundColor = "green";
  }
  observer.observe(elem);
}
createObserver();
margin.addEventListener("input", () => {
  createObserver();
});
scrollAmount.addEventListener("input", () => {
  container.scrollLeft = scrollAmount.value;
});
```

{{EmbedLiveSample("the intersection root and root margin", "", 200)}}

#### Der Intersection Root und der Scroll-Rand

Stellen Sie sich ein Root-Element vor, das verschachtelte {{Glossary("scroll_container", "Scroll-Container")}} enthält. Sie möchten Überschneidungen mit einem Ziel innerhalb eines dieser scrollbaren Container beobachten.
Standardmäßig werden Überschneidungen mit dem Zielelement beobachtbar, sobald das Ziel innerhalb des durch den Root definierten Bereichs sichtbar ist.
Anders ausgedrückt: Der Container muss in den sichtbaren Bereich des Root gescrollt worden sein und das Ziel innerhalb des Clipping-Rechtecks seines Containers sichtbar sein.

Mit einem Scroll-Rand können Sie Überschneidungen bereits beobachten, bevor das Ziel in seinem Scroll-Container sichtbar wird, oder erst danach.
Der Rand wird auf alle verschachtelten Scroll-Container im Root angewendet, einschließlich des Root-Elements, falls es selbst ein Scroll-Container ist. Dadurch wird der zur Berechnung von Überschneidungen verwendete Clipping-Bereich vergrößert (positive Ränder) oder verkleinert (negative Ränder).

> [!NOTE]
> Sie könnten für jeden Scroll-Container, für den Sie einen Scroll-Rand benötigen, einen eigenen Intersection Observer erstellen und mit der Eigenschaft für den Root-Rand einen ähnlichen Effekt erzielen.
> Ein Scroll-Rand ist einfacher zu handhaben, da in den meisten Fällen ein einziger Intersection Observer für alle verschachtelten Ziele genügt.

Im folgenden Beispiel gibt es ein scrollbares Feld und ein Bilderkarussell, das anfangs außerhalb des sichtbaren Bereichs liegt.
Ein Observer auf dem Root-Element beobachtet die Bildelemente innerhalb des Karussells.
Sobald sich ein Bildelement mit dem Root-Element überschneidet, wird das Bild geladen, die Überschneidung protokolliert und die Beobachtung für dieses Bild beendet.

Scrollen Sie nach unten, um das Karussell anzuzeigen.
Die sichtbaren Bilder sollten sofort geladen werden.
Wenn Sie im Karussell scrollen, sollten Sie beobachten können, dass Bilder geladen werden, sobald das jeweilige Element sichtbar wird.

Nachdem Sie das Beispiel zurückgesetzt haben, können Sie mit dem bereitgestellten Steuerelement den prozentualen Scroll-Rand ändern.
Wenn Sie einen positiven Wert wie 20 % festlegen, wird das Clipping-Rechteck des Scroll-Containers um 20 % vergrößert. Sie sollten dann beobachten können, dass Bilder erkannt und geladen werden, bevor sie ins Blickfeld kommen.
Bei einem negativen Wert wird die Überschneidung dagegen erst erkannt, wenn die Bilder bereits sichtbar sind.

```html hidden
<button id="reset" type="button">Reset</button>
```

```html hidden
<div id="root-container">
  <p>content before (scroll down to carousel)</p>

  <div class="flex-container">
    <div class="carousel">
      <img
        src=""
        data-src="ballon-portrait.jpg"
        class="lazy-carousel-img"
        alt="Balloon portrait" />
      <img
        src=""
        data-src="balloon-small.jpg"
        class="lazy-carousel-img"
        alt="balloon-small" />
      <img
        src=""
        data-src="surfer.jpg"
        class="lazy-carousel-img"
        alt="surfer" />
      <img
        src=""
        data-src="border-diamonds.png"
        class="lazy-carousel-img"
        alt="border-diamonds" />
      <img src="" data-src="fire.png" class="lazy-carousel-img" alt="fire" />
      <img
        src=""
        data-src="puppy-header.jpg"
        class="lazy-carousel-img"
        alt="puppy" />
      <img src="" data-src="moon.jpg" class="lazy-carousel-img" alt="moon" />
      <img src="" data-src="rhino.jpg" class="lazy-carousel-img" alt="rhino" />
    </div>
    <div id="margin-indicator"></div>
  </div>
  <p>content after</p>
</div>
```

```html hidden
<div class="controls">
  <label>
    Set the right margin of the scroll root:
    <input id="margin" type="number" value="0" step="5" />%
  </label>
</div>
```

```html hidden
<pre id="log"></pre>
```

```css hidden
#root-container {
  height: 250px;
  overflow-y: auto;
  border: solid blue;
}

.controls {
  margin-top: 10px;
}

p {
  height: 50vh;
}

.flex-container {
  display: flex;
}

#margin-indicator {
  position: relative;
  height: 100px;
  width: 1px;
  background-color: red;
  opacity: 0.5;
  display: flex;
}

.carousel {
  width: 300px;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  display: flex;
  border: solid;
  /* outline: 200px solid rgba(0, 0, 0, 0.1); */
}
.carousel img {
  scroll-snap-stop: always;
  scroll-snap-align: start;
  display: block;
  width: 195px;
  height: 99px;
  min-width: 195px;
  min-height: 99px;
  margin-right: 10px;
  background-color: #eeeeee; /* Placeholder background */
}

#log {
  height: 100px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

```js hidden
const reload = document.querySelector("#reset");

reload.addEventListener("click", () => {
  window.location.reload(true);
});

const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText = `${logElement.innerText}${text}\n`;
  logElement.scrollTop = logElement.scrollHeight;
}
```

```js hidden
const rootContainer = document.getElementById("root-container");
const marginIndicator = document.getElementById("margin-indicator");
const carousel = document.querySelector(".carousel");
const lazyImages = carousel.querySelectorAll(".lazy-carousel-img");
let imageObserver;

function createImageObserver() {
  if (imageObserver) {
    imageObserver.disconnect();
  }

  let observerOptions = {
    root: rootContainer,
    rootMargin: "0px", // No extra margin
    scrollMargin: `${margin.valueAsNumber}%`, // No extra margin / Can be set
    threshold: 0.01, // Trigger when 1% of the image is visible
  };

  imageObserver = new IntersectionObserver((entries, observer) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        const img = entry.target;
        log(`intersect: ${img.dataset.src}`); // Only on first intersection
        img.src = `https://mdn.github.io/shared-assets/images/examples/${img.dataset.src}`; // Load image by setting src
        img.classList.remove("lazy-carousel-img"); // Remove the class
        observer.unobserve(img); // Stop observing once loaded
      }
    });
  }, observerOptions);

  if (margin.valueAsNumber < 0) {
    marginIndicator.style.width = `${-margin.valueAsNumber}px`;
    marginIndicator.style.left = `${margin.valueAsNumber}px`;
    marginIndicator.style.backgroundColor = "blue";
  } else {
    marginIndicator.style.width = `${margin.valueAsNumber}px`;
    marginIndicator.style.left = "0px";
    marginIndicator.style.backgroundColor = "green";
  }

  lazyImages.forEach((image) => {
    imageObserver.observe(image); // Start observing each image
  });
}

if ("IntersectionObserver" in window) {
  createImageObserver();
  margin.addEventListener("input", () => {
    createImageObserver();
  });
} else {
  // Fallback for browsers that don't support Intersection Observer
  // Loads all images immediately if Intersection Observer is not supported.
  lazyImages.forEach((img) => {
    img.src = img.dataset.src;
    img.classList.remove("lazy-carousel-img");
  });
  console.warn(
    "Intersection Observer not supported. All carousel images loaded.",
  );
}
```

{{EmbedLiveSample("The intersection root and scroll margin","100%","500px")}}

#### Schwellenwerte

Die Intersection Observer API meldet nicht jede noch so kleine Änderung des sichtbaren Anteils eines Zielelements, sondern verwendet **Schwellenwerte**. Beim Erstellen eines Observers können Sie einen oder mehrere numerische Werte angeben, die sichtbare Anteile des Zielelements darstellen. Die API meldet dann nur Änderungen der Sichtbarkeit, bei denen einer dieser Schwellenwerte über- oder unterschritten wird.

Wenn Sie beispielsweise jedes Mal benachrichtigt werden möchten, wenn sich die Sichtbarkeit eines Ziels in die eine oder andere Richtung über eine der 25-%-Marken bewegt, geben Sie beim Erstellen des Observers das Array \[0, 0.25, 0.5, 0.75, 1] als Liste der Schwellenwerte an.

Wenn der Callback aufgerufen wird, erhält er eine Liste von `IntersectionObserverEntry`-Objekten. Sie enthält für jedes beobachtete Ziel einen Eintrag, dessen Überschneidungsgrad mit dem Root sich so verändert hat, dass einer der Schwellenwerte in die eine oder andere Richtung überschritten wurde.

Ob sich das Ziel _derzeit_ mit dem Root überschneidet, erkennen Sie an der Eigenschaft [`isIntersecting`](/de/docs/Web/API/IntersectionObserverEntry/isIntersecting) des Eintrags. Hat sie den Wert `true`, überschneidet sich das Ziel zumindest teilweise mit dem Root-Element oder dem Dokument. So können Sie feststellen, ob der Eintrag einen Übergang vom Zustand mit Überschneidung zu einem Zustand ohne Überschneidung oder den umgekehrten Übergang beschreibt.

Beachten Sie, dass ein Überschneidungsrechteck mit einer Fläche von null möglich ist. Das kann vorkommen, wenn die Überschneidung genau auf der gemeinsamen Grenze liegt oder die Fläche von [`boundingClientRect`](/de/docs/Web/API/IntersectionObserverEntry/boundingClientRect) null ist. Wenn Ziel und Root lediglich eine Grenzlinie gemeinsam haben, gilt dies nicht als Übergang in einen Zustand mit Überschneidung.

Um ein Gefühl dafür zu bekommen, wie Schwellenwerte funktionieren, scrollen Sie im folgenden Feld. Jedes farbige Feld darin zeigt in allen vier Ecken an, welcher Anteil von ihm sichtbar ist. So können Sie beobachten, wie sich diese Verhältnisse beim Scrollen des Containers ändern. Für jedes Feld gelten andere Schwellenwerte:

- Das erste Feld hat für jeden Prozentpunkt der Sichtbarkeit einen Schwellenwert. Das Array [`IntersectionObserver.thresholds`](/de/docs/Web/API/IntersectionObserver/thresholds) lautet also `[0.00, 0.01, 0.02, /*…,*/ 0.99, 1.00]`.
- Das zweite Feld hat einen einzigen Schwellenwert bei 50 %.
- Das dritte Feld hat für jeweils 10 % Sichtbarkeit einen Schwellenwert (0 %, 10 %, 20 % usw.).
- Das letzte Feld hat für jeweils 25 % einen Schwellenwert.

```html hidden
<template id="boxTemplate">
  <div class="sampleBox">
    <div class="label topLeft"></div>
    <div class="label topRight"></div>
    <div class="label bottomLeft"></div>
    <div class="label bottomRight"></div>
  </div>
</template>

<main>
  <div class="contents">
    <div class="wrapper"></div>
  </div>
</main>
```

```css hidden
.contents {
  position: absolute;
  width: 700px;
  height: 1725px;
}

.wrapper {
  position: relative;
  top: 600px;
}

.sampleBox {
  position: relative;
  left: 175px;
  width: 150px;
  background-color: rgb(245 170 140);
  border: 2px solid rgb(201 126 17);
  padding: 4px;
  margin-bottom: 6px;
}

#box1 {
  height: 200px;
}

#box2 {
  height: 75px;
}

#box3 {
  height: 150px;
}

#box4 {
  height: 100px;
}

.label {
  font:
    14px "Open Sans",
    "Arial",
    sans-serif;
  position: absolute;
  margin: 0;
  background-color: rgb(255 255 255 / 70%);
  border: 1px solid rgb(0 0 0 / 70%);
  width: 3em;
  height: 18px;
  padding: 2px;
  text-align: center;
}

.topLeft {
  left: 2px;
  top: 2px;
}

.topRight {
  right: 2px;
  top: 2px;
}

.bottomLeft {
  bottom: 2px;
  left: 2px;
}

.bottomRight {
  bottom: 2px;
  right: 2px;
}
```

```js hidden
let observers = [];

startup = () => {
  const wrapper = document.querySelector(".wrapper");
  const template = document.querySelector("#boxTemplate");

  // Options for the observers

  const observerOptions = {
    root: null,
    rootMargin: "0px",
    threshold: [],
  };

  // An array of threshold sets for each of the boxes. The
  // first box's thresholds are set programmatically
  // since there will be so many of them (for each percentage
  // point).

  const thresholdSets = [
    [],
    [0.5],
    [0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0],
    [0, 0.25, 0.5, 0.75, 1.0],
  ];

  for (let i = 0; i <= 1.0; i += 0.01) {
    thresholdSets[0].push(i);
  }

  // Add each box, creating a new observer for each

  for (let i = 0; i < 4; i++) {
    const newBox = document.importNode(template.content, true);
    const boxID = `box${i + 1}`;
    newBox.querySelector(".sampleBox").id = boxID;
    wrapper.appendChild(newBox);

    // Set up the observer for this box

    observerOptions.threshold = thresholdSets[i];
    observers[i] = new IntersectionObserver(
      intersectionCallback,
      observerOptions,
    );
    observers[i].observe(document.querySelector(`#${boxID}`));
  }

  // Scroll to the starting position

  document.scrollingElement.scrollTop =
    wrapper.firstElementChild.getBoundingClientRect().top + window.scrollY;
  document.scrollingElement.scrollLeft = 750;
};

intersectionCallback = (entries) => {
  entries.forEach((entry) => {
    const box = entry.target;
    const visiblePct = `${Math.floor(entry.intersectionRatio * 100)}%`;

    box.querySelector(".topLeft").textContent = visiblePct;
    box.querySelector(".topRight").textContent = visiblePct;
    box.querySelector(".bottomLeft").textContent = visiblePct;
    box.querySelector(".bottomRight").textContent = visiblePct;
  });
};

startup();
```

{{EmbedLiveSample("Thresholds", 500, 500)}}

#### Sichtbarkeit verfolgen und Verzögerung festlegen

Standardmäßig benachrichtigt der Observer Sie, wenn das Zielelement in den Viewport des Root-Elements scrollt.
Das reicht in vielen Situationen aus. Manchmal ist es jedoch wichtig, dass Überschneidungen nicht gemeldet werden, wenn das Ziel „visuell beeinträchtigt“ ist.
Bei der Erfassung von Analysedaten oder Werbeeinblendungen ist es beispielsweise wichtig, dass Zielelemente weder ganz noch teilweise verborgen oder verzerrt sind.

Mit der Einstellung `trackVisibility` weisen Sie den Observer an, nur Überschneidungen von Zielen zu melden, die der Browser nicht als visuell beeinträchtigt einstuft, etwa durch eine veränderte Deckkraft oder einen angewendeten Filter beziehungsweise eine Transformation.
Der Algorithmus ist zurückhaltend und lässt möglicherweise Elemente aus, die technisch gesehen sichtbar sind, beispielsweise solche mit nur leicht verringerter Deckkraft.

Die Berechnung der Sichtbarkeit ist rechenintensiv und sollte nur verwendet werden, wenn sie erforderlich ist.
Wenn Sie die Sichtbarkeit verfolgen, sollten Sie außerdem ein [`delay`](/de/docs/Web/API/IntersectionObserver/delay) festlegen, um ein Mindestintervall zwischen Meldungen zu bestimmen.
Es wird empfohlen, die Verzögerung auf den höchsten noch vertretbaren Wert zu setzen. Bei der Verfolgung der Sichtbarkeit beträgt die Mindestverzögerung 100 Millisekunden.

#### Clipping und das Überschneidungsrechteck

Der Browser berechnet das endgültige Überschneidungsrechteck wie folgt. Diese Schritte erfolgen automatisch, doch ihr Verständnis kann Ihnen helfen, genauer nachzuvollziehen, wann Überschneidungen auftreten.

1. Das Begrenzungsrechteck des Zielelements, also das kleinste Rechteck, das die Begrenzungsrechtecke aller Bestandteile des Elements vollständig umfasst, wird durch Aufruf von [`getBoundingClientRect()`](/de/docs/Web/API/Element/getBoundingClientRect) für das Ziel ermittelt.
   Dies ist die größtmögliche Ausdehnung des Überschneidungsrechtecks. In den folgenden Schritten werden alle Bereiche entfernt, die sich nicht überschneiden.
2. Beginnend beim unmittelbar übergeordneten Block des Ziels und von dort nach außen wird das Clipping jedes umschließenden Blocks, sofern vorhanden, auf das Überschneidungsrechteck angewendet.
   Das Clipping eines Blocks wird anhand der Überschneidung der beiden Blöcke und des gegebenenfalls durch die Eigenschaft {{cssxref("overflow")}} festgelegten Clipping-Modus bestimmt. Jeder Wert für `overflow` außer `visible` führt zu Clipping.
3. Ist eines der umschließenden Elemente der Root eines verschachtelten Browsing-Kontexts, beispielsweise das Dokument in einem {{HTMLElement("iframe")}}, wird das Überschneidungsrechteck auf den Viewport dieses Kontexts beschnitten. Anschließend wird die Verarbeitung über den umschließenden Block des Containers nach oben fortgesetzt. Wird also die oberste Ebene eines `<iframe>` erreicht, wird das Überschneidungsrechteck auf den Viewport des Frames beschnitten. Danach wird das übergeordnete Element des Frames als nächster Block auf dem Weg zum Intersection Root verarbeitet.
4. Sobald die Verarbeitung nach oben den Intersection Root erreicht, wird das resultierende Rechteck in dessen Koordinatensystem übertragen.
5. Das resultierende Rechteck wird anschließend mit dem [Überschneidungsrechteck des Root](#der_intersection_root_und_der_root-rand) geschnitten.
6. Abschließend wird dieses Rechteck in das Koordinatensystem des [`document`](/de/docs/Web/API/Document) des Ziels übertragen.

## Schnittstellen

- [`IntersectionObserver`](/de/docs/Web/API/IntersectionObserver)
  - : Die zentrale Schnittstelle der Intersection Observer API. Sie bietet Methoden zum Erstellen und Verwalten eines Observers, der beliebig viele Zielelemente mit derselben Überschneidungskonfiguration beobachten kann. Jeder Observer kann Änderungen der Überschneidung zwischen einem oder mehreren Zielelementen und einem gemeinsamen Vorfahren oder dem {{Glossary("viewport", "Viewport")}} ihres [`Document`](/de/docs/Web/API/Document) der obersten Ebene asynchron beobachten. Der Vorfahre oder Viewport wird als **Root** bezeichnet.
- [`IntersectionObserverEntry`](/de/docs/Web/API/IntersectionObserverEntry)
  - : Beschreibt die Überschneidung zwischen dem Zielelement und seinem Root-Container zu einem bestimmten Zeitpunkt eines Übergangs. Objekte dieses Typs erhalten Sie nur auf zwei Arten: als Eingabe für Ihren `IntersectionObserver`-Callback oder durch Aufruf von [`IntersectionObserver.takeRecords()`](/de/docs/Web/API/IntersectionObserver/takeRecords).

## Ein einfaches Beispiel

In diesem einfachen Beispiel ändern sich Farbe und Transparenz eines Zielelements, je nachdem, wie viel davon sichtbar ist. Unter [Die Sichtbarkeitsdauer von Elementen mit der Intersection Observer API messen](/de/docs/Web/API/Intersection_Observer_API/Timing_element_visibility) finden Sie ein ausführlicheres Beispiel. Es zeigt, wie Sie messen können, wie lange eine Gruppe von Elementen, etwa Werbeanzeigen, für Benutzer sichtbar ist, und wie Sie auf diese Informationen reagieren können, indem Sie Statistiken erfassen oder Elemente aktualisieren.

### HTML

Das HTML für dieses Beispiel ist sehr kurz. Es enthält als zentrales Element das Feld, das wir beobachten werden (mit der ID `"box"`), sowie einige Inhalte innerhalb des Felds.

```html
<div id="box">
  <div class="vertical">Welcome to <strong>The Box!</strong></div>
</div>
```

### CSS

Das CSS ist für dieses Beispiel nicht besonders wichtig. Es legt das Layout des Elements fest und sorgt dafür, dass die Attribute {{cssxref("background-color")}} und {{cssxref("border")}} an [CSS-Übergängen](/de/docs/Web/CSS/Guides/Transitions) teilnehmen können. Diese verwenden wir, um das Aussehen des Elements zu ändern, wenn es mehr oder weniger verdeckt wird.

```css
#box {
  background-color: rgb(40 40 190 / 100%);
  border: 4px solid rgb(20 20 120);
  transition:
    background-color 1s,
    border 1s;
  width: 350px;
  height: 350px;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.vertical {
  color: white;
  font: 32px "Arial";
}

.extra {
  width: 350px;
  height: 350px;
  margin-top: 10px;
  border: 4px solid rgb(20 20 120);
  text-align: center;
  padding: 20px;
}
```

### JavaScript

Sehen wir uns abschließend den JavaScript-Code an, der die Intersection Observer API verwendet.

#### Einrichtung

Zunächst müssen wir einige Variablen vorbereiten und den Observer einrichten.

```js
const numSteps = 20.0;

const boxElement = document.querySelector("#box");
let prevRatio = 0.0;
let increasingColor = "rgb(40 40 190 / ratio)";
let decreasingColor = "rgb(190 40 40 / ratio)";

createObserver();
```

Wir richten folgende Konstanten und Variablen ein:

- `numSteps`
  - : Eine Konstante, die angibt, wie viele Schwellenwerte wir zwischen einem Sichtbarkeitsverhältnis von 0,0 und 1,0 verwenden möchten.
- `prevRatio`
  - : In dieser Variablen wird das Sichtbarkeitsverhältnis gespeichert, das beim letzten Überschreiten eines Schwellenwerts vorlag. Damit können wir feststellen, ob das Zielelement sichtbarer oder weniger sichtbar wird.
- `increasingColor`
  - : Eine Zeichenfolge, die eine Farbe definiert, die wir auf das Zielelement anwenden, wenn das Sichtbarkeitsverhältnis steigt. Das Wort „ratio“ in dieser Zeichenfolge wird durch das aktuelle Sichtbarkeitsverhältnis des Ziels ersetzt. Dadurch ändert das Element nicht nur seine Farbe, sondern wird auch zunehmend deckend, je weniger es verdeckt ist.
- `decreasingColor`
  - : Ebenso ist dies eine Zeichenfolge, die eine Farbe definiert, die wir anwenden, wenn das Sichtbarkeitsverhältnis sinkt.

Mit [`querySelector()`](/de/docs/Web/API/Document/querySelector) erhalten wir eine Referenz auf das Element mit der ID `"box"`. Anschließend rufen wir die Methode `createObserver()` auf, die wir gleich erstellen werden und die den Intersection Observer erstellt und einrichtet.

#### Den Intersection Observer erstellen

Die Methode `createObserver()` wird aufgerufen, sobald die Seite vollständig geladen ist. Sie erstellt den neuen [`IntersectionObserver`](/de/docs/Web/API/IntersectionObserver) und beginnt mit der Beobachtung des Zielelements.

```js
function createObserver() {
  const options = {
    root: null,
    rootMargin: "0px",
    threshold: buildThresholdList(),
  };

  const observer = new IntersectionObserver(handleIntersect, options);
  observer.observe(boxElement);
}
```

Zunächst wird ein `options`-Objekt mit den Einstellungen für den Observer angelegt. Wir möchten Änderungen der Sichtbarkeit des Zielelements relativ zum Viewport des Dokuments beobachten. Deshalb ist `root` auf `null` gesetzt. Wir benötigen keinen Rand; daher wird für `rootMargin` der Wert "0px" angegeben. So beobachtet der Observer Änderungen der Überschneidung zwischen den Grenzen des Zielelements und denen des Viewports, ohne zusätzlichen oder abgezogenen Bereich.

Die Liste der Schwellenwerte für das Sichtbarkeitsverhältnis, `threshold`, wird von der Funktion `buildThresholdList()` erstellt. In diesem Beispiel wird die Liste programmatisch erzeugt, weil sie mehrere Werte enthält und deren Anzahl anpassbar sein soll.

Sobald `options` bereit ist, erstellen wir den neuen Observer durch Aufruf des Konstruktors [`IntersectionObserver()`](/de/docs/Web/API/IntersectionObserver/IntersectionObserver). Dabei geben wir die Funktion `handleIntersect()`, die beim Überschreiten eines unserer Schwellenwerte aufgerufen werden soll, und unsere Optionen an. Anschließend rufen wir für den zurückgegebenen Observer [`observe()`](/de/docs/Web/API/IntersectionObserver/observe) auf und übergeben das gewünschte Zielelement.

Wenn wir Änderungen der Sichtbarkeit mehrerer Elemente relativ zum Viewport beobachten möchten, können wir `observer.observe()` für jedes dieser Elemente aufrufen.

#### Das Array der Schwellenwertverhältnisse erstellen

Die Funktion `buildThresholdList()`, die die Liste der Schwellenwerte erstellt, sieht so aus:

```js
function buildThresholdList() {
  const thresholds = [];
  const numSteps = 20;

  for (let i = 1.0; i <= numSteps; i++) {
    const ratio = i / numSteps;
    thresholds.push(ratio);
  }

  thresholds.push(0);
  return thresholds;
}
```

Sie erstellt ein Array von Schwellenwerten, die jeweils ein Verhältnis zwischen 0,0 und 1,0 darstellen. Dazu fügt sie für jede ganze Zahl `i` zwischen 1 und `numSteps` den Wert `i/numSteps` zum Array `thresholds` hinzu. Außerdem fügt sie 0 hinzu, damit auch dieser Wert enthalten ist. Beim Standardwert von `numSteps` (20) ergibt sich folgende Liste von Schwellenwerten:

<table class="standard-table">
    <thead>
      <tr>
        <th>Nr.</th>
        <th>Verhältnis</th>
        <th>Nr.</th>
        <th>Verhältnis</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th>0</th>
        <td>0.05</td>
        <th>11</th>
        <td>0.6</td>
      </tr>
      <tr>
        <th>1</th>
        <td>0.1</td>
        <th>12</th>
        <td>0.65</td>
      </tr>
      <tr>
        <th>2</th>
        <td>0.15</td>
        <th>13</th>
        <td>0.7</td>
      </tr>
      <tr>
        <th>3</th>
        <td>0.2</td>
        <th>14</th>
        <td>0.75</td>
      </tr>
      <tr>
        <th>4</th>
        <td>0.25</td>
        <th>15</th>
        <td>0.8</td>
      </tr>
      <tr>
        <th>5</th>
        <td>0.3</td>
        <th>16</th>
        <td>0.85</td>
      </tr>
      <tr>
        <th>6</th>
        <td>0.35</td>
        <th>17</th>
        <td>0.9</td>
      </tr>
      <tr>
        <th>7</th>
        <td>0.4</td>
        <th>18</th>
        <td>0.95</td>
      </tr>
      <tr>
        <th>8</th>
        <td>0.45</td>
        <th>19</th>
        <td>1</td>
      </tr>
      <tr>
        <th>9</th>
        <td>0.5</td>
        <th>20</th>
        <td>0</td>
      </tr>
      <tr>
        <th>10</th>
        <td>0.55</td>
      </tr>
    </tbody>
</table>

Natürlich könnten wir das Array der Schwellenwerte auch fest in den Code schreiben, und häufig ist das die einfachste Lösung. Dieses Beispiel lässt jedoch Raum, beispielsweise Steuerelemente zum Anpassen der Abstufung hinzuzufügen.

#### Änderungen der Überschneidung verarbeiten

Wenn der Browser erkennt, dass das Zielelement – in unserem Fall das Element mit der ID `"box"` – so weit sichtbar oder verdeckt geworden ist, dass sein Sichtbarkeitsverhältnis einen Schwellenwert aus unserer Liste überschreitet, ruft er unsere Handler-Funktion `handleIntersect()` auf:

```js
function handleIntersect(entries, observer) {
  entries.forEach((entry) => {
    if (entry.intersectionRatio > prevRatio) {
      entry.target.style.backgroundColor = increasingColor.replace(
        "ratio",
        entry.intersectionRatio,
      );
    } else {
      entry.target.style.backgroundColor = decreasingColor.replace(
        "ratio",
        entry.intersectionRatio,
      );
    }

    prevRatio = entry.intersectionRatio;
  });
}
```

Für jeden [`IntersectionObserverEntry`](/de/docs/Web/API/IntersectionObserverEntry) in der Liste `entries` prüfen wir, ob dessen [`intersectionRatio`](/de/docs/Web/API/IntersectionObserverEntry/intersectionRatio) steigt. Falls ja, setzen wir {{cssxref("background-color")}} des Ziels auf die Zeichenfolge in `increasingColor` (zur Erinnerung: `"rgb(40 40 190 / ratio)"`) und ersetzen darin das Wort „ratio“ durch den Wert von `intersectionRatio` des Eintrags. Dadurch ändert sich nicht nur die Farbe, sondern auch die Transparenz des Zielelements: Sinkt das Überschneidungsverhältnis, sinkt auch der Alphawert der Hintergrundfarbe und das Element wird transparenter.

Sinkt `intersectionRatio`, verwenden wir entsprechend die Zeichenfolge `decreasingColor` und ersetzen darin „ratio“ durch `intersectionRatio`, bevor wir `background-color` des Zielelements setzen.

Um verfolgen zu können, ob das Überschneidungsverhältnis steigt oder sinkt, speichern wir schließlich den aktuellen Wert in der Variablen `prevRatio`.

### Ergebnis

Unten sehen Sie das Ergebnis. Scrollen Sie auf dieser Seite nach oben und unten und achten Sie darauf, wie sich dabei das Aussehen des Felds verändert.

{{EmbedLiveSample('A_simple_example', 400, 400)}}

Ein noch ausführlicheres Beispiel finden Sie unter [Die Sichtbarkeitsdauer von Elementen mit der Intersection Observer API messen](/de/docs/Web/API/Intersection_Observer_API/Timing_element_visibility).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Intersection Observer Polyfill](https://github.com/w3c/IntersectionObserver)
- [Die Sichtbarkeitsdauer von Elementen mit der Intersection Observer API messen](/de/docs/Web/API/Intersection_Observer_API/Timing_element_visibility)
- [`IntersectionObserver`](/de/docs/Web/API/IntersectionObserver) und [`IntersectionObserverEntry`](/de/docs/Web/API/IntersectionObserverEntry)
