---
title: Erstellen einer einfachen Demo mit der PlayCanvas-Engine
slug: Games/Techniques/3D_on_the_web/Building_up_a_basic_demo_with_PlayCanvas/engine
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

**PlayCanvas** wurde für moderne Browser entwickelt und ist eine voll ausgestattete 3D-Spiele-Engine, die mit [WebGL 2](/de/docs/Web/API/WebGL_API) oder [WebGPU](/de/docs/Web/API/WebGPU_API) rendert.
Sie bietet das Laden von Ressourcen, ein Entity- und Komponentensystem, erweiterte Grafikfunktionen, eine Physik-Engine (auf Basis von [ammo.js](https://github.com/kripken/ammo.js/)), Audio sowie Funktionen zur Verarbeitung von Eingaben verschiedener Geräte (einschließlich Gamepads).
Das ist eine beeindruckende Liste von Funktionen – sehen wir uns einige davon in Aktion an.

Zuerst erstellen wir eine einfache Demo: einen Würfel, der auf dem Bildschirm dargestellt wird. Wenn Sie bereits den Artikel [Erstellen einer einfachen Demo mit Three.js](/de/docs/Games/Techniques/3D_on_the_web/Building_up_a_basic_demo_with_Three.js) durchgearbeitet haben (oder mit anderen 3D-Bibliotheken vertraut sind), werden Sie feststellen, dass PlayCanvas ähnliche Konzepte verwendet: Kamera, Licht und Objekte.

> [!NOTE]
> Dieser Leitfaden wurde zuletzt im November 2026 aktualisiert und ist mit PlayCanvas Version `2.24.2` kompatibel.

## Entwicklungsumgebung einrichten

Um mit PlayCanvas zu entwickeln, benötigen Sie einen modernen Browser mit guter Unterstützung für [WebGL](/de/docs/Web/API/WebGL_API).
Es ist hilfreich, die [PlayCanvas-Dokumentation](https://developer.playcanvas.com/user-manual/) während der Arbeit in einem separaten Tab geöffnet zu lassen.

Die PlayCanvas-Engine wird als ES-Modul veröffentlicht. Sie können sie von einem CDN importieren oder mit npm installieren.
Wenn Sie sie über ein CDN einbinden, können Sie die folgende URL in Ihrem HTML verwenden:

```html
<script type="module">
  import * as pc from "https://cdn.jsdelivr.net/npm/playcanvas@2.24.2/build/playcanvas.mjs";
</script>
```

Eine Node.js-Umgebung, in der PlayCanvas als Abhängigkeit installiert ist, ist praktisch, wenn Sie mit bestimmten PlayCanvas-Versionen entwickeln möchten. Außerdem können Sie damit ein Build-Tool verwenden, um Ihren Code für den Produktionseinsatz zu bündeln:

```bash
npm install --save playcanvas
npm install --save-dev vite # For development
npx vite
```

Unabhängig davon, welchen Weg Sie wählen, müssen Sie Ihre Seite über einen lokalen Webserver laden, beispielsweise den, den `npx vite` startet, statt die Datei direkt zu öffnen.
Weitere Möglichkeiten zur Einrichtung finden Sie unter [Eigenständige Verwendung der Engine](https://developer.playcanvas.com/user-manual/engine/standalone/) in der PlayCanvas-Dokumentation.

### HTML-Grundgerüst für PlayCanvas

Wenn Sie Ihr Projekt lokal in einer IDE entwickeln, können Sie mit der folgenden HTML-Struktur beginnen:

```html
<!doctype html>
<html lang="en-GB">
  <head>
    <meta charset="utf-8" />
    <title>MDN Games: PlayCanvas demo</title>
    <style>
      html,
      body,
      canvas {
        margin: 0;
        padding: 0;
        width: 100%;
        height: 100%;
        font-size: 0;
      }
    </style>
  </head>
  <body>
    <canvas id="application-canvas"></canvas>
    <script type="importmap">
      {
        "imports": {
          "playcanvas": "https://cdn.jsdelivr.net/npm/playcanvas@2.24.2/build/playcanvas.mjs"
        }
      }
    </script>
    <script type="module">
      import * as pc from "playcanvas";

      const canvas = document.getElementById("application-canvas");
      /* All of our JavaScript code goes here */
    </script>
  </body>
</html>
```

Sie enthält Informationen wie den {{htmlelement("title")}} des Dokuments sowie CSS, das die Breite und Höhe des {{htmlelement("canvas")}}-Elements, in das PlayCanvas rendert, auf 100 % setzt. So füllt es den gesamten verfügbaren Viewport aus.
Die [Import-Map](/de/docs/Web/HTML/Reference/Elements/script/type/importmap) teilt dem Browser mit, wo er das Modul `playcanvas` laden soll, damit wir es über seinen Namen importieren können. Wenn Sie PlayCanvas mit npm installiert haben und Vite verwenden, können Sie die Import-Map entfernen.
Wir schreiben unseren Beispielcode in das Modulskript, das alle Exporte der Engine in ein `pc`-Objekt importiert.
Eine Variable ist bereits enthalten; sie speichert eine Referenz auf das {{htmlelement("canvas")}}-Element.

Wenn Sie in einer IDE arbeiten, kopieren Sie diesen Code in eine neue Textdatei und speichern Sie sie in Ihrem Arbeitsverzeichnis als `index.html`.

## PlayCanvas-Anwendung

Um mit der Entwicklung unseres Spiels zu beginnen, erstellen wir zunächst die PlayCanvas-Anwendung (mit dem vorhandenen {{htmlelement("canvas")}}-Element) und starten dann die Aktualisierungsschleife. Fügen Sie den folgenden Code am Ende Ihres Modulskripts ein:

```js
const app = new pc.Application(canvas);
app.start();
```

Das `pc`-Objekt enthält alle Klassen, Funktionen und Konstanten, die in der Engine verfügbar sind.

Als Nächstes sorgen wir dafür, dass das Canvas das Fenster ausfüllt und seine Auflösung automatisch an seine Größe angepasst wird.
PlayCanvas reagiert nicht selbst auf Größenänderungen des Fensters. Deshalb müssen wir in diesem Fall jeweils `resizeCanvas()` aufrufen.
Fügen Sie auch die folgenden Zeilen am Ende Ihres Skripts ein:

```js
app.setCanvasFillMode(pc.FILLMODE_FILL_WINDOW);
app.setCanvasResolution(pc.RESOLUTION_AUTO);

window.addEventListener("resize", () => app.resizeCanvas());
```

### Rendering mit WebGPU

Standardmäßig rendert `pc.Application` mit WebGL 2.
Wenn Sie WebGPU in Browsern verwenden möchten, die es unterstützen, erstellen Sie zuerst das Grafikgerät und übergeben es an die Anwendung:

```js
const device = await pc.createGraphicsDevice(canvas, {
  deviceTypes: [pc.DEVICETYPE_WEBGPU],
});
const app = new pc.Application(canvas, { graphicsDevice: device });
```

Wenn WebGPU nicht verfügbar ist, greift PlayCanvas automatisch auf WebGL 2 zurück.
Der Rest dieses Tutorials funktioniert mit beiden Grafik-APIs gleich.

## Kamera

Nachdem der Einrichtungscode steht, kümmern wir uns um die grundlegenden Komponenten der Szene: Kamera, Lichtquellen und Objekte. Beginnen wir mit der Kamera – fügen Sie diese Zeilen unter dem bisherigen Code ein.

```js
const camera = new pc.Entity();
camera.addComponent("camera", {
  clearColor: new pc.Color(0.8, 0.8, 0.8),
});

app.root.addChild(camera);
camera.setPosition(0, 0, 7);
```

Der obige Code erstellt eine neue `Entity`.
Eine Entity ist ein beliebiges Objekt in der Szene. Das kann beispielsweise eine Box, ein Zylinder oder ein Kegel sein, aber auch eine Kamera, eine Lichtquelle oder eine Tonquelle.
Was eine Entity tut, hängt von den Komponenten ab, die ihr hinzugefügt werden.

Als Nächstes fügen wir eine `camera`-Komponente mit einem hellgrauen `clearColor` hinzu – diese Farbe wird als Hintergrund sichtbar sein. Danach wird das `camera`-Objekt dem Wurzelelement unserer Anwendung hinzugefügt und auf der `z`-Achse 7 Einheiten vom Mittelpunkt der Szene entfernt positioniert. So schaffen wir Platz, um die Objekte darzustellen, die wir später erstellen.

Die Abstandswerte (etwa für die z-Position der Kamera) haben keine festgelegte Einheit. Sie können grundsätzlich jede Einheit verwenden, die für Ihre Szene sinnvoll ist – Millimeter, Meter, Fuß oder Meilen.

Speichern Sie die Datei und laden Sie sie in Ihrem Browser. Sie sollten nun ein graues Fenster sehen.

## Geometrie

Da die Szene jetzt korrekt gerendert wird, können wir ihr 3D-Formen hinzufügen. Um die Entwicklung zu beschleunigen, stellt PlayCanvas eine Reihe vordefinierter Grundformen bereit, mit denen Sie Formen in einer einzigen Codezeile erstellen können. Verfügbar sind Boxen, Kugeln, Zylinder, Kegel, Kapseln, Ebenen und Tori. Die Engine übernimmt das Zeichnen der jeweiligen Form, sodass wir uns auf die übergeordnete Logik konzentrieren können. Definieren wir zunächst die Geometrie eines Würfels – fügen Sie den folgenden Code unter dem bisherigen Code ein:

```js
const box = new pc.Entity();
box.addComponent("render", { type: "box" });
app.root.addChild(box);
box.rotate(10, 15, 0);
```

Dadurch wird eine `Entity` mit einer `render`-Komponente vom Typ `box` erstellt und dem Wurzelelement der Anwendung, also unserer Szene, hinzugefügt. Außerdem drehen wir die Box ein wenig, damit erkennbar ist, dass es sich um einen 3D-Würfel und nicht um ein Quadrat handelt.

Der Würfel ist sichtbar, aber völlig dunkel.
Damit er besser aussieht, müssen wir ihn beleuchten.

## Lichtquellen

PlayCanvas unterstützt gerichtete Lichtquellen, Omni-Lichtquellen (Punktlichtquellen) und Spotlights sowie ein Umgebungslicht, das für die gesamte Szene festgelegt wird.
Eine gerichtete Lichtquelle beleuchtet die gesamte Szene aus einer Richtung, ähnlich wie Sonnenlicht. Das Umgebungslicht beleuchtet dagegen jede Oberfläche gleichmäßig, damit die von der gerichteten Lichtquelle abgewandten Seiten der Objekte nicht vollständig schwarz erscheinen. Fügen Sie den folgenden Code wieder unter dem bisherigen Code ein.

```js
const light = new pc.Entity();
light.addComponent("light");
app.root.addChild(light);
light.rotate(45, 0, 0);
```

Dadurch wird eine Licht-`Entity` erstellt und der Szene hinzugefügt. Eine `light`-Komponente ist standardmäßig gerichtet. Wir können die Lichtquelle um die `x`-Achse drehen, damit sie mehr als eine Seite des Würfels beleuchtet. Jetzt fügen wir das Umgebungslicht hinzu:

```js
app.scene.ambientLight = new pc.Color(0.2, 0.2, 0.2);
```

Der obige Code legt ein dunkelgraues Umgebungslicht für die gesamte Szene fest. Die Box sieht nun besser aus, aber mit etwas Farbe wäre sie noch ansprechender. Dafür müssen wir ein Material erstellen.

## Material

Dieses Beispiel verwendet ein Material namens [Standard material](https://api.playcanvas.com/engine/classes/StandardMaterial.html). Es ist das wichtigste, vielseitig einsetzbare physikalisch basierte Material und wird am häufigsten zum Rendern verwendet.
Fügen Sie Ihrem Code die folgenden Zeilen hinzu:

```js
const boxMaterial = new pc.StandardMaterial();
boxMaterial.diffuse.set(0, 0.58, 0.86);
boxMaterial.update();
box.render.material = boxMaterial;
```

Indem wir festlegen, wie das Licht am Objekt diffus reflektiert wird, geben wir ihm eine eigene Farbe – ein schönes, vertrautes Blau.
In PlayCanvas werden die Werte der Farbkanäle als Fließkommazahlen im Bereich `0-1` angegeben, nicht als Ganzzahlen von `0-255`, wie Sie es aus dem Web vielleicht gewohnt sind.

Nachdem wir das Material erstellt und seine Farbe festgelegt haben, aktualisieren wir es, damit unsere Änderungen angewendet werden. Schließlich setzen wir das `material` der `render`-Komponente von `box` auf das neu erstellte `boxMaterial`.

## Beispiel einer PlayCanvas-Form

Wenn Sie bisher alles problemlos nachvollzogen haben, haben Sie mit PlayCanvas Ihr erstes Objekt in einer 3D-Umgebung erstellt! Das war einfacher als gedacht, oder?
Ihr Code sollte wie das folgende interaktive Beispiel aussehen.
Sie können auf „Play“ klicken, um den Code im MDN Playground anzusehen und zu bearbeiten:

```html hidden live-sample___play-canvas-intro
<canvas id="application-canvas"></canvas>
<script type="module">
  import * as pc from "https://cdn.jsdelivr.net/npm/playcanvas@2.24.2/build/playcanvas.mjs";

  const canvas = document.getElementById("application-canvas");

  // Start and init Application
  const app = new pc.Application(canvas);
  app.start();
  app.setCanvasFillMode(pc.FILLMODE_FILL_WINDOW);
  app.setCanvasResolution(pc.RESOLUTION_AUTO);
  window.addEventListener("resize", () => app.resizeCanvas());

  // Create camera
  const camera = new pc.Entity();
  camera.addComponent("camera", { clearColor: new pc.Color(0.8, 0.8, 0.8) });
  app.root.addChild(camera);
  camera.setPosition(0, 0, 7);

  // Create cube
  const box = new pc.Entity();
  box.addComponent("render", { type: "box" });
  app.root.addChild(box);
  box.rotate(10, 15, 0);

  // Create light
  const light = new pc.Entity();
  light.addComponent("light");
  app.root.addChild(light);
  light.rotate(45, 0, 0);
  app.scene.ambientLight = new pc.Color(0.2, 0.2, 0.2);

  // Create cube's material
  const boxMaterial = new pc.StandardMaterial();
  boxMaterial.diffuse.set(0, 0.58, 0.86);
  boxMaterial.update();
  box.render.material = boxMaterial;
</script>
```

```css hidden live-sample___play-canvas-intro
body,
canvas {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  font-size: 0;
}
```

{{embedlivesample("play-canvas-intro", "", "400px")}}

## Weitere Formen

Nun fügen wir der Szene weitere Formen hinzu. Verschieben wir den Würfel um 2 Einheiten nach links, um Platz für weitere Objekte zu schaffen – fügen Sie die folgende Zeile direkt unter dem bisherigen Code ein:

```js
box.translate(-2, 0, 0);
```

Fügen wir eine neue Form hinzu – wie wäre es mit einem Zylinder?

### Zylinder

Fügen Sie die folgenden Zeilen am Ende Ihres JavaScript-Codes ein:

```js
const cylinder = new pc.Entity();
cylinder.addComponent("render", { type: "cylinder" });
app.root.addChild(cylinder);
cylinder.rotate(15, 0, 0);
```

Das ähnelt stark dem Code, mit dem wir den Würfel erstellt haben. Statt des Typs `box` hat die Render-Komponente jedoch den Typ `cylinder`. Der Zylinder wird außerdem um die `x`-Achse gedreht, damit seine 3D-Form erkennbar ist. Um dem Zylinder eine Farbe zu geben, beispielsweise Gelb, müssen wir wie zuvor ein Material für ihn erstellen. Fügen Sie die folgenden Zeilen ein:

```js
const cylinderMaterial = new pc.StandardMaterial();
cylinderMaterial.diffuse.set(1, 0.58, 0);
cylinderMaterial.update();
cylinder.render.material = cylinderMaterial;
```

### Kegel

Einen Kegel und sein Material erstellen wir fast genauso wie den Zylinder. Fügen Sie den folgenden Code wieder am Ende Ihres Skripts ein:

```js
const cone = new pc.Entity();
cone.addComponent("render", { type: "cone" });
app.root.addChild(cone);
cone.translate(2, 0, 0);

const coneMaterial = new pc.StandardMaterial();
coneMaterial.diffuse.set(0.9, 0.9, 0.9);
coneMaterial.update();
cone.render.material = coneMaterial;
```

Der obige Code erstellt einen neuen `cone`, fügt ihn `app` hinzu und verschiebt ihn um 2 Einheiten nach rechts, damit er sich nicht mit dem Zylinder überschneidet. Anschließend wird das Material erstellt, grau eingefärbt und der `cone`-Entity zugewiesen.

Wir sind gut vorangekommen, aber es geht noch spannender! In einem Spiel passiert normalerweise etwas – zum Beispiel sehen wir Animationen. Versuchen wir also, diese Formen durch Animation zum Leben zu erwecken.

## Animation

Wir haben bereits `translate` und `rotate` verwendet, um die Position beziehungsweise Ausrichtung der Formen anzupassen. Wir könnten ihre Positionen auch direkt mit `setPosition()` ändern oder die Formen skalieren. Für eine Animation müssen wir diese Werte innerhalb der Render-Schleife ändern, damit sie bei jedem Frame aktualisiert werden. Dafür gibt es ein spezielles `update`-Event – fügen Sie den folgenden Code direkt unter dem bisherigen Code ein:

```js
let timer = 0;
app.on("update", (deltaTime) => {
  timer += deltaTime;
  // code executed on every frame
});
```

Der Callback erhält `deltaTime` als Parameter. Dieser Wert gibt die seit dem vorherigen Aufruf verstrichene Zeit (in Sekunden) an. Für zeitbasierte Animationen verwenden wir eine Variable namens `timer`. Sie speichert die seit dem Start der Anwendung verstrichene Zeit, indem wir bei jeder Aktualisierung `deltaTime` hinzuaddieren.

### Rotation

Eine Rotation ist recht einfach: Sie müssen bei jedem Frame einen festgelegten Wert zur jeweiligen Rotationsrichtung addieren. Fügen Sie die folgende Codezeile in die Callback-Funktion von `app.on("update")` ein, direkt nachdem `deltaTime` zur Variable `timer` addiert wurde:

```js
box.rotate(deltaTime * 10, deltaTime * 20, deltaTime * 30);
```

Dadurch wird `box` bei jedem Frame um `deltaTime*10` Grad um die `x`-Achse, um `deltaTime*20` Grad um die `y`-Achse und um `deltaTime*30` Grad um die `z`-Achse gedreht. So entsteht eine flüssige Animation.

### Skalierung

Wir können ein Objekt auch skalieren – dafür gibt es die Funktion `setLocalScale()`. Fügen Sie Folgendes ebenfalls in den Callback ein:

```js
cylinder.setLocalScale(1, Math.abs(Math.sin(timer)), 1);
```

Hier verwenden wir `Math.sin()`, um den Zylinder zyklisch zu vergrößern und wieder zu verkleinern. Den Skalierungswert für `y` übergeben wir an `Math.abs()`, um einen absoluten Wert zu erhalten, der größer oder gleich 0 ist. Das ist nötig, weil `sin` zwischen -1 und 1 schwankt und die Skalierung des Zylinders bei negativen Werten unerwartet gerendert werden kann (in diesem Fall erscheint er die Hälfte der Zeit schwarz).

### Bewegung

Neben dem Drehen und Skalieren können wir Objekte auch durch die Szene bewegen. Fügen Sie dazu den folgenden Code ein.

```js
cone.setPosition(2, Math.sin(timer * 2), 0);
```

Dadurch bewegt sich `cone` auf und ab: Bei jedem Frame wird der `sin`-Wert mit einer kleinen Anpassung auf die `y`-Achse angewendet, damit die Bewegung interessanter aussieht. Ändern Sie den Wert und beobachten Sie, wie sich das auf die Animation auswirkt.

## PlayCanvas-Beispiel mit Animation

Hier ist der vollständige Code mit animierten Formen.
Sie können auf „Play“ klicken, um das Beispiel im MDN Playground zu bearbeiten:

```html hidden live-sample___play-canvas-animation
<canvas id="application-canvas"></canvas>
<script type="module">
  import * as pc from "https://cdn.jsdelivr.net/npm/playcanvas@2.24.2/build/playcanvas.mjs";

  const canvas = document.getElementById("application-canvas");

  // Start and init Application
  const app = new pc.Application(canvas);
  app.start();
  app.setCanvasFillMode(pc.FILLMODE_FILL_WINDOW);
  app.setCanvasResolution(pc.RESOLUTION_AUTO);
  window.addEventListener("resize", () => app.resizeCanvas());

  // Create camera
  const camera = new pc.Entity();
  camera.addComponent("camera", { clearColor: new pc.Color(0.8, 0.8, 0.8) });
  app.root.addChild(camera);
  camera.setPosition(0, 0, 7);

  // Create cube
  const box = new pc.Entity();
  box.addComponent("render", { type: "box" });
  app.root.addChild(box);
  box.rotate(10, 15, 0);

  // Create light
  const light = new pc.Entity();
  light.addComponent("light");
  app.root.addChild(light);
  light.rotate(45, 0, 0);
  app.scene.ambientLight = new pc.Color(0.2, 0.2, 0.2);

  // Create cube's material
  const boxMaterial = new pc.StandardMaterial();
  boxMaterial.diffuse.set(0, 0.58, 0.86);
  boxMaterial.update();
  box.render.material = boxMaterial;
  box.translate(-2, 0, 0);

  // Create cylinder
  const cylinder = new pc.Entity();
  cylinder.addComponent("render", { type: "cylinder" });
  app.root.addChild(cylinder);
  cylinder.rotate(15, 0, 0);

  // Create cylinder's material
  const cylinderMaterial = new pc.StandardMaterial();
  cylinderMaterial.diffuse.set(1, 0.58, 0);
  cylinderMaterial.update();
  cylinder.render.material = cylinderMaterial;

  // Create cone
  const cone = new pc.Entity();
  cone.addComponent("render", { type: "cone" });
  app.root.addChild(cone);
  cone.translate(2, 0, 0);

  // Create cone's material
  const coneMaterial = new pc.StandardMaterial();
  coneMaterial.diffuse.set(0.9, 0.9, 0.9);
  coneMaterial.update();
  cone.render.material = coneMaterial;

  // Animate shapes
  let timer = 0;
  app.on("update", (deltaTime) => {
    timer += deltaTime;
    box.rotate(deltaTime * 10, deltaTime * 20, deltaTime * 30);
    cylinder.setLocalScale(1, Math.abs(Math.sin(timer)), 1);
    cone.setPosition(2, Math.sin(timer * 2), 0);
  });
</script>
```

```css hidden live-sample___play-canvas-animation
body,
canvas {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  font-size: 0;
}
```

{{embedlivesample("play-canvas-animation", "", "400px")}}

## Zusammenfassung

Jetzt kennen Sie die Grundlagen der PlayCanvas-Engine – viel Spaß beim Experimentieren!
Weitere Möglichkeiten der Engine zeigen die [PlayCanvas-Engine-Beispiele](https://playcanvas.com/examples/), die jeweils auch den Quellcode enthalten.
Sie können als Nächstes den Artikel zum [PlayCanvas-Editor](/de/docs/Games/Techniques/3D_on_the_web/Building_up_a_basic_demo_with_PlayCanvas/editor) lesen, zur Seite [Erstellen einer einfachen Demo mit PlayCanvas](/de/docs/Games/Techniques/3D_on_the_web/Building_up_a_basic_demo_with_PlayCanvas) zurückkehren oder zur übergeordneten Seite [3D-Spiele im Web](/de/docs/Games/Techniques/3D_on_the_web) wechseln.
