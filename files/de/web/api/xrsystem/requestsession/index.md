---
title: "XRSystem: Methode requestSession()"
short-title: requestSession()
slug: Web/API/XRSystem/requestSession
l10n:
  sourceCommit: 278a25ce377afe73bfce1d83bfa03e48aacd3536
---

{{APIRef("WebXR Device API")}}{{SeeCompatTable}}{{SecureContext_Header}}

Die Methode **`requestSession()`** der Schnittstelle **[`XRSystem`](/de/docs/Web/API/XRSystem)** gibt eine {{jsxref("Promise")}} zurück, die mit einem [`XRSession`](/de/docs/Web/API/XRSession)-Objekt erfüllt wird. Über dieses Objekt können Sie die angeforderte Art der WebXR-Sitzung verwalten.

Während jeweils nur eine immersive VR-Sitzung aktiv sein kann, können mehrere Inline-Sitzungen gleichzeitig laufen.

## Syntax

```js-nolint
requestSession(mode)
requestSession(mode, options)
```

### Parameter

- `mode`
  - : Ein {{jsxref("String")}}, der den Modus der XR-Sitzung festlegt. Folgende Modi werden unterstützt:
    - {{Experimental_Inline}} `immersive-ar`: Die Ausgabe der Sitzung erhält exklusiven Zugriff auf das immersive Gerät, aber die gerenderten Inhalte werden mit der realen Umgebung überlagert. Die Eigenschaft [`environmentBlendMode`](/de/docs/Web/API/XRSession/environmentBlendMode) der Sitzung gibt an, wie die Inhalte miteinander kombiniert werden.
    - `immersive-vr`: Gibt an, dass die gerenderte Sitzung auf einem immersiven XR-Gerät im VR-Modus angezeigt wird. Sie ist nicht dafür vorgesehen, die Umgebung zu überlagern oder in sie integriert zu werden. [`environmentBlendMode`](/de/docs/Web/API/XRSession/environmentBlendMode) sollte nach Möglichkeit `opaque` sein, kann aber `additive` sein, wenn die Hardware dies erfordert.
    - `inline`: Die Ausgabe wird innerhalb eines Elements in einem gewöhnlichen HTML-Dokument angezeigt, statt den gesamten sichtbaren Bereich einzunehmen. Inline-Sitzungen können im Mono- oder Stereomodus dargestellt werden; eine Nachverfolgung der Betrachterposition kann verfügbar sein oder fehlen. Inline-Sitzungen erfordern keine spezielle Hardware und sollten in jedem {{Glossary("user_agent", "User-Agent")}} verfügbar sein, der die WebXR API unterstützt.

- `options` {{Optional_Inline}}
  - : Ein Objekt zur Konfiguration der [`XRSession`](/de/docs/Web/API/XRSession). Wenn keine Optionen angegeben werden, verwendet das Gerät für alle Optionen eine Standardkonfiguration der Funktionen.
    - `requiredFeatures` {{Optional_Inline}}: Ein Array mit Werten, die die zurückgegebene [`XRSession`](/de/docs/Web/API/XRSession) unterstützen _muss_. Siehe [Sitzungsfunktionen](#sitzungsfunktionen) weiter unten.
    - `optionalFeatures` {{Optional_Inline}}: Ein Array mit Werten, die Funktionen bezeichnen, welche die zurückgegebene [`XRSession`](/de/docs/Web/API/XRSession) optional unterstützen kann. Siehe [Sitzungsfunktionen](#sitzungsfunktionen) weiter unten.
    - `domOverlay` {{Optional_Inline}}: Ein Objekt mit der erforderlichen Eigenschaft `root`, die das Overlay-Element angibt, das Benutzern als Inhalt des DOM-Overlays angezeigt wird. Siehe das [Beispiel weiter unten](#eine_sitzung_mit_einem_dom-overlay_anfordern).
    - `depthSensing` {{Optional_Inline}}: Ein Objekt mit den beiden erforderlichen Eigenschaften [`usagePreference`](/de/docs/Web/API/XRSession/depthUsage) und [`dataFormatPreference`](/de/docs/Web/API/XRSession/depthDataFormat), mit denen die Tiefenerfassung konfiguriert wird. Siehe das [Beispiel weiter unten](#eine_sitzung_mit_tiefenerfassung_anfordern).

### Rückgabewert

Eine {{jsxref("Promise")}}, die mit einem [`XRSession`](/de/docs/Web/API/XRSession)-Objekt erfüllt wird, wenn das Gerät und der User-Agent den angeforderten Modus und die angeforderten Funktionen unterstützen.

### Ausnahmen

Diese Methode löst keine Ausnahmen im eigentlichen Sinne aus. Stattdessen wird die zurückgegebene Promise mit einer [`DOMException`](/de/docs/Web/API/DOMException) zurückgewiesen, deren `name` einer der folgenden Werte ist:

- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird zurückgegeben, wenn als Sitzungsmodus `immersive-vr` angefordert wird, aber bereits eine immersive VR-Sitzung aktiv ist oder gerade eingerichtet wird. Es kann jeweils nur eine immersive VR-Sitzung geben.
- `NotSupportedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird zurückgegeben, wenn kein WebXR-kompatibles Gerät verfügbar ist oder das Gerät den angegebenen `sessionMode` nicht unterstützt. Dies kann auch geschehen, wenn eine der _erforderlichen_ Optionen nicht unterstützt wird.
- `SecurityError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird zurückgegeben, wenn die Berechtigung zum Aufrufen des angegebenen XR-Modus verweigert wird. Dafür kann es mehrere Gründe geben, die unter [Berechtigungen und Sicherheit](/de/docs/Web/API/WebXR_Device_API/Permissions_and_security) ausführlicher beschrieben werden.

## Sitzungsfunktionen

Die folgenden Sitzungsfunktionen und Referenzräume können entweder als `optionalFeatures` oder als `requiredFeatures` angefordert werden. Die Arten von Referenzräumen werden im Abschnitt [Arten von Referenzräumen](/de/docs/Web/API/XRReferenceSpace#reference_space_types) auf der Seite zu [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace) ausführlicher beschrieben.

- `anchors`
  - : Ermöglicht die Verwendung von [`XRAnchor`](/de/docs/Web/API/XRAnchor)-Objekten.
- `bounded-floor`
  - : Ermöglicht einen Referenzraum für raumfüllende Erlebnisse, bei denen sich Benutzer innerhalb eines festgelegten Bereichs bewegen können. Sein Ursprung liegt auf dem Boden.
- `depth-sensing`
  - : Ermöglicht das Abrufen von Tiefeninformationen mithilfe von [`XRDepthInformation`](/de/docs/Web/API/XRDepthInformation)-Objekten.
- `dom-overlay`
  - : Ermöglicht die Angabe eines DOM-Overlay-Elements, das Benutzern angezeigt wird.
- `hand-tracking`
  - : Ermöglicht Informationen zur Haltung einzelner Handgelenke von handbasierten Eingabecontrollern (siehe [`XRHand`](/de/docs/Web/API/XRHand) und [`XRInputSource.hand`](/de/docs/Web/API/XRInputSource/hand)).
- `hit-test`
  - : Ermöglicht Hit-Tests gegenüber der Geometrie der realen Umgebung.
- `layers`
  - : Ermöglicht das Erstellen verschiedener Ebenentypen neben [`XRProjectionLayer`](/de/docs/Web/API/XRProjectionLayer).
- `light-estimation`
  - : Ermöglicht das Schätzen der Lichtverhältnisse in der Umgebung mithilfe von [`XRLightEstimate`](/de/docs/Web/API/XRLightEstimate)-Objekten.
- `local`
  - : Ermöglicht einen Referenzraum für Erlebnisse im Sitzen, bei denen Benutzer an einem Ort bleiben müssen. Diese Funktion ist für immersive Sitzungen immer aktiviert.
- `local-floor`
  - : Ermöglicht einen Referenzraum für Erlebnisse im Stehen, bei denen Benutzer an einem Ort bleiben müssen. Sein Ursprung liegt auf dem Boden.
- `secondary-views`
  - : Ermöglicht die Verwendung von [`XRView`](/de/docs/Web/API/XRView)-Objekten als sekundäre Ansichten. Dazu gehören etwa Beobachteransichten aus der Ich-Perspektive für Videoaufnahmen oder „Quad Views“ mit zwei Ansichten pro Auge, die unterschiedliche Auflösungen und Sichtfelder haben.
- `unbounded`
  - : Ermöglicht einen Referenzraum für Erlebnisse, bei denen sich Benutzer frei in ihrer Umgebung bewegen können.
- `viewer`
  - : Ermöglicht einen Referenzraum, dessen Ursprung der Position und Ausrichtung des Betrachters folgt. Diese Funktion ist immer aktiviert.

## Sicherheit

Für mehrere Sitzungsfunktionen und die verschiedenen Referenzräume gelten Mindestanforderungen an Sicherheit und Datenschutz. Dazu gehören beispielsweise die Einwilligung der Benutzer und/oder die Festlegung der Direktive [`xr-spatial-tracking`](/de/docs/Web/HTTP/Reference/Headers/Permissions-Policy/xr-spatial-tracking) im {{HTTPHeader("Permissions-Policy")}}-Header. Weitere Informationen finden Sie unter [Berechtigungen und Sicherheit](/de/docs/Web/API/WebXR_Device_API/Permissions_and_security).

| Sitzungsfunktion | Erforderliche Einwilligung der Benutzer | Anforderung an die Berechtigungsrichtlinie |
| ---------------- | --------------------------------------- | ------------------------------------------ |
| `bounded-floor`  | Immer erforderlich                      | `xr-spatial-tracking`                      |
| `depth-sensing`  | —                                       | `xr-spatial-tracking`                      |
| `hand-tracking`  | Immer erforderlich                      | —                                          |
| `hit-test`       | —                                       | `xr-spatial-tracking`                      |
| `local`          | Für Inline-Sitzungen immer erforderlich | `xr-spatial-tracking`                      |
| `local-floor`    | Immer erforderlich                      | `xr-spatial-tracking`                      |
| `unbounded`      | Immer erforderlich                      | `xr-spatial-tracking`                      |
| `viewer`         | Immer erforderlich                      | —                                          |

Siehe auch [vorübergehende Benutzeraktivierung](/de/docs/Web/Security/Defenses/User_activation).

## Beispiele

### Eine immersive VR-Sitzung erstellen

Im folgenden Beispiel wird `requestSession()` aufgerufen, um eine `"immersive-vr"`-Sitzung anzufordern. Wenn die {{jsxref("Promise")}} erfüllt wird, richtet der Code eine Sitzung ein und startet die Animationsschleife.

```js
navigator.xr
  .requestSession("immersive-vr")
  .then((xrSession) => {
    xrSession.addEventListener("end", onXRSessionEnded);
    // Do necessary session setup here.
    // Begin the session's animation loop.
    xrSession.requestAnimationFrame(onXRAnimationFrame);
  })
  .catch((error) => {
    // "immersive-vr" sessions are not supported
    console.error(
      "'immersive-vr' isn't supported, or an error occurred activating VR!",
    );
  });
```

### WebXR-Unterstützung prüfen und den VR-Modus über eine Schaltfläche starten

Das folgende Beispiel zeigt die Verwendung von `isSessionSupported()` und `requestSession()`. Zunächst wird geprüft, ob WebXR verfügbar ist, indem das Vorhandensein von [`navigator.xr`](/de/docs/Web/API/Navigator/xr) überprüft wird. Anschließend wird `isSessionSupported()` mit der gewünschten Sitzungsoption aufgerufen, bevor Bedienelemente zum Starten von XR aktiviert werden. Diese Bedienelemente sind erforderlich, da zum Starten von XR eine Benutzeraktion nötig ist. Schließlich ruft die Methode `onButtonClicked()` `requestSession()` mit derselben Sitzungsoption auf, die an `isSessionSupported()` übergeben wurde.

```js
if (navigator.xr) {
  navigator.xr.isSessionSupported("immersive-vr").then((isSupported) => {
    if (isSupported) {
      immersiveButton.addEventListener("click", onButtonClicked);
      immersiveButton.textContent = "Enter XR";
      immersiveButton.disabled = false;
    } else {
      console.error("WebXR doesn't support immersive-vr mode!");
    }
  });
} else {
  console.error("WebXR is not available!");
}

function onButtonClicked() {
  if (!xrSession) {
    navigator.xr.requestSession("immersive-vr").then((session) => {
      xrSession = session;
      // onSessionStarted() not shown for reasons of brevity and clarity.
      onSessionStarted(xrSession);
    });
  } else {
    // Button is a toggle button.
    xrSession.end().then(() => (xrSession = null));
  }
}
```

### Eine Sitzung mit erforderlichen Funktionen anfordern

Fordern Sie ein Erlebnis ohne räumliche Begrenzung an, bei dem sich Benutzer frei in ihrer physischen Umgebung bewegen können:

```js
navigator.xr.requestSession("immersive-vr", {
  requiredFeatures: ["unbounded"],
});
```

### Eine Sitzung mit einem DOM-Overlay anfordern

```js
navigator.xr.requestSession("immersive-ar", {
  optionalFeatures: ["dom-overlay"],
  domOverlay: {
    root: document.getElementById("xr-overlay"),
  },
});
```

### Eine Sitzung mit Tiefenerfassung anfordern

Hier kann der aufrufende Code sowohl CPU- als auch GPU-optimierte Nutzung sowie die Formate „luminance-alpha“ und „float32“ verarbeiten. Die Reihenfolge gibt eine Präferenz für die CPU und „luminance-alpha“ an:

```js
navigator.xr.requestSession("immersive-ar", {
  requiredFeatures: ["depth-sensing"],
  depthSensing: {
    usagePreference: ["cpu-optimized", "gpu-optimized"],
    dataFormatPreference: ["luminance-alpha", "float32"],
  },
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
