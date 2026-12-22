---
title: "SpeechRecognition: Statische Methode install()"
short-title: install()
slug: Web/API/SpeechRecognition/install_static
l10n:
  sourceCommit: bf3ae29c839071db41d54ba917e01b5571a809fc
---

{{APIRef("Web Speech API")}}

Die statische Methode **`install()`** der Schnittstelle [`SpeechRecognition`](/de/docs/Web/API/SpeechRecognition) installiert die Sprachpakete, die für die [Spracherkennung auf dem Gerät](/de/docs/Web/API/Web_Speech_API/Using_the_Web_Speech_API#on-device_speech_recognition) in den angegebenen Sprachen und auf dem angegebenen Qualitätsniveau benötigt werden.
Ein Sprachpaket enthält die Daten, die ein Browser benötigt, um Sprache in einer bestimmten Sprache zu erkennen.
Nach der Installation kann die Erkennung in dieser Sprache auf dem Gerät der Benutzerin oder des Benutzers ausgeführt werden, sodass Audiodaten nicht an einen entfernten Dienst gesendet werden müssen.

Um zu prüfen, ob die Sprachpakete bereits installiert sind, verwenden Sie die Methode [`SpeechRecognition.available()`](/de/docs/Web/API/SpeechRecognition/available_static) mit `processLocally` auf `true`.

Der Zugriff auf die Methode `install()` wird durch die {{httpheader("Permissions-Policy/on-device-speech-recognition", "on-device-speech-recognition")}}-Direktive von {{httpheader("Permissions-Policy")}} gesteuert.
Wenn eine Richtlinie den Zugriff blockiert, wird das von `install()` zurückgegebene Promise mit einer [`DOMException`](/de/docs/Web/API/DOMException) vom Typ `NotAllowedError` abgelehnt.

## Syntax

```js-nolint
install(options)
```

### Parameter

- `options`
  - : Ein Objekt mit Optionen für die Installation. Mögliche Eigenschaften sind:
    - `langs`
      - : Ein Array aus einer oder mehreren Zeichenfolgen mit {{Glossary("BCP_47_language_tag", "BCP-47-Sprach-Tags")}}. Jede Zeichenfolge steht für eine Sprache, deren Sprachpaket Sie installieren möchten.
    - `quality` {{optional_inline}}
      - : Ein Aufzählungswert, der den ungefähren Anwendungsfall Ihrer Spracherkennungs-App angibt.
        `install()` installiert Sprachpakete, die mindestens dieses Qualitätsniveau unterstützen.
        Mögliche Werte sind:
        - `command`
          - : Stufe 1: Kurze, isolierte Äußerungen mit begrenztem Wortschatz und einer einzelnen sprechenden Person. Zu den Anwendungsfällen gehören Sprachbefehle für Apps. Dies ist der Standardwert.
        - `dictation`
          - : Stufe 2: Kontinuierliche Sprache bei mäßigen Hintergrundgeräuschen und mit einer primär sprechenden Person. Zu den Anwendungsfällen gehört das Diktieren längerer Texteingaben wie SMS-Nachrichten, E-Mail-Texten oder Zeichenfolgen für eine Übersetzung.
        - `conversation`
          - : Stufe 3: Kontinuierliche Sprache mit komplexem Wortschatz, starken Hintergrundgeräuschen und mehreren primär sprechenden Personen. Zu den Anwendungsfällen gehören die Transkription von Besprechungen und die fortlaufende Live-Untertitelung.
    - `processLocally` {{optional_inline}}
      - : Ein boolescher Wert. Der Standardwert ist `false`.
        Gibt an, ob die Sprachen nur für die [Spracherkennung auf dem Gerät](/de/docs/Web/API/Web_Speech_API/Using_the_Web_Speech_API#on-device_speech_recognition) (`true`) oder für die Spracherkennung auf dem Gerät _oder_ über einen entfernten Dienst (`false`) benötigt werden.
        Diese Option ermöglicht es Ihnen, an `install()` dasselbe Optionsobjekt zu übergeben wie an [`available()`](/de/docs/Web/API/SpeechRecognition/available_static).
        Sie muss immer auf `true` gesetzt werden, da manche Browser andernfalls nichts installieren und das Promise mit `false` erfüllen (theoretisch sollte sie keine Auswirkung haben, da `install()` immer Sprachpakete für die Spracherkennung auf dem Gerät installiert).
        Einzelheiten finden Sie unter [Browser-Kompatibilität](#browser-kompatibilität).

### Rückgabewert

Ein {{jsxref("Promise")}}, das mit einem booleschen Wert erfüllt wird, der angibt, ob die Sprachpakete erfolgreich installiert wurden.
Das Promise wird mit einem der folgenden Werte erfüllt:

- `true`
  - : Alle Installationsversuche für die angeforderten Sprachen waren erfolgreich oder die Sprachen waren bereits installiert.
- `false`
  - : Eine oder mehrere der angeforderten Sprachen werden nicht unterstützt, die Installation des Sprachpakets für eine unterstützte Sprache ist fehlgeschlagen, der Browser hat den Download eines Sprachpakets abgelehnt (beispielsweise weil die Benutzerin oder der Benutzer eine Berechtigungsanfrage abgelehnt hat) oder das Array `langs` war leer.

### Ausnahmen

- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Das aktuelle Dokument ist nicht vollständig aktiv.
- `NotAllowedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Einer der folgenden Fälle liegt vor:
    - Der Aufruf würde den Download eines Sprachpakets starten, aber die Seite verfügt nicht über eine {{Glossary("transient_activation", "vorübergehende Aktivierung")}}.
    - Die Verwendung von `install()` wird durch die {{httpheader("Permissions-Policy/on-device-speech-recognition", "on-device-speech-recognition")}}-Direktive von {{httpheader("Permissions-Policy")}} blockiert.
- `SyntaxError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Eine oder mehrere der in `langs` angegebenen Zeichenfolgen sind keine gültigen BCP-47-Sprach-Tags.

## Beispiele

### Verfügbarkeit der Spracherkennung auf dem Gerät prüfen und Sprachpakete installieren

Damit die Spracherkennung auf dem Gerät funktioniert, muss im Browser ein Sprachpaket für die Sprache installiert sein, die Sie erkennen möchten.
Wenn Sie `start()` aufrufen, nachdem Sie `processLocally` auf `true` gesetzt haben, das passende Sprachpaket aber nicht installiert ist, schlägt die Erkennung fehl. Dabei wird ein [`error`](/de/docs/Web/API/SpeechRecognition/error_event)-Ereignis mit dem Fehlercode [`service-not-allowed`](/de/docs/Web/API/SpeechRecognitionErrorEvent/error#service-not-allowed) ausgelöst.

Gehen Sie in zwei Schritten vor, um das passende Sprachpaket zu installieren:

1. Prüfen Sie mit der Methode [`SpeechRecognition.available()`](/de/docs/Web/API/SpeechRecognition/available_static), ob das Sprachpaket auf dem Gerät der Benutzerin oder des Benutzers installiert ist.
2. Falls es nicht installiert ist, installieren Sie es mit der Methode `install()`.

Diese Schritte werden mit dem folgenden Codeausschnitt umgesetzt:

```js
startBtn.addEventListener("click", () => {
  // Check availability of target language
  SpeechRecognition.available({ langs: ["en-US"], processLocally: true }).then(
    (result) => {
      if (result === "unavailable") {
        diagnostic.textContent = `en-US not available to download at this time. Sorry!`;
      } else if (result === "available") {
        recognition.start();
        console.log("Ready to receive a color command.");
      } else {
        diagnostic.textContent = `en-US language pack downloading`;
        SpeechRecognition.install({
          langs: ["en-US"],
          processLocally: true,
        }).then((result) => {
          if (result) {
            diagnostic.textContent = `en-US language pack downloaded. Try again.`;
          } else {
            diagnostic.textContent = `en-US language pack failed to download. Try again later.`;
          }
        });
      }
    },
  );
});
```

Zuerst rufen wir die Methode `available()` auf. Dabei geben wir eine Sprache (`langs: ["en-US"]`) an, deren Verfügbarkeit geprüft werden soll, und setzen `processLocally: true`. Wir prüfen drei mögliche Rückgabewerte:

- Ist der zurückgegebene Wert `unavailable`, steht kein geeignetes Sprachpaket zum Download bereit. Wir geben außerdem eine entsprechende Meldung aus.
- Ist der zurückgegebene Wert `available`, ist das Sprachpaket lokal verfügbar und die Erkennung kann beginnen. In diesem Fall rufen wir `start()` auf und geben eine Meldung in der Konsole aus, sobald die App Spracheingaben empfangen kann.
- Hat der Wert eine andere Ausprägung (`downloadable` oder `downloading`), geben wir eine Statusmeldung aus, die darüber informiert, dass der Download eines Sprachpakets beginnt. Anschließend rufen wir die Methode `install()` auf, um den Download durchzuführen.

Danach rufen wir die Methode `install()` mit denselben Optionen auf.
Sie startet den Download des Sprachpakets für `en-US` und gibt ein {{jsxref("Promise")}} zurück, das mit `true` erfüllt wird, wenn die Sprachpakete erfolgreich heruntergeladen und installiert wurden, andernfalls mit `false`.

Dieser Code stammt aus unserem Beispiel zum [Ändern von Farben per Spracherkennung auf dem Gerät](https://github.com/mdn/dom-examples/tree/main/web-speech-api/on-device-speech-color-changer) ([Demo ausprobieren](https://mdn.github.io/dom-examples/web-speech-api/on-device-speech-color-changer/)). Eine vollständige Erklärung finden Sie unter [Verwendung der Web Speech API](/de/docs/Web/API/Web_Speech_API/Using_the_Web_Speech_API).

### Ein Sprachpaket für ein bestimmtes Qualitätsniveau installieren

Der folgende Codeausschnitt passt das vorherige Beispiel an.
Er ruft [`available()`](/de/docs/Web/API/SpeechRecognition/available_static) mit der Option `quality` auf `dictation` auf, um zu prüfen, ob die Spracherkennung auf dem Gerät dieses Qualitätsniveau unterstützt.
Ist das Ergebnis `unavailable`, setzen wir die Eigenschaft [`processLocally`](/de/docs/Web/API/SpeechRecognition/processLocally) des `SpeechRecognition`-Objekts auf `false` (unter der Annahme, dass sie zuvor `true` war). Dadurch kann der Browser einen entfernten Erkennungsdienst verwenden, sofern einer verfügbar ist. Anschließend rufen wir `start()` auf.

Ist das Ergebnis `available`, rufen wir [`start()`](/de/docs/Web/API/SpeechRecognition/start) auf, um die Spracherkennung auf dem Gerät zu starten.
Bei jedem anderen Ergebnis rufen wir `install()` mit der Option `quality` auf `dictation` auf, um die benötigten Sprachpakete zu installieren.

```js
startBtn.addEventListener("click", () => {
  // Check availability of on-device target language dictation quality
  SpeechRecognition.available({
    langs: ["en-US"],
    processLocally: true,
    quality: "dictation",
  }).then((result) => {
    if (result === "unavailable") {
      diagnostic.textContent = `On-device recognition for dictation not available. Falling back to any available recognition service.`;
      recognition.processLocally = false;
      recognition.start();
    } else if (result === "available") {
      recognition.start();
      console.log("Ready to receive a color command.");
    } else {
      diagnostic.textContent = `en-US language pack downloading`;
      SpeechRecognition.install({
        langs: ["en-US"],
        processLocally: true,
        quality: "dictation",
      }).then((result) => {
        if (result) {
          diagnostic.textContent = `en-US language pack downloaded. Try again.`;
        } else {
          diagnostic.textContent = `en-US language pack failed to download. Try again later.`;
        }
      });
    }
  });
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`SpeechRecognition.available()`](/de/docs/Web/API/SpeechRecognition/available_static)
- [`SpeechRecognition.processLocally`](/de/docs/Web/API/SpeechRecognition/processLocally)
- [Web Speech API](/de/docs/Web/API/Web_Speech_API)
- [Verwendung der Web Speech API](/de/docs/Web/API/Web_Speech_API/Using_the_Web_Speech_API)
