---
title: DelegatedInkTrailPresenter
slug: Web/API/DelegatedInkTrailPresenter
l10n:
  sourceCommit: 582aff2ccdae0b5b3a2256d394cae821f4e840b2
---

{{APIRef("Ink API")}}{{SeeCompatTable}}

Die **`DelegatedInkTrailPresenter`**-Schnittstelle der [Ink API](/de/docs/Web/API/Ink_API) ermöglicht es, den Compositor auf Betriebssystemebene anzuweisen, Freihandstriche zwischen der Zustellung von Pointer-Events zu rendern.

{{InheritanceDiagram}}

## Instanzeigenschaften

- [`presentationArea`](/de/docs/Web/API/DelegatedInkTrailPresenter/presentationArea) {{Experimental_Inline}} {{ReadOnlyInline}}
  - : Gibt das [`Element`](/de/docs/Web/API/Element) zurück, auf dessen Bereich das Rendern von Freihandstrichen beschränkt ist.

## Instanzmethoden

- [`updateInkTrailStartPoint()`](/de/docs/Web/API/DelegatedInkTrailPresenter/updateInkTrailStartPoint) {{Experimental_Inline}}
  - : Übergibt das [`PointerEvent`](/de/docs/Web/API/PointerEvent), das als letzter Rendering-Punkt für den aktuellen Frame verwendet wurde. Dadurch kann der Compositor auf Betriebssystemebene eine delegierte Freihandspur rendern, bevor das nächste Pointer-Event zugestellt wird.

## Beispiel

In diesem Beispiel zeichnen wir eine Spur auf einen 2D-Canvas. Zu Beginn des Codes rufen wir [`Ink.requestPresenter()`](/de/docs/Web/API/Ink/requestPresenter) auf, übergeben den Canvas als Rendering-Bereich und speichern das zurückgegebene Promise in der Variablen `presenter`.

Später wird im Event-Listener für `pointermove` bei jedem Auftreten des Events die neue Position der Spurspitze auf den Canvas gezeichnet. Außerdem wird am `DelegatedInkTrailPresenter`-Objekt, das bei Erfüllung des Promise `presenter` zurückgegeben wird, die Methode [`updateInkTrailStartPoint()`](/de/docs/Web/API/DelegatedInkTrailPresenter/updateInkTrailStartPoint) aufgerufen. Ihr werden folgende Werte übergeben:

- Das letzte vertrauenswürdige Pointer-Event, das den Rendering-Punkt für den aktuellen Frame repräsentiert.
- Ein `style`-Objekt mit Einstellungen für Farbe und Durchmesser.

Dadurch wird im angegebenen Stil im Auftrag der Anwendung eine delegierte Freihandspur gezeichnet, die dem standardmäßigen Browser-Rendering voraus ist, bis das nächste `pointermove`-Event eintrifft.

```js
const ctx = canvas.getContext("2d");
let presenter = navigator.ink.requestPresenter({ presentationArea: canvas });
let moveCnt = 0;
let style = { color: "rgb(0 0 255 / 100%)", diameter: 10 };

function getRandomInt(min, max) {
  min = Math.ceil(min);
  max = Math.floor(max);
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

canvas.addEventListener("pointermove", (evt) => {
  const pointSize = 10;
  ctx.fillStyle = "black";
  ctx.fillRect(evt.pageX, evt.pageY, pointSize, pointSize);
  if (moveCnt === 50) {
    let r = getRandomInt(0, 255);
    let g = getRandomInt(0, 255);
    let b = getRandomInt(0, 255);
    style = {
      color: `rgb(${r} ${g} ${b} / 100%)`,
      diameter: 10,
    };
    moveCnt = 0;
    document.getElementById("div").style.backgroundColor =
      `rgb(${r} ${g} ${b} / 100%)`;
  }
  moveCnt += 1;
  presenter.then((v) => {
    v.updateInkTrailStartPoint(evt, style);
  });
});

window.addEventListener("pointerdown", (evt) => {
  evt.pointerId;
  ctx.clearRect(0, 0, ctx.canvas.width, ctx.canvas.height);
});

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;
```

> [!NOTE]
> Sie können dieses Beispiel live ansehen: [Delegierte Freihandspur](https://mabian-ms.github.io/delegated-ink-trail.html).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
