---
title: Globales HTML-Attribut `popover`
short-title: popover
slug: Web/HTML/Reference/Global_attributes/popover
l10n:
  sourceCommit: 37eba6a9979b52d21f6874f11b72488916a5eff8
---

Das [globale Attribut](/de/docs/Web/HTML/Reference/Global_attributes) **`popover`** kennzeichnet ein Element als Popover-Element.

## Beschreibung

Popover-Elemente sind durch `display: none` verborgen, bis sie über ein auslösendes bzw. steuerndes Element (z. B. ein `<button>` oder `<input type="button">` mit dem Attribut [`popovertarget`](/de/docs/Web/HTML/Reference/Elements/button#popovertarget)) oder durch einen Aufruf von [`HTMLElement.showPopover()`](/de/docs/Web/API/HTMLElement/showPopover) geöffnet werden.

Geöffnete Popover-Elemente erscheinen über allen anderen Elementen in der {{Glossary("top_layer", "obersten Ebene")}}. Die {{cssxref('position')}}- oder {{cssxref('overflow')}}-Formatierung übergeordneter Elemente beeinflusst sie nicht.

Popover im Zustand [`auto`](/de/docs/Web/API/Popover_API/Using#auto_state_and_light_dismiss) können über zugehörige Steuerelemente angezeigt und ausgeblendet werden, die durch das Attribut [`popovertarget`](/de/docs/Web/HTML/Reference/Elements/button#popovertarget) festgelegt sind. Sie lassen sich außerdem durch einen Klick außerhalb des Popover-Bereichs, durch das Öffnen eines anderen Popovers oder durch browserspezifische Mechanismen wie die <kbd>Esc</kbd>-Taste schließen („Light Dismiss“).

Im Allgemeinen kann jeweils nur ein `auto`-Popover auf dem Bildschirm angezeigt werden: Wird ein zweites Popover geöffnet, während bereits eines angezeigt wird, wird das erste ausgeblendet. Eine Ausnahme bilden verschachtelte `auto`-Popover. Weitere Informationen finden Sie unter [Verschachtelte Popover](/de/docs/Web/API/Popover_API/Using#nested_popovers).

Popover können auch mit JavaScript gesteuert werden. Beispielsweise lässt sich ein Popover mit der Methode [`HTMLElement.togglePopover()`](/de/docs/Web/API/HTMLElement/togglePopover) abwechselnd anzeigen und ausblenden.

Popover im Zustand [`manual`](/de/docs/Web/API/Popover_API/Using#using_manual_popover_state) müssen dagegen manuell angezeigt und ausgeblendet werden. Sie schließen beim Öffnen nicht automatisch andere Popover und können nicht per Light Dismiss geschlossen werden. Dadurch lassen sich mehrere Popover gleichzeitig anzeigen.

Popover im Zustand [`hint`](/de/docs/Web/API/Popover_API/Using#using_hint_popover_state) schließen beim Öffnen keine `auto`-Popover. Sie schließen jedoch andere `hint`-Popover, die im Hint-Stack keine ihrer übergeordneten Popover sind. Sie können per Light Dismiss geschlossen werden und reagieren auf Schließanforderungen.

Üblicherweise werden `hint`-Popover als Reaktion auf JavaScript-Ereignisse angezeigt und ausgeblendet, die keine Klickereignisse sind, etwa [`mouseover`](/de/docs/Web/API/Element/mouseover_event)/[`mouseout`](/de/docs/Web/API/Element/mouseout_event) und [`focus`](/de/docs/Web/API/Element/focus_event)/[`blur`](/de/docs/Web/API/Element/blur_event). Wird ein `hint`-Popover durch einen Klick auf eine Schaltfläche geöffnet, wird ein bereits geöffnetes `auto`-Popover per Light Dismiss geschlossen.

Ausführliche Informationen zur Verwendung finden Sie auf der Übersichtsseite zur [Popover API](/de/docs/Web/API/Popover_API).

## Wert

Das Attribut `popover` kann einen der folgenden Werte annehmen:

- `"auto"`
  - : [`auto`](/de/docs/Web/API/Popover_API/Using#auto_state_and_light_dismiss)-Popover können per Light Dismiss geschlossen werden. Das bedeutet, dass Sie das Popover durch einen Klick außerhalb des Popovers oder durch Drücken der <kbd>Esc</kbd>-Taste ausblenden können. Beim Anzeigen eines `auto`-Popovers werden andere bereits angezeigte `auto`-Popover in der Regel geschlossen, sofern sie nicht verschachtelt sind.

    > [!NOTE]
    > Ein leerer Wert für `popover` – `popover` oder `popover=""` – entspricht `popover="auto"`.

- `"hint"`
  - : [`hint`](/de/docs/Web/API/Popover_API/Using#using_hint_popover_state)-Popover schließen beim Öffnen keine `auto`-Popover. Sie schließen jedoch andere `hint`-Popover, die im [Hint-Stack](/de/docs/Web/API/Popover_API/Using#popover_openclose_interaction_rules) keine ihrer übergeordneten Popover sind.
    Sie können per Light Dismiss geschlossen werden und reagieren auf Schließanforderungen.

- `"manual"`
  - : [`manual`](/de/docs/Web/API/Popover_API/Using#using_manual_popover_state)-Popover können nicht per Light Dismiss geschlossen werden und schließen sich nicht automatisch. Sie müssen ausdrücklich über deklarative Schaltflächen zum Anzeigen, Ausblenden oder Umschalten oder mit JavaScript angezeigt und geschlossen werden. Mehrere unabhängige `manual`-Popover können gleichzeitig angezeigt werden.

## Beispiele

### Ein Element als Popover verwenden

Der folgende Code stellt eine Schaltfläche dar, die bei Betätigung ein Popover-Element öffnet. Dieses Verhalten lässt sich allein mit HTML umsetzen.

```html
<button popovertarget="my-popover">Open Popover</button>

<div popover id="my-popover">Greetings, one and all!</div>
```

{{EmbedLiveSample('making_an_element_a_popover', 600, 100)}}

### Popover verschachteln

In diesem Beispiel öffnet eine Schaltfläche ein Popover, das weitere verschachtelte Popover enthält. Die verschachtelten Popover können geöffnet werden, ohne das ursprüngliche Menü-Popover zu schließen.

#### HTML

Im ersten Teil des HTML erstellen wir ein {{htmlElement("button")}}, das das Haupt-Popover öffnet: ein Menü mit mehreren Optionen.

```html
<header>
  <button popovertarget="menu">Open Menu</button>
</header>
<main>
  <!--  Page content goes here  -->
</main>
```

Im zweiten Teil des HTML erstellen wir das Menü-Popover, das durch die Schaltfläche aus dem vorherigen Codeblock geöffnet wird. Es enthält eine ungeordnete Liste von Menüeinträgen. Jeder Eintrag hat eine Info-Schaltfläche, die ein verschachteltes Popover öffnet. Das Menü-Popover verwendet `popover="auto"` und wird daher nicht geschlossen, wenn die verschachtelten Popover geöffnet werden.

```html
<!-- menu popover -->
<div id="menu" popover="auto">
  <ul>
    <li>
      <a href="#">New thing</a><button popovertarget="new-info">ⓘ</button>
    </li>
    <li>
      <a href="#">Open thing</a><button popovertarget="open-info">ⓘ</button>
    </li>
    <li>
      <a href="#">Save thing</a><button popovertarget="save-info">ⓘ</button>
    </li>
    <li>
      <a href="#">Close thing</a><button popovertarget="close-info">ⓘ</button>
    </li>
  </ul>
</div>
```

Im letzten Teil des HTML erstellen wir die Info-Popover für die einzelnen Menüeinträge. Jedes Popover enthält `popover="hint"`. Dadurch schließt es nicht das ursprüngliche Menü-Popover, wohl aber andere geöffnete Info-Popover.

```html
<!-- info popovers -->
<div id="new-info" class="info-popover" popover="hint">
  This is some information about <strong>creating a new</strong> thing.
</div>
<div id="open-info" class="info-popover" popover="hint">
  This is some information about <strong>opening an existing</strong> thing.
</div>
<div id="save-info" class="info-popover" popover="hint">
  This is some information about <strong>saving the current</strong> thing.
</div>
<div id="close-info" class="info-popover" popover="hint">
  This is some information about <strong>closing the current</strong> thing.
</div>
```

#### CSS

```css hidden
header {
  display: flex;
  justify-content: center;
}
header button {
  margin: 0.4rem auto;
}
```

Wir verwenden [Anchor-Positionierung](/de/docs/Web/CSS/Guides/Anchor_positioning), um das Menü-Popover unterhalb des `<button>` zu platzieren, und [Grid](/de/docs/Web/CSS/Guides/Grid_layout), um die Menüeinträge und Info-Schaltflächen anzuordnen.

```css
#menu {
  margin: 0;
  margin-top: 0.4rem;
  inset: auto;
  position-area: bottom;
}
#menu ul {
  display: grid;
  grid-template-columns: max-content 1fr;
  gap: 0.4rem;
  padding: 0.4rem;
}
#menu li {
  grid-column: span 2;
  display: grid;
  grid: inherit;
  grid-template-columns: subgrid;
  gap: 1.4rem;
}
li [popovertarget] {
  cursor: pointer;
  font-size: 1.2rem;
}
li button {
  border: none;
  padding: 0;
  background-color: inherit;
}
```

Hier verwenden wir Anchor-Positionierung, damit die Info-Popover rechts neben ihren jeweiligen Info-Schaltflächen erscheinen.

```css
div.info-popover {
  margin: 2rem;
  inset: auto;
  max-width: 300px;
  position-area: right;
}
```

#### Ergebnis

Klicken Sie auf die Schaltfläche _Open Menu_ und anschließend auf die Info-Symbole (ⓘ) neben den Menüoptionen, um die Info-Popover zu öffnen.

{{EmbedLiveSample('nesting_popovers', 600, 250)}}

> [!NOTE]
> Auf unserer [Übersichtsseite mit Beispielen zur Popover API](https://mdn.github.io/dom-examples/popover-api/) finden Sie alle MDN-Beispiele zu Popovern.

## Barrierefreiheit

Das Attribut `popover` weist einem Element keine bestimmte Widget-Rolle zu, unabhängig davon, ob sein Zustand `"auto"`, `"hint"` oder `"manual"` ist. Bei Elementen mit einer impliziten generischen Rolle (etwa {{htmlelement("div")}} oder {{htmlelement("span")}}) ordnet der Browser dem Element die Rolle [`group`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/group_role) zu.

Sie sind weiterhin dafür verantwortlich, eine geeignete Semantik für den Zweck des Popovers bereitzustellen – beispielsweise durch ein semantisches HTML-Element wie {{htmlelement("dialog")}} oder {{htmlelement("output")}} oder, falls passend, durch eine explizite ARIA-`role`. Platzieren Sie das Popover außerdem im DOM nahe bei dem Element, das es auslöst, damit die Lesereihenfolge mit der Tastatur-Fokusreihenfolge übereinstimmt. Unter [Barrierefreiheitsfunktionen von Popovern](/de/docs/Web/API/Popover_API/Using#popover_accessibility_features) erfahren Sie, wie `popover` und `popovertarget` für assistive Technologien bereitgestellt werden.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Popover API](/de/docs/Web/API/Popover_API)
- HTML-Attribut [`popovertarget`](/de/docs/Web/HTML/Reference/Elements/button#popovertarget)
- HTML-Attribut [`popovertargetaction`](/de/docs/Web/HTML/Reference/Elements/button#popovertargetaction)
- CSS-Pseudoelement {{cssxref("::backdrop")}}
- CSS-Pseudoklasse {{cssxref(":popover-open")}}
