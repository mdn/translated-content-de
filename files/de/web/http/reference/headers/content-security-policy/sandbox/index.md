---
title: "Content-Security-Policy: sandbox-Direktive"
short-title: sandbox
slug: Web/HTTP/Reference/Headers/Content-Security-Policy/sandbox
l10n:
  sourceCommit: 85628e2c72ae955d7f2d4f42b5fce8534da77d5a
---

Die **`sandbox`**-Direktive des HTTP-Headers {{HTTPHeader("Content-Security-Policy")}} (CSP) aktiviert für die angeforderte Ressource eine Sandbox, ähnlich dem Attribut [`sandbox`](/de/docs/Web/HTML/Reference/Elements/iframe#sandbox) von {{HTMLElement("iframe")}}.
Sie schränkt die Aktionen einer Seite ein: Sie verhindert unter anderem Pop-ups und die Ausführung von Plugins und Skripten und erzwingt eine Same-Origin-Policy.

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">CSP-Version</th>
      <td>1.1 / 2</td>
    </tr>
    <tr>
      <th scope="row">Direktivtyp</th>
      <td>{{Glossary("Document_directive", "Dokumentdirektive")}}</td>
    </tr>
    <tr>
      <th colspan="2" scope="row">
        Diese Direktive wird weder im Element {{HTMLElement("meta")}} noch im Header-Feld {{HTTPHeader("Content-Security-policy-Report-Only")}} unterstützt.
      </th>
    </tr>
  </tbody>
</table>

## Syntax

```http
Content-Security-Policy: sandbox;
Content-Security-Policy: sandbox <value>;
Content-Security-Policy: sandbox <value> <value>;
```

Der Direktivenwert kann weggelassen werden, um alle Sandbox-Einschränkungen anzuwenden. Alternativ können Sie einen oder mehrere durch Leerzeichen getrennte Werte aus der folgenden Liste angeben, um bestimmte Einschränkungen aufzuheben:

- `allow-downloads`
  - : Ermöglicht das Herunterladen von Dateien über ein Element {{HTMLElement("a")}} oder {{HTMLElement("area")}} mit dem Attribut [download](/de/docs/Web/HTML/Reference/Elements/a#download) sowie durch Navigationen, die zum Herunterladen einer Datei führen.
    Dies funktioniert unabhängig davon, ob der Benutzer auf den Link geklickt hat oder JavaScript-Code den Download ohne Benutzerinteraktion ausgelöst hat.
- `allow-forms`
  - : Ermöglicht der Seite, Formulare abzusenden. Wird dieses Schlüsselwort nicht verwendet, werden Formulare normal angezeigt. Beim Absenden werden jedoch weder Eingaben validiert noch Daten an einen Webserver gesendet oder ein Dialog geschlossen.
- `allow-modals`
  - : Ermöglicht der Seite, modale Fenster über [`Window.alert()`](/de/docs/Web/API/Window/alert), [`Window.confirm()`](/de/docs/Web/API/Window/confirm), [`Window.print()`](/de/docs/Web/API/Window/print) und [`Window.prompt()`](/de/docs/Web/API/Window/prompt) zu öffnen. Das Öffnen eines {{HTMLElement("dialog")}} ist unabhängig von diesem Schlüsselwort erlaubt. Außerdem kann die Seite das Ereignis [`BeforeUnloadEvent`](/de/docs/Web/API/BeforeUnloadEvent) empfangen.
- `allow-orientation-lock`
  - : Ermöglicht der Ressource, die [Bildschirmausrichtung zu sperren](/de/docs/Web/API/Screen/lockOrientation).
- `allow-pointer-lock`
  - : Ermöglicht der Seite, die [Pointer Lock API](/de/docs/Web/API/Pointer_Lock_API) zu verwenden.
- `allow-popups`
  - : Erlaubt Pop-ups, die beispielsweise durch [`Window.open()`](/de/docs/Web/API/Window/open) oder `target="_blank"` erzeugt werden.
    Wird dieses Schlüsselwort nicht verwendet, schlägt das Anzeigen von Pop-ups ohne Fehlermeldung fehl.
- `allow-popups-to-escape-sandbox`
  - : Ermöglicht einem Dokument in einer Sandbox, neue Fenster zu öffnen, ohne die Sandbox-Einschränkungen auf diese zu übertragen. So kann beispielsweise eine Werbeanzeige eines Drittanbieters sicher in einer Sandbox ausgeführt werden, ohne dass dieselben Einschränkungen für die Seite gelten, auf die die Anzeige verweist.
- `allow-presentation`
  - : Ermöglicht einbettenden Seiten zu steuern, ob ein iframe eine [Präsentationssitzung](/de/docs/Web/API/PresentationRequest) starten kann.
- `allow-same-origin`
  - : Ermöglicht einer Ressource in einer Sandbox, ihren {{Glossary("origin", "Ursprung")}} beizubehalten.
    Andernfalls wird eine Ressource in einer Sandbox so behandelt, als stamme sie von einem {{Glossary("Origin#opaque_origin", "opaken Ursprung")}}. Dadurch schlagen Prüfungen der {{Glossary("same-origin_policy", "Same-Origin-Policy")}} stets fehl, sodass die Ressource nicht auf [`localstorage` und `document.cookie`](/de/docs/Web/Security/Defenses/Same-origin_policy#cross-origin_data_storage_access) sowie bestimmte JavaScript-APIs zugreifen kann.
    Der Wert des {{httpheader("Origin")}}-Headers von Ressourcen in einer Sandbox ohne das Schlüsselwort `allow-same-origin` ist `null`.
- `allow-scripts`
  - : Ermöglicht der Seite, Skripte auszuführen, aber keine Pop-up-Fenster zu öffnen. Wird dieses Schlüsselwort nicht verwendet, ist die Ausführung von Skripten nicht erlaubt.
- `allow-storage-access-by-user-activation` {{experimental_inline}}
  - : Ermöglicht der Ressource, mithilfe der [Storage Access API](/de/docs/Web/API/Storage_Access_API) Zugriff auf die Speichermöglichkeiten des übergeordneten Dokuments anzufordern.
- `allow-top-navigation`
  - : Ermöglicht der Ressource, den obersten Browsing-Kontext (den mit dem Namen `_top`) zu navigieren.
- `allow-top-navigation-by-user-activation`
  - : Ermöglicht der Ressource, den obersten Browsing-Kontext zu navigieren, jedoch nur, wenn dies durch eine Benutzeraktion ausgelöst wird.
- `allow-top-navigation-to-custom-protocols`
  - : Erlaubt Navigationen zu anderen Protokollen als `http`, die im Browser integriert oder [von einer Website registriert](/de/docs/Web/API/Navigator/registerProtocolHandler) wurden. Diese Funktion wird auch durch die Schlüsselwörter `allow-popups` oder `allow-top-navigation` aktiviert.

> [!NOTE]
> `allow-top-navigation` und verwandte Werte sind nur für eingebettete Dokumente (etwa untergeordnete iframes) sinnvoll. Bei eigenständigen Dokumenten haben diese Werte keine Wirkung, da das Dokument selbst der oberste Browsing-Kontext ist.

## Beispiele

### Eine einzelne Einschränkung aufheben

Diese Richtlinie erlaubt der Seite, Skripte auszuführen, während alle anderen Sandbox-Einschränkungen bestehen bleiben:

```http
Content-Security-Policy: sandbox allow-scripts;
```

### Mehrere Einschränkungen aufheben

Mehrere Einschränkungen lassen sich durch eine durch Leerzeichen getrennte Liste von Werten aufheben:

```http
Content-Security-Policy: sandbox allow-scripts allow-forms allow-same-origin;
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{HTTPHeader("Content-Security-Policy")}}
- Attribut [`sandbox`](/de/docs/Web/HTML/Reference/Elements/iframe#sandbox) von {{HTMLElement("iframe")}}-Elementen
