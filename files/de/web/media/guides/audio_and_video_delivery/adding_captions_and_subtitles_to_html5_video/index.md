---
title: Untertitel und Captions zu HTML-Videos hinzufügen
slug: Web/Media/Guides/Audio_and_video_delivery/Adding_captions_and_subtitles_to_HTML5_video
l10n:
  sourceCommit: c44d376888d316adba45f7129f824ce25d39cbd9
---

In anderen Artikeln haben wir uns angesehen, wie Sie mit den APIs [`HTMLMediaElement`](/de/docs/Web/API/HTMLMediaElement) und [`Window.fullScreen`](/de/docs/Web/API/Window/fullScreen) einen [browserübergreifenden Videoplayer erstellen](/de/docs/Web/Media/Guides/Audio_and_video_delivery/cross_browser_video_player) und [den Player gestalten](/de/docs/Web/Media/Guides/Audio_and_video_delivery/Video_player_styling_basics) können. In diesem Artikel verwenden wir denselben Player und zeigen, wie Sie ihm mithilfe des [WebVTT-Formats](/de/docs/Web/API/WebVTT_API/Web_Video_Text_Tracks_Format) und des Elements {{ htmlelement("track") }} Captions und Untertitel hinzufügen.

Unser Beispiel verwendet einen Ausschnitt aus dem offenen Film [Sintel](https://durian.blender.org/), der von der [Blender Foundation](https://www.blender.org/about/foundation/) erstellt wurde.

## HTML und Videountertitel

Bevor wir uns damit befassen, wie Sie dem Videoplayer Untertitel hinzufügen, sollten Sie einige Dinge wissen.

### Captions und Untertitel

[Captions und Untertitel sind nicht dasselbe](https://screenfont.ca/learn/): Sie richten sich an deutlich unterschiedliche Zielgruppen und vermitteln unterschiedliche Informationen. Wenn Ihnen der Unterschied nicht klar ist, empfiehlt es sich, mehr darüber zu lesen. Technisch werden sie jedoch auf die gleiche Weise implementiert, sodass die Informationen in diesem Artikel für beide gelten.

In diesem Artikel bezeichnen wir die angezeigten Text-Tracks als Untertitel. Ihr Inhalt richtet sich an hörende Menschen, die Schwierigkeiten haben, die Sprache des Films zu verstehen, und nicht an gehörlose oder schwerhörige Menschen.

### Das Element `<track>`

Mit dem Element {{ htmlelement("track") }} können wir Untertitel für ein Video angeben. Über seine verschiedenen Attribute legen wir unter anderem fest, welche Art von Inhalt wir hinzufügen, in welcher Sprache er vorliegt und welche Textdatei die eigentlichen Untertitelinformationen enthält.

### WebVTT

Die Dateien mit den eigentlichen Untertiteldaten sind Textdateien in einem festgelegten Format, hier dem Format [Web Video Text Tracks](/de/docs/Web/API/WebVTT_API) (WebVTT).

Videoanbieter wie die [Blender Foundation](https://www.blender.org/about/foundation/) stellen Captions und Untertitel für ihre Videos als Textdateien bereit. Diese liegen allerdings meist im Format SubRip Text (SRT) vor. Mit einem Online-Konverter lassen sie sich leicht in WebVTT umwandeln.

## Änderungen an HTML und CSS

Dieser Abschnitt fasst die Änderungen am Code des vorherigen Artikels zusammen, die das Hinzufügen von Untertiteln zum Video ermöglichen. Wenn Sie sich dafür nicht interessieren und direkt zu JavaScript und dem relevanteren CSS übergehen möchten, springen Sie zum Abschnitt [Untertitel implementieren](#untertitel_implementieren).

In diesem Beispiel verwenden wir ein anderes Video, [Sintel](https://durian.blender.org/). Darin wird gesprochen, weshalb es sich besser eignet, um die Funktionsweise von Untertiteln zu veranschaulichen.

### HTML-Markup

Wie bereits erwähnt, benötigen wir das HTML-Element `<track>`, um unsere Untertiteldateien zum HTML-Video hinzuzufügen. Unsere Untertitel liegen in drei Sprachen vor – Englisch, Deutsch und Spanisch. Daher verweisen wir auf alle drei VTT-Dateien, indem wir innerhalb unseres HTML-Elements `<video>` entsprechende `<track>`-Elemente hinzufügen:

```html-nolint hidden live-sample___video-player-with-captions
<figure id="videoContainer">
```

```html live-sample___video-player-with-captions
<video id="video" controls preload="metadata">
  <source src="/shared-assets/videos/sintel-short.mp4" type="video/mp4" />
  <source src="/shared-assets/videos/sintel-short.webm" type="video/webm" />
  <track
    label="English"
    kind="subtitles"
    srclang="en"
    src="/shared-assets/misc/sintel-en.vtt"
    default />
  <track
    label="Deutsch"
    kind="subtitles"
    srclang="de"
    src="/shared-assets/misc/sintel-de.vtt" />
  <track
    label="Español"
    kind="subtitles"
    srclang="es"
    src="/shared-assets/misc/sintel-es.vtt" />
</video>
```

Wie Sie sehen, sind für jedes `<track>`-Element die folgenden Attribute festgelegt:

- `kind` hat den Wert `subtitles` und gibt damit die Art des Dateiinhalts an.
- `label` enthält eine Bezeichnung für die Sprache des jeweiligen Untertitelsatzes, beispielsweise `English` oder `Deutsch`. Diese Bezeichnungen erscheinen in der Benutzeroberfläche, damit Benutzer die gewünschte Untertitelsprache auswählen können.
- `src` enthält jeweils eine gültige URL zur entsprechenden WebVTT-Untertiteldatei.
- `srclang` gibt die Sprache an, in der die jeweilige Untertiteldatei verfasst ist.
- Das Attribut `default` ist für das englische `<track>`-Element gesetzt. Es signalisiert dem Browser, dass er diese Untertiteldatei standardmäßig verwenden soll, wenn Untertitel eingeschaltet sind und der Benutzer keine bestimmte Auswahl getroffen hat.

Zusätzlich zu den `<track>`-Elementen haben wir eine neue Schaltfläche hinzugefügt, über die sich das Untertitelmenü steuern lässt, das wir erstellen werden. Die Videosteuerelemente sehen nun wie folgt aus:

```html live-sample___video-player-with-captions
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
  <button id="subtitles" type="button" data-state="subtitles">
    <span>CC</span>
  </button>
</div>
```

```html hidden live-sample___video-player-with-captions
  <figcaption>
    &copy; Blender Foundation |
    <a href="http://mango.blender.org">mango.blender.org</a>
  </figcaption>
</figure>
```

### CSS-Änderungen

```css hidden live-sample___video-player-with-captions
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
  position: relative;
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
.controls {
  display: flex;
  align-items: center;
  overflow: hidden;
  width: 100%;
  height: 2rem;
  position: relative;
}
.controls[data-state="hidden"] {
  display: none;
}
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
.controls button:hover,
.controls button:focus {
  opacity: 0.5;
}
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
.controls .progress {
  flex-grow: 1;
  cursor: pointer;
  height: 80%;
}
.controls progress {
  display: block;
  width: 100%;
  height: 100%;
  border: none;
  color: #0095dd;
  border-radius: 2px;
  margin: 0 auto;
}
.controls progress::-moz-progress-bar {
  background-color: #0095dd;
}

.controls progress::-webkit-progress-value {
  background-color: #0095dd;
}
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
@media screen and (width <= 42.5em) {
  .controls {
    height: auto;
  }

  .controls button {
    width: calc(100% / 7);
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

Das CSS hat sich gegenüber der vorherigen Version kaum geändert. An einer Stelle ersetzen wir `width: calc(100% / 6)` durch `width: calc(100% / 7)`, um die neue Schaltfläche zu berücksichtigen. Außerdem setzen wir für die Figure `position: relative`, damit das Untertitelmenü relativ zu ihr positioniert werden kann.

Für die Captions-Schaltfläche wird kein Bild verwendet. Sie wird daher wie folgt gestaltet:

```css live-sample___video-player-with-captions
.controls button[data-state="subtitles"] {
  padding: 2px;
}
.controls button[data-state="subtitles"] span {
  max-width: 100%;
  width: 2rem;
  height: 100%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 0.8rem;
  font-weight: bold;
  color: #666666;
  background-color: black;
  border-radius: 4px;
}
```

Es gibt weitere CSS-Änderungen, die mit zusätzlichen JavaScript-Funktionen zusammenhängen. Auf diese gehen wir weiter unten an den entsprechenden Stellen ein.

## Untertitel implementieren

Für den Zugriff auf die Videountertitel verwenden wir hauptsächlich JavaScript. Wenn ein Browser Untertitel für HTML-Videos unterstützt, bietet er – ähnlich wie bei den Videosteuerelementen – normalerweise eine Schaltfläche dafür in seinen nativen Steuerelementen an. Da wir eigene Videosteuerelemente definiert haben, ist diese Schaltfläche jedoch ausgeblendet, und wir müssen eine eigene bereitstellen.

Browser unterscheiden sich hinsichtlich ihrer Unterstützung. Daher versuchen wir, wo möglich, eine einheitlichere Benutzeroberfläche bereitzustellen. Auf Fragen der Browser-Kompatibilität gehen wir später noch ein.

```js hidden live-sample___video-player-with-captions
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
playPause.addEventListener("click", (e) => {
  if (video.paused || video.ended) {
    video.play();
  } else {
    video.pause();
  }
});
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
video.addEventListener("volumechange", () => {
  checkVolume();
});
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

### Erste Einrichtung

Wie bei den anderen Schaltflächen speichern wir zunächst eine Referenz auf die Untertitel-Schaltfläche:

```js live-sample___video-player-with-captions
const subtitles = document.getElementById("subtitles");
```

Außerdem schalten wir anfangs alle Untertitel aus, falls der Browser standardmäßig welche aktiviert hat:

```js live-sample___video-player-with-captions
for (const track of video.textTracks) {
  track.mode = "hidden";
}
```

Die Eigenschaft `video.textTracks` enthält ein Array aller Text-Tracks, die dem Video zugeordnet sind. Wir durchlaufen sie und setzen ihren jeweiligen `mode` auf `hidden`.

Hinweis: Die [WebVTT API](/de/docs/Web/API/WebVTT_API) ermöglicht uns den Zugriff auf alle Text-Tracks, die mit dem Element `<track>` für ein HTML-Video definiert wurden.

### Ein Untertitelmenü erstellen

Über die zuvor hinzugefügte Schaltfläche `subtitles` möchten wir ein Menü anzeigen, in dem Benutzer die Sprache der Untertitel auswählen oder sie vollständig ausschalten können.

Die Schaltfläche ist bereits vorhanden. Bevor wir ihr eine Funktion geben, müssen wir jedoch das zugehörige Menü erstellen. Dieses Menü wird dynamisch aufgebaut, sodass sich Sprachen später durch Bearbeiten der `<track>`-Elemente im Markup des Videos hinzufügen oder entfernen lassen.

Dazu durchlaufen wir die `textTracks` des Videos, lesen ihre Eigenschaften aus und erstellen daraus das Menü:

```js live-sample___video-player-with-captions
const subtitleMenuButtons = [];
let subtitlesMenu;
if (video.textTracks) {
  const df = document.createDocumentFragment();
  subtitlesMenu = df.appendChild(document.createElement("ul"));
  subtitlesMenu.className = "subtitles-menu";
  subtitlesMenu.appendChild(createMenuItem("subtitles-off", "", "Off"));
  for (const track of video.textTracks) {
    subtitlesMenu.appendChild(
      createMenuItem(
        `subtitles-${track.language}`,
        track.language,
        track.label,
      ),
    );
  }
  videoContainer.appendChild(subtitlesMenu);
}
```

Dieser Code erstellt ein [`documentFragment`](/de/docs/Web/API/DocumentFragment), das eine ungeordnete Liste mit unserem Untertitelmenü aufnimmt. Zunächst wird eine Option zum Ausschalten aller Untertitel hinzugefügt. Anschließend werden für jeden Text-Track Schaltflächen erstellt, wobei jeweils die Sprache und die Bezeichnung ausgelesen werden.

Die Funktion `createMenuItem()` erstellt die einzelnen Listeneinträge und Schaltflächen. Sie ist wie folgt definiert:

```js live-sample___video-player-with-captions
function createMenuItem(id, lang, label) {
  const listItem = document.createElement("li");
  const button = listItem.appendChild(document.createElement("button"));
  button.setAttribute("id", id);
  button.className = "subtitles-button";
  if (lang.length > 0) button.setAttribute("lang", lang);
  button.value = label;
  button.setAttribute("data-state", "inactive");
  button.appendChild(document.createTextNode(label));
  button.addEventListener("click", (e) => {
    // Set all buttons to inactive
    subtitleMenuButtons.forEach((button) => {
      button.setAttribute("data-state", "inactive");
    });

    // Find the language to activate
    const lang = button.getAttribute("lang");
    for (const track of video.textTracks) {
      // For the 'subtitles-off' button, the first condition will never match so all will subtitles be turned off
      if (track.language === lang) {
        track.mode = "showing";
        button.setAttribute("data-state", "active");
      } else {
        track.mode = "hidden";
      }
    }
    subtitlesMenu.style.display = "none";
  });
  subtitleMenuButtons.push(button);
  return listItem;
}
```

Diese Funktion erstellt die benötigten Elemente {{ htmlelement("li") }} und {{ htmlelement("button") }} und gibt sie zurück, damit sie der Liste im Untertitelmenü hinzugefügt werden können. Außerdem richtet sie die erforderlichen Event-Listener für die Schaltfläche ein, um den jeweiligen Untertitelsatz ein- oder auszuschalten. Dazu setzt sie das Attribut `mode` des gewünschten Untertitelsatzes auf `showing` und das der anderen auf `hidden`.

Sobald das Menü erstellt ist, wird es am Ende von `videoContainer` in das DOM eingefügt.

Das Menü ist anfangs standardmäßig ausgeblendet. Deshalb fügen wir unserer Untertitel-Schaltfläche einen Event-Listener hinzu, mit dem es ein- und ausgeblendet werden kann:

```js live-sample___video-player-with-captions
subtitles.addEventListener("click", (e) => {
  if (subtitlesMenu) {
    subtitlesMenu.style.display =
      subtitlesMenu.style.display === "block" ? "none" : "block";
  }
});
```

### CSS für das Untertitelmenü

Für das neu erstellte Untertitelmenü haben wir außerdem eine einfache Gestaltung hinzugefügt:

```css live-sample___video-player-with-captions
.subtitles-menu {
  display: none;
  position: absolute;
  bottom: 3rem;
  right: 0;
  background: #666666;
  list-style-type: none;
  margin: 0;
  width: 100px;
  padding: 10px;
}

.subtitles-menu li {
  padding: 0;
  text-align: center;
}

.subtitles-menu li button {
  border: none;
  background: black;
  color: white;
  cursor: pointer;
  width: 90%;
  padding: 2px 5px;
  border-radius: 2px;
}
```

## Angezeigte Untertitel gestalten

Eine weniger bekannte und nicht überall unterstützte Funktion von WebVTT ist die Möglichkeit, einzelne Untertiteleinblendungen – sogenannte Text-Cues – [mit CSS zu gestalten](/de/docs/Web/API/WebVTT_API#styling_webvtt_in_html_or_a_stylesheet).

Das Pseudoelement `::cue` ermöglicht es, einzelne Cues eines Text-Tracks für die Gestaltung anzusprechen, da es auf jeden definierten Cue zutrifft. Nur wenige CSS-Eigenschaften lassen sich auf einen Text-Cue anwenden:

- {{ cssxref("color") }}
- {{ cssxref("opacity") }}
- {{ cssxref("visibility") }}
- {{ cssxref("text-decoration") }}
- {{ cssxref("text-shadow") }}
- {{ cssxref("background") }}-Kurzschreibeigenschaften
- {{ cssxref("outline") }}-Kurzschreibeigenschaften
- {{ cssxref("font") }}-Kurzschreibeigenschaften, einschließlich {{ cssxref("line-height") }}
- {{ cssxref("white-space") }}

Um beispielsweise die Textfarbe der Cues eines Text-Tracks zu ändern, können Sie Folgendes schreiben:

```css live-sample___video-player-with-captions
::cue {
  color: #cccccc;
}
```

Wenn die WebVTT-Datei [Voice-Spans](/de/docs/Web/API/WebVTT_API/Web_Video_Text_Tracks_Format#voice_tag_vv) verwendet, mit denen sich Cues einer bestimmten „Stimme“ zuordnen lassen:

```plain
0
00:00:00.000 --> 00:00:12.000
<v Test>[Test]</v>
```

Dann können Sie diese bestimmte „Stimme“ wie folgt gestalten:

```css live-sample___video-player-with-captions
::cue(v[voice="Test"]) {
  color: white;
  background: #0095dd;
}
```

## Ergebnis

{{EmbedLiveSample("video-player-with-captions", "", 400, "", "", "", "fullscreen")}}
