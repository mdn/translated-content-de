---
title: XRReferenceSpace
slug: Web/API/XRReferenceSpace
l10n:
  sourceCommit: 278a25ce377afe73bfce1d83bfa03e48aacd3536
---

{{APIRef("WebXR Device API")}}{{secureContext_header}}

Die Schnittstelle **`XRReferenceSpace`** der WebXR Device API beschreibt das Koordinatensystem einer bestimmten verfolgten Entität oder eines Objekts innerhalb der virtuellen Welt mit einem festgelegten Tracking-Verhalten. Das Tracking-Verhalten wird durch den [Referenzraumtyp](#referenzraumtypen) festgelegt, der beim Erstellen des Referenzraums an [`XRSession.requestReferenceSpace()`](/de/docs/Web/API/XRSession/requestReferenceSpace) übergeben wird.

{{InheritanceDiagram}}

## Instanzeigenschaften

_`XRReferenceSpace` erbt die Eigenschaften von [`EventTarget`](/de/docs/Web/API/EventTarget), definiert aber keine zusätzlichen Eigenschaften._

## Instanzmethoden

_`XRReferenceSpace` erbt außerdem Methoden von [`EventTarget`](/de/docs/Web/API/EventTarget) und definiert zusätzlich die folgende Methode._

- [`getOffsetReferenceSpace()`](/de/docs/Web/API/XRReferenceSpace/getOffsetReferenceSpace)
  - : Erstellt einen neuen Referenzraum desselben Typs wie das Objekt, auf dem Sie die Methode aufrufen, und gibt ihn zurück (also entweder `XRReferenceSpace` oder [`XRBoundedReferenceSpace`](/de/docs/Web/API/XRBoundedReferenceSpace)). Mit dem neuen Referenzraum können Sie eine Koordinate aus dem Referenzraum des Objekts, auf dem die Methode aufgerufen wurde, in einen anderen Koordinatenraum transformieren. Das ist nützlich, um Objekte beim Rendern zu positionieren und die nötigen Transformationen vorzunehmen, wenn sich die Position und/oder Ausrichtung des Betrachters im 3D-Raum ändert.

## Ereignisse

- [`reset`](/de/docs/Web/API/XRReferenceSpace/reset_event)
  - : Das Ereignis `reset` wird an ein `XRReferenceSpace`-Objekt gesendet, wenn der Browser einen sprunghaften Unterschied zwischen dem Ursprung des verfolgten Objekts und der Umgebung oder Position des Benutzers erkennt. Das kann beispielsweise passieren, nachdem der Benutzer sein XR-Gerät neu kalibriert hat oder das Gerät seinen Ursprung automatisch anpasst, nachdem es das Tracking verloren und wiederhergestellt hat.

## Beschreibung

`XRReferenceSpace` erweitert [`XRSpace`](/de/docs/Web/API/XRSpace) um Unterstützung für verschiedene Tracking-Verhaltensweisen und um die Methode [`getOffsetReferenceSpace()`](/de/docs/Web/API/XRReferenceSpace/getOffsetReferenceSpace), die einen neuen Referenzraum erstellt, dessen Ursprung relativ zu diesem Referenzraum verschoben oder gedreht ist.

Begrenzte Referenzräume (Typ `bounded-floor`) werden durch [`XRBoundedReferenceSpace`](/de/docs/Web/API/XRBoundedReferenceSpace) dargestellt. Diese Schnittstelle erbt von `XRReferenceSpace` und ergänzt die Begrenzung des Bereichs, in dem sich der Benutzer bewegen kann. Weitere Informationen finden Sie unter [Begrenzte Referenzräume verwenden](/de/docs/Web/API/WebXR_Device_API/Bounded_reference_spaces).

Der Ursprung jedes `XRReferenceSpace` ist immer so konfiguriert, dass +X nach rechts, +Y nach oben und +Z nach hinten zum Benutzer zeigt.

### Referenzraumtypen

Die folgende Liste beschreibt die einzelnen Referenzraumtypen, ihre Anwendungsfälle und die Schnittstelle, die sie implementiert.

- `bounded-floor`
  - : Ein [`XRBoundedReferenceSpace`](/de/docs/Web/API/XRBoundedReferenceSpace) für Erlebnisse im Raummaßstab, etwa eine Mal-App oder ein Tanzspiel, bei denen sich der Benutzer innerhalb eines festgelegten Bereichs bewegen kann. Der Ursprung liegt auf dem Boden, üblicherweise nahe der Mitte des Bereichs, und die y-Koordinate beträgt auf Bodenhöhe 0. Die Eigenschaft [`boundsGeometry`](/de/docs/Web/API/XRBoundedReferenceSpace/boundsGeometry) beschreibt die Begrenzung des Bereichs. So können Sie Inhalte, die der Benutzer erreichen muss, innerhalb dieser Begrenzung halten.
- `local`
  - : Ein `XRReferenceSpace` für Erlebnisse im Sitzen, etwa einen immersiven Videoplayer oder einen Rennsimulator, bei denen der Benutzer an einer Stelle bleiben muss, sich aber drehen oder zur Seite lehnen kann. Der Ursprung liegt bei der Erstellung des Referenzraums nahe der Position des Betrachters; seine genaue Position und Ausrichtung hängen vom Gerät und der Plattform ab. Sie können nicht davon ausgehen, dass y = 0 einer bestimmten Höhe entspricht, der Ursprung liegt aber normalerweise etwa auf Augenhöhe des Betrachters. Wenn der Benutzer seine Ansicht neu zentriert, verschiebt sich der Ursprung üblicherweise an die aktuelle Position des Betrachters, einschließlich ihrer Höhe (wenn der Benutzer also in die Hocke geht und dann neu zentriert, bewegen sich virtuelle Inhalte mit ihm nach unten). Dabei wird ein [`reset`](/de/docs/Web/API/XRReferenceSpace/reset_event)-Ereignis ausgelöst.
- `local-floor`
  - : Ein `XRReferenceSpace` für Erlebnisse im Stehen, etwa ein Actionspiel, bei dem der Benutzer an einer Stelle bleiben muss, sich aber drehen, zur Seite lehnen, ducken oder ausweichen kann. Der Ursprung liegt an einem Punkt auf dem Boden, an dem der Benutzer stehen kann, beispielsweise direkt unter der Ausgangsposition des Betrachters. Die y-Koordinate beträgt auf Bodenhöhe 0. Wenn der Benutzer seine Ansicht neu zentriert, kann sich der Ursprung zu einem anderen Punkt auf dem Boden verschieben und in eine andere Richtung weisen. Er bleibt jedoch auf Bodenhöhe (sodass virtuelle Inhalte in derselben Höhe über dem tatsächlichen Boden bleiben). Dabei wird ein [`reset`](/de/docs/Web/API/XRReferenceSpace/reset_event)-Ereignis ausgelöst. Wenn die Bodenhöhe unbekannt ist, schätzt der {{Glossary("user_agent", "User Agent")}} sie. Ist die Schätzung kein fester Standardwert, wird sie gerundet, um {{Glossary("Fingerprinting", "Fingerprinting")}} zu erschweren.
- `unbounded`
  - : Ein `XRReferenceSpace` für Erlebnisse wie einen Rundgang über ein Campusgelände oder die Vorschau einer Hausrenovierung, bei denen sich der Benutzer frei in seiner Umgebung bewegen kann. Der Ursprung liegt bei der Erstellung des Referenzraums nahe der Position des Betrachters. Es gibt keine Bodenhöhe, da der Benutzer Treppen oder Hügel hinauf- oder hinuntergehen kann. Das Tracking ist auf Stabilität in der Nähe der aktuellen Position des Benutzers optimiert. Deshalb kann der Ursprung im Laufe der Zeit von seinem Ausgangspunkt in der realen Welt abdriften. Inhalte, die in diesem Raum positioniert sind, können sich dadurch relativ zur realen Welt leicht verschieben. Dabei wird kein [`reset`](/de/docs/Web/API/XRReferenceSpace/reset_event)-Ereignis ausgelöst. Um Inhalte an einer Position in der realen Welt zu fixieren, verknüpfen Sie sie mit einem [`XRAnchor`](/de/docs/Web/API/XRAnchor).
- `viewer`
  - : Ein `XRReferenceSpace`, dessen nativer Ursprung der Position und Ausrichtung des Betrachters folgt. Dieser Typ wird für Umgebungen verwendet, in denen sich der Benutzer physisch bewegen kann. Er wird von allen [`XRSession`](/de/docs/Web/API/XRSession)-Instanzen unterstützt, sowohl von immersiven als auch von Inline-Sessions, ist aber besonders für Inline-Sessions nützlich. Er eignet sich insbesondere dazu, den Abstand zwischen dem Betrachter und einer Eingabequelle zu bestimmen oder mit versetzten Referenzräumen zu arbeiten. Ansonsten wird üblicherweise häufiger einer der anderen Referenzraumtypen verwendet.

### Einen XRReferenceSpace erstellen

Es gibt zwei Situationen, in denen Sie einen `XRReferenceSpace` benötigen. Die erste tritt beim Einrichten Ihrer Szene auf: Sie benötigen einen Referenzraum, der für die Dauer der [`XRSession`](/de/docs/Web/API/XRSession) die Sicht des Benutzers auf die Welt repräsentiert. Rufen Sie dazu die Methode [`requestReferenceSpace()`](/de/docs/Web/API/XRSession/requestReferenceSpace) von [`XRSession`](/de/docs/Web/API/XRSession) auf und geben Sie den gewünschten Referenzraumtyp an.

```js
xrSession.requestReferenceSpace("local").then((refSpace) => {
  xrReferenceSpace = refSpace;
  // …
});
```

Der Typ muss für die Session aktiviert sein. Andernfalls lehnt `requestReferenceSpace()` den Aufruf mit einem `NotSupportedError` ab. Der Typ `viewer` ist immer aktiviert; `local` ist für immersive Sessions aktiviert. Wenn Sie einen anderen Typ oder `local` in einer Inline-Session verwenden möchten, führen Sie ihn beim Erstellen der Session mit [`XRSystem.requestSession()`](/de/docs/Web/API/XRSystem/requestSession) in den Optionen `requiredFeatures` oder `optionalFeatures` auf. Das Gerät muss den Typ ebenfalls unterstützen. `bounded-floor` und `unbounded` sind nur in immersiven Sessions verfügbar.

Die zweite Situation, in der Sie möglicherweise einen neuen Referenzraum benötigen, ist das Verschieben des Ursprungs an eine neue Position. Das ist beispielsweise häufig erforderlich, wenn Benutzer sich in Ihrem Projekt mithilfe von Eingabegeräten wie Tastatur, Maus, Touchpad oder Gamecontroller durch die Umgebung bewegen können, die nicht über das XR-Gerät verbunden sind. Bewegungen, die mit diesen Eingabegeräten ausgeführt werden, werden vom XR-Gerät nicht verfolgt. Daher müssen Sie den Ursprung selbst entsprechend verschieben und auch etwaige Änderungen der Ausrichtung berücksichtigen.

Um die Sicht des Benutzers auf die Welt zu verschieben oder zu drehen, müssen Sie den `XRReferenceSpace` ändern, der diese Sicht repräsentiert. `XRReferenceSpace` ist jedoch unveränderlich. Deshalb müssen Sie stattdessen einen neuen Referenzraum erstellen, der die geänderte Sicht repräsentiert. Das geht einfach mit der Methode [`getOffsetReferenceSpace()`](/de/docs/Web/API/XRReferenceSpace/getOffsetReferenceSpace).

```js
let offsetTransform = new XRRigidTransform(
  { x: 2, y: 0, z: 1 },
  { x: 0, y: 0, z: 0, w: 1 },
);
xrReferenceSpace = xrReferenceSpace.getOffsetReferenceSpace(offsetTransform);
```

Dadurch wird der `XRReferenceSpace` durch einen neuen ersetzt, dessen Ursprung relativ zum bisherigen Ursprung bei (2, 0, 1) liegt. Die Ausrichtung wird durch ein Einheits-{{Glossary("quaternion", "Quaternion")}} angegeben. `{ x: 0, y: 0, z: 0, w: 1 }` bedeutet keine Drehung; der neue Referenzraum weist also in dieselbe Richtung wie der alte.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Grundlagen von WebXR](/de/docs/Web/API/WebXR_Device_API/Fundamentals)
- [Geometrie und Referenzräume in WebXR](/de/docs/Web/API/WebXR_Device_API/Geometry)
- [Blickpunkte und Betrachter: Kameras in WebXR simulieren](/de/docs/Web/API/WebXR_Device_API/Cameras)
- [Matrixberechnungen für das Web](/de/docs/Web/API/WebGL_API/Matrix_math_for_the_web)
- [Bewegung, Ausrichtung und Bewegungsabläufe](/de/docs/Web/API/WebXR_Device_API/Movement_and_motion)
- [Begrenzte Referenzräume verwenden](/de/docs/Web/API/WebXR_Device_API/Bounded_reference_spaces)
