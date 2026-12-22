---
title: Geometrie und Referenzräume in WebXR
slug: Web/API/WebXR_Device_API/Geometry
l10n:
  sourceCommit: 278a25ce377afe73bfce1d83bfa03e48aacd3536
---

{{DefaultAPISidebar("WebXR Device API")}}

Grundsätzlich werden Szenen für die Darstellung mit [WebXR](/de/docs/Web/API/WebXR_Device_API) in Augmented-Reality- und Virtual-Reality-Umgebungen mithilfe von [WebGL](/de/docs/Web/API/WebGL_API) gerendert. Daher haben die beiden APIs viele Gestaltungskonzepte gemeinsam. Damit Szenen mit XR-Headsets und ähnlichen Geräten in echtem 3D dargestellt werden können, führt WebXR jedoch zusätzliche Konzepte ein, die Sie verstehen sollten.

In diesem Artikel erläutern wir, wie WebXR die Geometrie von WebGL erweitert und wie die Positionen und Ausrichtungen physischer und virtueller Objekte mithilfe von Räumen und insbesondere Referenzräumen in Beziehung zueinander beschrieben werden.

Der Artikel [Räumliche Nachverfolgung in WebXR](/de/docs/Web/API/WebXR_Device_API/Spatial_tracking) baut auf diesen Informationen auf. Er beschreibt, wie die physische Position und Ausrichtung des Kopfes der Benutzer sowie möglicherweise weiterer Körperteile wie der Hände in die digitale Welt übertragen werden. Außerdem erläutert er, wie die relativen Positionen physischer und virtueller Objekte bei ihrer Bewegung nachverfolgt werden, damit die Szene korrekt gerendert und zusammengesetzt werden kann.

## Grundlagen der 3D-Geometrie

Hier betrachten wir die mathematischen Operationen, die erforderlich sind, um Positionen, Ausrichtungen und Bewegungen von Objekten im virtuellen Raum zu berechnen. Dabei berücksichtigen wir auch die Person, die die Szene betrachtet. Eine umfassende Einführung in die Geometrie sowie in die Verwendung von Matrizen und Vektoren zur Verwaltung der 3D-Darstellung einer Szene würde jedoch den Rahmen dieses Artikels sprengen. Weitere Informationen zu den einzelnen Operationen finden Sie unter [Matrizenrechnung für das Web](/de/docs/Web/API/WebGL_API/Matrix_math_for_the_web).

### Einheiten

Bevor wir die Geometrie des von WebXR verwendeten 3D-Raums näher betrachten, sollten wir zunächst die Maßeinheiten verstehen, die in dieser 3D-Welt gelten.

#### Längen und Entfernungen

WebGL misst alle Entfernungen und Längen in **Metern**. WebXR übernimmt diesen Standard sowie die Festlegung, dass die Welt ein Würfel mit einer Breite, Höhe und Tiefe von jeweils zwei Metern ist. Jede der drei Achsen hat einen Mindestwert von -1,0 und einen Höchstwert von 1,0. Der Mittelpunkt des Würfels liegt bei (0, 0, 0).

![Diagramm eines WebXR-Raums, dessen X-, Y- und Z-Koordinatenachsen jeweils einen Mindestwert von -1 und einen Höchstwert von 1 haben.](defaultspacedimensions.svg)

Dieser Raum von acht Kubikmetern umfasst für Ihren Code das gesamte Universum. Die Koordinaten aller Elemente, die Sie zeichnen, müssen auf diesen Raum abgebildet werden – entweder ausdrücklich in Ihrem Code oder durch eine Transformation, die die Koordinaten aller Vertices anpasst. Am effizientesten ist es natürlich, Ihre Objekte und Ihren Code so zu gestalten, dass sie dasselbe Koordinatensystem wie WebGL verwenden.

Beim Rendern werden die Koordinaten und Längen von WebGL automatisch an die Größe des Viewports angepasst, in dem die Szene dargestellt wird.

#### Winkel

Winkel werden im **[Bogenmaß](https://en.wikipedia.org/wiki/Radians)** angegeben. Um Grad in Bogenmaß umzurechnen, multiplizieren Sie den Gradwert mit `π/180`. Der folgende Codeausschnitt zeigt die beiden einfachen Funktionen `degreesToRadians()` und `radiansToDegrees()`, die zwischen diesen Maßeinheiten für Winkel umrechnen.

```js
const RADIANS_PER_DEGREE = Math.PI / 180.0;

let degreesToRadians = (deg) => deg * RADIANS_PER_DEGREE;
let radiansToDegrees = (rad) => rad / RADIANS_PER_DEGREE;
```

#### Zeitpunkte und Zeitspannen

> [!NOTE]
> Aus Sicherheitsgründen weist `DOMHighResTimeStamp` in der Regel eine
> geringe Ungenauigkeit auf, damit die Zeitangaben nicht für {{Glossary("Fingerprinting", "Fingerprinting")}} und zeitbasierte
> Angriffe verwendet werden können.

Alle Zeitpunkte und Zeitspannen in WebXR werden mit dem Typ [`DOMHighResTimeStamp`](/de/docs/Web/API/DOMHighResTimeStamp) gemessen. Dabei handelt es sich um einen Gleitkommawert mit doppelter Genauigkeit, der die Zeit in Millisekunden relativ zu einem Startzeitpunkt angibt. Da es sich um einen Gleitkommawert handelt, kann die Genauigkeit je nach Plattform und Hardware deutlich unter einer Millisekunde liegen.

Die Zeit wird vor allem verwendet, um zu bestimmen, wie viel Zeit seit dem Zeichnen des vorherigen Animationsframes vergangen ist. Daher sind die Zeitangaben normalerweise auf die Bildwiederholfrequenz des Displays abgestimmt – oder auf einen Bruchteil davon, wenn die Framerate aus Leistungsgründen begrenzt werden muss. Bei einer Framerate von 60 FPS steigt der Zeitwert somit üblicherweise in Schritten von 1/60 Sekunde. Rechnerisch bedeutet das, dass die Frames im Idealfall in Abständen von 16,6667 Millisekunden gerendert werden.

### Geometrische Operationen mit Matrizen

Wir bieten einen [Leitfaden zur Matrizenrechnung in der 3D-Geometrie](/de/docs/Web/API/WebGL_API/Matrix_math_for_the_web). Er erläutert unter anderem, wie Matrizen für die drei grundlegenden Transformationen beim Rendern von 3D-Szenen eingesetzt werden:

- **[Translation](/de/docs/Web/API/WebGL_API/Matrix_math_for_the_web#translation_matrix)** bezeichnet die Verwendung einer Matrix, um die Position eines Punkts im virtuellen Raum zu verschieben. Diese Verschiebung kann entlang jeder Achse des Objekts oder einer beliebigen Kombination dieser Achsen erfolgen.
- **[Rotation](/de/docs/Web/API/WebGL_API/Matrix_math_for_the_web#rotation_matrix)** bezeichnet die Anwendung einer Matrix, die einen Punkt um den Ursprung des Koordinatensystems des Objekts dreht.
- **[Skalierung](/de/docs/Web/API/WebGL_API/Matrix_math_for_the_web#scale_matrix)** bezeichnet die Verwendung einer Matrix, um die Größe eines Objekts zu ändern.

Wenn wir sagen, dass eine Transformation auf einen Punkt angewendet wird, gilt dies entsprechend auch für eine _Menge_ von Punkten. Ein Objekt wird durch eine Anzahl von Polygonen dargestellt, die aus Punkten im Raum bestehen. Wenden Sie dieselbe Transformation auf jeden Punkt eines Objekts an, wird damit das gesamte Objekt transformiert. Transformationen lassen sich auch auf Vektoren anwenden, da Vektoren mithilfe von Koordinatenwerten beschrieben werden, die ihre Richtung und Größe festlegen.

## Zu den Ursprüngen von Räumen

Eine vollständige XR-Szene – ob virtuell oder erweitert – setzt sich aus einem bis möglicherweise mehreren Dutzend Bezugsrahmen zusammen. Jedes Objekt innerhalb der Szene, das Positions- und Ausrichtungsdaten direkt mit dem WebXR-System austauschen muss, muss diese Informationen so bereitstellen können, dass sie von anderen Objekten der Szene verstanden und bei Bedarf angepasst werden können.

Bei Augmented Reality (AR) ist dies notwendig, weil virtuelle Objekte in die reale Welt eingefügt werden müssen. Sie müssen nicht nur korrekt platziert werden, sondern dürfen auch nicht scheinbar von selbst umherwandern, wenn sich die Perspektive der Benutzer ändert. Bei Virtual Reality (VR) geht es darum, ein Raumgefühl zu erzeugen, bei dem die Bewegungen der Benutzer exakt mit den auf dem virtuellen Display dargestellten Bildern übereinstimmen. So werden Brüche zwischen Bewegung und Darstellung vermieden, die Unwohlsein oder Schlimmeres auslösen könnten.

Es geht also darum, ein Raumgefühl zu schaffen. Aus Sicht der XR-Entwicklung ist die Gestaltung der Umgebung der Teil, der für Ihre Benutzer am wichtigsten ist. Wie in der Architektur oder beim Bühnenbild können Sie durch eine räumliche Umgebung Stimmungen und Erlebnisse schaffen. Die Gestaltung dieses Raums hängt davon ab, wie Benutzer mit ihm interagieren und ihn erkunden können, und beeinflusst diese Möglichkeiten zugleich.

> [!NOTE]
> Ein Raum enthält typischerweise Elemente im Vordergrund, in mittlerer Entfernung und im Hintergrund. Das richtige Gleichgewicht kann ein einzigartiges Gefühl der Präsenz erzeugen und Ihre Benutzer durch die Umgebung führen. Der Vordergrund umfasst Objekte und Schnittstellen, mit denen direkt interagiert werden kann. In mittlerer Entfernung befinden sich Objekte, mit denen in gewissem Umfang interagiert werden kann oder denen man sich nähern kann, um sie genauer zu betrachten und sich eingehender mit ihnen zu befassen. Der Hintergrund ist dagegen meist weitgehend oder vollständig nicht interaktiv – zumindest bis Benutzer sich ihm nähern können und er dadurch in mittlere Entfernung oder in den Vordergrund rückt.

In WebXR wird das grundlegende Konzept eines **Raums** – also eines Koordinatenraums, in dem eine Szene stattfindet – durch eine Instanz von [`XRSpace`](/de/docs/Web/API/XRSpace) dargestellt. Mithilfe des Raums werden die relativen Positionen und Bewegungen von Objekten und anderen Entitäten wie Lichtquellen und Kameras in der Umgebung der Benutzer bestimmt.

Wie bereits erwähnt, besteht jeder Punkt im 3D-Raum aus drei Komponenten. Jede davon gibt die Entfernung vom Mittelpunkt des Raums entlang einer der drei Achsen an.

Dieser Mittelpunkt ist der **native Ursprung** des Raums und entspricht einem bestimmten physischen Ort in der Umgebung der Benutzer. Jeder Raum hat einen eigenen nativen Ursprung, der vom Tracking-System des XR-Geräts nachverfolgt wird. Er kann sich vom **effektiven Ursprung** unterscheiden, dem Ursprung des lokalen Koordinatensystems des Raums.

Die Ausrichtung des Koordinatensystems zeigt das folgende Diagramm:

![Diagramm des von WebGL und WebXR verwendeten Koordinatensystems.](webgl_coordinates.svg)

Ein [`XRRigidTransform`](/de/docs/Web/API/XRRigidTransform), der als **Ursprungsversatz** bezeichnet wird, transformiert Punkte aus dem eigenen effektiven Koordinatensystem des Raums in das native Koordinatensystem des XR-Geräts. Anfangs ist der Ursprungsversatz eine Identitätstransformation, da die beiden Ursprünge beim Einrichten des Raums normalerweise übereinstimmen. Wenn sich im Laufe der Zeit Abweichungen in der Ausrichtung ansammeln, kann sich der Ursprungsversatz ändern, um diese auszugleichen.

Die Position eines Punkts relativ zum Ursprung ergibt sich aus seiner Entfernung entlang jeder der drei Raumachsen im obigen Diagramm. Der Ursprung des Raums liegt bei (0, 0, 0), in der Mitte des Raums und am Nullpunkt jeder Achse. Unter den anfänglichen Bedingungen und bei der Standardausrichtung der betrachtenden Person im Raum gilt:

- Die **x-Achse** verläuft vom Ursprung aus horizontal von links nach rechts. Die _x_-Koordinate +1,0 liegt am rechten Rand der Welt. Negative _x_-Werte erstrecken sich vom Ursprung aus nach links bis zum Wert -1,0 am linken Rand des Raums.
- Die **y-Achse** verläuft vom Ursprung aus in positiver Richtung nach oben zum oberen Bildschirmrand und erreicht am oberen Rand des Weltraums den Wert +1,0. _y_-Werte unter 0 liegen unterhalb des Ursprungs und erstrecken sich zum unteren Bildschirmrand. Am unteren Rand des Weltraums erreichen sie -1,0.
- Die **z-Achse** verläuft vom Ursprung aus aus dem Bildschirm heraus und erreicht am nächsten Punkt in Richtung der Benutzer den Wert +1,0. Negative _z_-Werte erstrecken sich von den Benutzern weg weiter in den Bildschirm hinein. Der am weitesten entfernte Punkt der Welt hat einen _z_-Wert von -1,0.

Auf der einfachsten Ebene besteht jedes Objekt aus einer Menge von Polygonen, die durch Punkte im 3D-Raum definiert sind, sowie einer Versatztransformation. Diese legt fest, wie das Objekt verschoben und gedreht werden muss, damit es sich an der gewünschten Stelle im Raum befindet. Ist die Versatztransformation eine Identitätsmatrix, befindet sich das Objekt am Ursprung.

Damit sich räumliche Nachverfolgung und Szenengeometrie sinnvoll nutzen lassen, müssen Sie jedoch die vom XR-Gerät ermittelte Position mit dem Koordinatensystem des Raums in Beziehung setzen können. Hier kommen Referenzräume ins Spiel.

## Referenzräume

XR-Hardware ist in vielen Bauformen von zahlreichen Herstellern erhältlich. Daher wäre es weder praktikabel noch skalierbar, wenn die Entwicklung direkt mit der jeweils verwendeten Tracking-Technologie kommunizieren müsste. Stattdessen ist die [WebXR Device API](/de/docs/Web/API/WebXR_Device_API) darauf ausgelegt, dass Sie das Erlebnis für Ihre Benutzer planen und einen passenden Referenzraum anfordern, der die Anforderungen am besten abbildet. Dazu fordern Sie beim {{Glossary("user_agent", "User Agent")}} einen entsprechenden **[`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace)** an.

Ein `XRReferenceSpace`-Objekt ermöglicht es, den Bezugsrahmen eines Koordinatensystems an einen anderen anzupassen. Stellen Sie sich vor, Sie setzen ein Headset auf: Die virtuelle Welt um Sie herum hat ein Koordinatensystem, in dem Ihre Position (0, 0, 0) ist – Sie befinden sich also im Mittelpunkt von allem. Fühlt sich das nicht nach unbegrenzten Möglichkeiten an? Direkt vor Ihrem Headset verläuft die -Z-Achse, hinter Ihnen die +Z-Achse. X ist rechts von Ihnen positiv und links negativ. Y ist nach unten negativ und nach oben positiv. Dieses Koordinatensystem beschreibt die Position des Headsets im Raum zu Beginn Ihrer Nutzung des XR-Systems. Der Ursprung (0, 0, 0) befindet sich ungefähr an Ihrem Nasenrücken. Dieser Raum ist der **Weltraum**.

Betrachten Sie nun den XR-Controller in Ihrer linken Hand. Er kann seine Bewegung und Ausrichtung melden, weiß aber nichts über die Position des Headsets und vor allem nichts über dessen Koordinatensystem. Dennoch muss der Controller seine Position an Ihre App melden können. Deshalb verfügt er über ein eigenes Koordinatensystem. Dabei handelt es sich um einen Referenzraum, der Ihrer App bei Eingabeereignissen zur Verfügung gestellt wird. Dieser Referenzraum weiß intern, wie die Koordinaten des Controllers auf die Koordinaten des Headsets abgebildet werden. So kann WebXR die Koordinaten für Sie in beide Richtungen umrechnen.

Nach seiner Erstellung garantiert ein `XRReferenceSpace` ein bestimmtes Maß an Unterstützung für die Nachverfolgung von Bewegung und Ausrichtung. Außerdem stellt er einen Mechanismus bereit, um einen [`XRViewerPose`](/de/docs/Web/API/XRViewerPose) abzurufen. Daraus können Sie eine Matrix erhalten, die Position und Blickrichtung des Raums relativ zum Weltraum darstellt, sofern der Raum eine betrachtende Instanz repräsentiert – etwa das Headset eines Benutzers, das Headset einer beobachtenden Person oder eine virtuelle Kamera.

Die Verarbeitung all dessen ist Aufgabe des Browsers. Er sorgt für ein einheitliches Verhalten, unabhängig davon, welche Fähigkeiten die zugrunde liegenden Referenzräume besitzen. Ob ein einzelnes XR-Gerät leistungsfähig oder einfach ausgestattet ist: Mit WebXR geschriebener Code funktioniert weiterhin, soweit die verfügbare Hardware es zulässt.

Unabhängig vom gewählten Referenzraumtyp ist sein Typ [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace) oder ein von `XRReferenceSpace` abgeleiteter Typ. Die derzeit verfügbaren Referenzraumtypen sind nachfolgend aufgeführt.

- `bounded-floor`
  - : Ein [`XRBoundedReferenceSpace`](/de/docs/Web/API/XRBoundedReferenceSpace) für Erlebnisse auf Raumgröße, etwa eine Mal-App oder ein Tanzspiel, bei denen Benutzer innerhalb eines festgelegten Bereichs umhergehen können. Der Ursprung liegt auf dem Boden, üblicherweise nahe der Mitte des Bereichs, und die y-Koordinate auf Bodenhöhe ist 0. Die Eigenschaft [`boundsGeometry`](/de/docs/Web/API/XRBoundedReferenceSpace/boundsGeometry) beschreibt die Begrenzung des Bereichs. So können Sie Inhalte, die Benutzer erreichen müssen, innerhalb dieser Begrenzung halten.
- `local`
  - : Ein [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace) für Erlebnisse im Sitzen, etwa einen immersiven Videoplayer oder einen Rennsimulator. Dabei müssen Benutzer an einer Stelle bleiben, können sich aber drehen oder zur Seite lehnen. Der Ursprung liegt beim Erstellen des Referenzraums nahe der Position der betrachtenden Person. Seine genaue Position und Ausrichtung hängen vom Gerät und der Plattform ab. Sie können nicht davon ausgehen, dass y = 0 einer bestimmten Höhe entspricht; der Ursprung liegt jedoch typischerweise ungefähr auf Augenhöhe. Wenn Benutzer ihre Ansicht neu zentrieren, wandert der Ursprung normalerweise an ihre aktuelle Position, einschließlich ihrer Höhe. Gehen sie also in die Hocke und zentrieren die Ansicht anschließend neu, bewegen sich virtuelle Inhalte mit ihnen nach unten. Dabei wird ein [`reset`](/de/docs/Web/API/XRReferenceSpace/reset_event)-Ereignis ausgelöst.
- `local-floor`
  - : Ein [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace) für Erlebnisse im Stehen, etwa ein Actionspiel, bei dem Benutzer an einer Stelle bleiben müssen, sich aber drehen, lehnen, ducken oder ausweichen können. Der Ursprung ist ein Punkt auf dem Boden, auf dem Benutzer stehen können, beispielsweise direkt unter der Ausgangsposition der betrachtenden Person. Die y-Koordinate auf Bodenhöhe ist 0. Wenn Benutzer ihre Ansicht neu zentrieren, kann sich der Ursprung zu einem anderen Punkt auf dem Boden verschieben und in eine andere Richtung ausgerichtet sein. Er bleibt jedoch auf Bodenhöhe, sodass virtuelle Inhalte ihre Höhe über dem realen Boden beibehalten. Dabei wird ein [`reset`](/de/docs/Web/API/XRReferenceSpace/reset_event)-Ereignis ausgelöst. Ist die Bodenhöhe unbekannt, schätzt sie der {{Glossary("user_agent", "User Agent")}}. Falls die Schätzung kein fester Standardwert ist, wird sie gerundet, um {{Glossary("Fingerprinting", "Fingerprinting")}} zu erschweren.
- `unbounded`
  - : Ein [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace) für Erlebnisse wie einen Rundgang über einen Campus oder die Vorschau einer Hausrenovierung, bei denen Benutzer sich frei in ihrer Umgebung bewegen können. Der Ursprung liegt beim Erstellen des Referenzraums nahe der Position der betrachtenden Person. Es gibt keine festgelegte Bodenhöhe, da Benutzer Treppen oder Hügel hinauf- und hinuntergehen können. Das Tracking ist für Stabilität im Bereich der aktuellen Position der Benutzer optimiert. Daher kann der Ursprung im Laufe der Zeit in der realen Welt von seiner Ausgangsposition abdriften. Inhalte, die in diesem Raum positioniert sind, können sich folglich relativ zur realen Welt leicht verschieben. Dabei wird kein [`reset`](/de/docs/Web/API/XRReferenceSpace/reset_event)-Ereignis ausgelöst. Um Inhalte an einem Ort in der realen Welt zu fixieren, verknüpfen Sie sie mit einem [`XRAnchor`](/de/docs/Web/API/XRAnchor).
- `viewer`
  - : Ein [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace) für das Tracking, dessen nativer Ursprung der Position und Ausrichtung der betrachtenden Person folgt. Er wird für Umgebungen verwendet, in denen Benutzer sich physisch bewegen können, und von allen [`XRSession`](/de/docs/Web/API/XRSession)-Instanzen unterstützt – sowohl immersiven als auch Inline-Sitzungen. Besonders nützlich ist er jedoch für Inline-Sitzungen. Er eignet sich insbesondere dazu, den Abstand zwischen der betrachtenden Person und einer Eingabequelle zu bestimmen oder mit versetzten Räumen zu arbeiten. Ansonsten wird in der Regel häufiger einer der anderen Referenzraumtypen verwendet.

Im weiteren Verlauf dieses Leitfadens erfahren Sie, wie Sie den passenden Referenzraum für Ihre App auswählen.

## Räumliche Beziehungen mit Referenzräumen definieren

Es gibt mehrere gebräuchliche Möglichkeiten, Positionen und Ausrichtungen von Objekten relativ zu ihrer Umgebung anzugeben und die Umgebung selbst einzuschränken. Zu diesem Zweck definiert WebXR eine Reihe von Standardräumen, die **Referenzräume** genannt werden. Jeder davon unterstützt eine andere Methode, um das Koordinatensystem seines lokalen Bezugsrahmens mit dem Koordinatensystem des Raums in Beziehung zu setzen, in dem er sich befindet.

Unabhängig vom verwendeten Referenzraumtyp können Sie jedoch dieselben Funktionen verwenden, um Koordinaten vom jeweiligen Raum in den übergeordneten Raum umzurechnen.

### Den Referenzraumtyp auswählen

Beginnen wir mit der einfachsten Feststellung bei der Auswahl eines Referenzraumtyps: Am wahrscheinlichsten werden Sie `local`, `local-floor`, `unbounded` oder `bounded-floor` verwenden.

#### Referenzräume mit Bodenhöhe

Die Referenzraumtypen mit `-floor` im Namen, `local-floor` und `bounded-floor`, haben ihren Ursprung auf dem Boden. Die y-Koordinate auf Bodenhöhe ist daher 0. Wenn das Gerät bei `local-floor` die Position des Bodens nicht kennt, schätzt sie der {{Glossary("user_agent", "User Agent")}}. `bounded-floor` ist nur auf Geräten verfügbar, die den Boden erkennen können. Diese Räume haben eine einheitliche, ebene Bodenhöhe. Für Bereiche mit unebenem Boden oder mehreren Ebenen, etwa Treppen, sind sie daher nicht geeignet. Verwenden Sie dafür `unbounded`.

#### Die wichtigsten Referenzraumtypen

Der Referenzraum `viewer` entspricht der Position der betrachtenden Person im Raum. Er wird vom [`XRViewerPose`](/de/docs/Web/API/XRViewerPose) verwendet, den die Methode [`getViewerPose()`](/de/docs/Web/API/XRFrame/getViewerPose) von [`XRFrame`](/de/docs/Web/API/XRFrame) zurückgibt. Ansonsten wird er normalerweise nicht direkt verwendet. Die wesentliche Ausnahme ist eine XR-Szene, die inline innerhalb von Webinhalten dargestellt wird. In diesem Fall werden Sie wahrscheinlich den Referenzraum `viewer` verwenden.

Der Referenzraum `local` wird für Erlebnisse im Sitzen verwendet, etwa einen immersiven Videoplayer, bei denen Benutzer an einer Stelle bleiben müssen. Für immersive Sitzungen (`immersive-vr` und `immersive-ar`) ist er immer aktiviert. Um ihn in einer Inline-Sitzung zu verwenden, führen Sie ihn beim Aufruf von [`navigator.xr.requestSession()`](/de/docs/Web/API/XRSystem/requestSession) unter `requiredFeatures` oder `optionalFeatures` auf.

Um einen großen Bereich darzustellen – möglicherweise mit mehreren Räumen oder darüber hinaus –, können Sie den Referenzraumtyp `unbounded` verwenden. Er legt keine Einschränkungen für die Bewegung der betrachtenden Person fest. Wenn Sie verhindern möchten, dass Benutzer bestimmte Bereiche betreten, müssen Sie dies selbst umsetzen.

Für den Referenzraumtyp `bounded-floor` gibt es kein Gegenstück ohne Bodenbezug. Wenn die XR-Hardware es Benutzern erlaubt, sich in ihrer realen Umgebung zu bewegen, und Ihre Anwendung dies unterstützt, kann `bounded-floor` sinnvoll sein. Dieser Referenzraum teilt Ihnen die Begrenzung des Bereichs mit, in dem sich Benutzer bewegen können. Weitere Informationen zur Verwendung begrenzter Referenzräume finden Sie im Artikel [Begrenzte Referenzräume verwenden](/de/docs/Web/API/WebXR_Device_API/Bounded_reference_spaces).

Indem WebXR Referenzräume verwendet, um Positionen und Ausrichtungen von Objekten zu beschreiben, kann es das Format dieser Daten unabhängig von der zugrunde liegenden XR-Hardware vereinheitlichen. Die Konfiguration des Referenzraums stellt Ihnen dann die Ansichtsmatrizen und Objektposen bereit, die Sie benötigen, um die Inhalte des Raums korrekt zu rendern.

### Den Referenzraum einrichten

Der oberste Raum – den Sie durch Aufruf der Methode [`requestReferenceSpace()`](/de/docs/Web/API/XRSession/requestReferenceSpace) von [`XRSession`](/de/docs/Web/API/XRSession) erhalten – beschreibt das Koordinatensystem des gesamten Weltraums. Alles ist letztlich mit diesem Koordinatensystem verbunden. Es beschreibt die Beziehung zwischen der Position der Ausrüstung der Benutzer und der virtuellen Welt.

Mit WebXR können Sie die reale Welt mit Anmerkungen erweitern, 360°-Videos wiedergeben, wissenschaftliche Simulationen oder Virtual-Reality-Trainingssysteme entwickeln und vieles mehr. Als Beispiel für eine typische WebXR-Anwendung betrachten wir hier ein 3D-Videospiel. Stellen Sie sich das Modell eines Spieler-Avatars vor, der im Raum der Spielwelt steht. Sie positionieren diesen Avatar relativ zum Weltraum und verwenden dazu das Koordinatensystem, das durch den Referenzraum der Welt definiert ist.

Um die Spielfigur an eine neue Position zu bewegen, könnten Sie bei jeder Bewegung alle ihre Koordinaten neu schreiben oder manuell eine Transformation anwenden. Dank der Referenzräume und der Möglichkeit, sie relativ zueinander zu erstellen, geht das jedoch einfacher: Erstellen Sie ein [`XRRigidTransform`](/de/docs/Web/API/XRRigidTransform)-Objekt, das die neue Position und Ausrichtung des Avatars darstellt. Erstellen Sie anschließend mit der Methode [`getOffsetReferenceSpace()`](/de/docs/Web/API/XRReferenceSpace/getOffsetReferenceSpace) von [`XRReferenceSpace`](/de/docs/Web/API/XRReferenceSpace) einen neuen Referenzraum, der den Blickwinkel des Avatars an seiner neuen Position repräsentiert. Das ist besonders hilfreich, wenn Sie unterstützen möchten, dass der Avatar mit Nicht-XR-Geräten wie Tastatur oder Maus durch die Welt bewegt wird.

{{EmbedYouTube("nVSlQkSSQeQ")}}

Mit dem neu erstellten Referenzraum kann der Avatar dieselben Koordinaten behalten und dennoch an seiner neuen Position in der Welt erscheinen und die Welt von dort aus sehen. Eine ausführlichere Betrachtung der Verwendung von Referenzräumen zur Verwaltung des Blickwinkels der Spielfigur finden Sie im Artikel

Bei unserem Spiel-Avatar ist es unwahrscheinlich, dass der Avatar – oder ein anderes sich bewegendes Wesen oder eine Maschine – lediglich eine einfache Form ist, die durch die Welt gleitet. Üblicherweise haben solche Figuren eine komplexere Gestalt und eigene Bewegungen: Beine bewegen sich, Arme schwingen beim Gehen, der Kopf dreht sich oder wippt, Waffen werden bewegt und so weiter. Erwecken Sie diese Elemente mit üblichen WebGL-Techniken zum Leben. Verwenden Sie eine Positionierungsmatrix oder einen [`XRRigidTransform`](/de/docs/Web/API/XRRigidTransform), um die Objekte relativ zum effektiven Ursprung an die richtige Position zu verschieben.

### Gerätebedingte Einschränkungen für Referenzräume

Manche XR-Geräte können bestimmte Erlebnisse nicht unterstützen, obwohl die API versucht, fehlende Fähigkeiten auszugleichen. Beispielsweise lässt sich ein einfaches Headset wie ein GearVR-Gerät nicht für eine App verwenden, die es Benutzern ermöglichen muss, sich durch die Umgebung zu bewegen, indem ihre Bewegungen in der realen Welt nachverfolgt werden.

Um Progressive Enhancement zu unterstützen und Ihre App oder Website damit für mehr Geräte verfügbar zu machen, sollten Sie einen Referenzraum wählen, der nur die mindestens benötigten Funktionen voraussetzt. Alternativ können Sie einen Fallback-Mechanismus bereitstellen, der erkennt, wenn das Anfordern eines Referenzraums fehlschlägt, und es mit einer weniger leistungsfähigen Alternative erneut versucht.

Kompatibilitätsprobleme können so grundlegend sein, dass ein reines VR-Headset den Modus `immersive-ar` für Augmented-Reality-Sitzungen nicht unterstützt. Sie können aber auch entstehen, wenn beim Erstellen der XR-Sitzung eine oder mehrere erforderliche Optionen angefordert werden, die nicht erfüllt werden können.

XR-Sitzungen werden mit der Methode [`navigator.xr.requestSession()`](/de/docs/Web/API/XRSystem/requestSession) erstellt. Einer ihrer optionalen Parameter ist ein Objekt, mit dem Sie erforderliche und/oder optionale Features angeben können, die die Sitzung unterstützen muss beziehungsweise idealerweise unterstützen sollte. Derzeit werden als Optionen nur Strings unterstützt, die Standardreferenzräume bezeichnen. Damit können Sie bereits vor der Ausführung Ihres Codes sicherstellen, dass Ihnen eine WebXR-Sitzung zur Verfügung steht, die den benötigten oder bevorzugten Referenzraumtyp unterstützt.

> [!NOTE]
> Derzeit ist die Angabe des zu verwendenden oder bevorzugten Referenzraums die einzige verfügbare Option beim Erstellen einer [`XRSession`](/de/docs/Web/API/XRSession). Künftig werden wahrscheinlich weitere Optionen hinzukommen.

## Objekte positionieren und ausrichten

Alle räumlichen Informationen zu Position, Ausrichtung und Bewegung, die zwischen Ihrer App und der WebXR-API ausgetauscht werden, beziehen sich auf einen bestimmten Raum zum Zeitpunkt des Renderns eines Frames. Die weitere Verwaltung von Positionen und Ausrichtungen erfolgt durch Ihren Code und WebGL. Dabei verwenden Sie den Ursprungsversatz des Referenzraums, um Objekte korrekt in der 3D-Welt zu positionieren.

Wenn ein Animationsframe gerendert werden soll, wird die Callback-Funktion aufgerufen, die Sie beim Aufruf der Methode [`requestAnimationFrame()`](/de/docs/Web/API/XRSession/requestAnimationFrame) des [`XRSession`](/de/docs/Web/API/XRSession)-Objekts der WebXR-Sitzung angegeben haben. Der Callback erhält unter anderem einen Zeitstempel, der den Zeitpunkt des Frames angibt, und sollte das gesamte Rendering für den entsprechenden Animationsframe durchführen.

Da der Callback wiederholt mit steigenden Zeitwerten aufgerufen wird, erzeugt er eine Folge von Frames, die über die XR-Hardware dargestellt werden. So sehen Benutzer eine 3D-Szene.

Weitere Informationen zum Animationsprozess finden Sie im Artikel [Rendering und der WebXR-Callback für Frame-Animationen](/de/docs/Web/API/WebXR_Device_API/Rendering).

Ein Beispiel und eine ausführlichere Erklärung auf Codeebene zum Positionieren, Ausrichten und Bewegen von Objekten im virtuellen Raum finden Sie im Artikel [Bewegung, Ausrichtung und Fortbewegung](/de/docs/Web/API/WebXR_Device_API/Movement_and_motion).

## Siehe auch

- [WebXR Device API](/de/docs/Web/API/WebXR_Device_API)
- [WebGL: 2D- und 3D-Rendering für das Web](/de/docs/Web/API/WebGL_API)
- [Matrizenrechnung für das Web](/de/docs/Web/API/WebGL_API/Matrix_math_for_the_web)
