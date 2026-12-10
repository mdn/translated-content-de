---
title: Verwendung der Popover API
slug: Web/API/Popover_API/Using
l10n:
  sourceCommit: 37eba6a9979b52d21f6874f11b72488916a5eff8
---

{{DefaultAPISidebar("Popover API")}}

Die **Popover API** bietet Entwicklern einen standardisierten, einheitlichen und flexiblen Mechanismus, um Popover-Inhalte über anderen Seiteninhalten anzuzeigen. Popover-Inhalte lassen sich entweder deklarativ über HTML-Attribute oder mit JavaScript steuern. Dieser Artikel erklärt ausführlich, wie Sie alle Funktionen der API verwenden.

## Deklarative Popover erstellen

In der einfachsten Form erstellen Sie ein Popover, indem Sie dem Element, das den Popover-Inhalt enthalten soll, das Attribut [`popover`](/de/docs/Web/HTML/Reference/Global_attributes/popover) hinzufügen. Außerdem wird eine `id` benötigt, um das Popover seinen Steuerelementen zuzuordnen.

```html
<div id="mypopover" popover>Popover content</div>
```

> [!NOTE]
> Das Attribut `popover` ohne Wert zu setzen, ist gleichbedeutend mit `popover="auto"`.

Durch dieses Attribut ist das Element beim Laden der Seite ausgeblendet, da für es {{cssxref("display", "display: none")}} gesetzt wird. Um das Popover ein- und auszublenden, benötigen Sie mindestens einen Steuerbutton, auch **Invoker** des Popovers genannt. Sie können ein {{htmlelement("button")}}-Element (oder ein {{htmlelement("input")}}-Element mit `type="button"`) als Steuerbutton festlegen, indem Sie ihm das Attribut [`popovertarget`](/de/docs/Web/HTML/Reference/Elements/button#popovertarget) zuweisen. Dessen Wert muss die ID des zu steuernden Popovers sein:

```html
<button popovertarget="mypopover">Toggle the popover</button>
<div id="mypopover" popover>Popover content</div>
```

Standardmäßig fungiert der Button als Umschaltbutton: Bei wiederholtem Betätigen wird das Popover abwechselnd ein- und ausgeblendet.

Wenn Sie dieses Verhalten ändern möchten, können Sie das Attribut [`popovertargetaction`](/de/docs/Web/HTML/Reference/Elements/button#popovertargetaction) verwenden. Es akzeptiert die Werte `"hide"`, `"show"` oder `"toggle"`. Separate Buttons zum Ein- und Ausblenden könnten Sie beispielsweise so erstellen:

```html
<button popovertarget="mypopover" popovertargetaction="show">
  Show popover
</button>
<button popovertarget="mypopover" popovertargetaction="hide">
  Hide popover
</button>
<div id="mypopover" popover>Popover content</div>
```

Wie das vorherige Codebeispiel dargestellt wird, sehen Sie in unserem [einfachen Beispiel für ein deklaratives Popover](https://mdn.github.io/dom-examples/popover-api/basic-declarative/) ([Quellcode](https://github.com/mdn/dom-examples/tree/main/popover-api/basic-declarative)).

> [!NOTE]
> Wird das Attribut `popovertargetaction` weggelassen, führt ein Steuerbutton standardmäßig die Aktion `"toggle"` aus.

Wenn ein Popover angezeigt wird, entfällt für es `display: none`, und es wird in den {{Glossary("top_layer", "Top Layer")}} verschoben. Dadurch liegt es über allen anderen Seiteninhalten.

### `command` und `commandfor`

Die Attribute [`commandfor`](/de/docs/Web/HTML/Reference/Elements/button#commandfor) und [`command`](/de/docs/Web/HTML/Reference/Elements/button#command) bieten eine sehr ähnliche Funktionalität wie `popovertarget` und `popovertargetaction`. Ihr allgemeineres Konzept unterstützt jedoch neben Popover-Befehlen auch andere Funktionen, darunter benutzerdefinierte Befehle.

Das vorherige Codebeispiel ließe sich so umschreiben:

```html live-sample___command-commandfor
<button commandfor="mypopover" command="show-popover">Show popover</button>
<button commandfor="mypopover" command="hide-popover">Hide popover</button>
<div id="mypopover" popover>Popover content</div>
```

{{EmbedLiveSample("command-commandfor", "100%", "100")}}

## Der Zustand auto und das Schließen durch Klicken außerhalb

Wenn für ein Popover-Element wie oben `popover` oder `popover="auto"` gesetzt ist, befindet es sich im **Zustand auto**. Für diesen Zustand sind insbesondere folgende Verhaltensweisen wichtig:

- Das Popover lässt sich durch Klicken außerhalb schließen („Light Dismiss“).
- Das Popover kann auch über browserspezifische Mechanismen geschlossen werden, etwa durch Drücken der <kbd>Esc</kbd>-Taste.
- In der Regel kann jeweils nur ein `auto`-Popover angezeigt werden. Wird ein zweites eingeblendet, während bereits eines angezeigt wird, wird das erste ausgeblendet. Eine Ausnahme bilden verschachtelte auto-Popover. Weitere Informationen finden Sie unter [Verschachtelte Popover](#verschachtelte_popover).

> [!NOTE]
> `popover="auto"`-Popover werden auch geschlossen, wenn [`HTMLDialogElement.showModal()`](/de/docs/Web/API/HTMLDialogElement/showModal) oder [`Element.requestFullscreen()`](/de/docs/Web/API/Element/requestFullscreen) für andere Elemente im Dokument erfolgreich aufgerufen wird. Beachten Sie jedoch, dass ein Aufruf dieser Methoden für ein bereits angezeigtes Popover fehlschlägt, da diese Verhaltensweisen für ein bereits angezeigtes Popover nicht sinnvoll sind. Für ein Element mit dem Attribut `popover`, das gerade nicht angezeigt wird, können Sie die Methoden dagegen aufrufen.

Der Zustand auto ist nützlich, wenn jeweils nur ein Popover angezeigt werden soll. Vielleicht möchten Sie mehrere erklärende Meldungen in der Benutzeroberfläche anzeigen, ohne dass die Ansicht überladen und unübersichtlich wird. Oder Sie zeigen Statusmeldungen an, bei denen ein neuer Status den vorherigen ersetzt.

Das beschriebene Verhalten können Sie in unserem [Beispiel mit mehreren auto-Popovern](https://mdn.github.io/dom-examples/popover-api/multiple-auto/) ausprobieren ([Quellcode](https://github.com/mdn/dom-examples/tree/main/popover-api/multiple-auto)). Schließen Sie die Popover nach dem Einblenden durch Klicken außerhalb und beobachten Sie, was geschieht, wenn Sie beide gleichzeitig anzeigen möchten.

## Barrierefreiheitsfunktionen für Popover

Wenn über das Attribut `popovertarget` eine Beziehung zwischen einem Popover und seinem Steuerelement (Invoker) hergestellt wird, passt der Browser das Verhalten der Tastaturnavigation und assistiver Technologien (AT) automatisch entsprechend den [HTML Accessibility API Mappings (HTML-AAM)](https://w3c.github.io/html-aam/#att-popovertarget) an:

- Reihenfolge des Tastaturfokus
  - : Wenn das Popover angezeigt wird, wird die Reihenfolge der Tastaturfokussierung so angepasst, dass das Popover als Nächstes an der Reihe ist. Wird beispielsweise ein Button gedrückt, um ein Popover anzuzeigen, folgen dessen fokussierbare Elemente in der Tab-Reihenfolge und können mit der <kbd>Tab</kbd>-Taste fokussiert werden. Wird das Popover dagegen über die Tastatur geschlossen – üblicherweise mit der <kbd>Esc</kbd>-Taste –, kehrt der Fokus zum Invoker zurück. Es empfiehlt sich weiterhin, das Popover im DOM unmittelbar hinter seinem Invoker zu platzieren, damit die Lesereihenfolge von Screenreadern mit der Fokusreihenfolge übereinstimmt.
- Aufgeklappter Zustand
  - : Der Invoker stellt einen aufgeklappten oder eingeklappten Zustand bereit (entsprechend [`aria-expanded`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-expanded)), der angibt, ob das zugehörige Popover gerade angezeigt oder ausgeblendet ist.
- Detailbeziehung
  - : Wenn das Popover geöffnet ist, stellt der Browser eine Detailbeziehung (entsprechend [`aria-details`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-details)) vom Invoker zum Popover bereit. Das gilt _nicht_, wenn das Popover im Barrierefreiheitsbaum bereits unmittelbar auf den Invoker folgt, der Invoker `popovertargetaction="hide"` hat oder der Invoker ein Nachfahre eines `auto`-Popovers ist, auf das er verweist.
- Kein automatisches `aria-controls` oder `aria-haspopup`
  - : Das Attribut `popovertarget` setzt weder [`aria-controls`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-controls) noch [`aria-haspopup`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-haspopup) implizit. Sie müssen `aria-controls` nicht hinzufügen. `aria-haspopup` sollten Sie nur hinzufügen, wenn Sie ein Widget-Muster erstellen, dessen Rolle dies erwartet, beispielsweise ein Menü oder eine Listbox.
- Semantik des Popover-Elements
  - : Das Attribut `popover` verleiht einem Element keine Widget-Rolle. Zudem gibt es für die Zustände `"auto"`, `"hint"` und `"manual"` keine unterschiedlichen Barrierefreiheitszuordnungen. Wird `popover` für ein generisches Element wie {{htmlelement("div")}} oder {{htmlelement("span")}} gesetzt, wird dessen Rolle auf [`group`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/group_role) abgebildet ([HTML-AAM `popover`](https://w3c.github.io/html-aam/#att-popover)). Für eine passende Semantik sind die Autoren weiterhin selbst verantwortlich: Wählen Sie bei Bedarf ein semantisches HTML-Element wie {{htmlelement("dialog")}} oder {{htmlelement("output")}} oder fügen Sie eine ausdrückliche ARIA-`role` wie `menu` oder `tooltip` hinzu.

Eine solche Beziehung zwischen Popover und Steuerelement erzeugt außerdem eine implizite Ankerreferenz zwischen beiden. Weitere Informationen finden Sie unter [Popover mit Ankern positionieren](#popover_mit_ankern_positionieren).

## Weitere Möglichkeiten, eine Beziehung zwischen Popover und Invoker herzustellen

Neben dem Attribut `popovertarget` können Sie die Beziehung zwischen einem Popover und seinem Invoker auch anders herstellen:

- Über die Option `source` der Methoden [`HTMLElement.showPopover()`](/de/docs/Web/API/HTMLElement/showPopover) oder [`HTMLElement.togglePopover()`](/de/docs/Web/API/HTMLElement/togglePopover). Beachten Sie, dass dabei nur die Reihenfolge der Fokussierung geändert wird, nicht aber die implizite ARIA-Beziehung. Der Grund dafür ist, dass `source` auf beliebige Elemente gesetzt werden kann, nicht nur auf `<button>`-Elemente. Daher lässt sich nicht gewährleisten, dass eine solche Beziehung sinnvoll wäre.
- Zwischen einem {{htmlelement("select")}}-Element und seinem Dropdown-Picker, wenn über den Wert `base-select` der Eigenschaft {{cssxref("appearance")}} die Funktionalität eines [anpassbaren select-Elements](/de/docs/Learn_web_development/Extensions/Forms/Customizable_select) aktiviert wird. In diesem Fall entsteht zwischen beiden eine implizite Beziehung zwischen Popover und Invoker.

## Den Popover-Zustand manual verwenden

Eine Alternative zum Zustand auto ist der **Zustand manual**. Sie aktivieren ihn, indem Sie für Ihr Popover-Element `popover="manual"` setzen:

```html
<div id="mypopover" popover="manual">Popover content</div>
```

In diesem Zustand gilt:

- Das Popover lässt sich nicht durch Klicken außerhalb schließen. Deklarative Buttons zum Einblenden, Ausblenden und Umschalten funktionieren jedoch weiterhin wie zuvor beschrieben.
- Mehrere voneinander unabhängige Popover können gleichzeitig angezeigt werden.

Dieses Verhalten können Sie in unserem [Beispiel mit mehreren manual-Popovern](https://mdn.github.io/dom-examples/popover-api/multiple-manual/) ausprobieren ([Quellcode](https://github.com/mdn/dom-examples/tree/main/popover-api/multiple-manual)).

## Die Ereignisse `beforetoggle` und `toggle`

Mit den Ereignissen [`beforetoggle`](/de/docs/Web/API/HTMLElement/beforetoggle_event) und [`toggle`](/de/docs/Web/API/HTMLElement/toggle_event) können Sie darauf reagieren, dass ein Popover ein- oder ausgeblendet wird:

- `beforetoggle` wird unmittelbar vor dem Ein- oder Ausblenden eines Popovers ausgelöst. Sie können damit beispielsweise das Ein- oder Ausblenden verhindern (mit [`Event.preventDefault()`](/de/docs/Web/API/Event/preventDefault)), einem Popover Klassen für eine Animation hinzufügen oder den Zustand eines Popovers nach seiner Verwendung bereinigen.
- `toggle` wird unmittelbar nach dem Ein- oder Ausblenden eines Popovers ausgelöst. Üblicherweise wird es verwendet, um weiteren Code auszuführen, wenn sich der Anzeigezustand eines Popovers ändert.

Beide Ereignisse besitzen ein Ereignisobjekt vom Typ [`ToggleEvent`](/de/docs/Web/API/ToggleEvent). Zusätzlich zu den vom Standardobjekt [`Event`](/de/docs/Web/API/Event) geerbten Eigenschaften bietet es Folgendes:

- Die Eigenschaften [`oldState`](/de/docs/Web/API/ToggleEvent/oldState) und [`newState`](/de/docs/Web/API/ToggleEvent/newState) geben an, von welchem Zustand in welchen Zustand das Popover gerade gewechselt hat. So können Sie gezielt auf das Öffnen oder Schließen reagieren.
- Die Eigenschaft [`source`](/de/docs/Web/API/ToggleEvent/source) enthält eine Referenz auf das HTML-Steuerelement, das die Zustandsänderung ausgelöst hat. Damit können Sie je nach auslösendem Steuerelement unterschiedlichen Code ausführen.

Eine typische Verwendung könnte so aussehen:

```js
const popover = document.getElementById("mypopover");

popover.addEventListener("toggle", (e) => {
  console.log(e.newState);
});
```

Beachten Sie, dass Sie [`showPopover()`](/de/docs/Web/API/HTMLElement/showPopover), [`hidePopover()`](/de/docs/Web/API/HTMLElement/hidePopover) oder [`togglePopover()`](/de/docs/Web/API/HTMLElement/togglePopover) nicht innerhalb eines `beforetoggle`-Event-Listeners aufrufen dürfen, während ein anderes Popover gerade ein- oder ausgeblendet wird. Ein solcher Aufruf löst eine `InvalidStateError`-`DOMException` aus.

Weitere Informationen und Beispiele finden Sie unter den zuvor verlinkten Referenzen.

## Popover mit JavaScript anzeigen

Sie können Popover auch über eine JavaScript-API steuern.

Mit der Eigenschaft [`HTMLElement.popover`](/de/docs/Web/API/HTMLElement/popover) können Sie das Attribut [`popover`](/de/docs/Web/HTML/Reference/Global_attributes/popover) auslesen oder setzen. Damit lässt sich ein Popover per JavaScript erstellen; die Eigenschaft eignet sich auch zur Erkennung der Unterstützung einer Funktion. Zum Beispiel:

```js
function supportsPopover() {
  return Object.hasOwn(HTMLElement.prototype, "popover");
}
```

Entsprechend gilt:

- [`HTMLButtonElement.popoverTargetElement`](/de/docs/Web/API/HTMLButtonElement/popoverTargetElement) und [`HTMLInputElement.popoverTargetElement`](/de/docs/Web/API/HTMLInputElement/popoverTargetElement) entsprechen dem Attribut [`popovertarget`](/de/docs/Web/HTML/Reference/Elements/button#popovertarget). Damit können Sie die Steuerbuttons eines Popovers festlegen. Als Eigenschaftswert wird allerdings eine Referenz auf das zu steuernde Popover-Element im DOM verwendet.
- [`HTMLButtonElement.popoverTargetAction`](/de/docs/Web/API/HTMLButtonElement/popoverTargetAction) und [`HTMLInputElement.popoverTargetAction`](/de/docs/Web/API/HTMLInputElement/popoverTargetAction) entsprechen dem globalen HTML-Attribut [`popovertargetaction`](/de/docs/Web/HTML/Reference/Elements/button#popovertargetaction). Damit können Sie die Aktion festlegen, die ein Steuerbutton ausführt.

Mit diesen drei Eigenschaften können Sie ein Popover und seinen Steuerbutton programmgesteuert einrichten:

```js
const popover = document.getElementById("mypopover");
const toggleBtn = document.getElementById("toggleBtn");

const popoverSupported = supportsPopover();

if (popoverSupported) {
  popover.popover = "auto";
  toggleBtn.popoverTargetElement = popover;
  toggleBtn.popoverTargetAction = "toggle";
} else {
  toggleBtn.style.display = "none";
}
```

Zum Ein- und Ausblenden stehen Ihnen außerdem mehrere Methoden zur Verfügung:

- [`HTMLElement.showPopover()`](/de/docs/Web/API/HTMLElement/showPopover) zum Einblenden eines Popovers.
- [`HTMLElement.hidePopover()`](/de/docs/Web/API/HTMLElement/hidePopover) zum Ausblenden eines Popovers.
- [`HTMLElement.togglePopover()`](/de/docs/Web/API/HTMLElement/togglePopover) zum Umschalten des Anzeigezustands eines Popovers.

Beispielsweise möchten Sie vielleicht ermöglichen, ein Hilfe-Popover durch Klicken auf einen Button oder durch Drücken einer bestimmten Taste ein- und auszublenden. Die Bedienung per Button lässt sich deklarativ oder, wie oben gezeigt, mit JavaScript umsetzen.

Für die Bedienung per Tastatur könnten Sie einen Event-Handler erstellen, der zwei verschiedene Tasten verarbeitet: eine zum Öffnen und eine zum Schließen des Popovers.

```js
document.addEventListener("keydown", (event) => {
  if (event.key === "h") {
    if (popover.matches(":popover-open")) {
      popover.hidePopover();
    }
  }

  if (event.key === "s") {
    if (!popover.matches(":popover-open")) {
      popover.showPopover();
    }
  }
});
```

Dieses Beispiel verwendet [`Element.matches()`](/de/docs/Web/API/Element/matches), um programmgesteuert zu prüfen, ob ein Popover gerade angezeigt wird. Die Pseudoklasse {{cssxref(":popover-open")}} trifft nur auf aktuell angezeigte Popover zu. Diese Prüfung ist wichtig, damit keine Fehler auftreten, wenn Sie versuchen, ein bereits angezeigtes Popover einzublenden oder ein bereits ausgeblendetes Popover auszublenden.

Alternativ können Sie eine einzige Taste zum Ein- _und_ Ausblenden des Popovers verwenden:

```js
document.addEventListener("keydown", (event) => {
  if (event.key === "h") {
    popover.togglePopover();
  }
});
```

In unserem [Beispiel einer einblendbaren Hilfe-Benutzeroberfläche](https://mdn.github.io/dom-examples/popover-api/toggle-help-ui/) sehen Sie die JavaScript-Eigenschaften für Popover, die Erkennung der Funktionsunterstützung und die Methode `togglePopover()` in Aktion ([Quellcode](https://github.com/mdn/dom-examples/tree/main/popover-api/toggle-help-ui)).

## Verschachtelte Popover

Von der Regel, dass nicht mehrere auto-Popover gleichzeitig angezeigt werden können, gibt es eine Ausnahme: ineinander verschachtelte Popover. Aufgrund ihrer Beziehung zueinander dürfen in diesem Fall mehrere Popover gleichzeitig geöffnet sein. Dieses Muster ermöglicht beispielsweise verschachtelte Popover-Menüs.

Verschachtelte Popover lassen sich auf drei Arten erstellen:

1. Als direkte Nachfahren im DOM:

   ```html
   <div popover>
     Parent
     <div popover>Child</div>
   </div>
   ```

2. Über auslösende Steuerelemente:

   ```html
   <div popover>
     Parent
     <button popovertarget="foo">Click me</button>
   </div>

   <div popover id="foo">Child</div>
   ```

3. Über das Attribut `anchor`:

   ```html
   <div popover id="foo">Parent</div>

   <div popover anchor="foo">Child</div>
   ```

> [!NOTE]
> Ein `auto`-Popover kann im `auto`-[Popover-Stack](#popover_openclose_interaction_rules) kein `hint`-Popover als übergeordnetes Element haben. Es kann jedoch `auto`- oder `hint`-Popover enthalten.
> Ist ein `auto`-Popover strukturell in einem `hint`-Popover verschachtelt – beispielsweise als dessen Nachfahre im DOM oder weil sein Invoker innerhalb des `hint`-Popovers liegt –, stuft der Browser den wirksamen Typ des `auto`-Popovers automatisch auf `hint` herab und behandelt es entsprechend.

Ein Beispiel finden Sie in unserem [verschachtelten Popover-Menü](https://mdn.github.io/dom-examples/popover-api/nested-popovers/) ([Quellcode](https://github.com/mdn/dom-examples/tree/main/popover-api/nested-popovers)). Dort werden einige Event-Handler verwendet, um das Unter-Popover bei der Bedienung mit Maus und Tastatur passend ein- und auszublenden. Außerdem werden beide Menüs ausgeblendet, sobald in einem der Menüs eine Option ausgewählt wird. Je nachdem, wie Sie neue Inhalte in einer Single-Page-Anwendung (SPA) oder einer mehrseitigen Website laden, benötigen Sie möglicherweise nicht alle diese Handler. Im Beispiel sind sie zur Veranschaulichung enthalten.

### Untermenüs mit `popover="auto"` erstellen

Die aufklappbaren Untermenüs werden deklarativ als `auto`-Popover erstellt.

Zunächst die Steuerbuttons:

```html
<section id="button-bar">
  <button popovertarget="submenu-1" popovertargetaction="toggle" id="menu-1">
    Menu A
  </button>

  <button popovertarget="submenu-2" popovertargetaction="toggle" id="menu-2">
    Menu B
  </button>

  <button popovertarget="submenu-3" popovertargetaction="toggle" id="menu-3">
    Menu C
  </button>
</section>
```

Und nun die Popover selbst:

```html
<div id="submenu-1" popover="auto">
  <button>Option A</button><br /><button>Option B</button>
</div>
<div id="submenu-2" popover="auto">
  <button>Option A</button><br /><button>Option B</button>
</div>
<div id="submenu-3" popover="auto">
  <button>Option A</button><br /><button>Option B</button>
</div>
```

## Den Popover-Zustand „hint“ verwenden

Sie können noch eine dritte Art von Popover erstellen: **hint-Popover**. Dazu setzen Sie für das Popover-Element `popover="hint"`.
Sie lassen sich durch Klicken außerhalb schließen und reagieren auf Anfragen zum Schließen.

Wenn `hint`-Popover angezeigt werden, schließen sie keine `auto`-Popover. Sie schließen jedoch andere `hint`-Popover, sofern diese im [hint-Stack](#popover_openclose_interaction_rules) keine übergeordneten Popover sind.
Umgekehrt wirkt sich das Schließen eines `auto`-Popovers durch Drücken von <kbd>Esc</kbd> oder durch Klicken außerhalb nicht auf `hint`-Popover aus, es sei denn, diese sind Nachfahren des geschlossenen auto-Popovers.

Das ist beispielsweise nützlich, wenn Buttons in einer Werkzeugleiste beim Drücken UI-Popover anzeigen sollen, beim Darüberfahren mit der Maus aber zusätzlich Tooltips erscheinen sollen, ohne die UI-Popover zu schließen.

`hint`-Popover werden häufig durch JavaScript-Ereignisse ein- und ausgeblendet, die nicht auf einem Klick beruhen, etwa [`mouseover`](/de/docs/Web/API/Element/mouseover_event)/[`mouseout`](/de/docs/Web/API/Element/mouseout_event) und [`focus`](/de/docs/Web/API/Element/focus_event)/[`blur`](/de/docs/Web/API/Element/blur_event).
Sie könnten ein `hint`-Popover auch durch Klicken auf einen Button öffnen. Der Klick würde jedoch alle `auto`-Popover schließen, außerhalb derer sich der Button befindet – was wahrscheinlich nicht beabsichtigt ist.

Ein Beispiel, das sich genau wie beschrieben verhält, finden Sie in unserer [Demo für hint-Popover](https://mdn.github.io/dom-examples/popover-api/popover-hint/) ([Quellcode](https://github.com/mdn/dom-examples/tree/main/popover-api/popover-hint)). Die Demo enthält eine Button-Leiste. Beim Drücken öffnen die Buttons `auto`-Popover mit Untermenüs, in denen weitere Optionen ausgewählt werden können. Beim Darüberfahren mit der Maus oder beim Fokussieren zeigen die Buttons zusätzlich Tooltips (`hint`-Popover) an, die ihre jeweilige Funktion erklären. Ein bereits angezeigtes Untermenü bleibt dabei geöffnet.

In den folgenden Abschnitten gehen wir die wichtigsten Teile des Codes durch.

> [!NOTE]
> Sie _können_ `hint`-Popover zusammen mit `manual`-Popovern verwenden, auch wenn es dafür kaum einen Grund gibt. `hint`-Popover wurden entwickelt, um einige Einschränkungen von `auto`-Popovern zu umgehen und Anwendungsfälle wie den in diesem Abschnitt beschriebenen zu ermöglichen.
>
> Beachten Sie außerdem, dass `popover="hint"` in Browsern ohne entsprechende Unterstützung auf `popover="manual"` zurückfällt.

> [!NOTE]
> Eine verwandte Funktion sind **Interest Invokers**. Mit ihnen können Sie Popover beim Darüberfahren mit der Maus oder beim Fokussieren einfach und einheitlich anzeigen, ohne JavaScript zu benötigen. Weitere Informationen finden Sie unter [Interest Invokers verwenden](/de/docs/Web/API/Popover_API/Using_interest_invokers).

### Tooltips mit `popover="hint"` erstellen

Die Popover-Untermenüs funktionieren bereits wie gewünscht und öffnen sich beim Drücken der Buttons in der Werkzeugleiste. Wie lassen sich zusätzlich Tooltips beim Darüberfahren mit der Maus oder beim Fokussieren anzeigen? Zunächst erstellen wir die Tooltips im HTML als `hint`-Popover:

```html
<div id="tooltip-1" class="tooltip" popover="hint">Tooltip A</div>
<div id="tooltip-2" class="tooltip" popover="hint">Tooltip B</div>
<div id="tooltip-3" class="tooltip" popover="hint">Tooltip C</div>
```

> [!NOTE]
> Im [Quellcode der Demo](https://github.com/mdn/dom-examples/tree/main/popover-api/popover-hint) sind die Tooltips innerhalb der Popover-Steuerbuttons verschachtelt. Dadurch funktioniert die Ausweichlösung in Browsern ohne Unterstützung für die CSS-Ankerpositionierung besser: Die `hint`-Popover erscheinen neben den zugehörigen Steuerbuttons statt an einer anderen Stelle.

Zum Steuern des Ein- und Ausblendens benötigen wir JavaScript. Zunächst rufen wir mit [`Document.querySelectorAll()`](/de/docs/Web/API/Document/querySelectorAll) Referenzen auf die `hint`-Popover und die Steuerbuttons ab und speichern sie in zwei getrennten [`NodeList`](/de/docs/Web/API/NodeList)-Objekten:

```js
const tooltips = document.querySelectorAll(".tooltip");
const btns = document.querySelectorAll("#button-bar button");
```

Anschließend erstellen wir die Funktion `addEventListeners()`. Sie registriert über [`EventTarget.addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener) vier Event-Listener für ein bestimmtes {{htmlelement("button")}}-Element. Der Button wird über einen Index aus der `btns`-`NodeList` ausgewählt. Die Funktionen wirken auf das `hint`-Popover mit demselben Index in der `tooltips`-`NodeList`. So bleiben Buttons und Tooltips einander zugeordnet: Bei der Interaktion mit einem Button wird der richtige Tooltip ein- oder ausgeblendet.

Die Event-Listener [zeigen](/de/docs/Web/API/HTMLElement/showPopover) das Popover bei [`mouseover`](/de/docs/Web/API/Element/mouseover_event) und [`focus`](/de/docs/Web/API/Element/focus_event) an und [blenden](/de/docs/Web/API/HTMLElement/hidePopover) es bei [`mouseout`](/de/docs/Web/API/Element/mouseout_event) und [`blur`](/de/docs/Web/API/Element/blur_event) aus. Dadurch sind die Tooltips sowohl mit der Maus als auch mit der Tastatur zugänglich.

```js
function addEventListeners(i) {
  btns[i].addEventListener("mouseover", () => {
    tooltips[i].showPopover({ source: btns[i] });
  });

  btns[i].addEventListener("mouseout", () => {
    tooltips[i].hidePopover();
  });

  btns[i].addEventListener("focus", () => {
    tooltips[i].showPopover({ source: btns[i] });
  });

  btns[i].addEventListener("blur", () => {
    tooltips[i].hidePopover();
  });
}
```

Schließlich durchlaufen wir mit einer [`for`](/de/docs/Web/JavaScript/Reference/Statements/for)-Schleife die `<button>`-Elemente in der `btns`-`NodeList` und rufen für jedes die Funktion `addEventListeners()` auf. So erhalten alle Buttons die gewünschten Event-Listener.

```js
for (let i = 0; i < btns.length; i++) {
  addEventListeners(i);
}
```

## Regeln für das Zusammenspiel beim Öffnen und Schließen von Popovern

Der Browser verwaltet zwei voneinander unabhängige Stacks geöffneter Popover: einen **auto-Stack** für `auto`-Popover und einen **hint-Stack** für `hint`-Popover.
Wird ein Popover angezeigt, wird es auf den entsprechenden Stack gelegt. Wird es ausgeblendet, geht der Browser diesen Stack zurück und schließt zunächst alle nachgeordneten Popover auf demselben Stack.
Da die beiden Stacks getrennt sind, wirken sich Vorgänge auf einem Stack nicht automatisch auf den anderen aus.

Daraus ergeben sich einige konkrete Regeln für das Zusammenspiel von Popovern:

- Das Anzeigen eines `hint`-Popovers schließt keine `auto`-Popover.
- Das Anzeigen eines `hint`-Popovers schließt andere `hint`-Popover, sofern diese im hint-Stack keine übergeordneten Popover sind.
- Ein Klick außerhalb eines Popovers schließt alle geöffneten `auto`- und `hint`-Popover, die ihm nicht übergeordnet sind.
- Das Ausblenden eines `auto`-Popovers schließt keine `hint`-Popover, die keine Nachfahren dieses Popovers sind.
- Wird ein `auto`-Popover als Kind eines `hint`-Popovers angezeigt, wird das `auto`-Popover auf `hint` herabgestuft.
- Es ist nicht erlaubt, ein Popover anzuzeigen, während ein anderes gerade ein- oder ausgeblendet wird.

`manual`-Popover gehören zu keinem der beiden Stacks. Sie werden unabhängig ein- und ausgeblendet und wirken sich nicht auf auto- oder hint-Popover aus.

## Popover gestalten

Dieser Abschnitt behandelt CSS-Techniken zum Auswählen und Positionieren von Popovern.

### Popover auswählen

Mit einem einfachen Attributselektor können Sie alle Popover auswählen:

```css
[popover] {
  /* Declarations here */
}
```

Wenn Sie einen bestimmten Popover-Typ auswählen möchten, geben Sie zusätzlich einen Wert im Attributselektor an:

```css
[popover="auto"] {
  /* Declarations here */
}
```

Mit der Pseudoklasse {{cssxref(":popover-open")}} wählen Sie nur Popover aus, die gerade angezeigt werden:

```css
:popover-open {
  /* Declarations here */
}
```

### Den Popover-Hintergrund gestalten

Das Pseudoelement {{cssxref("::backdrop")}} erstreckt sich über den gesamten Bildschirm und liegt direkt hinter angezeigten Popover-Elementen im {{Glossary("top_layer", "Top Layer")}}. Damit können Sie bei Bedarf Effekte auf die Seiteninhalte hinter den Popovern anwenden. Beispielsweise könnten Sie die Inhalte hinter einem Popover weichzeichnen, um die Aufmerksamkeit darauf zu lenken:

```css
::backdrop {
  backdrop-filter: blur(3px);
}
```

Wie das aussehen kann, zeigt unser [Beispiel eines Popovers mit weichgezeichnetem Hintergrund](https://mdn.github.io/dom-examples/popover-api/blur-background/) ([Quellcode](https://github.com/mdn/dom-examples/tree/main/popover-api/blur-background)).

### Popover positionieren

In den ersten Beispielen, die am Anfang des Artikels verlinkt sind, ist Ihnen vielleicht aufgefallen, dass die Popover in der Mitte des Viewports erscheinen, sich an ihren Inhalt anpassen und einen schwarzen Rahmen haben. Diese Standardgestaltung entsteht durch die folgende Regel im UA-Stylesheet:

```css
[popover] {
  position: fixed;
  inset: 0;
  width: fit-content;
  height: fit-content;
  margin: auto;
  border: solid;
  padding: 0.25em;
  overflow: auto;
  color: CanvasText;
  background-color: Canvas;
}
```

Um dem Popover eine eigene Größe zu geben und es an anderer Stelle zu positionieren, könnten Sie die obigen Stile beispielsweise so überschreiben:

```css
:popover-open {
  width: 200px;
  height: 100px;
  position: absolute;
  inset: unset;
  bottom: 5px;
  right: 5px;
  margin: 0;
}
```

Ein eigenständiges Beispiel dafür finden Sie in unserem [Beispiel zur Popover-Positionierung](https://mdn.github.io/dom-examples/popover-api/popover-positioning/) ([Quellcode](https://github.com/mdn/dom-examples/tree/main/popover-api/popover-positioning)).

### Popover mit Ankern positionieren

Die Popover API bietet eine weitere nützliche Möglichkeit zur Positionierung. Wenn Sie ein Popover relativ zu seinem Invoker statt relativ zum Viewport oder zu einem positionierten Vorfahren platzieren möchten, können Sie nutzen, dass Popover und Invoker eine **implizite Ankerreferenz** besitzen.

Wenn Sie [ein Popover beliebigen Typs seinem Invoker zuordnen](#weitere_möglichkeiten,_eine_beziehung_zwischen_popover_und_invoker_herzustellen), entsteht eine implizite Ankerreferenz zwischen beiden. Dadurch wird der Invoker zum **Ankerelement** des Popovers, und Sie können das Popover mit der [CSS-Ankerpositionierung](/de/docs/Web/CSS/Guides/Anchor_positioning) relativ zu ihm platzieren.

Da die Zuordnung zwischen Popover und Invoker implizit ist, müssen Sie dem Anker mit {{cssxref("anchor-name")}} keinen Namen geben. Wenn Sie das Popover mit {{cssxref("position-area")}} positionieren, wird der implizite Anker automatisch verwendet. Für die Positionierung mit {{cssxref("anchor()")}} oder `anchor-center` müssen Sie dagegen mit `position-anchor: auto` ausdrücklich festlegen, dass der Anker verwendet werden soll. Der Initialwert von {{cssxref("position-anchor")}} ist `normal`; solange `position-area` den Wert `none` hat, verhält er sich wie `none`.

Beispielsweise könnten Sie einen `anchor()`-Funktionswert für eine {{Glossary("inset_properties", "inset-Eigenschaft")}} mit einem `anchor-center`-Wert für eine Ausrichtungseigenschaft kombinieren:

```css
.my-popover {
  margin: 0;
  position-anchor: auto;
  top: calc(anchor(bottom) + 10px);
  justify-self: anchor-center;
}
```

Oder Sie verwenden die Eigenschaft {{cssxref("position-area")}}:

```css
.my-popover {
  position-area: top;
}
```

Wenn Sie Popover mit `anchor()` und `anchor-center` positionieren, beachten Sie, dass [die Standardstile für Popover](https://html.spec.whatwg.org/multipage/rendering.html#flow-content-3:~:text=%5Bpopover%5D%20%7B) mit der gewünschten Positionierung in Konflikt geraten können. Häufig liegt das am Standardstil `auto` für {{cssxref("margin")}}. Es empfiehlt sich, `margin` für das Popover auf `0` oder auf einen positiven `<length>`-Wert zu setzen, wenn Sie Abstand zwischen dem positionierten Element und dem Anker benötigen. So funktioniert die Positionierung wie erwartet. Ein Beispiel dafür sehen Sie im ersten Codebeispiel dieses Abschnitts.

Bei Popovern, die mit {{cssxref("position-area")}} positioniert werden, besteht dieses Problem nicht. Für jedes Element, dessen `position-area`-Wert nicht `none` ist, wird der verwendete Wert von `auto` für `margin`- und {{Glossary("Inset_properties", "inset")}}-Eigenschaften zu `0` aufgelöst.

Weitere Informationen zur Zuordnung von Ankern und positionierten Elementen sowie zur Positionierung relativ zu einem Anker finden Sie unter [CSS-Ankerpositionierung verwenden](/de/docs/Web/CSS/Guides/Anchor_positioning/Using#positioning_elements_relative_to_their_anchor).

> [!NOTE]
> Ein Beispiel für diese implizite Zuordnung finden Sie in unserer [Demo für hint-Popover](https://mdn.github.io/dom-examples/popover-api/popover-hint/) ([Quellcode](https://github.com/mdn/dom-examples/tree/main/popover-api/popover-hint)). Im CSS-Code sehen Sie Beispiele für die implizite Zuordnung sowohl mit `position-area` als auch mit `anchor()`/`anchor-center`.

> [!NOTE]
> Wenn Sie die implizite Ankerreferenz entfernen möchten, damit das Popover nicht mehr an seinem Invoker verankert ist, setzen Sie seine Eigenschaft `position-anchor` auf `none` oder auf einen Ankernamen, der im aktuellen Dokument nicht existiert, beispielsweise `--not-an-anchor-name`. Siehe auch [Eine Ankerzuordnung entfernen](/de/docs/Web/CSS/Guides/Anchor_positioning/Using#removing_an_anchor_association).

## Popover animieren

Ausgeblendete Popover haben `display: none;`, angezeigte Popover dagegen `display: block;`. Außerdem werden sie aus dem {{Glossary("top_layer", "Top Layer")}} und dem [Barrierefreiheitsbaum](/de/docs/Web/Performance/Guides/How_browsers_work#building_the_accessibility_tree) entfernt beziehungsweise ihnen hinzugefügt. Damit Popover animiert werden können, muss deshalb die Eigenschaft {{cssxref("display")}} animierbar sein. [Unterstützende Browser](/de/docs/Web/CSS/Reference/Properties/display#browser_compatibility) animieren `display` mit einer Variante des [diskreten Animationstyps](/de/docs/Web/CSS/Guides/Animations/Animatable_properties#discrete). Dabei wechselt der Browser zwischen `none` und einem anderen `display`-Wert so, dass der animierte Inhalt während der gesamten Animationsdauer sichtbar bleibt. Konkret bedeutet das:

- Bei einer Animation von `display` von `none` zu `block` (oder einem anderen sichtbaren `display`-Wert) wechselt der Wert bei `0%` der Animationsdauer zu `block`. Der Inhalt bleibt somit durchgehend sichtbar.
- Bei einer Animation von `display` von `block` (oder einem anderen sichtbaren `display`-Wert) zu `none` wechselt der Wert erst bei `100%` der Animationsdauer zu `none`. Auch hier bleibt der Inhalt während der gesamten Animation sichtbar.

> [!NOTE]
> Bei Animationen mit [CSS-Übergängen](/de/docs/Web/CSS/Guides/Transitions) müssen Sie [`transition-behavior: allow-discrete`](/de/docs/Web/CSS/Reference/Properties/transition-behavior) setzen, um dieses Verhalten zu aktivieren. Bei [CSS-Animationen](/de/docs/Web/CSS/Guides/Animations) ist es standardmäßig verfügbar; ein entsprechender Schritt ist nicht nötig.

### Ein Popover mit einem Übergang animieren

Um Popover mit CSS-Übergängen zu animieren, benötigen Sie folgende Funktionen:

- At-Regel {{CSSxRef("@starting-style")}}
  - : Sie stellt Anfangswerte für die Eigenschaften des Popovers bereit, von denen aus beim ersten Anzeigen ein Übergang stattfinden soll. Das verhindert unerwartetes Verhalten. Standardmäßig treten CSS-Übergänge nur auf, wenn sich der Wert einer Eigenschaft an einem sichtbaren Element ändert. Sie werden weder bei der ersten Aktualisierung der Stile eines Elements noch beim Wechsel des `display`-Typs von `none` zu einem anderen Typ ausgelöst.
- Eigenschaft {{CSSxRef("display")}}
  - : Fügen Sie `display` zur Liste der Übergänge hinzu. So behält das Popover während des Übergangs `display: block` (oder einen anderen sichtbaren `display`-Wert), und die anderen Übergänge bleiben sichtbar.
- Eigenschaft {{CSSxRef("overlay")}}
  - : Nehmen Sie `overlay` in die Liste der Übergänge auf. Damit wird das Popover erst nach Abschluss des Übergangs aus dem Top Layer entfernt, sodass der Übergang sichtbar bleibt.
- Eigenschaft {{cssxref("transition-behavior")}}
  - : Setzen Sie `transition-behavior: allow-discrete` für die Übergänge von `display` und `overlay` (oder für die Kurzschreibweise {{cssxref("transition")}}). Das aktiviert diskrete Übergänge für diese beiden Eigenschaften, die standardmäßig nicht animierbar sind.

Sehen wir uns an einem Beispiel an, wie das aussieht:

#### HTML

Das HTML enthält ein {{htmlelement("div")}}-Element, das über das globale HTML-Attribut [`popover`](/de/docs/Web/HTML/Reference/Global_attributes/popover) als Popover deklariert ist, sowie ein {{htmlelement("button")}}-Element als Steuerelement für seine Anzeige:

```html
<button popovertarget="mypopover">Show the popover</button>
<div popover="auto" id="mypopover">I'm a Popover! I should animate.</div>
```

#### CSS

Die beiden Popover-Eigenschaften, für die wir Übergänge definieren möchten, sind {{cssxref("opacity")}} und {{cssxref("transform")}}. Das Popover soll beim horizontalen Vergrößern oder Verkleinern zugleich ein- beziehungsweise ausgeblendet werden. Dafür legen wir Anfangswerte für den ausgeblendeten Zustand des Popover-Elements fest (ausgewählt mit dem [Attributselektor](/de/docs/Web/CSS/Reference/Selectors/Attribute_selectors) `[popover]`) und Endwerte für seinen angezeigten Zustand (ausgewählt über die Pseudoklasse {{cssxref(":popover-open")}}). Mit der Eigenschaft {{cssxref("transition")}} legen wir außerdem fest, welche Eigenschaften animiert werden und wie lange die Animation beim Ein- und Ausblenden dauert.

```css
html {
  font-family: "Helvetica", "Arial", sans-serif;
}

/* Transition for the popover itself */

[popover]:popover-open {
  opacity: 1;
  transform: scaleX(1);
}

[popover] {
  font-size: 1.2rem;
  padding: 10px;

  /* Final state of the exit animation */
  opacity: 0;
  transform: scaleX(0);

  transition:
    opacity 0.7s,
    transform 0.7s,
    overlay 0.7s allow-discrete,
    display 0.7s allow-discrete;
  /* Equivalent to
  transition: all 0.7s allow-discrete; */
}

/* Needs to be after the previous [popover]:popover-open rule
to take effect, as the specificity is the same */
@starting-style {
  [popover]:popover-open {
    opacity: 0;
    transform: scaleX(0);
  }
}

/* Transition for the popover's backdrop */

[popover]::backdrop {
  background-color: transparent;
  transition:
    display 0.7s allow-discrete,
    overlay 0.7s allow-discrete,
    background-color 0.7s;
  /* Equivalent to
  transition: all 0.7s allow-discrete; */
}

[popover]:popover-open::backdrop {
  background-color: rgb(0 0 0 / 25%);
}

/* The nesting selector (&) cannot represent pseudo-elements
so this starting-style rule cannot be nested */

@starting-style {
  [popover]:popover-open::backdrop {
    background-color: transparent;
  }
}
```

Wie bereits beschrieben, haben wir außerdem:

- Im Block `@starting-style` einen Anfangszustand für den Übergang festgelegt.
- `display` zur Liste der Eigenschaften mit Übergang hinzugefügt, damit das animierte Element während der gesamten Ein- und Ausblendanimation sichtbar bleibt (`display: block`). Ohne diese Angabe wäre die Animation beim Ausblenden nicht sichtbar: Das Popover würde einfach verschwinden.
- `overlay` zur Liste der Eigenschaften mit Übergang hinzugefügt, damit das Element erst nach Abschluss der Animation aus dem Top Layer entfernt wird. Bei einfachen Animationen wie dieser ist der Effekt möglicherweise kaum zu bemerken. In komplexeren Fällen kann das Weglassen dieser Eigenschaft jedoch dazu führen, dass das Element vor Abschluss des Übergangs aus dem Top Layer entfernt wird.
- Für beide genannten Eigenschaften `allow-discrete` gesetzt, um [diskrete Übergänge](/de/docs/Web/CSS/Guides/Animations/Animatable_properties#discrete) zu ermöglichen.

Außerdem haben wir einen Übergang für das beim Öffnen hinter dem Popover erscheinende {{cssxref("::backdrop")}} hinzugefügt. So entsteht ein ansprechender Abdunkelungseffekt.

#### Ergebnis

Der Code wird wie folgt dargestellt:

{{ EmbedLiveSample("Transitioning a popover", "100%", "200") }}

> [!NOTE]
> Da Popover bei jedem Anzeigen von `display: none` zu `display: block` wechseln, geht das Popover bei jeder Einblendanimation von seinen `@starting-style`-Stilen zu seinen `[popover]:popover-open`-Stilen über. Beim Schließen erfolgt der Übergang vom Zustand `[popover]:popover-open` zum Standardzustand `[popover]`.
>
> In solchen Fällen können sich die Stilübergänge beim Ein- und Ausblenden unterscheiden. Ein Beispiel dafür finden Sie unter [Demonstration, wann Anfangsstile verwendet werden](/de/docs/Web/CSS/Reference/At-rules/@starting-style#demonstration_of_when_starting_styles_are_used).

### Ein Popover mit Keyframes animieren

Wenn Sie ein Popover mit CSS-Keyframe-Animationen animieren, gibt es einige Unterschiede:

- Sie verwenden kein `@starting-style`, sondern geben die `display`-Werte für „von“ und „nach“ in Keyframes an.
- Sie müssen diskrete Animationen nicht ausdrücklich aktivieren; innerhalb von Keyframes gibt es keine Entsprechung zu `allow-discrete`.
- Sie müssen `overlay` ebenfalls nicht in den Keyframes setzen. Die `display`-Animation übernimmt die Animation des Popovers vom angezeigten zum ausgeblendeten Zustand.

Sehen wir uns ein Beispiel an.

#### HTML

Das HTML enthält ein als Popover deklariertes {{htmlelement("div")}}-Element und ein {{htmlelement("button")}}-Element als Steuerelement für seine Anzeige:

```html
<button popovertarget="mypopover">Show the popover</button>
<div popover="auto" id="mypopover">I'm a Popover! I should animate.</div>
```

#### CSS

Wir haben Keyframes für die gewünschten Ein- und Ausblendanimationen sowie eine Animation nur für das Einblenden des Hintergrunds definiert. Das Ausblenden des Hintergrunds ließ sich nicht animieren: Beim Schließen des Popovers wird er sofort aus dem DOM entfernt, sodass nichts mehr animiert werden kann.

```css
html {
  font-family: "Helvetica", "Arial", sans-serif;
}

[popover] {
  font-size: 1.2rem;
  padding: 10px;
  animation: fade-out 0.7s ease-out;
}

[popover]:popover-open {
  animation: fade-in 0.7s ease-out;
}

[popover]:popover-open::backdrop {
  animation: backdrop-fade-in 0.7s ease-out forwards;
}

/* Animation keyframes */

@keyframes fade-in {
  0% {
    opacity: 0;
    transform: scaleX(0);
  }

  100% {
    opacity: 1;
    transform: scaleX(1);
  }
}

@keyframes fade-out {
  0% {
    opacity: 1;
    transform: scaleX(1);
    /* display needed on the closing animation to keep the popover
    visible until the animation ends */
    display: block;
  }

  100% {
    opacity: 0;
    transform: scaleX(0);
    /* display: none not required here because it is the default value
    for a closed popover, but including it so the behavior is clear */
    display: none;
  }
}

@keyframes backdrop-fade-in {
  0% {
    background-color: transparent;
  }

  100% {
    background-color: rgb(0 0 0 / 25%);
  }
}
```

#### Ergebnis

Der Code wird wie folgt dargestellt:

{{ EmbedLiveSample("A popover keyframe animation", "100%", "200") }}

## Siehe auch

- Sammlung von [Beispielen zur Popover API](https://mdn.github.io/dom-examples/popover-api/)
