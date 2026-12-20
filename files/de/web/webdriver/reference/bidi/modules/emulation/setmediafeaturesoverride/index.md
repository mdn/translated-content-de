---
title: Befehl `emulation.setMediaFeaturesOverride`
short-title: setMediaFeaturesOverride
slug: Web/WebDriver/Reference/BiDi/Modules/emulation/setMediaFeaturesOverride
l10n:
  sourceCommit: 1423d75af3a0c074689bcc2fc39b48650f7ae7c4
---

Der [Befehl](/de/docs/Web/WebDriver/Reference/BiDi/Modules#commands) `emulation.setMediaFeaturesOverride` des Moduls [`emulation`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/emulation) überschreibt die Werte von CSS-[Medienmerkmalen](/de/docs/Web/CSS/Reference/At-rules/@media#media_features) für die angegebenen [Top-Level-Kontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#top-level_context) oder [Benutzerkontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser#user_contexts) oder für die gesamte Sitzung.

## Syntax

```json-nolint
/* With required parameters */
{
  "method": "emulation.setMediaFeaturesOverride",
  "params": {
    "features": {
      "prefers-color-scheme": "dark"
    }
  }
}

/* With required parameters and `contexts` */
{
  "method": "emulation.setMediaFeaturesOverride",
  "params": {
    "contexts": ["5e5e96e8-5247-4f22-9b35-a4a2d841cbaa"],
    "features": {
      "prefers-color-scheme": "dark"
    }
  }
}

/* With required parameters and `userContexts` */
{
  "method": "emulation.setMediaFeaturesOverride",
  "params": {
    "features": {
      "prefers-color-scheme": "light"
    },
    "userContexts": ["a812d4d0-8c8f-4c78-9de1-3e5c5b3b3c3c"]
  }
}
```

### Parameter

Das Feld `params` enthält:

- `contexts` {{optional_inline}}
  - : Ein Array aus einer oder mehreren Zeichenfolgen mit den IDs der [Top-Level-Kontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#top-level_context), für die die Überschreibung gelten soll.
    Kontext-IDs werden von Befehlen wie [`browsingContext.getTree`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree) zurückgegeben.
    Dieses Feld kann nicht verwendet werden, wenn auch [`userContexts`](#usercontexts) angegeben ist.
- `features`
  - : Ein Objekt, das die anzuwendenden Überschreibungen für CSS-Medienmerkmale angibt.
    Diese Überschreibungen ersetzen alle vorhandenen Überschreibungen für Medienmerkmale im angegebenen Geltungsbereich.

    Um die Überschreibung für ein einzelnes Medienmerkmal aufzuheben, setzen Sie dessen Wert auf `null` und geben Sie alle Überschreibungen an, die Sie beibehalten möchten.
    Setzen Sie `features` auf `null`, um alle Überschreibungen für Medienmerkmale in diesem Geltungsbereich aufzuheben.

    Die Unterstützung einzelner Medienmerkmale variiert je nach Browser.
    Das Objekt kann die folgenden Felder enthalten:
    - `prefers-color-scheme` {{optional_inline}}
      - : Eine Zeichenfolge, die die simulierte {{cssxref("@media/prefers-color-scheme", "Farbschema-Präferenz")}} angibt, oder `null`, um die Überschreibung für dieses Medienmerkmal aufzuheben.
        Die Zeichenfolge kann `"dark"` oder `"light"` sein.
- `userContexts` {{optional_inline}}
  - : Ein Array aus einer oder mehreren Zeichenfolgen mit den IDs der [Benutzerkontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser#user_contexts), für die die Überschreibung gelten soll.
    Benutzerkontext-IDs werden von Befehlen wie [`browser.createUserContext`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) oder [`browser.getUserContexts`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) zurückgegeben.
    Dieses Feld kann nicht verwendet werden, wenn auch [`contexts`](#contexts) angegeben ist.

Wenn weder `contexts` noch `userContexts` angegeben ist, gilt der Befehl für die gesamte Sitzung.

### Rückgabewert

Das Feld `result` in der Antwort ist ein leeres Objekt (`{}`).

### Fehler

- [`invalid argument`](/de/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : Wird in einem der folgenden Fälle ausgelöst:
    - Ein erforderlicher Parameter fehlt oder ein Parameter hat einen ungültigen Typ oder Wert.
    - Sowohl [`contexts`](#contexts) als auch [`userContexts`](#usercontexts) sind angegeben.
    - `contexts` oder `userContexts` ist ein leeres Array.
    - Ein in `contexts` angegebener Kontext ist ein iframe oder ein anderer verschachtelter Kontext.
- `no such frame`
  - : Es wurde kein Kontext mit einer in `contexts` angegebenen ID gefunden.
- `no such user context`
  - : Es wurde kein Benutzerkontext mit einer in `userContexts` angegebenen ID gefunden.
- `unsupported operation`
  - : Der Browser unterstützt die Überschreibung mindestens eines der in [`features`](#features) angegebenen Medienmerkmale nicht.

## Beschreibung

Verwenden Sie den Befehl `emulation.setMediaFeaturesOverride`, um zu testen, wie eine Seite auf einen anderen Wert eines Medienmerkmals reagiert, etwa auf eine Präferenz für ein dunkles Farbschema.

Eine Überschreibung für einen Top-Level-Kontext hat Vorrang vor einer Überschreibung für dessen Benutzerkontext.
Eine Überschreibung für einen Benutzerkontext hat Vorrang vor einer sitzungsweiten Überschreibung.

Wenn Sie eine Überschreibung festlegen oder aufheben, wertet der Browser die {{Glossary("media_query", "Medienabfragen")}} in den betroffenen Dokumenten, einschließlich der Dokumente in iframes, erneut aus, ohne die Seite neu zu laden.

## Beispiele

### Eine Überschreibung für ein dunkles Farbschema anwenden und aufheben

Angenommen, Sie haben eine [WebDriver-BiDi-Verbindung](/de/docs/Web/WebDriver/How_to/Create_BiDi_connection) und eine [aktive Sitzung](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/new).

Sie möchten prüfen, ob ein Tab die {{cssxref("@media/prefers-color-scheme", "Medienabfrage für ein dunkles Farbschema")}} erfüllt, wenn Sie eine Farbschema-Überschreibung anwenden.
Öffnen Sie mit [`browsingContext.create`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/create) einen Tab. Der Befehl gibt dessen Kontext-ID im Feld `context` zurück.

Verwenden Sie vor dem Anwenden der Überschreibung [`script.evaluate`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/script/evaluate), um im Tab `matchMedia("(prefers-color-scheme: dark)").matches` auszuwerten.
Wenn der Tab derzeit ein helles Farbschema bevorzugt, gibt der Ausdruck `false` zurück.

Senden Sie die folgende Nachricht mit der von `browsingContext.create` zurückgegebenen Kontext-ID, um im Tab eine Präferenz für ein dunkles Farbschema zu simulieren.

```json
{
  "id": 3,
  "method": "emulation.setMediaFeaturesOverride",
  "params": {
    "contexts": ["5e5e96e8-5247-4f22-9b35-a4a2d841cbaa"],
    "features": {
      "prefers-color-scheme": "dark"
    }
  }
}
```

Der Browser antwortet mit einem leeren `result`-Objekt:

```json
{
  "id": 3,
  "type": "success",
  "result": {}
}
```

Werten Sie nach erfolgreicher Ausführung des Befehls denselben Ausdruck erneut aus und prüfen Sie, ob er `true` zurückgibt.

Um die Überschreibung aufzuheben, senden Sie den Befehl erneut mit demselben [`contexts`](#contexts)-Array und auf `null` gesetztem [`features`](#features).
Werten Sie denselben Ausdruck erneut aus und prüfen Sie, ob er den Wert zurückgibt, den Sie vor dem Anwenden der Überschreibung beobachtet haben.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- CSS-Medienmerkmal {{cssxref("@media/prefers-color-scheme", "prefers-color-scheme")}}
- Methode [`Window.matchMedia()`](/de/docs/Web/API/Window/matchMedia)
