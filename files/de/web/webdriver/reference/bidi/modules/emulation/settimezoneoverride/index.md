---
title: Befehl `emulation.setTimezoneOverride`
short-title: setTimezoneOverride
slug: Web/WebDriver/Reference/BiDi/Modules/emulation/setTimezoneOverride
l10n:
  sourceCommit: b21d008561e3e4873a315555275f66ba8df3dd5c
---

Der [Befehl](/de/docs/Web/WebDriver/Reference/BiDi/Modules#commands) `emulation.setTimezoneOverride` des Moduls [`emulation`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/emulation) überschreibt die Zeitzone für die angegebenen [Top-Level-Kontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#top-level_context) oder [Benutzerkontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser#user_contexts).

## Syntax

```json-nolint
/* With required parameters and `contexts` */
{
  "method": "emulation.setTimezoneOverride",
  "params": {
    "contexts": [
      "5e5e96e8-5247-4f22-9b35-a4a2d841cbaa"
    ],
    "timezone": "Asia/Tokyo"
  }
}

/* With required parameters and `userContexts` */
{
  "method": "emulation.setTimezoneOverride",
  "params": {
    "timezone": "Asia/Tokyo",
    "userContexts": [
      "a812d4d0-8c8f-4c78-9de1-3e5c5b3b3c3c"
    ]
  }
}
```

### Parameter

Das Feld `params` enthält:

- `contexts` {{optional_inline}}
  - : Ein Array aus einer oder mehreren Zeichenfolgen mit den IDs der [Top-Level-Kontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#top-level_context), auf die sich der Befehl auswirken soll.
    Kontext-IDs werden von Befehlen wie [`browsingContext.getTree`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree) zurückgegeben.
    Dieses Feld darf nicht verwendet werden, wenn auch [`userContexts`](#usercontexts) angegeben ist. Es ist jedoch erforderlich, wenn `userContexts` nicht angegeben ist.
- `timezone`
  - : Eine Zeichenfolge, die einen verfügbaren [benannten Zeitzonenbezeichner oder eine Zeichenfolge für einen Zeitzonen-Offset](/de/docs/Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime#time_zones_and_offsets) angibt, beispielsweise `Asia/Tokyo` oder `+09:00`.
    Der Wert kann `null` sein, um die Zeitzonenüberschreibung für den angegebenen Geltungsbereich zu entfernen.
- `userContexts` {{optional_inline}}
  - : Ein Array aus einer oder mehreren Zeichenfolgen mit den IDs der [Benutzerkontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser#user_contexts), auf die sich der Befehl auswirken soll.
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
    - `timezone` ist nicht `null` und weder eine gültige Zeichenfolge für einen Zeitzonen-Offset noch ein verfügbarer benannter Zeitzonenbezeichner.
- `no such frame`
  - : Es wurde kein Kontext mit einer in `contexts` angegebenen ID gefunden.
- `no such user context`
  - : Es wurde kein Benutzerkontext mit einer in `userContexts` angegebenen ID gefunden.

## Beschreibung

Mit dem Befehl `emulation.setTimezoneOverride` können Sie eine Zeitzone für die ausgewählten Top-Level-Kontexte oder Benutzerkontexte simulieren.

Der Befehl ändert die Standardzeitzone, die von Datums- und Zeit-APIs wie {{jsxref("Intl.DateTimeFormat")}} verwendet wird.
Er ändert auch die lokale Zeitzone, die von {{jsxref("Date")}}-Methoden wie {{jsxref("Date.prototype.getHours()", "getHours()")}} und {{jsxref("Date.prototype.getTimezoneOffset()", "getTimezoneOffset()")}} verwendet wird.

Um eine Überschreibung zu entfernen, setzen Sie `timezone` für die betroffenen Kontexte oder Benutzerkontexte auf `null`.
Wenn Sie die Überschreibung für einen Top-Level-Kontext entfernen, gilt eine für dessen Benutzerkontext konfigurierte Überschreibung weiterhin.

## Beispiele

### Die Zeitzone eines Tabs mit Asia/Tokyo überschreiben

Vorausgesetzt, Sie verfügen über eine [WebDriver-BiDi-Verbindung](/de/docs/Web/WebDriver/How_to/Create_BiDi_connection) und eine [aktive Sitzung](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/new).

Angenommen, Sie haben eine Webseite, die Ereigniszeiten in der Standardzeitzone des Browsers anzeigt. Sie möchten überprüfen, ob sie die Zeiten in der Zeitzone von Tokio anzeigt, wenn die Überschreibung `Asia/Tokyo` lautet.

Öffnen Sie zunächst mit [`browsingContext.create`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/create) einen Tab. Der Befehl gibt dessen Kontext-ID zurück.
Laden Sie anschließend mit [`browsingContext.navigate`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/navigate) die zu testende Seite.

Senden Sie die folgende Nachricht, um die Zeitzone des Tabs auf `Asia/Tokyo` zu setzen:

```json
{
  "id": 1,
  "method": "emulation.setTimezoneOverride",
  "params": {
    "contexts": ["5e5e96e8-5247-4f22-9b35-a4a2d841cbaa"],
    "timezone": "Asia/Tokyo"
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

Nachdem der Befehl erfolgreich ausgeführt wurde, lösen Sie die Formatierung von Datum und Uhrzeit auf der Seite aus.
Wenn die Seite ein neues [`Intl.DateTimeFormat`](/de/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat)-Objekt erstellt, ohne eine [`timeZone`](/de/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#timezone)-Option anzugeben, verwendet das Objekt die überschriebene Zeitzone `Asia/Tokyo`.
Prüfen Sie, ob die Seite Ereigniszeiten in der Zeitzone von Tokio anzeigt, beispielsweise 18:00 Uhr für ein Ereignis um 09:00 Uhr UTC.

Um die Überschreibung zu entfernen, senden Sie denselben Befehl mit demselben `contexts`-Array und setzen Sie `timezone` auf `null`.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Befehl [`emulation.setLocaleOverride`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/emulation/setLocaleOverride)
- Befehl [`browser.getUserContexts`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts)
- Befehl [`browsingContext.create`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/create)
- Befehl [`browsingContext.getTree`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree)
- {{jsxref("Intl.DateTimeFormat")}}
- {{jsxref("Date")}}
- [Zeitzonen und Offsets](/de/docs/Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime#time_zones_and_offsets)
