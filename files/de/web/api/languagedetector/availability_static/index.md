---
title: "LanguageDetector: Statische Methode availability()"
short-title: availability()
slug: Web/API/LanguageDetector/availability_static
l10n:
  sourceCommit: c189a5cf28a333cc9305a863b513e9ea3f9f4e23
---

{{APIRef("Translator and Language Detector APIs")}}{{SeeCompatTable}}{{securecontext_header}}

Die statische Methode **`availability()`** des [`LanguageDetector`](/de/docs/Web/API/LanguageDetector)-Interfaces gibt einen Aufzählungswert zurück, der angibt, ob das KI-Modell des Browsers eine bestimmte `LanguageDetector`-Konfiguration unterstützt.

## Syntax

```js-nolint
LanguageDetector.availability(options)
```

### Parameter

- `options`
  - : Ein Objekt, das Konfigurationsoptionen für den `LanguageDetector` angibt. Mögliche Werte sind:
    - `expectedInputLanguages`
      - : Ein Array von Zeichenfolgen, das die erwarteten Sprachen des Eingabetexts angibt, dessen Sprache erkannt werden soll. Die Einträge sollten gültige {{Glossary("BCP_47_language_tag", "BCP-47-Sprachtags")}} sein. Der Standardwert ist `["en"]`.

### Rückgabewert

Eine {{jsxref("Promise")}}, die mit einem Aufzählungswert erfüllt wird, der angibt, ob Unterstützung für eine bestimmte `LanguageDetector`-Konfiguration verfügbar ist oder verfügbar sein wird. Falls sich dies nicht feststellen lässt, wird sie mit `null` erfüllt.

Mögliche Werte sind:

- `available`
  - : Der Browser unterstützt die angegebene Konfiguration, und sie kann sofort verwendet werden.
- `downloadable`
  - : Der Browser unterstützt die angegebene Konfiguration, muss aber zunächst ein KI-Modell oder zusätzliche Daten zur Feinabstimmung des Modells herunterladen.
- `downloading`
  - : Der Browser unterstützt die angegebene Konfiguration, muss aber einen laufenden Download abschließen, bevor er fortfahren kann.
- `unavailable`
  - : Der Browser unterstützt die angegebene Konfiguration nicht. Dieser Wert wird auch zurückgegeben, wenn:
    - die Language Detector API durch eine {{httpheader('Permissions-Policy/language-detector','language-detector')}}-{{httpheader("Permissions-Policy")}} blockiert wird.
    - das aktuelle Gerät die API nicht ausführen kann, beispielsweise wegen unzureichender Hardwareressourcen oder unzureichenden Speicherplatzes oder aufgrund von Beschränkungen bei der gleichzeitigen Nutzung oder der Netzwerkbedingungen.

### Ausnahmen

- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn das [`Document`](/de/docs/Web/API/Document) der Seite noch nicht aktiv ist.
- `OperationError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn die Initialisierung des KI-Modells aus irgendeinem Grund fehlgeschlagen ist.
- `UnknownError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der Aufruf von `availability()` aus einem anderen Grund fehlgeschlagen ist oder aus einem Grund, den der User Agent nicht offenlegen möchte.

## Beispiele

### Grundlegende Verwendung von `availability()`

Im folgenden Beispiel prüfen wir zunächst mit der Methode `availability()`, ob das Modell für die Erkennung einiger Sprachen verfügbar ist:

- Wenn sie `unavailable` zurückgibt, geben wir eine entsprechende Fehlermeldung in der Konsole aus.
- Wenn sie `available` zurückgibt, erstellen wir mit der Methode [`create()`](/de/docs/Web/API/LanguageDetector/create_static) einen Language Detector und übergeben ihr `expectedInputLanguages`. Das erforderliche KI-Modell ist verfügbar, sodass wir es sofort verwenden können.
- Wenn sie einen anderen Wert zurückgibt, also `downloadable` oder `downloading`, rufen wir dieselbe Methode `create()` auf. Diesmal übergeben wir jedoch einen `monitor`, der bei jedem Auslösen des [`downloadprogress`](/de/docs/Web/API/CreateMonitor/downloadprogress_event)-Ereignisses den Prozentsatz des heruntergeladenen Modells protokolliert.

```js
async function getDetector(languages) {
  const availability = await LanguageDetector.availability({
    expectedInputLanguages: languages,
  });
  if (availability === "unavailable") {
    console.log(`Detection not supported; try a different set of languages.`);
    return undefined;
  } else if (availability === "available") {
    return await LanguageDetector.create({
      expectedInputLanguages: languages,
    });
  }
  return await LanguageDetector.create({
    expectedInputLanguages: languages,
    monitor(monitor) {
      monitor.addEventListener("downloadprogress", (e) => {
        console.log(`Downloaded ${Math.floor(e.loaded * 100)}%`);
      });
    },
  });
}

const detector = await getDetector(["en-US", "zh"]);
```

### Unterstützung für Sprachen erkennen

```js
async function langSupport(language) {
  const availability = await LanguageDetector.availability({
    expectedInputLanguages: [language],
  });
  return availability;
}

await langSupport("en");
await langSupport("pt");
await langSupport("zh");
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Verwendung der Translator und Language Detector APIs](/de/docs/Web/API/Translator_and_Language_Detector_APIs/Using)
