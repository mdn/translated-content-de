---
title: Benutzeraktivierung
slug: Web/Security/Defenses/User_activation
l10n:
  sourceCommit: a6ffd8652853633f4563bc8a653f200818d3b793
---

Damit Anwendungen APIs nicht missbrauchen können, deren unerwünschte Verwendung die Benutzererfahrung beeinträchtigt, lassen sich manche APIs nur verwenden, wenn sich der Benutzer in einem „aktiven Interaktionszustand“ befindet. Das bedeutet, dass er gerade mit der Webseite interagiert oder mindestens einmal mit ihr interagiert hat.
Browser beschränken den Zugriff auf sensible APIs, etwa für Pop-ups, den Vollbildmodus oder Vibrationen, auf aktive Benutzerinteraktionen. So verhindern sie, dass bösartige Skripte diese Funktionen missbrauchen.
Diese Seite listet Funktionen der Webplattform auf, die erst nach einer Benutzeraktivierung verfügbar sind.

Eine Benutzeraktivierung bedeutet, dass der Benutzer gerade mit der Seite interagiert oder zu einem früheren Zeitpunkt mit ihr interagiert hat (bei einer dauerhaften Aktivierung kann es auch eine vorherige Seite desselben Ursprungs gewesen sein).
Typischerweise handelt es sich dabei um einen Klick auf eine Schaltfläche oder eine andere Interaktion mit der Benutzeroberfläche.

Genauer gesagt ist ein _aktivierungsauslösendes Eingabeereignis_ ein Ereignis, das:

- das Attribut [`isTrusted`](/de/docs/Web/API/Event/isTrusted) mit dem Wert `true` hat und
- einem der folgenden Typen angehört:
  - [`keydown`](/de/docs/Web/API/Element/keydown_event) (ausgenommen die Taste <kbd>Esc</kbd>, vom Browser reservierte Tastenkombinationen und bestimmte Tasten, die keine Benutzeraktivierung auslösen und je nach Tastatur variieren, etwa <kbd>Caps Lock</kbd>, <kbd>Num Lock</kbd> und <kbd>Print Screen</kbd>. Das Verhalten kann sich je nach Browser unterscheiden.)

  - [`mousedown`](/de/docs/Web/API/Element/mousedown_event)
  - [`pointerdown`](/de/docs/Web/API/Element/pointerdown_event) (wenn `pointerType` „mouse“ ist)
  - [`pointerup`](/de/docs/Web/API/Element/pointerup_event) (wenn `pointerType` nicht „mouse“ ist)
  - [`touchend`](/de/docs/Web/API/Element/touchend_event)

Wenn eine Aktivierung ausgelöst wurde, unterscheidet der Browser zwischen zwei Arten von Benutzeraktivierungszuständen eines Fensters: dauerhaft und vorübergehend.

## Vergleich zwischen vorübergehender und dauerhafter Aktivierung

Der Unterschied zwischen vorübergehender und dauerhafter Aktivierung besteht darin, dass die vorübergehende Aktivierung nur kurze Zeit anhält und in manchen Fällen durch die Nutzung einer geschützten Funktion verbraucht (deaktiviert) werden kann. Die dauerhafte Aktivierung bleibt dagegen bis zum Ende der Sitzung bestehen.

Wenn Funktionen eine vorübergehende Aktivierung voraussetzen, sind sie nur verfügbar, wenn sie unmittelbar durch einen Benutzer ausgelöst werden.
Eine dauerhafte Aktivierung wird hingegen vor allem verwendet, um Funktionen einzuschränken, die nicht automatisch beim Laden der Seite ausgelöst werden sollten, etwa Pop-ups.

## Vorübergehende Aktivierung

Eine {{Glossary("Transient_activation", "vorübergehende Aktivierung")}} ist ein Fensterzustand, der anzeigt, dass ein Benutzer kürzlich eine Schaltfläche betätigt oder eine andere Interaktion ausgeführt hat.
Die vorübergehende Aktivierung läuft nach einer bestimmten Zeit ab, sofern sie nicht durch eine weitere Interaktion erneuert wird. Sie kann außerdem durch einige APIs (etwa [`Window.open()`](/de/docs/Web/API/Window/open)) verbraucht werden.

APIs, die eine vorübergehende Aktivierung erfordern (Liste nicht vollständig):

- [`Clients.openWindow()`](/de/docs/Web/API/Clients/openWindow)
- [`Clipboard.read()`](/de/docs/Web/API/Clipboard/read)
- [`Clipboard.readText()`](/de/docs/Web/API/Clipboard/readText)
- [`Clipboard.write()`](/de/docs/Web/API/Clipboard/write)
- [`Clipboard.writeText()`](/de/docs/Web/API/Clipboard/writeText)
- [`ContactsManager.select()`](/de/docs/Web/API/ContactsManager/select)
- [`Document.requestStorageAccess()`](/de/docs/Web/API/Document/requestStorageAccess)
- [`DocumentPictureInPicture.requestWindow()`](/de/docs/Web/API/DocumentPictureInPicture/requestWindow)
- [`Element.requestFullScreen()`](/de/docs/Web/API/Element/requestFullscreen)
- [`Element.requestPointerLock()`](/de/docs/Web/API/Element/requestPointerLock)
- [`EyeDropper.open()`](/de/docs/Web/API/EyeDropper/open)
- [`HID.requestDevice()`](/de/docs/Web/API/HID/requestDevice)
- [`HTMLInputElement.showPicker()`](/de/docs/Web/API/HTMLInputElement/showPicker)
- [`HTMLSelectElement.showPicker()`](/de/docs/Web/API/HTMLSelectElement/showPicker)
- [`HTMLVideoElement.requestPictureInPicture()`](/de/docs/Web/API/HTMLVideoElement/requestPictureInPicture)
- [`IdleDetector.requestPermission()`](/de/docs/Web/API/IdleDetector/requestPermission_static)
- [`Keyboard.lock()`](/de/docs/Web/API/Keyboard/lock)
- [`LanguageModel.create()`](/de/docs/Web/API/LanguageModel/create_static)
- [`MediaDevices.getDisplayMedia()`](/de/docs/Web/API/MediaDevices/getDisplayMedia)
- `MediaDevices.getViewportMedia()`
- [`MediaDevices.selectAudioOutput()`](/de/docs/Web/API/MediaDevices/selectAudioOutput)
- `MediaStreamTrack.sendCaptureAction()`
- [`Navigator.share()`](/de/docs/Web/API/Navigator/share)
- [`PaymentRequest.show()`](/de/docs/Web/API/PaymentRequest/show)
- [`PresentationRequest.start()`](/de/docs/Web/API/PresentationRequest/start)
- [`RemotePlayback.prompt()`](/de/docs/Web/API/RemotePlayback/prompt)
- [`Serial.requestPort()`](/de/docs/Web/API/Serial/requestPort)
- [`USB.requestDevice()`](/de/docs/Web/API/USB/requestDevice)
- [`Window.getScreenDetails()`](/de/docs/Web/API/Window/getScreenDetails)
- [`Window.open()`](/de/docs/Web/API/Window/open)
- [`Window.queryLocalFonts()`](/de/docs/Web/API/Window/queryLocalFonts)
- [`Window.showDirectoryPicker()`](/de/docs/Web/API/Window/showDirectoryPicker)
- [`Window.showOpenFilePicker()`](/de/docs/Web/API/Window/showOpenFilePicker)
- [`Window.showSaveFilePicker()`](/de/docs/Web/API/Window/showSaveFilePicker)
- [`WindowClient.focus()`](/de/docs/Web/API/WindowClient/focus)
- [`XRSystem.requestSession()`](/de/docs/Web/API/XRSystem/requestSession)

## Dauerhafte Aktivierung

Eine {{Glossary("Sticky_activation", "dauerhafte Aktivierung")}} ist ein Fensterzustand, der anzeigt, dass ein Benutzer irgendwann während der Sitzung eine Schaltfläche betätigt, ein Menü verwendet oder eine andere Interaktion ausgeführt hat.
Anders als die vorübergehende Aktivierung wird sie nach ihrem erstmaligen Eintreten nicht zurückgesetzt.
Die Aktivierung kann auch von der vorherigen Seite im selben Tab oder Frame übernommen werden, wenn diese Seite denselben {{Glossary("Origin", "Ursprung")}} hatte und eine dauerhafte Aktivierung vorlag.

APIs, die eine dauerhafte Aktivierung erfordern (Liste nicht vollständig):

- [`beforeunload`](/de/docs/Web/API/Window/beforeunload_event)-Ereignis
- [`Navigator.vibrate()`](/de/docs/Web/API/Navigator/vibrate)
- [`VirtualKeyboard.show()`](/de/docs/Web/API/VirtualKeyboard/show)
- Automatische Wiedergabe mit den [Media- und Web-Audio-APIs](/de/docs/Web/Media/Guides/Autoplay) (insbesondere bei [`AudioContexts`](/de/docs/Web/API/AudioContext)).
- [`clipboardchange`](/de/docs/Web/API/Clipboard/clipboardchange_event)-Ereignisse (diese können auch aktiviert werden, wenn der Benutzer die Berechtigung `clipboard-read` erteilt).

## UserActivation API

Um programmgesteuert festzustellen, ob für ein Fenster eine dauerhafte oder vorübergehende Benutzeraktivierung vorliegt, stellt die [`UserActivation`](/de/docs/Web/API/UserActivation) API zwei Eigenschaften bereit, die über [`navigator.userActivation`](/de/docs/Web/API/Navigator/userActivation) verfügbar sind:

- [`UserActivation.hasBeenActive`](/de/docs/Web/API/UserActivation/hasBeenActive) gibt an, ob für das Fenster eine dauerhafte Benutzeraktivierung vorliegt.
- [`UserActivation.isActive`](/de/docs/Web/API/UserActivation/isActive) gibt an, ob für das Fenster eine vorübergehende Benutzeraktivierung vorliegt.

## Siehe auch

- {{Glossary("Transient_activation", "Vorübergehende Aktivierung")}}
- {{Glossary("Sticky_activation", "Dauerhafte Aktivierung")}}
- [`UserActivation`](/de/docs/Web/API/UserActivation) API
- [Auf sichere Kontexte beschränkte Funktionen](/de/docs/Web/Security/Defenses/Secure_Contexts/features_restricted_to_secure_contexts)
