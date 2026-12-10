---
title: "Navigator: getInstalledRelatedApps()-Methode"
short-title: getInstalledRelatedApps()
slug: Web/API/Navigator/getInstalledRelatedApps
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef}}{{SeeCompatTable}}{{SecureContext_Header}}

Die Methode **`getInstalledRelatedApps()`** gibt ein Promise zurück, das mit einem Array von Objekten erfüllt wird. Diese repräsentieren alle zugehörigen plattformspezifischen Apps oder [Progressive Web Apps](/de/docs/Web/Progressive_web_apps), die der Benutzer installiert hat. Damit lassen sich Inhalte personalisieren: Beispielsweise kann ein Banner mit der Aufforderung, die App zu installieren, aus der Web-App entfernt werden, wenn die plattformspezifische App und/oder PWA bereits installiert ist.

> [!NOTE]
> Diese Methode muss in einem [sicheren Kontext](/de/docs/Web/Security/Defenses/Secure_Contexts) auf oberster Ebene aufgerufen werden, darf also nicht in ein {{htmlelement("iframe")}} eingebettet sein.

## Syntax

```js-nolint
getInstalledRelatedApps()
```

### Parameter

Keine.

### Rückgabewert

Ein {{JSxRef("Promise")}}, das mit einem Array von Objekten erfüllt wird, die installierte zugehörige Apps repräsentieren. Jedes Objekt kann die folgenden Eigenschaften enthalten:

- `id` {{optional_inline}}
  - : Ein String, der die ID angibt, mit der die Anwendung auf der jeweiligen Plattform identifiziert wird. Das genaue Format des Strings hängt von der Plattform ab.
- `platform`
  - : Ein String, der die [Plattform](https://github.com/w3c/manifest/wiki/Platforms) (Ökosystem oder Betriebssystem) angibt, der die zugehörige App zugeordnet ist. Mögliche Werte sind:
    - `"chrome_web_store"`: Eine App aus dem [Google Chrome Web Store](https://chromewebstore.google.com/).
    - `"play"`: Eine App aus dem [Google Play Store](https://play.google.com/store/games).
    - `"chromeos_play"`: Eine App aus [ChromeOS Play](https://support.google.com/googleplay/answer/7021273).
    - `"webapp"`: Eine [Progressive Web App](/de/docs/Web/Progressive_web_apps).
    - `"windows"`: Eine App aus dem [Windows Store](https://apps.microsoft.com/?rtc=1&hl=en-US&gl=US).
    - `"f-droid"`: Eine App aus [F-Droid](https://f-droid.org/).
    - `"amazon"`: Eine App aus dem [Amazon App Store](https://www.amazon.com/gp/browse.html?node=2350149011).
- `url` {{optional_inline}}
  - : Ein String, der die mit der App verknüpfte URL angibt. Dort finden Sie in der Regel Informationen über die App und können sie installieren.
- `version` {{optional_inline}}
  - : Ein String, der die Version der zugehörigen App angibt.

Die Informationen zur zugehörigen App müssen zuvor im Member [`related_applications`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/related_applications) der [Manifestdatei](/de/docs/Web/Progressive_web_apps/Manifest) der aufrufenden Web-App angegeben worden sein.

### Ausnahmen

- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Methode wurde nicht in einem Browsing-Kontext auf oberster Ebene aufgerufen.

## Beschreibung

Mit `getInstalledRelatedApps()` lässt sich prüfen, ob Universal-Windows-Platform-Apps (UWP), Android-Apps und PWAs installiert sind, die mit der aufrufenden Web-App verknüpft sind.

Um die aufrufende Web-App mit einer plattformspezifischen App oder PWA zu verknüpfen, sind zwei Schritte erforderlich:

1. Die zugehörige App oder PWA muss im Member [`related_applications`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/related_applications) der [Manifestdatei](/de/docs/Web/Progressive_web_apps/Manifest) der aufrufenden Web-App angegeben werden.
2. In der plattformspezifischen App oder PWA muss ihre Beziehung zur aufrufenden Web-App definiert sein.

Wie die Beziehung definiert wird, hängt vom Typ der App ab:

- Eine Android-App verwendet dazu das [Digital Asset Links-System](https://developers.google.com/digital-asset-links/v1/getting-started).
- Eine Windows-UWP-App verwendet dazu [URI-Handler](https://learn.microsoft.com/en-us/windows/apps/develop/launch/web-to-app-linking).
- Eine PWA verwendet dazu:
  - Einen Eintrag in ihrem eigenen Manifest-Member `related_applications`, der die PWA selbst angibt und die Eigenschaften `platform` und `id` enthält, wenn die PWA innerhalb ihres eigenen Gültigkeitsbereichs prüft, ob sie auf der zugrunde liegenden Plattform installiert ist.
  - Eine Datei `assetlinks.json` in ihrem Verzeichnis [`/.well-known/`](https://datatracker.ietf.org/doc/html/rfc5785), wenn eine App außerhalb des Gültigkeitsbereichs der PWA prüft, ob diese unter Android installiert ist.

Weitere Einzelheiten zur Vorgehensweise in den einzelnen Fällen finden Sie unter [Ist Ihre App installiert? getInstalledRelatedApps() verrät es Ihnen!](https://developer.chrome.com/docs/capabilities/get-installed-related-apps).

> [!NOTE]
> Die meisten unterstützenden Browser zeigen eine eigene Installationsoberfläche an, wenn sie eine installierbare PWA erkennen. Ist die PWA bereits installiert, erscheint diese Oberfläche nicht – siehe [PWAs installierbar machen > Installation über die Browseroberfläche](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable#installation_from_browser_ui). Die Oberfläche lässt sich über das Ereignis [`beforeinstallprompt`](/de/docs/Web/API/Window/beforeinstallprompt_event) unterdrücken. Dieses Ereignis kann auch mit `getInstalledRelatedApps()` kombiniert werden, um die Oberfläche zu unterdrücken, wenn eine plattformspezifische App verfügbar ist. Weitere nützliche Informationen finden Sie unter [Installation aus Ihrer PWA auslösen](/de/docs/Web/Progressive_web_apps/How_to/Trigger_install_prompt#responding_to_platform-specific_apps_being_installed).

## Beispiele

```js
const relatedApps = await navigator.getInstalledRelatedApps();

// Dump all the returned related apps into a table in the console
console.table(relatedApps);

// Search for a specific installed platform-specific app
const psApp = relatedApps.find((app) => app.id === "com.example.myapp");

if (psApp && doesVersionSendPushMessages(psApp.version)) {
  // There's an installed platform-specific app that handles sending push messages
  // No need to handle this via the web app
  return;
}
```

> [!NOTE]
> In diesem Beispiel ist `doesVersionSendPushMessages()` eine hypothetische, von Entwicklern definierte Funktion. Sie wird nicht vom Browser bereitgestellt.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Ist Ihre App installiert? getInstalledRelatedApps() verrät es Ihnen!](https://developer.chrome.com/docs/capabilities/get-installed-related-apps)
