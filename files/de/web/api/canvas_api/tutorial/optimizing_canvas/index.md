---
title: Canvas optimieren
slug: Web/API/Canvas_API/Tutorial/Optimizing_canvas
l10n:
  sourceCommit: 82af44b9ea97075586a32b79a8c6677b937f3e99
---

{{DefaultAPISidebar("Canvas API")}} {{PreviousNext("Web/API/Canvas_API/Tutorial/Pixel_manipulation_with_canvas", "Web/API/Canvas_API/Tutorial/Finale")}}

Das {{HTMLElement("canvas")}}-Element ist eines der am häufigsten verwendeten Werkzeuge zum Rendern von 2D-Grafiken im Web. Wenn Websites und Apps die Canvas API jedoch an ihre Grenzen bringen, leidet die Leistung. Dieser Artikel enthält Vorschläge, wie Sie das canvas-Element effizienter nutzen können, damit Ihre Grafiken flüssig dargestellt werden.

## Tipps zur Leistungsverbesserung

Die folgenden Tipps helfen Ihnen, die Leistung von canvas zu verbessern.

### Ähnliche Grundformen oder sich wiederholende Objekte auf einem nicht sichtbaren Canvas vorab rendern

Viele Animationen zeichnen in jedem Frame dieselben Formen, etwa einen unbewegten Hintergrund oder eine Figur, die aus mehreren Pfaden und Füllungen besteht und lediglich ihre Position ändert. All diese Zeichenoperationen in jedem Frame zu wiederholen, kostet Zeit, obwohl sie jedes Mal dasselbe Ergebnis erzeugen.

Zeichnen Sie solche Teile stattdessen einmal auf einen _nicht sichtbaren Canvas_, der nicht auf der Seite angezeigt wird. Kopieren Sie das Ergebnis dann in jedem Frame mit einem einzigen Aufruf von [`drawImage()`](/de/docs/Web/API/CanvasRenderingContext2D/drawImage) auf den sichtbaren Canvas und zeichnen Sie nur die veränderlichen Teile darüber. Ein `drawImage()`-Aufruf ist normalerweise wesentlich schneller als die Zeichenoperationen, die er ersetzt.

Eine Möglichkeit, einen nicht sichtbaren Canvas zu erstellen, besteht darin, ein `<canvas>`-Element zu erstellen und es nicht zum Dokument hinzuzufügen:

```js
// Pre-render the object once, on a canvas that isn't added to the page
const spriteCanvas = document.createElement("canvas");
spriteCanvas.width = 64;
spriteCanvas.height = 64;
const spriteCtx = spriteCanvas.getContext("2d");
spriteCtx.fillStyle = "orange";
spriteCtx.beginPath();
spriteCtx.arc(32, 32, 32, 0, 2 * Math.PI);
spriteCtx.fill();

// In each animation frame, copy it to the visible canvas
ctx.drawImage(spriteCanvas, x, y);
```

Wenn sich das vorab gerenderte Bild nicht mehr ändert, konvertieren Sie den Inhalt des nicht sichtbaren Canvas nach dem Zeichnen in ein [`ImageBitmap`](/de/docs/Web/API/ImageBitmap) und zeichnen Sie in jedem Frame dieses Bitmap anstelle des Canvas. Ein `ImageBitmap` enthält ein fertiges Bild, das schnell auf einen Canvas gezeichnet werden kann. Sein Inhalt lässt sich nach der Erstellung nicht mehr ändern. Da der Browser weiß, dass sich das Bild nicht mehr ändert, kann er es in der Form vorhalten, die sich am schnellsten zeichnen lässt, ohne auf Änderungen prüfen zu müssen. Auf einen Canvas kann dagegen jederzeit gezeichnet werden. Deshalb kann der Browser bei dessen Inhalt nicht dieselbe Annahme treffen.

Um ein `<canvas>`-Element zu konvertieren, übergeben Sie es an [`createImageBitmap()`](/de/docs/Web/API/Window/createImageBitmap). Die Funktion gibt ein {{jsxref("Promise")}} zurück, das mit einem `ImageBitmap` erfüllt wird:

```js
const sprite = await createImageBitmap(spriteCanvas);

// In each animation frame, draw the bitmap instead of the canvas
ctx.drawImage(sprite, x, y);
```

Sie können auch in ein [`OffscreenCanvas`](/de/docs/Web/API/OffscreenCanvas)-Objekt vorab rendern. Dabei handelt es sich um einen Canvas, der nie angezeigt wird und kein `<canvas>`-Element benötigt. Rufen Sie nach dem Zeichnen dessen Methode [`transferToImageBitmap()`](/de/docs/Web/API/OffscreenCanvas/transferToImageBitmap) auf. Sie gibt das gerenderte Bild unmittelbar als `ImageBitmap` zurück, ohne ein Promise, und hinterlässt den nicht sichtbaren Canvas leer. So können Sie ihn zum Vorab-Rendern des nächsten Objekts wiederverwenden. Der Kontext des Canvas behält seine Zeicheneinstellungen wie `fillStyle` und etwaige Transformationen bei. Setzen Sie daher alle Einstellungen zurück, die das nächste Objekt nicht benötigt:

```js
// Pre-render the object once
const offscreen = new OffscreenCanvas(64, 64);
const offscreenCtx = offscreen.getContext("2d");
offscreenCtx.fillStyle = "orange";
offscreenCtx.beginPath();
offscreenCtx.arc(32, 32, 32, 0, 2 * Math.PI);
offscreenCtx.fill();
const sprite = offscreen.transferToImageBitmap();

// Draw the bitmap as often as needed, for example in each animation frame
ctx.drawImage(sprite, x, y);
```

Wenn Sie ein Bitmap nicht mehr benötigen, rufen Sie [`ImageBitmap.close()`](/de/docs/Web/API/ImageBitmap/close) auf, um seine Grafikressourcen sofort freizugeben. Andernfalls bleiben sie belegt, bis der {{Glossary("Garbage_collection", "Garbage Collector")}} sie freigibt. Ein geschlossenes Bitmap kann nicht erneut gezeichnet werden.

### Bilder mit `createImageBitmap()` im Voraus vorbereiten

Sie können auch Bilddateien in `ImageBitmap`-Objekte umwandeln, denn `createImageBitmap()` akzeptiert weitere Bildquellen, etwa ein [`HTMLImageElement`](/de/docs/Web/API/HTMLImageElement) oder einen [`Blob`](/de/docs/Web/API/Blob). Wenn die Quelle ein `Blob` ist, beispielsweise eine mit [`fetch()`](/de/docs/Web/API/Window/fetch) abgerufene Bilddatei, wird das Bild gelesen und dekodiert, ohne den {{Glossary("Main_thread", "Haupt-Thread")}} zu blockieren. So bleibt Ihre Seite während des Ladens der Bilder reaktionsfähig. Erstellen Sie die Bitmaps vor dem Start Ihrer Animation, damit sie in jedem Frame zum Zeichnen bereitstehen:

```js
async function startAnimation() {
  // Fetch and decode the sprite before the animation starts
  const response = await fetch("sprite.png");
  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }
  const sprite = await createImageBitmap(await response.blob());

  function draw() {
    ctx.drawImage(sprite, x, y);
    requestAnimationFrame(draw);
  }
  requestAnimationFrame(draw);
}

startAnimation();
```

`createImageBitmap()` ist auch in [Web Workern](/de/docs/Web/API/Web_Workers_API) als [`WorkerGlobalScope.createImageBitmap()`](/de/docs/Web/API/WorkerGlobalScope/createImageBitmap) verfügbar. `ImageBitmap`-Objekte sind außerdem [übertragbar](/de/docs/Web/API/Web_Workers_API/Transferable_objects). Das bedeutet, dass Sie das Abrufen und Dekodieren vollständig in einem Worker erledigen und die fertigen Bitmaps anschließend zum Zeichnen an den Haupt-Thread übertragen können. Sie können sie mithilfe eines `OffscreenCanvas` auch direkt im Worker zeichnen.

### Gleitkomma-Koordinaten vermeiden und stattdessen Ganzzahlen verwenden

Subpixel-Rendering tritt auf, wenn Sie Objekte auf einem Canvas an Positionen zeichnen, deren Koordinaten keine Ganzzahlen sind.

```js
ctx.drawImage(myImage, 0.3, 0.5);
```

Dadurch muss der Browser zusätzliche Berechnungen durchführen, um den Antialiasing-Effekt zu erzeugen. Um dies zu vermeiden, runden Sie beispielsweise alle Koordinaten, die in Aufrufen von [`drawImage()`](/de/docs/Web/API/CanvasRenderingContext2D/drawImage) verwendet werden, mit {{jsxref("Math.floor()")}} ab.

### Bilder nicht in `drawImage` skalieren

Speichern Sie beim Laden verschiedene Größen Ihrer Bilder auf einem nicht sichtbaren Canvas zwischen, statt sie bei jedem Aufruf von [`drawImage()`](/de/docs/Web/API/CanvasRenderingContext2D/drawImage) erneut zu skalieren.

### Für komplexe Szenen mehrere Canvas-Ebenen verwenden

In Ihrer Anwendung müssen sich manche Objekte möglicherweise häufig bewegen oder ändern, während andere relativ statisch bleiben. In diesem Fall können Sie die Objekte zur Leistungsverbesserung auf mehrere `<canvas>`-Elemente verteilen.

Angenommen, Sie entwickeln ein Spiel mit einer Benutzeroberfläche auf der obersten Ebene, dem Spielgeschehen in der Mitte und einem statischen Hintergrund auf der untersten Ebene. Dann könnten Sie das Spiel auf drei `<canvas>`-Ebenen aufteilen. Die Benutzeroberfläche würde sich nur bei Benutzereingaben ändern, die Ebene mit dem Spielgeschehen bei jedem neuen Frame, und der Hintergrund bliebe weitgehend unverändert.

```html
<div id="stage">
  <canvas id="ui-layer" width="480" height="320"></canvas>
  <canvas id="game-layer" width="480" height="320"></canvas>
  <canvas id="background-layer" width="480" height="320"></canvas>
</div>
```

```css
#stage {
  width: 480px;
  height: 320px;
  position: relative;
  border: 2px solid black;
}

canvas {
  position: absolute;
}
#ui-layer {
  z-index: 3;
}
#game-layer {
  z-index: 2;
}
#background-layer {
  z-index: 1;
}
```

### Für große Hintergrundbilder einfaches CSS verwenden

Wenn Sie ein statisches Hintergrundbild haben, können Sie es mithilfe der CSS-Eigenschaft {{cssxref("background")}} auf einem einfachen {{HTMLElement("div")}}-Element darstellen und dieses unter dem Canvas positionieren. So müssen Sie den Hintergrund nicht bei jedem Aktualisierungsschritt auf den Canvas rendern.

### Canvas mit CSS-Transformationen skalieren

[CSS-Transformationen](/de/docs/Web/CSS/Guides/Transforms/Using) sind schneller, da sie die GPU nutzen. Am besten skalieren Sie den Canvas gar nicht. Falls eine Skalierung nötig ist, ist es günstiger, einen kleineren Canvas zu vergrößern, als einen größeren zu verkleinern.

```js
const scaleX = window.innerWidth / canvas.width;
const scaleY = window.innerHeight / canvas.height;

const scaleToFit = Math.min(scaleX, scaleY);
const scaleToCover = Math.max(scaleX, scaleY);

stage.style.transformOrigin = "0 0"; // Scale from top left
stage.style.transform = `scale(${scaleToFit})`;
```

### Transparenz deaktivieren

Wenn Ihre Anwendung canvas verwendet und keinen transparenten Hintergrund benötigt, setzen Sie beim Erstellen eines Zeichenkontexts mit [`HTMLCanvasElement.getContext()`](/de/docs/Web/API/HTMLCanvasElement/getContext) die Option `alpha` auf `false`. Der Browser kann diese Information intern nutzen, um das Rendering zu optimieren.

```js
const ctx = canvas.getContext("2d", { alpha: false });
```

### Für hochauflösende Displays skalieren

Auf Displays mit höherer Auflösung können Canvas-Inhalte unscharf erscheinen. Es gibt verschiedene Lösungsansätze. Ein einfacher erster Schritt besteht darin, die Größe des Canvas über seine Attribute zu erhöhen und die Darstellung gleichzeitig über seine Stile und die Skalierung seines Kontexts anzupassen.

```js
// Get the DPR and size of the canvas
const dpr = window.devicePixelRatio;
const rect = canvas.getBoundingClientRect();

// Set the "actual" size of the canvas
canvas.width = rect.width * dpr;
canvas.height = rect.height * dpr;

// Scale the context to ensure correct drawing operations
ctx.scale(dpr, dpr);

// Set the "drawn" size of the canvas
canvas.style.width = `${rect.width}px`;
canvas.style.height = `${rect.height}px`;
```

### Weitere Tipps

- Fassen Sie Canvas-Aufrufe zusammen. Zeichnen Sie beispielsweise einen zusammenhängenden Linienzug statt mehrerer einzelner Linien.
- Vermeiden Sie unnötige Änderungen des Canvas-Zustands.
- Rendern Sie nur die Änderungen auf dem Bildschirm, nicht den gesamten neuen Zustand.
- Vermeiden Sie die Eigenschaft [`shadowBlur`](/de/docs/Web/API/CanvasRenderingContext2D/shadowBlur), wann immer es möglich ist.
- Vermeiden Sie nach Möglichkeit das [Rendern von Text](/de/docs/Web/API/Canvas_API/Tutorial/Drawing_text).
- Probieren Sie verschiedene Möglichkeiten aus, den Canvas zu leeren ([`clearRect()`](/de/docs/Web/API/CanvasRenderingContext2D/clearRect), [`fillRect()`](/de/docs/Web/API/CanvasRenderingContext2D/fillRect) oder eine Größenänderung des Canvas).
- Verwenden Sie für Animationen [`Window.requestAnimationFrame()`](/de/docs/Web/API/Window/requestAnimationFrame) statt [`setInterval()`](/de/docs/Web/API/Window/setInterval).
- Gehen Sie mit rechenintensiven Physikbibliotheken vorsichtig um.

{{PreviousNext("Web/API/Canvas_API/Tutorial/Pixel_manipulation_with_canvas", "Web/API/Canvas_API/Tutorial/Finale")}}
