---
title: Befehl `emulation.setLocaleOverride`
short-title: setLocaleOverride
slug: Web/WebDriver/Reference/BiDi/Modules/emulation/setLocaleOverride
l10n:
  sourceCommit: b21d008561e3e4873a315555275f66ba8df3dd5c
---

Der [Befehl](/de/docs/Web/WebDriver/Reference/BiDi/Modules#commands) `emulation.setLocaleOverride` aus dem Modul [`emulation`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/emulation) überschreibt die {{Glossary("locale", "Locale")}} für die angegebenen [Top-Level-Kontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#top-level_context) oder [Benutzerkontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser#user_contexts).

## Syntax

```json-nolint
/* With required parameters and `contexts` */
{
  "method": "emulation.setLocaleOverride",
  "params": {
    "contexts": [
      "5e5e96e8-5247-4f22-9b35-a4a2d841cbaa"
    ],
    "locale": "fr-FR"
  }
}

/* With required parameters and `userContexts` */
{
  "method": "emulation.setLocaleOverride",
  "params": {
    "locale": "fr-FR",
    "userContexts": [
      "a812d4d0-8c8f-4c78-9de1-3e5c5b3b3c3c"
    ]
  }
}
```

### Parameter

Das Feld `params` enthält:

- `contexts` {{optional_inline}}
  - : Ein Array mit einer oder mehreren Zeichenfolgen, die die IDs der betroffenen [Top-Level-Kontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#top-level_context) enthalten.
    Kontext-IDs werden von Befehlen wie [`browsingContext.getTree`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree) zurückgegeben.
    Dieses Feld darf nicht verwendet werden, wenn auch [`userContexts`](#usercontexts) angegeben ist. Es ist jedoch erforderlich, wenn `userContexts` nicht angegeben ist.
- `locale`
  - : Eine Zeichenfolge, die einen strukturell gültigen {{Glossary("BCP_47_language_tag", "Sprach-Tag")}} angibt, beispielsweise `fr-FR`.
    Der Wert kann `null` sein, um die Locale-Überschreibung für den angegebenen Geltungsbereich zu entfernen.
- `userContexts` {{optional_inline}}
  - : Ein Array mit einer oder mehreren Zeichenfolgen, die die IDs der betroffenen [Benutzerkontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser#user_contexts) enthalten.
    Benutzerkontext-IDs werden von Befehlen wie [`browser.createUserContext`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) oder [`browser.getUserContexts`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) zurückgegeben.
    Dieses Feld darf nicht verwendet werden, wenn auch [`contexts`](#contexts) angegeben ist. Es ist jedoch erforderlich, wenn `contexts` nicht angegeben ist.

### Rückgabewert

Das Feld `result` in der Antwort ist ein leeres Objekt (`{}`).

### Fehler

- [`invalid argument`](/de/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : Wird in einem der folgenden Fälle ausgelöst:
    - Ein erforderlicher Parameter fehlt oder ein Parameter hat einen ungültigen Typ oder Wert.
    - Sowohl `contexts` als auch `userContexts` sind angegeben.
    - Weder `contexts` noch `userContexts` ist angegeben.
    - `contexts` oder `userContexts` ist ein leeres Array.
    - Ein in `contexts` angegebener Kontext ist kein Top-Level-Kontext.
    - `locale` ist nicht `null` und kein strukturell gültiger Sprach-Tag.
- `no such frame`
  - : Es wurde kein Kontext mit einer der in `contexts` angegebenen IDs gefunden.
- `no such user context`
  - : Es wurde kein Benutzerkontext mit einer der in `userContexts` angegebenen IDs gefunden.

## Beschreibung

Mit dem Befehl `emulation.setLocaleOverride` können Sie eine Locale für die ausgewählten Top-Level-Kontexte oder Benutzerkontexte simulieren.

Der Befehl ändert die Standard-Locale, die von Internationalisierungs-APIs wie {{jsxref("Intl.DateTimeFormat")}} verwendet wird.
Er ändert auch die Spracheinstellungen, die über [`navigator.language`](/de/docs/Web/API/Navigator/language) und [`navigator.languages`](/de/docs/Web/API/Navigator/languages) bereitgestellt werden.

Außerdem setzt der Befehl den Request-Header {{HTTPHeader("Accept-Language")}} auf die überschriebene Locale, sofern der Request diesen Header nicht bereits angibt.

Um eine Überschreibung zu entfernen, setzen Sie `locale` für die betroffenen Kontexte oder Benutzerkontexte auf `null`.
Wenn Sie eine Überschreibung für einen Top-Level-Kontext entfernen, gilt eine für dessen Benutzerkontext konfigurierte Überschreibung weiterhin.

## Beispiele

### Die Locale eines Tabs auf Französisch festlegen

Angenommen, Sie verfügen über eine [WebDriver-BiDi-Verbindung](/de/docs/Web/WebDriver/How_to/Create_BiDi_connection) und eine [aktive Sitzung](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/new).

Sie haben eine Webseite, die Datumsangaben mit der Standard-Locale des Browsers formatiert, und möchten überprüfen, ob sie die Datumsangaben auf Französisch anzeigt, wenn die Locale `fr-FR` ist.

Öffnen Sie zunächst mit [`browsingContext.create`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/create) einen Tab. Der Befehl gibt dessen Kontext-ID zurück.
Laden Sie dann die zu testende Seite mit [`browsingContext.navigate`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/navigate).

Senden Sie die folgende Nachricht, um die Locale des Tabs auf Französisch festzulegen:

```json
{
  "id": 1,
  "method": "emulation.setLocaleOverride",
  "params": {
    "contexts": ["5e5e96e8-5247-4f22-9b35-a4a2d841cbaa"],
    "locale": "fr-FR"
  }
}
```

Der Browser antwortet mit einem leeren `result`-Objekt:

```json
{
  "id": 1,
  "type": "success",
  "result": {}
}
```

Lösen Sie nach erfolgreicher Ausführung des Befehls die Datumsformatierung der Seite aus.
Wenn die Seite ein neues [`Intl.DateTimeFormat`](/de/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat)-Objekt erstellt, ohne eine Locale anzugeben, verwendet das Objekt die überschriebene Locale `fr-FR`.
Prüfen Sie, ob die Seite Datumsangaben gemäß französischen Formatierungsregeln anzeigt, beispielsweise „14 mars 2026“ für den 14. März 2026, wenn die Option [`dateStyle: "long"`](/de/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#datestyle) verwendet wird.

Um die Überschreibung zu entfernen, senden Sie denselben Befehl mit `locale` auf `null` und demselben `contexts`-Array.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Befehl [`emulation.setTimezoneOverride`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/emulation/setTimezoneOverride)
- Befehl [`browser.getUserContexts`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts)
- Befehl [`browsingContext.create`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/create)
- Befehl [`browsingContext.getTree`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree)
- {{jsxref("Intl.DateTimeFormat")}}
- [`Navigator.language`](/de/docs/Web/API/Navigator/language)
- [`Navigator.languages`](/de/docs/Web/API/Navigator/languages)
