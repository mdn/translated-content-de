---
title: "HTMLGeolocationElement: invalidReason-Eigenschaft"
short-title: invalidReason
slug: Web/API/HTMLGeolocationElement/invalidReason
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("Navigation API")}}{{SeeCompatTable}}

Die schreibgeschützte Eigenschaft **`invalidReason`** der Schnittstelle [`HTMLGeolocationElement`](/de/docs/Web/API/HTMLGeolocationElement) gibt einen Aufzählungswert zurück, der angibt, warum das zugehörige {{htmlelement("geolocation")}}-Element ungültig ist, sofern dies der Fall ist. Wenn ein `<geolocation>`-Element ungültig ist (siehe [Ungültigkeit und Blockierung](/de/docs/Web/HTML/Guides/Permission_elements#validation_and_blocking)), kann es nicht funktionieren.

Sie können mit der Eigenschaft [`HTMLGeolocationElement.isValid`](/de/docs/Web/API/HTMLGeolocationElement/isValid) prüfen, ob das `<geolocation>`-Element gültig ist. Änderungen an `invalidReason` oder `isValid` können Sie über das Ereignis [`validationstatuschange`](/de/docs/Web/API/HTMLGeolocationElement/validationstatuschange_event) erkennen.

## Wert

Ein Aufzählungswert, der einen [Grund für die Ungültigkeit](/de/docs/Web/HTML/Guides/Permission_elements#invalid_reasons) angibt, oder die leere Zeichenfolge (`""`), wenn das Element gültig ist.

## Beispiele

### Ungültigkeit durch zu viele Elemente auf einer Seite

Wenn wir vier `<geolocation>`-Elemente in eine Seite einfügen:

```html
<geolocation></geolocation>
<geolocation></geolocation>
<geolocation></geolocation>
<geolocation></geolocation>
```

Sie funktionieren nicht, und ihre `invalidReason`-Eigenschaften geben `unsuccessful_registration` zurück. Auf einer Seite sind höchstens drei `<geolocation>`-Elemente zulässig.

### Gründe für die Ungültigkeit untersuchen

In unserem [Beispiel zur Untersuchung von Gründen für die Ungültigkeit](https://mdn.github.io/dom-examples/geolocation-element/exploring-invalid-reasons/) ([Quellcode](https://github.com/mdn/dom-examples/tree/main/geolocation-element/exploring-invalid-reasons)) sehen Sie einige der verschiedenen Gründe, aus denen ein `<geolocation>`-Element ungültig sein kann.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{htmlelement("geolocation")}}-Element
