---
title: "HTMLGeolocationElement: Ereignis validationstatuschange"
short-title: validationstatuschange
slug: Web/API/HTMLGeolocationElement/validationstatuschange_event
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

Das Ereignis **`validationstatuschange`** der Schnittstelle [`HTMLGeolocationElement`](/de/docs/Web/API/HTMLGeolocationElement) wird ausgelöst, wenn sich der Validierungsstatus des {{htmlelement("geolocation")}}-Elements ändert. Diese Änderung zeigt sich in der Eigenschaft [`invalidReason`](/de/docs/Web/API/HTMLGeolocationElement/invalidReason). Wenn das Element gültig oder ungültig geworden ist (siehe [Invalidierung und Blockierung](/de/docs/Web/HTML/Guides/Permission_elements#validation_and_blocking)), ändert sich auch die Eigenschaft [`isValid`](/de/docs/Web/API/HTMLGeolocationElement/isValid).

## Syntax

Verwenden Sie den Ereignisnamen in [`addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener):

```js-nolint
addEventListener("validationstatuschange", (event) => { })
```

Alternativ können Sie der [Event-Handler-Eigenschaft](/de/docs/Web/API/Document_Object_Model/Events#using_onevent_properties) der Schnittstelle einen Wert zuweisen:

```js-nolint
onvalidationstatuschange = (event) => { }
```

## Ereignistyp

Ein [`Event`](/de/docs/Web/API/Event).

## Beispiele

### Mit `validationstatuschange` Gründe für die Ungültigkeit anzeigen

In unserer [Demo zur Untersuchung von Gründen für die Ungültigkeit](https://mdn.github.io/dom-examples/geolocation-element/exploring-invalid-reasons/) ([Quellcode](https://github.com/mdn/dom-examples/tree/main/geolocation-element/exploring-invalid-reasons)) verwenden wir einen Event-Handler für `validationstatuschange`, um zu melden, wenn ein `<geolocation>`-Element gültig wird, und den Grund für die Ungültigkeit auszugeben, wenn es ungültig wird:

```js
geo.addEventListener("validationstatuschange", () => {
  if (geo.isValid) {
    reasonElem.textContent = `<geolocation> is valid`;
  } else {
    reasonElem.textContent = `Invalid reason: ${geo.invalidReason}`;
  }
});
```

Bei jeder Änderung des Validierungsstatus prüfen wir mit [`HTMLGeolocationElement.isValid`](/de/docs/Web/API/HTMLGeolocationElement/isValid), ob das `<geolocation>`-Element gültig ist. Ist dies der Fall, geben wir eine entsprechende Meldung im Textinhalt des `<p>`-Elements aus. Ist das `<geolocation>`-Element ungültig, geben wir den Wert von [`HTMLGeolocationElement.invalidReason`](/de/docs/Web/API/HTMLGeolocationElement/invalidReason) im Textinhalt des `<p>`-Elements aus.

Eine vollständige Erläuterung dieses Beispiels finden Sie auf der Seite zu [`HTMLGeolocationElement.invalidReason`](/de/docs/Web/API/HTMLGeolocationElement/invalidReason).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{htmlelement("geolocation")}}-Element
