---
title: Popover API
slug: Web/API/Popover_API
l10n:
  sourceCommit: 37eba6a9979b52d21f6874f11b72488916a5eff8
---

{{DefaultAPISidebar("Popover API")}}

Die **Popover API** bietet Entwicklern einen standardisierten, einheitlichen und flexiblen Mechanismus, um Popover-Inhalte über anderen Seiteninhalten anzuzeigen. Popover-Inhalte lassen sich entweder mit HTML-Attributen oder über JavaScript steuern.

## Konzepte und Verwendung

Ein weitverbreitetes Muster im Web besteht darin, Inhalte über anderen Inhalten anzuzeigen, um die Aufmerksamkeit der Benutzer auf wichtige Informationen oder erforderliche Aktionen zu lenken. Solche Inhalte werden unterschiedlich bezeichnet – etwa als Overlays, Popups, Popovers oder Dialoge. In dieser Dokumentation nennen wir sie Popovers. Grundsätzlich können sie sein:

- **modal**: Während ein Popover angezeigt wird, ist der Rest der Seite nicht interaktiv, bis eine Aktion im Popover ausgeführt wurde, beispielsweise eine wichtige Entscheidung getroffen wurde.
- **nicht modal**: Der Rest der Seite bleibt interaktiv, während das Popover angezeigt wird.

Popovers, die mit der Popover API erstellt werden, sind immer nicht modal. Wenn Sie ein modales Popover erstellen möchten, verwenden Sie ein {{htmlelement("dialog")}}-Element. Die beiden Ansätze überschneiden sich erheblich: Beispielsweise möchten Sie vielleicht ein dauerhaft angezeigtes Popover erstellen, es aber mit HTML steuern. Sie können ein `<dialog>`-Element zu einem Popover machen (`<dialog popover>` ist zulässig), wenn Sie die Popover-Steuerung mit der Semantik eines Dialogs kombinieren möchten.

Typische Anwendungsfälle für die Popover API sind interaktive Elemente wie Aktionsmenüs, benutzerdefinierte „Toast“-Benachrichtigungen, Vorschläge für Formularelemente, Auswahlelemente für Inhalte oder erklärende Benutzeroberflächen.

Sie können Popovers auf verschiedene Arten erstellen:

- Mit neuen HTML-Attributen. Ein einfaches Popover mit einer Schaltfläche zum Ein- und Ausblenden lässt sich mit folgendem Code erstellen:

  ```html
  <button popovertarget="mypopover">Toggle the popover</button>
  <div id="mypopover" popover>Popover content</div>
  ```

- Über eine JavaScript-API. Beispielsweise können Sie mit [`HTMLElement.togglePopover()`](/de/docs/Web/API/HTMLElement/togglePopover) ein Popover abwechselnd ein- und ausblenden.

Die Popover API stellt außerdem Events bereit, mit denen Sie auf das Ein- und Ausblenden eines Popovers reagieren können, sowie CSS-Funktionen zur Gestaltung von Popovers. Eine ausführliche Beschreibung finden Sie unter [Verwendung der Popover API](/de/docs/Web/API/Popover_API/Using).

Im Hinblick auf die Barrierefreiheit sorgt die Verknüpfung einer Schaltfläche mit einem Popover über `popovertarget` automatisch für die richtige Reihenfolge beim Tastaturfokus, macht den ein- oder ausgeklappten Zustand zugänglich und verknüpft bei Bedarf das auslösende Element mit dem geöffneten Popover. `popover` selbst weist jedoch keine Widget-Rolle zu. Autoren müssen daher für den Inhalt des Popovers weiterhin ein geeignetes semantisches HTML-Element oder eine passende ARIA-Rolle wählen. Einzelheiten finden Sie unter [Barrierefreiheitsfunktionen von Popovers](/de/docs/Web/API/Popover_API/Using#popover_accessibility_features).

Eine verwandte Funktion – **interest invokers** – ermöglicht es, Popovers bei Hover oder Fokus ohne JavaScript anzuzeigen. Weitere Informationen finden Sie unter [Verwendung von interest invokers](/de/docs/Web/API/Popover_API/Using_interest_invokers).

## HTML-Attribute

- [`interestfor`](/de/docs/Web/HTML/Reference/Elements/button#interestfor) {{experimental_inline}}
  - : Definiert ein HTML-Element vom Typ {{htmlelement("a")}}, {{htmlelement("button")}} oder {{htmlelement("area")}} beziehungsweise ein SVG-Element vom Typ [`<a>`](/de/docs/Web/SVG/Reference/Element/a) als interest invoker. Sein Wert ist die `id` des Zielelements, auf das sich das bekundete oder verlorene Interesse am auslösenden Element auswirkt – normalerweise durch Ein- oder Ausblenden.
- [`popover`](/de/docs/Web/HTML/Reference/Global_attributes/popover)
  - : Ein globales Attribut, das ein Element zu einem Popover-Element macht. Als Wert nimmt es einen Popover-Zustand (`"auto"`, `"hint"` oder `"manual"`) an.
- [`popovertarget`](/de/docs/Web/HTML/Reference/Elements/button#popovertarget)
  - : Macht ein {{htmlelement("button")}}- oder {{htmlelement("input")}}-Element zu einer Schaltfläche zur Steuerung eines Popovers. Als Wert nimmt es die ID des zu steuernden Popover-Elements an.
- [`popovertargetaction`](/de/docs/Web/HTML/Reference/Elements/button#popovertargetaction)
  - : Gibt die Aktion (`"hide"`, `"show"` oder `"toggle"`) an, die ein steuerndes {{htmlelement("button")}}- oder {{htmlelement("input")}}-Element am zugehörigen Popover-Element ausführt.

## CSS-Funktionen

- {{cssxref("::backdrop")}}
  - : Das Pseudoelement `::backdrop` ist ein bildschirmfüllendes Element direkt hinter Popover-Elementen. Damit können Sie bei Bedarf Effekte auf den Seiteninhalt hinter den Popovers anwenden, beispielsweise ihn unscharf darstellen.
- {{cssxref("interest-delay")}}, {{cssxref("interest-delay-start")}} und {{cssxref("interest-delay-end")}} {{experimental_inline}}
  - : Mit der Kurzschreibweise `interest-delay` und den zugehörigen Einzel-Eigenschaften `interest-delay-start` und `interest-delay-end` können Sie eine Verzögerung zwischen dem Bekunden oder Verlieren von Interesse und der Reaktion des Browsers darauf festlegen.
- {{cssxref(":interest-source")}} und {{cssxref(":interest-target")}}
  - : Mit diesen Selektoren können Sie den interest invoker beziehungsweise sein zugehöriges Zielelement gestalten, jedoch nur, während Interesse bekundet wird.
- {{cssxref(":popover-open")}}
  - : Die Pseudoklasse `:popover-open` trifft nur auf ein Popover-Element zu, während es angezeigt wird. Sie können sie verwenden, um angezeigte Popover-Elemente zu gestalten.

## Schnittstellen

- [`InterestEvent`](/de/docs/Web/API/InterestEvent) {{experimental_inline}}
  - : Das Event-Objekt für die Events [`interest`](/de/docs/Web/API/HTMLElement/interest_event) und [`loseinterest`](/de/docs/Web/API/HTMLElement/loseinterest_event). Es enthält eine `source`-Eigenschaft mit einer Referenz auf das zugehörige interest-invoker-Element.
- [`ToggleEvent`](/de/docs/Web/API/ToggleEvent)
  - : Repräsentiert ein Event, das ausgelöst wird, wenn ein Popover-Element ein- oder ausgeblendet wird. Es ist das Event-Objekt für die Events [`beforetoggle`](/de/docs/Web/API/HTMLElement/beforetoggle_event) und [`toggle`](/de/docs/Web/API/HTMLElement/toggle_event), die bei einer Zustandsänderung eines Popovers ausgelöst werden.

## Erweiterungen anderer Schnittstellen

### Instanzmethoden

- [`HTMLElement.hidePopover()`](/de/docs/Web/API/HTMLElement/hidePopover)
  - : Blendet ein Popover-Element aus, indem es aus der obersten Ebene entfernt und mit `display: none` gestaltet wird.
- [`HTMLElement.showPopover()`](/de/docs/Web/API/HTMLElement/showPopover)
  - : Zeigt ein Popover-Element an, indem es der obersten Ebene hinzugefügt wird.
- [`HTMLElement.togglePopover()`](/de/docs/Web/API/HTMLElement/togglePopover)
  - : Schaltet ein Popover-Element zwischen dem angezeigten und dem ausgeblendeten Zustand um.

### Instanzeigenschaften

- [`interestForElement`](/de/docs/Web/API/HTMLButtonElement/interestForElement) {{experimental_inline}}
  - : Ruft eine Referenz auf das Zielelement eines interest invokers ab oder legt sie fest. Wenn ein HTML- oder SVG-interest-invoker über sein Attribut `interestfor` auf ein Zielelement verweist, wird dieses Element über die Eigenschaft `interestForElement` des entsprechenden DOM-Objekts referenziert. Verfügbar auf den Schnittstellen [`HTMLButtonElement`](/de/docs/Web/API/HTMLButtonElement), [`HTMLAnchorElement`](/de/docs/Web/API/HTMLAnchorElement), [`HTMLAreaElement`](/de/docs/Web/API/HTMLAreaElement) und [`SVGAElement`](/de/docs/Web/API/SVGAElement).
- [`HTMLElement.popover`](/de/docs/Web/API/HTMLElement/popover)
  - : Ruft den Popover-Zustand eines Elements über JavaScript ab oder legt ihn fest (`"auto"`, `"hint"` oder `"manual"`). Die Eigenschaft kann auch zur Funktionserkennung verwendet werden. Sie spiegelt den Wert des globalen HTML-Attributs [`popover`](/de/docs/Web/HTML/Reference/Global_attributes/popover) wider.
- [`HTMLButtonElement.popoverTargetElement`](/de/docs/Web/API/HTMLButtonElement/popoverTargetElement) und [`HTMLInputElement.popoverTargetElement`](/de/docs/Web/API/HTMLInputElement/popoverTargetElement)
  - : Ruft das Popover-Element ab, das von der Schaltfläche gesteuert wird, oder legt es fest. Dies ist die JavaScript-Entsprechung des HTML-Attributs [`popovertarget`](/de/docs/Web/HTML/Reference/Elements/button#popovertarget).
- [`HTMLButtonElement.popoverTargetAction`](/de/docs/Web/API/HTMLButtonElement/popoverTargetAction) und [`HTMLInputElement.popoverTargetAction`](/de/docs/Web/API/HTMLInputElement/popoverTargetAction)
  - : Ruft die Aktion (`"hide"`, `"show"` oder `"toggle"`) ab, die die Schaltfläche am gesteuerten Popover-Element ausführt, oder legt sie fest. Die Eigenschaft spiegelt den Wert des HTML-Attributs [`popovertargetaction`](/de/docs/Web/HTML/Reference/Elements/button#popovertargetaction) wider.

### Events

- [`beforetoggle`](/de/docs/Web/API/HTMLElement/beforetoggle_event)-Event
  - : Wird unmittelbar vor dem Ein- oder Ausblenden eines Popover-Elements ausgelöst.
    Es kann verwendet werden, um das Öffnen eines Popovers zu verhindern oder andere Elemente zu aktualisieren, die auf den Zustand des Popovers reagieren müssen.
- [`toggle`](/de/docs/Web/API/HTMLElement/toggle_event)-Event
  - : Wird unmittelbar nach dem Ein- oder Ausblenden eines Popover-Elements ausgelöst.
- [`interest`](/de/docs/Web/API/HTMLElement/interest_event) {{experimental_inline}}
  - : Wird auf dem Zielelement eines interest invokers ausgelöst, wenn Interesse bekundet wird. So kann als Reaktion darauf Code ausgeführt werden.
- [`loseinterest`](/de/docs/Web/API/HTMLElement/loseinterest_event) {{experimental_inline}}
  - : Wird auf dem Zielelement eines interest invokers ausgelöst, wenn das Interesse verloren geht. So kann als Reaktion darauf Code ausgeführt werden.

## Beispiele

- Sehen Sie sich unsere Sammlung von [Beispielen zur Popover API](https://mdn.github.io/dom-examples/popover-api/) an.
- Sehen Sie sich unsere Sammlung von [Beispielen zu interest invokers](https://mdn.github.io/dom-examples/interest-invokers/) an.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Globales HTML-Attribut [`popover`](/de/docs/Web/HTML/Reference/Global_attributes/popover)
- HTML-Attribut [`popovertarget`](/de/docs/Web/HTML/Reference/Elements/button#popovertarget)
- HTML-Attribut [`popovertargetaction`](/de/docs/Web/HTML/Reference/Elements/button#popovertargetaction)
- CSS-Pseudoelement {{cssxref("::backdrop")}}
- CSS-Pseudoklasse {{cssxref(":popover-open")}}
