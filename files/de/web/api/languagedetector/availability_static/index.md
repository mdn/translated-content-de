---
title: "LanguageDetector: Statische Methode availability()"
short-title: availability()
slug: Web/API/LanguageDetector/availability_static
l10n:
  sourceCommit: 16f8bab4eaeca1bee028133cebfb8557f138173c
---

{{APIRef("Translator and Language Detector APIs")}}{{SeeCompatTable}}{{securecontext_header}}

Die statische Methode **`availability()`** der Schnittstelle [`LanguageDetector`](/de/docs/Web/API/LanguageDetector) gibt einen Aufzählungswert zurück, der angibt, ob das KI-Modell des Browsers eine bestimmte `LanguageDetector`-Konfiguration unterstützt.

## Syntax

```js-nolint
LanguageDetector.availability(options)
```

### Parameter

- `options`
  - : Ein Objekt, das Konfigurationsoptionen für den `LanguageDetector` angibt. Mögliche Werte sind:
    - `expectedInputLanguages`
      - : Ein Array von Strings, das die erwarteten Sprachen des Eingabetexts angibt, dessen Sprache erkannt werden soll. Die Einträge sollten gültige {{Glossary("BCP_47_language_tag", "BCP-47-Sprach-Tags")}} sein. Der Standardwert ist `["en"]`.

### Rückgabewert

Ein {{jsxref("Promise")}}, das mit einem Aufzählungswert erfüllt wird, der angibt, ob eine bestimmte `LanguageDetector`-Konfiguration unterstützt wird (oder künftig unterstützt werden wird). Falls sich dies nicht feststellen lässt, wird es mit `null` erfüllt.

Mögliche Werte sind:

- `available`
  - : Der Browser unterstützt die angegebene Konfiguration und sie kann sofort verwendet werden.
- `downloadable`
  - : Der Browser unterstützt die angegebene Konfiguration, muss aber zunächst ein KI-Modell oder Daten zur Feinabstimmung des Modells herunterladen.
- `downloading`
  - : Der Browser unterstützt die angegebene Konfiguration, muss aber einen laufenden Download abschließen, bevor er fortfahren kann.
- `unavailable`
  - : Der Browser unterstützt die angegebene Konfiguration nicht. Dieser Wert wird auch zurückgegeben, wenn:
    - die Language Detector API durch eine {{httpheader('Permissions-Policy/language-detector','language-detector')}}-{{httpheader("Permissions-Policy")}} blockiert wird.
    - das aktuelle Gerät die API nicht ausführen kann, beispielsweise wegen unzureichender Hardware-Ressourcen oder unzureichenden Speicherplatzes oder aufgrund von Beschränkungen bei der gleichzeitigen Nutzung.

### Ausnahmen

- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn das [`Document`](/de/docs/Web/API/Document) der Seite noch nicht aktiv ist.
- `OperationError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn die Initialisierung des KI-Modells aus irgendeinem Grund fehlgeschlagen ist.
- `UnknownError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der Aufruf von `availability()` aus einem anderen Grund fehlgeschlagen ist oder aus einem Grund, den der User Agent nicht offenlegen wollte.

## Beispiele

### Grundlegende Verwendung von `availability()`

Im folgenden Beispiel prüfen wir zunächst mit der Methode `availability()`, ob das Modell für die Erkennung einiger Sprachen verfügbar ist:

- Wenn sie `unavailable` zurückgibt, geben wir eine entsprechende Fehlermeldung in der Konsole aus.
- Wenn sie `available` zurückgibt, erstellen wir mit der Methode [`create()`](/de/docs/Web/API/LanguageDetector/create_static) einen Language Detector und übergeben ihr `expectedInputLanguages`. Das benötigte KI-Modell ist verfügbar, sodass wir es sofort verwenden können.
- Wenn sie einen anderen Wert zurückgibt (also `downloadable` oder `downloading`), rufen wir dieselbe Methode `create()` auf. Diesmal übergeben wir jedoch einen `monitor`, der bei jedem Auslösen des Ereignisses [`downloadprogress`](/de/docs/Web/API/CreateMonitor/downloadprogress_event) protokolliert, wie viel Prozent des Modells heruntergeladen wurden.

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

### Sprachunterstützung prüfen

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
