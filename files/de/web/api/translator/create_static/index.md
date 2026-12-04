---
title: "Translator: statische Methode create()"
short-title: create()
slug: Web/API/Translator/create_static
l10n:
  sourceCommit: 16f8bab4eaeca1bee028133cebfb8557f138173c
---

{{APIRef("Translator and Language Detector APIs")}}{{SeeCompatTable}}{{securecontext_header}}

Die statische Methode **`create()`** der Schnittstelle [`Translator`](/de/docs/Web/API/Translator) erstellt eine neue `Translator`-Instanz, mit der Text übersetzt werden kann.

> [!NOTE]
> Die Methode `create()` erfordert eine {{Glossary("Transient_activation", "transiente Aktivierung")}}. Sie muss also als Reaktion auf eine Benutzeraktion wie einen Mausklick oder einen Tastendruck aufgerufen werden.

## Syntax

```js-nolint
Translator.create(options)
```

### Parameter

- `options`
  - : Ein Objekt, das Konfigurationsoptionen für den `Translator` angibt. Mögliche Werte sind:
    - `sourceLanguage`
      - : Ein String, der die erwartete Sprache des zu übersetzenden Eingabetexts angibt und ein gültiges {{Glossary("BCP_47_language_tag", "BCP-47-Sprachtag")}} sein sollte.
    - `targetLanguage`
      - : Ein String, der die Sprache angibt, in die der Eingabetext übersetzt wird, und ein gültiges BCP-47-Sprachtag sein sollte.
    - `monitor` {{optional_inline}}
      - : Eine Callback-Funktion mit einem [`CreateMonitor`](/de/docs/Web/API/CreateMonitor)-Argument, mit der sich der Downloadfortschritt des KI-Modells überwachen lässt.
    - `signal` {{optional_inline}}
      - : Eine [`AbortSignal`](/de/docs/Web/API/AbortSignal)-Objektinstanz, mit der ein `create()`-Vorgang über den zugehörigen [`AbortController`](/de/docs/Web/API/AbortController) abgebrochen werden kann. Die genaue Wirkung hängt davon ab, wann [`AbortController.abort()`](/de/docs/Web/API/AbortController/abort) aufgerufen wird:
        - Wenn `abort()` aufgerufen wird, bevor das `create()`-Promise abgeschlossen ist, wird der `create()`-Vorgang abgebrochen.
        - Wenn `abort()` aufgerufen wird, nachdem das `create()`-Promise erfolgreich abgeschlossen wurde, hat dies dieselbe Wirkung wie ein Aufruf von [`Translator.destroy()`](/de/docs/Web/API/Translator/destroy): Die der resultierenden `Translator`-Instanz zugewiesenen Ressourcen werden freigegeben, und alle laufenden sowie nachfolgenden Aufrufe von `Translator`-Methoden werden mit einem `AbortError` zurückgewiesen.

### Rückgabewert

Ein {{jsxref("Promise")}}, das mit einer `Translator`-Objektinstanz erfolgreich abgeschlossen wird.

### Ausnahmen

- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn das [`Document`](/de/docs/Web/API/Document) der Seite noch nicht aktiv ist.
- `NetworkError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn:
    - Das Netzwerk für den Download des KI-Modells nicht verfügbar war.
    - Der Benutzer den Download des KI-Modells abgebrochen hat.
- `NotAllowedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn:
    - Die Verwendung der Methode durch eine {{httpheader('Permissions-Policy/translator','translator')}}-{{httpheader("Permissions-Policy")}} blockiert wird.
    - Der Benutzer den Download des KI-Modells auf irgendeine Weise blockiert hat.
    - Die Methode `create()` nicht über eine {{Glossary("transient_activation", "transiente Aktivierung")}} aufgerufen wurde.
- `NotSupportedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn:
    - Die in `sourceLanguage` oder `targetLanguage` angegebenen Sprachtags ungültig sind oder nicht unterstützt werden. Dies ist der Fall, wenn `sourceLanguage` und `targetLanguage` denselben Wert haben.
    - Kein KI-Modell für die angegebene Kombination aus `sourceLanguage` und `targetLanguage` verfügbar ist.
    - Das aktuelle Gerät die API nicht ausführen kann, beispielsweise aufgrund unzureichender Hardware-Ressourcen oder unzureichenden Speicherplatzes, Beschränkungen bei der gleichzeitigen Nutzung oder einer Datenspareinstellung für eine getaktete Verbindung.
- `OperationError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Eine allgemeine Ausnahme, die ausgelöst wird, wenn die Erstellung des `Translator` aus einem anderen Grund fehlgeschlagen ist.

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

- [Verwendung der Translator- und Language-Detector-APIs](/de/docs/Web/API/Translator_and_Language_Detector_APIs/Using)
