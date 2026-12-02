---
title: "LanguageDetector: Statische Methode create()"
short-title: create()
slug: Web/API/LanguageDetector/create_static
l10n:
  sourceCommit: c189a5cf28a333cc9305a863b513e9ea3f9f4e23
---

{{APIRef("Translator and Language Detector APIs")}}{{SeeCompatTable}}{{securecontext_header}}

Die statische Methode **`create()`** des Interfaces [`LanguageDetector`](/de/docs/Web/API/LanguageDetector) erstellt eine neue `LanguageDetector`-Instanz zur Erkennung von Sprachen.

> [!NOTE]
> Die Methode `create()` erfordert eine {{Glossary("Transient_activation", "transiente Aktivierung")}}. Das heißt, sie muss als Reaktion auf eine Benutzeraktion wie einen Mausklick oder einen Tastendruck aufgerufen werden.

## Syntax

```js-nolint
LanguageDetector.create(options)
```

### Parameter

- `options`
  - : Ein Objekt, das Konfigurationsoptionen für `LanguageDetector` angibt. Mögliche Werte sind:
    - `expectedInputLanguages`
      - : Ein Array von Strings, das die erwarteten Sprachen des Eingabetexts angibt und dazu beiträgt, die Genauigkeit der Spracherkennung zu verbessern. Die Strings müssen gültige {{Glossary("BCP_47_language_tag", "BCP-47-Sprachtags")}} sein. Der Standardwert ist `["en"]`.
    - `monitor` {{optional_inline}}
      - : Eine Callback-Funktion mit einem [`CreateMonitor`](/de/docs/Web/API/CreateMonitor)-Argument, mit der sich der Downloadfortschritt des KI-Modells überwachen lässt.
    - `signal` {{optional_inline}}
      - : Eine [`AbortSignal`](/de/docs/Web/API/AbortSignal)-Objektinstanz, mit der eine `create()`-Operation über den zugehörigen [`AbortController`](/de/docs/Web/API/AbortController) abgebrochen werden kann. Die genaue Wirkung hängt davon ab, wann [`AbortController.abort()`](/de/docs/Web/API/AbortController/abort) aufgerufen wird:
        - Wenn `abort()` aufgerufen wird, bevor das `create()`-Promise abgeschlossen ist, wird die `create()`-Operation abgebrochen.
        - Wenn `abort()` aufgerufen wird, nachdem das `create()`-Promise erfolgreich abgeschlossen ist, hat dies dieselbe Wirkung wie ein Aufruf von [`LanguageDetector.destroy()`](/de/docs/Web/API/LanguageDetector/destroy): Die der resultierenden `LanguageDetector`-Instanz zugewiesenen Ressourcen werden freigegeben, und alle laufenden sowie nachfolgenden Methodenaufrufe von `LanguageDetector` werden mit einem `AbortError` zurückgewiesen.

### Rückgabewert

Ein {{jsxref("Promise")}}, das mit einer `LanguageDetector`-Objektinstanz erfolgreich abgeschlossen wird.

### Ausnahmen

- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn das [`Document`](/de/docs/Web/API/Document) der Seite noch nicht aktiv ist.
- `NetworkError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn:
    - Das Netzwerk für den Download des KI-Modells nicht verfügbar war.
    - Der Benutzer den Download des KI-Modells abgebrochen hat.
- `NotAllowedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn:
    - Die Verwendung der Methode durch eine {{httpheader('Permissions-Policy/language-detector','language-detector')}}-{{httpheader("Permissions-Policy")}} blockiert wird.
    - Der Benutzer den Download des KI-Modells auf irgendeine Weise blockiert hat.
    - Die Methode `create()` nicht über eine {{Glossary("transient_activation", "transiente Aktivierung")}} aufgerufen wurde.
- `NotSupportedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn:
    - Die in `expectedInputLanguages` angegebenen Sprachtags ungültig sind oder nicht unterstützt werden.
    - Kein KI-Modell verfügbar ist, das die angegebenen `expectedInputLanguages` unterstützt.
    - Das aktuelle Gerät die API nicht ausführen kann, beispielsweise aufgrund unzureichender Hardwareressourcen oder unzureichenden Speicherplatzes oder wegen Beschränkungen bei der gleichzeitigen Nutzung oder aufgrund der Netzwerkbedingungen.
- `OperationError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Eine allgemeine Ausnahme, die ausgelöst wird, wenn die Erstellung von `LanguageDetector` aus einem anderen Grund fehlgeschlagen ist.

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

- [Verwendung der Translator- und Language-Detector-APIs](/de/docs/Web/API/Translator_and_Language_Detector_APIs/Using)
