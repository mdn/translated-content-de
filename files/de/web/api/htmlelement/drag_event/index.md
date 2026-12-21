---
title: "HTMLElement: drag-Ereignis"
short-title: drag
slug: Web/API/HTMLElement/drag_event
l10n:
  sourceCommit: 943964ddea10c63c5980097007dc505bcba7e276
---

{{APIRef("HTML Drag and Drop API")}}

Das `drag`-Ereignis der Schnittstelle [`HTMLElement`](/de/docs/Web/API/HTMLElement) wird wiederholt ausgelöst, während ein Benutzer ein Element oder eine Textauswahl zieht. Es wird für das gezogene Element ausgelöst oder, bei einer Textauswahl, für den Textknoten, an dem der Ziehvorgang begonnen hat.

Dieses Ereignis kann abgebrochen werden und durch Event-Bubbling bis zu den Objekten [`Document`](/de/docs/Web/API/Document) und [`Window`](/de/docs/Web/API/Window) weitergegeben werden.

## Syntax

Verwenden Sie den Ereignisnamen in [`addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener):

```js-nolint
addEventListener("drag", (event) => { })
```

Alternativ können Sie die [Event-Handler-Eigenschaft](/de/docs/Web/API/Document_Object_Model/Events#using_onevent_properties) der Schnittstelle zuweisen:

```js-nolint
ondrag = (event) => { }
```

## Ereignistyp

Ein [`DragEvent`](/de/docs/Web/API/DragEvent). Es erbt von [`MouseEvent`](/de/docs/Web/API/MouseEvent), [`UIEvent`](/de/docs/Web/API/UIEvent) und [`Event`](/de/docs/Web/API/Event).

{{InheritanceDiagram("DragEvent")}}

## Beschreibung

Ein `drag`-Ereignis gibt über die Koordinateneigenschaften, die [`DragEvent`](/de/docs/Web/API/DragEvent) von [`MouseEvent`](/de/docs/Web/API/MouseEvent) erbt, die Position des Zeigers während des Ziehens an. Dazu gehören [`clientX`](/de/docs/Web/API/MouseEvent/clientX), [`clientY`](/de/docs/Web/API/MouseEvent/clientY), [`pageX`](/de/docs/Web/API/MouseEvent/pageX) und [`screenX`](/de/docs/Web/API/MouseEvent/screenX).

Wie häufig das `drag`-Ereignis ausgelöst wird, hängt vom Browser, vom Betriebssystem und von der Zeigerbewegung ab. Das Ereignis kann weiterhin ausgelöst werden, während der Zeiger stillsteht, und häufiger auftreten, während er sich bewegt. Verlassen Sie sich nicht auf ein festes Intervall und erwarten Sie nicht für jede Zeigerbewegung ein Ereignis. Laut der [HTML-Spezifikation](https://html.spec.whatwg.org/multipage/dnd.html#drag-and-drop-processing-model) wird das Ereignis alle 350 ms (±200 ms) ausgelöst. In der Praxis lösen Browser es jedoch anhand der betriebssystemeigenen Drag-and-Drop-Aktualisierungen und Timer aus. Dieses Intervall beschreibt daher nicht das Verhalten aller Browser.

## Beispiele

### Ein Element in eine Ablagezone ziehen

Dieses Beispiel zeigt, wie Sie ein Element in eine Ablagezone ziehen. Während Sie das Element ziehen, wird es halbtransparent dargestellt. Die Ablagezone wird hervorgehoben, wenn sich das Element über ihr befindet. Wenn Sie das Element ablegen, wird es in die Ablagezone verschoben. Der `drag`-Event-Handler protokolliert außerdem die Zeigerkoordinaten des letzten `drag`-Ereignisses.

#### HTML

```html
<div class="dropzone">
  <div id="draggable" draggable="true">This div is draggable</div>
</div>
<div class="dropzone" id="drop-target"></div>
<button id="reset" type="button">Reset</button>
<pre id="log"></pre>
```

#### CSS

```css
body {
  /* Prevent the user from selecting text in the example */
  user-select: none;
}

#draggable {
  text-align: center;
  background: white;
}

.dropzone {
  width: 200px;
  height: 20px;
  background: blueviolet;
  margin: 10px;
  padding: 10px;
}

.dropzone.dragover {
  background-color: purple;
}

.dragging {
  opacity: 0.5;
}
```

#### JavaScript

```js
let dragged;

const logElement = document.getElementById("log");
function log(text) {
  logElement.innerText = text;
}

// Events fired on the dragged element
const source = document.getElementById("draggable");
source.addEventListener("drag", (event) => {
  // Show the pointer coordinates of the latest drag event
  log(
    [
      `clientX: ${event.clientX}, clientY: ${event.clientY}`,
      `pageX: ${event.pageX}, pageY: ${event.pageY}`,
      `screenX: ${event.screenX}, screenY: ${event.screenY}`,
    ].join("\n"),
  );
});

source.addEventListener("dragstart", (event) => {
  // Store a reference to the dragged element
  dragged = event.target;
  // Make it half transparent
  event.target.classList.add("dragging");
});

source.addEventListener("dragend", (event) => {
  // Reset the transparency
  event.target.classList.remove("dragging");
  // Clear the reference, so a later drop from outside the page is ignored
  dragged = null;
});

// Events fired on the drop target
const target = document.getElementById("drop-target");
target.addEventListener("dragover", (event) => {
  // Prevent default to allow drop
  event.preventDefault();
});

target.addEventListener("dragenter", (event) => {
  // Highlight potential drop target when the draggable element enters it
  if (event.target.classList.contains("dropzone")) {
    event.target.classList.add("dragover");
  }
});

target.addEventListener("dragleave", (event) => {
  // Reset background of potential drop target when the draggable element leaves it
  if (event.target.classList.contains("dropzone")) {
    event.target.classList.remove("dragover");
  }
});

target.addEventListener("drop", (event) => {
  // Prevent default action (open as link for some elements)
  event.preventDefault();
  // Move the dragged element to the drop target, if it was dragged from this page
  if (dragged && event.target.classList.contains("dropzone")) {
    event.target.classList.remove("dragover");
    event.target.appendChild(dragged);
  }
});

const reset = document.getElementById("reset");
reset.addEventListener("click", () => {
  window.location.reload();
});
```

#### Ergebnis

Ziehen Sie das Element in die zweite Ablagezone. Während Sie es ziehen, zeigt das Protokoll die Zeigerkoordinaten des letzten `drag`-Ereignisses an. Setzen Sie das Beispiel mit der Schaltfläche „Reset“ zurück.

{{EmbedLiveSample('Dragging an element into a drop zone', '100%', '230')}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Weitere Drag-and-Drop-Ereignisse:
  - [`dragstart`](/de/docs/Web/API/HTMLElement/dragstart_event)
  - [`dragend`](/de/docs/Web/API/HTMLElement/dragend_event)
  - [`dragover`](/de/docs/Web/API/HTMLElement/dragover_event)
  - [`dragenter`](/de/docs/Web/API/HTMLElement/dragenter_event)
  - [`dragleave`](/de/docs/Web/API/HTMLElement/dragleave_event)
  - [`drop`](/de/docs/Web/API/HTMLElement/drop_event)
- [HTML Drag and Drop API](/de/docs/Web/API/HTML_Drag_and_Drop_API)
