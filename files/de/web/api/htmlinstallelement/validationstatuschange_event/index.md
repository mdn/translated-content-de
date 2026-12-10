---
title: "HTMLInstallElement: validationstatuschange-Ereignis"
short-title: validationstatuschange
slug: Web/API/HTMLInstallElement/validationstatuschange_event
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

Das Ereignis **`validationstatuschange`** der Schnittstelle [`HTMLInstallElement`](/de/docs/Web/API/HTMLInstallElement) wird ausgelöst, wenn sich der Validierungsstatus des Elements {{htmlelement("install")}} ändert. Diese Änderung zeigt sich in einer Änderung der Eigenschaft [`invalidReason`](/de/docs/Web/API/HTMLInstallElement/invalidReason). Wenn das Element gültig oder ungültig geworden ist (siehe [Invalidierung und Blockierung](/de/docs/Web/HTML/Guides/Permission_elements#validation_and_blocking)), ändert sich außerdem die Eigenschaft [`isValid`](/de/docs/Web/API/HTMLInstallElement/isValid).

## Syntax

Verwenden Sie den Ereignisnamen in Methoden wie [`addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener) oder legen Sie eine Event-Handler-Eigenschaft fest.

```js-nolint
addEventListener("validationstatuschange", (event) => { })

onvalidationstatuschange = (event) => { }
```

## Ereignistyp

Ein [`Event`](/de/docs/Web/API/Event).

## Beispiele

### Angaben zur Gültigkeit ausgeben

Betrachten Sie die folgende `<install>`-Schaltfläche:

```html
<install></install>
```

Sie können ihr wie folgt einen Event-Listener für `validationstatuschange` hinzufügen:

```js
const installElem = document.querySelector("install");

installElem.addEventListener("validationstatuschange", (e) => {
  console.log(`isValid: ${installElem.isValid}`);
  if (!installElem.isValid) {
    console.log(`invalidReason: ${installElem.invalidReason}`);
  }
});
```

Wenn sich der Validierungsstatus ändert, wird so der Wert von [`isValid`](/de/docs/Web/API/HTMLInstallElement/isValid) protokolliert. Ist das Element ungültig, wird außerdem [`invalidReason`](/de/docs/Web/API/HTMLInstallElement/invalidReason) protokolliert.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`isValid`](/de/docs/Web/API/HTMLInstallElement/isValid)
- [`invalidReason`](/de/docs/Web/API/HTMLInstallElement/invalidReason)
- Element {{htmlelement("install")}}
