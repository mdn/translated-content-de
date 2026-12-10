---
title: "Window: beforeinstallprompt-Ereignis"
short-title: beforeinstallprompt
slug: Web/API/Window/beforeinstallprompt_event
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef}}

Das Ereignis **`beforeinstallprompt`** wird ausgelöst, wenn der Browser erkannt hat, dass eine Website [als Progressive Web App installiert werden kann](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable).

> [!NOTE]
> Es wird empfohlen, das {{htmlelement("install")}}-Element oder die Methode [`Navigator.install()`](/de/docs/Web/API/Navigator/install) zu verwenden, um eine Installationsoberfläche innerhalb der App bereitzustellen, statt `beforeinstallprompt` zu verwenden. Beide sind intuitiver und einfacher zu verwenden. Das Ereignis `beforeinstallprompt` sollte nur als Ausweichlösung für Browser verwendet werden, die diese Möglichkeiten nicht unterstützen. Weitere Hinweise finden Sie unter [Installation über die Benutzeroberfläche Ihrer App auslösen](/de/docs/Web/Progressive_web_apps/How_to/Trigger_install_prompt).

Es gibt keinen garantierten Zeitpunkt, zu dem dieses Ereignis ausgelöst wird. In der Regel geschieht dies jedoch beim Laden der Seite.

Dieses Ereignis wird üblicherweise verwendet, wenn eine Web-App eine eigene Benutzeroberfläche innerhalb der App bereitstellen möchte, die zur Installation einlädt, anstatt die allgemeine Installationsoberfläche des Browsers zu verwenden. So kann die App mehr Kontext bieten und erklären, warum eine Installation sinnvoll sein könnte.

In diesem Szenario übernimmt der Handler für dieses Ereignis folgende Aufgaben:

- Er speichert eine Referenz auf das übergebene [`BeforeInstallPromptEvent`](/de/docs/Web/API/BeforeInstallPromptEvent)-Objekt.
- Er blendet die Installationsoberfläche innerhalb der App ein. Diese sollte standardmäßig ausgeblendet sein, da nicht alle Browser die Installation unterstützen.

Wenn die Installation über die Benutzeroberfläche innerhalb der App gestartet wird, ruft diese die Methode [`prompt()`](/de/docs/Web/API/BeforeInstallPromptEvent/prompt) des gespeicherten `BeforeInstallPromptEvent`-Objekts auf, um die Installationsaufforderung anzuzeigen.

## Syntax

Verwenden Sie den Ereignisnamen in [`addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener):

```js-nolint
addEventListener("beforeinstallprompt", (event) => { })
```

Alternativ können Sie ihn der [Event-Handler-Eigenschaft](/de/docs/Web/API/Document_Object_Model/Events#using_onevent_properties) des Interfaces zuweisen:

```js-nolint
onbeforeinstallprompt = (event) => { }
```

## Ereignistyp

Ein [`BeforeInstallPromptEvent`](/de/docs/Web/API/BeforeInstallPromptEvent). Erbt von [`Event`](/de/docs/Web/API/Event).

{{InheritanceDiagram("BeforeInstallPromptEvent")}}

## Ereignismethoden

- [`BeforeInstallPromptEvent.prompt()`](/de/docs/Web/API/BeforeInstallPromptEvent/prompt){{Non-standard_Inline}} {{Experimental_Inline}}
  - : Zeigt eine Aufforderung an, die fragt, ob die App installiert werden soll. Diese Methode gibt ein {{jsxref("Promise")}} zurück, das mit einem Objekt erfüllt wird, das die Entscheidung zur Installation beschreibt.

## Beispiele

Im folgenden Beispiel stellt eine App eine eigene Installationsschaltfläche mit der `id` `"install"` bereit. Anfangs ist die Schaltfläche ausgeblendet.

```html
<button id="install" hidden>Install</button>
```

Der `beforeinstallprompt`-Handler:

- Bricht das Ereignis ab. Dadurch wird auf einigen Plattformen verhindert, dass der Browser seine eigene Installationsoberfläche anzeigt.
- Weist das `BeforeInstallPromptEvent`-Objekt einer Variablen zu, damit es später verwendet werden kann.
- Blendet die Installationsschaltfläche der App ein.

```js
let installPrompt = null;
const installButton = document.querySelector("#install");

window.addEventListener("beforeinstallprompt", (event) => {
  event.preventDefault();
  installPrompt = event;
  installButton.removeAttribute("hidden");
});
```

Wenn die Installationsschaltfläche der App angeklickt wird:

- Ruft sie die Methode [`prompt()`](/de/docs/Web/API/BeforeInstallPromptEvent/prompt) des gespeicherten Ereignisobjekts auf, um die Installationsaufforderung auszulösen.
- Setzt sie ihren Zustand zurück, indem sie die Variable `installPrompt` leert und sich wieder ausblendet.

```js
installButton.addEventListener("click", async () => {
  if (!installPrompt) {
    return;
  }
  const result = await installPrompt.prompt();
  console.log(`Install prompt was: ${result.outcome}`);
  installPrompt = null;
  installButton.setAttribute("hidden", "");
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`BeforeInstallPromptEvent.prompt`](/de/docs/Web/API/BeforeInstallPromptEvent/prompt)
- [`BeforeInstallPromptEvent`](/de/docs/Web/API/BeforeInstallPromptEvent)
- [`Navigator.install()`](/de/docs/Web/API/Navigator/install)
- {{htmlelement("install")}}-Element
