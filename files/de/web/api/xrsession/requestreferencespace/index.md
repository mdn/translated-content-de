---
title: "XRSession: Methode requestReferenceSpace()"
short-title: requestReferenceSpace()
slug: Web/API/XRSession/requestReferenceSpace
l10n:
  sourceCommit: 278a25ce377afe73bfce1d83bfa03e48aacd3536
---

{{APIRef("WebXR Device API")}}{{SeeCompatTable}}{{SecureContext_Header}}

Die Methode **`requestReferenceSpace()`** der [`XRSession`](/de/docs/Web/API/XRSession)-Schnittstelle gibt ein {{JSxRef("Promise")}} zurück, das je nach angefordertem Referenzraumtyp mit einer Instanz von [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace) oder [`XRBoundedReferenceSpace`](/de/docs/Web/API/XRBoundedReferenceSpace) erfüllt wird.

## Syntax

```js-nolint
requestReferenceSpace(type)
```

### Parameter

- `type`
  - : Ein String, der den Typ des Referenzraums angibt, für den eine Instanz zurückgegeben werden soll.
    Der String muss einer der [Referenzraumtypen](/de/docs/Web/API/XRReferenceSpace#reference_space_types) sein: `bounded-floor`, `local`, `local-floor`, `unbounded` oder `viewer`.

### Rückgabewert

Ein {{JSxRef("Promise")}}, das mit einem [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace)-Objekt erfüllt wird oder, wenn `type` den Wert `bounded-floor` hat, mit einem [`XRBoundedReferenceSpace`](/de/docs/Web/API/XRBoundedReferenceSpace)-Objekt.

### Ausnahmen

Anstatt Ausnahmen direkt auszulösen, lehnt `requestReferenceSpace()` das zurückgegebene Promise mit einer [`DOMException`](/de/docs/Web/API/DOMException) ab, deren Name nachstehend aufgeführt ist:

- `NotSupportedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Der angeforderte Referenzraumtyp wurde beim Erstellen der Sitzung nicht als Feature aktiviert oder ist für dieses Gerät beziehungsweise diesen Sitzungsmodus nicht verfügbar.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
