---
title: HTMLInstallElement
slug: Web/API/HTMLInstallElement
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

Die **`HTMLInstallElement`**-Schnittstelle der [HTML-DOM-API](/de/docs/Web/API/HTML_DOM_API) repräsentiert das {{htmlelement("install")}}-Element und bietet Zugriff auf dessen Eigenschaften und Ereignisse. Das `<install>`-Element erstellt eine Schaltfläche, die beim Betätigen den Browser anweist, eine {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} zu installieren.

{{InheritanceDiagram}}

## Instanzeigenschaften

_Erbt außerdem Eigenschaften von der übergeordneten Schnittstelle [`HTMLElement`](/de/docs/Web/API/HTMLElement)._

- [`invalidReason`](/de/docs/Web/API/HTMLInstallElement/invalidReason) {{readonlyinline}} {{experimental_inline}}
  - : Ein Aufzählungswert, der angibt, warum das `<install>`-Element ungültig ist.
- [`isValid`](/de/docs/Web/API/HTMLInstallElement/isValid) {{readonlyinline}} {{experimental_inline}}
  - : Ein boolescher Wert, der angibt, ob das `<install>`-Element gültig oder ungültig ist.
- [`manifest`](/de/docs/Web/API/HTMLInstallElement/manifest) {{experimental_inline}}
  - : Eine Zeichenfolge mit der URL des [Web-App-Manifests](/de/docs/Web/Progressive_web_apps/Manifest), das die zu installierende App definiert. Sie spiegelt den Wert des [`manifest`](/de/docs/Web/HTML/Reference/Elements/install#manifest)-Attributs des zugehörigen `<install>`-Elements wider.
- [`manifestId`](/de/docs/Web/API/HTMLInstallElement/manifestId) {{experimental_inline}}
  - : Eine Zeichenfolge mit der ID der zu installierenden PWA. Sie spiegelt den Wert des [`manifestId`](/de/docs/Web/HTML/Reference/Elements/install#manifestid)-Attributs des zugehörigen `<install>`-Elements wider.

## Instanzmethoden

_Erbt Methoden von der übergeordneten Schnittstelle [`HTMLElement`](/de/docs/Web/API/HTMLElement)._

## Ereignisse

_Erbt außerdem Ereignisse von der übergeordneten Schnittstelle [`HTMLElement`](/de/docs/Web/API/HTMLElement)._

- [`installresult`](/de/docs/Web/API/HTMLInstallElement/installresult_event) {{experimental_inline}}
  - : Wird ausgelöst, wenn ein mit einem {{htmlelement("install")}}-Element gestarteter Installationsversuch für eine PWA abgeschlossen ist. Das Ereignis kann verwendet werden, um festzustellen, ob der Installationsversuch erfolgreich war.
- [`validationstatuschange`](/de/docs/Web/API/HTMLInstallElement/validationstatuschange_event) {{experimental_inline}}
  - : Wird ausgelöst, wenn sich der Validierungsstatus des {{htmlelement("install")}}-Elements ändert. Diese Änderung zeigt sich in einem geänderten Wert der Eigenschaft [`invalidReason`](/de/docs/Web/API/HTMLInstallElement/invalidReason) und, falls das Element gültig oder ungültig geworden ist, auch in einem geänderten Wert der Eigenschaft [`isValid`](/de/docs/Web/API/HTMLInstallElement/isValid).

## Beschreibung

Die `HTMLInstallElement`-Schnittstelle repräsentiert das {{htmlelement("install")}}-Element. Dieses erstellt eine Schaltfläche, mit der sich eine {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} auf dem Gerät der Benutzerin oder des Benutzers installieren lässt. Die Schaltfläche ist einheitlicher, flexibler und leichter zu finden als die integrierte Installationsfunktion des Browsers.

Ob eine Installation erfolgreich war, können Sie prüfen, indem Sie auf das Ereignis [`installresult`](/de/docs/Web/API/HTMLInstallElement/installresult_event) reagieren und die Eigenschaft [`result`](/de/docs/Web/API/InstallResultEvent/result) des Ereignisobjekts abfragen.

Wenn ein {{htmlelement("install")}}-Element ungültig ist (siehe [Validierung und Blockierung](/de/docs/Web/HTML/Guides/Permission_elements#validation_and_blocking)), kann es nicht verwendet werden. Ob es ungültig ist, können Sie über die Eigenschaft [`HTMLInstallElement.isValid`](/de/docs/Web/API/HTMLInstallElement/isValid) prüfen. Den Grund für die Ungültigkeit können Sie über die Eigenschaft [`HTMLInstallElement.invalidReason`](/de/docs/Web/API/HTMLInstallElement/invalidReason) abrufen.

## Beispiele

Sehen Sie sich auch unsere [Demos zur PWA-Installation](https://mdn.github.io/pwa-examples/install-demos/) an.

### Grundlegende Verwendung

Wenn eine Landingpage für eine PWA ein `<install>`-Element enthält:

```html
<install></install>
```

Können Sie eine Referenz darauf abrufen und auf seine Eigenschaften zugreifen:

```js
const installElem = document.querySelector("install");
console.log(installElem.manifestId);
console.log(installElem.manifest);
console.log(installElem.isValid);
console.log(installElem.invalidReason);
```

Wenn Sie nach Betätigung der Installationsschaltfläche feststellen möchten, ob die Installation erfolgreich war, können Sie einen Event-Listener für [`installresult`](/de/docs/Web/API/HTMLInstallElement/installresult_event) hinzufügen und die Eigenschaft [`result`](/de/docs/Web/API/InstallResultEvent/result) des Ereignisobjekts abfragen:

```js
installElem.addEventListener("installresult", (e) => {
  console.log(`Install result: ${e.result}`);
});
```

Änderungen am Validierungsstatus des `<install>`-Elements können Sie außerdem mit einem Event-Listener für [`validationstatuschange`](/de/docs/Web/API/HTMLInstallElement/validationstatuschange_event) verfolgen:

```js
installElem.addEventListener("validationstatuschange", (e) => {
  console.log(e);
  console.log(installElem.isValid);
  if (!installElem.isValid) {
    console.log(installElem.invalidReason);
  }
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{htmlelement("install")}}-Element
- [Installation aus Ihrer PWA heraus auslösen](/de/docs/Web/Progressive_web_apps/How_to/Trigger_install_prompt)
- [PWAs installierbar machen](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)
- [Web-Apps installieren und deinstallieren](/de/docs/Web/Progressive_web_apps/Guides/Installing)
