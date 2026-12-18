---
title: HTMLElement
slug: Web/API/HTMLElement
l10n:
  sourceCommit: 5ddc5e59411055f915a53fe524059a29a979d2f6
---

{{APIRef("HTML DOM")}}

Die **`HTMLElement`**-Schnittstelle repräsentiert jedes [HTML](/de/docs/Web/HTML)-Element. Einige Elemente implementieren diese Schnittstelle direkt, während andere sie über eine Schnittstelle implementieren, die von ihr erbt.

{{InheritanceDiagram}}

## Instanzeigenschaften

_Erbt außerdem Eigenschaften von der übergeordneten Schnittstelle [`Element`](/de/docs/Web/API/Element)._

- [`HTMLElement.accessKey`](/de/docs/Web/API/HTMLElement/accessKey)
  - : Eine Zeichenfolge, die die dem Element zugewiesene Zugriffstaste repräsentiert.
- [`HTMLElement.accessKeyLabel`](/de/docs/Web/API/HTMLElement/accessKeyLabel) {{ReadOnlyInline}}
  - : Gibt eine Zeichenfolge mit der dem Element zugewiesenen Zugriffstaste zurück.
- [`HTMLElement.anchorElement`](/de/docs/Web/API/HTMLElement/anchorElement) {{ReadOnlyInline}}&nbsp;{{non-standard_inline}} {{experimental_inline}}
  - : Gibt eine Referenz auf das Ankerelement des Elements zurück oder `null`, wenn es keines hat.
- [`HTMLElement.attributeStyleMap`](/de/docs/Web/API/HTMLElement/attributeStyleMap) {{ReadOnlyInline}}
  - : Eine [`StylePropertyMap`](/de/docs/Web/API/StylePropertyMap), die die Deklarationen des [`style`](/de/docs/Web/HTML/Reference/Global_attributes/style)-Attributs des Elements repräsentiert.
- [`HTMLElement.autocapitalize`](/de/docs/Web/API/HTMLElement/autocapitalize)
  - : Eine Zeichenfolge, die das Verhalten bei der Großschreibung von Benutzereingaben für das Element repräsentiert. Gültige Werte sind: `none`, `off`, `on`, `characters`, `words`, `sentences`.
- [`HTMLElement.autofocus`](/de/docs/Web/API/HTMLElement/autofocus)
  - : Ein boolescher Wert, der das globale HTML-Attribut [`autofocus`](/de/docs/Web/HTML/Reference/Elements/select#autofocus) widerspiegelt. Dieses gibt an, ob das Steuerelement beim Laden der Seite den Fokus erhalten soll oder, falls es sich innerhalb eines {{htmlelement("dialog")}}-Elements oder eines Elements mit gesetztem Popover-Attribut befindet, wenn der Dialog oder das Popover angezeigt wird.
- [`HTMLElement.autocorrect`](/de/docs/Web/API/HTMLElement/autocorrect)
  - : Ein boolescher Wert, der angibt, ob Texteingaben von Benutzern automatisch korrigiert werden sollen.
    Er spiegelt das globale HTML-Attribut [`autocorrect`](/de/docs/Web/HTML/Reference/Global_attributes/autocorrect) wider.
- [`HTMLElement.containerTiming`](/de/docs/Web/API/HTMLElement/containerTiming) {{Experimental_Inline}}
  - : Eine Zeichenfolge, die das Element als Containerwurzel für die Beobachtung durch die [`PerformanceContainerTiming`](/de/docs/Web/API/PerformanceContainerTiming)-API kennzeichnet.
    Sie spiegelt das globale HTML-Attribut [`containertiming`](/de/docs/Web/HTML/Reference/Global_attributes/containertiming) wider.
- [`HTMLElement.containerTimingIgnore`](/de/docs/Web/API/HTMLElement/containerTimingIgnore) {{Experimental_Inline}}
  - : Ein boolescher Wert, der das Element und seine Nachkommen davon ausschließt, zur Zeitmessung einer übergeordneten Containerwurzel beizutragen.
    Er spiegelt das globale HTML-Attribut [`containertimingignore`](/de/docs/Web/HTML/Reference/Global_attributes/containertimingignore) wider.
- [`HTMLElement.contentEditable`](/de/docs/Web/API/HTMLElement/contentEditable)
  - : Eine Zeichenfolge, bei der der Wert `true` bedeutet, dass das Element bearbeitbar ist, und der Wert `false`, dass es nicht bearbeitbar ist.
- [`HTMLElement.dataset`](/de/docs/Web/API/HTMLElement/dataset) {{ReadOnlyInline}}
  - : Gibt eine [`DOMStringMap`](/de/docs/Web/API/DOMStringMap) zurück, über die Skripte die [benutzerdefinierten Datenattribute](/de/docs/Web/HTML/How_to/Use_data_attributes) (`data-*`) des Elements lesen und schreiben können.
- [`HTMLElement.dir`](/de/docs/Web/API/HTMLElement/dir)
  - : Eine Zeichenfolge, die das globale Attribut `dir` widerspiegelt und die Schreibrichtung des Elements repräsentiert. Mögliche Werte sind `"ltr"`, `"rtl"` und `"auto"`.
- [`HTMLElement.draggable`](/de/docs/Web/API/HTMLElement/draggable)
  - : Ein boolescher Wert, der angibt, ob das Element gezogen werden kann.
- [`HTMLElement.editContext`](/de/docs/Web/API/HTMLElement/editContext) {{experimental_inline}}
  - : Gibt den mit dem Element verknüpften [`EditContext`](/de/docs/Web/API/EditContext) zurück oder `null`, wenn keiner vorhanden ist.
- [`HTMLElement.enterKeyHint`](/de/docs/Web/API/HTMLElement/enterKeyHint)
  - : Eine Zeichenfolge, die festlegt, welche Aktionsbeschriftung (oder welches Symbol) für die Eingabetaste auf virtuellen Tastaturen angezeigt werden soll.
- [`HTMLElement.headingOffset`](/de/docs/Web/API/HTMLElement/headingOffset)
  - : Eine Zahl, die den Wert des [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset)-Attributs des Elements widerspiegelt. Dieses erhöht die berechnete Überschriftenebene der Überschriftenelemente innerhalb des Elements.
- [`HTMLElement.headingReset`](/de/docs/Web/API/HTMLElement/headingReset)
  - : Ein boolescher Wert, der den Wert des [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset)-Attributs des Elements widerspiegelt. Dieses verhindert, dass die Überschriftenversätze übergeordneter Elemente auf die Überschriftenelemente innerhalb des Elements angewendet werden.
- [`HTMLElement.hidden`](/de/docs/Web/API/HTMLElement/hidden)
  - : Eine Zeichenfolge oder ein boolescher Wert, die beziehungsweise der den Wert des [`hidden`](/de/docs/Web/HTML/Reference/Global_attributes/hidden)-Attributs des Elements widerspiegelt.
- [`HTMLElement.inert`](/de/docs/Web/API/HTMLElement/inert)
  - : Ein boolescher Wert, der angibt, ob der User Agent den betreffenden Knoten bei Ereignissen zur Benutzerinteraktion, bei der Textsuche innerhalb der Seite („Auf Seite suchen“) und bei der Textauswahl so behandeln muss, als wäre er nicht vorhanden.
- [`HTMLElement.innerText`](/de/docs/Web/API/HTMLElement/innerText)
  - : Repräsentiert den gerenderten Textinhalt eines Knotens und seiner Nachkommen.
    Als Getter entspricht der Wert ungefähr dem Text, den Benutzer erhalten würden, wenn sie den Inhalt des Elements mit dem Cursor markieren und anschließend in die Zwischenablage kopieren.
    Als Setter ersetzt er den Inhalt des ausgewählten Elements und wandelt dabei Zeilenumbrüche in {{HTMLElement("br")}}-Elemente um.
- [`HTMLElement.inputMode`](/de/docs/Web/API/HTMLElement/inputMode)
  - : Eine Zeichenfolge, die den Wert des [`inputmode`](/de/docs/Web/HTML/Reference/Global_attributes/inputmode)-Attributs des Elements widerspiegelt.
- [`HTMLElement.isContentEditable`](/de/docs/Web/API/HTMLElement/isContentEditable) {{ReadOnlyInline}}
  - : Gibt einen booleschen Wert zurück, der angibt, ob der Inhalt des Elements bearbeitet werden kann.
- [`HTMLElement.lang`](/de/docs/Web/API/HTMLElement/lang)
  - : Eine Zeichenfolge, die die Sprache der Attribute, des Textes und des Inhalts eines Elements repräsentiert.
- [`HTMLElement.nonce`](/de/docs/Web/API/HTMLElement/nonce)
  - : Gibt die kryptografische Einmalzahl zurück, anhand derer die Content Security Policy bestimmt, ob ein bestimmter Abruf fortgesetzt werden darf.
- [`HTMLElement.offsetHeight`](/de/docs/Web/API/HTMLElement/offsetHeight) {{ReadOnlyInline}}
  - : Gibt einen `double`-Wert mit der Höhe eines Elements relativ zum Layout zurück.
- [`HTMLElement.offsetLeft`](/de/docs/Web/API/HTMLElement/offsetLeft) {{ReadOnlyInline}}
  - : Gibt einen `double`-Wert zurück, der den Abstand zwischen dem linken Rand dieses Elements und dem linken Rand seines `offsetParent` angibt.
- [`HTMLElement.offsetParent`](/de/docs/Web/API/HTMLElement/offsetParent) {{ReadOnlyInline}}
  - : Ein [`Element`](/de/docs/Web/API/Element), von dem aus derzeit alle Versatzberechnungen durchgeführt werden.
- [`HTMLElement.offsetTop`](/de/docs/Web/API/HTMLElement/offsetTop) {{ReadOnlyInline}}
  - : Gibt einen `double`-Wert zurück, der den Abstand zwischen dem oberen Rand dieses Elements und dem oberen Rand seines `offsetParent` angibt.
- [`HTMLElement.offsetWidth`](/de/docs/Web/API/HTMLElement/offsetWidth) {{ReadOnlyInline}}
  - : Gibt einen `double`-Wert mit der Breite eines Elements relativ zum Layout zurück.
- [`HTMLElement.outerText`](/de/docs/Web/API/HTMLElement/outerText)
  - : Repräsentiert den gerenderten Textinhalt eines Knotens und seiner Nachkommen.
    Als Getter entspricht er [`HTMLElement.innerText`](/de/docs/Web/API/HTMLElement/innerText) (er repräsentiert den gerenderten Textinhalt eines Elements und seiner Nachkommen).
    Als Setter ersetzt er den ausgewählten Knoten und dessen Inhalt durch den angegebenen Wert und wandelt dabei Zeilenumbrüche in {{HTMLElement("br")}}-Elemente um.
- [`HTMLElement.popover`](/de/docs/Web/API/HTMLElement/popover)
  - : Liest und setzt den Popover-Zustand eines Elements über JavaScript (`"auto"`, `"hint"` oder `"manual"`) und kann zur Erkennung der Unterstützung dieser Funktion verwendet werden. Spiegelt den Wert des globalen HTML-Attributs [`popover`](/de/docs/Web/HTML/Reference/Global_attributes/popover) wider.
- [`HTMLElement.spellcheck`](/de/docs/Web/API/HTMLElement/spellcheck)
  - : Ein boolescher Wert, der den Hinweis zur [Rechtschreibprüfung](/de/docs/Web/HTML/Reference/Global_attributes/spellcheck) steuert. Er ist für alle HTML-Elemente verfügbar, wirkt sich jedoch nicht auf alle aus.
- [`HTMLElement.style`](/de/docs/Web/API/HTMLElement/style)
  - : Eine [`CSSStyleDeclaration`](/de/docs/Web/API/CSSStyleDeclaration), die die Deklarationen des [`style`](/de/docs/Web/HTML/Reference/Global_attributes/style)-Attributs des Elements repräsentiert.
- [`HTMLElement.tabIndex`](/de/docs/Web/API/HTMLElement/tabIndex)
  - : Ein `long`-Wert, der die Position des Elements in der Tabulatorreihenfolge repräsentiert.
- [`HTMLElement.title`](/de/docs/Web/API/HTMLElement/title)
  - : Eine Zeichenfolge mit dem Text, der in einem Popup-Fenster erscheint, wenn sich der Mauszeiger über dem Element befindet.
- [`HTMLElement.translate`](/de/docs/Web/API/HTMLElement/translate)
  - : Ein boolescher Wert, der angibt, ob das Element übersetzt werden soll.
- [`HTMLElement.virtualKeyboardPolicy`](/de/docs/Web/API/HTMLElement/virtualKeyboardPolicy) {{Experimental_Inline}}
  - : Eine Zeichenfolge, die das Verhalten der virtuellen Bildschirmtastatur auf Geräten wie Tablets, Mobiltelefonen oder anderen Geräten angibt, auf denen möglicherweise keine physische Tastatur verfügbar ist, wenn der Inhalt des Elements bearbeitbar ist (beispielsweise wenn es sich um ein {{htmlelement("input")}}- oder {{htmlelement("textarea")}}-Element oder um ein Element mit gesetztem [`contenteditable`](/de/docs/Web/HTML/Reference/Global_attributes/contenteditable)-Attribut handelt).
- [`HTMLElement.writingSuggestions`](/de/docs/Web/API/HTMLElement/writingSuggestions)
  - : Eine Zeichenfolge, die angibt, ob vom Browser bereitgestellte Schreibvorschläge im Bereich des Elements aktiviert sein sollen.

## Instanzmethoden

_Erbt außerdem Methoden von der übergeordneten Schnittstelle [`Element`](/de/docs/Web/API/Element)._

- [`HTMLElement.attachInternals()`](/de/docs/Web/API/HTMLElement/attachInternals)
  - : Gibt ein [`ElementInternals`](/de/docs/Web/API/ElementInternals)-Objekt zurück und ermöglicht es einem benutzerdefinierten Element, an HTML-Formularen teilzunehmen.
- [`HTMLElement.blur()`](/de/docs/Web/API/HTMLElement/blur)
  - : Entfernt den Tastaturfokus vom aktuell fokussierten Element.
- [`HTMLElement.click()`](/de/docs/Web/API/HTMLElement/click)
  - : Sendet ein Mausklickereignis an das Element.
- [`HTMLElement.focus()`](/de/docs/Web/API/HTMLElement/focus)
  - : Setzt den Tastaturfokus auf das Element.
- [`HTMLElement.hidePopover()`](/de/docs/Web/API/HTMLElement/hidePopover)
  - : Blendet ein Popover-Element aus, indem es aus der {{Glossary("top_layer", "obersten Ebene")}} entfernt und mit `display: none` formatiert wird.
- [`HTMLElement.showPopover()`](/de/docs/Web/API/HTMLElement/showPopover)
  - : Zeigt ein Popover-Element an, indem es der {{Glossary("top_layer", "obersten Ebene")}} hinzugefügt und `display: none;` aus seinen Stilen entfernt wird.
- [`HTMLElement.togglePopover()`](/de/docs/Web/API/HTMLElement/togglePopover)
  - : Schaltet ein Popover-Element zwischen dem ausgeblendeten und dem angezeigten Zustand um.

## Ereignisse

Verwenden Sie [`addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener), um auf diese Ereignisse zu reagieren, oder weisen Sie der `oneventname`-Eigenschaft dieser Schnittstelle einen Event-Listener zu.

_Erbt außerdem Ereignisse von der übergeordneten Schnittstelle [`Element`](/de/docs/Web/API/Element)._

- [`change`](/de/docs/Web/API/HTMLElement/change_event)
  - : Wird ausgelöst, wenn der `value` eines {{HTMLElement("input")}}-, {{HTMLElement("select")}}- oder {{HTMLElement("textarea")}}-Elements durch den Benutzer geändert und bestätigt wurde. Anders als das [`input`](/de/docs/Web/API/Element/input_event)-Ereignis wird das `change`-Ereignis nicht unbedingt bei jeder Änderung des `value` eines Elements ausgelöst.
- [`command`](/de/docs/Web/API/HTMLElement/command_event)
  - : Wird auf einem Element ausgelöst, das über einen [`button`](/de/docs/Web/API/HTMLButtonElement) mit gültigen Werten für [`commandForElement`](/de/docs/Web/API/HTMLButtonElement/commandForElement) und [`command`](/de/docs/Web/API/HTMLButtonElement/command) gesteuert wird, sobald mit der Schaltfläche interagiert wird (z. B. durch einen Klick).
- [`error`](/de/docs/Web/API/HTMLElement/error_event)
  - : Wird ausgelöst, wenn eine Ressource nicht geladen werden konnte oder nicht verwendet werden kann.
- [`load`](/de/docs/Web/API/HTMLElement/load_event)
  - : Wird für Elemente mit einer Ressource ausgelöst, wenn die Ressource erfolgreich geladen wurde.

### Drag-and-Drop-Ereignisse

- [`drag`](/de/docs/Web/API/HTMLElement/drag_event)
  - : Dieses Ereignis wird wiederholt ausgelöst, während ein Element oder eine Textauswahl gezogen wird. Die Häufigkeit hängt vom Browser, Betriebssystem und der Zeigerbewegung ab; verlassen Sie sich nicht auf ein festes Intervall.
- [`dragend`](/de/docs/Web/API/HTMLElement/dragend_event)
  - : Dieses Ereignis wird ausgelöst, wenn ein Ziehvorgang beendet wird (durch Loslassen einer Maustaste oder Drücken der Escape-Taste).
- [`dragenter`](/de/docs/Web/API/HTMLElement/dragenter_event)
  - : Dieses Ereignis wird ausgelöst, wenn ein gezogenes Element oder eine Textauswahl ein gültiges Ablageziel erreicht.
- [`dragleave`](/de/docs/Web/API/HTMLElement/dragleave_event)
  - : Dieses Ereignis wird ausgelöst, wenn ein gezogenes Element oder eine Textauswahl ein gültiges Ablageziel verlässt.
- [`dragover`](/de/docs/Web/API/HTMLElement/dragover_event)
  - : Dieses Ereignis wird wiederholt ausgelöst, während ein Element oder eine Textauswahl über ein potenzielles Ablageziel gezogen wird. Die Häufigkeit hängt vom Browser, Betriebssystem und der Zeigerbewegung ab; verlassen Sie sich nicht auf ein festes Intervall.
- [`dragstart`](/de/docs/Web/API/HTMLElement/dragstart_event)
  - : Dieses Ereignis wird ausgelöst, wenn der Benutzer beginnt, ein Element oder eine Textauswahl zu ziehen.
- [`drop`](/de/docs/Web/API/HTMLElement/drop_event)
  - : Dieses Ereignis wird ausgelöst, wenn ein Element oder eine Textauswahl auf einem gültigen Ablageziel abgelegt wird.

### Ereignisse von Interest-Invokern

- [`interest`](/de/docs/Web/API/HTMLElement/interest_event) {{experimental_inline}} {{non-standard_inline}}
  - : Wird auf dem Zielelement eines [Interest-Invokers](/de/docs/Web/API/Popover_API/Using_interest_invokers) ausgelöst, wenn Interesse signalisiert wird, sodass als Reaktion darauf Code ausgeführt werden kann.
- [`loseinterest`](/de/docs/Web/API/HTMLElement/loseinterest_event) {{experimental_inline}} {{non-standard_inline}}
  - : Wird auf dem Zielelement eines Interest-Invokers ausgelöst, wenn das Interesse endet, sodass als Reaktion darauf Code ausgeführt werden kann.

### Umschaltereignisse

- [`beforetoggle`](/de/docs/Web/API/HTMLElement/beforetoggle_event)
  - : Wird ausgelöst, wenn das Element ein [Popover](/de/docs/Web/API/Popover_API) oder ein {{htmlelement("dialog")}} ist, bevor es ausgeblendet oder angezeigt wird.
- [`toggle`](/de/docs/Web/API/HTMLElement/toggle_event)
  - : Wird ausgelöst, wenn das Element ein [Popover](/de/docs/Web/API/Popover_API), ein {{htmlelement("dialog")}}- oder ein {{htmlelement("details")}}-Element ist, unmittelbar nachdem es ausgeblendet oder angezeigt wurde.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Element`](/de/docs/Web/API/Element)
