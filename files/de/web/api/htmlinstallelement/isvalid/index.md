---
title: "HTMLInstallElement: Eigenschaft isValid"
short-title: isValid
slug: Web/API/HTMLInstallElement/isValid
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

Die schreibgeschützte Eigenschaft **`isValid`** der Schnittstelle [`HTMLInstallElement`](/de/docs/Web/API/HTMLInstallElement) ist ein boolescher Wert, der angibt, ob das zugehörige {{htmlelement("install")}}-Element gültig oder ungültig ist (siehe [Ungültigkeit und Blockierung](/de/docs/Web/HTML/Guides/Permission_elements#validation_and_blocking)). Wenn ein `<install>`-Element ungültig ist, kann es nicht verwendet werden.

Um herauszufinden, warum es ungültig ist, prüfen Sie die Eigenschaft [`HTMLInstallElement.invalidReason`](/de/docs/Web/API/HTMLInstallElement/invalidReason). Mit dem Ereignis [`validationstatuschange`](/de/docs/Web/API/HTMLInstallElement/validationstatuschange_event) können Sie auch erkennen, wenn sich `invalidReason` oder `isValid` ändert.

## Wert

Ein boolescher Wert:

- Bei `true` ist das `<install>`-Element gültig. Es kann zur Installation einer {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} verwendet werden.
- Bei `false` ist das `<install>`-Element ungültig. Es kann nicht zur Installation einer PWA verwendet werden.

Der Standardwert ist `false`.

## Beispiele

### Angaben zur Gültigkeit ausgeben

Betrachten Sie die folgende `<install>`-Schaltfläche:

```html
<install></install>
```

Sie können ihr wie folgt einen Event-Listener für [`validationstatuschange`](/de/docs/Web/API/HTMLInstallElement/validationstatuschange_event) hinzufügen:

```js
const installElem = document.querySelector("install");

installElem.addEventListener("validationstatuschange", (e) => {
  console.log(`isValid: ${installElem.isValid}`);
  if (!installElem.isValid) {
    console.log(`invalidReason: ${installElem.invalidReason}`);
  }
});
```

So wird bei einer Änderung des Validierungsstatus der Wert von `isValid` protokolliert. Wenn das Element ungültig ist, wird auch [`invalidReason`](/de/docs/Web/API/HTMLInstallElement/invalidReason) protokolliert.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`HTMLInstallElement.invalidReason`](/de/docs/Web/API/HTMLInstallElement/invalidReason)
- Ereignis [`validationstatuschange`](/de/docs/Web/API/HTMLInstallElement/validationstatuschange_event)
- Element {{htmlelement("install")}}
