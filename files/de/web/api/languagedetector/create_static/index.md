---
title: "LanguageDetector: Statische Methode create()"
short-title: create()
slug: Web/API/LanguageDetector/create_static
l10n:
  sourceCommit: 16f8bab4eaeca1bee028133cebfb8557f138173c
---

{{APIRef("Translator and Language Detector APIs")}}{{SeeCompatTable}}{{securecontext_header}}

Die statische Methode **`create()`** des [`LanguageDetector`](/de/docs/Web/API/LanguageDetector)-Interfaces erstellt eine neue `LanguageDetector`-Instanz zur Erkennung von Sprachen.

> [!NOTE]
> Die Methode `create()` erfordert eine {{Glossary("Transient_activation", "vorübergehende Aktivierung")}}. Sie muss also als Reaktion auf eine Benutzeraktion wie einen Mausklick oder das Drücken einer Schaltfläche aufgerufen werden.

## Syntax

```js-nolint
LanguageDetector.create(options)
```

### Parameter

- `options`
  - : Ein Objekt, das Konfigurationsoptionen für den `LanguageDetector` angibt. Mögliche Werte sind:
    - `expectedInputLanguages`
      - : Ein Array von Zeichenfolgen, das die erwarteten Sprachen des Eingabetexts angibt und so die Genauigkeit der Spracherkennung verbessert. Die Einträge müssen gültige {{Glossary("BCP_47_language_tag", "BCP-47-Sprach-Tags")}} sein. Der Standardwert ist `["en"]`.
    - `monitor` {{optional_inline}}
      - : Eine Callback-Funktion mit einem [`CreateMonitor`](/de/docs/Web/API/CreateMonitor)-Argument, mit der sich der Downloadfortschritt des KI-Modells überwachen lässt.
    - `signal` {{optional_inline}}
      - : Eine [`AbortSignal`](/de/docs/Web/API/AbortSignal)-Objektinstanz, mit der sich eine `create()`-Operation über den zugehörigen [`AbortController`](/de/docs/Web/API/AbortController) abbrechen lässt. Die genaue Wirkung hängt davon ab, wann [`AbortController.abort()`](/de/docs/Web/API/AbortController/abort) aufgerufen wird:
        - Wenn `abort()` aufgerufen wird, bevor die `create()`-Promise erfüllt wird, wird die `create()`-Operation abgebrochen.
        - Wenn `abort()` aufgerufen wird, nachdem die `create()`-Promise erfüllt wurde, hat dies dieselbe Wirkung wie ein Aufruf von [`LanguageDetector.destroy()`](/de/docs/Web/API/LanguageDetector/destroy): Die der entstandenen `LanguageDetector`-Instanz zugewiesenen Ressourcen werden freigegeben, und alle laufenden sowie nachfolgenden Aufrufe von `LanguageDetector`-Methoden werden mit einem `AbortError` zurückgewiesen.

### Rückgabewert

Eine {{jsxref("Promise")}}, die mit einer `LanguageDetector`-Objektinstanz erfüllt wird.

### Ausnahmen

- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn das [`Document`](/de/docs/Web/API/Document) der Seite noch nicht aktiv ist.
- `NetworkError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn:
    - Das Netzwerk zum Herunterladen des KI-Modells nicht verfügbar war.
    - Der Benutzer den Download des KI-Modells abgebrochen hat.
- `NotAllowedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn:
    - Die Verwendung der Methode durch eine {{httpheader('Permissions-Policy/language-detector','language-detector')}}-{{httpheader("Permissions-Policy")}} blockiert wird.
    - Der Benutzer den Download des KI-Modells auf irgendeine Weise blockiert hat.
    - Die Methode `create()` nicht über eine {{Glossary("transient_activation", "vorübergehende Aktivierung")}} aufgerufen wurde.
- `NotSupportedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn:
    - Die in `expectedInputLanguages` angegebenen Sprach-Tags ungültig sind oder nicht unterstützt werden.
    - Kein KI-Modell zur Unterstützung der angegebenen `expectedInputLanguages` verfügbar ist.
    - Das aktuelle Gerät die API nicht ausführen kann, beispielsweise aufgrund unzureichender Hardwareressourcen oder unzureichenden Speicherplatzes oder aufgrund von Beschränkungen bei der gleichzeitigen Nutzung.
- `OperationError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Eine allgemeine Ausnahme, die ausgelöst wird, wenn die Erstellung des `LanguageDetector` aus einem anderen Grund fehlgeschlagen ist.

## Beispiele

### Grundlegende Erstellung eines `LanguageDetector`

```js
const detector = await LanguageDetector.create({
  expectedInputLanguages: ["en-US", "zh"],
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Verwendung der Translator and Language Detector APIs](/de/docs/Web/API/Translator_and_Language_Detector_APIs/Using)
