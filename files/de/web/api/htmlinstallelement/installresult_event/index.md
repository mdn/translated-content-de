---
title: "HTMLInstallElement: installresult-Ereignis"
short-title: installresult
slug: Web/API/HTMLInstallElement/installresult_event
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

Das **`installresult`**-Ereignis der [`HTMLInstallElement`](/de/docs/Web/API/HTMLInstallElement)-Schnittstelle wird ausgelöst, wenn ein über ein {{htmlelement("install")}}-Element gestarteter Installationsversuch für eine {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} abgeschlossen ist. Damit lässt sich feststellen, ob der Installationsversuch erfolgreich war.

## Syntax

Verwenden Sie den Ereignisnamen in Methoden wie [`addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener) oder legen Sie eine Event-Handler-Eigenschaft fest.

```js-nolint
addEventListener("installresult", (event) => { })

oninstallresult = (event) => { }
```

## Ereignistyp

Ein [`InstallResultEvent`](/de/docs/Web/API/InstallResultEvent).

## Beispiele

### Mit `installresult` den Installationsstatus ermitteln

Wenn die Landingpage einer PWA ein `<install>`-Element enthält:

```html
<install></install>
```

Können Sie mit einem `installresult`-Event-Listener verfolgen, ob die Installation nach dem Drücken der Installationsschaltfläche erfolgreich war. Fragen Sie dazu die [`result`](/de/docs/Web/API/InstallResultEvent/result)-Eigenschaft des Ereignisobjekts ab:

```js
const installElem = document.querySelector("install");

installElem.addEventListener("installresult", (e) => {
  console.log(`Install result: ${e.result}`);
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{htmlelement("install")}}-Element
