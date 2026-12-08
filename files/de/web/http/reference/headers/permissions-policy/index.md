---
title: Permissions-Policy header
short-title: Permissions-Policy
slug: Web/HTTP/Reference/Headers/Permissions-Policy
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{SeeCompatTable}}

Der HTTP-{{Glossary("response_header", "Response-Header")}} **`Permissions-Policy`** bietet einen Mechanismus, mit dem sich die Nutzung von Browser-Funktionen in einem Dokument oder in darin enthaltenen {{HTMLElement("iframe")}}-Elementen erlauben oder untersagen lässt.

Verstöße gegen eine Richtlinie können über die [Reporting API](/de/docs/Web/API/Reporting_API) gemeldet werden.
Berichte können an einen Server gesendet werden, dessen Name im direktivenspezifischen Parameter `report-to` angegeben ist, oder andernfalls an den Server-Endpunkt mit dem Namen `"default"`. Die Zuordnung von Endpunktnamen zu URLs wird über den HTTP-Response-Header {{HTTPHeader("Reporting-Endpoints")}} festgelegt.
Berichte lassen sich auch auf der Seite, für die die Richtlinie durchgesetzt wird, mit einem [`ReportingObserver`](/de/docs/Web/API/ReportingObserver) beobachten.
Das Berichtsformat und weitere Einzelheiten sind unter [`PermissionsPolicyViolationReport`](/de/docs/Web/API/PermissionsPolicyViolationReport) beschrieben.

Weitere Informationen finden Sie im Hauptartikel zur [Permissions Policy](/de/docs/Web/HTTP/Guides/Permissions_Policy).

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">Header-Typ</th>
      <td>{{Glossary("Response_header", "Response-Header")}}</td>
    </tr>
  </tbody>
</table>

## Syntax

```http
# Single directive
Permissions-Policy: <directive>=<allowlist>

# Single directive with reporting endpoint
Permissions-Policy: <directive>=<allowlist>;report-to=<endpoint>

# Multiple directives, with and without server reporting endpoints
Permissions-Policy: <directive>=<allowlist>, <directive>=<allowlist>;report-to=<endpoint>, ...
```

Mit dem Header können Allowlists für eine oder mehrere Direktiven festgelegt werden. Optional kann für jede Direktive ein `report-to`-Parameter angegeben werden, der den Server-Endpunkt für Berichte über Richtlinienverstöße bestimmt.
Die Einträge für die einzelnen Direktiven werden durch Kommas getrennt.

- `<directive>`
  - : Die Permissions-Policy-Direktive, auf die die `allowlist` angewendet werden soll. Eine Liste der zulässigen Direktivenamen finden Sie unter [Direktiven](#direktiven).
- `<allowlist>`
  - : Eine Allowlist ist eine Liste von Origins, die einen oder mehrere der folgenden Werte in Klammern enthält, getrennt durch Leerzeichen:
    - `*` (Wildcard)
      - : Die Funktion ist in diesem Dokument und in allen verschachtelten Browsing-Kontexten (`<iframe>`-Elementen) unabhängig von deren Origin erlaubt.
    - `()` (leere Allowlist)
      - : Die Funktion ist in Browsing-Kontexten auf oberster Ebene und in verschachtelten Browsing-Kontexten deaktiviert. Der entsprechende Wert für das `allow`-Attribut eines `<iframe>`-Elements ist `'none'`.
    - `self`
      - : Die Funktion ist in diesem Dokument und ausschließlich in verschachtelten Browsing-Kontexten (`<iframe>`-Elementen) mit derselben Origin erlaubt. In Cross-Origin-Dokumenten innerhalb verschachtelter Browsing-Kontexte ist sie nicht erlaubt. `self` kann als Kurzform für `https://your-site.example.com` betrachtet werden. Der entsprechende Wert für das `allow`-Attribut eines `<iframe>`-Elements ist `self`.
    - `src`
      - : Die Funktion ist in diesem `<iframe>`-Element erlaubt, solange das darin geladene Dokument dieselbe Origin hat wie die URL in seinem {{HTMLElement('iframe','src','#Attributes')}}-Attribut. Dieser Wert wird nur im `allow`-Attribut eines `<iframe>`-Elements verwendet und ist der _Standardwert_ für eine Funktion, die ohne expliziten Allowlist-Wert aufgeführt wird. Beispielsweise ist `allow="geolocation"` gleichbedeutend mit `allow="geolocation 'src'"`.
    - `"<origin>"`
      - : Die Funktion ist für bestimmte Origins erlaubt (beispielsweise `"https://a.example.com"`). Origins sollten durch Leerzeichen getrennt werden. Beachten Sie, dass Origins in `allow`-Attributen von `<iframe>`-Elementen nicht in Anführungszeichen stehen.

    Die Werte `*` und `()` dürfen nur einzeln verwendet werden, während `self` und `src` mit einer oder mehreren Origins kombiniert werden können.

    > [!NOTE]
    > Direktiven haben eine Standard-Allowlist, die gilt, wenn die Direktive nicht ausdrücklich in einer Richtlinie aufgeführt ist. Den jeweiligen Standardwert finden Sie auf der [Referenzseite der Direktive](#direktiven).
    > Unter [Standard-Allowlists](/de/docs/Web/HTTP/Guides/Permissions_Policy#default_allowlists) erfahren Sie, wie dies mit dem `Permissions-Policy`-Header und dem `allow`-Attribut von `<iframe>`-Elementen zusammenwirkt.

- `report-to=<endpoint>` {{optional_inline}}
  - : Mit dem Parameter `report-to` kann der Name eines Reporting-Endpunkts angegeben werden, an den Berichte bei einem Verstoß gegen die zugehörige Direktive gesendet werden.
    Der Name des Endpunkts und die zugehörige URL müssen in einem separaten HTTP-Response-Header {{HTTPHeader("Reporting-Endpoints")}} angegeben werden.

    Wird der Parameter weggelassen, werden Berichte an den [Reporting-Endpunkt `default`](/de/docs/Web/HTTP/Reference/Headers/Reporting-Endpoints#default_reporting_endpoint) gesendet, sofern dieser definiert ist.
    Weitere Informationen finden Sie unter [Reporting API](/de/docs/Web/API/Reporting_API).

Wo dies unterstützt wird, können Sie Wildcards in Origins einer Permissions Policy verwenden.
So müssen Sie nicht mehrere Subdomains einzeln in einer Allowlist angeben, sondern können sie mit einer Wildcard in einer einzigen Origin erfassen.

Statt:

```http
("https://example.com" "https://a.example.com" "https://b.example.com" "https://c.example.com")
```

können Sie Folgendes angeben:

```http
("https://example.com" "https://*.example.com")
```

> [!NOTE]
> `"https://*.example.com"` stimmt nicht mit `"https://example.com"` überein.

## Direktiven

- {{httpheader('Permissions-Policy/accelerometer','accelerometer')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument über die [`Accelerometer`](/de/docs/Web/API/Accelerometer)-Schnittstelle Informationen zur Beschleunigung des Geräts erfassen darf.

- {{httpheader('Permissions-Policy/ambient-light-sensor','ambient-light-sensor')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument über die [`AmbientLightSensor`](/de/docs/Web/API/AmbientLightSensor)-Schnittstelle Informationen zur Helligkeit in der Umgebung des Geräts erfassen darf.

- {{httpheader("Permissions-Policy/aria-notify", "aria-notify")}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument mit der Methode [`ariaNotify()`](/de/docs/Web/API/Document/ariaNotify) Mitteilungen für {{Glossary("screen_reader", "Screenreader")}} auslösen darf.

- {{httpheader('Permissions-Policy/attribution-reporting','attribution-reporting')}} {{deprecated_inline}} {{non-standard_inline}}
  - : Steuert, ob das aktuelle Dokument die [Attribution Reporting API](/de/docs/Web/API/Attribution_Reporting_API) verwenden darf.

- {{httpheader('Permissions-Policy/autoplay','autoplay')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument über die [`HTMLMediaElement`](/de/docs/Web/API/HTMLMediaElement)-Schnittstelle angeforderte Medien automatisch abspielen darf. Wenn diese Richtlinie deaktiviert ist und keine Benutzerinteraktion stattgefunden hat, wird die von [`HTMLMediaElement.play()`](/de/docs/Web/API/HTMLMediaElement/play) zurückgegebene {{jsxref("Promise")}} mit einer `NotAllowedError`-[`DOMException`](/de/docs/Web/API/DOMException) zurückgewiesen. Das autoplay-Attribut von {{HTMLElement("audio")}}- und {{HTMLElement("video")}}-Elementen wird ignoriert.

- {{httpheader('Permissions-Policy/bluetooth','bluetooth')}} {{Experimental_Inline}}
  - : Steuert, ob die [Web Bluetooth API](/de/docs/Web/API/Web_Bluetooth_API) verwendet werden darf. Wenn diese Richtlinie deaktiviert ist, geben die Methoden des von [`Navigator.bluetooth`](/de/docs/Web/API/Navigator/bluetooth) zurückgegebenen [`Bluetooth`](/de/docs/Web/API/Bluetooth)-Objekts entweder `false` zurück oder weisen die zurückgegebene {{JSxRef("Promise")}} mit einer `SecurityError`-[`DOMException`](/de/docs/Web/API/DOMException) zurück.

- {{httpheader('Permissions-Policy/browsing-topics','browsing-topics')}} {{deprecated_inline}} {{non-standard_inline}}
  - : Steuert den Zugriff auf die [Topics API](/de/docs/Web/API/Topics_API). Wenn eine Richtlinie die Verwendung der Topics API ausdrücklich untersagt, schlagen alle Versuche, die Methode [`Document.browsingTopics()`](/de/docs/Web/API/Document/browsingTopics) aufzurufen oder eine Anfrage mit einem {{httpheader("Sec-Browsing-Topics")}}-Header zu senden, mit einer `NotAllowedError`-[`DOMException`](/de/docs/Web/API/DOMException) fehl.

- {{httpheader('Permissions-Policy/camera', 'camera')}} {{experimental_inline}}
  - : Steuert, ob das aktuelle Dokument Videoeingabegeräte verwenden darf.
    Wenn die Berechtigung nicht erteilt ist, wird die von [`getUserMedia()`](/de/docs/Web/API/MediaDevices/getUserMedia) zurückgegebene {{jsxref("Promise")}} mit einer `NotAllowedError`-[`DOMException`](/de/docs/Web/API/DOMException) zurückgewiesen.

- {{HTTPHeader('Permissions-Policy/captured-surface-control', 'captured-surface-control')}} {{experimental_inline}}
  - : Steuert, ob das Dokument die [Captured Surface Control API](/de/docs/Web/API/Screen_Capture_API/Captured_Surface_Control) verwenden darf.
    Wenn die Berechtigung nicht erteilt ist, wird die von den Hauptmethoden der API zurückgegebene Promise mit einer `NotAllowedError`-[`DOMException`](/de/docs/Web/API/DOMException) zurückgewiesen.

- {{HTTPHeader('Permissions-Policy/ch-ua-high-entropy-values', 'ch-ua-high-entropy-values')}} {{experimental_inline}}
  - : Steuert, ob das Dokument mit der Methode [`NavigatorUAData.getHighEntropyValues()`](/de/docs/Web/API/NavigatorUAData/getHighEntropyValues) hochentropische User-Agent-Daten abrufen darf.
    Wenn die Berechtigung nicht erteilt ist, gibt die Methode nur die niedrigentropischen Daten `brands`, `mobile` und `platform` zurück.

- {{httpheader("Permissions-Policy/clipboard-read", "clipboard-read")}} {{non-standard_inline}} {{experimental_inline}}
  - : Steuert, ob das aktuelle Dokument mit den Methoden [`read()`](/de/docs/Web/API/Clipboard/read) und [`readText()`](/de/docs/Web/API/Clipboard/readText) der [Clipboard API](/de/docs/Web/API/Clipboard_API) ohne weitere Benutzerberechtigung Daten aus der Systemzwischenablage lesen darf.

- {{httpheader("Permissions-Policy/clipboard-write", "clipboard-write")}} {{non-standard_inline}} {{experimental_inline}}
  - : Steuert, ob das aktuelle Dokument mit den Methoden [`write()`](/de/docs/Web/API/Clipboard/write) und [`writeText()`](/de/docs/Web/API/Clipboard/writeText) der [Clipboard API](/de/docs/Web/API/Clipboard_API) ohne weitere Benutzerberechtigung Daten in die Systemzwischenablage schreiben darf.

- {{httpheader('Permissions-Policy/compute-pressure','compute-pressure')}} {{Experimental_Inline}}
  - : Steuert den Zugriff auf die [Compute Pressure API](/de/docs/Web/API/Compute_Pressure_API).

- {{httpheader('Permissions-Policy/cross-origin-isolated','cross-origin-isolated')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument als [Cross-Origin-isoliert](/de/docs/Web/API/Window/crossOriginIsolated) behandelt werden kann.

- {{HTTPHeader('Permissions-Policy/deferred-fetch', 'deferred-fetch')}} {{experimental_inline}}
  - : Steuert die Zuweisung des [`fetchLater()`-Kontingents](/de/docs/Web/API/Fetch_API/Using_Deferred_Fetch#quotas) der Origin auf oberster Ebene.

- {{HTTPHeader('Permissions-Policy/deferred-fetch-minimal', 'deferred-fetch-minimal')}} {{experimental_inline}}
  - : Steuert die Zuweisung des gemeinsam genutzten [`fetchLater()`-Kontingents](/de/docs/Web/API/Fetch_API/Using_Deferred_Fetch#quotas) für Cross-Origin-Subframes.

- {{HTTPHeader('Permissions-Policy/display-capture', 'display-capture')}} {{experimental_inline}}
  - : Steuert, ob das aktuelle Dokument mit der Methode [`getDisplayMedia()`](/de/docs/Web/API/MediaDevices/getDisplayMedia) Bildschirminhalte erfassen darf. Wenn diese Richtlinie deaktiviert ist, wird die von `getDisplayMedia()` zurückgegebene Promise mit einer `NotAllowedError`-[`DOMException`](/de/docs/Web/API/DOMException) zurückgewiesen, falls keine Berechtigung zum Erfassen der Bildschirminhalte erteilt wird.

- {{httpheader('Permissions-Policy/encrypted-media', 'encrypted-media')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument die [Encrypted Media Extensions API](/de/docs/Web/API/Encrypted_Media_Extensions_API) (EME) verwenden darf. Wenn diese Richtlinie deaktiviert ist, wird die von [`Navigator.requestMediaKeySystemAccess()`](/de/docs/Web/API/Navigator/requestMediaKeySystemAccess) zurückgegebene {{jsxref("Promise")}} mit einer `SecurityError`-[`DOMException`](/de/docs/Web/API/DOMException) zurückgewiesen.

- {{httpheader('Permissions-Policy/fullscreen','fullscreen')}} {{experimental_inline}}
  - : Steuert, ob das aktuelle Dokument [`Element.requestFullscreen()`](/de/docs/Web/API/Element/requestFullscreen) verwenden darf. Wenn diese Richtlinie deaktiviert ist, wird die zurückgegebene {{JSxRef("Promise")}} mit einem {{JSxRef("TypeError")}} zurückgewiesen.

- {{httpheader('Permissions-Policy/gamepad','gamepad')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument die [Gamepad API](/de/docs/Web/API/Gamepad_API) verwenden darf.
    Wenn diese Richtlinie deaktiviert ist, lösen Aufrufe von [`Navigator.getGamepads()`](/de/docs/Web/API/Navigator/getGamepads) eine `SecurityError`-[`DOMException`](/de/docs/Web/API/DOMException) aus. Die Ereignisse [`gamepadconnected`](/de/docs/Web/API/Window/gamepadconnected_event) und [`gamepaddisconnected`](/de/docs/Web/API/Window/gamepaddisconnected_event) werden nicht ausgelöst.

- {{httpheader('Permissions-Policy/geolocation','geolocation')}} {{experimental_inline}}
  - : Steuert, ob das aktuelle Dokument die [`Geolocation`](/de/docs/Web/API/Geolocation)-Schnittstelle verwenden darf. Wenn diese Richtlinie deaktiviert ist, bewirken Aufrufe von [`getCurrentPosition()`](/de/docs/Web/API/Geolocation/getCurrentPosition) und [`watchPosition()`](/de/docs/Web/API/Geolocation/watchPosition), dass die Callbacks dieser Funktionen mit einem [`GeolocationPositionError`](/de/docs/Web/API/GeolocationPositionError) mit dem Code `PERMISSION_DENIED` aufgerufen werden.

- {{httpheader('Permissions-Policy/gyroscope','gyroscope')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument über die [`Gyroscope`](/de/docs/Web/API/Gyroscope)-Schnittstelle Informationen zur Ausrichtung des Geräts erfassen darf.

- {{httpheader('Permissions-Policy/hid','hid')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument die [WebHID API](/de/docs/Web/API/WebHID_API) verwenden darf, um Verbindungen zu ungewöhnlichen Eingabegeräten wie alternativen Tastaturen oder Gamepads herzustellen.

- {{httpheader('Permissions-Policy/identity-credentials-get','identity-credentials-get')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument die [Federated Credential Management API (FedCM)](/de/docs/Web/API/FedCM_API) verwenden darf.

- {{httpheader('Permissions-Policy/idle-detection','idle-detection')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument mit der [Idle Detection API](/de/docs/Web/API/Idle_Detection_API) erkennen darf, ob Benutzer mit ihren Geräten interagieren, beispielsweise um in Chat-Anwendungen den Status „verfügbar“ oder „abwesend“ zu melden.

- {{httpheader("Permissions-Policy/language-detector", "language-detector")}} {{Experimental_Inline}}
  - : Steuert den Zugriff auf die Spracherkennungsfunktion der [Translator and Language Detector APIs](/de/docs/Web/API/Translator_and_Language_Detector_APIs).

- {{httpheader("Permissions-Policy/language-model", "language-model")}} {{Experimental_Inline}}
  - : Steuert den Zugriff auf die [Prompt API](/de/docs/Web/API/Prompt_API).

- {{httpheader('Permissions-Policy/local-fonts','local-fonts')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument mit der Methode [`Window.queryLocalFonts()`](/de/docs/Web/API/Window/queryLocalFonts) Daten über die lokal installierten Schriftarten des Benutzers erfassen darf (siehe auch die [Local Font Access API](/de/docs/Web/API/Local_Font_Access_API)).

- {{httpheader('Permissions-Policy/local-network','local-network')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument Netzwerkanfragen an lokale Adressen senden darf.

- {{httpheader('Permissions-Policy/local-network-access','local-network-access')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument Netzwerkanfragen an lokale Adressen und Loopback-Adressen senden darf. Diese Richtliniendirektive ist ein Alias für die spezifischeren Direktiven `local-network` und `loopback-network`.

- {{httpheader('Permissions-Policy/loopback-network','loopback-network')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument Netzwerkanfragen an Loopback-Adressen senden darf.

- {{httpheader('Permissions-Policy/magnetometer','magnetometer')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument über die [`Magnetometer`](/de/docs/Web/API/Magnetometer)-Schnittstelle Informationen zur Ausrichtung des Geräts erfassen darf.

- {{httpheader('Permissions-Policy/microphone','microphone')}} {{experimental_inline}}
  - : Steuert, ob das aktuelle Dokument Audioeingabegeräte verwenden darf. Wenn diese Richtlinie deaktiviert ist, wird die von [`MediaDevices.getUserMedia()`](/de/docs/Web/API/MediaDevices/getUserMedia) zurückgegebene {{jsxref("Promise")}} mit einer `NotAllowedError`-[`DOMException`](/de/docs/Web/API/DOMException) zurückgewiesen.

- {{httpheader('Permissions-Policy/midi', 'midi')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument die [Web MIDI API](/de/docs/Web/API/Web_MIDI_API) verwenden darf. Wenn diese Richtlinie deaktiviert ist, wird die von [`Navigator.requestMIDIAccess()`](/de/docs/Web/API/Navigator/requestMIDIAccess) zurückgegebene {{jsxref("Promise")}} mit einer `SecurityError`-[`DOMException`](/de/docs/Web/API/DOMException) zurückgewiesen.

- {{httpheader("Permissions-Policy/on-device-speech-recognition", "on-device-speech-recognition")}} {{Experimental_Inline}}
  - : Steuert den Zugriff auf die Funktion zur [Spracherkennung auf dem Gerät](/de/docs/Web/API/Web_Speech_API/Using_the_Web_Speech_API#on-device_speech_recognition) der [Web Speech API](/de/docs/Web/API/Web_Speech_API).

- {{httpheader("Permissions-Policy/otp-credentials", "otp-credentials")}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument mit der [WebOTP API](/de/docs/Web/API/WebOTP_API) ein Einmalpasswort (OTP) aus einer speziell formatierten SMS-Nachricht anfordern darf, die vom Server der Anwendung gesendet wurde, beispielsweise über [`navigator.credentials.get({otp: ..., ...})`](/de/docs/Web/API/CredentialsContainer/get).

- {{httpheader('Permissions-Policy/payment', 'payment')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument die [Payment Request API](/de/docs/Web/API/Payment_Request_API) verwenden darf. Wenn diese Richtlinie aktiviert ist, löst der Konstruktor [`PaymentRequest()`](/de/docs/Web/API/PaymentRequest) eine `SecurityError`-[`DOMException`](/de/docs/Web/API/DOMException) aus.

- {{httpheader('Permissions-Policy/picture-in-picture', 'picture-in-picture')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument ein Video über die entsprechende API im Bild-im-Bild-Modus abspielen darf.

- {{httpheader('Permissions-Policy/private-state-token-issuance','private-state-token-issuance')}} {{Experimental_Inline}}
  - : Steuert die Verwendung von `token-request`-Operationen für [Private State Tokens](/de/docs/Web/API/Private_State_Token_API).

- {{httpheader('Permissions-Policy/private-state-token-redemption','private-state-token-redemption')}} {{Experimental_Inline}}
  - : Steuert die Verwendung von `token-redemption`- und `send-redemption-record`-Operationen für [Private State Tokens](/de/docs/Web/API/Private_State_Token_API).

- {{httpheader("Permissions-Policy/publickey-credentials-create", "publickey-credentials-create")}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument mit der [Web Authentication API](/de/docs/Web/API/Web_Authentication_API) neue Zugangsdaten mit asymmetrischen Schlüsseln erstellen darf, beispielsweise über [`navigator.credentials.create({publicKey: ..., ...})`](/de/docs/Web/API/CredentialsContainer/create).

- {{httpheader("Permissions-Policy/publickey-credentials-get", "publickey-credentials-get")}} {{experimental_inline}}
  - : Steuert, ob das aktuelle Dokument mit der [Web Authentication API](/de/docs/Web/API/Web_Authentication_API) bereits gespeicherte Zugangsdaten mit öffentlichen Schlüsseln abrufen darf, beispielsweise über [`navigator.credentials.get({publicKey: ..., ...})`](/de/docs/Web/API/CredentialsContainer/get).

- {{httpheader('Permissions-Policy/screen-wake-lock', 'screen-wake-lock')}} {{experimental_inline}}
  - : Steuert, ob das aktuelle Dokument mit der [Screen Wake Lock API](/de/docs/Web/API/Screen_Wake_Lock_API) angeben darf, dass der Bildschirm des Geräts nicht ausgeschaltet oder abgedunkelt werden soll.

- {{httpheader('Permissions-Policy/serial','serial')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument die [Web Serial API](/de/docs/Web/API/Web_Serial_API) zur Kommunikation mit seriellen Geräten verwenden darf, die entweder direkt über einen seriellen Anschluss oder über USB- oder Bluetooth-Geräte verbunden sind, die einen seriellen Anschluss emulieren.

- {{httpheader("Permissions-Policy/speaker-selection", "speaker-selection")}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument mit der [Audio Output Devices API](/de/docs/Web/API/Audio_Output_Devices_API) Lautsprecher auflisten und auswählen darf.

- {{httpheader("Permissions-Policy/storage-access", "storage-access")}} {{Experimental_Inline}}
  - : Steuert, ob ein in einem Drittanbieter-Kontext geladenes Dokument, das beispielsweise in ein {{htmlelement("iframe")}} eingebettet ist, mit der [Storage Access API](/de/docs/Web/API/Storage_Access_API) Zugriff auf nicht partitionierte Cookies anfordern darf.

- {{httpheader("Permissions-Policy/translator", "translator")}} {{Experimental_Inline}}
  - : Steuert den Zugriff auf die Übersetzungsfunktion der [Translator and Language Detector APIs](/de/docs/Web/API/Translator_and_Language_Detector_APIs).

- {{httpheader("Permissions-Policy/summarizer", "summarizer")}} {{Experimental_Inline}}
  - : Steuert den Zugriff auf die [Summarizer API](/de/docs/Web/API/Summarizer_API).

- {{httpheader("Permissions-Policy/unload", "unload")}} {{Experimental_Inline}} {{non-standard_inline}}
  - : Steuert, ob das aktuelle Dokument [`unload`](/de/docs/Web/API/Window/unload_event)-Ereignishandler ausführen darf.

- {{httpheader('Permissions-Policy/usb', 'usb')}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument die [WebUSB API](/de/docs/Web/API/WebUSB_API) verwenden darf.

- {{httpheader("Permissions-Policy/web-share", "web-share")}} {{experimental_inline}}
  - : Steuert, ob das aktuelle Dokument [`Navigator.share()`](/de/docs/Web/API/Navigator/share) der [Web Share API](/de/docs/Web/API/Web_Share_API) verwenden darf, um Texte, Links, Bilder und andere Inhalte an vom Benutzer ausgewählte Ziele, beispielsweise mobile Apps, weiterzugeben.

- {{httpheader("Permissions-Policy/window-management", "window-management")}} {{experimental_inline}}
  - : Steuert, ob das aktuelle Dokument die [Window Management API](/de/docs/Web/API/Window_Management_API) verwenden darf, um Fenster auf mehreren Bildschirmen zu verwalten.

- {{httpheader("Permissions-Policy/xr-spatial-tracking", "xr-spatial-tracking")}} {{Experimental_Inline}}
  - : Steuert, ob das aktuelle Dokument die [WebXR Device API](/de/docs/Web/API/WebXR_Device_API) verwenden darf, um mit einer WebXR-Sitzung zu interagieren.

## Beispiele

### Grundlegende Verwendung

#### Permissions-Policy-Header

Um allen Origins Zugriff auf Geolocation zu gewähren, verwenden Sie Folgendes:

```http
Permissions-Policy: geolocation=*
```

Um den Zugriff auf eine Teilmenge von Origins zu beschränken, verwenden Sie Folgendes:

```http
Permissions-Policy: geolocation=(self "https://a.example.com" "https://b.example.com")
```

Mehrere Funktionen lassen sich gleichzeitig steuern, indem Sie den Header mit einer durch Kommas getrennten Liste von Richtlinien senden oder für jede Richtlinie einen separaten Header senden.

Die folgenden Angaben sind beispielsweise gleichwertig:

```http
Permissions-Policy: picture-in-picture=(), geolocation=(self https://example.com/), camera=*

Permissions-Policy: picture-in-picture=()
Permissions-Policy: geolocation=(self https://example.com/)
Permissions-Policy: camera=*
```

#### iframes

Die Allowlist des `Permissions-Policy`-Headers für eine Funktion definiert die Obermenge der Origins, denen der Zugriff auf die Funktion potenziell erlaubt ist.
Das `allow`-Attribut eines `<iframe>`-Elements gewährt den darin genannten Origins Zugriff auf die Funktion, sofern sie in dieser Obermenge enthalten sind.
Aufgrund dieses [Vererbungsverhaltens](/de/docs/Web/HTTP/Guides/Permissions_Policy#inheritance_of_policies_for_embedded_content) empfiehlt es sich, im HTTP-Header die größtmögliche akzeptable Freigabe für eine Funktion festzulegen und anschließend für jedes `<iframe>`-Element die jeweils benötigte Teilmenge anzugeben.

Um allen Origins Zugriff auf Geolocation zu gewähren, verwenden Sie Folgendes:

```html
<iframe src="https://example.com" allow="geolocation *"></iframe>
```

Um eine Richtlinie auf die aktuelle Origin und weitere Origins anzuwenden, verwenden Sie Folgendes:

```html
<iframe
  src="https://example.com"
  allow="geolocation 'self' https://a.example.com https://b.example.com"></iframe>
```

Wichtig: Wenn ein `<iframe>`-Element zu einer anderen Origin navigiert, wird die Richtlinie standardmäßig nicht auf diese Origin angewendet. Wenn Sie die Ziel-Origin im `allow`-Attribut aufführen, wird die auf das ursprüngliche `<iframe>`-Element angewendete Permissions Policy auch auf die Ziel-Origin angewendet.

Mehrere Funktionen lassen sich gleichzeitig steuern, indem Sie im `allow`-Attribut eine durch Semikolons getrennte Liste von Richtliniendirektiven angeben.

```html
<iframe
  src="https://example.com"
  allow="geolocation 'self' https://a.example.com https://b.example.com; fullscreen 'none'"></iframe>
```

Der Wert `src` verdient besondere Erwähnung. Wie oben beschrieben, ist die zugehörige Funktion bei Verwendung dieses Allowlist-Werts im `<iframe>`-Element erlaubt, solange das darin geladene Dokument dieselbe Origin hat wie die URL in seinem {{HTMLElement('iframe','src','#Attributes')}}-Attribut. Dieser Wert ist der _Standardwert_ der `allowlist` für Funktionen, die in `allow` aufgeführt sind. Die folgenden Angaben sind daher gleichwertig:

```html
<iframe src="https://example.com" allow="geolocation 'src'"></iframe>
<iframe src="https://example.com" allow="geolocation"></iframe>
```

### Zugriff auf leistungsfähige Funktionen verweigern

SecureCorp Inc. möchte die Microphone-API (beispielsweise [`MediaDevices.getUserMedia()`](/de/docs/Web/API/MediaDevices/getUserMedia)) und die [`Geolocation`](/de/docs/Web/API/Geolocation)-API in seiner Anwendung deaktivieren. Dazu kann das Unternehmen den folgenden Response-Header verwenden:

```http
Permissions-Policy: microphone=(), geolocation=()
```

Durch Angabe von `()` als Origin-Liste werden die genannten Funktionen unabhängig von der Origin für alle Browsing-Kontexte deaktiviert (einschließlich aller `<iframe>`-Elemente).

### HTTP-Header und `<iframe>`-Richtlinien kombinieren

Angenommen, wir möchten die Verwendung von Geolocation auf unserer eigenen Origin sowie in eingebetteten Inhalten aus unserem vertrauenswürdigen Werbenetzwerk erlauben. Dazu könnten wir die seitenweite Permissions Policy wie folgt festlegen:

```http
Permissions-Policy: geolocation=(self https://trusted-ad-network.com)
```

In unseren Werbe-`<iframe>`-Elementen könnten wir den Zugriff für die Origin `https://trusted-ad-network.com` wie folgt festlegen:

```html
<iframe src="https://trusted-ad-network.com" allow="geolocation"></iframe>
```

Würde eine andere Origin in das `<iframe>`-Element geladen, hätte sie keinen Zugriff auf Geolocation:

```html
<iframe src="https://rogue-origin-example.com" allow="geolocation"></iframe>
```

### Verstöße melden

Dieses Beispiel zeigt, wie Sie die Meldung von Verstößen gegen `Permissions-Policy` an einen Server-Endpunkt konfigurieren.

Die folgenden Response-Header blockieren Geolocation und legen „geo_endpoint“ als Namen des Reporting-Endpunkts für diese Funktion fest.
Mit dem HTTP-Response-Header {{HTTPHeader("Reporting-Endpoints")}} wird die URL für diesen Endpunktnamen definiert.

```http
Reporting-Endpoints: geo_endpoint="https://example.com/reports"
Permissions-Policy: geolocation=();report-to=geo_endpoint
```

> [!NOTE]
> Um alle Berichte über Verstöße an denselben Endpunkt zu senden, könnten wir stattdessen den [Reporting-Endpunkt `"default"`](/de/docs/Web/HTTP/Reference/Headers/Reporting-Endpoints#default_reporting_endpoint) definieren:
>
> ```http
> Reporting-Endpoints: default="https://example.com/reports"
> Permissions-Policy: geolocation=()
> ```

Ein Verstoß liegt vor, wenn eine Seite versucht, die blockierte Funktion zu verwenden, beispielsweise so:

```js
navigator.geolocation.getCurrentPosition(
  () => {},
  () => {},
);
```

Die an den Endpunkt gesendete [Berichtsnutzlast](/de/docs/Web/API/Reporting_API#reporting_server_endpoints) könnte wie folgt aussehen:

```json
[
  {
    "age": 48512,
    "body": {
      "columnNumber": 29,
      "disposition": "enforce",
      "lineNumber": 44,
      "message": "Permissions policy violation: geolocation access has been blocked because of a permissions policy applied to the current document.",
      "featureId": "geolocation",
      "sourceFile": "https://example.com/"
    },
    "type": "permissions-policy-violation",
    "url": "https://example.com/",
    "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36"
  }
]
```

> [!NOTE]
> Chrome verwendet bei der serverseitigen Serialisierung von Berichten über Verstöße `policyId` statt [`featureId`](/de/docs/Web/API/PermissionsPolicyViolationReport#featureid) für den Funktionsnamen im `body` eines Serverberichts.
> Der von einem [`ReportingObserver`](/de/docs/Web/API/ReportingObserver) zurückgegebene [`PermissionsPolicyViolationReport`](/de/docs/Web/API/PermissionsPolicyViolationReport) entspricht der Spezifikation.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Permissions Policy](/de/docs/Web/HTTP/Guides/Permissions_Policy)
- {{HTTPHeader("Permissions-Policy-Report-Only")}}
- [`Document.featurePolicy`](/de/docs/Web/API/Document/featurePolicy) und [`FeaturePolicy`](/de/docs/Web/API/FeaturePolicy)
- {{HTTPHeader("Content-Security-Policy")}}
- {{HTTPHeader("Referrer-Policy")}}
- {{HTTPHeader("Reporting-Endpoints")}}
- [`PermissionsPolicyViolationReport`](/de/docs/Web/API/PermissionsPolicyViolationReport)
- [`ReportingObserver`](/de/docs/Web/API/ReportingObserver)
- [Reporting API](/de/docs/Web/API/Reporting_API)
