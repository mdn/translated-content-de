---
title: PWAs installierbar machen
slug: Web/Progressive_web_apps/Guides/Making_PWAs_installable
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

Ein wesentliches Merkmal einer PWA ist, dass der Browser ihre Installation anbieten kann und sie anschließend wie eine plattformspezifische App behandelt wird. Nach der Installation erscheint die PWA mit einem eigenen Symbol auf dem Startbildschirm des Geräts. Nutzer können sie wie jede andere eigenständige App direkt über das Betriebssystem in einem eigenen Fenster starten, statt in einem Browser-Tab. Damit eine Web-App [installierbar](#installierbarkeit) wird, sind einige Schritte erforderlich. Danach kann sie [direkt über die Weboberfläche](#installation-from-web-ui) oder die [Browseroberfläche](#installation_über_die_browseroberfläche) installiert oder paketiert und [über einen App-Store angeboten](#installation-from-an-app-store) werden.

Dieser Leitfaden erläutert die wichtigsten Voraussetzungen für die Installierbarkeit von PWAs und fasst die Installationsmöglichkeiten zusammen.

## Installierbarkeit

Damit ein unterstützender Browser die Installation einer Web-App anbieten kann, muss sie einige technische Anforderungen erfüllen. Diese lassen sich als Mindestanforderungen an eine PWA betrachten.

> [!NOTE]
> [Service Worker](/de/docs/Web/API/Service_Worker_API) sind keine Voraussetzung für die Installierbarkeit einer PWA. Viele PWAs verwenden sie jedoch, um eine Offline-Nutzung zu ermöglichen.
> Weitere Informationen finden Sie im Tutorial [CycleTracker: Service Worker](/de/docs/Web/Progressive_web_apps/Tutorials/CycleTracker/Service_workers).

### Das Web-App-Manifest

Ein Web-App-Manifest ist eine JSON-Datei, die dem Browser mitteilt, wie die PWA auf dem Gerät aussehen und sich verhalten soll. Eine Web-App muss installierbar sein, um als PWA zu gelten. Dafür benötigt sie ein Manifest.

Das Manifest wird mit einem {{HTMLElement("link")}}-Element in das HTML der App eingebunden:

```html
<!doctype html>
<html lang="en">
  <head>
    <link rel="manifest" href="manifest.json" />
    <!-- ... -->
  </head>
  <body></body>
</html>
```

Wenn die PWA mehrere Seiten hat, muss jede Seite auf diese Weise auf das Manifest verweisen.

Das Manifest enthält ein einzelnes JSON-Objekt mit mehreren Eigenschaften, die jeweils einen Aspekt des Erscheinungsbilds oder Verhaltens der PWA festlegen. Hier ist ein sehr einfaches Manifest mit nur zwei Eigenschaften: `"name"` und `"icons"`.

```json
{
  "name": "My PWA",
  "icons": [
    {
      "src": "icons/512.png",
      "type": "image/png",
      "sizes": "512x512"
    }
  ]
}
```

> [!NOTE]
> Chrome für Desktop und Android sowie Safari und Edge für Desktop ermöglichen es Nutzern auch, _jede_ Website als App zu installieren – unabhängig davon, ob sie eine Manifestdatei hat. Websites ohne Manifest gelten jedoch nicht als PWAs und bringen zahlreiche Nachteile mit sich. Sie sollten ein Manifest einbinden: Dann können mehr Browser die App installieren, Browseroberfläche und Weboberfläche können intuitivere Installationsmöglichkeiten anbieten, und Entwickler können das Installationsverhalten anpassen.

#### Erforderliche Manifest-Eigenschaften

Chromium-basierte Browser, darunter Google Chrome, Samsung Internet und Microsoft Edge, setzen voraus, dass das Manifest die folgenden Eigenschaften enthält:

- [`name`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/name) oder [`short_name`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/short_name)
- [`icons`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/icons) muss ein Symbol mit 192 px und eines mit 512 px enthalten
- [`start_url`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/start_url)
- [`display`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/display) und/oder [`display_override`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/display_override)
- [`prefer_related_applications`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/prefer_related_applications) muss `false` sein oder fehlen

Obwohl nicht erforderlich, wird empfohlen, in App-Manifesten ein [`id`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id)-Feld anzugeben. Siehe [Immer eine `id` angeben](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id#always_include_an_id).

Eine vollständige Beschreibung aller Eigenschaften finden Sie in der Referenzdokumentation zum [Web-App-Manifest](/de/docs/Web/Progressive_web_apps/Manifest).

### HTTPS, localhost oder Loopback sind erforderlich

Damit eine PWA installierbar ist, muss sie über das `https`-Protokoll oder aus einer lokalen Entwicklungsumgebung über `localhost` oder `127.0.0.1` bereitgestellt werden – mit oder ohne Portnummer.

Diese Anforderung ist strenger als die für einen [sicheren Kontext](/de/docs/Web/Security/Defenses/Secure_Contexts), bei dem auch Ressourcen als sicher gelten, die über `file://`-URLs geladen werden.

## Installation über das Web

Wenn eine Web-App die zuvor beschriebenen Kriterien für die Installierbarkeit erfüllt, wird Nutzern eine Installationsschaltfläche angeboten. Darüber können sie den Installationsdialog öffnen und die angezeigte Website als PWA installieren. Das ist praktisch und bedeutet zugleich, dass die PWA über die Websuche gefunden werden kann. Wenn Nutzer Ihre PWA in einem Browser aufrufen, der sie nicht installieren kann, können sie sie außerdem wie eine normale Website verwenden.

Sie können eine Installationsschaltfläche direkt in die Oberfläche Ihrer Website einbauen. Die meisten Browser bieten darüber hinaus eine Installationsmöglichkeit über ihre eigene Oberfläche an.

### Installation über die Weboberfläche

Eine Installationsschaltfläche in der Weboberfläche ist die mit Abstand intuitivste Möglichkeit, Nutzern die Installation anzubieten. So kann eine PWA erläutern, warum ihre Installation sinnvoll ist. Außerdem lässt sich die Installationsmöglichkeit leichter finden und über verschiedene Browser hinweg einheitlicher gestalten.

Dafür gibt es mehrere Möglichkeiten:

- Das {{htmlelement("install")}}-Element bietet eine deklarative Möglichkeit, eigene Installationsschaltflächen für PWAs zu erstellen. Damit können Sie entweder die aktuelle Website direkt als PWA installieren oder andere Apps als Teil einer App-Sammlung oder eines eigenen App-Stores anbieten. Das `<install>`-Element ist die einfachste Methode und erfordert für eine grundlegende Installation kein JavaScript.
- Die Methode [`Navigator.install()`](/de/docs/Web/API/Navigator/install) bietet eine programmatische Möglichkeit, Steuerelemente für die PWA-Installation zu erstellen. Sie funktioniert ähnlich wie das `<install>`-Element. Dafür ist JavaScript erforderlich, Sie können die Installationsoberfläche aber beliebig anpassen.
- Das Ereignis [`beforeinstallprompt`](/de/docs/Web/API/Window/beforeinstallprompt_event) wird auf dem globalen [`Window`](/de/docs/Web/API/Window)-Objekt ausgelöst, sobald der Browser festgestellt hat, dass die PWA installierbar ist. Dieses Ereignis verfügt über eine Methode [`prompt()`](/de/docs/Web/API/BeforeInstallPromptEvent/prompt), die den Installationsdialog anzeigt. Sie können `prompt()` über eine eigene Installationsschaltfläche aufrufen, um die Installation der Website als PWA zu starten. `beforeinstallprompt` ist ein älterer Mechanismus, der weniger intuitiv ist als `install()` oder `<install>`. Er sollte nur als Ausweichlösung für Browser verwendet werden, die diese nicht unterstützen.

Weitere Informationen zur Verwendung dieser Funktionen finden Sie in unserer Anleitung [Die Installation aus Ihrer PWA heraus starten](/de/docs/Web/Progressive_web_apps/How_to/Trigger_install_prompt).

### Installation über die Browseroberfläche

Installierbare Web-Apps werden auch über die eigene Oberfläche des Browsers zur Installation angeboten. Das ist etwas weniger leicht zu entdecken und weniger intuitiv als eine Installationsschaltfläche in der Weboberfläche. Es ist jedoch eine nützliche Standardmöglichkeit, die auch dann verfügbar ist, wenn Entwickler keine Installationsschaltfläche bereitstellen.

Wie die Installationsoberfläche genau aussieht, hängt vom Browser und von der Plattform ab. Beispielsweise kann ein Browser ein „Installieren“-Symbol in der Adressleiste anzeigen, wenn Nutzer die Seite aufrufen:

![Chrome-Adressleiste mit Symbol für die PWA-Installation](pwa-install.png)

Wenn Nutzer das Symbol auswählen, zeigt der Browser einen Dialog an, in dem sie gefragt werden, ob sie die PWA installieren möchten. Wenn sie zustimmen, wird die PWA installiert.

Der Dialog zeigt den Namen und das Symbol der PWA an. Diese stammen aus den Manifest-Eigenschaften [`name`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/name) und [`icons`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/icons).

Die Unterstützung für die Installation über den Browser variiert je nach Browser und Plattform.

- Auf Desktop-Geräten:
  - Chromium-Browser unterstützen auf allen unterstützten Desktop-Betriebssystemen die Installation von PWAs mit Manifestdatei.
  - Safari unterstützt unter macOS Sonoma (Safari 17) und neueren Versionen „Zum Dock hinzufügen“ (_Ablage_ > _Zum Dock hinzufügen …_) für jede Web-App, mit oder ohne Manifestdatei.
  - Firefox unterstützt die Installation von PWAs mithilfe einer Manifestdatei nicht.
- Auf Mobilgeräten:
  - Unter Android:
    - Nur Chrome auf Geräten mit Google Mobile Services (GMS) und Samsung Internet auf Samsung-Geräten [installieren PWAs als WebAPKs](https://web.dev/learn/pwa/installation#webapks).
      Dadurch erhalten sie einen eigenen Eintrag im App-Launcher, in der App-Übersicht und in den Systemeinstellungen.
    - Firefox, Edge, Opera sowie Chrome und Samsung Internet auf Geräten ohne GMS fügen stattdessen eine mit dem Browsersymbol gekennzeichnete Verknüpfung auf dem Startbildschirm hinzu, die die Website im Browser öffnet.
  - Unter iOS 16.3 und älteren Versionen können PWAs nur mit Safari installiert werden.
  - Unter iOS 16.4 und neueren Versionen können PWAs über das Teilen-Menü in Safari, Chrome, Edge, Firefox und Orion installiert werden.

## Installation über einen App-Store

Nutzer erwarten, Apps im App-Store ihrer Plattform zu finden, etwa im Google Play Store oder im Apple App Store. Daher ist es sinnvoll, Ihre PWAs auch dort anzubieten, um ihre Sichtbarkeit zu erhöhen.

Ihre App muss die Voraussetzungen für die Installierbarkeit erfüllen. Wie sie für einen App-Store paketiert und dort veröffentlicht wird, hängt vom jeweiligen Store ab:

- [So veröffentlichen Sie eine PWA im Google Play Store](https://chromeos.dev/en/publish/pwa-in-play)
- [So veröffentlichen Sie eine PWA im Microsoft Store](https://learn.microsoft.com/en-us/microsoft-edge/progressive-web-apps/how-to/microsoft-store)
- [So veröffentlichen Sie eine PWA im Meta Quest Store](https://developers.meta.com/vr/resources/publish-submit/)

Das Tool [PWABuilder](https://docs.pwabuilder.com/#/builder/quick-start) vereinfacht das Paketieren und Veröffentlichen einer PWA für verschiedene App-Stores. Es unterstützt den Google Play Store, den Microsoft Store, den Meta Quest Store und den iOS App Store.

Wenn Sie Ihre App in einem App-Store veröffentlicht haben, können Nutzer sie dort wie eine plattformspezifische App installieren.

## Den Installationsdialog anpassen

Standardmäßig enthält der Installationsdialog den Namen und das Symbol der PWA. Wenn Sie Werte für die Manifest-Eigenschaften [`description`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/description) und [`screenshots`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/screenshots) angeben, werden diese ausschließlich unter Android ebenfalls im Installationsdialog angezeigt. So erhalten Nutzer zusätzliche Informationen und einen weiteren Anreiz, die PWA zu installieren.

Der folgende Screenshot zeigt, wie der Installationsdialog für die [PWAmp-Demo](https://github.com/MicrosoftEdge/Demos/tree/main/pwamp) in Google Chrome unter Android aussieht:

![Installationsdialog für PWAmp unter Android](pwamp-install-prompt-android.png)

## Die App starten

Nach der Installation wird das Symbol der PWA auf dem Gerät neben den anderen installierten Apps angezeigt. Durch Anklicken des Symbols wird die App gestartet.

Mit der Manifest-Eigenschaft [`display`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/display) können Sie den _Anzeigemodus_ festlegen, also bestimmen, wie die PWA beim Start dargestellt wird. Insbesondere gilt:

- `"standalone"` gibt an, dass die PWA wie eine plattformspezifische Anwendung aussehen und sich entsprechend verhalten soll, ohne Elemente der Browseroberfläche.
- `"browser"` gibt an, dass die PWA wie eine normale Website in einem neuen Browser-Tab oder -Fenster geöffnet werden soll.

Wenn der Browser einen bestimmten Anzeigemodus nicht unterstützt, greift `display` gemäß einer vordefinierten Reihenfolge auf einen unterstützten Anzeigemodus zurück. Mit [`display_override`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/display_override) können Sie diese Ausweichreihenfolge neu festlegen.
