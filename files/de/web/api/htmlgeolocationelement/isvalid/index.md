---
title: "HTMLGeolocationElement: Eigenschaft isValid"
short-title: isValid
slug: Web/API/HTMLGeolocationElement/isValid
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("Navigation API")}}{{SeeCompatTable}}

Die schreibgeschützte Eigenschaft **`isValid`** der Schnittstelle [`HTMLGeolocationElement`](/de/docs/Web/API/HTMLGeolocationElement) gibt einen booleschen Wert zurück, der angibt, ob das zugehörige {{htmlelement("geolocation")}}-Element gültig oder ungültig ist. Wenn ein `<geolocation>`-Element ungültig ist (siehe [Ungültigkeit und Blockierung](/de/docs/Web/HTML/Guides/Permission_elements#validation_and_blocking)), kann es nicht verwendet werden.

Den Grund für die Ungültigkeit können Sie über die Eigenschaft [`HTMLGeolocationElement.invalidReason`](/de/docs/Web/API/HTMLGeolocationElement/invalidReason) abrufen.

## Wert

Ein boolescher Wert:

- Bei `true` ist das `<geolocation>`-Element gültig und funktionsfähig. Es kann verwendet werden, um Standortdaten anzufordern.
- Bei `false` ist das `<geolocation>`-Element ungültig und nicht funktionsfähig. Es kann nicht verwendet werden, um Standortdaten anzufordern.

Der Standardwert ist `false`.

## Beispiele

### Grundlegende Verwendung

```html
<geolocation></geolocation>
```

```js
const geo = document.querySelector("geolocation");
console.log(geo.isValid);
// true, provided the `<geolocation>` element is valid
```

Ein ausführlicheres Beispiel mit `isValid` finden Sie auf der Seite zu [`HTMLGeolocationElement.invalidReason`](/de/docs/Web/API/HTMLGeolocationElement/invalidReason).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{htmlelement("geolocation")}}-Element
