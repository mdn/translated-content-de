---
title: PublicKeyCredentialCreationOptions
slug: Web/API/PublicKeyCredentialCreationOptions
l10n:
  sourceCommit: fd879badf40f3b6a2c550f8dfd9e3f3fe437ce80
---

{{APIRef("Web Authentication API")}}{{securecontext_header}}

Das **`PublicKeyCredentialCreationOptions`**-Dictionary beschreibt das Objekt, das als Wert der Option `publicKey` an [`CredentialsContainer.create()`](/de/docs/Web/API/CredentialsContainer/create) übergeben wird: also dann, wenn mit `create()` über die [Web Authentication API](/de/docs/Web/API/Web_Authentication_API) ein Public-Key-Credential erstellt wird.

## Instanzeigenschaften

- `attestation` {{optional_inline}}
  - : Ein String, der angibt, wie die Relying Party die Attestation Statement (d.h. überprüfbare Nachweise über die Authentizität des Authenticators und seiner Daten) bei der Erstellung des Credentials erhalten möchte. Der Wert kann einer der folgenden sein:
    - `"none"`
      - : Gibt an, dass die Relying Party kein Interesse an einer Attestation des Authenticators hat. Dadurch lässt sich möglicherweise eine zusätzliche Einwilligung des Benutzers für Anfragen an den Server der Relying Party zur Übermittlung identifizierender Informationen oder an eine Attestation-Zertifizierungsstelle (CA) vermeiden. Ziel ist ein reibungsloserer Authentifizierungsprozess. Wenn für `attestation` der Wert `"none"` gewählt wird und der Authenticator signalisiert, dass er eine CA zur Erstellung seiner Attestation Statement verwendet, ersetzt die Client-Anwendung diese durch eine „None“-Attestation Statement. Diese zeigt an, dass keine Attestation Statement verfügbar ist.

    - `"direct"`
      - : Gibt an, dass die Relying Party die vom Authenticator erstellte Attestation Statement erhalten möchte.

    - `"enterprise"`
      - : Gibt an, dass die Relying Party eine Attestation Statement erhalten möchte, die eindeutig identifizierende Informationen enthalten kann. Dies ist für kontrollierte Bereitstellungen in Unternehmen vorgesehen, in denen eine Organisation Registrierungen bestimmten Authenticators zuordnen möchte.

    - `"indirect"`
      - : Gibt an, dass die Relying Party eine überprüfbare Attestation Statement erhalten möchte, dem Client aber die Entscheidung überlässt, wie sie bezogen wird. Beispielsweise könnte der Client zum Schutz der Privatsphäre des Benutzers die Assertion Statement des Authenticators durch eine von einer Anonymisierungs-CA erstellte ersetzen.

    Wird `attestation` weggelassen, ist der Standardwert `"none"`.

- `attestationFormats` {{optional_inline}}
  - : Ein Array von Strings, das die bevorzugten Formate der Relying Party für die vom Authenticator verwendete Attestation Statement angibt. Die Werte sollten nach absteigender Präferenz geordnet sein und als Hinweise betrachtet werden – der Authenticator kann eine Attestation Statement in einem anderen Format ausstellen. Eine Liste gültiger Formate finden Sie unter [Formatkennungen für WebAuthn Attestation Statements](https://www.iana.org/assignments/webauthn#webauthn-attestation-statement-format-ids).

    Wird `attestationFormats` weggelassen, ist der Standardwert ein leeres Array.

- `authenticatorSelection` {{optional_inline}}
  - : Ein Objekt, dessen Eigenschaften Kriterien zum Filtern der für die Credential-Erstellung infrage kommenden Authenticators festlegen. Dieses Objekt kann folgende Eigenschaften enthalten:
    - `authenticatorAttachment` {{optional_inline}}
      - : Ein String, der angibt, welcher Typ der Authenticator-Anbindung für den ausgewählten Authenticator zulässig sein soll. Mögliche Werte sind:
        - `"platform"`
          - : Der Authenticator ist Teil des Geräts, auf dem WebAuthn ausgeführt wird (ein sogenannter **Plattform-Authenticator**). WebAuthn kommuniziert daher über einen auf dieser Plattform verfügbaren Transportweg mit ihm, etwa über eine plattformspezifische API. Ein an einen Plattform-Authenticator gebundenes Public-Key-Credential wird als **Plattform-Credential** bezeichnet.
        - `"cross-platform"`
          - : Der Authenticator ist nicht Teil des Geräts, auf dem WebAuthn ausgeführt wird (ein sogenannter **mobiler Authenticator**, da er zwischen verschiedenen Geräten verwendet werden kann). WebAuthn kommuniziert daher über ein plattformübergreifendes Transportprotokoll wie Bluetooth oder NFC mit ihm. Ein an einen mobilen Authenticator gebundenes Public-Key-Credential wird als **mobiles Credential** bezeichnet.

            Wird die Eigenschaft weggelassen, kann für die Credential-Erstellung jeder Authenticator-Typ ausgewählt werden, ob plattformgebunden oder plattformübergreifend.

    - `requireResidentKey` {{optional_inline}}
      - : Ein boolescher Wert. Ist er auf `true` gesetzt, gibt dies an, dass die Relying Party ein [auffindbares Credential](/de/docs/Web/API/Web_Authentication_API#discoverable_and_non-discoverable_credentials) erstellen möchte.

        Diese Option wird nur aus Gründen der Abwärtskompatibilität beibehalten: Aufrufende sollten stattdessen die Option [`residentKey`](#residentkey) verwenden. Wenn `residentKey` angegeben wird und unterstützt wird, wird `requireResidentKey` ignoriert. Die Option `requireResidentKey` sollte genau dann auf `true` gesetzt werden, wenn `residentKey` auf `"required"` gesetzt ist.

        Der Standardwert ist `false`.

    - `residentKey` {{optional_inline}}
      - : Ein String, der angibt, in welchem Maß die Relying Party ein [auffindbares Credential](/de/docs/Web/API/Web_Authentication_API#discoverable_and_non-discoverable_credentials) erstellen möchte.
        Mögliche Werte sind:
        - `"discouraged"`
          - : Die Relying Party bevorzugt die Erstellung eines serverseitigen Credentials, akzeptiert aber auch ein clientseitiges, auffindbares Credential.
        - `"preferred"`
          - : Die Relying Party bevorzugt ausdrücklich die Erstellung eines auffindbaren Credentials, akzeptiert aber auch ein nicht auffindbares Credential. Der User Agent sollte den Benutzer bei Bedarf durch die Einrichtung der Benutzerverifizierung führen, damit ein auffindbares Credential erstellt werden kann. Dies hat Vorrang vor der Einstellung `userVerification`.
        - `"required"`
          - : Die Relying Party verlangt ein auffindbares Credential. Kann keines erstellt werden, wird eine [`DOMException`](/de/docs/Web/API/DOMException) mit dem Namen `NotAllowedError` ausgelöst. Weitere Einzelheiten finden Sie in der [Liste der Ausnahmen von `create()`](/de/docs/Web/API/CredentialsContainer/create#exceptions).

        Wird `residentKey` weggelassen, ist der Standardwert `"required"`, wenn `requireResidentKey` den Wert `true` hat; andernfalls ist er `"discouraged"`.

    - `userVerification` {{optional_inline}}
      - : Ein String, der die Anforderungen der Relying Party an die Benutzerverifizierung für den Vorgang `create()` angibt. Mögliche Werte sind:
        - `"discouraged"`
          - : Die Relying Party bevorzugt für den Vorgang `create()` keine Benutzerverifizierung, um Beeinträchtigungen der Benutzererfahrung möglichst gering zu halten.
        - `"preferred"`
          - : Die Relying Party bevorzugt für den Vorgang `create()` eine Benutzerverifizierung. Der Vorgang schlägt jedoch nicht fehl, wenn sie nicht durchgeführt werden kann.
        - `"required"`
          - : Die Relying Party verlangt für den Vorgang `create()` eine Benutzerverifizierung. Kann sie nicht durchgeführt werden, wird ein Fehler ausgelöst.

        Wird `userVerification` weggelassen, ist der Standardwert `"preferred"`.

- `challenge`
  - : Ein {{jsxref("ArrayBuffer")}}, {{jsxref("TypedArray")}} oder {{jsxref("DataView")}}, das vom Server der Relying Party bereitgestellt und als [kryptografische Challenge](https://en.wikipedia.org/wiki/Challenge%E2%80%93response_authentication) verwendet wird. Dieser Wert wird vom Authenticator signiert, und die Signatur wird als Teil von [`AuthenticatorAttestationResponse.attestationObject`](/de/docs/Web/API/AuthenticatorAttestationResponse/attestationObject) zurückgesendet.

- `excludeCredentials` {{optional_inline}}
  - : Ein {{jsxref("Array")}} von Objekten, die vorhandene Credentials beschreiben, die diesem Benutzerkonto (identifiziert durch `user.id`) bereits zugeordnet sind. Es wird von der Relying Party bereitgestellt und vom User Agent geprüft, damit auf einem Authenticator, der bereits über ein dem angegebenen Benutzerkonto zugeordnetes Credential verfügt, kein neues Public-Key-Credential erstellt wird. Jedes Element sollte folgende Form haben:
    - `id`
      - : Ein {{jsxref("ArrayBuffer")}}, {{jsxref("TypedArray")}} oder {{jsxref("DataView")}}, das die ID des vorhandenen Credentials darstellt.

    - `transports` {{optional_inline}}
      - : Ein {{jsxref("Array")}} von Strings, die zulässige Transportwege darstellen. Mögliche Transportwege sind: `"ble"`, `"hybrid"`, `"internal"`, `"nfc"` und `"usb"` (weitere Einzelheiten finden Sie unter [`getTransports()`](/de/docs/Web/API/AuthenticatorAttestationResponse/getTransports)).

    - `type`
      - : Ein String, der den Typ des zu erstellenden Public-Key-Credentials festlegt. Derzeit ist nur der Wert `"public-key"` möglich, künftig könnten jedoch weitere Werte hinzukommen.

    Wenn der Aufruf von `create()` versucht, auf einem Authenticator ein doppeltes Public-Key-Credential zu erstellen, führt der User Agent den Benutzer dazu, das Credential mit einem anderen Authenticator zu erstellen. Ist das nicht möglich, schlägt der Vorgang fehl.

    Wird `excludeCredentials` weggelassen, ist der Standardwert ein leeres Array.

- `extensions` {{optional_inline}}
  - : Ein Objekt mit Eigenschaften, die die Eingabewerte für angeforderte Erweiterungen darstellen. Diese Erweiterungen dienen dazu, während der Credential-Erstellung zusätzliche Verarbeitung durch den Client oder Authenticator festzulegen. Beispielsweise kann angegeben werden, ob ein zurückgegebenes Credential auffindbar ist oder ob die Relying Party große, mit einem Credential verknüpfte Blob-Daten speichern kann.

    Erweiterungen sind optional, und verschiedene Browser erkennen möglicherweise unterschiedliche Erweiterungen. Die Verarbeitung von Erweiterungen ist für den Client stets optional: Erkennt ein Browser eine bestimmte Erweiterung nicht, ignoriert er sie einfach. Informationen zur Verwendung von Erweiterungen und dazu, welche Browser sie unterstützen, finden Sie unter [Web-Authentication-Erweiterungen](/de/docs/Web/API/Web_Authentication_API/WebAuthn_extensions).

- `hints` {{optional_inline}} {{experimental_inline}}
  - : Ein Array von Strings, die Hinweise darauf geben, welche Benutzeroberfläche der Browser dem Benutzer für die Erstellung eines Public-Key-Credentials anbieten soll.

    Die Strings können folgende Werte haben:
    - `"security-key"`
      - : Die Benutzeroberfläche sollte für die Erstellung des Credentials die Verwendung eines separaten physischen Sicherheitsschlüssels (z. B. eines YubiKey) empfehlen.
    - `"client-device"`
      - : Die Benutzeroberfläche sollte für die Erstellung des Credentials die Verwendung eines Authenticators empfehlen, der auf demselben Gerät verfügbar ist, mit dem auf den RP-Client zugegriffen wird. Dies entspricht dem Wert [`platform`](#platform) von `authenticatorAttachment`.
    - `"hybrid"`
      - : Die Benutzeroberfläche sollte für die Erstellung des Credentials die Verwendung eines universell einsetzbaren Authenticators empfehlen, beispielsweise einer Authenticator-App auf einem Smartphone. Dies begünstigt einen geräteübergreifenden Ansatz für die Authentifizierung, etwa durch die gemeinsame Verwendung von Laptop und Smartphone.

    Der Wert [`cross-platform`](#cross-platform) von `authenticatorAttachment` entspricht im Wesentlichen einer Kombination der Werte `security-key` und `hybrid` der Option `hints`: Wenn ein Gerät kein Bluetooth hat und eine RP `attachment: "cross-platform"` angibt, ähnelt die resultierende Benutzeroberfläche wahrscheinlich der für `hints: "security-key"`.

    Enthält das Array mehrere Strings, gibt ihre Reihenfolge die Präferenz von hoch nach niedrig an. Unterstützende Browser, die diese Hinweise berücksichtigen, sollten den ersten Hinweis verwenden, den sie verstehen.

    Die Option `hints` bietet eine flexiblere Möglichkeit, Präferenzen für die Benutzeroberfläche bei der Credential-Erstellung anzugeben, als die Option [`authenticatorAttachment`](#authenticatorattachment), die die nicht gewählte Möglichkeit vollständig ausblendet. Mit `hints` lässt sich außerdem eine Präferenz für Sicherheitsschlüssel oder hybride Verfahren angeben, was mit `authenticatorAttachment` nicht möglich ist.

    Angegebene `hints` können den Hinweisen widersprechen, die durch die Option `authenticatorAttachment` vorgegeben werden. In diesem Fall haben die `hints` Vorrang. Der Browser kann `hints` unter bestimmten Umständen auch ignorieren, beispielsweise wenn ein vorgeschlagener Authenticator-Typ auf dem Gerät des Benutzers nicht verwendet werden kann.

    Konkrete Code- und Benutzeroberflächenbeispiele finden Sie unter [Einführung von Hinweisen, Related Origin Requests und JSON-Serialisierung für WebAuthn in Chrome](https://developer.chrome.com/blog/passkeys-updates-chrome-129#hints).

- `pubKeyCredParams`
  - : Ein {{jsxref("Array")}} von Objekten, die die von der Relying Party unterstützten Schlüsseltypen und Signaturalgorithmen angeben, geordnet von der höchsten zur niedrigsten Präferenz. Client und Authenticator versuchen nach Möglichkeit, ein Credential des bevorzugten verfügbaren Typs zu erstellen. Diese Objekte enthalten folgende Eigenschaften:
    - `alg`
      - : Eine Zahl, die einem [COSE-Algorithmusbezeichner](https://www.iana.org/assignments/cose#algorithms) entspricht und den für diesen Credential-Typ zu verwendenden kryptografischen Algorithmus angibt. Relying Parties, die möglichst viele Authenticators unterstützen möchten, sollten mindestens die folgenden Werte zur Auswahl stellen:
        - `-8`: EdDSA
        - `-7`: ES256
        - `-257`: RS256

        > [!NOTE]
        > Obwohl ES256 (-7) und EdDSA (-8) in der COSE-Spezifikation als veraltet gelten, stellen [die spezifischen Anforderungen für ihre Verwendung in der Web Authentication API](https://w3c.github.io/webauthn/#sctn-alg-identifier) sicher, dass sie den nicht veralteten Algorithmen ESP256 (-9) beziehungsweise Ed25519 (-19) entsprechen.
        >
        > Da einige Authenticators und Plattformen nur die älteren Werte `-7` und `-8` unterstützen, sollten RPs diese Werte anstelle von oder zusätzlich zu `-9` und `-19` verwenden.

    - `type`
      - : Ein String, der den Typ des zu erstellenden Public-Key-Credentials festlegt. Derzeit ist nur der Wert `"public-key"` möglich, künftig könnten jedoch weitere Werte hinzukommen.

    Wenn keiner der aufgeführten Credential-Typen erstellt werden kann, schlägt der Vorgang `create()` fehl.

- `rp`
  - : Ein Objekt, das die Relying Party beschreibt, die die Credential-Erstellung angefordert hat. Es kann folgende Eigenschaften enthalten:
    - `id` {{optional_inline}}
      - : Ein String, der die ID der Relying Party darstellt. Ein Public-Key-Credential kann nur zur Authentifizierung bei derselben Relying Party verwendet werden, bei der es registriert wurde (identifiziert durch `publicKey.rpId` in einem Aufruf von [`navigator.credentials.get()`](/de/docs/Web/API/CredentialsContainer/get)) – die IDs müssen übereinstimmen.

        Anders als eine übliche Origin darf `id` weder einen Port noch ein Schema enthalten; für die Domain muss jedoch das Schema `https` verwendet werden. `id` muss der effektiven Domain der Origin oder einem Domain-Suffix davon entsprechen. Wenn die Origin der Relying Party beispielsweise `https://login.example.com:1337` ist, sind folgende `id`-Werte gültig:
        - `login.example.com`
        - `example.com`

        Nicht gültig sind dagegen:
        - `m.login.example.com`
        - `com`

        Wird `id` weggelassen, ist der Standardwert die Domain der Dokument-Origin – im obigen Beispiel `login.example.com`.

    - `name`
      - : Ein String, der den Namen der Relying Party darstellt (z. B. `"Facebook"`). Dieser Name wird dem Benutzer beim Erstellen oder Validieren eines WebAuthn-Vorgangs angezeigt.

- `timeout` {{optional_inline}}
  - : Ein numerischer Hinweis in Millisekunden, der angibt, wie lange die aufrufende Webanwendung auf den Abschluss des Erstellungsvorgangs warten möchte. Der Browser kann diesen Hinweis überschreiben.

- `user`
  - : Ein Objekt, das das Benutzerkonto beschreibt, für das das Credential erstellt wird. Es kann folgende Eigenschaften enthalten:
    - `displayName`
      - : Ein String mit einem für Menschen lesbaren Anzeigenamen des Benutzers (Beispiel: `"Maria Sanchez"`), den der Benutzer bei der Erstregistrierung bei der Relying Party festgelegt hat.

    - `id`
      - : Ein {{jsxref("ArrayBuffer")}}, {{jsxref("TypedArray")}} oder {{jsxref("DataView")}}, das eine eindeutige ID für das Benutzerkonto darstellt. Dieser Wert darf höchstens 64 Byte lang sein und ist nicht zur Anzeige für den Benutzer vorgesehen.

    - `name`
      - : Ein String mit einer für Menschen lesbaren Kennung des Benutzerkontos, die dabei hilft, verschiedene Konten mit ähnlichen `displayName`-Werten zu unterscheiden. Dies kann eine E-Mail-Adresse (wie `"elaina.sanchez@example.com"`), eine Telefonnummer (beispielsweise `"+12345678901"`) oder eine andere Art von Benutzerkontokennung (beispielsweise `"ElainaSanchez667"`) sein.

## Beispiele

### Ein Public-Key-Credential erstellen

Dieses Beispiel erstellt ein `PublicKeyCredentialCreationOptions`-Objekt, gibt nur die erforderlichen Eigenschaften an und verwendet für alle übrigen die Standardwerte.

Anschließend übergibt es das Objekt an `navigator.credentials.create()`, um ein neues Public-Key-Credential zu erstellen.

```js
const publicKey = {
  challenge: challengeFromServer,
  rp: { id: "acme.com", name: "ACME Corporation" },
  user: {
    id: new Uint8Array([79, 252, 83, 72, 214, 7, 89, 26]),
    name: "jamiedoe",
    displayName: "Jamie Doe",
  },
  pubKeyCredParams: [{ type: "public-key", alg: -7 }],
};

const publicKeyCredential = await navigator.credentials.create({ publicKey });
```

Ein erfolgreicher Aufruf von `create()` gibt ein Promise zurück, das mit einer Instanz des Objekts [`PublicKeyCredential`](/de/docs/Web/API/PublicKeyCredential) erfüllt wird. Diese stellt ein Public-Key-Credential dar, das später zur Authentifizierung eines Benutzers über einen WebAuthn-Aufruf von [`get()`](/de/docs/Web/API/CredentialsContainer/get) verwendet werden kann. Die Eigenschaft [`PublicKeyCredential.response`](/de/docs/Web/API/PublicKeyCredential/response) enthält ein [`AuthenticatorAttestationResponse`](/de/docs/Web/API/AuthenticatorAttestationResponse)-Objekt, das Zugriff auf mehrere nützliche Informationen bietet, darunter Authenticator-Daten, den öffentlichen Schlüssel, Transportmechanismen und mehr.

```js
navigator.credentials.create({ publicKey }).then((publicKeyCredential) => {
  const response = publicKeyCredential.response;

  // Access attestationObject ArrayBuffer
  const attestationObj = response.attestationObject;

  // Access client JSON
  const clientJSON = response.clientDataJSON;

  // Return authenticator data ArrayBuffer
  const authenticatorData = response.getAuthenticatorData();

  // Return public key ArrayBuffer
  const pk = response.getPublicKey();

  // Return public key algorithm identifier
  const pkAlgo = response.getPublicKeyAlgorithm();

  // Return permissible transports array
  const transports = response.getTransports();
});
```

Ein Teil dieser Daten muss auf dem Server gespeichert werden, damit spätere Authentifizierungsvorgänge mit diesem Credential möglich sind – beispielsweise der öffentliche Schlüssel, der verwendete Algorithmus und die zulässigen Transportwege.

Weitere Informationen zum Gesamtablauf finden Sie unter [Ein Schlüsselpaar erstellen und einen Benutzer registrieren](/de/docs/Web/API/Web_Authentication_API#creating_a_key_pair_and_registering_a_user).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
