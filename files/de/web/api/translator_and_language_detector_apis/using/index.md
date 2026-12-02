---
title: Verwendung der Translator und Language Detector APIs
slug: Web/API/Translator_and_Language_Detector_APIs/Using
l10n:
  sourceCommit: c189a5cf28a333cc9305a863b513e9ea3f9f4e23
---

{{DefaultAPISidebar("Translator and Language Detector APIs")}}

Die [Translator und Language Detector APIs](/de/docs/Web/API/Translator_and_Language_Detector_APIs) bieten asynchrone (auf {{jsxref("Promise")}} basierende) Möglichkeiten, mit denen eine Website Sprachen erkennen und Text mithilfe des browserinternen KI-Modells übersetzen kann. Das ist nützlich und effizient, weil der Browser den Dienst übernimmt. Entwickler müssen sich somit weder darauf verlassen, dass Benutzer KI-Modelle herunterladen, noch einen cloudbasierten Übersetzungsdienst bereitstellen oder bezahlen.
Dieser Artikel erklärt die Verwendung dieser APIs.

## Eine Sprache erkennen

Auf alle Funktionen zur Spracherkennung wird über das Interface [`LanguageDetector`](/de/docs/Web/API/LanguageDetector) zugegriffen.

Der erste Schritt, um mit dem KI-Modell eine Sprache zu erkennen, besteht darin, eine `LanguageDetector`-Objektinstanz zu erstellen. Dazu dient die statische Methode [`LanguageDetector.create()`](/de/docs/Web/API/LanguageDetector/create_static), die ein Optionsobjekt als Argument entgegennimmt:

```js
const detector = await LanguageDetector.create({
  expectedInputLanguages: ["en-US", "zh"],
});
```

Die Eigenschaft [`expectedInputLanguages`](/de/docs/Web/API/LanguageDetector/expectedInputLanguages) gibt die Sprachen an, die Sie dem Detector voraussichtlich übergeben werden. Das hilft, die Genauigkeit der Spracherkennung zu verbessern.

> [!NOTE]
> Unterschiedliche Implementierungen unterstützen wahrscheinlich unterschiedliche Sprachen.

Nachdem Sie eine `LanguageDetector`-Instanz erstellt haben, können Sie damit eine Sprache erkennen, indem Sie ihre Instanzmethode [`LanguageDetector.detect()`](/de/docs/Web/API/LanguageDetector/detect) aufrufen und ihr den zu prüfenden Text als Argument übergeben.

```js
const results = await detector.detect(myTextString);
```

Diese Methode gibt ein Array von Objekten zurück, die mögliche Übereinstimmungen mit erkannten Sprachen darstellen.
Jedes Objekt enthält:

- Eine Zeichenfolge mit einem {{Glossary("BCP_47_language_tag", "BCP-47-Sprachtag")}}, das die erkannte Sprache angibt.
- Eine Zahl zwischen 0 und 1, die den Konfidenzwert für diese Übereinstimmung angibt.

Zum Beispiel:

```js
results.forEach((result) => {
  console.log(`${result.detectedLanguage}: ${result.confidence}`);
});

// Results in logs like this:
// la: 0.8359838724136353
// es: 0.017705978825688362
// sv: 0.012977192178368568
// en: 0.011148443445563316
// und: 0.0003214875760022551
```

> [!NOTE]
> Das letzte Array-Element enthält immer einen Konfidenzwert für die Sprache `und`. Dies ist eine Abkürzung für „undetermined“ (unbestimmt) und gibt die Wahrscheinlichkeit an, dass der Text nicht in einer Sprache verfasst ist, die das Modell kennt.

## Eine Übersetzung erstellen

Die Übersetzung folgt einem sehr ähnlichen Muster wie die Spracherkennung. Eine [`Translator`](/de/docs/Web/API/Translator)-Objektinstanz wird mit der statischen Methode [`Translator.create()`](/de/docs/Web/API/Translator/create_static) erstellt. Diese erwartet ein Optionsobjekt, das mindestens [`sourceLanguage`](/de/docs/Web/API/Translator/sourceLanguage) und [`targetLanguage`](/de/docs/Web/API/Translator/targetLanguage) enthalten muss:

```js
const translator = await Translator.create({
  sourceLanguage: "en",
  targetLanguage: "ja",
});
```

Die Übersetzung wird anschließend mit der Instanzmethode [`Translator.translate()`](/de/docs/Web/API/Translator/translate) erstellt. Ihr wird die zu übersetzende Zeichenfolge als Argument übergeben:

```js
const translation = await translator.translate(myTextString);
```

Die Methode gibt eine Zeichenfolge mit der Übersetzung zurück.

Es gibt auch eine Streaming-Version der Methode `translate()`: [`Translator.translateStreaming()`](/de/docs/Web/API/Translator/translateStreaming). Damit können Sie die Übersetzung als [`ReadableStream`](/de/docs/Web/API/ReadableStream) zurückgeben. Das kann bei der Übersetzung sehr großer Textmengen nützlich sein:

```js
const stream = translator.translateStreaming(myTextString);
let translation = "";

for await (const chunk of stream) {
  translation += chunk;
}

console.log("Stream complete");
console.log(translation);
```

## Unterstützung einer Konfiguration prüfen

Bevor Sie ein `LanguageDetector`- oder `Translator`-Objekt erstellen, können Sie mit den statischen Methoden [`LanguageDetector.availability()`](/de/docs/Web/API/LanguageDetector/availability_static) und [`Translator.availability()`](/de/docs/Web/API/Translator/availability_static) prüfen, ob der aktuelle Browser Ihre gewünschte Sprachkonfiguration unterstützt. Zum Beispiel:

```js
const detectorAvailability = await LanguageDetector.availability({
  expectedInputLanguages: ["en-US", "ja"],
});

const translatorAvailability = await Translator.availability({
  sourceLanguage: "en",
  targetLanguage: "ja",
});
```

Diese Methoden geben einen Enumerationswert zurück, der angibt, ob die angegebene Kombination von Optionen unterstützt wird oder unterstützt werden kann:

- `downloadable` bedeutet, dass die Implementierung die angeforderten Optionen unterstützt, aber noch ein Modell oder Daten zur Feinabstimmung herunterladen muss.
- `downloading` bedeutet, dass die Implementierung die angeforderten Optionen unterstützt, aber ein laufender Download noch abgeschlossen werden muss.
- `available` bedeutet, dass die Implementierung die angeforderten Optionen ohne weitere Downloads unterstützt.
- `unavailable` bedeutet, dass die Implementierung die angeforderten Optionen nicht unterstützt oder das aktuelle Gerät die API nicht ausführen kann, etwa wegen unzureichender Hardwareressourcen oder mangelndem Speicherplatz.

Wenn ein Download erforderlich ist, startet ihn der Browser automatisch, sobald mit der jeweiligen Methode `create()` eine `LanguageDetector`- oder `Translator`-Instanz erstellt wird. Sie können den Downloadfortschritt mit einem [Monitor](#downloadfortschritt_überwachen) verfolgen.

## Vorgänge abbrechen und Instanzen zerstören

Sie können einen ausstehenden Erkennungs- oder Übersetzungsvorgang mit einem [`AbortController`](/de/docs/Web/API/AbortController) abbrechen. Dazu geben Sie das zugehörige [`AbortSignal`](/de/docs/Web/API/AbortSignal) im Optionsobjekt der Methode als Wert der Eigenschaft `signal` an. Das Abbrechen eines `Translator.create()`-Vorgangs sieht beispielsweise so aus:

```js
const controller = new AbortController();

const translator = await Translator.create({
  sourceLanguage: detectedLanguage,
  targetLanguage: formData.get("translateLanguage"),
  signal: controller.signal,
});

// ...

controller.abort();
```

Nachdem eine `LanguageDetector`- oder `Translator`-Instanz erstellt wurde, können Sie die ihr zugewiesenen Ressourcen freigeben und jede weitere Aktivität beenden, indem Sie ihre Methode [`LanguageDetector.destroy()`](/de/docs/Web/API/LanguageDetector/destroy) beziehungsweise [`Translator.destroy()`](/de/docs/Web/API/Translator/destroy) aufrufen. Es empfiehlt sich, dies zu tun, sobald Sie das Objekt nicht mehr benötigen, da es viele Ressourcen beanspruchen kann.

```js
translator.destroy();
detector.destroy();
```

Wenn einem `create()`-Aufruf ein [`AbortController`](/de/docs/Web/API/AbortController) zugeordnet ist und Sie dessen Methode [`AbortController.abort()`](/de/docs/Web/API/AbortController/abort) nach dem erfolgreichen `create()`-Aufruf aufrufen, hat dies dieselbe Wirkung wie ein Aufruf von `destroy()` für das entstandene `LanguageDetector`- oder `Translator`-Objekt.

## Downloadfortschritt überwachen

Wenn das KI-Modell für eine bestimmte Erkennung oder Übersetzung heruntergeladen wird (`availability()` gibt `downloadable` oder `downloading` zurück), ist es hilfreich, den Benutzern anzuzeigen, wie lange sie bis zum Abschluss des Vorgangs warten müssen.

Die `create()`-Methoden von `Translator` und `LanguageDetector` können eine Eigenschaft `monitor` entgegennehmen. Ihr Wert ist eine Callback-Funktion, die eine [`CreateMonitor`](/de/docs/Web/API/CreateMonitor)-Instanz als Argument erhält. `CreateMonitor` stellt ein Ereignis [`downloadprogress`](/de/docs/Web/API/CreateMonitor/downloadprogress_event) bereit, das ausgelöst wird, wenn der Download des KI-Modells voranschreitet.

Mit diesem Ereignis können Sie Daten zum Ladefortschritt anzeigen:

```js
translator = await Translator.create({
  sourceLanguage: "en",
  targetLanguage: "ja",
  monitor(monitor) {
    monitor.addEventListener("downloadprogress", (e) => {
      console.log(`Downloaded ${Math.floor(e.loaded * 100)}%`);
    });
  },
});
```

Wenn die angegebenen Sprachen nicht unterstützt werden, wird kein Download gestartet und eine [`DOMException`](/de/docs/Web/API/DOMException) vom Typ `NotSupportedError` ausgelöst.

## Nutzungskontingente

Einige Implementierungen haben ein Eingabekontingent, das begrenzt, wie viele Vorgänge eine Website in einem bestimmten Zeitraum anfordern kann. Das Gesamtkontingent ist über die Eigenschaften [`Translator.inputQuota`](/de/docs/Web/API/Translator/inputQuota) und [`LanguageDetector.inputQuota`](/de/docs/Web/API/LanguageDetector/inputQuota) zugänglich. Die Kontingentnutzung für eine bestimmte Übersetzung oder Spracherkennung können Sie mit den Methoden [`Translator.measureInputUsage()`](/de/docs/Web/API/Translator/measureInputUsage) und [`LanguageDetector.measureInputUsage()`](/de/docs/Web/API/LanguageDetector/measureInputUsage) ermitteln:

Der folgende Codeausschnitt gibt beispielsweise das gesamte Eingabekontingent über `Translator.inputQuota` und die Nutzung des Eingabekontingents für die Übersetzung einer bestimmten Zeichenfolge über `Translator.measureInputUsage()` zurück.

Anschließend prüfen wir, ob die Eingabenutzung für diese Zeichenfolge größer ist als das verfügbare Gesamtkontingent. Ist dies der Fall, lösen wir einen passenden Fehler aus. Andernfalls beginnen wir mit der Übersetzung der Zeichenfolge mithilfe von [`translate()`](/de/docs/Web/API/Translator/translate).

```js
const translator = await Translator.create({
  sourceLanguage: "en",
  targetLanguage: "ja",
});

const totalInputQuota = translator.inputQuota;
const inputUsage = await translator.measureInputUsage(myTextString);

if (inputUsage > totalInputQuota) {
  throw new Error("Insufficient quota to translate.");
} else {
  console.log("Quota available to translate.");
  const translation = await translator.translate(myTextString);
  // ...
}
```

Wenn Sie versuchen, einen Spracherkennungs- oder Übersetzungsvorgang auszuführen, der das verfügbare Kontingent überschreitet, wird eine [`DOMException`](/de/docs/Web/API/DOMException) vom Typ `QuotaExceededError` ausgelöst.

## Vollständiges Beispiel

Sehen wir uns ein vollständiges Beispiel an, das die Translator und Language Detector APIs in Aktion zeigt.

### HTML

Im Markup definieren wir zunächst ein Eingabe-{{htmlelement("form")}}, mit dem Benutzer den zu übersetzenden Text und die Zielsprache festlegen können. Es enthält eine {{htmlelement("textarea")}} zur Eingabe des Textes, ein {{htmlelement("output")}}-Element zur Anzeige der erkannten Sprache und ein {{htmlelement("select")}}-Element zur Auswahl der Zielsprache.

```html live-sample___translator-example
<h2>Input</h2>

<form>
  <div>
    <label for="translate-text">Enter text to translate:</label>
    <textarea id="translate-text" name="translateText" rows="6"></textarea>
    <output class="detected-language">Detected language: </output>
  </div>
  <div>
    <label for="translate-language">Choose translation language:</label>
    <select id="translate-language" name="translateLanguage">
      <option value="en" selected>English (en)</option>
      <option value="fr">French (fr)</option>
      <option value="de">German (de)</option>
      <option value="it">Italian (it)</option>
      <option value="zh">Mandarin Chinese (zh)</option>
      <option value="zh-Hant">Taiwanese Mandarin (zh-Hant)</option>
      <option value="ja">Japanese (ja)</option>
      <option value="pt">Portuguese (pt)</option>
      <option value="ru">Russian (ru)</option>
      <option value="es">Spanish (es)</option>
      <option value="tr">Turkish (tr)</option>
      <option value="hi">Hindi (hi)</option>
      <option value="vi">Vietnamese (vi)</option>
      <option value="bn">Bengali (bn)</option>
    </select>
  </div>
  <button type="submit">Translate</button>
</form>
```

Die zweite Hälfte des Markups enthält ein {{htmlelement("p")}}-Element zur Anzeige der erzeugten Übersetzung.

```html live-sample___translator-example
<h2>Translation output</h2>

<p class="translate-output"></p>
```

```css hidden live-sample___translator-example
* {
  box-sizing: border-box;
}

html {
  font-family: "Helvetica", "Arial", sans-serif;
}

body {
  max-width: 600px;
  margin: 0 auto;
}

form div {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 20px;
}

select,
textarea,
.translate-output {
  padding: 5px;
}

.translate-output {
  min-height: 150px;
  border: 1px solid black;
  width: 100%;
  display: block;
}

.error {
  color: red;
}
```

Das CSS für dieses Beispiel zeigen wir nicht, da es für das Verständnis der Translator und Language Detector APIs nicht relevant ist.

### JavaScript

In unserem Skript rufen wir zunächst Referenzen auf die Elemente `<form>`, `<textarea>`, den `<button>` zum Absenden, das `<p>` für die Übersetzungsausgabe und das `<output>` für die Spracherkennung ab. Außerdem deklarieren wir eine Variable namens `detectedLanguage`, in der die Ergebnisse der Spracherkennung gespeichert werden.

```js live-sample___translator-example
const form = document.querySelector("form");
const textarea = document.querySelector("textarea");
const submitBtn = document.querySelector("button");

const translateOutput = document.querySelector(".translate-output");
const detectedLanguageOutput = document.querySelector(".detected-language");
let detectedLanguage = "";
```

Als Nächstes verwenden wir die Methode [`EventTarget.addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener), um auf zwei Ereignisse zu reagieren:

- `submit`-Ereignisse am `<form>`-Element: Wenn das Formular abgesendet wird, wird die Funktion `handleTranslation()` aufgerufen.
- `input`-Ereignisse am `<textarea>`-Element: Wenn sich der aktuelle Wert von `<textarea>` ändert, wird die Funktion `detectLanguage()` aufgerufen.

```js live-sample___translator-example
form.addEventListener("submit", handleTranslation);
textarea.addEventListener("input", detectLanguage);
```

Die im nächsten Schritt definierte Funktion `detectLanguage()` prüft zuerst, ob der Wert des `<textarea>`-Elements länger als 20 Zeichen ist. Falls ja, fahren wir mit der Spracherkennung fort. Andernfalls deaktivieren wir den Button zum Absenden und zeigen im [`textContent`](/de/docs/Web/API/Node/textContent) des `<output>`-Elements eine Meldung an, dass der Text für die Spracherkennung zu kurz ist. Das tun wir, weil die Spracherkennung bei einzelnen Wörtern und sehr kurzen Formulierungen im Allgemeinen nicht gut funktioniert. Wenn Sie häufig mit kurzen Texten arbeiten, testen Sie sorgfältig mit den für Sie wichtigsten Sprachen und geben Sie das Ergebnis als unbekannt zurück, wenn der Konfidenzwert zu niedrig ist.

Um die Sprache des eingegebenen Textes zu erkennen, erstellen wir mit der Methode [`create()`](/de/docs/Web/API/LanguageDetector/create_static) eine `LanguageDetector`-Instanz. Dabei geben wir einen `monitor` an, um den Downloadfortschritt zu protokollieren, falls das Herunterladen des Modells länger dauert. Anschließend erkennen wir die Sprache mit der Methode [`detect()`](/de/docs/Web/API/LanguageDetector/detect), der wir den Wert von `<textarea>` übergeben. Sobald die Ergebnisse vorliegen, schreiben wir die Sprache und den Konfidenzwert des Ergebnisses mit der höchsten Übereinstimmung in das `<output>`-Element. In komplexeren Anwendungen könnten Sie mehrere Ergebnisse anzeigen und Benutzer möglicherweise die Sprache auswählen lassen. Für dieses Beispiel reicht die einfache Ausgabe jedoch aus.

Abschließend aktivieren wir den Button zum Absenden, damit das Formular abgesendet und die Übersetzung gestartet werden kann.

```js live-sample___translator-example
async function detectLanguage() {
  if (textarea.value.length > 20) {
    const detector = await LanguageDetector.create({
      monitor(monitor) {
        monitor.addEventListener("downloadprogress", (e) => {
          console.log(`Downloaded ${e.loaded * 100}%`);
        });
      },
    });

    const results = await detector.detect(textarea.value);
    detectedLanguageOutput.textContent = `Detected language: ${
      results[0].detectedLanguage
    }. Confidence: ${results[0].confidence.toFixed(4)}`;
    detectedLanguage = results[0].detectedLanguage;

    submitBtn.disabled = false;
  } else {
    detectedLanguageOutput.textContent = `Text too short to accurately detect language.`;
    detectedLanguage = "";

    submitBtn.disabled = true;
  }
}
```

Nun definieren wir die Funktion `handleTranslation()`. Nachdem wir das standardmäßige Absenden des Formulars verhindert haben, erstellen wir eine neue [`FormData`](/de/docs/Web/API/FormData)-Objektinstanz mit den Name-Wert-Paaren aus unserem `<form>`. Anschließend prüfen wir, ob die erkannte Sprache des `<textarea>`-Inhalts mit der gewählten Zielsprache (`translateLanguage`) übereinstimmt. Falls ja, geben wir im `<p>`-Element mit der Klasse `translate-output` eine Fehlermeldung aus.

```js live-sample___translator-example
async function handleTranslation(e) {
  e.preventDefault();

  const formData = new FormData(form);

  if (formData.get("translateLanguage") === detectedLanguage) {
    translateOutput.innerHTML = `<span class="error">Input language and translation language are the same.</span>`;
    return;
  }
  translateOutput.innerHTML = "";
```

Wenn die Prüfung erfolgreich ist, öffnen wir einen [`try { ... }`](/de/docs/Web/JavaScript/Reference/Statements/try...catch)-Block. Zuerst prüfen wir mit der Methode [`availability()`](/de/docs/Web/API/Translator/availability_static), ob das Modell für die Übersetzung von der erkannten Ausgangssprache in die gewählte Zielsprache verfügbar ist:

- Gibt die Methode `unavailable` zurück, geben wir im `<p>`-Element mit der Klasse `translate-output` eine entsprechende Fehlermeldung aus.
- Gibt sie `available` zurück, erstellen wir mit der Methode [`create()`](/de/docs/Web/API/Translator/create_static) einen Translator und übergeben ihr die erkannte Ausgangssprache und die gewählte Zielsprache. Das benötigte KI-Modell ist verfügbar, sodass wir es sofort verwenden können.
- Gibt sie einen anderen Wert zurück (also `downloadable` oder `downloading`), rufen wir dieselbe Methode `create()` auf. Diesmal geben wir jedoch einen `monitor` an, der bei jedem [`downloadprogress`](/de/docs/Web/API/CreateMonitor/downloadprogress_event)-Ereignis den bereits heruntergeladenen Prozentsatz des Modells im `<p>`-Element `translate-output` ausgibt.

```js live-sample___translator-example
  try {
    const availability = await Translator.availability({
      sourceLanguage: detectedLanguage,
      targetLanguage: formData.get("translateLanguage"),
    });
    let translator;

    if (availability === "unavailable") {
      translateOutput.innerHTML = `<span class="error">Translation not available; try a different language combination.</span>`;
      return;
    } else if (availability === "available") {
      translator = await Translator.create({
        sourceLanguage: detectedLanguage,
        targetLanguage: formData.get("translateLanguage"),
      });
    } else {
      translator = await Translator.create({
        sourceLanguage: detectedLanguage,
        targetLanguage: formData.get("translateLanguage"),
        monitor(monitor) {
          monitor.addEventListener("downloadprogress", (e) => {
            translateOutput.textContent = `Downloaded ${Math.floor(
              e.loaded * 100
            )}%`;
          });
        },
      });
    }
```

Als Nächstes zeigen wir im Ausgabe-`<p>` eine Meldung über den noch laufenden Vorgang an und deaktivieren den Button zum Absenden. Danach rufen wir [`Translator.translate()`](/de/docs/Web/API/Translator/translate) auf und übergeben der Methode den Wert von `<textarea>`, um die eigentliche Übersetzung durchzuführen. Sobald die Übersetzung abgeschlossen ist, zeigen wir sie im Ausgabe-`<p>` an und aktivieren den Button zum Absenden wieder.

```js live-sample___translator-example
translateOutput.textContent = "...generating translation...";
submitBtn.disabled = true;

const translation = await translator.translate(formData.get("translateText"));

translateOutput.textContent = translation;
submitBtn.disabled = false;
```

Zum Schluss fügen wir den zum `try`-Block gehörenden Block `catch() { ... }` hinzu. Falls der Inhalt des `try`-Blocks eine Ausnahme auslöst, zeigen wir sie im Ausgabe-`<p>` an.

```js live-sample___translator-example
  } catch (e) {
    translateOutput.innerHTML = `<span class="error">${e}</span>`;
  }
}
```

### Ergebnis

Das gerenderte Beispiel sieht so aus:

{{EmbedLiveSample("translator-example", , "750px", , , , "translator; language-detector", "allow-forms")}}

Geben Sie einen längeren Text in `<textarea>` ein. Beachten Sie, dass die erkannte Sprache und der Konfidenzwert erst angezeigt werden, wenn der Text länger als 20 Zeichen ist. Wählen Sie eine Zielsprache, die sich von der Sprache Ihres eingegebenen Textes unterscheidet, und klicken Sie dann auf den Button zum Absenden, um eine KI-generierte Übersetzung zu erstellen.

Einige der auswählbaren Zielsprachen sind in Ihrem Browser möglicherweise nicht verfügbar, selbst wenn er die APIs unterstützt.
