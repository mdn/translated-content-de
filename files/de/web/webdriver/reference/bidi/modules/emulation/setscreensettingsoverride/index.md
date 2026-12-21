---
title: Befehl `emulation.setScreenSettingsOverride`
short-title: setScreenSettingsOverride
slug: Web/WebDriver/Reference/BiDi/Modules/emulation/setScreenSettingsOverride
l10n:
  sourceCommit: bd8bcce78e2226b4f2719ff5450820d421e8188d
---

Der [Befehl](/de/docs/Web/WebDriver/Reference/BiDi/Modules#commands) `emulation.setScreenSettingsOverride` des Moduls [`emulation`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/emulation) überschreibt die gesamten und verfügbaren Bildschirmabmessungen, die von der Schnittstelle [`Screen`](/de/docs/Web/API/Screen) für die angegebenen [Top-Level-Kontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#top-level_context) oder [Benutzerkontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser#user_contexts) gemeldet werden.

## Syntax

```json-nolint
/* With `contexts` */
{
  "method": "emulation.setScreenSettingsOverride",
  "params": {
    "contexts": [
      "5e5e96e8-5247-4f22-9b35-a4a2d841cbaa"
    ],
    "screenArea": {
      "height": 844,
      "width": 390
    }
  }
}

/* With `userContexts` */
{
  "method": "emulation.setScreenSettingsOverride",
  "params": {
    "screenArea": {
      "height": 844,
      "width": 390
    },
    "userContexts": [
      "a812d4d0-8c8f-4c78-9de1-3e5c5b3b3c3c"
    ]
  }
}
```

### Parameter

Das Feld `params` enthält:

- `contexts` {{optional_inline}}
  - : Ein Array aus einer oder mehreren Zeichenfolgen mit den IDs der [Top-Level-Kontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#top-level_context), für die die Überschreibung gelten soll.
    Kontext-IDs werden von Befehlen wie [`browsingContext.getTree`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree) zurückgegeben.
    Dieses Feld darf nicht verwendet werden, wenn auch [`userContexts`](#usercontexts) angegeben ist. Es ist jedoch erforderlich, wenn `userContexts` nicht angegeben ist.
- `screenArea`
  - : Ein Objekt, das die simulierten Bildschirmabmessungen angibt.
    Setzen Sie dieses Feld auf `null`, um die Überschreibung für den angegebenen Geltungsbereich aufzuheben.
    Es enthält die folgenden Felder:
    - `height`
      - : Eine nicht negative Ganzzahl, die die Bildschirmhöhe in {{Glossary("CSS_pixel", "CSS-Pixeln")}} angibt.
    - `width`
      - : Eine nicht negative Ganzzahl, die die Bildschirmbreite in CSS-Pixeln angibt.
- `userContexts` {{optional_inline}}
  - : Ein Array aus einer oder mehreren Zeichenfolgen mit den IDs der [Benutzerkontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser#user_contexts), für die die Überschreibung gelten soll.
    Benutzerkontext-IDs werden von Befehlen wie [`browser.createUserContext`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) oder [`browser.getUserContexts`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) zurückgegeben.
    Dieses Feld darf nicht verwendet werden, wenn auch [`contexts`](#contexts) angegeben ist. Es ist jedoch erforderlich, wenn `contexts` nicht angegeben ist.

### Rückgabewert

Das Feld `result` in der Antwort ist ein leeres Objekt (`{}`).

### Fehler

- [`invalid argument`](/de/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : Wird in einem der folgenden Fälle ausgelöst:
    - Ein erforderlicher Parameter fehlt, oder ein Parameter hat einen ungültigen Typ oder Wert.
    - Sowohl `contexts` als auch `userContexts` sind angegeben.
    - `contexts` oder `userContexts` ist ein leeres Array.
    - Ein in `contexts` angegebener Kontext ist kein Top-Level-Kontext.
    - Weder `contexts` noch `userContexts` ist angegeben.
- `no such frame`
  - : Es wurde kein Kontext mit einer in `contexts` angegebenen ID gefunden.
- `no such user context`
  - : Es wurde kein Benutzerkontext mit einer in `userContexts` angegebenen ID gefunden.

## Beschreibung

Der Befehl `emulation.setScreenSettingsOverride` legt dieselben Abmessungen für die gesamte Bildschirmfläche ([`screen.width`](/de/docs/Web/API/Screen/width) und [`screen.height`](/de/docs/Web/API/Screen/height)) und die verfügbare Bildschirmfläche ([`screen.availWidth`](/de/docs/Web/API/Screen/availWidth) und [`screen.availHeight`](/de/docs/Web/API/Screen/availHeight)) fest.
Verwenden Sie [`browsingContext.setViewport`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/setViewport), um die Größe des Viewports festzulegen.

Eine für einen Benutzerkontext festgelegte Überschreibung gilt für dessen geöffnete Tabs, sofern diese keine eigene Überschreibung haben.
Tabs, die später in diesem Benutzerkontext geöffnet werden, übernehmen die Überschreibung ebenfalls.
Wenn Sie die Überschreibung eines Tabs entfernen, verwendet der Tab die Überschreibung seines Benutzerkontexts, sofern eine festgelegt ist.

## Beispiele

### Bildschirmabmessungen für ein Smartphone überschreiben

Angenommen, Sie haben eine [WebDriver-BiDi-Verbindung](/de/docs/Web/WebDriver/How_to/Create_BiDi_connection) und eine [aktive Sitzung](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/new).

Sie möchten überprüfen, welche Bildschirmabmessungen einer Seite für ein im Querformat gehaltenes Smartphone gemeldet werden.
Öffnen Sie mit [`browsingContext.create`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/create) einen Tab. Der Befehl gibt dessen Kontext-ID im Feld `context` zurück.

Senden Sie die folgende Nachricht, um die Bildschirmbreite auf 844 CSS-Pixel und die Höhe auf 390 CSS-Pixel festzulegen.

```json
{
  "id": 5,
  "method": "emulation.setScreenSettingsOverride",
  "params": {
    "contexts": ["5e5e96e8-5247-4f22-9b35-a4a2d841cbaa"],
    "screenArea": {
      "height": 390,
      "width": 844
    }
  }
}
```

Der Browser antwortet mit einem leeren `result`-Objekt.

```json
{
  "type": "success",
  "id": 5,
  "result": {}
}
```

Nachdem der Befehl erfolgreich ausgeführt wurde, verwenden Sie [`script.evaluate`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/script/evaluate) im Tab, um [`screen.width`](/de/docs/Web/API/Screen/width), [`screen.height`](/de/docs/Web/API/Screen/height), [`screen.availWidth`](/de/docs/Web/API/Screen/availWidth) und [`screen.availHeight`](/de/docs/Web/API/Screen/availHeight) auszulesen.
Überprüfen Sie, ob beide Eigenschaften für die Breite `844` und beide Eigenschaften für die Höhe `390` melden.

Um die Überschreibung aufzuheben, senden Sie den Befehl erneut mit [`screenArea`](#screenarea) auf `null` gesetzt und demselben [`contexts`](#contexts)-Array.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Befehl [`browsingContext.setViewport`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/setViewport)
- Befehl [`emulation.setScreenOrientationOverride`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/emulation/setScreenOrientationOverride)
- Befehl [`emulation.setViewportMetaOverride`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/emulation/setViewportMetaOverride)
