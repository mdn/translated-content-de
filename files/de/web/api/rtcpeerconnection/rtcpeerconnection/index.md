---
title: "RTCPeerConnection: RTCPeerConnection()-Konstruktor"
short-title: RTCPeerConnection()
slug: Web/API/RTCPeerConnection/RTCPeerConnection
l10n:
  sourceCommit: cef5b17cffc5d41f8a841b3b0be8b9d77e5fdb5e
---

{{APIRef("WebRTC")}}

Der Konstruktor **`RTCPeerConnection()`** gibt eine neu erstellte [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) zurück, die eine Verbindung zwischen dem lokalen Gerät und einem entfernten Peer darstellt.

## Syntax

```js-nolint
new RTCPeerConnection()
new RTCPeerConnection(configuration)
```

### Parameter

- `configuration` {{optional_inline}}
  - : Ein Objekt mit Optionen zum Konfigurieren der neuen Verbindung:
    - `alwaysNegotiateDataChannels` {{optional_inline}}
      - : Ein boolescher Wert, der bei `true` festlegt, dass die Anwendung Datenkanäle im {{Glossary("SDP", "SDP")}}-Angebot aushandelt, bevor sie einen [`RTCDataChannel`](/de/docs/Web/API/RTCDataChannel) erstellt. Dadurch wird auch der Datenabschnitt `m=` vor allen Audio- oder Videoabschnitten `m=` ausgehandelt. Der Datenabschnitt `m=` wird außerdem als „offerer-tagged“-Abschnitt `m=` für BUNDLE verwendet. Der Standardwert ist `false`.

        Wenn Sie `alwaysNegotiateDataChannels` auf `true` setzen, müssen Sie vor dem ersten Aufruf von [`RTCPeerConnection.createOffer()`](/de/docs/Web/API/RTCPeerConnection/createOffer) keinen Datenkanal erstellen und auch keine zweite Neuaushandlung akzeptieren, wenn [`negotiationneeded`](/de/docs/Web/API/RTCPeerConnection/negotiationneeded_event) ausgelöst wird.

        > [!NOTE]
        > Einmal festgelegt, kann der Wert von `alwaysNegotiateDataChannels` nach dem Erstellen der Verbindung nicht mehr geändert werden. Wird [`RTCPeerConnection.setConfiguration()`](/de/docs/Web/API/RTCPeerConnection/setConfiguration) mit einem anderen Wert aufgerufen, wird ein `InvalidModificationError` ausgelöst.
    - `bundlePolicy` {{optional_inline}}
      - : Legt fest, wie die Aushandlung von Kandidaten gehandhabt wird, wenn der entfernte Peer nicht mit dem [SDP-BUNDLE-Standard](https://datatracker.ietf.org/doc/rfc8843/) kompatibel ist. Wenn die entfernte Gegenstelle BUNDLE unterstützt, werden nach Abschluss der Aushandlung alle Medientracks und Datenkanäle unabhängig von der verwendeten Richtlinie auf einem einzigen Transport gebündelt. Alle anfangs erstellten, dann überflüssigen Transporte werden zu diesem Zeitpunkt geschlossen.

        Technisch gesehen ermöglicht BUNDLE, dass sämtliche Medienströme zwischen zwei Peers über ein einziges **5-Tupel** fließen: von einer einzelnen IP-Adresse und einem Port des einen Peers zu einer einzelnen IP-Adresse und einem Port des anderen Peers unter Verwendung desselben Transportprotokolls.

        Der Wert muss eine der folgenden Zeichenfolgen sein. Wird kein Wert angegeben, wird `balanced` angenommen:
        - `"balanced"`
          - : Der ICE-Agent erstellt zunächst für jeden hinzugefügten Inhaltstyp einen [`RTCDtlsTransport`](/de/docs/Web/API/RTCDtlsTransport): Audio, Video und Datenkanäle. Wenn die entfernte Gegenstelle BUNDLE nicht unterstützt, übernimmt jeder dieser DTLS-Transporte die gesamte Kommunikation für einen Datentyp.
        - `"max-compat"`
          - : Der ICE-Agent erstellt zunächst einen [`RTCDtlsTransport`](/de/docs/Web/API/RTCDtlsTransport) pro Medientrack sowie einen separaten für Datenkanäle. Wenn die entfernte Gegenstelle BUNDLE nicht unterstützt, wird alles über diese getrennten DTLS-Transporte ausgehandelt.
        - `"max-bundle"`
          - : Der ICE-Agent erstellt zunächst nur einen einzigen [`RTCDtlsTransport`](/de/docs/Web/API/RTCDtlsTransport), der sämtliche Daten der [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) transportiert. Wenn die entfernte Gegenstelle BUNDLE nicht unterstützt, wird nur ein einzelner Track ausgehandelt; die übrigen werden ignoriert.

    - `certificates` {{optional_inline}}
      - : Ein {{jsxref("Array")}} aus Objekten vom Typ [`RTCCertificate`](/de/docs/Web/API/RTCCertificate), die von der Verbindung zur Authentifizierung verwendet werden. Wenn diese Eigenschaft nicht angegeben ist, wird für jede [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection)-Instanz automatisch ein Satz von Zertifikaten erzeugt. Obwohl eine bestimmte Verbindung nur ein Zertifikat verwendet, kann die Bereitstellung von Zertifikaten für mehrere Algorithmen unter bestimmten Umständen die Wahrscheinlichkeit einer erfolgreichen Verbindung erhöhen. Weitere Informationen finden Sie unter [Zertifikate verwenden](#zertifikate_verwenden).

        > [!NOTE]
        > Diese Option kann nach dem Erstellen der Verbindung nicht mehr geändert werden.
        > Wenn bei einem späteren Aufruf von [`RTCPeerConnection.setConfiguration()`](/de/docs/Web/API/RTCPeerConnection/setConfiguration) andere Zertifikate übergeben oder Zertifikate weggelassen werden, die dem Konstruktor übergeben wurden, wird ein `InvalidModificationError` ausgelöst.

    - `iceCandidatePoolSize` {{optional_inline}}
      - : Eine Ganzzahl von 0 bis 255, die festlegt, wie viele Sätze von ICE-Kandidaten vorab gesammelt werden, bevor [`RTCPeerConnection.setLocalDescription()`](/de/docs/Web/API/RTCPeerConnection/setLocalDescription) aufgerufen wird.
        Der Standardwert ist `0`; es werden also keine Kandidaten vorab gesammelt.

        Normalerweise beginnt der ICE-Agent mit dem Sammeln von Kandidaten, wenn die lokale Beschreibung festgelegt wird, da er erst dann weiß, wie viele Sätze benötigt werden.
        Wenn Kandidaten vorab gesammelt werden, stehen zumindest einige von ihnen bereits beim Aufruf von `setLocalDescription()` bereit. Dadurch kann die Verbindung schneller aufgebaut werden.
        Eine Anwendung, die einen eingehenden Anruf erwartet, kann beispielsweise während des Wartens Kandidaten sammeln und dann sofort reagieren, sobald der Anruf eingeht.
        Vorab gesammelte Kandidaten werden nur für den ersten Austausch von Angebot und Antwort verwendet. Danach verbleibende Kandidaten werden verworfen.

        Wenn der Wert vor dem Aufruf von `setLocalDescription()` mit [`RTCPeerConnection.setConfiguration()`](/de/docs/Web/API/RTCPeerConnection/setConfiguration) geändert wird, werden sofort Kandidaten gesammelt oder verworfen, um der neuen Größe zu entsprechen.
        Nach dem Aufruf von `setLocalDescription()` kann der Wert nicht mehr geändert werden.

        > [!NOTE]
        > Vorab gesammelte Kandidaten beanspruchen Ressourcen auf den in `iceServers` aufgeführten {{Glossary("STUN", "STUN")}}- und {{Glossary("TURN", "TURN")}}-Servern, solange sie vorgehalten werden.

    - `iceServers` {{optional_inline}}
      - : Ein Array aus Objekten, die jeweils einen Server beschreiben, den der ICE-Agent verwenden kann. In der Regel handelt es sich dabei um STUN- und/oder TURN-Server. Wird diese Option nicht angegeben, wird der Verbindungsaufbau ohne verfügbaren STUN- oder TURN-Server versucht. Dadurch sind Verbindungen auf lokale Peers beschränkt. Jedes Objekt kann die folgenden Eigenschaften besitzen:
        - `credential` {{optional_inline}}
          - : Die Anmeldeinformation für die Anmeldung beim Server. Sie wird nur verwendet, wenn das Objekt einen TURN-Server darstellt.
        - `credentialType` {{optional_inline}} {{Deprecated_Inline}} {{Non-standard_Inline}}
          - : Wenn das Objekt einen TURN-Server darstellt, legt dieses Attribut fest, welche Art von `credential` beim Verbindungsaufbau verwendet wird. Der Standardwert ist `"password"`.
        - `urls`
          - : Diese **erforderliche** Eigenschaft ist entweder eine einzelne Zeichenfolge oder ein Array von Zeichenfolgen. Jede Zeichenfolge gibt eine URL an, über die eine Verbindung zum Server hergestellt werden kann.
        - `username` {{optional_inline}}
          - : Wenn das Objekt einen TURN-Server darstellt, ist dies der Benutzername für die Authentifizierung.

    - `iceTransportPolicy` {{optional_inline}}
      - : Eine Zeichenfolge, die die aktuelle ICE-Transportrichtlinie angibt. Mögliche Werte sind:
        - `"all"`
          - : Alle ICE-Kandidaten werden berücksichtigt. Dies ist der Standardwert.
        - `"public"` {{deprecated_inline}}
          - : Nur ICE-Kandidaten mit öffentlichen IP-Adressen werden berücksichtigt.
        - `"relay"`
          - : Nur ICE-Kandidaten mit weitergeleiteten IP-Adressen werden berücksichtigt, beispielsweise Kandidaten, die über einen TURN-Server geleitet werden.

    - `peerIdentity` {{optional_inline}}
      - : Eine Zeichenfolge, die die Identität des entfernten Ziel-Peers für die [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) festlegt. Wenn dieser Wert gesetzt ist (der Standardwert ist `null`), stellt die `RTCPeerConnection` nur dann eine Verbindung zu einem entfernten Peer her, wenn sie ihn erfolgreich unter dem angegebenen Namen authentifizieren kann.
    - `rtcpMuxPolicy` {{optional_inline}}
      - : Eine Zeichenfolge, die die beim Sammeln von ICE-Kandidaten zu verwendende RTCP-Multiplexing-Richtlinie festlegt, um nicht gemultiplextes RTCP zu unterstützen. Mögliche Werte sind:
        - `"negotiate"`
          - : Weist den ICE-Agenten an, sowohl {{Glossary("RTP", "RTP")}}- als auch {{Glossary("RTCP", "RTCP")}}-Kandidaten zu sammeln. Wenn der entfernte Peer RTCP multiplexen kann, werden die RTCP-Kandidaten über die entsprechenden RTP-Kandidaten gemultiplext. Andernfalls werden sowohl die RTP- als auch die RTCP-Kandidaten getrennt zurückgegeben.
        - `"require"`
          - : Weist den ICE-Agenten an, ICE-Kandidaten nur für RTP zu sammeln und RTCP darüber zu multiplexen. Wenn der entfernte Peer RTCP-Multiplexing nicht unterstützt, schlägt die Sitzungsaushandlung fehl. Dies ist der Standardwert.

### Rückgabewert

Ein neu erstelltes [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection)-Objekt, das gemäß `configuration` konfiguriert ist, sofern angegeben; andernfalls wird es mit geeigneten Grundeinstellungen konfiguriert.

### Ausnahmen

- `InvalidAccessError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn ein Zertifikat in `configuration.certificates` abgelaufen ist oder von einer Seite mit einer anderen Origin erstellt wurde.
    Wird auch ausgelöst, wenn ein Eintrag in `configuration.iceServers` eine {{Glossary("TURN", "TURN")}}-URL enthält, aber weder `username` noch `credential` angegeben ist.
- `NotSupportedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn eine der URLs in `configuration.iceServers` ein STUN- oder TURN-Schema (zum Beispiel `turns:`) verwendet, das der Browser nicht unterstützt.
- `SyntaxError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn ein Eintrag in `configuration.iceServers` ein leeres `urls`-Array enthält oder eine seiner URLs keine gültige STUN- oder TURN-URL ist.
- {{jsxref("TypeError")}}
  - : Wird ausgelöst, wenn `configuration.iceCandidatePoolSize` keine endliche Zahl im Bereich von 0 bis 255 ist.
    Wird auch ausgelöst, wenn `configuration.bundlePolicy`, `configuration.iceTransportPolicy` oder `configuration.rtcpMuxPolicy` keinen der zulässigen Werte besitzt oder wenn einem Eintrag in `configuration.iceServers` die Eigenschaft `urls` fehlt.

## Beschreibung

### Zertifikate verwenden

Wenn Sie eigene Zertifikate für eine [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) bereitstellen möchten, anstatt sie automatisch von der `RTCPeerConnection` erzeugen zu lassen, rufen Sie die statische Funktion [`RTCPeerConnection.generateCertificate()`](/de/docs/Web/API/RTCPeerConnection/generateCertificate_static) auf.

Die Option `certificates` kann nach dem Erstellen der Verbindung nicht mehr geändert werden.
Wenn bei einem späteren Aufruf von [`setConfiguration()`](/de/docs/Web/API/RTCPeerConnection/setConfiguration) andere Zertifikate übergeben oder Zertifikate weggelassen werden, die dem Konstruktor übergeben wurden, wird ein `InvalidModificationError` ausgelöst.

Dieses Attribut erlaubt die Bereitstellung mehrerer Zertifikate. Eine bestimmte DTLS-Verbindung verwendet zwar nur ein Zertifikat, mehrere Zertifikate ermöglichen jedoch die Unterstützung mehrerer Verschlüsselungsalgorithmen. Die Implementierung von `RTCPeerConnection` wählt das Zertifikat anhand der Algorithmen aus, die sie und der entfernte Peer unterstützen. Dies wird während des DTLS-Handshakes ermittelt.

Wenn Sie keine Zertifikate bereitstellen, werden automatisch neue erzeugt. Ein klarer Vorteil eigener Zertifikate ist die Kontinuität des Identitätsschlüssels: Wenn Sie dasselbe Zertifikat bei späteren Aufrufen verwenden, kann der entfernte Peer erkennen, dass Sie derselbe Anrufer sind. Außerdem entfällt der Aufwand für die Erzeugung neuer Schlüssel.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Signalisierung und Videoanrufe](/de/docs/Web/API/WebRTC_API/Signaling_and_video_calling)
- [Überblick über die WebRTC-Architektur](/de/docs/Web/API/WebRTC_API/Protocols)
- [Lebensdauer einer WebRTC-Sitzung](/de/docs/Web/API/WebRTC_API/Session_lifetime)
- [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection)
