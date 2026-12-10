---
title: "InstallResultEvent: InstallResultEvent()-Konstruktor"
short-title: InstallResultEvent()
slug: Web/API/InstallResultEvent/InstallResultEvent
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}

Der **`InstallResultEvent()`**-Konstruktor erstellt eine neue Instanz eines [`InstallResultEvent`](/de/docs/Web/API/InstallResultEvent)-Objekts.

> [!NOTE]
> Webentwickler müssen diesen Konstruktor normalerweise nicht aufrufen; der Browser erstellt diese Objekte selbst, wenn er [`installresult`](/de/docs/Web/API/HTMLInstallElement/installresult_event)-Ereignisse auslöst.

## Syntax

```js-nolint
new InstallResultEvent(type, init)
```

### Parameter

- `type`
  - : Eine Zeichenfolge mit dem Namen des Ereignisses. Dabei wird zwischen Groß- und Kleinschreibung unterschieden. Browser setzen den Wert auf `installresult`.
- `init` {{optional_inline}}
  - : Ein Objekt, das zusätzlich zu den in [`Event()`](/de/docs/Web/API/Event/Event) definierten Eigenschaften die folgenden Eigenschaften besitzt:
    - `result` {{optional_inline}}
      - : Ein Aufzählungswert, der das Ergebnis der Installation der {{Glossary("Progressive_web_apps", "progressiven Web-App (PWA)")}} angibt.

### Rückgabewert

Ein neues [`InstallResultEvent`](/de/docs/Web/API/InstallResultEvent)-Objekt.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{htmlelement("install")}}
- [`HTMLInstallElement`](/de/docs/Web/API/HTMLInstallElement)
- [`installresult`](/de/docs/Web/API/HTMLInstallElement/installresult_event)-Ereignis
