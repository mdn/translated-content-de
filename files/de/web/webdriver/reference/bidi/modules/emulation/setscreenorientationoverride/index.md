---
title: Befehl `emulation.setScreenOrientationOverride`
short-title: setScreenOrientationOverride
slug: Web/WebDriver/Reference/BiDi/Modules/emulation/setScreenOrientationOverride
l10n:
  sourceCommit: bd8bcce78e2226b4f2719ff5450820d421e8188d
---

Der [Befehl](/de/docs/Web/WebDriver/Reference/BiDi/Modules#commands) `emulation.setScreenOrientationOverride` des Moduls [`emulation`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/emulation) überschreibt die von der [Screen Orientation API](/de/docs/Web/API/Screen_Orientation_API) gemeldete Bildschirmausrichtung für die angegebenen [Top-Level-Kontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#top-level_context) oder [Benutzerkontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser#user_contexts).

## Syntax

```json-nolint
/* With `contexts` */
{
  "method": "emulation.setScreenOrientationOverride",
  "params": {
    "contexts": [
      "5e5e96e8-5247-4f22-9b35-a4a2d841cbaa"
    ],
    "screenOrientation": {
      "natural": "portrait",
      "type": "portrait-primary"
    }
  }
}

/* With `userContexts` */
{
  "method": "emulation.setScreenOrientationOverride",
  "params": {
    "screenOrientation": {
      "natural": "portrait",
      "type": "portrait-primary"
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
- `screenOrientation`
  - : Ein Objekt, das die simulierte Bildschirmausrichtung angibt.
    Setzen Sie dieses Feld auf `null`, um die Überschreibung für den angegebenen Geltungsbereich aufzuheben.
    Es enthält die folgenden Felder:
    - `natural`
      - : Eine Zeichenfolge, die die Bildschirmausrichtung bei einem Drehwinkel von null Grad angibt.
        Sie kann einen der folgenden Werte annehmen:

        - `landscape`: Der Bildschirm ist bei einem Drehwinkel von null Grad breiter als hoch.
        - `portrait`: Der Bildschirm ist bei einem Drehwinkel von null Grad höher als breit.
    - `type`
      - : Eine Zeichenfolge, die die zu simulierende Ausrichtung angibt.
        Der Wert wird über [`ScreenOrientation.type`](/de/docs/Web/API/ScreenOrientation/type) bereitgestellt.
        Er kann einen der folgenden Werte annehmen:

        - `landscape-primary`: Dies ist die primäre Querformat-Ausrichtung.
        - `landscape-secondary`: Dies entspricht einer halben Drehung gegenüber `landscape-primary`.
        - `portrait-primary`: Dies ist die primäre Hochformat-Ausrichtung.
        - `portrait-secondary`: Dies entspricht einer halben Drehung gegenüber `portrait-primary`.
- `userContexts` {{optional_inline}}
  - : Ein Array aus einer oder mehreren Zeichenfolgen mit den IDs der [Benutzerkontexte](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser#user_contexts), für die die Überschreibung gelten soll.
    Benutzerkontext-IDs werden von Befehlen wie [`browser.createUserContext`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) oder [`browser.getUserContexts`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) zurückgegeben.
    Dieses Feld darf nicht verwendet werden, wenn auch [`contexts`](#contexts) angegeben ist. Es ist jedoch erforderlich, wenn `contexts` nicht angegeben ist.

### Rückgabewert

Das Feld `result` in der Antwort ist ein leeres Objekt (`{}`).

### Fehler

- [`invalid argument`](/de/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : Wird in einem der folgenden Fälle ausgelöst:
    - Ein erforderlicher Parameter fehlt oder ein Parameter hat einen ungültigen Typ oder Wert.
    - Sowohl `contexts` als auch `userContexts` sind angegeben.
    - `contexts` oder `userContexts` ist ein leeres Array.
    - Ein in `contexts` angegebener Kontext ist kein Top-Level-Kontext.
    - Weder `contexts` noch `userContexts` ist angegeben.
- `no such frame`
  - : Es wurde kein Kontext mit einer der in `contexts` angegebenen IDs gefunden.
- `no such user context`
  - : Es wurde kein Benutzerkontext mit einer der in `userContexts` angegebenen IDs gefunden.
- `unsupported operation`
  - : Der Browser kann die angegebene Bildschirmausrichtung nicht anwenden.

## Beschreibung

Der Befehl `emulation.setScreenOrientationOverride` simuliert die Bildschirmausrichtung, die über die Screen Orientation API bereitgestellt wird.
Setzen Sie [`natural`](#natural) auf die Ausrichtung des Geräts bei einem Drehwinkel von 0°.
Setzen Sie [`type`](#type) auf die Ausrichtung, die Sie simulieren möchten.

Die folgende Tabelle zeigt den [Bildschirmdrehwinkel](/de/docs/Web/API/ScreenOrientation/angle), gegen den Uhrzeigersinn von der natürlichen Ausrichtung aus gemessen:

| `type`                | Simulierte Ausrichtung | Winkel bei `natural` = `landscape` | Winkel bei `natural` = `portrait` |
| --------------------- | ---------------------- | ---------------------------------: | --------------------------------: |
| `landscape-primary`   | Querformat             |                                 0° |                               90° |
| `landscape-secondary` | Querformat             |                               180° |                              270° |
| `portrait-primary`    | Hochformat             |                                90° |                                0° |
| `portrait-secondary`  | Hochformat             |                               270° |                              180° |

Um ein aufrechtes Smartphone zu simulieren, das seitlich gedreht wird, setzen Sie `natural` auf `portrait` und `type` auf `landscape-primary`.
Um zu simulieren, dass dasselbe Smartphone in die andere Richtung seitlich gedreht wird, verwenden Sie `landscape-secondary`.

Eine für einen Benutzerkontext festgelegte Ausrichtungsüberschreibung gilt für dessen geöffnete Tabs, sofern diese keine eigene Überschreibung haben.
Tabs, die später in diesem Benutzerkontext geöffnet werden, übernehmen die Überschreibung ebenfalls.
Wenn Sie die Überschreibung eines Tabs aufheben, verwendet der Tab die Überschreibung seines Benutzerkontexts, sofern eine festgelegt ist.

## Beispiele

### Bildschirmausrichtung für ein Smartphone überschreiben

Voraussetzung ist eine [WebDriver-BiDi-Verbindung](/de/docs/Web/WebDriver/How_to/Create_BiDi_connection) und eine [aktive Sitzung](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/new).

Angenommen, Sie möchten überprüfen, welche Bildschirmausrichtung einer Seite für ein im Querformat gehaltenes Smartphone gemeldet wird.
Öffnen Sie mit [`browsingContext.create`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/create) einen Tab. Der Befehl gibt dessen Kontext-ID im Feld `context` zurück.

Senden Sie die folgende Nachricht, um die Bildschirmausrichtung für ein Smartphone mit der natürlichen Ausrichtung `portrait` auf `landscape-primary` zu setzen.

```json
{
  "id": 8,
  "method": "emulation.setScreenOrientationOverride",
  "params": {
    "contexts": ["5e5e96e8-5247-4f22-9b35-a4a2d841cbaa"],
    "screenOrientation": {
      "natural": "portrait",
      "type": "landscape-primary"
    }
  }
}
```

Der Browser antwortet mit einem leeren `result`-Objekt.

```json
{
  "type": "success",
  "id": 8,
  "result": {}
}
```

Nachdem der Befehl erfolgreich ausgeführt wurde, lesen Sie im Tab mit [`script.evaluate`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/script/evaluate) die Werte von [`screen.orientation.type`](/de/docs/Web/API/ScreenOrientation/type) und [`screen.orientation.angle`](/de/docs/Web/API/ScreenOrientation/angle) aus.
Überprüfen Sie, ob der Typ `landscape-primary` und der Winkel 90° beträgt.

Um die Überschreibung aufzuheben, senden Sie den Befehl erneut mit demselben [`contexts`](#contexts)-Array und setzen Sie [`screenOrientation`](#screenorientation) auf `null`.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Befehl [`emulation.setScreenSettingsOverride`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/emulation/setScreenSettingsOverride)
- Befehl [`emulation.setViewportMetaOverride`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/emulation/setViewportMetaOverride)
- [Screen Orientation API](/de/docs/Web/API/Screen_Orientation_API)
