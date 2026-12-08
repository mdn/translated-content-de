---
title: "RTCPeerConnection: Methode setConfiguration()"
short-title: setConfiguration()
slug: Web/API/RTCPeerConnection/setConfiguration
l10n:
  sourceCommit: cef5b17cffc5d41f8a841b3b0be8b9d77e5fdb5e
---

{{APIRef("WebRTC")}}

Die Methode **`setConfiguration()`** der Schnittstelle [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) legt die aktuelle Konfiguration der Verbindung anhand der Werte im angegebenen Objekt fest.
Sie wird meist verwendet, um die ICE-Server zu ändern, die die Verbindung nutzt.

## Syntax

```js-nolint
setConfiguration(configuration)
```

### Parameter

- `configuration`
  - : Ein Objekt mit den festzulegenden Optionen.
    Die Änderungen sind nicht additiv; die neuen Werte ersetzen die vorhandenen Werte vollständig.
    Weitere Informationen zu den zulässigen Optionen finden Sie unter [`RTCPeerConnection()`](/de/docs/Web/API/RTCPeerConnection/RTCPeerConnection#parameters).

### Rückgabewert

Keiner ({{jsxref("undefined")}}).

### Ausnahmen

- `InvalidAccessError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn ein Eintrag in `configuration.iceServers` eine {{Glossary("TURN", "TURN")}}-URL enthält, aber keinen `username` oder keine `credential`.
- `InvalidModificationError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn `configuration` versucht, eine Option zu ändern, die nicht mehr geändert werden kann.
    Dies ist der Fall, wenn einer der folgenden Werte von der aktuellen Konfiguration abweicht (eine ausgelassene Option wird anhand ihres Standardwerts verglichen):
    - `alwaysNegotiateDataChannels`, `bundlePolicy`, `certificates` oder `rtcpMuxPolicy`
    - `peerIdentity`, wenn die Option gesetzt ist und von der Identität abweicht, die die Verbindung bereits für den entfernten Peer erwartet
    - `iceCandidatePoolSize`, wenn [`RTCPeerConnection.setLocalDescription()`](/de/docs/Web/API/RTCPeerConnection/setLocalDescription) bereits aufgerufen wurde
- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn die [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) geschlossen ist.
- `NotSupportedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn eine der URLs in `configuration.iceServers` ein STUN- oder TURN-Schema (wie `turns:`) verwendet, das der Browser nicht unterstützt.
- `SyntaxError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn ein Eintrag in `configuration.iceServers` ein leeres `urls`-Array enthält oder eine seiner URLs keine gültige STUN- oder TURN-URL ist.
- {{jsxref("TypeError")}}
  - : Wird ausgelöst, wenn `configuration.iceCandidatePoolSize` keine endliche Zahl im Bereich von 0 bis 255 ist.
    Wird auch ausgelöst, wenn `configuration.bundlePolicy`, `configuration.iceTransportPolicy` oder `configuration.rtcpMuxPolicy` keinen der zulässigen Werte hat oder wenn einem Eintrag in `configuration.iceServers` die Eigenschaft `urls` fehlt.

## Beschreibung

Sie müssen die ICE-Server einer Verbindung möglicherweise ersetzen, wenn:

- Die [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) ohne ICE-Server erstellt wurde.
  In diesem Fall müssen Sie `setConfiguration()` aufrufen, um ICE-Server hinzuzufügen, bevor die ICE-Aushandlung beginnen kann.
- Die Verbindung andere ICE-Server verwenden muss, beispielsweise weil der Benutzer in eine andere Region gewechselt ist.
  Rufen Sie in diesem Fall `setConfiguration()` mit den neuen Servern auf und [starten Sie ICE neu](/de/docs/Web/API/WebRTC_API/Session_lifetime#ice_restart), damit die Verbindung unter Verwendung dieser Server neu ausgehandelt wird.

Einige Optionen können nach dem Erstellen der Verbindung oder nach einem Aufruf von `setLocalDescription()` nicht mehr geändert werden: siehe `InvalidModificationError` unter [Ausnahmen](#ausnahmen).
Jede Option, die in der Konfiguration ausgelassen wird, erhält ihren Standardwert. Das Auslassen einer dieser Optionen kann daher einen `InvalidModificationError` auslösen.
Wenn Sie einige Optionen aktualisieren und die übrigen beibehalten möchten, rufen Sie die aktuelle Konfiguration mit [`getConfiguration()`](/de/docs/Web/API/RTCPeerConnection/getConfiguration) ab, ändern Sie die benötigten Optionen und übergeben Sie die Konfiguration anschließend an `setConfiguration()`.

## Beispiele

### Zu einem anderen ICE-Server wechseln

In diesem Beispiel wurde bereits festgestellt, dass ICE neu gestartet werden muss und die Aushandlung mit einem anderen ICE-Server erfolgen soll.

```js
const restartConfig = myPeerConnection.getConfiguration();
restartConfig.iceServers = [
  {
    urls: "turn:asia.turn-server.net",
    username: "allie@oopcode.com",
    credential: "topsecretpassword",
  },
];

myPeerConnection.setConfiguration(restartConfig);

myPeerConnection.restartIce();

myPeerConnection
  .createOffer() // restartIce() causes iceRestart to be set true
  .then((offer) => myPeerConnection.setLocalDescription(offer))
  .then(() => {
    // send the offer to the other peer using the signaling server
  })
  .catch(window.reportError);
```

Zunächst liest der Code die aktuelle Konfiguration mit [`getConfiguration()`](/de/docs/Web/API/RTCPeerConnection/getConfiguration) und ersetzt deren Option `iceServers` durch den neuen ICE-Server und dessen Anmeldedaten.
Diese aktualisierte Konfiguration wird dann an `setConfiguration()` übergeben.
Da die aktuelle Konfiguration als Ausgangspunkt dient, bleiben alle anderen Optionen unverändert, sodass `setConfiguration()` keinen `InvalidModificationError` auslöst.
Die ICE-Aushandlung wird durch einen Aufruf von [`restartIce()`](/de/docs/Web/API/RTCPeerConnection/restartIce) neu gestartet. Dadurch enthält das nächste erstellte Angebot die Informationen zum neuen ICE-Server.
Anschließend wird der Vorgang wie üblich fortgesetzt: Die lokale Beschreibung wird auf das zurückgegebene Angebot gesetzt und das Angebot an den anderen Peer gesendet.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`RTCPeerConnection.getConfiguration()`](/de/docs/Web/API/RTCPeerConnection/getConfiguration)
- [`RTCPeerConnection()`](/de/docs/Web/API/RTCPeerConnection/RTCPeerConnection)
- [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection)
