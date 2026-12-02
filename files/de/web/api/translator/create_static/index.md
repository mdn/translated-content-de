---
title: "Translator: Statische Methode create()"
short-title: create()
slug: Web/API/Translator/create_static
l10n:
  sourceCommit: c189a5cf28a333cc9305a863b513e9ea3f9f4e23
---

{{APIRef("Translator and Language Detector APIs")}}{{SeeCompatTable}}{{securecontext_header}}

Die statische Methode **`create()`** des [`Translator`](/de/docs/Web/API/Translator)-Interfaces erstellt eine neue `Translator`-Instanz, mit der Text übersetzt werden kann.

> [!NOTE]
> Die Methode `create()` erfordert eine {{Glossary("Transient_activation", "transiente Aktivierung")}}. Sie muss also als Reaktion auf eine Benutzeraktion wie einen Mausklick oder einen Tastendruck aufgerufen werden.

## Syntax

```js-nolint
Translator.create(options)
```

### Parameter

- `options`
  - : Ein Objekt, das Konfigurationsoptionen für den `Translator` angibt. Mögliche Eigenschaften sind:
    - `sourceLanguage`
      - : Ein String, der die erwartete Sprache des zu übersetzenden Eingabetexts angibt. Er muss ein gültiges {{Glossary("BCP_47_language_tag", "BCP-47-Sprach-Tag")}} sein.
    - `targetLanguage`
      - : Ein String, der die Sprache angibt, in die der Eingabetext übersetzt werden soll. Er muss ein gültiges BCP-47-Sprach-Tag sein.
    - `monitor` {{optional_inline}}
      - : Eine Callback-Funktion mit einem [`CreateMonitor`](/de/docs/Web/API/CreateMonitor)-Argument, mit der sich der Downloadfortschritt des KI-Modells überwachen lässt.
    - `signal` {{optional_inline}}
      - : Eine [`AbortSignal`](/de/docs/Web/API/AbortSignal)-Objektinstanz, mit der sich eine `create()`-Operation über den zugehörigen [`AbortController`](/de/docs/Web/API/AbortController) abbrechen lässt. Die genaue Wirkung hängt davon ab, wann [`AbortController.abort()`](/de/docs/Web/API/AbortController/abort) aufgerufen wird:
        - Wenn `abort()` aufgerufen wird, bevor das `create()`-Promise erfüllt wird, wird die `create()`-Operation abgebrochen.
        - Wenn `abort()` aufgerufen wird, nachdem das `create()`-Promise erfüllt wurde, hat dies dieselbe Wirkung wie ein Aufruf von [`Translator.destroy()`](/de/docs/Web/API/Translator/destroy): Die der resultierenden `Translator`-Instanz zugewiesenen Ressourcen werden freigegeben, und alle laufenden und nachfolgenden Aufrufe von `Translator`-Methoden werden mit einem `AbortError` abgewiesen.

### Rückgabewert

Ein {{jsxref("Promise")}}, das mit einer `Translator`-Objektinstanz erfüllt wird.

### Ausnahmen

- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn das [`Document`](/de/docs/Web/API/Document) der Seite noch nicht aktiv ist.
- `NetworkError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn:
    - Das Netzwerk zum Herunterladen des KI-Modells nicht verfügbar war.
    - Der Benutzer den Download des KI-Modells abgebrochen hat.
- `NotAllowedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn:
    - Die Verwendung der Methode durch eine {{httpheader('Permissions-Policy/translator','translator')}}-{{httpheader("Permissions-Policy")}} blockiert wird.
    - Der Benutzer den Download des KI-Modells auf irgendeine Weise blockiert hat.
    - Die Methode `create()` nicht über eine {{Glossary("transient_activation", "transiente Aktivierung")}} aufgerufen wurde.
- `NotSupportedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn:
    - Die in `sourceLanguage` oder `targetLanguage` angegebenen Sprach-Tags ungültig sind oder nicht unterstützt werden. Dies ist auch der Fall, wenn `sourceLanguage` und `targetLanguage` identisch sind.
    - Kein KI-Modell verfügbar ist, das die angegebene Kombination aus `sourceLanguage` und `targetLanguage` unterstützt.
    - Das aktuelle Gerät die API nicht ausführen kann, beispielsweise aufgrund unzureichender Hardwareressourcen oder unzureichenden Speicherplatzes oder aufgrund von Beschränkungen bei der gleichzeitigen Nutzung oder den Netzwerkbedingungen.
- `OperationError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Allgemeine Ausnahme, die ausgelöst wird, wenn die Erstellung des `Translator` aus einem anderen Grund fehlschlägt.

## Beispiele

### Grundlegende Erstellung eines `Translator`

```js
const translator = await Translator.create({
  sourceLanguage: "en",
  targetLanguage: "ja",
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Verwendung der Translator- und Language Detector-APIs](/de/docs/Web/API/Translator_and_Language_Detector_APIs/Using)
