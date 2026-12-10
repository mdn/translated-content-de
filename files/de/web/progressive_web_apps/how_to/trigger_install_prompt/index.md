---
title: Installation über die Benutzeroberfläche Ihrer App auslösen
slug: Web/Progressive_web_apps/How_to/Trigger_install_prompt
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

Standardmäßig können [installierbare](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable#installability) Web-Apps über die [vom Browser bereitgestellte Benutzeroberfläche](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable#installation_from_browser_ui) als PWAs installiert werden.

Sie können auch eine eigene Installationsoberfläche in Ihrer App implementieren. Diese löst denselben Installationsdialog aus wie die Benutzeroberfläche des Browsers. Das hat folgende Vorteile:

- Sie können mehr Kontext zur App bieten und erklären, warum sich die Installation als PWA lohnt.
- Eine Installationsoberfläche in der App ist leichter zu finden und intuitiver als die standardmäßige Benutzeroberfläche des Browsers.

Dieser Leitfaden erklärt, wie Sie mit drei verschiedenen Mechanismen eine Installationsschaltfläche für Ihre PWA in der App erstellen:

- {{htmlelement("install")}}-Element
  - : Die einfachste Methode, für die bei einer grundlegenden Installation kein JavaScript erforderlich ist. Sie stellt eine vom Browser bereitgestellte Installationsschaltfläche dar.
- [`Navigator.install()`](/de/docs/Web/API/Navigator/install)-Methode
  - : Geeignet, wenn Sie eine stärker angepasste Installationsoberfläche verwenden möchten.
- [`beforeinstallprompt`](/de/docs/Web/API/Window/beforeinstallprompt_event)-Ereignis
  - : Ein älterer Mechanismus, der weniger intuitiv ist als `install()` oder `<install>` und nur als Fallback für Browser ohne entsprechende Unterstützung verwendet werden sollte.

## Das `<install>`-Element verwenden

Dieser Abschnitt zeigt den Code, der erforderlich ist, um eine PWA mit dem {{htmlelement("install")}}-Element zu installieren. Vollständige Demos finden Sie hier:

- [Die aktuelle App mit `<install>` installieren](https://mdn.github.io/pwa-examples/install-demos/install-element-app/) ([Quellcode](https://github.com/mdn/pwa-examples/tree/main/install-demos/install-element-app))
- [Mehrere Apps von einer Katalogseite aus mit `<install>` installieren](https://mdn.github.io/pwa-examples/install-demos/install-element-catalog/) ([Quellcode](https://github.com/mdn/pwa-examples/tree/main/install-demos/install-element-catalog))

Für die Installation einer App ist eine Manifest-ID erforderlich, die die Identität der App repräsentiert. Die Beispiele in diesem Abschnitt setzen voraus, dass die App-Manifeste ein [`id`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id)-Feld enthalten. Dies ist eine bewährte Vorgehensweise: Siehe [Immer eine `id` angeben](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id#always_include_an_id).

### Die aktuelle App installieren

Wenn Sie Benutzern lediglich ermöglichen möchten, die aktuell angezeigte Website als PWA zu installieren, können Sie ein `<install>`-Element ohne Attribute bereitstellen. Der Browser findet die benötigten Informationen dann über das [`<link rel="manifest">`](/de/docs/Web/HTML/Reference/Attributes/rel/manifest)-Element im Manifest der App.

```html
<install>
  <p>
    This site can be installed as an app on your device:
    <a href="/install">see the instructions</a>.
  </p>
</install>
```

Der Fallback-Inhalt zwischen den Tags `<install></install>` wird in Browsern angezeigt, die `<install>` nicht unterstützen.

### Mehrere Apps installieren

Sie können die Manifest-URL der zu installierenden App im `manifest`-Attribut des `<install>`-Elements angeben. Die URL kann vom selben Ursprung oder von einem anderen Ursprung stammen. Indem Sie mehrere `<install>`-Elemente in dasselbe Dokument aufnehmen, können Sie eine App-Katalogseite erstellen:

```html
<p>
  Install app1:
  <install manifest="https://example.com/app1/manifest.json"></install>
</p>
<p>
  Install app2:
  <install manifest="https://example2.com/app2/manifest.json"></install>
</p>
<p>
  Install app3:
  <install manifest="https://example3.com/app3/manifest.json"></install>
</p>
```

### Auf das Installationsergebnis reagieren

Die DOM-Schnittstelle [`HTMLInstallElement`](/de/docs/Web/API/HTMLInstallElement) des `<install>`-Elements verfügt über ein `installresult`-Ereignis, das ausgelöst wird, wenn der Installationsversuch abgeschlossen ist. Sie können damit das Installationsergebnis über die Eigenschaft [`result`](/de/docs/Web/API/InstallResultEvent/result) des Ereignisobjekts auswerten und bei Bedarf weitere Aufräumarbeiten durchführen.

```js
installElem.addEventListener("installresult", (e) => {
  console.log(`Install result: ${e.result}`);
  // success, aborted, or invalid-data
});
```

## Die `install()`-Methode verwenden

Dieser Abschnitt zeigt den Code, der erforderlich ist, um eine PWA mit der [`install()`](/de/docs/Web/API/Navigator/install)-Methode zu installieren. Vollständige Demos finden Sie hier:

- [Die aktuelle App mit `install()` installieren](https://mdn.github.io/pwa-examples/install-demos/install-method-app/) ([Quellcode](https://github.com/mdn/pwa-examples/tree/main/install-demos/install-method-app))
- [Mehrere Apps von einer Katalogseite aus mit `install()` installieren](https://mdn.github.io/pwa-examples/install-demos/install-method-catalog/) ([Quellcode](https://github.com/mdn/pwa-examples/tree/main/install-demos/install-method-catalog))

Für die Installation einer App ist eine Manifest-ID erforderlich, die die Identität der App repräsentiert. Die Beispiele in diesem Abschnitt setzen voraus, dass die App-Manifeste ein [`id`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id)-Feld enthalten. Dies ist eine bewährte Vorgehensweise: Siehe [Immer eine `id` angeben](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id#always_include_an_id).

### Eine Installationsschaltfläche bereitstellen

Fügen Sie zunächst ein Element zur Benutzeroberfläche der App hinzu, das darauf hinweist, dass die App installiert werden kann. Der Vorteil der `install()`-Methode besteht darin, dass Sie diese Oberfläche nach Ihren Wünschen gestalten können.

Zum Beispiel:

```html
<button id="install">Install app</button>
```

### Die aktuelle App installieren

Wenn Sie Benutzern lediglich ermöglichen möchten, die aktuell angezeigte Website als PWA zu installieren, können Sie beim Klicken auf die Installationsschaltfläche `install()` ohne Argumente aufrufen. Der Browser findet die benötigten Informationen dann über das [`<link rel="manifest">`](/de/docs/Web/HTML/Reference/Attributes/rel/manifest)-Element im Manifest der App. Die `install()`-Methode gibt ein Promise zurück, mit dem Sie auf Erfolg oder Fehlschlag der Installation reagieren können.

```js
const installBtn = document.querySelector("#install");

installBtn.addEventListener("click", () => {
  navigator
    .install()
    .then(() => {
      console.log("Installation successful");
    })
    .catch((e) => {
      console.log(`Error: ${e}`);
    });
});
```

### Mehrere Apps installieren

Sie können die Manifest-URL der zu installierenden App über das `manifest`-Argument der `install()`-Methode angeben. Die URL kann vom selben Ursprung oder von einem anderen Ursprung stammen. Indem Sie mehrere Installationsschaltflächen in dasselbe Dokument aufnehmen, die beim Klicken `install()` mit unterschiedlichen `manifest`-Argumenten aufrufen, können Sie eine App-Katalogseite erstellen:

```html
<p>
  <button id="install1">Install app1</button>
</p>
<p>
  <button id="install2">Install app2</button>
</p>
<p>
  <button id="install3">Install app3</button>
</p>
```

```js
const installBtn1 = document.querySelector("install1");
const installBtn2 = document.querySelector("install2");
const installBtn3 = document.querySelector("install3");

installBtn1.addEventListener("click", () => {
  navigator.install({
    manifest: "https://example.com/app1/manifest.json",
  });
});

installBtn2.addEventListener("click", () => {
  navigator.install({
    manifest: "https://example2.com/app2/manifest.json",
  });
});

installBtn3.addEventListener("click", () => {
  navigator.install({
    manifest: "https://example3.com/app3/manifest.json",
  });
});
```

## Das `beforeinstallprompt`-Ereignis verwenden

Dieser Abschnitt zeigt, wie Sie eine PWA mithilfe des [`beforeinstallprompt`](/de/docs/Web/API/Window/beforeinstallprompt_event)-Ereignisses und der [`prompt()`](/de/docs/Web/API/BeforeInstallPromptEvent/prompt)-Methode installieren.

### Eine Installationsschaltfläche bereitstellen

Fügen Sie zunächst ein Element zur Benutzeroberfläche der App hinzu, das darauf hinweist, dass die App installiert werden kann. Zum Beispiel:

```html
<button id="install" hidden>Install</button>
```

Wir setzen das [`hidden`](/de/docs/Web/HTML/Reference/Global_attributes/hidden)-Attribut der Schaltfläche, weil die Installationsoberfläche nicht sichtbar sein soll, wenn ein Benutzer die App mit einem Browser besucht, der sie nicht installieren kann. Als Nächstes sehen wir uns an, wie die Schaltfläche nur in Browsern angezeigt wird, die die lokale Installation von PWAs unterstützen.

### Auf beforeinstallprompt warten

Sobald der Browser festgestellt hat, dass er die App installieren kann, löst er das `beforeinstallprompt`-Ereignis im globalen [`Window`](/de/docs/Web/API/Window)-Gültigkeitsbereich aus.

Im Hauptcode unserer App warten wir auf dieses Ereignis:

```js
let installPrompt = null;
const installBtn = document.querySelector("#install");

window.addEventListener("beforeinstallprompt", (event) => {
  event.preventDefault();
  installPrompt = event;
  installBtn.removeAttribute("hidden");
});
```

Der Ereignishandler erledigt dabei drei Dinge:

- Er ruft [`preventDefault()`](/de/docs/Web/API/Event/preventDefault) für das Ereignis auf. Dadurch wird verhindert, dass der Browser seine eigene Installationsoberfläche anzeigt.
- Er speichert eine Referenz auf das Ereignisobjekt, das an den Handler übergeben wird. Dieses Objekt ist eine Instanz von [`BeforeInstallPromptEvent`](/de/docs/Web/API/BeforeInstallPromptEvent) und ermöglicht es uns, Benutzer zur Installation der App aufzufordern.
- Er zeigt unsere Installationsoberfläche in der App an, indem er das `hidden`-Attribut der Schaltfläche entfernt.

Beachten Sie, dass das Ereignis in folgenden Fällen nicht ausgelöst wird:

- Die PWA ist bereits installiert.
- Die App erfüllt die [Kriterien für die Installation einer PWA](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable#installability) nicht.
- Die PWA kann auf dem aktuellen Gerät nicht installiert werden, beispielsweise weil Berechtigungen fehlen.

### Den Installationsdialog auslösen

Als Nächstes müssen wir unserer Installationsschaltfläche in der App einen Click-Handler hinzufügen:

```js
installBtn.addEventListener("click", async () => {
  if (!installPrompt) {
    return;
  }
  const result = await installPrompt.prompt();
  console.log(`Install prompt was: ${result.outcome}`);
  disableInAppInstallPrompt();
});

function disableInAppInstallPrompt() {
  installPrompt = null;
  installBtn.setAttribute("hidden", "");
}
```

Die Variable `installPrompt` wurde in unserem `beforeinstallprompt`-Ereignishandler mit dem `BeforeInstallPromptEvent`-Objekt initialisiert. Falls `installPrompt` aus irgendeinem Grund nicht initialisiert wurde, unternehmen wir nichts.

Andernfalls rufen wir die Methode [`prompt()`](/de/docs/Web/API/BeforeInstallPromptEvent/prompt) des Objekts auf. Dadurch wird der Installationsdialog angezeigt und ein {{jsxref("Promise")}} zurückgegeben, das mit einem Objekt erfüllt wird, aus dem hervorgeht, ob die App installiert wurde. Die Eigenschaft `outcome` hat den Wert `"accepted"`, wenn der Benutzer die Installation der App gewählt hat, beziehungsweise `"dismissed"`, wenn er den Dialog geschlossen hat.

In beiden Fällen müssen wir nach dem Aufruf von `prompt()` unseren Zustand zurücksetzen, da die Methode für jede `BeforeInstallPromptEvent`-Instanz nur einmal aufgerufen werden kann. Deshalb setzen wir die Variable `installPrompt` zurück und blenden die Installationsschaltfläche wieder aus.

## Reagieren, wenn die App bereits installiert ist

Je nach Browser und Plattform bietet der Browser möglicherweise weiterhin [eine eigene Oberfläche zur Installation der App](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable#installation_from_browser_ui) an. Die App kann also auch ohne unsere Installationsoberfläche in der App installiert werden. In diesem Fall müssen wir die Installationsoberfläche in der App deaktivieren, damit sie nicht in einer bereits installierten App angezeigt wird.

Dazu können wir auf das [`appinstalled`](/de/docs/Web/API/Window/appinstalled_event)-Ereignis warten, das bei der Installation der App im globalen [`Window`](/de/docs/Web/API/Window)-Gültigkeitsbereich ausgelöst wird:

```js
window.addEventListener("appinstalled", () => {
  disableInAppInstallPrompt();
});

function disableInAppInstallPrompt() {
  installPrompt = null;
  installBtn.setAttribute("hidden", "");
}
```

## Auf die Installation plattformspezifischer Apps reagieren

Wenn es neben Ihrer Web-App auch eine plattformspezifische Version der App gibt, möchten Sie die Nutzung der Web-App möglicherweise davon abhängig machen, ob die plattformspezifische App bereits installiert ist. So möchten Sie Benutzer womöglich nicht zur Installation der PWA auffordern, wenn sie die plattformspezifische App bereits installiert haben, oder sie zum Anzeigen von Inhalten an diese App weiterleiten.

Dies lässt sich mit der Methode [`Navigator.getInstalledRelatedApps()`](/de/docs/Web/API/Navigator/getInstalledRelatedApps) umsetzen. Mit ihr können Sie feststellen, ob zugehörige plattformspezifische Apps oder PWAs installiert sind, und entsprechend reagieren.

Zum Beispiel:

```js
const relatedApps = await navigator.getInstalledRelatedApps();

// Search for a specific installed platform-specific app
const psApp = relatedApps.find((app) => app.id === "com.example.myapp");

if (psApp) {
  // Update UI as appropriate
}
```

Sie können dies beispielsweise auch mit `install()` kombinieren. Dazu könnten wir eine Installationsschaltfläche vom Typ `<button>` und einen Link zum Öffnen der plattformspezifischen App bereitstellen, die beide zunächst ausgeblendet sind:

```html
<button id="install-button" hidden>Install our web app</button>
<a href="..." id="open-native-app" hidden>Open our native app</a>
```

```js
const installButton = document.querySelector("#install-button");
const openAppLink = document.querySelector("#open-native-app");
```

Anschließend könnten wir eine Funktion erstellen, die prüft, ob die plattformspezifische App installiert ist. Falls ja, zeigen wir den Link zu ihr an. Falls nicht, zeigen wir die Installationsschaltfläche `<button>` für die Web-App an und fügen einen Click-Handler hinzu, der beim Klicken `install()` aufruft:

```js
async function setupInstallUI() {
  const relatedApps = await navigator.getInstalledRelatedApps();
  const psApp = relatedApps.find((app) => app.id === "com.example.myapp");

  if (psApp) {
    openAppLink.hidden = false;
  } else {
    installButton.hidden = false;
    installButton.addEventListener("click", async () => {
      try {
        await navigator.install();
      } catch (error) {
        console.error(error);
      }
    });
  }
}
```

Zum Schluss rufen wir die Funktion `setupInstallUI()` auf, um alles zu starten:

```js
setupInstallUI();
```

## Siehe auch

- [PWAs installierbar machen](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)
- {{htmlelement("install")}}-Element
- [`Navigator.install()`](/de/docs/Web/API/Navigator/install)-Methode
- [`beforeinstallprompt`](/de/docs/Web/API/Window/beforeinstallprompt_event)-Ereignis
