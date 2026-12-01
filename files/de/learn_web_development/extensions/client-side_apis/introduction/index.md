---
title: Einführung in Web-APIs
short-title: Introduction
slug: Learn_web_development/Extensions/Client-side_APIs/Introduction
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

{{NextMenu("Learn_web_development/Extensions/Client-side_APIs/Video_and_audio_APIs", "Learn_web_development/Extensions/Client-side_APIs")}}

Zunächst betrachten wir APIs aus einer übergeordneten Perspektive: Was sind sie, wie funktionieren sie, wie verwenden Sie sie in Ihrem Code und wie sind sie aufgebaut? Außerdem sehen wir uns die wichtigsten Kategorien von APIs und ihre Einsatzmöglichkeiten an.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        Vertrautheit mit <a href="/de/docs/Learn_web_development/Core/Structuring_content">HTML</a>, <a href="/de/docs/Learn_web_development/Core/Styling_basics">CSS</a> und <a href="/de/docs/Learn_web_development/Core/Scripting">JavaScript</a>, insbesondere mit den <a href="/de/docs/Learn_web_development/Core/Scripting/Object_basics">Grundlagen von JavaScript-Objekten</a> und grundlegenden APIs wie <a href="/de/docs/Learn_web_development/Core/Scripting/DOM_scripting">DOM-Scripting</a> und <a href="/de/docs/Learn_web_development/Core/Scripting/Network_requests">Netzwerkanfragen</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Was Web-APIs sind und was Sie damit tun können.</li>
          <li>Wie APIs verwendet werden.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Was sind APIs?

Application Programming Interfaces (APIs) sind Schnittstellen, die in Programmiersprachen bereitgestellt werden, damit Entwickler komplexe Funktionen einfacher umsetzen können. Sie verbergen komplexeren Code und stellen stattdessen eine einfacher zu verwendende Syntax bereit.

Ein Beispiel aus dem Alltag ist die Stromversorgung in Ihrem Haus oder Ihrer Wohnung. Wenn Sie ein Gerät verwenden möchten, stecken Sie es in eine Steckdose, und es funktioniert. Sie versuchen nicht, es direkt an die Stromversorgung anzuschließen – das wäre ineffizient und ohne elektrotechnische Fachkenntnisse schwierig und gefährlich.

![Zwei Mehrfachsteckdosen sind an zwei verschiedene Wandsteckdosen angeschlossen. Jede Mehrfachsteckdose hat oben und vorne eine Buchse. In jede Mehrfachsteckdose sind zwei Stecker eingesteckt.](plug-socket.png)

_Bildquelle: [Überlastete Steckdose](https://www.flickr.com/photos/easy-pics/9518184890/in/photostream/lightbox/) von [The Clear Communication People](https://www.flickr.com/photos/easy-pics/) auf Flickr._

Wenn Sie beispielsweise 3D-Grafiken programmieren möchten, ist es ebenso viel einfacher, eine API in einer höheren Programmiersprache wie JavaScript oder Python zu verwenden, als hardwarenahen Code (etwa in C oder C++) zu schreiben, der die GPU oder andere Grafikfunktionen des Computers direkt steuert.

> [!NOTE]
> Weitere Informationen finden Sie auch im {{Glossary("API", "Glossareintrag zu API")}}.

### APIs in clientseitigem JavaScript

Für clientseitiges JavaScript stehen besonders viele APIs zur Verfügung. Sie sind nicht Teil der JavaScript-Sprache selbst, sondern bauen auf ihr auf und bieten zusätzliche Möglichkeiten für Ihren JavaScript-Code. Im Allgemeinen lassen sie sich in zwei Kategorien einteilen:

- **Browser-APIs** sind in Ihren Webbrowser integriert. Sie können Daten aus dem Browser und der Umgebung des Computers bereitstellen und damit nützliche, komplexe Aufgaben erledigen. Beispielsweise stellt die [Web Audio API](/de/docs/Web/API/Web_Audio_API) JavaScript-Schnittstellen bereit, mit denen sich Audio im Browser bearbeiten lässt – etwa indem Sie eine Audiospur laden, ihre Lautstärke ändern oder Effekte anwenden. Im Hintergrund verwendet der Browser für die eigentliche Audioverarbeitung komplexen, hardwarenahen Code (z. B. in C++ oder Rust). Die API verbirgt diese Komplexität.
- **APIs von Drittanbietern** sind standardmäßig nicht in den Browser integriert. In der Regel müssen Sie ihren Code und ihre Informationen aus dem Web abrufen. Mit der [Google Maps API](https://developers.google.com/maps/documentation/javascript) können Sie beispielsweise eine interaktive Karte mit dem Standort Ihres Büros auf Ihrer Website anzeigen. Die API stellt spezielle Schnittstellen bereit, mit denen Sie den Google-Maps-Dienst abfragen und bestimmte Informationen erhalten können.

![Screenshot eines Browsers mit der geöffneten Firefox-Startseite. Browser-APIs sind standardmäßig im Browser integriert. APIs von Drittanbietern sind es nicht; ihr Code und ihre Informationen müssen aus dem Web abgerufen werden.](browser.png)

### Verhältnis zwischen JavaScript, APIs und anderen JavaScript-Werkzeugen

Wir haben besprochen, was clientseitige JavaScript-APIs sind und wie sie mit der JavaScript-Sprache zusammenhängen. Fassen wir das noch einmal zusammen und ordnen wir weitere JavaScript-Werkzeuge ein:

- JavaScript – Eine in Browser integrierte höhere Skriptsprache, mit der Sie Funktionen für Webseiten und Webanwendungen implementieren können. JavaScript steht auch in anderen Programmierumgebungen zur Verfügung, beispielsweise in [Node](/de/docs/Learn_web_development/Extensions/Server-side/Express_Nodejs/Introduction).
- Browser-APIs – Im Browser integrierte Schnittstellen, die auf JavaScript aufbauen und die Implementierung von Funktionen erleichtern.
- APIs von Drittanbietern – Schnittstellen von Drittanbieterplattformen (z. B. Disqus oder Facebook), mit denen Sie Funktionen dieser Plattformen auf Ihren eigenen Webseiten nutzen können, etwa um Disqus-Kommentare anzuzeigen.
- JavaScript-Bibliotheken – In der Regel eine oder mehrere JavaScript-Dateien mit [benutzerdefinierten Funktionen](/de/docs/Learn_web_development/Core/Scripting/Functions), die Sie in Ihre Webseite einbinden können, um häufig benötigte Funktionen schneller zu implementieren oder überhaupt erst zu ermöglichen. Beispiele sind jQuery, Mootools und React.
- JavaScript-Frameworks – Frameworks gehen einen Schritt über Bibliotheken hinaus. JavaScript-Frameworks wie Angular und Ember sind meist Pakete aus HTML, CSS, JavaScript und weiteren Technologien, die Sie installieren und verwenden, um eine vollständige Webanwendung von Grund auf zu entwickeln. Der entscheidende Unterschied zwischen einer Bibliothek und einem Framework ist die „Inversion of Control“ (Umkehr der Steuerung): Wenn Entwickler eine Methode aus einer Bibliothek aufrufen, behalten sie die Kontrolle. Bei einem Framework ist es umgekehrt: Das Framework ruft den Code der Entwickler auf.

## Was können APIs leisten?

In modernen Browsern stehen sehr viele APIs zur Verfügung, mit denen Sie unterschiedlichste Aufgaben in Ihrem Code erledigen können. Einen Überblick bietet der [MDN-Index der APIs](/de/docs/Web/API).

### Gängige Browser-APIs

Die gängigsten Kategorien von Browser-APIs, die Sie verwenden werden und die wir in diesem Modul genauer behandeln, sind:

- **APIs zum Bearbeiten von Dokumenten**, die im Browser geladen sind. Das bekannteste Beispiel ist die [DOM-API (Document Object Model)](/de/docs/Web/API/Document_Object_Model). Mit ihr können Sie HTML und CSS bearbeiten: HTML-Elemente erstellen, entfernen oder ändern, einer Seite dynamisch neue Styles zuweisen und vieles mehr. Wenn auf einer Seite beispielsweise ein Pop-up-Fenster erscheint oder neue Inhalte angezeigt werden, ist das DOM im Einsatz. Mehr über diese Art von API erfahren Sie in der [Einführung in DOM-Scripting](/de/docs/Learn_web_development/Core/Scripting/DOM_scripting).
- **APIs, die Daten vom Server abrufen**, um einzelne Bereiche einer Webseite zu aktualisieren, werden sehr häufig verwendet. Dieses scheinbar kleine Detail hat große Auswirkungen auf die Leistung und das Verhalten von Websites: Wenn Sie nur einen Börsenkurs oder eine Liste neuer Nachrichten aktualisieren müssen, wirkt eine Website oder App deutlich reaktionsschneller, wenn dies sofort geschieht, ohne die gesamte Seite vom Server neu zu laden. Die wichtigste API hierfür ist die [Fetch API](/de/docs/Web/API/Fetch_API), auch wenn älterer Code möglicherweise noch die [`XMLHttpRequest`](/de/docs/Web/API/XMLHttpRequest)-API verwendet. Eventuell begegnet Ihnen auch der Begriff **AJAX**, der diese Technik bezeichnet. Mehr darüber erfahren Sie unter [Netzwerkanfragen mit JavaScript stellen](/de/docs/Learn_web_development/Core/Scripting/Network_requests).
- **APIs zum Zeichnen und Bearbeiten von Grafiken** werden von Browsern weitgehend unterstützt. Die bekanntesten sind [Canvas](/de/docs/Web/API/Canvas_API) und [WebGL](/de/docs/Web/API/WebGL_API). Mit ihnen können Sie die Pixeldaten in einem HTML-Element {{htmlelement("canvas")}} programmatisch aktualisieren und so 2D- und 3D-Szenen erstellen. Mit der Canvas API können Sie beispielsweise Rechtecke oder Kreise zeichnen, ein Bild auf den Canvas laden und darauf einen Sepia- oder Graustufenfilter anwenden. Mit WebGL können Sie komplexe 3D-Szenen mit Beleuchtung und Texturen erstellen. Solche APIs werden häufig mit APIs für Animationsschleifen (etwa [`window.requestAnimationFrame()`](/de/docs/Web/API/Window/requestAnimationFrame)) und weiteren APIs kombiniert, um sich fortlaufend verändernde Szenen wie Animationen und Spiele zu erstellen.
- **[Audio- und Video-APIs](/de/docs/Web/Media/Guides/Audio_and_video_delivery)** wie [`HTMLMediaElement`](/de/docs/Web/API/HTMLMediaElement), die [Web Audio API](/de/docs/Web/API/Web_Audio_API) und [WebRTC](/de/docs/Web/API/WebRTC_API) ermöglichen vielfältige Multimediafunktionen. Sie können beispielsweise eigene Bedienelemente für die Audio- und Videowiedergabe erstellen, Textspuren wie Bildunterschriften und Untertitel zusammen mit Videos anzeigen, Videos von Ihrer Webcam aufnehmen und über einen Canvas bearbeiten oder bei einer Webkonferenz auf dem Computer einer anderen Person anzeigen. Außerdem können Sie Audiospuren Effekte wie Verstärkung, Verzerrung oder Panning hinzufügen.
- **Geräte-APIs** ermöglichen die Interaktion mit der Hardware eines Geräts. Beispielsweise können Sie über die [Geolocation API](/de/docs/Web/API/Geolocation_API) auf Standortinformationen zugreifen, um die Position eines Benutzers zu ermitteln.
- **APIs für clientseitige Speicherung** ermöglichen es Ihnen, Daten auf dem Client zu speichern. So können Sie eine App erstellen, die ihren Zustand zwischen dem Laden von Seiten beibehält und möglicherweise sogar offline funktioniert. Dafür gibt es mehrere Möglichkeiten, etwa die einfache Speicherung von Schlüssel-Wert-Paaren mit der [Web Storage API](/de/docs/Web/API/Web_Storage_API) oder die komplexere Datenbankspeicherung mit der [IndexedDB API](/de/docs/Web/API/IndexedDB_API).

### Gängige APIs von Drittanbietern

Es gibt viele verschiedene APIs von Drittanbietern. Zu den bekannteren, die Sie früher oder später möglicherweise verwenden werden, gehören:

- Karten-APIs wie [Mapquest](https://developer.mapquest.com/) und die [Google Maps API](https://developers.google.com/maps/), mit denen Sie Karten auf Ihren Webseiten auf vielfältige Weise nutzen können.
- Die [Facebook-APIs](https://developers.facebook.com/docs/), mit denen Sie Teile des Facebook-Ökosystems für Ihre App nutzen können, etwa für die Anmeldung über Facebook, In-App-Zahlungen oder gezielte Werbekampagnen.
- Die [Telegram-APIs](https://core.telegram.org/api), mit denen Sie Inhalte aus Telegram-Kanälen in Ihre Website einbetten und Bots unterstützen können.
- Die [YouTube API](https://developers.google.com/youtube/), mit der Sie YouTube-Videos auf Ihrer Website einbetten, YouTube durchsuchen, Playlists erstellen und vieles mehr können.
- Die [Pinterest API](https://developers.pinterest.com/), die Werkzeuge zur Verwaltung von Pinterest-Pinnwänden und Pins bereitstellt, damit Sie diese in Ihre Website einbinden können.
- Die [Twilio API](https://www.twilio.com/docs), die ein Framework bereitstellt, mit dem Sie Sprach- und Videoanrufe in Ihre App integrieren, SMS und MMS aus Ihren Apps versenden und vieles mehr tun können.
- Die [Disqus API](https://disqus.com/api/docs/), die eine Kommentarplattform bereitstellt, die sich in Ihre Website integrieren lässt.
- Die [Mastodon API](https://docs.joinmastodon.org/api/), mit der Sie Funktionen des sozialen Netzwerks Mastodon programmatisch nutzen können.
- Die [IFTTT API](https://ifttt.ai/developers), mit der Sie mehrere APIs über eine Plattform integrieren können.

## Wie funktionieren APIs?

Verschiedene JavaScript-APIs funktionieren auf leicht unterschiedliche Weise. Im Allgemeinen haben sie jedoch gemeinsame Merkmale und folgen ähnlichen Prinzipien.

### Sie basieren auf Objekten

Ihr Code interagiert mit APIs über ein oder mehrere [JavaScript-Objekte](/de/docs/Learn_web_development/Extensions/Advanced_JavaScript_objects). Diese enthalten die von der API verwendeten Daten in Objekteigenschaften und die von ihr bereitgestellten Funktionen in Objektmethoden.

> [!NOTE]
> Wenn Sie noch nicht mit Objekten vertraut sind, sollten Sie zunächst unser Modul zu [JavaScript-Objekten](/de/docs/Learn_web_development/Extensions/Advanced_JavaScript_objects) durcharbeiten.

Kehren wir zur Web Audio API zurück. Sie ist recht komplex und besteht aus mehreren Objekten. Die wichtigsten sind:

- [`AudioContext`](/de/docs/Web/API/AudioContext) repräsentiert einen [Audiographen](/de/docs/Web/API/Web_Audio_API/Basic_concepts_behind_Web_Audio_API#audio_graphs), mit dem sich im Browser abgespieltes Audio bearbeiten lässt. Das Objekt stellt dafür verschiedene Methoden und Eigenschaften bereit.
- [`MediaElementAudioSourceNode`](/de/docs/Web/API/MediaElementAudioSourceNode) repräsentiert ein {{htmlelement("audio")}}-Element mit Ton, den Sie innerhalb des Audiokontexts abspielen und bearbeiten möchten.
- [`AudioDestinationNode`](/de/docs/Web/API/AudioDestinationNode) repräsentiert das Ausgabeziel des Audios, also das Gerät an Ihrem Computer, das den Ton tatsächlich ausgibt – in der Regel Ihre Lautsprecher oder Kopfhörer.

Wie interagieren diese Objekte miteinander? Wenn Sie sich unser [einfaches Web-Audio-Beispiel](https://github.com/mdn/learning-area/blob/main/javascript/apis/introduction/web-audio/index.html) ansehen ([auch als Live-Demo verfügbar](https://mdn.github.io/learning-area/javascript/apis/introduction/web-audio/)), sehen Sie zunächst folgendes HTML:

```html
<audio src="outfoxing.mp3"></audio>

<button class="paused">Play</button>
<br />
<input type="range" min="0" max="1" step="0.01" value="1" class="volume" />
```

Zuerst fügen wir ein `<audio>`-Element ein, mit dem wir eine MP3-Datei in die Seite einbetten. Wir verwenden keine standardmäßigen Browser-Bedienelemente. Anschließend fügen wir ein {{htmlelement("button")}}-Element zum Starten und Stoppen der Musik sowie ein {{htmlelement("input")}}-Element vom Typ `range` hinzu, mit dem wir die Lautstärke während der Wiedergabe einstellen.

Sehen wir uns als Nächstes das JavaScript für dieses Beispiel an.

Wir erstellen zunächst eine `AudioContext`-Instanz, in der wir unsere Audiospur bearbeiten:

```js
const audioCtx = new AudioContext();
```

Anschließend erstellen wir Konstanten, die Referenzen auf unsere `<audio>`-, `<button>`- und `<input>`-Elemente speichern. Mit der Methode [`AudioContext.createMediaElementSource()`](/de/docs/Web/API/AudioContext/createMediaElementSource) erstellen wir außerdem einen `MediaElementAudioSourceNode`, der die Quelle unseres Audios repräsentiert – das `<audio>`-Element, aus dem es abgespielt wird:

```js
const audioElement = document.querySelector("audio");
const playBtn = document.querySelector("button");
const volumeSlider = document.querySelector(".volume");

const audioSource = audioCtx.createMediaElementSource(audioElement);
```

Dann fügen wir einige Event-Handler hinzu. Sie schalten beim Drücken der Schaltfläche zwischen Wiedergabe und Pause um und setzen die Anzeige nach dem Ende des Titels wieder auf den Anfang zurück:

```js
// play/pause audio
playBtn.addEventListener("click", () => {
  // check if context is in suspended state (autoplay policy)
  if (audioCtx.state === "suspended") {
    audioCtx.resume();
  }

  // if track is stopped, play it
  if (playBtn.getAttribute("class") === "paused") {
    audioElement.play();
    playBtn.setAttribute("class", "playing");
    playBtn.textContent = "Pause";
    // if track is playing, stop it
  } else if (playBtn.getAttribute("class") === "playing") {
    audioElement.pause();
    playBtn.setAttribute("class", "paused");
    playBtn.textContent = "Play";
  }
});

// if track ends
audioElement.addEventListener("ended", () => {
  playBtn.setAttribute("class", "paused");
  playBtn.textContent = "Play";
});
```

> [!NOTE]
> Vielleicht ist Ihnen aufgefallen, dass die Methoden `play()` und `pause()` zum Abspielen und Pausieren der Audiospur nicht zur Web Audio API gehören. Sie sind Teil der anderen, aber eng verwandten [`HTMLMediaElement`](/de/docs/Web/API/HTMLMediaElement)-API.

Als Nächstes erstellen wir mit der Methode [`AudioContext.createGain()`](/de/docs/Web/API/BaseAudioContext/createGain) ein [`GainNode`](/de/docs/Web/API/GainNode)-Objekt, mit dem sich die Lautstärke des durchgeleiteten Audios einstellen lässt. Außerdem erstellen wir einen weiteren Event-Handler, der die Verstärkung (Lautstärke) des Audiographen ändert, wenn sich der Wert des Schiebereglers ändert:

```js
// volume
const gainNode = audioCtx.createGain();

volumeSlider.addEventListener("input", () => {
  gainNode.gain.value = volumeSlider.value;
});
```

Damit das Beispiel funktioniert, müssen wir zuletzt die verschiedenen Knoten des Audiographen verbinden. Dazu verwenden wir die Methode [`AudioNode.connect()`](/de/docs/Web/API/AudioNode/connect), die für jeden Knotentyp verfügbar ist:

```js
audioSource.connect(gainNode).connect(audioCtx.destination);
```

Das Audio beginnt an der Quelle, die mit dem Verstärkungsknoten verbunden ist, damit sich die Lautstärke einstellen lässt. Der Verstärkungsknoten ist wiederum mit dem Zielknoten verbunden, damit der Ton auf Ihrem Computer abgespielt werden kann. Die Eigenschaft [`AudioContext.destination`](/de/docs/Web/API/BaseAudioContext/destination) repräsentiert den standardmäßigen [`AudioDestinationNode`](/de/docs/Web/API/AudioDestinationNode) Ihrer Computerhardware, beispielsweise Ihre Lautsprecher.

### Sie haben erkennbare Einstiegspunkte

Wenn Sie eine API verwenden, sollten Sie wissen, wo sich ihr Einstiegspunkt befindet. Bei der Web Audio API ist das einfach: Jede Audiobearbeitung beginnt mit dem [`AudioContext`](/de/docs/Web/API/AudioContext)-Objekt.

Auch die Document Object Model (DOM) API hat einen einfachen Einstiegspunkt. Ihre Funktionen sind meist über das [`Document`](/de/docs/Web/API/Document)-Objekt oder über die Instanz eines HTML-Elements zugänglich, das Sie bearbeiten möchten. Zum Beispiel:

```js
const em = document.createElement("em"); // create a new em element
const para = document.querySelector("p"); // reference an existing p element
em.textContent = "Hello there!"; // give em some text content
para.appendChild(em); // embed em inside para
```

Auch die [Canvas API](/de/docs/Web/API/Canvas_API) benötigt ein Kontextobjekt, um Inhalte zu bearbeiten. In diesem Fall handelt es sich allerdings um einen Grafikkontext statt um einen Audiokontext. Sie erstellen das Kontextobjekt, indem Sie eine Referenz auf das {{htmlelement("canvas")}}-Element abrufen, auf dem Sie zeichnen möchten, und dann dessen Methode [`HTMLCanvasElement.getContext()`](/de/docs/Web/API/HTMLCanvasElement/getContext) aufrufen:

```js
const canvas = document.querySelector("canvas");
const ctx = canvas.getContext("2d");
```

Alles, was wir anschließend auf dem Canvas tun möchten, erreichen wir über Eigenschaften und Methoden des Kontextobjekts, einer Instanz von [`CanvasRenderingContext2D`](/de/docs/Web/API/CanvasRenderingContext2D). Zum Beispiel:

```js
Ball.prototype.draw = function () {
  ctx.beginPath();
  ctx.fillStyle = this.color;
  ctx.arc(this.x, this.y, this.size, 0, 2 * Math.PI);
  ctx.fill();
};
```

> [!NOTE]
> Sie können diesen Code in unserer [Demo mit springenden Bällen](https://github.com/mdn/learning-area/blob/main/javascript/apis/introduction/bouncing-balls.html) sehen ([auch als Live-Demo](https://mdn.github.io/learning-area/javascript/apis/introduction/bouncing-balls.html)).

### Sie verwenden häufig Ereignisse, um auf Zustandsänderungen zu reagieren

Ereignisse haben wir bereits im Artikel [Einführung in Ereignisse](/de/docs/Learn_web_development/Core/Scripting/Events) behandelt. Dort erfahren Sie ausführlich, was clientseitige Web-Ereignisse sind und wie Sie sie in Ihrem Code verwenden. Falls Sie noch nicht mit Ereignissen clientseitiger Web-APIs vertraut sind, sollten Sie diesen Artikel lesen, bevor Sie fortfahren.

Einige Web-APIs enthalten keine Ereignisse, die meisten jedoch zumindest einige. Eigenschaften für Event-Handler, über die wir beim Auftreten eines Ereignisses Funktionen ausführen können, werden in unserer Referenzdokumentation in der Regel in eigenen Abschnitten namens „Event handlers“ aufgeführt.

In unserem obigen Beispiel zur Web Audio API haben wir bereits mehrere Event-Handler verwendet:

```js
// play/pause audio
playBtn.addEventListener("click", () => {
  // check if context is in suspended state (autoplay policy)
  if (audioCtx.state === "suspended") {
    audioCtx.resume();
  }

  // if track is stopped, play it
  if (playBtn.getAttribute("class") === "paused") {
    audioElement.play();
    playBtn.setAttribute("class", "playing");
    playBtn.textContent = "Pause";
    // if track is playing, stop it
  } else if (playBtn.getAttribute("class") === "playing") {
    audioElement.pause();
    playBtn.setAttribute("class", "paused");
    playBtn.textContent = "Play";
  }
});

// if track ends
audioElement.addEventListener("ended", () => {
  playBtn.setAttribute("class", "paused");
  playBtn.textContent = "Play";
});
```

### Sie verfügen bei Bedarf über zusätzliche Sicherheitsmechanismen

Funktionen von Web-APIs unterliegen denselben Sicherheitsanforderungen wie JavaScript und andere Webtechnologien, beispielsweise der [Same-Origin-Policy](/de/docs/Web/Security/Defenses/Same-origin_policy). Manchmal gelten für sie aber zusätzliche Sicherheitsmechanismen. Einige neuere Web-APIs funktionieren beispielsweise nur auf Seiten, die über HTTPS bereitgestellt werden, weil sie potenziell sensible Daten übertragen. Dazu gehören [Service Workers](/de/docs/Web/API/Service_Worker_API) und [Push](/de/docs/Web/API/Push_API).

Manche Web-APIs benötigen außerdem eine Berechtigung der Benutzer, sobald sie im Code aufgerufen werden. Die [Notifications API](/de/docs/Web/API/Notifications_API) fragt die Berechtigung beispielsweise über ein Pop-up-Dialogfeld ab:

![Screenshot des Benachrichtigungsdialogs, den die Notifications API des Browsers anzeigt. Die Website „mdn.github.io“ bittet um die Berechtigung, dem User-Agent Benachrichtigungen zu senden. Der Dialog hat ein X zum Schließen und ein Auswahlmenü, in dem standardmäßig „Benachrichtigungen immer empfangen“ ausgewählt ist.](notification-permission.png)

Für die Web Audio API und die [`HTMLMediaElement`](/de/docs/Web/API/HTMLMediaElement)-API gilt ein Sicherheitsmechanismus namens [Autoplay-Richtlinie](/de/docs/Web/API/Web_Audio_API/Best_practices#autoplay_policy). Vereinfacht gesagt dürfen Sie Audio nicht automatisch beim Laden einer Seite abspielen. Stattdessen müssen Sie Benutzern ermöglichen, die Wiedergabe selbst über ein Bedienelement wie eine Schaltfläche zu starten. Automatisch abgespielter Ton ist meist störend, und wir sollten unsere Benutzer ihm nicht aussetzen.

> [!NOTE]
> Je nachdem, wie streng der Browser ist, können solche Sicherheitsmechanismen sogar verhindern, dass das Beispiel lokal funktioniert – also wenn Sie die Beispieldatei direkt in Ihrem Browser öffnen, statt sie über einen Webserver bereitzustellen. Zum Zeitpunkt der Erstellung dieses Artikels funktionierte unser Web-Audio-API-Beispiel in Google Chrome nicht lokal. Erst nachdem wir es auf GitHub hochgeladen hatten, funktionierte es.

## Zusammenfassung

Sie sollten nun eine gute Vorstellung davon haben, was APIs sind, wie sie funktionieren und was Sie damit in Ihrem JavaScript-Code tun können. Vielleicht möchten Sie jetzt konkrete APIs ausprobieren – legen wir also los! Als Nächstes beschäftigen wir uns mit Video- und Audio-APIs.

{{NextMenu("Learn_web_development/Extensions/Client-side_APIs/Video_and_audio_APIs", "Learn_web_development/Extensions/Client-side_APIs")}}
