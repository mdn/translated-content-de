---
title: "XRSession: Methode requestReferenceSpace()"
short-title: requestReferenceSpace()
slug: Web/API/XRSession/requestReferenceSpace
l10n:
  sourceCommit: ff0e04fa1189a516b026ef4856d0e636868543d2
---

{{APIRef("WebXR Device API")}}{{SeeCompatTable}}{{SecureContext_Header}}

Die Methode **`requestReferenceSpace()`** der Schnittstelle [`XRSession`](/de/docs/Web/API/XRSession) gibt ein {{JSxRef("Promise")}} zurück, das je nach angefordertem Referenzraum mit einer Instanz von [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace) oder [`XRBoundedReferenceSpace`](/de/docs/Web/API/XRBoundedReferenceSpace) erfüllt wird.

## Syntax

```js-nolint
requestReferenceSpace(type)
```

### Parameter

- `type`
  - : Ein String, der den Typ des Referenzraums angibt, für den eine Instanz zurückgegeben werden soll. Der String muss einem der folgenden Werte entsprechen.

### Rückgabewert

Ein {{JSxRef("Promise")}}, das mit einem [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace)-Objekt erfüllt wird.

Die Typen von Referenzräumen sind nachfolgend aufgeführt, zusammen mit kurzen Informationen zu ihren Anwendungsfällen und den Schnittstellen, mit denen sie implementiert werden.

- `bounded-floor`
  - : Ein [`XRBoundedReferenceSpace`](/de/docs/Web/API/XRBoundedReferenceSpace), der dem Typ `local` ähnelt. Es wird jedoch nicht erwartet, dass sich der Benutzer über eine vorgegebene Grenze hinausbewegt, die durch [`boundsGeometry`](/de/docs/Web/API/XRBoundedReferenceSpace/boundsGeometry) im zurückgegebenen Objekt angegeben wird.
- `local`
  - : Ein [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace)-Referenzraum zur Positionsverfolgung, dessen nativer Ursprung sich nahe der Position des Betrachters zum Zeitpunkt der Erstellung der Sitzung befindet. Die genaue Position hängt von der zugrunde liegenden Plattform und Implementierung ab. Es wird erwartet, dass sich der Benutzer, wenn überhaupt, nur wenig von seiner Ausgangsposition entfernt. Die Positionsverfolgung ist für diesen Anwendungsfall optimiert. Bei Geräten mit Positionsverfolgung in sechs Freiheitsgraden (6DoF) versucht der Referenzraum `local`, den Ursprung relativ zur Umgebung stabil zu halten.
- `local-floor`
  - : Ein [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace), der dem Typ `local` ähnelt. Die Ausgangsposition liegt jedoch an einem sicheren Ort, an dem der Betrachter stehen kann und an dem der Wert der y-Achse auf Bodenhöhe 0 beträgt. Ist die Bodenhöhe nicht bekannt, schätzt der {{Glossary("user_agent", "User Agent")}} sie. Ist die geschätzte Bodenhöhe nicht null, sollte der Browser sie so runden, dass {{Glossary("Fingerprinting", "Fingerprinting")}} vermieden wird (wahrscheinlich auf den nächsten Zentimeter).
- `unbounded`
  - : Ein [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace)-Referenzraum zur Positionsverfolgung, der dem Benutzer vollständige Bewegungsfreiheit ermöglicht, möglicherweise auch über sehr große Entfernungen von seinem Ursprungspunkt. Die Position des Betrachters wird nicht durchgehend relativ zum Ursprung verfolgt. Die Positionsverfolgung ist auf Stabilität um die aktuelle Position des Benutzers herum optimiert, sodass sich der native Ursprung bei Bedarf verschieben kann.
- `viewer`
  - : Ein [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace)-Referenzraum zur Positionsverfolgung, dessen nativer Ursprung der Position und Ausrichtung des Betrachters folgt. Er wird für Umgebungen verwendet, in denen sich der Benutzer physisch bewegen kann, und wird von allen Instanzen von [`XRSession`](/de/docs/Web/API/XRSession) unterstützt, sowohl von immersiven als auch von Inline-Sitzungen. Am nützlichsten ist er jedoch für Inline-Sitzungen. Besonders hilfreich ist er bei der Bestimmung des Abstands zwischen dem Betrachter und einem Eingabegerät oder bei der Arbeit mit versetzten Referenzräumen. Ansonsten wird in der Regel häufiger einer der anderen Referenzraumtypen verwendet.

### Ausnahmen

Statt eine Ausnahme auszulösen, lehnt `requestReferenceSpace()` das zurückgegebene Promise mit einer [`DOMException`](/de/docs/Web/API/DOMException) ab, deren Name nachfolgend aufgeführt ist:

- `NotSupportedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Der angeforderte Referenzraum wird nicht unterstützt.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
