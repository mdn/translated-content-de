---
title: Konzepte zur Installation von Web-Apps im Browser
slug: Web/Progressive_web_apps/Guides/Installing
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

Dieser Leitfaden erläutert die Konzepte hinter der Installation von [Progressive Web Applications (PWAs)](/de/docs/Web/Progressive_web_apps). Dazu gehören ein Blick auf die Entwicklung dieser Funktion und die Mechanismen, mit denen Browser die Installation und Deinstallation von PWAs ermöglichen.

Wenn Sie erfahren möchten, wie Sie eine Web-App als PWA installierbar machen, lesen Sie [PWAs installierbar machen](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable) und [Die Installation aus Ihrer PWA heraus auslösen](/de/docs/Web/Progressive_web_apps/How_to/Trigger_install_prompt).

## Geschichte der Installation von Web-Apps

Browser ermöglichen es seit jeher, Verknüpfungen zu Websites als „Lesezeichen“ zu speichern. Dabei handelt es sich lediglich um Links zu Websites.

Einige Betriebssysteme (OS) bieten erweiterte Lesezeichenfunktionen. Damit lassen sich Lesezeichen mit einem Icon an häufig genutzten Stellen wie dem Startbildschirm oder der Taskleiste speichern. Das Icon öffnet die Website im Standardbrowser des Betriebssystems. Bei vielen Websites ist dies ebenfalls nur ein Link zur Website. Handelt es sich bei der Website jedoch um eine PWA, wird diese beim Hinzufügen zum Startbildschirm auf dem Gerät installiert und auf den meisten Geräten ähnlich wie eine native Anwendung in das Betriebssystem integriert. PWAs lassen sich ebenso wie andere Anwendungen wieder deinstallieren.

Zunächst betrachten wir die Vorläufer dieser Funktion: das Speichern von Links zu Websites.

### Lesezeichen für Websites

Alle Browser bieten eine Funktion, um Lesezeichen beziehungsweise Favoriten hinzuzufügen. Ein Lesezeichen oder Favorit ist eine anklickbare Verknüpfung zu einer Webseite. Lesezeichen ermöglichen den schnellen Zugriff auf Websites, ohne dass Benutzer eine URL eingeben oder nach dem Inhalt suchen müssen. Sie sind besonders bei langen URLs und für den Zugriff auf häufig besuchte Inhalte nützlich, die sich nicht auf der Startseite einer Website befinden.

Alle Browser ermöglichen es Benutzern, ihre Lesezeichen anzuzeigen und zu verwalten, einschließlich des Umbenennens und Löschens von Favoriten. Standardmäßig zeigt ein Lesezeichen den Textinhalt des {{HTMLElement("title")}}-Elements der gespeicherten Seite sowie ein Icon mit dem {{Glossary("Favicon", "Favicon")}} der Website an.

Browser ermöglichen es, Lesezeichen zu speichern, zu bearbeiten, zu verschieben, zu löschen und anderweitig zu verwalten. Die Benutzeroberfläche für die Lesezeichenverwaltung unterscheidet sich je nach Browser.

### Zum Startbildschirm hinzufügen

Smartphones bieten seit der Einführung des iPhone im Jahr 2007 eine Funktion zum „Hinzufügen zum Startbildschirm“. Bei gewöhnlichen Websites, die keine PWAs sind, ähnelt diese Funktion einem Lesezeichen. Statt Favicon und Titel der Seite zum Lesezeichenmenü des Browsers hinzuzufügen, wird dabei jedoch [ein Icon](/de/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata#adding_custom_icons_to_your_site) zum Startbildschirm des Betriebssystems hinzugefügt.

Wenn eine Website, die keine PWA ist, zum Startbildschirm hinzugefügt wird, wird sie nicht auf dem Gerät installiert. Stattdessen erscheint dort ein von den Entwicklern festgelegtes Icon, das beim Antippen den gespeicherten Link im Standardbrowser öffnet.

![iPhone: Hinzufügen zum Startbildschirm, Installationsaufforderung, Icon und Löschfunktion.](iphone_pwa.jpg)

Handelt es sich bei der zum Startbildschirm hinzugefügten Website um eine PWA, wird die PWA auf dem Gerät installiert.

Wenn Sie das Icon vom Startbildschirm löschen, wird das Lesezeichen entfernt. Die Bestätigung zum Löschen gibt Auskunft darüber, ob dadurch ein Lesezeichen oder eine vollständige Anwendung gelöscht wird.

## PWAs installieren

Die Installation einer PWA erfordert zwar nur wenige Klicks, kann aber weit mehr bewirken als das Erstellen eines Links zu ihrer URL.

Je nach PWA, Gerät und Funktionen von Betriebssystem und Browser kann die Installation einer PWA native-ähnliche Funktionen ermöglichen. Beispielsweise kann die App ein eigenes Fenster erhalten oder als Handler für Dateien registriert werden. Dadurch wird sie enger in das Gerät des Benutzers integriert.

Eine Website, die als PWA installiert werden kann, muss Benutzern anzeigen können, dass sie installierbar ist, und ihnen die Installation ermöglichen. Dafür gibt es zwei Möglichkeiten:

- Der Browser stellt automatisch eine integrierte Benutzeroberfläche zur Installation jeder Website bereit, die die [Kriterien für die Installierbarkeit](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable#installability) einer PWA erfüllt.
- Websites können mit dem {{htmlelement("install")}}-Element oder der [`Navigator.install()`](/de/docs/Web/API/Navigator/install)-API eine eigene Benutzeroberfläche für die Installation implementieren. Weitere Informationen finden Sie unter [Die Installation aus Ihrer PWA heraus auslösen](/de/docs/Web/Progressive_web_apps/How_to/Trigger_install_prompt).

### Die integrierte Installationsoberfläche des Browsers

Die Benutzeroberfläche des Browsers zur Installation von PWAs unterscheidet sich je nach Gerät und Betriebssystem.

- In Safari unter iOS wird eine PWA über die Benutzeroberfläche „Zum Startbildschirm hinzufügen“ installiert.
- Andere Browser, darunter Chrome für Android, bieten den Befehl zur App-Installation im Einstellungsmenü des Browsers an.
- In Chrome und Edge auf Desktop-Geräten erscheint beim Aufrufen einer Seite ein Installations-Icon in der URL-Leiste, wenn die Seite eine PWA ist und diese noch nicht mit dem Browser installiert wurde:

  ![Installationsaufforderung für eine PWA in der URL-Leiste](pwa-install.png)

### Die Installationsaufforderung

Wenn Benutzer die Installation einer PWA starten, zeigt der Browser eine Aufforderung an, die Installation zu bestätigen. Stimmen sie zu, wird die PWA installiert. In Edge sieht die Aufforderung beispielsweise so aus:

![Aufforderung zur Bestätigung der PWA-Installation](installconfirm.jpg)

Nach der Installation verhält sich die PWA wie andere auf dem Betriebssystem installierte Anwendungen. Unter macOS erscheint ihr Icon beispielsweise im Dock und bietet dieselben Optionen wie die Icons anderer Anwendungen:

![PWA-Icon im Dock unter macOS](dock.jpg)

In den meisten Desktop-Browsern befindet sich die Installationsaufforderung in der URL-Leiste. Auf Mobilgeräten ist sie in der Regel im Optionsmenü des Browsers zu finden. Unabhängig von Browser und Betriebssystem muss die Installation bestätigt werden.

![PWA-Installation in Chrome für Android mit Bestätigung, Startbildschirm-Icon und Offline-Nutzung.](android_pwa.jpg)

### Nach der Installation

Nach der Installation verhält sich die PWA wie andere installierte Anwendungen: Ein Klick auf das App-Icon öffnet die PWA, auch wenn der Benutzer offline ist.

Eine installierte PWA kann beim Start in einem eigenen Fenster ohne die vollständige Browseroberfläche angezeigt werden. Dies hängt davon ab, wie die Entwickler das [Web-App-Manifest](/de/docs/Web/Progressive_web_apps/Manifest) konfiguriert haben. In jedem Fall läuft sie weiterhin in einem Browserfenster, auch wenn übliche Bedienelemente wie die Adressleiste und die Zurück-Schaltfläche nicht sichtbar sind. Die Anwendung befindet sich im selben Ordner, in dem das Betriebssystem andere Anwendungen speichert.

Von einem Browser installierte PWAs bleiben an diesen Browser gebunden. Das bedeutet, dass die PWA mit dem Browser ausgeführt wird, mit dem sie installiert wurde. Wenn Sie dieselbe PWA mit mehreren Browsern installieren, verhalten sich die verschiedenen Instanzen wie separate Apps und teilen keine Daten.

Der Browser, mit dem die PWA installiert wurde, weiß, dass sie installiert ist. Andere Browser haben dagegen keinen Zugriff auf diesen Installationsstatus. Wenn Sie beispielsweise eine PWA mit MS Edge installieren, bietet Edge Ihnen beim Besuch der Website an, die PWA zu öffnen. Chrome fordert Sie weiterhin auf, die Anwendung zu installieren.

### Hinweise zur Browser-Unterstützung

Die Installation wird auf allen modernen Desktop- und Mobilgeräten unterstützt, allerdings unterscheidet sich die Unterstützung je nach Browser. Die meisten Browser unterstützen die Installation von PWAs auf allen Betriebssystemen – darunter ChromeOS, macOS, Windows, Android und Linux – entweder direkt oder nach der Installation einer Erweiterung.

Firefox auf Desktop-Geräten benötigt eine [PWA-Erweiterung](https://addons.mozilla.org/en-US/firefox/addon/pwas-for-firefox/).

Vor macOS 14 (Sonoma) konnten PWAs unter macOS mit jedem Browser **außer** Safari installiert werden. Bei iOS-Versionen vor 16.4 war es umgekehrt: Dort konnten PWAs **nur** mit Safari installiert werden. Ab macOS 14.0 beziehungsweise iOS/iPadOS 16.4 können PWAs mit jedem Browser installiert werden, der diese Funktion unterstützt.

## Deinstallation

Auf den meisten mobilen Betriebssystemen wird eine PWA genauso deinstalliert wie andere Anwendungen. Auf einigen mobilen Betriebssystemen erscheinen PWAs in derselben Verwaltungsoberfläche wie Anwendungen aus App-Stores und können dort deinstalliert werden.

Unter iOS werden mit Safari installierte PWAs in der „App-Mediathek“ aufgeführt und können dort gesucht werden. Unter „Einstellungen“ werden sie jedoch nicht zusammen mit anderen installierten Anwendungen angezeigt. Durch langes Drücken auf ein Icon wird die Benutzeroberfläche zum Löschen des Lesezeichens aufgerufen; das Entfernen des Icons vom Startbildschirm löscht die PWA.

Auf einigen Desktop-Betriebssystemen können Sie eine PWA direkt aus der geöffneten PWA heraus deinstallieren. Gehen Sie dazu wie folgt vor:

1. Öffnen Sie die PWA.
2. Klicken Sie oben rechts in der geöffneten App auf das Icon für weitere Tools.
3. Je nach Browser, mit dem die PWA installiert wurde, finden Sie dort entweder einen Link zur Deinstallation oder einen Link zu den Einstellungen. Letzterer öffnet die Einstellungsseite des Browsers mit einem Link zur Deinstallation. Nutzen Sie die verfügbare Option, um die PWA zu deinstallieren.

Wenn Sie in Edge im Menü für weitere Tools die App-Einstellungen auswählen, wird beispielsweise der Tab `edge://apps` geöffnet. Dort werden die installierten Anwendungen aufgelistet, jeweils mit verschiedenen Optionen, darunter `🗑️ Uninstall`.

![App-Einstellungen in MS Edge mit einem Link zur Deinstallation](remove.jpg)

In Chrome können Sie die Liste der Google-Apps und installierten PWAs unter `chrome://apps` anzeigen.

## Siehe auch

- [PWAs in Chrome verwenden: Computer und Android](https://support.google.com/chrome/answer/9658361)
- [Apps in Microsoft Edge installieren, verwalten oder deinstallieren](https://support.microsoft.com/en-us/edge/install-manage-or-uninstall-apps-in-microsoft-edge)
