---
title: InstallResultEvent
slug: Web/API/InstallResultEvent
l10n:
  sourceCommit: 5dc5c4318de74fc4b62261d87ce29fbde7a64fda
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

Das **`InstallResultEvent`**-Interface repräsentiert Ereignisse, die ausgelöst werden, wenn der Versuch eines Browsers, eine {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} zu installieren, abgeschlossen ist. Dieser Versuch wird dadurch gestartet, dass eine Person eine {{htmlelement("install")}}-Schaltfläche betätigt.

{{InheritanceDiagram}}

## Konstruktor

- [`InstallResultEvent()`](/de/docs/Web/API/InstallResultEvent/InstallResultEvent) {{experimental_inline}}
  - : Erstellt eine neue `InstallResultEvent`-Objektinstanz.

## Instanzeigenschaften

_Dieses Interface erbt auch die Eigenschaften seines übergeordneten Interfaces [`Event`](/de/docs/Web/API/Event)._

- [`InstallResultEvent.result`](/de/docs/Web/API/InstallResultEvent/result) {{ReadOnlyInline}} {{experimental_inline}}
  - : Ein Aufzählungswert, der das Ergebnis der PWA-Installation angibt.

## Beispiele

### Installationsergebnis abfragen

Bei einem {{htmlelement("install")}}-Element können Sie das Installationsergebnis prüfen, indem Sie einen Event-Listener für [`installresult`](/de/docs/Web/API/HTMLInstallElement/installresult_event) hinzufügen. Im Event-Handler verwenden Sie eine [`switch`](/de/docs/Web/JavaScript/Reference/Statements/switch)-Anweisung, um die Eigenschaft [`result`](/de/docs/Web/API/InstallResultEvent/result) abzufragen und eine verständliche Beschreibung zu protokollieren.

```js
const installElem = document.querySelector("install");

installElem.addEventListener("installresult", (e) => {
  switch (e.result) {
    case "success":
      console.log("Installation was successful.");
      break;
    case "aborted":
      console.log("Installation was aborted by the user or the user agent.");
      break;
    case "invalid-data":
      console.log(
        "Installation failed because of a data issue, such as a badly-formed manifest or a missing manifest URL or manifestId.",
      );
      break;
  }
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{htmlelement("install")}}
- [`HTMLInstallElement`](/de/docs/Web/API/HTMLInstallElement)
- Ereignis [`installresult`](/de/docs/Web/API/HTMLInstallElement/installresult_event)
