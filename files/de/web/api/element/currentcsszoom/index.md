---
title: "Element: Eigenschaft currentCSSZoom"
short-title: currentCSSZoom
slug: Web/API/Element/currentCSSZoom
l10n:
  sourceCommit: 05d163d91bc362d9fac905c63565c7741525c7fb
---

{{APIRef("DOM")}}

Die schreibgeschützte Eigenschaft **`currentCSSZoom`** der [`Element`](/de/docs/Web/API/Element)-Schnittstelle gibt den „effektiven“ [CSS-`zoom`](/de/docs/Web/CSS/Reference/Properties/zoom) eines Elements an. Dabei berücksichtigt sie den auf das Element und alle seine übergeordneten Elemente angewendeten Zoom.

Der Wert wird berechnet, indem die CSS-`zoom`-Werte des Elements und aller seiner übergeordneten Elemente miteinander multipliziert werden. Wenn beispielsweise drei Elemente mit Zoomwerten von 2, 1,5 und 3 ineinander verschachtelt sind, hat das am tiefsten verschachtelte Element einen `currentCSSZoom`-Wert von 9. Wenn das Element keine CSS-Box hat, etwa weil für das Element oder eines seiner übergeordneten Elemente `display: none` festgelegt ist, beträgt `currentCSSZoom` 1.

Beachten Sie, dass einige Methoden, beispielsweise [`Element.getBoundingClientRect()`](/de/docs/Web/API/Element/getBoundingClientRect), Abmessungen und Positionen relativ zum Viewport zurückgeben und daher die Auswirkungen von CSS-`zoom` berücksichtigen. Andere Eigenschaften und Methoden geben Werte relativ zum Element selbst zurück und berücksichtigen die Auswirkungen des Zooms nicht. Dazu gehören beispielsweise `client*`-Eigenschaften wie [`Element.clientHeight`](/de/docs/Web/API/Element/clientHeight), `scroll*()`-Methoden wie [`Element.scroll()`](/de/docs/Web/API/Element/scroll) und `offset*`-Eigenschaften wie [`HTMLElement.offsetHeight`](/de/docs/Web/API/HTMLElement/offsetHeight). Mit der Eigenschaft `currentCSSZoom` können diese Werte skaliert werden, um die Auswirkungen des Zooms zu berücksichtigen.

## Wert

Eine Zahl, die den effektiven CSS-Zoom des Elements angibt, oder 1, wenn das Element nicht gerendert wird.

## Beispiele

Dieses Beispiel zeigt, wie `currentCSSZoom` berechnet wird.

Zunächst definieren wir eine verschachtelte Struktur aus `<div>`-Elementen. Das „parent“-Element ist nicht gezoomt und enthält das verschachtelte Element „child1“, auf das `zoom: 2` angewendet wird. Dieses enthält wiederum das verschachtelte Element „child2“, auf das `zoom: 3` angewendet wird. Das „child2“-Element enthält zwei weitere verschachtelte Elemente, von denen eines nicht gerendert wird. Auf keines der beiden wird die Eigenschaft `zoom` angewendet.

```html
<div id="parent">
  parent
  <div style="zoom: 2" id="child1">
    child1 (zoom: 2)
    <div style="zoom: 3" id="child2">
      child2 (zoom: 3)
      <div id="child3-rendered">child3-rendered</div>
      <div style="display: none" id="child3-not-rendered">
        child3-not-rendered
      </div>
    </div>
  </div>
</div>
```

```html hidden
<pre id="log"></pre>
```

```css hidden
#log {
  height: 95px;
  overflow: scroll;
  margin: 10px;
  border: 1px solid black;
}
```

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText = `${logElement.innerText}${text}\n`;
  logElement.scrollTop = logElement.scrollHeight;
}
```

Der JavaScript-Code protokolliert für jede Ebene den angewendeten Zoomwert zusammen mit dem jeweiligen `currentCSSZoom`-Wert.

```js
if ("currentCSSZoom" in Element.prototype) {
  const parent = document.querySelector("#parent");
  log(`parent (unzoomed). currentCSSZoom: ${parent.currentCSSZoom}`);
  const child1 = document.querySelector("#child1");
  log(`child1 (zoom: 2). currentCSSZoom: ${child1.currentCSSZoom}`);
  const child2 = document.querySelector("#child2");
  log(`child2 (zoom: 3). currentCSSZoom: ${child2.currentCSSZoom}`);
  const child3Rendered = document.querySelector("#child3-rendered");
  log(
    `child3-rendered (unzoomed). currentCSSZoom: ${child3Rendered.currentCSSZoom}`,
  );
  const child3NotRendered = document.querySelector("#child3-not-rendered");
  log(
    `child3-not-rendered (not rendered): ${child3NotRendered.currentCSSZoom}`,
  );
} else {
  log("Element.currentCSSZoom not supported in this browser");
}
```

Die resultierende gerenderte `<div>`-Struktur und die Protokollausgabe sind unten dargestellt. Beachten Sie zunächst, dass „parent“, „child1“ und „child2“ jeweils Zoomwerte von 1, 2 und 3 haben. Ihr Text wird entsprechend in der 1-, 2- und 6-fachen Größe des Texts im „parent“-Element dargestellt. Dies spiegelt sich in den protokollierten `currentCSSZoom`-Werten wider.

Für das `<div>` mit der id `child3-rendered` ist kein `zoom` festgelegt. Wie die Protokollausgabe zeigt, hat es dennoch einen `currentCSSZoom`-Wert von 6. Das letzte `<div>` wird nicht gerendert und hat daher einen `currentCSSZoom`-Wert von 1.

{{EmbedLiveSample('Examples', '100%', "400px")}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [CSS-`zoom`](/de/docs/Web/CSS/Reference/Properties/zoom)
