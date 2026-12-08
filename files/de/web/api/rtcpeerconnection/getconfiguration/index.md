---
title: "RTCPeerConnection: Methode getConfiguration()"
short-title: getConfiguration()
slug: Web/API/RTCPeerConnection/getConfiguration
l10n:
  sourceCommit: cef5b17cffc5d41f8a841b3b0be8b9d77e5fdb5e
---

{{APIRef("WebRTC")}}

Die Methode **`getConfiguration()`** der Schnittstelle [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) gibt ein Objekt zurück, das die aktuelle Konfiguration der [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) angibt, für die die Methode aufgerufen wird.

Die zurückgegebene Konfiguration ist die zuletzt über [`setConfiguration()`](/de/docs/Web/API/RTCPeerConnection/setConfiguration) angewendete Konfiguration. Falls `setConfiguration()` nicht aufgerufen wurde, ist es die Konfiguration, mit der die `RTCPeerConnection` erstellt wurde.
Die Konfiguration enthält eine Liste der von der Verbindung verwendeten ICE-Server sowie Informationen zu Transport-Richtlinien und zur Identität.

## Syntax

```js-nolint
getConfiguration()
```

### Parameter

Keine.

### Rückgabewert

Ein Objekt, das die aktuelle Konfiguration der [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection) beschreibt.
Weitere Informationen zu den zulässigen Optionen finden Sie unter [`RTCPeerConnection()`](/de/docs/Web/API/RTCPeerConnection/RTCPeerConnection#parameters).

## Beispiele

### Direkte Verbindungswege zulassen, sobald der Benutzer einem Anrufer vertraut

Dieses Beispiel zeigt das übliche Vorgehen beim Ändern einer Konfiguration: Die aktuelle Konfiguration wird mit `getConfiguration()` abgerufen, geändert und anschließend mit `setConfiguration()` festgelegt.
Wenn Sie von der aktuellen Konfiguration ausgehen, stellen Sie sicher, dass nur eine Option geändert wird. Das ist wichtig, da nach dem Herstellen der Verbindung nur einige der Optionen geändert werden können.
Weitere Informationen finden Sie unter [Ausnahmen](/de/docs/Web/API/RTCPeerConnection/setConfiguration#exceptions) für `setConfiguration()`.

Der Code startet zunächst einen Anruf mit `iceTransportPolicy` auf `"relay"`. Dadurch wird der gesamte Datenverkehr über einen {{Glossary("TURN", "TURN")}}-Server geleitet, sodass ein unbekannter Anrufer die {{Glossary("IP_address", "IP-Adressen")}} des Benutzers nicht erfahren kann.

```js
const myPeerConnection = new RTCPeerConnection({
  iceServers: [
    {
      urls: "turn:turn.example.org",
      username: "webrtc",
      credential: "turnpassword",
    },
  ],
  iceTransportPolicy: "relay",
});
```

Wenn der Benutzer den Anrufer als Kontakt hinzufügt, wird `allowDirectRoutes()` aufgerufen, um die Richtlinie auf `"all"` zu ändern. Dadurch kann die Verbindung auch einen direkten Verbindungsweg zwischen den Peers nutzen.
Die Funktion ruft die aktuelle Konfiguration ab, ändert nur deren `iceTransportPolicy` und übergibt sie an [`setConfiguration()`](/de/docs/Web/API/RTCPeerConnection/setConfiguration).

```js
// Called when the user adds the caller as a contact
function allowDirectRoutes() {
  const configuration = myPeerConnection.getConfiguration();
  configuration.iceTransportPolicy = "all";
  myPeerConnection.setConfiguration(configuration);
  myPeerConnection.restartIce();
}
```

Die neue Richtlinie wird verwendet, wenn die Verbindung das nächste Mal ICE-Kandidaten ermittelt (die möglichen Netzwerkwege zwischen den Peers).
Die Funktion löst dies durch einen Aufruf von [`restartIce()`](/de/docs/Web/API/RTCPeerConnection/restartIce) aus, wodurch ein [`negotiationneeded`](/de/docs/Web/API/RTCPeerConnection/negotiationneeded_event)-Ereignis ausgelöst wird.
Der Handler der Anwendung für dieses Ereignis sendet ein neues Angebot an den anderen Peer. Anschließend ermittelt die Verbindung Kandidaten anhand der neuen Richtlinie.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`RTCPeerConnection.setConfiguration()`](/de/docs/Web/API/RTCPeerConnection/setConfiguration)
- [`RTCPeerConnection()`](/de/docs/Web/API/RTCPeerConnection/RTCPeerConnection)
- [`RTCPeerConnection`](/de/docs/Web/API/RTCPeerConnection)
