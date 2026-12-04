---
title: "Translator: Statische Methode availability()"
short-title: availability()
slug: Web/API/Translator/availability_static
l10n:
  sourceCommit: 16f8bab4eaeca1bee028133cebfb8557f138173c
---

{{APIRef("Translator and Language Detector APIs")}}{{SeeCompatTable}}{{securecontext_header}}

Die statische Methode **`availability()`** des Interfaces [`Translator`](/de/docs/Web/API/Translator) gibt einen Aufzählungswert zurück, der angibt, ob das KI-Modell für die angegebene `Translator`-Konfiguration verfügbar ist.

## Syntax

```js-nolint
Translator.availability(options)
```

### Parameter

- `options`
  - : Ein Objekt, das Konfigurationsoptionen für den `Translator` angibt. Mögliche Optionen sind:
    - `sourceLanguage`
      - : Eine Zeichenfolge, die die Sprache des zu übersetzenden Eingabetexts angibt. Sie sollte ein gültiges {{Glossary("BCP_47_language_tag", "BCP-47-Sprachtag")}} sein.
    - `targetLanguage`
      - : Eine Zeichenfolge, die die Sprache angibt, in die der Eingabetext übersetzt werden soll. Sie sollte ein gültiges BCP-47-Sprachtag sein.

### Rückgabewert

Ein {{jsxref("Promise")}}, das mit einem Aufzählungswert erfüllt wird, der angibt, ob die angegebene `Translator`-Konfiguration unterstützt wird oder künftig unterstützt werden kann. Wenn sich dies nicht feststellen lässt, wird es mit `null` erfüllt.

Mögliche Werte sind:

- `available`
  - : Der Browser unterstützt die angegebene Konfiguration und sie kann sofort verwendet werden.
- `downloadable`
  - : Der Browser unterstützt die angegebene Konfiguration, muss aber zuerst ein KI-Modell oder zusätzliche Daten zur Feinabstimmung des Modells herunterladen.
- `downloading`
  - : Der Browser unterstützt die angegebene Konfiguration, muss aber einen laufenden Download abschließen, bevor er fortfahren kann.
- `unavailable`
  - : Der Browser unterstützt die angegebene Konfiguration nicht. Dieser Wert wird auch zurückgegeben, wenn:
    - die angegebenen Werte für `sourceLanguage` und `targetLanguage` identisch sind.
    - die Translator API durch eine {{httpheader('Permissions-Policy/translator','translator')}}-{{httpheader("Permissions-Policy")}} blockiert wird.
    - das aktuelle Gerät die API nicht ausführen kann, beispielsweise wegen unzureichender Hardwareressourcen oder zu wenig Speicherplatz, Beschränkungen bei der gleichzeitigen Nutzung oder einer Datenspareinstellung bei einer getakteten Verbindung.

### Ausnahmen

- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn das [`Document`](/de/docs/Web/API/Document) der Seite noch nicht aktiv ist.
- `OperationError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn die Initialisierung des KI-Modells aus irgendeinem Grund fehlgeschlagen ist.
- `UnknownError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der Aufruf von `availability()` aus einem anderen Grund fehlgeschlagen ist oder aus einem Grund, den der User Agent nicht offenlegen wollte.

## Beispiele

### Grundlegende Verwendung von `availability()`

Im folgenden Beispiel prüfen wir zunächst mit der Methode `availability()`, ob das Modell für die Übersetzung zwischen zwei Sprachen verfügbar ist:

- Wenn sie `unavailable` zurückgibt, geben wir eine entsprechende Fehlermeldung in der Konsole aus.
- Wenn sie `available` zurückgibt, erstellen wir mit der Methode [`create()`](/de/docs/Web/API/Translator/create_static) einen Translator und übergeben ihr die Ausgangs- und Zielsprache. Das erforderliche KI-Modell ist verfügbar, sodass wir es sofort verwenden können.
- Wenn sie einen anderen Wert zurückgibt (also `downloadable` oder `downloading`), rufen wir dieselbe Methode `create()` auf. Diesmal übergeben wir jedoch einen `monitor`, der bei jedem Auslösen des Ereignisses [`downloadprogress`](/de/docs/Web/API/CreateMonitor/downloadprogress_event) den Prozentsatz des bereits heruntergeladenen Modells protokolliert.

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

### Sprachunterstützung ermitteln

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
