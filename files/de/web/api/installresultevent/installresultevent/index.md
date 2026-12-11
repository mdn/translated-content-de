---
title: "InstallResultEvent: InstallResultEvent()-Konstruktor"
short-title: InstallResultEvent()
slug: Web/API/InstallResultEvent/InstallResultEvent
l10n:
  sourceCommit: 832482e02d94d0a0fa864620c922366c09522ae1
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

Der **`InstallResultEvent()`**-Konstruktor erstellt eine neue Instanz des [`InstallResultEvent`](/de/docs/Web/API/InstallResultEvent)-Objekts.

> [!NOTE]
> Webentwickler müssen diesen Konstruktor normalerweise nicht aufrufen; der Browser erstellt diese Objekte selbst, wenn er [`installresult`](/de/docs/Web/API/HTMLInstallElement/installresult_event)-Ereignisse auslöst.

## Syntax

```js-nolint
new InstallResultEvent(type, init)
```

### Parameter

- `type`
  - : Eine Zeichenfolge mit dem Namen des Ereignisses. Die Groß- und Kleinschreibung ist relevant, und Browser setzen den Wert auf `installresult`.
- `init` {{optional_inline}}
  - : Ein Objekt, das zusätzlich zu den in [`Event()`](/de/docs/Web/API/Event/Event) definierten Eigenschaften die folgenden Eigenschaften hat:
    - `result` {{optional_inline}}
      - : Ein Aufzählungswert, der das Ergebnis der Installation der {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} angibt.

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
