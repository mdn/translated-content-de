---
title: Grundlagen der Gestaltung eines Videoplayers
slug: Web/Media/Guides/Audio_and_video_delivery/Video_player_styling_basics
l10n:
  sourceCommit: c44d376888d316adba45f7129f824ce25d39cbd9
---

Im vorherigen Artikel [Browserübergreifender Videoplayer](/de/docs/Web/Media/Guides/Audio_and_video_delivery/cross_browser_video_player) haben wir beschrieben, wie Sie mithilfe der Media- und Fullscreen-APIs einen browserübergreifenden HTML-Videoplayer erstellen. Dieser Folgeartikel zeigt, wie Sie den benutzerdefinierten Player gestalten und responsiv machen.

## HTML-Markup

Am HTML-Markup aus dem vorherigen Artikel wurden einige Änderungen vorgenommen. Die benutzerdefinierten Videosteuerelemente und das {{htmlelement("progress")}}-Element befinden sich jetzt in {{htmlelement("div") }}-Elementen statt in Elementen einer ungeordneten Liste.

Das Markup für die benutzerdefinierten Steuerelemente sieht nun so aus:

```html-nolint hidden live-sample___video-player-styled
<figure id="videoContainer">
```

```html hidden live-sample___video-player-styled
<video
  id="video"
  controls
  preload="metadata"
  poster="/shared-assets/images/examples/tears-of-steel-battle-clip-medium-poster.jpg">
  <source
    src="/shared-assets/videos/tears-of-steel-battle-clip-medium.mp4"
    type="video/mp4" />
  <source
    src="/shared-assets/videos/tears-of-steel-battle-clip-medium.webm"
    type="video/webm" />
  <source
    src="/shared-assets/videos/tears-of-steel-battle-clip-medium.ogg"
    type="video/ogg" />
  <!-- Offer download -->
  <a href="/shared-assets/videos/tears-of-steel-battle-clip-medium.mp4"
    >Download MP4</a
  >
</video>
```

```html live-sample___video-player-styled
<div id="video-controls" class="controls" data-state="hidden">
  <button id="play-pause" type="button" data-state="play">Play/Pause</button>
  <button id="stop" type="button" data-state="stop">Stop</button>
  <div class="progress">
    <progress id="progress" value="0">
      <span id="progress-bar"></span>
    </progress>
  </div>
  <button id="mute" type="button" data-state="mute">Mute/Unmute</button>
  <button id="vol-inc" type="button" data-state="vol-up">Vol+</button>
  <button id="vol-dec" type="button" data-state="vol-down">Vol-</button>
  <button id="fs" type="button" data-state="go-fullscreen">Fullscreen</button>
</div>
```

```html hidden live-sample___video-player-styled
  <figcaption>
    &copy; Blender Foundation |
    <a href="https://mango.blender.org">mango.blender.org</a>
  </figcaption>
</figure>
```

Ein `data-state`-Attribut wird an verschiedenen Stellen für die Gestaltung verwendet. Seine Werte werden mit JavaScript gesetzt. Auf die konkreten Implementierungen gehen wir an den entsprechenden Stellen weiter unten ein.

## Gestaltung

Das hier verwendete Design des Videoplayers ist bewusst schlicht. Es soll zeigen, wie sich ein solcher Player gestalten und responsiv machen lässt.

> [!NOTE]
> In einigen Fällen fehlt grundlegendes CSS in den Codebeispielen, weil seine Verwendung offensichtlich oder für die Gestaltung des Videoplayers nicht unmittelbar relevant ist.

```css hidden live-sample___video-player-styled
:root {
  color: #333333;
  font-family:
    "Lucida Grande", "Lucida Sans Unicode", "DejaVu Sans", "Lucida",
    "Helvetica", "Arial", sans-serif;
}
a {
  color: #0095dd;
  text-decoration: none;
}
a:hover,
a:focus {
  color: #2255aa;
  text-decoration: underline;
}
figure {
  max-width: 64rem;
  width: 100%;
  margin: 0;
  padding: 0;
  background-color: #666666;
}
figcaption {
  display: block;
  font-size: 0.75rem;
  color: white;
  margin-top: 0.5rem;
}
video {
  width: 100%;
}
```

### Grundlegende Gestaltung

Der Container für die Videosteuerelemente benötigt einige CSS-Regeln, damit er richtig eingerichtet ist:

```css live-sample___video-player-styled
.controls {
  display: flex;
  align-items: center;
  overflow: hidden;
  width: 100%;
  height: 2rem;
  position: relative;
}
```

Die Position wird auf `relative` gesetzt. Das ist für das responsive Verhalten erforderlich (mehr dazu später).

Wie bereits erwähnt, zeigt ein `data-state`-Attribut an, ob die Videosteuerelemente sichtbar sind. Dafür sind entsprechende CSS-Deklarationen nötig:

```css live-sample___video-player-styled
.controls[data-state="hidden"] {
  display: none;
}
```

### Schaltflächen

Die erste größere Gestaltungsaufgabe besteht darin, die Schaltflächen der Videosteuerung wie echte Schaltflächen aussehen und funktionieren zu lassen.

Jede Schaltfläche erhält einige grundlegende CSS-Regeln:

```css live-sample___video-player-styled
.controls button {
  width: 2rem;
  height: 2rem;
  text-align: center;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  border: none;
  cursor: pointer;
  color: transparent;
  background-color: transparent;
  background-size: contain;
  background-repeat: no-repeat;
  background-position: center;
}
```

Für jede Schaltfläche werden Breite und Höhe auf `2rem` gesetzt. Standardmäßig haben alle {{htmlelement("button") }}-Elemente einen Rahmen, der hier entfernt wird. Da Hintergrundbilder die passenden Symbole anzeigen, wird die Hintergrundfarbe der Schaltflächen auf transparent gesetzt, eine Wiederholung des Bildes verhindert und das Bild vollständig innerhalb des Elements dargestellt. Außerdem gibt es Beschriftungstext, der auf dem Bildschirm nicht sichtbar sein soll. Deshalb wird seine Farbe auf transparent gesetzt.

Für die Zustände `:hover` und `:focus` wird anschließend die Deckkraft der jeweiligen Schaltfläche angepasst:

```css live-sample___video-player-styled
.controls button:hover,
.controls button:focus {
  opacity: 0.5;
}
```

Jedes Schaltflächensymbol ist ein SVG, das in eine Daten-URL eingebettet ist. Das SVG-Markup ist URL-kodiert, damit es direkt im CSS verwendet werden kann.

Da einige Schaltflächen zwei Funktionen haben – etwa Wiedergabe/Pause oder Stummschalten/Stummschaltung aufheben –, müssen ihre unterschiedlichen Zustände gestaltet werden. Wie bereits erwähnt, zeigt ein `data-state`-Attribut den aktuellen Zustand dieser Schaltflächen an.

Für die Schaltfläche zur Wiedergabe und zum Pausieren sind beispielsweise folgende Hintergrundbilder definiert:

```css
.controls button[data-state="play"] {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='40' height='40' viewBox='0 0 40 40'%3E%3Cpath fill-rule='evenodd' d='M6 2H34Q37 2 37 5V33Q37 36 34 36H6Q3 36 3 33V5Q3 2 6 2ZM13 8V30L32 19Z'/%3E%3C/svg%3E");
}

.controls button[data-state="pause"] {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='40' height='40' viewBox='0 0 40 40'%3E%3Cpath fill-rule='evenodd' d='M6 2H34Q37 2 37 5V33Q37 36 34 36H6Q3 36 3 33V5Q3 2 6 2ZM13 10H18V28H13ZM22 10H27V28H22Z'/%3E%3C/svg%3E");
}
```

```css hidden live-sample___video-player-styled
.controls button[data-state="play"] {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='40' height='40' viewBox='0 0 40 40'%3E%3Cpath fill-rule='evenodd' d='M6 2H34Q37 2 37 5V33Q37 36 34 36H6Q3 36 3 33V5Q3 2 6 2ZM13 8V30L32 19Z'/%3E%3C/svg%3E");
}
.controls button[data-state="pause"] {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='40' height='40' viewBox='0 0 40 40'%3E%3Cpath fill-rule='evenodd' d='M6 2H34Q37 2 37 5V33Q37 36 34 36H6Q3 36 3 33V5Q3 2 6 2ZM13 10H18V28H13ZM22 10H27V28H22Z'/%3E%3C/svg%3E");
}
.controls button[data-state="stop"] {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='40' height='40' viewBox='0 0 40 40'%3E%3Cpath fill-rule='evenodd' d='M6 2H34Q37 2 37 5V33Q37 36 34 36H6Q3 36 3 33V5Q3 2 6 2ZM11 10H29V28H11Z'/%3E%3C/svg%3E");
}
.controls button[data-state="mute"] {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='40' height='40' viewBox='0 0 40 40'%3E%3Cpath d='M5 15H11L20 6V34L11 25H5Z'/%3E%3Cpath d='M23 13A7 7 0 0 1 23 27M23 9A11 11 0 0 1 23 31' fill='none' stroke='black' stroke-width='3'/%3E%3C/svg%3E");
}
.controls button[data-state="unmute"] {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='40' height='40' viewBox='0 0 40 40'%3E%3Cpath d='M13 15H19L28 6V34L19 25H13Z'/%3E%3C/svg%3E");
}
.controls button[data-state="vol-up"] {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='40' height='40' viewBox='0 0 40 40'%3E%3Cpath fill-rule='evenodd' d='M6 2H34Q37 2 37 5V33Q37 36 34 36H6Q3 36 3 33V5Q3 2 6 2ZM17 9H23V16H30V22H23V29H17V22H10V16H17Z'/%3E%3C/svg%3E");
}
.controls button[data-state="vol-down"] {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='40' height='40' viewBox='0 0 40 40'%3E%3Cpath fill-rule='evenodd' d='M6 2H34Q37 2 37 5V33Q37 36 34 36H6Q3 36 3 33V5Q3 2 6 2ZM10 16H30V22H10Z'/%3E%3C/svg%3E");
}
.controls button[data-state="go-fullscreen"] {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='40' height='40' viewBox='0 0 40 40'%3E%3Cpath d='M4 3H13L10 6L18 14L15 17L7 9L4 12ZM36 3H27L30 6L22 14L25 17L33 9L36 12ZM4 35H13L10 32L18 24L15 21L7 29L4 26ZM36 35H27L30 32L22 24L25 21L33 29L36 26Z'/%3E%3C/svg%3E");
}
.controls button[data-state="cancel-fullscreen"] {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='40' height='40' viewBox='0 0 40 40'%3E%3Cpath d='M18 17H9L12 14L5 7L8 4L15 11L18 8ZM22 17H31L28 14L35 7L32 4L25 11L22 8ZM18 21H9L12 24L5 31L8 34L15 27L18 30ZM22 21H31L28 24L35 31L32 34L25 27L22 30Z'/%3E%3C/svg%3E");
}
```

Wenn sich der `data-state` der Schaltfläche ändert, wechselt auch das angezeigte Bild. Alle anderen Schaltflächen werden auf ähnliche Weise behandelt.

### Fortschrittsleiste

Für den {{htmlelement("div") }}-Container des {{htmlelement("progress") }}-Elements ist {{cssxref("flex-grow")}} aktiviert. So füllt er den verbleibenden Platz innerhalb der Steuerelemente aus. Außerdem wird ein Zeigercursor angezeigt, um zu verdeutlichen, dass eine Interaktion möglich ist.

```css live-sample___video-player-styled
.controls .progress {
  flex-grow: 1;
  cursor: pointer;
  height: 80%;
}
```

Für das {{htmlelement("progress") }}-Element gelten folgende grundlegende CSS-Regeln:

```css live-sample___video-player-styled
.controls progress {
  display: block;
  width: 100%;
  height: 100%;
  border: none;
  color: #0095dd;
  border-radius: 2px;
  margin: 0 auto;
}
```

Wie {{htmlelement("button") }}-Elemente hat auch {{htmlelement("progress") }} standardmäßig einen Rahmen, der hier entfernt wird. Aus ästhetischen Gründen erhält es außerdem leicht abgerundete Ecken.

Damit Firefox und Chrome die gewünschte Farbe für die Fortschrittsleiste verwenden, müssen einige browserspezifische Eigenschaften festgelegt werden:

```css live-sample___video-player-styled
.controls progress::-moz-progress-bar {
  background-color: #0095dd;
}

.controls progress::-webkit-progress-value {
  background-color: #0095dd;
}
```

Obwohl dieselben Eigenschaften denselben Wert erhalten, müssen diese Regeln getrennt definiert werden. Andernfalls könnte die gesamte Deklaration ungültig werden, wenn ein Selektor nicht erkannt wird.

### Vollbildmodus

Nun gestalten wir die Steuerelemente für den Vollbildmodus. Da das `<figure>`-Element im Vollbildmodus angezeigt wird, können wir es mit der Pseudoklasse {{cssxref(":fullscreen")}} ansprechen. Dabei nehmen wir mehrere Anpassungen vor:

- Das `figure`-Element füllt mit `height: 100%` den gesamten Bildschirm aus.
- Mit Flexbox bleibt die Steuerleiste am unteren Rand, während das Video zentriert ist.
- Der Container wird transparent, damit die native Hintergrundfarbe sichtbar ist.
- Das `figcaption`-Element wird ausgeblendet.
- Die Hintergrundfarbe der Steuerleiste wird wiederhergestellt, damit unsere schwarzen Schaltflächen auch vor einem schwarzen Hintergrund sichtbar bleiben.

```css live-sample___video-player-styled
figure:fullscreen {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  max-width: 100%;
  height: 100%;
  background-color: transparent;
}
figure:fullscreen video {
  margin-top: auto;
  margin-bottom: auto;
}
figure:fullscreen figcaption {
  display: none;
}
figure:fullscreen .controls {
  background-color: #666666;
}
```

### Responsives Design

Nachdem das grundlegende Erscheinungsbild des Players feststeht, sind weitere Anpassungen mit Media Queries nötig, um ihn responsiv zu machen.

Auf kleineren Bildschirmen (680px/42.5em) soll die Anordnung der Steuerelemente angepasst werden. Dafür wird hier ein Breakpoint definiert. Größe und Position der Schaltflächen und der Fortschrittsleiste werden so geändert, dass sie anders angeordnet sind:

```css live-sample___video-player-styled
@media screen and (width <= 42.5em) {
  .controls {
    height: auto;
  }

  .controls button {
    width: calc(100% / 6);
    margin-top: 2.5rem;
  }

  .controls .progress {
    position: absolute;
    top: 0;
    width: 100%;
    margin-top: 0;
    height: 2rem;
  }

  .controls .progress progress {
    width: 98%;
  }

  figcaption {
    text-align: center;
  }
}
```

Der `.progress`-Container wird durch `position:absolute` an den oberen Rand der Steuerelemente verschoben. Daher müssen sowohl er als auch alle Schaltflächen breiter sein. Außerdem müssen die Schaltflächen unter den Fortschrittscontainer verschoben werden, damit sie sichtbar bleiben.

## JavaScript

Damit ist die unmittelbare Gestaltung abgeschlossen. Als Nächstes sind einige Änderungen am JavaScript nötig, damit alles wie erwartet funktioniert. Dabei geht es vor allem um die Logik der Schaltflächen.

```js hidden live-sample___video-player-styled
const videoContainer = document.getElementById("videoContainer");
const video = document.getElementById("video");
const videoControls = document.getElementById("video-controls");
const playPause = document.getElementById("play-pause");
const stop = document.getElementById("stop");
const mute = document.getElementById("mute");
const volInc = document.getElementById("vol-inc");
const volDec = document.getElementById("vol-dec");
const progress = document.getElementById("progress");
const fullscreen = document.getElementById("fs");

// Hide the default controls
video.controls = false;
// Display the user defined video controls
videoControls.setAttribute("data-state", "visible");
```

### Wiedergabe/Pause und Stummschalten

Die Schaltflächen sehen nun wie Schaltflächen aus und zeigen mit Symbolen ihre Funktion an. Damit die Schaltflächen mit zwei Funktionen – etwa die Schaltfläche für Wiedergabe/Pause – den richtigen Zustand haben und das passende Bild anzeigen, sind weitere Änderungen nötig. Dazu wird eine neue Funktion namens `changeButtonState()` definiert. Sie nimmt eine Variable entgegen, die die Funktion der Schaltfläche angibt:

```js live-sample___video-player-styled
function changeButtonState(type) {
  if (type === "play-pause") {
    // Play/Pause button
    if (video.paused || video.ended) {
      playPause.setAttribute("data-state", "play");
    } else {
      playPause.setAttribute("data-state", "pause");
    }
  } else if (type === "mute") {
    // Mute button
    mute.setAttribute("data-state", video.muted ? "unmute" : "mute");
  }
}
```

Die entsprechenden Event-Handler rufen diese Funktion anschließend auf:

```js live-sample___video-player-styled
video.addEventListener("play", () => {
  changeButtonState("play-pause");
});

video.addEventListener("pause", () => {
  changeButtonState("play-pause");
});

stop.addEventListener("click", (e) => {
  video.pause();
  video.currentTime = 0;
  progress.value = 0;

  // Update the play/pause button's 'data-state' which allows the
  // correct button image to be set via CSS
  changeButtonState("play-pause");
});

mute.addEventListener("click", (e) => {
  video.muted = !video.muted;
  changeButtonState("mute");
});
```

Vielleicht ist Ihnen aufgefallen, dass es neue Handler für die Ereignisse `play` und `pause` des Videos gibt. Das hat einen Grund: Obwohl die standardmäßigen Videosteuerelemente des Browsers deaktiviert wurden, sind sie in vielen Browsern per Rechtsklick auf das HTML-Video erreichbar. Wenn Benutzer das Video über diese Steuerelemente abspielen oder pausieren, könnten die benutzerdefinierten Schaltflächen einen falschen Zustand anzeigen. Bei Verwendung der Standardsteuerelemente werden jedoch die entsprechenden Ereignisse der Media API ausgelöst, darunter `play` und `pause`. So können die benutzerdefinierten Schaltflächen synchron gehalten werden. Auch beim Aufruf der Methoden `play()` und `pause()` durch unsere Klick-Handler werden die Ereignisse `play` und `pause` ausgelöst. Hier muss sich also nichts ändern:

```js live-sample___video-player-styled
playPause.addEventListener("click", (e) => {
  if (video.paused || video.ended) {
    video.play();
  } else {
    video.pause();
  }
});
```

### Lautstärke

Auch die Funktion `alterVolume()`, die beim Klicken auf die Lautstärkeschaltflächen des Players aufgerufen wird, ändert sich: Sie ruft nun eine neue Funktion namens `checkVolume()` auf:

```js live-sample___video-player-styled
function checkVolume(dir) {
  if (dir) {
    const currentVolume = Math.floor(video.volume * 10) / 10;
    if (dir === "+" && currentVolume < 1) {
      video.volume += 0.1;
    } else if (dir === "-" && currentVolume > 0) {
      video.volume -= 0.1;
    }

    // If the volume has been turned off, also set it as muted
    // Note: can only do this with the custom control set as when the 'volumechange' event is raised,
    // there is no way to know if it was via a volume or a mute change
    video.muted = currentVolume <= 0;
  }
  changeButtonState("mute");
}

function alterVolume(dir) {
  checkVolume(dir);
}
volInc.addEventListener("click", (e) => {
  alterVolume("+");
});
volDec.addEventListener("click", (e) => {
  alterVolume("-");
});
```

Die neue Funktion `checkVolume()` übernimmt dieselbe Aufgabe wie `alterVolume()`, setzt aber zusätzlich den Zustand der Schaltfläche zum Stummschalten entsprechend der aktuellen Lautstärke des Videos. `checkVolume()` wird auch aufgerufen, wenn das Ereignis `volumechange` ausgelöst wird:

```js live-sample___video-player-styled
video.addEventListener("volumechange", () => {
  checkVolume();
});
```

### Fortschritt und Vollbildmodus

Die Implementierungen der [Fortschrittsleiste](/de/docs/Web/Media/Guides/Audio_and_video_delivery/cross_browser_video_player#progress) und des [Vollbildmodus](/de/docs/Web/Media/Guides/Audio_and_video_delivery/cross_browser_video_player#fullscreen) haben sich nicht geändert.

```js hidden live-sample___video-player-styled
progress.addEventListener("click", (e) => {
  if (!Number.isFinite(video.duration)) return;
  const rect = progress.getBoundingClientRect();
  const pos = (e.pageX - rect.left) / progress.offsetWidth;
  video.currentTime = pos * video.duration;
});

video.addEventListener("loadedmetadata", () => {
  progress.setAttribute("max", video.duration);
});

video.addEventListener("timeupdate", () => {
  if (!progress.getAttribute("max"))
    progress.setAttribute("max", video.duration);
  progress.value = video.currentTime;
});

if (!document?.fullscreenEnabled) {
  fullscreen.style.display = "none";
}
fullscreen.addEventListener("click", (e) => {
  if (document.fullscreenElement !== null) {
    // The document is in fullscreen mode
    document.exitFullscreen();
    // Set the fullscreen button's 'data-state' which allows the
    // correct button image to be set via CSS
    fullscreen.setAttribute("data-state", "go-fullscreen");
  } else {
    // The document is not in fullscreen mode
    videoContainer.requestFullscreen();
    fullscreen.setAttribute("data-state", "cancel-fullscreen");
  }
});
```

## Ergebnis

> [!WARNING]
> Das Beispielvideo könnte laut sein!

{{EmbedLiveSample("video-player-styled", "", 400, "", "", "", "fullscreen")}}
