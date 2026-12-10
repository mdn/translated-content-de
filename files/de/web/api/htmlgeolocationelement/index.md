---
title: HTMLGeolocationElement
slug: Web/API/HTMLGeolocationElement
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

Die **`HTMLGeolocationElement`**-Schnittstelle der [HTML DOM API](/de/docs/Web/API/HTML_DOM_API) repräsentiert das {{htmlelement("geolocation")}}-Element und ermöglicht den Zugriff auf dessen Eigenschaften und Ereignisse.

Dieses Element basiert auf der [`HTMLElement`](/de/docs/Web/API/HTMLElement)-Schnittstelle und erbt deren Eigenschaften und Methoden.

> [!NOTE]
> Das `<geolocation>`-Element und die `HTMLGeolocationElement`-Schnittstelle ermöglichen es Benutzern, ihre Standortdaten auf eine einheitlichere und intuitivere Weise mit der Seite zu teilen als mit der älteren [Geolocation API](/de/docs/Web/API/Geolocation_API).

{{InheritanceDiagram}}

## Konstruktor

- [`HTMLGeolocationElement()`](/de/docs/Web/API/HTMLGeolocationElement/HTMLGeolocationElement) {{experimental_inline}}
  - : Erstellt eine neue `HTMLGeolocationElement`-Objektinstanz. Dieser Konstruktor wird nicht direkt aufgerufen, sondern über eine DOM-Methode wie [`Document.createElement()`](/de/docs/Web/API/Document/createElement).

## Instanzeigenschaften

_Erbt außerdem Eigenschaften von der übergeordneten Schnittstelle [`HTMLElement`](/de/docs/Web/API/HTMLElement)._

- [`autolocate`](/de/docs/Web/API/HTMLGeolocationElement/autolocate) {{experimental_inline}}
  - : Ein boolescher Wert, der angibt, ob der Browser unmittelbar Standortdaten anfordern soll, wenn das `<geolocation>`-Element gerendert wird, sofern die Berechtigung zuvor erteilt wurde. Spiegelt den Wert des [`autolocate`](/de/docs/Web/HTML/Reference/Elements/geolocation#autolocate)-Attributs des `<geolocation>`-Elements wider.
- [`error`](/de/docs/Web/API/HTMLGeolocationElement/error) {{readonlyinline}} {{experimental_inline}}
  - : Ein [`GeolocationPositionError`](/de/docs/Web/API/GeolocationPositionError)-Objekt mit Fehlerinformationen, falls das Abrufen der Daten fehlschlägt.
- [`initialPermissionStatus`](/de/docs/Web/API/HTMLGeolocationElement/initialPermissionStatus) {{readonlyinline}} {{experimental_inline}} {{deprecated_inline}}
  - : Ein Aufzählungswert, der den Berechtigungsstatus für die `geolocation`-Funktion beim ersten Laden der Seite angibt.
- [`invalidReason`](/de/docs/Web/API/HTMLGeolocationElement/invalidReason) {{readonlyinline}} {{experimental_inline}}
  - : Ein Aufzählungswert, der den Grund angibt, warum das `<install>`-Element ungültig ist.
- [`isValid`](/de/docs/Web/API/HTMLGeolocationElement/isValid) {{readonlyinline}} {{experimental_inline}}
  - : Ein boolescher Wert, der angibt, ob das `<geolocation>`-Element gültig oder ungültig ist.
- [`permissionStatus`](/de/docs/Web/API/HTMLGeolocationElement/permissionStatus) {{readonlyinline}} {{experimental_inline}}
  - : Eine Zeichenfolge, die den aktuellen Berechtigungsstatus für die `geolocation`-Funktion angibt.
- [`position`](/de/docs/Web/API/HTMLGeolocationElement/position) {{readonlyinline}} {{experimental_inline}}
  - : Ein [`GeolocationPosition`](/de/docs/Web/API/GeolocationPosition)-Objekt, das die Position des Benutzers angibt, wenn die Standortdaten erfolgreich abgerufen wurden.
- [`watch`](/de/docs/Web/API/HTMLGeolocationElement/watch) {{experimental_inline}}
  - : Ein boolescher Wert, der angibt, ob der Browser die Standortdaten des Benutzers bei jeder Positionsänderung des Geräts fortlaufend aktualisieren oder nur einmal abrufen soll. Spiegelt den Wert des [`watch`](/de/docs/Web/HTML/Reference/Elements/geolocation#watch)-Attributs des `<geolocation>`-Elements wider.

## Instanzmethoden

_Erbt Methoden von der übergeordneten Schnittstelle [`HTMLElement`](/de/docs/Web/API/HTMLElement)._

## Ereignisse

_Erbt außerdem Ereignisse von der übergeordneten Schnittstelle [`HTMLElement`](/de/docs/Web/API/HTMLElement)._

- [`location`](/de/docs/Web/API/HTMLGeolocationElement/location_event) {{experimental_inline}}
  - : Wird ausgelöst, wenn der Browser Standortdaten empfängt oder, falls die Anforderung der Standortdaten fehlgeschlagen ist, Fehlerinformationen erhält.
- [`promptaction`](/de/docs/Web/API/HTMLGeolocationElement/promptaction_event) {{experimental_inline}}
  - : Wird ausgelöst, wenn der Benutzer das `<geolocation>`-Element aktiviert und im daraufhin angezeigten Dialog eine Option auswählt, um die `geolocation`-Berechtigung zu erteilen oder zu verweigern.
- [`promptdismiss`](/de/docs/Web/API/HTMLGeolocationElement/promptdismiss_event) {{experimental_inline}}
  - : Wird ausgelöst, wenn der Benutzer das `<geolocation>`-Element aktiviert und den daraufhin angezeigten Dialog über die Schaltfläche „Schließen“ oder die <kbd>Esc</kbd>-Taste schließt.
- [`validationstatuschange`](/de/docs/Web/API/HTMLGeolocationElement/validationstatuschange_event) {{experimental_inline}}
  - : Wird ausgelöst, wenn sich der Validierungsstatus des {{htmlelement("geolocation")}}-Elements ändert. Diese Änderung zeigt sich in einem geänderten Wert der [`invalidReason`](/de/docs/Web/API/HTMLGeolocationElement/invalidReason)-Eigenschaft und, falls das Element gültig oder ungültig geworden ist, auch in einem geänderten Wert der [`isValid`](/de/docs/Web/API/HTMLGeolocationElement/isValid)-Eigenschaft.

## Beschreibung

Die `HTMLGeolocationElement`-Schnittstelle repräsentiert das {{htmlelement("geolocation")}}-Element. Dieses erstellt ein interaktives Steuerelement, über das Benutzer ihre Standortdaten mit der Seite teilen können.

Wenn Benutzer das Steuerelement aktivieren, wird ihnen ein Dialogfeld angezeigt, in dem sie um Erlaubnis gebeten werden, ihre Standortdaten zu teilen. Erteilen sie die Berechtigung, versucht der Browser, die Standortdaten mithilfe der Geolocation API im Hintergrund abzurufen.

Standardmäßig fordert der Browser die Standortdaten einmalig an, als wäre die Methode [`Geolocation.getCurrentPosition()`](/de/docs/Web/API/Geolocation/getCurrentPosition) aufgerufen worden. Wenn das Attribut [`watch`](/de/docs/Web/HTML/Reference/Elements/geolocation#watch) jedoch auf `true` gesetzt ist, aktualisiert der Browser die Daten bei jeder Positionsänderung des Geräts, als wäre [`Geolocation.watchPosition()`](/de/docs/Web/API/Geolocation/watchPosition) aufgerufen worden.

Wenn die Datenanforderung abgeschlossen ist, wird das Ereignis [`location`](/de/docs/Web/API/HTMLGeolocationElement/location_event) ausgelöst. Darauf können Sie entsprechend reagieren, indem Sie beispielsweise die Daten abrufen und den Standort auf einer Karte darstellen.

- Wenn die Standortdaten erfolgreich abgerufen wurden, stehen sie in der Eigenschaft [`HTMLGeolocationElement.position`](/de/docs/Web/API/HTMLGeolocationElement/position) zur Verfügung, die ein [`GeolocationPosition`](/de/docs/Web/API/GeolocationPosition)-Objekt enthält.
- Wenn das Abrufen der Daten fehlschlägt, stehen Fehlerinformationen in der Eigenschaft [`HTMLGeolocationElement.error`](/de/docs/Web/API/HTMLGeolocationElement/error) zur Verfügung, die ein [`GeolocationPositionError`](/de/docs/Web/API/GeolocationPositionError)-Objekt enthält.

Mit den Ereignissen [`promptaction`](/de/docs/Web/API/HTMLGeolocationElement/promptaction_event) und [`promptdismiss`](/de/docs/Web/API/HTMLGeolocationElement/promptdismiss_event) können Sie auf Interaktionen des Benutzers mit dem `<geolocation>`-Dialogfeld reagieren. Wenn der Benutzer den Zugriff auf die Daten verweigert hat, können Sie ihn beispielsweise bitten, eine andere Auswahl zu treffen.

Wenn ein {{htmlelement("geolocation")}}-Element ungültig ist (siehe [Ungültigkeit und Blockierung](/de/docs/Web/HTML/Guides/Permission_elements#validation_and_blocking)), kann es nicht verwendet werden. Ob es ungültig ist, können Sie über die Eigenschaft [`HTMLGeolocationElement.isValid`](/de/docs/Web/API/HTMLGeolocationElement/isValid) prüfen. Den Grund für die Ungültigkeit können Sie über die Eigenschaft [`HTMLGeolocationElement.invalidReason`](/de/docs/Web/API/HTMLGeolocationElement/invalidReason) abrufen.

## Beispiele

### Grundlegende Verwendung

Minimale Beispiele, die das `<geolocation>`-Element und das zugehörige `HTMLGeolocationElement`-Objekt zum Abrufen von Standortdaten verwenden, finden Sie in unserem [Grundbeispiel](https://mdn.github.io/dom-examples/geolocation-element/basic-example/) ([Quellcode](https://github.com/mdn/dom-examples/tree/main/geolocation-element/basic-example)) und im [Grundbeispiel mit fortlaufender Standortabfrage](https://mdn.github.io/dom-examples/geolocation-element/basic-watch-example/) ([Quellcode](https://github.com/mdn/dom-examples/tree/main/geolocation-element/basic-watch-example)).

Eine schrittweise Erläuterung finden Sie auf der Referenzseite zu [`<geolocation>`](/de/docs/Web/HTML/Reference/Elements/geolocation#basic_usage_example).

### Beispiel mit eingebetteter Karte

Dieses Beispiel verwendet das `<geolocation>`-Element, um Ihren aktuellen Standort abzurufen und ihn auf einer mit [Leaflet JS](https://leafletjs.com/) gerenderten Karte darzustellen. Außerdem verwendet es als Alternative eine reguläre `<button>`-Schaltfläche, um die Standortdaten in Browsern abzurufen, die `<geolocation>` nicht unterstützen.

#### HTML

Wir fügen ein `<geolocation>`-Element mit dem Attribut `autolocate` ein. Dadurch versucht der Browser, die Standortdaten automatisch abzurufen, sofern die `geolocation`-Berechtigung zuvor erteilt wurde. Innerhalb des `<geolocation>`-Elements verschachteln wir als Alternative ein {{htmlelement("button")}}-Element. Es wird in Browsern gerendert, die `<geolocation>` nicht unterstützen, und ermöglicht dort die Anforderung von Standortdaten.

```html
<geolocation autolocate>
  <button id="fallback">Use location</button>
</geolocation>
```

Als Nächstes fügen wir ein {{htmlelement("p")}}-Element ein, in dem Statusmeldungen und Fehler ausgegeben werden.

```html
<p id="status">Status:</p>
```

Schließlich fügen wir ein {{htmlelement("div")}}-Element ein, in dem die Karte gerendert wird.

```html
<div id="map"></div>
```

#### JavaScript

In unserem Skript rufen wir zunächst eine Referenz auf das `<p>`-Element für Statusmeldungen ab:

```js
const statusElem = document.querySelector("#status");
```

Als Nächstes prüfen wir mit `typeof HTMLGeolocationElement === "function"`, ob das `<geolocation>`-Element unterstützt wird:

```js
if (typeof HTMLGeolocationElement === "function") {
  // <geolocation> is supported
} else {
  // <geolocation> is not supported; use fallback button
}
```

Wenn `<geolocation>` unterstützt wird, wird der `if`-Block ausgeführt. Zunächst wird darin eine Referenz auf das `<geolocation>`-Element abgerufen:

```js
const geo = document.querySelector("geolocation");
```

Als Nächstes fügen wir dem resultierenden `HTMLGeolocationElement`-Objekt einen Event-Listener für [`location`](/de/docs/Web/API/HTMLGeolocationElement/location_event) hinzu, um zu erkennen, wann die Standortdatenanforderung abgeschlossen ist. Wenn die Daten erfolgreich zurückgegeben werden, greifen wir über die Eigenschaft [`HTMLGeolocationElement.position`](/de/docs/Web/API/HTMLGeolocationElement/position) darauf zu und lesen die Werte für Breiten- und Längengrad aus. Wir geben diese in der Konsole aus und stellen sie anschließend auf einer Karte dar. Dazu übergeben wir sie zusammen mit einer Referenz auf das `HTMLGeolocationElement`-Objekt an die Funktion `drawMap()`, die wir später definieren. Falls die Datenanforderung fehlschlägt, greifen wir über die Eigenschaft [`HTMLGeolocationElement.error`](/de/docs/Web/API/HTMLGeolocationElement/error) auf den Fehler zu und geben die Fehlermeldung in der Konsole aus.

```js
geo.addEventListener("location", () => {
  if (geo.position) {
    console.log(
      `${geo.position.coords.latitude},${geo.position.coords.longitude}`,
    );
    drawMap(geo.position.coords.latitude, geo.position.coords.longitude, geo);
  } else if (geo.error) {
    console.log(geo.error.message);
  }
});
```

Danach fügen wir dem resultierenden `HTMLGeolocationElement`-Objekt Event-Listener für [`promptdismiss`](/de/docs/Web/API/HTMLGeolocationElement/promptdismiss_event) und [`promptaction`](/de/docs/Web/API/HTMLGeolocationElement/promptaction_event) hinzu. Damit können wir Funktionen ausführen, wenn der Benutzer den `<geolocation>`-Dialog schließt beziehungsweise eine Option darin auswählt.

```js
geo.addEventListener("promptdismiss", notifyUserRetrySelection);
geo.addEventListener("promptaction", notifyUserGrantPermission);
```

Zum Abschluss des `if`-Blocks definieren wir die Funktionen `notifyUserRetrySelection()` und `notifyUserGrantPermission()`, auf die in den beiden zuvor eingerichteten Event-Listenern verwiesen wird. Die erste Funktion gibt im Statusabsatz eine Meldung aus, die den Benutzer auffordert, die Schaltfläche erneut zu drücken und den Standortzugriff zu erlauben. In diesem Fall möchten wir immer, dass der Benutzer es erneut versucht. Die zweite Funktion prüft anhand der Eigenschaft [`HTMLGeolocationElement.permissionStatus`](/de/docs/Web/API/HTMLGeolocationElement/permissionStatus), ob der Berechtigungsstatus `denied` oder `prompt` ist. Falls ja, bitten wir den Benutzer, die Schaltfläche erneut zu drücken und den Standortzugriff zu erlauben. Wenn die Berechtigung bereits erteilt wurde, ist diese Aufforderung nicht nötig.

```js
function notifyUserRetrySelection() {
  statusElem.textContent =
    'Please press the "Use location" button again and allow location for this site.';
}

function notifyUserGrantPermission() {
  if (geo.permissionStatus === "denied" || geo.permissionStatus === "prompt") {
    statusElem.textContent =
      'Please press the "Use location" button again and allow location for this site.';
  }
}
```

Wenn `<geolocation>` nicht unterstützt wird, wird der `else`-Block ausgeführt. Zunächst wird darin eine Referenz auf das alternative `<button>`-Element abgerufen:

```js
const fallback = document.querySelector("#fallback");
```

Als Nächstes fügen wir dem resultierenden `HTMLButtonElement`-Objekt einen Event-Handler für `click` hinzu. Darin verwenden wir einen Aufruf von [`Geolocation.getCurrentPosition()`](/de/docs/Web/API/Geolocation/getCurrentPosition), um die Erfolgs- und Fehlerfälle des `HTMLGeolocationElement`-Codepfads nachzubilden. Das Ergebnis ist dasselbe: Entweder stellen wir die Standortdaten auf einer Karte dar, indem wir sie zusammen mit einer Referenz auf das `HTMLButtonElement`-Objekt an die Funktion `drawMap()` übergeben, oder wir geben die Fehlermeldung im Statusabsatz aus.

```js
fallback.addEventListener("click", () => {
  navigator.geolocation.getCurrentPosition(
    (position) => {
      drawMap(position.coords.latitude, position.coords.longitude, fallback);
    },
    (error) => {
      statusElem.textContent += `${error.message}, `;
    },
  );
});
```

Zum Schluss definieren wir die Funktion `drawMap()`. Sie nimmt die Werte für Breiten- und Längengrad sowie eine Referenz auf die Schaltfläche entgegen, die den Vorgang ausgelöst hat. Der Funktionskörper verwendet Code von [Leaflet JS](https://leafletjs.com/) (eine Erläuterung finden Sie im [Leaflet-Schnellstartleitfaden](https://leafletjs.com/examples/quick-start/)), um den Standort des Benutzers auf einer Karte darzustellen. Außerdem gibt die Funktion eine Erfolgsmeldung im Statusabsatz aus und blendet die Schaltfläche aus. Letzteres vereinfacht das Beispiel und verhindert Fehler, falls der Benutzer die Schaltfläche nach einem erfolgreichen Aufruf erneut drückt.

```js
function drawMap(lat, long, btn) {
  const map = L.map("map").setView([lat, long], 13);
  L.tileLayer("https://tile.openstreetmap.org/{z}/{x}/{y}.png", {
    maxZoom: 19,
    attribution:
      '&copy; <a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a>',
  }).addTo(map);
  const marker = L.marker([lat, long]).addTo(map);

  statusElem.textContent = "Map drawn successfully.";
  btn.style.display = "none";
}
```

#### Ergebnis

Sie können diesen Code [live ausführen](https://mdn.github.io/dom-examples/geolocation-element/embedded-map/) ([Quellcode](https://github.com/mdn/dom-examples/tree/main/geolocation-element/embedded-map)). Sehen Sie sich die Demos nach Möglichkeit sowohl in einem unterstützenden als auch in einem nicht unterstützenden Browser an. Beachten Sie, wie sich der Ablauf des Berechtigungsdialogs unterscheidet, wenn Sie die Verwendung von `geolocation` erlauben.

Probieren Sie außerdem Folgendes aus:

- Nachdem Sie die `geolocation`-Berechtigung erteilt und die Karte gesehen haben, widerrufen Sie die Berechtigung über die Bedienelemente des Browsers und laden Sie die Seite neu, um das Beispiel zurückzusetzen.
- Verweigern Sie nun die Berechtigung zur Verwendung von `geolocation` oder schließen Sie den Berechtigungsdialog. Beachten Sie, wie die zuvor eingerichteten Event-Listener für `promptdismiss` und `promptaction` eine Meldung im Statusabsatz ausgeben, die dem Benutzer bei der Verwendung der Seite hilft.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Das {{htmlelement("geolocation")}}-Element
- Die [Permissions Policy](/de/docs/Web/HTTP/Guides/Permissions_Policy) {{httpheader("Permissions-Policy/geolocation", "geolocation")}}
- [Geolocation API](/de/docs/Web/API/Geolocation_API)
- [Permissions API](/de/docs/Web/API/Permissions_API)
- [Einführung in das HTML-Element `<geolocation>`](https://developer.chrome.com/blog/geolocation-html-element) auf developer.chrome.com (2026)
