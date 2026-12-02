---
title: "Translator: statische Methode availability()"
short-title: availability()
slug: Web/API/Translator/availability_static
l10n:
  sourceCommit: c189a5cf28a333cc9305a863b513e9ea3f9f4e23
---

{{APIRef("Translator and Language Detector APIs")}}{{SeeCompatTable}}{{securecontext_header}}

Die statische Methode **`availability()`** der Schnittstelle [`Translator`](/de/docs/Web/API/Translator) gibt einen Aufzählungswert zurück, der die Verfügbarkeit des KI-Modells für die angegebene `Translator`-Konfiguration angibt.

## Syntax

```js-nolint
Translator.availability(options)
```

### Parameter

- `options`
  - : Ein Objekt, das Konfigurationsoptionen für den `Translator` angibt. Mögliche Werte sind:
    - `sourceLanguage`
      - : Ein String, der die Sprache des zu übersetzenden Eingabetexts angibt. Er sollte ein gültiges {{Glossary("BCP_47_language_tag", "BCP-47-Sprachtag")}} sein.
    - `targetLanguage`
      - : Ein String, der die Sprache angibt, in die der Eingabetext übersetzt werden soll. Er sollte ein gültiges BCP-47-Sprachtag sein.

### Rückgabewert

Ein {{jsxref("Promise")}}, das mit einem Aufzählungswert erfüllt wird, der angibt, ob die angegebene `Translator`-Konfiguration unterstützt wird oder künftig unterstützt werden kann. Falls sich die Unterstützung nicht ermitteln lässt, wird es mit `null` erfüllt.

Mögliche Werte sind:

- `available`
  - : Der Browser unterstützt die angegebene Konfiguration und sie kann sofort verwendet werden.
- `downloadable`
  - : Der Browser unterstützt die angegebene Konfiguration, muss aber zuerst ein KI-Modell oder Daten zur Feinabstimmung des Modells herunterladen.
- `downloading`
  - : Der Browser unterstützt die angegebene Konfiguration, muss aber einen laufenden Download abschließen, bevor sie verwendet werden kann.
- `unavailable`
  - : Der Browser unterstützt die angegebene Konfiguration nicht. Dieser Wert wird auch zurückgegeben, wenn:
    - `sourceLanguage` und `targetLanguage` identisch sind.
    - Die Translator API durch eine {{httpheader('Permissions-Policy/translator','translator')}}-{{httpheader("Permissions-Policy")}} blockiert wird.
    - Das aktuelle Gerät die API nicht ausführen kann, beispielsweise wegen unzureichender Hardwareressourcen oder unzureichenden Speicherplatzes oder aufgrund von Beschränkungen bei der gleichzeitigen Nutzung oder den Netzwerkbedingungen.

### Ausnahmen

- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn das [`Document`](/de/docs/Web/API/Document) der Seite noch nicht aktiv ist.
- `OperationError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn die Initialisierung des KI-Modells aus irgendeinem Grund fehlgeschlagen ist.
- `UnknownError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der Aufruf von `availability()` aus einem anderen Grund fehlgeschlagen ist oder aus einem Grund, den der User Agent nicht offenlegen möchte.

## Beispiele

### Grundlegende Verwendung von `availability()`

Im folgenden Codeausschnitt prüfen wir zunächst mit der Methode `availability()`, ob das Modell für die Übersetzung zwischen zwei Sprachen verfügbar ist:

- Wenn sie `unavailable` zurückgibt, geben wir eine entsprechende Fehlermeldung in der Konsole aus.
- Wenn sie `available` zurückgibt, erstellen wir mit der Methode [`create()`](/de/docs/Web/API/Translator/create_static) einen Translator und übergeben ihr die Quell- und Zielsprache. Das erforderliche KI-Modell ist verfügbar, sodass wir es sofort verwenden können.
- Wenn sie einen anderen Wert zurückgibt (also `downloadable` oder `downloading`), rufen wir ebenfalls `create()` auf. Diesmal übergeben wir jedoch einen `monitor`, der bei jedem [`downloadprogress`](/de/docs/Web/API/CreateMonitor/downloadprogress_event)-Ereignis protokolliert, wie viel Prozent des Modells heruntergeladen wurden.

```js
async function getTranslator(languages) {
  const availability = await Translator.availability(languages);

  if (availability === "unavailable") {
    console.log(
      `Translation not supported; try a different language combination.`,
    );
    return undefined;
  } else if (availability === "available") {
    return await Translator.create(languages);
  }
  return await Translator.create({
    ...languages,
    monitor(monitor) {
      monitor.addEventListener("downloadprogress", (e) => {
        console.log(`Downloaded ${Math.floor(e.loaded * 100)}%`);
      });
    },
  });
}

const translator = await getTranslator({
  sourceLanguage: "en",
  targetLanguage: "ja",
});
```

### Unterstützung für Sprachen ermitteln

```js
async function langSupport(source, target) {
  const availability = await Translator.availability({
    sourceLanguage: source,
    targetLanguage: target,
  });
  return availability;
}

await langSupport("en", "fr");
await langSupport("en", "pt");
await langSupport("en", "zh");
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Verwendung der Translator und Language Detector APIs](/de/docs/Web/API/Translator_and_Language_Detector_APIs/Using)
