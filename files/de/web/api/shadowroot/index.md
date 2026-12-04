---
title: ShadowRoot
slug: Web/API/ShadowRoot
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("Shadow DOM")}}

Die **`ShadowRoot`**-Schnittstelle der [Shadow DOM API](/de/docs/Web/API/Web_components/Using_shadow_DOM) ist der Wurzelknoten eines DOM-Teilbaums, der getrennt vom Haupt-DOM-Baum eines Dokuments gerendert wird.

Sie können über die Eigenschaft [`Element.shadowRoot`](/de/docs/Web/API/Element/shadowRoot) eine Referenz auf die Shadow Root eines Elements abrufen, sofern sie mit [`Element.attachShadow()`](/de/docs/Web/API/Element/attachShadow) erstellt wurde und dabei die Option `mode` auf `open` gesetzt war.

{{InheritanceDiagram}}

## Instanzeigenschaften

- [`ShadowRoot.activeElement`](/de/docs/Web/API/ShadowRoot/activeElement) {{ReadOnlyInline}}
  - : Gibt das [`Element`](/de/docs/Web/API/Element) innerhalb des Shadow-Baums zurück, das den Fokus hat.
- [`ShadowRoot.adoptedStyleSheets`](/de/docs/Web/API/ShadowRoot/adoptedStyleSheets)
  - : Fügt ein Array erstellter Stylesheets hinzu, die vom Shadow-DOM-Teilbaum verwendet werden sollen.
    Diese können mit anderen DOM-Teilbäumen geteilt werden, die denselben übergeordneten [`Document`](/de/docs/Web/API/Document)-Knoten haben, sowie mit dem Dokument selbst.
- [`ShadowRoot.clonable`](/de/docs/Web/API/ShadowRoot/clonable) {{ReadOnlyInline}}
  - : Ein boolescher Wert, der angibt, ob die Shadow Root geklont werden kann.
- [`ShadowRoot.customElementRegistry`](/de/docs/Web/API/ShadowRoot/customElementRegistry) {{ReadOnlyInline}}
  - : Gibt das dieser Shadow Root zugeordnete [`CustomElementRegistry`](/de/docs/Web/API/CustomElementRegistry)-Objekt zurück oder `null`, wenn keines festgelegt wurde.
- [`ShadowRoot.delegatesFocus`](/de/docs/Web/API/ShadowRoot/delegatesFocus) {{ReadOnlyInline}}
  - : Ein boolescher Wert, der angibt, ob die Shadow Root den Fokus weiterleitet, wenn ein nicht fokussierbarer Knoten ausgewählt wird.
- [`ShadowRoot.fullscreenElement`](/de/docs/Web/API/ShadowRoot/fullscreenElement) {{ReadOnlyInline}}
  - : Das Element, das sich für diesen Shadow-Baum derzeit im Vollbildmodus befindet.
- [`ShadowRoot.host`](/de/docs/Web/API/ShadowRoot/host) {{ReadOnlyInline}}
  - : Gibt eine Referenz auf das DOM-Element zurück, an das die `ShadowRoot` angehängt ist.
- [`ShadowRoot.innerHTML`](/de/docs/Web/API/ShadowRoot/innerHTML)
  - : Legt den DOM-Baum innerhalb der `ShadowRoot` fest oder gibt eine Referenz darauf zurück.
- [`ShadowRoot.mode`](/de/docs/Web/API/ShadowRoot/mode) {{ReadOnlyInline}}
  - : Der Modus der `ShadowRoot`, entweder `open` oder `closed`.
    Er legt fest, ob die internen Bestandteile der Shadow Root von JavaScript aus zugänglich sind.
- [`ShadowRoot.pictureInPictureElement`](/de/docs/Web/API/ShadowRoot/pictureInPictureElement) {{ReadOnlyInline}}
  - : Gibt das [`Element`](/de/docs/Web/API/Element) innerhalb des Shadow-Baums zurück, das derzeit im Bild-in-Bild-Modus angezeigt wird.
- [`ShadowRoot.pointerLockElement`](/de/docs/Web/API/ShadowRoot/pointerLockElement) {{ReadOnlyInline}}
  - : Gibt das [`Element`](/de/docs/Web/API/Element) zurück, das bei gesperrtem Zeiger als Ziel für Mausereignisse festgelegt ist.
    Gibt `null` zurück, wenn die Sperre noch aussteht, der Zeiger nicht gesperrt ist oder sich das Ziel in einem anderen Baum befindet.
- `ShadowRoot.referenceTarget` {{Experimental_Inline}} {{non-standard_inline}}
  - : Ein Stringwert, der auch `null` sein kann und das effektive Ziel aller Elementreferenzen angibt, die von außerhalb des Host-Elements auf den Shadow Host verweisen. Der Wert sollte die ID eines Elements innerhalb des Shadow DOM sein. Ist er festgelegt, wird bei Referenzen von außerhalb des Shadow DOM auf das Host-Element stattdessen das referenzierte Zielelement zum effektiven Ziel.
- [`ShadowRoot.serializable`](/de/docs/Web/API/ShadowRoot/serializable) {{ReadOnlyInline}}
  - : Ein boolescher Wert, der angibt, ob die Shadow Root serialisierbar ist.
    Eine serialisierbare Shadow Root innerhalb eines Elements wird von [`Element.getHTML()`](/de/docs/Web/API/Element/getHTML) oder [`ShadowRoot.getHTML()`](/de/docs/Web/API/ShadowRoot/getHTML) serialisiert, wenn der Parameter [`options.serializableShadowRoots`](/de/docs/Web/API/Element/getHTML#serializableshadowroots) auf `true` gesetzt ist.
    Dieser Wert wird beim Erstellen der Shadow Root festgelegt.
- [`ShadowRoot.slotAssignment`](/de/docs/Web/API/ShadowRoot/slotAssignment) {{ReadOnlyInline}}
  - : Gibt einen String mit der Art der Slot-Zuweisung zurück, entweder `manual` oder `named`.
- [`ShadowRoot.styleSheets`](/de/docs/Web/API/ShadowRoot/styleSheets) {{ReadOnlyInline}}
  - : Gibt eine [`StyleSheetList`](/de/docs/Web/API/StyleSheetList) mit [`CSSStyleSheet`](/de/docs/Web/API/CSSStyleSheet)-Objekten für Stylesheets zurück, die ausdrücklich mit einem Shadow-Baum verknüpft oder in ihn eingebettet sind.

## Instanzmethoden

- [`ShadowRoot.getAnimations()`](/de/docs/Web/API/ShadowRoot/getAnimations)
  - : Gibt ein Array aller derzeit wirksamen [`Animation`](/de/docs/Web/API/Animation)-Objekte zurück, deren Zielelemente Nachfahren des Shadow-Baums sind.
- [`ShadowRoot.getSelection()`](/de/docs/Web/API/ShadowRoot/getSelection) {{Non-standard_Inline}}
  - : Gibt ein [`Selection`](/de/docs/Web/API/Selection)-Objekt zurück, das den Bereich des vom Benutzer ausgewählten Textes oder die aktuelle Position des Textcursors darstellt.
- [`ShadowRoot.elementFromPoint()`](/de/docs/Web/API/ShadowRoot/elementFromPoint) {{Non-standard_Inline}}
  - : Gibt das oberste Element an den angegebenen Koordinaten zurück.
- [`ShadowRoot.elementsFromPoint()`](/de/docs/Web/API/ShadowRoot/elementsFromPoint) {{Non-standard_Inline}}
  - : Gibt ein Array aller Elemente an den angegebenen Koordinaten zurück.
- [`ShadowRoot.appendHTML()`](/de/docs/Web/API/ShadowRoot/appendHTML) {{Experimental_Inline}}
  - : Eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods), die einen HTML-String parst und bereinigt, daraus ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) erstellt und dieses nach dem letzten Kind der `ShadowRoot` in den bestehenden Baum im Shadow DOM einfügt.
- [`ShadowRoot.appendHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/appendHTMLUnsafe) {{Experimental_Inline}}
  - : Parst einen HTML-String ohne Bereinigung zu einem Dokumentfragment und fügt dieses nach dem letzten Kind der `ShadowRoot` in den bestehenden Baum im Shadow DOM ein. Der HTML-String kann deklarative Shadow Roots enthalten; diese würden als Template-Elemente geparst, wenn das HTML mit [`ShadowRoot.innerHTML`](/de/docs/Web/API/ShadowRoot/innerHTML) gesetzt würde.
- [`ShadowRoot.prependHTML()`](/de/docs/Web/API/ShadowRoot/prependHTML) {{Experimental_Inline}}
  - : Eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods), die einen HTML-String parst und bereinigt, daraus ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) erstellt und dieses vor dem ersten Kind der `ShadowRoot` in den bestehenden Baum im Shadow DOM einfügt.
- [`ShadowRoot.prependHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/prependHTMLUnsafe) {{Experimental_Inline}}
  - : Parst einen HTML-String ohne Bereinigung zu einem Dokumentfragment und fügt dieses vor dem ersten Kind der `ShadowRoot` in den bestehenden Baum im Shadow DOM ein. Der HTML-String kann deklarative Shadow Roots enthalten; diese würden als Template-Elemente geparst, wenn das HTML mit [`ShadowRoot.innerHTML`](/de/docs/Web/API/ShadowRoot/innerHTML) gesetzt würde.
- [`ShadowRoot.setHTML()`](/de/docs/Web/API/ShadowRoot/setHTML)
  - : Eine [XSS-sichere Methode](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods), die einen HTML-String parst und bereinigt, daraus ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) erstellt und damit den bestehenden Baum im Shadow DOM ersetzt.
- [`ShadowRoot.setHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/setHTMLUnsafe)
  - : Parst einen HTML-String ohne Bereinigung zu einem Dokumentfragment und ersetzt damit den ursprünglichen Teilbaum der Shadow Root. Der HTML-String kann deklarative Shadow Roots enthalten; diese würden als Template-Elemente geparst, wenn das HTML mit [`ShadowRoot.innerHTML`](/de/docs/Web/API/ShadowRoot/innerHTML) gesetzt würde.

## Ereignisse

Die folgenden Ereignisse stehen `ShadowRoot` durch Event Bubbling von [`HTMLSlotElement`](/de/docs/Web/API/HTMLSlotElement) zur Verfügung:

- `HTMLSlotElement`-Ereignis [`slotchange`](/de/docs/Web/API/HTMLSlotElement/slotchange_event)
  - : Ein Ereignis, das ausgelöst wird, wenn sich die in diesem Slot enthaltenen Knoten ändern.

## Beispiele

Die folgenden Codeausschnitte stammen aus unserem Beispiel [life-cycle-callbacks](https://github.com/mdn/web-components-examples/tree/main/life-cycle-callbacks) ([auch live ansehen](https://mdn.github.io/web-components-examples/life-cycle-callbacks/)). Es erstellt ein Element, das ein Quadrat anzeigt, dessen Größe und Farbe durch die Attribute des Elements festgelegt werden.

In der Klassendefinition des Elements `<custom-square>` verwenden wir einige Lebenszyklus-Callbacks, die eine externe Funktion namens `updateStyle()` aufrufen. Diese weist dem Element tatsächlich die Größe und Farbe zu. Wie Sie sehen, übergeben wir ihr `this` (das benutzerdefinierte Element selbst) als Parameter.

```js
class Square extends HTMLElement {
  // …
  connectedCallback() {
    console.log("Custom square element added to page.");
    updateStyle(this);
  }

  attributeChangedCallback(name, oldValue, newValue) {
    console.log("Custom square element attributes changed.");
    updateStyle(this);
  }
  // …
}
```

In der Funktion `updateStyle()` selbst rufen wir über [`Element.shadowRoot`](/de/docs/Web/API/Element/shadowRoot) eine Referenz auf das Shadow DOM ab.
Von dort aus verwenden wir übliche Techniken zum Durchlaufen des DOM, um das Element {{htmlelement("style")}} innerhalb des Shadow DOM zu finden und anschließend das darin enthaltene CSS zu aktualisieren:

```js
function updateStyle(elem) {
  const shadow = elem.shadowRoot;
  const childNodes = shadow.childNodes;
  for (const node of childNodes) {
    if (node.nodeName === "STYLE") {
      node.textContent = `
div {
  width: ${elem.getAttribute("l")}px;
  height: ${elem.getAttribute("l")}px;
  background-color: ${elem.getAttribute("c")};
}
      `;
    }
  }
}
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Das Shadow DOM verwenden](/de/docs/Web/API/Web_components/Using_shadow_DOM)
- [Web Components](/de/docs/Web/API/Web_components)
