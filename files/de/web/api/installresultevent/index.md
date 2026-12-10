---
title: InstallResultEvent
slug: Web/API/InstallResultEvent
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}

Die Schnittstelle **`InstallResultEvent`** repräsentiert Ereignisse, die ausgelöst werden, wenn der Versuch eines Browsers abgeschlossen ist, eine {{Glossary("Progressive_web_apps", "progressive Web-App (PWA)")}} zu installieren. Dieser Versuch wird dadurch ausgelöst, dass der Benutzer eine {{htmlelement("install")}}-Schaltfläche betätigt.

{{InheritanceDiagram}}

## Konstruktor

- [`InstallResultEvent()`](/de/docs/Web/API/InstallResultEvent/InstallResultEvent)
  - : Erstellt eine neue `InstallResultEvent`-Objektinstanz.

## Instanzeigenschaften

_Diese Schnittstelle erbt auch die Eigenschaften ihrer übergeordneten Schnittstelle [`Event`](/de/docs/Web/API/Event)._

- [`InstallResultEvent.result`](/de/docs/Web/API/InstallResultEvent/result) {{ReadOnlyInline}}
  - : Ein Aufzählungswert, der das Ergebnis der PWA-Installation angibt.

## Beispiele

### Installationsergebnis abfragen

Bei einem {{htmlelement("install")}}-Element können wir das Installationsergebnis prüfen, indem wir einen Event-Listener für das Ereignis [`installresult`](/de/docs/Web/API/HTMLInstallElement/installresult_event) hinzufügen. Innerhalb des Event-Handlers verwenden wir eine [`switch`](/de/docs/Web/JavaScript/Reference/Statements/switch)-Anweisung, um die Eigenschaft [`result`](/de/docs/Web/API/InstallResultEvent/result) abzufragen und eine verständliche Beschreibung auszugeben.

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
