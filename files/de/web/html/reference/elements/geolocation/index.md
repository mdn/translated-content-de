---
title: HTML-Element `<geolocation>` zur Standortbestimmung
short-title: <geolocation>
slug: Web/HTML/Reference/Elements/geolocation
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{SeeCompatTable}}

Das [HTML](/de/docs/Web/HTML)-Element **`<geolocation>`** erstellt ein interaktives Steuerelement, mit dem Benutzer ihre Standortdaten mit der Seite teilen können.

Es bietet:

- Eine intuitive, vom Browser bereitgestellte Benutzeroberfläche.
- Einen Ablauf zur Verwaltung der erforderlichen Berechtigungen für die `geolocation`-Funktion.
- API-Funktionen zum Zugriff auf Standortdaten und zur Reaktion auf empfangene Standortdaten und Änderungen der Berechtigungen.

## Attribute

Dieses Element unterstützt die [globalen Attribute](/de/docs/Web/HTML/Reference/Global_attributes).

- `autolocate` {{experimental_inline}}
  - : Ein boolesches Attribut, das bei `true` festlegt, dass der Browser sofort Standortdaten abrufen soll, sobald das `<geolocation>`-Element gerendert wird, sofern die Berechtigung bereits erteilt wurde. Bei `false` werden Standortdaten erst abgerufen, wenn der Benutzer das Steuerelement aktiviert. Der Standardwert ist `false`.

    Wurde die Berechtigung noch nicht erteilt, hat dieses Attribut keine Wirkung.

- `watch` {{experimental_inline}}
  - : Ein boolesches Attribut, das bei `true` festlegt, dass der Browser Standortdaten abrufen soll, wenn sich die Position des Geräts des Benutzers ändert. Bei `false` werden Standortdaten nur einmal abgerufen. Der Standardwert ist `false`.

## Beschreibung

Das `<geolocation>`-Element stellt ein deklaratives, vom Browser bereitgestelltes Steuerelement zum Teilen von Standortdaten bereit. In Chrome zeigt die Schaltfläche beispielsweise ein Kartennadel-Symbol und einen verständlichen Text („Use location“ bei englischsprachigen Inhalten). Es handelt sich um ein [Berechtigungselement](/de/docs/Web/HTML/Guides/Permission_elements).

Es ermöglicht außerdem eine intuitive Verwaltung der Benutzerberechtigungen. Wenn ein Benutzer in Chrome beispielsweise den Zugriff auf Standortdaten zuvor verweigert oder den Berechtigungsdialog ohne Auswahl geschlossen hat, kann er die Schaltfläche erneut drücken und seine Entscheidung ändern. Hat er die Berechtigung zuvor verweigert, weisen ihn nachfolgende Dialoge darauf hin und fragen, ob er die Freigabe der Standortdaten weiterhin verweigern oder nun erlauben möchte.

Die DOM-API-Schnittstelle des Elements, [`HTMLGeolocationElement`](/de/docs/Web/API/HTMLGeolocationElement), bietet Funktionen für den Zugriff auf zurückgegebene Positionsdaten, den aktuellen Berechtigungsstatus und Fehler bei einem fehlgeschlagenen Datenabruf. Dadurch muss weniger JavaScript-Logik geschrieben werden. Sie stellt außerdem Ereignisse bereit, mit denen Code ausgeführt werden kann, wenn Standortdaten empfangen werden, sich der Berechtigungsstatus ändert oder Benutzer mit dem Berechtigungsdialog interagieren.

> [!NOTE]
> Aus Leistungsgründen sind auf einer Seite höchstens drei `<geolocation>`-Elemente zulässig. Wird diese Grenze überschritten, wird die Funktionalität aller `<geolocation>`-Elemente deaktiviert.

Weitere Informationen zu Funktionen, die `<geolocation>` mit anderen Berechtigungselementen gemeinsam hat, finden Sie in unserem Leitfaden zu [Berechtigungselementen](/de/docs/Web/HTML/Guides/Permission_elements). Dazu gehören die Sprache der Schaltfläche, Fallback-Inhalte, Validierungs- und Sperrmechanismen, Einschränkungen bei der Gestaltung und Barrierefreiheitsfunktionen.

### Beziehung zur Geolocation API

Die [Geolocation API](/de/docs/Web/API/Geolocation_API) bietet eine ältere Alternative für den Umgang mit Standortdaten. Diese API hat einige Nachteile, die das `<geolocation>`-Element beheben soll. Insbesondere müssen die Benutzeroberfläche und die zugrunde liegende Logik zum Anfordern der Daten jedes Mal neu implementiert werden, und die Handhabung der Berechtigungen kann wenig intuitiv sein.

Das `<geolocation>`-Element nutzt im Hintergrund Funktionen der Geolocation API. Standardmäßig fordert der Browser Standortdaten einmalig an, als würde die Methode [`Geolocation.getCurrentPosition()`](/de/docs/Web/API/Geolocation/getCurrentPosition) aufgerufen. Ist das Attribut `watch` jedoch auf `true` gesetzt, aktualisiert der Browser die Daten bei jeder Änderung der Geräteposition, als würde [`Geolocation.watchPosition()`](/de/docs/Web/API/Geolocation/watchPosition) aufgerufen.

Bei erfolgreichem Abruf sind die Daten in der Eigenschaft [`HTMLGeolocationElement.position`](/de/docs/Web/API/HTMLGeolocationElement/position) verfügbar, die ein [`GeolocationPosition`](/de/docs/Web/API/GeolocationPosition)-Objekt enthält. Schlägt der Abruf fehl, stehen Fehlerinformationen in der Eigenschaft [`HTMLGeolocationElement.error`](/de/docs/Web/API/HTMLGeolocationElement/error) zur Verfügung, die ein [`GeolocationPositionError`](/de/docs/Web/API/GeolocationPositionError)-Objekt enthält.

## Beispiele

### Einfaches Anwendungsbeispiel

In diesem Beispiel wird das `<geolocation>`-Element verwendet, um Ihren aktuellen Standort abzurufen. Dieser wird unterhalb der Schaltfläche in einem {{htmlelement("p")}}-Element ausgegeben. Für Browser, die das Element nicht unterstützen, verwendet das Beispiel außerdem eine normale `<button>`-Schaltfläche als Fallback.

#### HTML

Wir fügen ein `<geolocation>`-Element mit einem darin verschachtelten `<button>` als Fallback ein. Dieser wird in Browsern angezeigt, die `<geolocation>` nicht unterstützen. Außerdem fügen wir ein `<p>`-Element für die Ausgabe von Standortdaten und Fehlern hinzu.

```html
<geolocation>
  <button id="fallback">Use location</button>
</geolocation>
<p id="output"></p>
```

#### JavaScript

In unserem Skript rufen wir zunächst eine Referenz auf das `<p>`-Ausgabeelement ab. Anschließend prüfen wir mit `typeof HTMLGeolocationElement === "function"`, ob das `<geolocation>`-Element unterstützt wird:

- Wird es unterstützt, rufen wir zunächst eine Referenz auf das `<geolocation>`-Element ab und fügen einen Event-Listener für das Ereignis [`location`](/de/docs/Web/API/HTMLGeolocationElement/location_event) hinzu. Wenn die Schaltfläche gedrückt und die Daten abgerufen wurden, gibt der Listener die Koordinaten (Breitengrad, Längengrad) im `<p>`-Ausgabeelement aus. Diese werden über die Eigenschaft [`position`](/de/docs/Web/API/HTMLGeolocationElement/position) abgerufen. Schlägt der Datenabruf fehl, gibt er stattdessen eine über die Eigenschaft [`error`](/de/docs/Web/API/HTMLGeolocationElement/error) abgerufene Fehlermeldung aus.
- Wird es nicht unterstützt, rufen wir eine Referenz auf das Fallback-Element `<button>` ab und rufen dieselben Daten ab und geben sie aus. Diesmal verwenden wir jedoch einen Event-Listener für `click` auf der Schaltfläche und einen Aufruf von [`Geolocation.getCurrentPosition()`](/de/docs/Web/API/Geolocation/getCurrentPosition), um die Daten abzurufen.

```js
const outputElem = document.querySelector("#output");

if (typeof HTMLGeolocationElement === "function") {
  const geo = document.querySelector("geolocation");
  geo.addEventListener("location", () => {
    if (geo.position) {
      outputElem.textContent += `(${geo.position.coords.latitude},${geo.position.coords.longitude}), `;
    } else if (geo.error) {
      outputElem.textContent += `${geo.error.message}, `;
    }
  });
} else {
  const fallback = document.querySelector("#fallback");
  fallback.addEventListener("click", () => {
    navigator.geolocation.getCurrentPosition(
      (position) => {
        outputElem.textContent += `(${position.coords.latitude}, ${position.coords.longitude}), `;
      },
      (error) => {
        outputElem.textContent += `${error.message}, `;
      },
    );
  });
}
```

#### Ergebnis

Sie können den Code [live ausführen](https://mdn.github.io/dom-examples/geolocation-element/basic-example/) ([Quellcode](https://github.com/mdn/dom-examples/tree/main/geolocation-element/basic-example)). Es gibt auch eine Version dieses Beispiels, bei der das Attribut `watch` auf dem `<geolocation>`-Element gesetzt ist und die deshalb bei jeder Änderung der Geräteposition des Benutzers Standortdaten abruft ([live ausführen](https://mdn.github.io/dom-examples/geolocation-element/basic-watch-example/), [Quellcode](https://github.com/mdn/dom-examples/tree/main/geolocation-element/basic-watch-example)).

Sehen Sie sich die Demos nach Möglichkeit sowohl in einem unterstützten als auch in einem nicht unterstützten Browser an. Achten Sie darauf, wie sich der Ablauf des Berechtigungsdialogs unterscheidet, wenn Sie die Verwendung von `geolocation` erlauben oder verweigern.

Eine schrittweise Erläuterung eines umfangreicheren Beispiels, das aus Standortdaten eine Karte Ihrer Umgebung erstellt, finden Sie auf der Referenzseite zu [`HTMLGeolocationElement`](/de/docs/Web/API/HTMLGeolocationElement).

## Technische Zusammenfassung

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">
        <a href="/de/docs/Web/HTML/Guides/Content_categories"
          >Inhaltskategorien</a
        >
      </th>
      <td>
        <a href="/de/docs/Web/HTML/Guides/Content_categories#flow_content"
          >Flussinhalt</a
        >,
        <a href="/de/docs/Web/HTML/Guides/Content_categories#phrasing_content"
          >Formulierungsinhalt</a
        >, interaktiver Inhalt, wahrnehmbarer Inhalt.
      </td>
    </tr>
    <tr>
      <th scope="row">Zulässiger Inhalt</th>
      <td>Beliebiger geeigneter transparenter Fallback-Inhalt.</td>
    </tr>
    <tr>
      <th scope="row">Weglassen von Tags</th>
      <td>Nicht zulässig; sowohl das Start- als auch das End-Tag sind erforderlich.</td>
    </tr>
    <tr>
      <th scope="row">Zulässige Elternelemente</th>
      <td>Jedes Element, das Formulierungsinhalt akzeptiert.</td>
    </tr>
    <tr>
      <th scope="row">Implizite ARIA-Rolle</th>
      <td>
        <a href="https://w3c.github.io/html-aria/#dfn-no-corresponding-role"
          >Keine entsprechende Rolle</a
        >
      </td>
    </tr>
    <tr>
      <th scope="row">Zulässige ARIA-Rollen</th>
      <td>
        <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/button_role"><code>button</code></a>
      </td>
    </tr>
    <tr>
      <th scope="row">DOM-Schnittstelle</th>
      <td>[`HTMLGeolocationElement`](/de/docs/Web/API/HTMLGeolocationElement)</td>
    </tr>
  </tbody>
</table>

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`HTMLGeolocationElement`](/de/docs/Web/API/HTMLGeolocationElement)
- Die [Permissions Policy](/de/docs/Web/HTTP/Guides/Permissions_Policy) {{httpheader("Permissions-Policy/geolocation", "geolocation")}}
- [Geolocation API](/de/docs/Web/API/Geolocation_API)
- [Permissions API](/de/docs/Web/API/Permissions_API)
- [Einführung in das HTML-Element `<geolocation>`](https://developer.chrome.com/blog/geolocation-html-element) auf developer.chrome.com (2026)
