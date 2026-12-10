---
title: Permissions API
slug: Web/API/Permissions_API
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{DefaultAPISidebar("Permissions API")}}{{AvailableInWorkers}}

Die **Permissions API** bietet eine einheitliche, programmatische Möglichkeit, den Status von API-Berechtigungen abzufragen, die dem aktuellen Kontext zugeordnet sind, beispielsweise einer Webseite oder einem Worker.
Mit ihr lässt sich beispielsweise feststellen, ob die Berechtigung für den Zugriff auf eine bestimmte Funktion oder API erteilt oder verweigert wurde oder ob eine ausdrückliche Zustimmung der Benutzer erforderlich ist.

## Konzepte und Verwendung

In der Vergangenheit handhabten verschiedene APIs ihre Berechtigungen uneinheitlich: Die [Notifications API](/de/docs/Web/API/Notifications_API) stellte beispielsweise eigene Methoden zum Anfordern von Berechtigungen und zum Prüfen ihres Status bereit, die [Geolocation API](/de/docs/Web/API/Geolocation) hingegen nicht.
Die Permissions API stellt Entwicklern Werkzeuge zur Verfügung, mit denen sie eine einheitliche Benutzererfahrung beim Umgang mit Berechtigungen schaffen können.

Die über diese API ermittelten Berechtigungen berücksichtigen sämtliche Sicherheitseinschränkungen des Kontexts. Dazu gehören Anforderungen an einen sicheren Kontext für die Nutzung einer API, für das Dokument geltende [Permissions-Policy](/de/docs/Web/HTTP/Reference/Headers/Permissions-Policy)-Einschränkungen, Anforderungen an eine Benutzerinteraktion und Aufforderungen zur Zustimmung.
Ist eine API beispielsweise durch eine Permissions-Policy eingeschränkt, wird `denied` als Berechtigungsstatus zurückgegeben und die Benutzer werden nicht um Zugriff gebeten.

Die Eigenschaft `permissions` ist auf dem Objekt [`Navigator`](/de/docs/Web/API/Navigator) sowohl im normalen Browserkontext als auch im Worker-Kontext ([`WorkerNavigator`](/de/docs/Web/API/WorkerNavigator)) verfügbar. Damit können Berechtigungen auch innerhalb von Workern geprüft werden. Die Eigenschaft gibt ein [`Permissions`](/de/docs/Web/API/Permissions)-Objekt zurück, das Zugriff auf die Funktionen der Permissions API bietet.

Mit diesem Objekt können Sie die Methode [`Permissions.query()`](/de/docs/Web/API/Permissions/query) verwenden. Sie gibt ein Promise zurück, das mit dem [`PermissionStatus`](/de/docs/Web/API/PermissionStatus) für eine bestimmte API erfüllt wird.

### Berechtigung anfordern

Wenn der Berechtigungsstatus `prompt` lautet, müssen die Benutzer eine Aufforderung bestätigen, um den Zugriff auf die Funktion zu gewähren.

Welcher Mechanismus diese Aufforderung auslöst, hängt von der jeweiligen API ab und ist nicht Teil der Permissions API.
In der Regel wird sie ausgelöst, wenn Code eine Methode zum Zugriff auf die Funktion oder zu deren Aktivierung aufruft oder Benachrichtigungen von der Funktion registriert, die anschließend auf sie zugreifen.

Beachten Sie, dass nicht alle Funktionen eine solche Aufforderung erfordern.
Eine Berechtigung kann durch eine `Permission Policy`, implizit durch eine {{Glossary("transient_activation", "vorübergehende Aktivierung")}} oder durch einen anderen Mechanismus erteilt werden.

### Berechtigung widerrufen

Das Widerrufen von Berechtigungen wird nicht von der API verwaltet.
Es wurde zwar eine Methode [`Permissions.revoke()`](/de/docs/Web/API/Permissions/revoke) vorgeschlagen, sie wurde jedoch inzwischen aus den Browsern entfernt, in denen sie implementiert war.

Benutzer können Berechtigungen für bestimmte Websites über die Browsereinstellungen manuell entfernen:

- **Firefox**: _Hamburger-Menü > Einstellungen > Datenschutz & Sicherheit > Berechtigungen_ (wählen Sie anschließend für die betreffende Berechtigung die Schaltfläche **Einstellungen**).
- **Chrome**: _Hamburger-Menü > Einstellungen > Erweiterte Einstellungen anzeigen_. Klicken Sie im Abschnitt _Datenschutz_ auf _Inhaltseinstellungen_. Suchen Sie im daraufhin angezeigten Dialogfeld den Abschnitt _Standort_ und wählen Sie _Nachfragen, wenn eine Website versucht, …_. Klicken Sie abschließend auf _Ausnahmen verwalten_ und entfernen Sie die Berechtigungen, die Sie den betreffenden Websites erteilt haben.

### APIs mit Berechtigungsabfrage

Der Berechtigungsstatus lässt sich nicht für alle APIs über die Permissions API abfragen.
Die folgende Liste von APIs, deren Berechtigungsstatus abgefragt werden kann, ist nicht vollständig:

- [Background Synchronization API](/de/docs/Web/API/Background_Synchronization_API): `background-sync` (sollte immer erteilt sein)
- [Clipboard API](/de/docs/Web/API/Clipboard_API#security_considerations): `clipboard-read`, `clipboard-write`
- [Compute Pressure API](/de/docs/Web/API/Compute_Pressure_API): `compute-pressure`
- [Geolocation API](/de/docs/Web/API/Geolocation_API#security_considerations): `geolocation`
- [Local Font Access API](/de/docs/Web/API/Local_Font_Access_API): `local-fonts`
- [Local Network Access](/de/docs/Web/Security/Defenses/Local_network_access): `local-network`, `loopback-network`. Die ältere Berechtigung `local-network-access` wird weiterhin als Alias für diese genauer abgestuften Berechtigungen unterstützt.
- [Media Capture and Streams API](/de/docs/Web/API/Media_Capture_and_Streams_API): `microphone`, `camera`
- [Notifications API](/de/docs/Web/API/Notifications_API): `notifications`
- [Web-based Payment Handler API](/de/docs/Web/API/Web-Based_Payment_Handler_API): `payment-handler`
- Installations-API für {{Glossary("Progressive_web_apps", "Progressive Web-Apps (PWA)")}} ([`Navigator.install()`](/de/docs/Web/API/Navigator/install)): `web-app-installation`
- [Push API](/de/docs/Web/API/Push_API): `push`
- [Screen Capture API](/de/docs/Web/API/Screen_Capture_API): `captured-surface-control`, `display-capture`
- [Screen Wake Lock API](/de/docs/Web/API/Screen_Wake_Lock_API): `screen-wake-lock`
- [Sensor APIs](/de/docs/Web/API/Sensor_APIs): `accelerometer`, `gyroscope`, `magnetometer`, `ambient-light-sensor`
- [Storage Access API](/de/docs/Web/API/Storage_Access_API): `storage-access`, `top-level-storage-access`
- [Storage API](/de/docs/Web/API/Storage_API): `persistent-storage`
- [Web Bluetooth API](/de/docs/Web/API/Web_Bluetooth_API): `bluetooth`
- [Web MIDI API](/de/docs/Web/API/Web_MIDI_API): `midi`
- [Web Periodic Background Synchronization API](/de/docs/Web/API/Web_Periodic_Background_Synchronization_API): `periodic-background-sync`
- [Window Management API](/de/docs/Web/API/Window_Management_API): `window-management`

## Schnittstellen

- [`Permissions`](/de/docs/Web/API/Permissions)
  - : Stellt die Kernfunktionen der Permissions API bereit, beispielsweise Methoden zum Abfragen und Widerrufen von Berechtigungen.
- [`PermissionStatus`](/de/docs/Web/API/PermissionStatus)
  - : Ermöglicht den Zugriff auf den aktuellen Status einer Berechtigung und stellt einen Event-Handler bereit, der auf Änderungen des Berechtigungsstatus reagiert.

### Erweiterungen anderer Schnittstellen

- [`Navigator.permissions`](/de/docs/Web/API/Navigator/permissions) und [`WorkerNavigator.permissions`](/de/docs/Web/API/WorkerNavigator/permissions) {{ReadOnlyInline}}
  - : Ermöglichen den Zugriff auf das [`Permissions`](/de/docs/Web/API/Permissions)-Objekt aus dem Hauptkontext beziehungsweise dem Worker-Kontext.

## Beispiele

Wir haben ein Beispiel namens „Location Finder“ erstellt.
Sie können [das Beispiel direkt ausprobieren](https://chrisdavidmills.github.io/location-finder-permissions-api/), [den Quellcode auf GitHub ansehen](https://github.com/chrisdavidmills/location-finder-permissions-api/tree/gh-pages) oder in unserem Artikel [Die Permissions API verwenden](/de/docs/Web/API/Permissions_API/Using_the_Permissions_API) mehr über die Funktionsweise erfahren.

Das [Beispiel zu `Permissions.query()`](/de/docs/Web/API/Permissions/query#test_support_for_various_permissions) zeigt außerdem Code, der die meisten Berechtigungen im aktuellen Browser prüft und das Ergebnis protokolliert.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Die Permissions API verwenden](/de/docs/Web/API/Permissions_API/Using_the_Permissions_API)
- [Mit der Permissions API ermitteln, wie häufig Benutzer den Kamerazugriff erlauben oder verweigern](https://blog.addpipe.com/using-permissions-api-to-detect-getusermedia-responses/)
- [`Notification.permission`](/de/docs/Web/API/Notification/permission_static)
- [Datenschutz, Berechtigungen und Informationssicherheit](/de/docs/Web/Privacy)
