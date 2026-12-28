---
title: Media Source API
slug: Web/API/Media_Source_Extensions_API
l10n:
  sourceCommit: b2fffe0449f6163d7fdb1d66e0169eab93b9c5f3
---

{{DefaultAPISidebar("Media Source Extensions")}}{{AvailableInWorkers("window_and_dedicated")}}

Die **Media Source API**, offiziell **Media Source Extensions** (**MSE**) genannt, ermöglicht das Streaming von Medien im Web ohne Plugins. Mit MSE können Medienstreams per JavaScript erstellt und über die Elemente {{htmlelement("audio")}} und {{htmlelement("video")}} wiedergegeben werden.

## Konzepte und Verwendung

Die Wiedergabe von Video und Audio ist in Webanwendungen schon seit einigen Jahren ohne Plugins möglich. Die grundlegenden Funktionen eignen sich jedoch hauptsächlich für die Wiedergabe einzelner, vollständiger Dateien. Beispielsweise können wir ArrayBuffer nicht zusammenfügen oder aufteilen. Bis vor Kurzem war das Medienstreaming eine Domäne von Flash: Technologien wie Flash Media Server stellten Videostreams über das RTMP-Protokoll bereit.

### Der MSE-Standard

Media Source Extensions (MSE) ändern das. Mit MSE können wir den üblichen einzelnen progressiven `src`-URI eines Medienelements durch einen Verweis auf ein `MediaSource`-Objekt ersetzen. Dieses enthält Informationen wie den Bereitschaftsstatus des Mediums für die Wiedergabe sowie Verweise auf mehrere `SourceBuffer`-Objekte, die die verschiedenen Medienabschnitte des gesamten Streams repräsentieren. MSE gibt uns eine genauere Kontrolle darüber, wie viele Inhalte in welchen Abständen abgerufen werden, und eine gewisse Kontrolle über die Speichernutzung, etwa darüber, wann Pufferinhalte entfernt werden. Die erweiterbare API bildet die Grundlage für Clients mit adaptiver Bitrate, beispielsweise auf Basis von DASH oder HLS.

Medieninhalte für MSE in modernen Browsern zu erstellen, ist aufwendig und erfordert viel Zeit, Rechenleistung und Energie. Externe Dienstprogramme sind nötig, um die Inhalte in ein geeignetes Format zu bringen. Die Browserunterstützung für die verschiedenen Mediencontainer in MSE ist uneinheitlich; eine häufig unterstützte Kombination sind jedoch der Videocodec H.264, der Audiocodec AAC und das Containerformat MP4. MSE bietet außerdem eine API, mit der sich die Unterstützung für Container und Codecs zur Laufzeit ermitteln lässt.

Wenn Sie weder die Videoqualität im Zeitverlauf noch die Abrufrate von Inhalten oder die Häufigkeit, mit der Inhalte aus dem Speicher entfernt werden, ausdrücklich steuern müssen, können die Tags {{htmlelement("video")}} und {{htmlelement("source")}} eine einfache und ausreichende Lösung sein.

### Byte-Stream-Formate

Mediendaten, die Sie an einen [`SourceBuffer`](/de/docs/Web/API/SourceBuffer) anhängen, müssen in einem vom Browser unterstützten Format vorliegen. Jedes Format legt fest, wie die Daten in Initialisierungssegmente, die Tracks und Codecs beschreiben, und Mediensegmente mit zeitlich zugeordneten Audio- oder Videodaten aufgeteilt werden.

Das [Verzeichnis der MSE-Byte-Stream-Formate](https://w3c.github.io/mse-byte-stream-format-registry/) führt die Formate auf, die MSE-Implementierungen unterstützen können, sowie die {{Glossary("MIME_type", "MIME-Typen")}}, mit denen sie ausgewählt werden:

- [WebM](https://w3c.github.io/mse-byte-stream-format-webm/): `audio/webm` und `video/webm`.
- [ISO BMFF](https://w3c.github.io/mse-byte-stream-format-isobmff/) (fragmentiertes MP4): `audio/mp4` und `video/mp4`.
- [MPEG-2-Transportstreams](https://w3c.github.io/mse-byte-stream-format-mp2t/): `audio/mp2t` und `video/mp2t`.
- [MPEG-Audio](https://w3c.github.io/mse-byte-stream-format-mpeg-audio/): `audio/mpeg` für MP3 und die anderen MPEG-1-, MPEG-2- und MPEG-2.5-Audio-Layer sowie `audio/aac` für AAC-Audio in ADTS-Frames.

Browser müssen kein bestimmtes Format und keinen bestimmten Codec unterstützen. MP4 mit H.264-Video und AAC-Audio wird weithin unterstützt, beispielsweise `video/mp4; codecs="avc1.42E01E, mp4a.40.2"`. Bevor Sie einen Typ an [`MediaSource.addSourceBuffer()`](/de/docs/Web/API/MediaSource/addSourceBuffer) übergeben, können Sie mit [`MediaSource.isTypeSupported()`](/de/docs/Web/API/MediaSource/isTypeSupported_static) prüfen, ob der aktuelle Browser den Typ und seine Codecs unterstützt.

Die MPEG-Audioformate unterscheiden sich in zwei Punkten von den anderen Formaten:

- Sie verwenden keinen [`codecs`-Parameter](/de/docs/Web/Media/Guides/Formats/codecs_parameter): Übergeben Sie nur `audio/mpeg` oder `audio/aac`.
- Ihre Daten enthalten keine Zeitstempel. Der Browser erzeugt diese anhand der Reihenfolge, in der die Daten angehängt werden. Der [`mode`](/de/docs/Web/API/SourceBuffer/mode) eines `SourceBuffer` für diese Typen ist `sequence` und kann nicht in `segments` geändert werden.

### DASH

Dynamic Adaptive Streaming over HTTP (DASH) ist ein Protokoll, das festlegt, wie adaptive Inhalte abgerufen werden sollen. Es bildet praktisch eine Schicht über MSE, mit der Clients für Streaming mit adaptiver Bitrate erstellt werden können. Obwohl es andere Protokolle gibt, etwa HTTP Live Streaming (HLS), wird DASH von den meisten Plattformen unterstützt.

DASH verlagert einen großen Teil der Logik aus dem Netzwerkprotokoll in die clientseitige Anwendung und verwendet zum Abrufen von Dateien das einfachere HTTP-Protokoll. Tatsächlich lässt sich DASH bereits mit einem einfachen statischen Dateiserver bereitstellen, was auch für CDNs vorteilhaft ist. Dies steht in direktem Gegensatz zu früheren Streaminglösungen, die teure Lizenzen für proprietäre, nicht standardisierte Client-Server-Protokollimplementierungen erforderten.

Die beiden häufigsten Anwendungsfälle für DASH sind die Wiedergabe von Inhalten „auf Abruf“ und „live“. Bei Inhalten auf Abruf haben Entwickler Zeit, die Dateien in mehrere Auflösungen mit unterschiedlicher Qualität zu transkodieren.

Bei Live-Inhalten können durch Transkodierung und Übertragung Verzögerungen entstehen. Daher eignet sich DASH anders als [WebRTC](/de/docs/Web/API/WebRTC_API) nicht für Echtzeitkommunikation. DASH kann allerdings deutlich mehr Clientverbindungen unterstützen als WebRTC.

Es gibt zahlreiche kostenlose Open-Source-Werkzeuge zum Transkodieren von Inhalten und zum Vorbereiten für DASH sowie DASH-Dateiserver und in JavaScript geschriebene DASH-Clientbibliotheken. Der Artikel [Adaptives DASH-Streaming für HTML-Video](/de/docs/Web/API/Media_Source_Extensions_API/DASH_Adaptive_Streaming) zeigt ein Beispiel für die Verwendung von DASH mit MSE.

### Verfügbarkeit in Workern

Seit Chrome 108 sind MSE-Funktionen in dedizierten [Web-Workern](/de/docs/Web/API/Web_Workers_API) verfügbar. Das kann die Leistung beim Umgang mit [`MediaSource`](/de/docs/Web/API/MediaSource)- und [`SourceBuffer`](/de/docs/Web/API/SourceBuffer)-Objekten verbessern. Zur Wiedergabe wird über die Eigenschaft [`MediaSource.handle`](/de/docs/Web/API/MediaSource/handle) ein Verweis auf ein [`MediaSourceHandle`](/de/docs/Web/API/MediaSourceHandle)-Objekt abgerufen. Dieses fungiert als Proxy für die `MediaSource`, kann an den Hauptthread übertragen und dort über die Eigenschaft [`HTMLMediaElement.srcObject`](/de/docs/Web/API/HTMLMediaElement/srcObject) mit einem Medienelement verknüpft werden.

Ein interaktives Beispiel finden Sie in der [MSE-in-Workers-Demo von Matt Wolenetz](https://wolenetz.github.io/mse-in-workers-demo/mse-in-workers-demo.html).

## Schnittstellen

- [`MediaSource`](/de/docs/Web/API/MediaSource)
  - : Repräsentiert eine Medienquelle, die über ein [`HTMLMediaElement`](/de/docs/Web/API/HTMLMediaElement)-Objekt wiedergegeben werden soll.
- [`MediaSourceHandle`](/de/docs/Web/API/MediaSourceHandle)
  - : Ein Proxy für eine [`MediaSource`](/de/docs/Web/API/MediaSource), der von einem dedizierten Worker an den Hauptthread übertragen und dort über die Eigenschaft [`HTMLMediaElement.srcObject`](/de/docs/Web/API/HTMLMediaElement/srcObject) mit einem Medienelement verknüpft werden kann.
- [`SourceBuffer`](/de/docs/Web/API/SourceBuffer)
  - : Repräsentiert einen Medienabschnitt, der über ein `MediaSource`-Objekt an ein [`HTMLMediaElement`](/de/docs/Web/API/HTMLMediaElement) übergeben wird.
- [`SourceBufferList`](/de/docs/Web/API/SourceBufferList)
  - : Ein einfacher Listencontainer für mehrere `SourceBuffer`-Objekte.
- [`ManagedMediaSource`](/de/docs/Web/API/ManagedMediaSource)
  - : Eine [`MediaSource`](/de/docs/Web/API/MediaSource), die ihre Speicherinhalte aktiv verwaltet. Anders als eine gewöhnliche `MediaSource` kann eine `ManagedMediaSource` jederzeit Inhalte aus ihren Source Buffers entfernen, beispielsweise aufgrund von Speicher- oder Hardwarebeschränkungen.
- [`ManagedSourceBuffer`](/de/docs/Web/API/ManagedSourceBuffer)
  - : Ein von einer `ManagedMediaSource` erstellter [`SourceBuffer`](/de/docs/Web/API/SourceBuffer). Löst [`bufferedchange`](/de/docs/Web/API/ManagedSourceBuffer/bufferedchange_event)-Ereignisse aus, um die Anwendung über Änderungen an gepufferten Zeitbereichen zu informieren, auch wenn der User Agent Inhalte entfernt.
- [`BufferedChangeEvent`](/de/docs/Web/API/BufferedChangeEvent)
  - : Das Ereignisobjekt für das [`bufferedchange`](/de/docs/Web/API/ManagedSourceBuffer/bufferedchange_event)-Ereignis. Es enthält [`TimeRanges`](/de/docs/Web/API/TimeRanges), die die hinzugefügten und entfernten gepufferten Zeitbereiche repräsentieren.
- [`VideoPlaybackQuality`](/de/docs/Web/API/VideoPlaybackQuality)
  - : Enthält Informationen über die Qualität eines Videos, das von einem {{htmlelement("video")}}-Element wiedergegeben wird, beispielsweise die Anzahl ausgelassener oder beschädigter Frames. Wird von der Methode [`HTMLVideoElement.getVideoPlaybackQuality()`](/de/docs/Web/API/HTMLVideoElement/getVideoPlaybackQuality) zurückgegeben.

### Erweiterungen anderer Schnittstellen

- [`HTMLMediaElement.buffered`](/de/docs/Web/API/HTMLMediaElement/buffered)
  - : Gibt ein [`TimeRanges`](/de/docs/Web/API/TimeRanges)-Objekt zurück, das angibt, welche Bereiche der Medienquelle der Browser zum Zeitpunkt des Zugriffs auf die Eigenschaft `buffered` gepuffert hat, sofern solche Bereiche vorhanden sind.
- [`HTMLMediaElement.seekable`](/de/docs/Web/API/HTMLMediaElement/seekable)
  - : Gibt ein [`TimeRanges`](/de/docs/Web/API/TimeRanges)-Objekt mit den Zeitbereichen zurück, zu denen Benutzer springen können, sofern solche Bereiche vorhanden sind.
- [`HTMLMediaElement.srcObject`](/de/docs/Web/API/HTMLMediaElement/srcObject)
  - : Ein Medienanbieterobjekt, das die Medienressource repräsentiert, die im aktuellen `HTMLMediaElement` wiedergegeben werden soll oder wurde; andernfalls `null`, wenn kein Objekt zugewiesen wurde.
- [`HTMLVideoElement.getVideoPlaybackQuality()`](/de/docs/Web/API/HTMLVideoElement/getVideoPlaybackQuality)
  - : Gibt ein [`VideoPlaybackQuality`](/de/docs/Web/API/VideoPlaybackQuality)-Objekt für das aktuell wiedergegebene Video zurück.
- [`AudioTrack.sourceBuffer`](/de/docs/Web/API/AudioTrack/sourceBuffer), [`VideoTrack.sourceBuffer`](/de/docs/Web/API/VideoTrack/sourceBuffer), [`TextTrack.sourceBuffer`](/de/docs/Web/API/TextTrack/sourceBuffer)
  - : Gibt den [`SourceBuffer`](/de/docs/Web/API/SourceBuffer) zurück, der den betreffenden Track erstellt hat.

## Spezifikationen

{{Specifications}}

## Siehe auch

- [Medieninhalte für Media Source Extensions transkodieren](/de/docs/Web/API/Media_Source_Extensions_API/Transcoding_assets_for_MSE)
- Mit MSE einen einfachen Streamingdienst erstellen (noch zu erstellen)
- Mit MPEG DASH eine Streaminganwendung erstellen (noch zu erstellen)
- Die Elemente {{htmlelement("audio")}} und {{htmlelement("video")}}.
- [`HTMLMediaElement`](/de/docs/Web/API/HTMLMediaElement), [`HTMLVideoElement`](/de/docs/Web/API/HTMLVideoElement), [`HTMLAudioElement`](/de/docs/Web/API/HTMLAudioElement).
