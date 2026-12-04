---
title: HTML-Element `<template>` für Inhaltsvorlagen
short-title: <template>
slug: Web/HTML/Reference/Elements/template
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

Das **`<template>`**-Element von [HTML](/de/docs/Web/HTML) dient dazu, {{Glossary("HTML", "HTML")}}-Fragmente bereitzuhalten. Diese können später mit JavaScript verwendet, unmittelbar erzeugt und in ein Shadow DOM eingefügt oder mit `<template for="...">` für {{Glossary("Out_of_order_patching", "Out-of-Order-Patching")}} genutzt werden.

## Attribute

Dieses Element unterstützt die [globalen Attribute](/de/docs/Web/HTML/Reference/Global_attributes).

- `for` {{experimental_inline}}
  - : Das Attribut `for` wird für Out-of-Order-Patching mit `<template for="...">` verwendet und einem entsprechenden Marker `<?start id="...">` oder `<?marker "...">` zugeordnet. Weitere Informationen finden Sie im [Abschnitt über Out-of-Order-Patching](#out-of-order-patching) und im [Abschnitt mit Beispielen](#beispiele).

- `shadowrootmode`
  - : Erstellt eine {{Glossary("Shadow_tree", "Shadow Root")}} für das Elternelement.
    Es ist die deklarative Variante der Methode [`Element.attachShadow()`](/de/docs/Web/API/Element/attachShadow) und akzeptiert dieselben {{Glossary("enumerated", "aufgezählten")}} Werte.
    - `open`
      - : Macht das interne Shadow-Root-DOM für JavaScript zugänglich (für die meisten Anwendungsfälle empfohlen).

    - `closed`
      - : Verbirgt das interne Shadow-Root-DOM vor JavaScript.

    > [!NOTE]
    > Der HTML-Parser erstellt im DOM ein [`ShadowRoot`](/de/docs/Web/API/ShadowRoot)-Objekt für das erste `<template>` innerhalb eines Knotens, bei dem dieses Attribut auf einen zulässigen Wert gesetzt ist.
    > Ist das Attribut nicht gesetzt, hat es keinen zulässigen Wert oder wurde im selben Elternelement bereits deklarativ eine `ShadowRoot` erstellt, wird stattdessen ein [`HTMLTemplateElement`](/de/docs/Web/API/HTMLTemplateElement) erzeugt.
    > Ein [`HTMLTemplateElement`](/de/docs/Web/API/HTMLTemplateElement) kann nach dem Parsen nicht nachträglich in eine Shadow Root umgewandelt werden, etwa durch Setzen von [`HTMLTemplateElement.shadowRootMode`](/de/docs/Web/API/HTMLTemplateElement/shadowRootMode).

    > [!NOTE]
    > In älteren Tutorials und Beispielen finden Sie möglicherweise das nicht standardisierte Attribut `shadowroot`, das in Chrome 90–110 unterstützt wurde. Dieses Attribut wurde inzwischen entfernt und durch das standardisierte Attribut `shadowrootmode` ersetzt.

- `shadowrootclonable`
  - : Setzt den Wert der Eigenschaft [`clonable`](/de/docs/Web/API/ShadowRoot/clonable) einer mit diesem Element erstellten [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) auf `true`.
    Ist das Attribut gesetzt, enthält eine mit [`Node.cloneNode()`](/de/docs/Web/API/Node/cloneNode) oder [`Document.importNode()`](/de/docs/Web/API/Document/importNode) erstellte Kopie des Shadow Hosts (des Elternelements dieses `<template>`) ebenfalls eine Shadow Root.

- `shadowrootcustomelementregistry`
  - : Setzt die Eigenschaft [`customElementRegistry`](/de/docs/Web/API/ShadowRoot/customElementRegistry) einer mit diesem Element erstellten [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) auf `null` statt auf die [Custom-Element-Registry](/de/docs/Web/API/Document/customElementRegistry) des Dokuments.
    Dadurch kann später mit [`CustomElementRegistry.initialize()`](/de/docs/Web/API/CustomElementRegistry/initialize) eine bereichsgebundene [`CustomElementRegistry`](/de/docs/Web/API/CustomElementRegistry) zugeordnet werden.

- `shadowrootdelegatesfocus`
  - : Setzt den Wert der Eigenschaft [`delegatesFocus`](/de/docs/Web/API/ShadowRoot/delegatesFocus) einer mit diesem Element erstellten [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) auf `true`.
    Wenn dieses Attribut gesetzt ist und ein nicht fokussierbares Element im Shadow Tree ausgewählt wird, wird der Fokus an das erste fokussierbare Element im Baum weitergegeben.
    Der Standardwert ist `false`.

- `shadowrootreferencetarget` {{Experimental_Inline}} {{non-standard_inline}}
  - : Setzt den Wert der Eigenschaft `referenceTarget` einer mit diesem Element erstellten [`ShadowRoot`](/de/docs/Web/API/ShadowRoot). Der Wert sollte die ID eines Elements innerhalb des Shadow DOM sein. Ist das Attribut gesetzt, bewirken Zielreferenzen von außerhalb des Shadow DOM auf das Hostelement, dass das angegebene Zielelement zum effektiven Ziel der Referenz auf das Hostelement wird.

- `shadowrootserializable`
  - : Setzt den Wert der Eigenschaft [`serializable`](/de/docs/Web/API/ShadowRoot/serializable) einer mit diesem Element erstellten [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) auf `true`.
    Ist das Attribut gesetzt, kann die Shadow Root durch Aufruf der Methoden [`Element.getHTML()`](/de/docs/Web/API/Element/getHTML) oder [`ShadowRoot.getHTML()`](/de/docs/Web/API/ShadowRoot/getHTML) serialisiert werden, wenn der Parameter `options.serializableShadowRoots` auf `true` gesetzt ist.
    Der Standardwert ist `false`.

- `shadowrootslotassignment` {{experimental_inline}}
  - : Setzt die Eigenschaft [`slotAssignment`](/de/docs/Web/API/ShadowRoot/slotAssignment) einer mit diesem Element erstellten [`ShadowRoot`](/de/docs/Web/API/ShadowRoot).
    Dies ist die deklarative Entsprechung der Option [`slotAssignment`](/de/docs/Web/API/Element/attachShadow#slotassignment) der Methode [`Element.attachShadow()`](/de/docs/Web/API/Element/attachShadow).
    - `named`
      - : Elemente werden automatisch {{HTMLElement("slot")}}-Elementen innerhalb dieser Shadow Root zugewiesen.
        Dies ist der Standardwert.

        Elemente mit dem [Attribut `slot`](/de/docs/Web/API/Element/slot) werden dem ersten {{htmlelement("slot")}} im Template zugewiesen, dessen Attribut `name` übereinstimmt.
        Geben mehrere Elemente denselben Slot-Namen an, werden sie alle dem ersten Slot dieses Namens im Template hinzugefügt und in der Reihenfolge ihrer Deklaration gerendert.
        Alle unbenannten Elemente – also Elemente ohne Attribut `slot` – werden in der Reihenfolge ihrer Deklaration dem Standard-Slot zugewiesen.
        Das ist das erste unbenannte `<slot>` im Template.

    - `manual`
      - : Elemente werden bestimmten Slot-Elementen mit [`HTMLSlotElement.assign()`](/de/docs/Web/API/HTMLSlotElement/assign) manuell zugewiesen.
        Es erfolgt keine automatische Zuweisung.

## Verwendungshinweise

Für dieses Element sind keine Inhalte zulässig, da alles, was im HTML-Quelltext darin verschachtelt ist, nicht tatsächlich zu Kindknoten des `<template>`-Elements wird. Die Eigenschaft [`Node.childNodes`](/de/docs/Web/API/Node/childNodes) des `<template>`-Elements ist immer leer. Auf den verschachtelten Inhalt können Sie nur über die spezielle Eigenschaft [`content`](/de/docs/Web/API/HTMLTemplateElement/content) zugreifen.

Wenn Sie [`Node.appendChild()`](/de/docs/Web/API/Node/appendChild) oder ähnliche Methoden auf dem `<template>`-Element aufrufen, fügen Sie dem `<template>`-Element selbst Kindknoten hinzu. Das verstößt gegen sein Inhaltsmodell und aktualisiert nicht das von der Eigenschaft `content` zurückgegebene [`DocumentFragment`](/de/docs/Web/API/DocumentFragment). Wenn Sie dagegen die [Methoden der HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API#sanitization_methods) verwenden, werden diese korrekt auf `content` angewendet.

Aufgrund der Art, wie das `<template>`-Element geparst wird, sind alle öffnenden und schließenden `<html>`-, `<head>`- und `<body>`-Tags innerhalb des Templates Syntaxfehler und werden vom Parser ignoriert. Daher ist `<template><head><title>Test</title></head></template>` gleichbedeutend mit `<template><title>Test</title></template>`.

Es gibt drei wesentliche Möglichkeiten, das `<template>`-Element zu verwenden.

### Template-Dokumentfragment

Standardmäßig wird der Inhalt des Elements nicht gerendert.
Die zugehörige Schnittstelle [`HTMLTemplateElement`](/de/docs/Web/API/HTMLTemplateElement) verfügt über die standardmäßige Eigenschaft [`content`](/de/docs/Web/API/HTMLTemplateElement/content) (ohne entsprechendes Inhalts- oder Markup-Attribut). Diese Eigenschaft `content` ist schreibgeschützt und enthält ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) mit dem DOM-Teilbaum, den das Template repräsentiert.

Die Methoden [`Node.cloneNode()`](/de/docs/Web/API/Node/cloneNode) und [`Document.importNode()`](/de/docs/Web/API/Document/importNode) erstellen beide eine Kopie eines Knotens. Der Unterschied besteht darin, dass `importNode()` den Knoten im Kontext des aufrufenden Dokuments klont, während `cloneNode()` das Dokument des zu klonenden Knotens verwendet. Der Dokumentkontext bestimmt, welche [`CustomElementRegistry`](/de/docs/Web/API/CustomElementRegistry) zum Erstellen von Custom Elements verwendet wird. Verwenden Sie deshalb `document.importNode()`, um das Fragment `content` zu klonen. So werden enthaltene Custom Elements anhand der Definitionen im aktuellen Dokument erstellt und nicht anhand der Definitionen des separaten Dokuments, dem der Template-Inhalt gehört. Weitere Einzelheiten finden Sie in den Beispielen auf der Seite zu [`Node.cloneNode()`](/de/docs/Web/API/Node/cloneNode).

Beachten Sie, dass am `DocumentFragment`-Container selbst keine Daten hinterlegt werden sollten. Weitere Einzelheiten finden Sie im Beispiel [Daten am DocumentFragment werden nicht geklont](#daten_am_documentfragment_werden_nicht_geklont).

### Deklaratives Shadow DOM

Wenn das `<template>`-Element das Attribut [`shadowrootmode`](#shadowrootmode) mit dem Wert `open` oder `closed` enthält, erzeugt der HTML-Parser unmittelbar ein Shadow DOM. Das Element wird im DOM durch seinen Inhalt ersetzt, der in eine [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) eingebettet und dem Elternelement zugeordnet wird.
Dies entspricht deklarativ dem Aufruf von [`Element.attachShadow()`](/de/docs/Web/API/Element/attachShadow), um einem Element eine Shadow Root zuzuordnen.

Hat `shadowrootmode` einen anderen Wert oder fehlt das Attribut `shadowrootmode`, erzeugt der Parser ein [`HTMLTemplateElement`](/de/docs/Web/API/HTMLTemplateElement).
Gibt es mehrere deklarative Shadow Roots, wird ebenfalls nur die erste durch eine [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) ersetzt. Nachfolgende Instanzen werden als [`HTMLTemplateElement`](/de/docs/Web/API/HTMLTemplateElement)-Objekte geparst.

Weitere Attribute mit dem Präfix `shadowroot` ermöglichen die deklarative Anpassung der `ShadowRoot`, beispielsweise die Steuerung der Slot-Zuweisung.

### Out-of-Order-Patching

> [!NOTE]
> Dieser Anwendungsfall ist noch experimentell und wird nur von wenigen Browsern unterstützt.
> Informationen zur Browser-Unterstützung finden Sie in der Tabelle zur [Browser-Kompatibilität](#browser-kompatibilität).

Herkömmlicherweise wird HTML in einer festen Reihenfolge ausgeliefert und von oben nach unten gelesen, verarbeitet und angezeigt. Um diese Reihenfolge zu ändern, können Sie Elemente entweder mit CSS ausblenden oder umordnen oder das aus dem HTML erzeugte DOM anschließend mit JavaScript aktualisieren. Viele Seiten bestehen jedoch aus mehreren Teilen, die zu unterschiedlichen Zeitpunkten gerendert werden können oder die den Nutzern früher bereitgestellt werden sollten.

Das `<template>`-Element ermöglicht es, HTML {{Glossary("Out_of_order_patching", "außerhalb der Reihenfolge")}} bereitzustellen. Dabei werden Marker in Form von {{Glossary("processing_instruction", "Verarbeitungsanweisungen")}} durch den Inhalt des `<template>`-Elements ersetzt. Dieser Vorgang wird auch **Patching** genannt.

Beispielsweise kann ein Verarbeitungsanweisungs-Marker `<?marker name="my-identifier">` durch den Inhalt eines `<template for="my-identifier">`-Elements ersetzt werden, das erst viel später im HTML erscheint. Sehen Sie sich das Beispiel [Patching mit `<template for>`](#using_template_for_for_patching) an.

Neben dem Verarbeitungsanweisungs-Marker `<?marker>` kann ein Paar aus `<?start>` und `<?end>` vorübergehenden Inhalt einschließen, beispielsweise `<?start name="my-identifier">Loading...<?end>`. Dieser wird angezeigt, bis `<template for="my-identifier">` verarbeitet und der gesamte Abschnitt ersetzt wird. Sehen Sie sich das Beispiel [Patching eines Bereichs mit `<template for>`](#using_template_for_for_range_patching) an.

In HTML können Verarbeitungsanweisungen mit oder ohne abschließendes `?` geschrieben werden. Fehlt es, ergänzt es der Browser beim Parsen des DOM. Sowohl `<?start?>` als auch `<?start>` sind daher gültig und werden als `<?start?>` geparst. XML ist strenger und verlangt das abschließende `?`.

Wenn das Attribut `for` mit dem `name` keiner Marker-Verarbeitungsanweisung übereinstimmt, bleibt der Inhalt von `<template>` im DOM verborgen und wird für keinen Patch verwendet.

Damit Komponenten keine nicht zugehörigen Bereiche des DOM aktualisieren, können `<template for="...">`-Elemente nur Marker innerhalb des DOM-Baums des Elternelements von `<template>` patchen. Die einzige Ausnahme bilden `<template>`-Elemente, die direkte Kinder des `<body>`-Elements sind: Sie können auch `<head>`-Elemente patchen, um Aktualisierungen von `<title>` und anderen `<head>`-Elementen zu ermöglichen.

## Beispiele

### Tabellenzeilen erzeugen

Zunächst betrachten wir den HTML-Teil des Beispiels.

```html
<table id="producttable">
  <thead>
    <tr>
      <th>UPC_Code</th>
      <th>Product_Name</th>
    </tr>
  </thead>
  <tbody>
    <!-- existing data could optionally be included here -->
  </tbody>
</table>

<template id="productrow">
  <tr>
    <td class="record"></td>
    <td></td>
  </tr>
</template>
```

Zuerst gibt es eine Tabelle, in die wir später mit JavaScript-Code Inhalte einfügen. Danach folgt das Template, das die Struktur eines HTML-Fragments für eine einzelne Tabellenzeile beschreibt.

Nachdem die Tabelle erstellt und das Template definiert wurde, fügen wir mit JavaScript Zeilen in die Tabelle ein. Jede Zeile wird dabei auf Grundlage des Templates erzeugt.

```js
// Instantiate the table with the existing HTML tbody
// and the row with the template
const tbody = document.querySelector("tbody");
const template = document.querySelector("#productrow");

// Clone the new row and insert it into the table
const clone = document.importNode(template.content, true);
let td = clone.querySelectorAll("td");
td[0].textContent = "1235646565";
td[1].textContent = "Stuff";

tbody.appendChild(clone);

// Clone the new row and insert it into the table
const clone2 = document.importNode(template.content, true);
td = clone2.querySelectorAll("td");
td[0].textContent = "0384928528";
td[1].textContent = "Acme Kidney Beans 2";

tbody.appendChild(clone2);
```

Das Ergebnis ist die ursprüngliche HTML-Tabelle, an die mit JavaScript zwei neue Zeilen angehängt wurden:

```css hidden
table {
  background: black;
}

table th,
table td {
  background: white;
}
```

{{EmbedLiveSample("Generating table rows", 500, 120)}}

### Ein deklaratives Shadow DOM implementieren

In diesem Beispiel steht am Anfang des Markups ein ausgeblendeter Hinweis zur Browser-Unterstützung. Wenn der Browser das Attribut `shadowrootmode` nicht unterstützt, wird dieser Hinweis später mit JavaScript eingeblendet. Danach folgen zwei {{HTMLElement("article")}}-Elemente, die jeweils verschachtelte {{HTMLElement("style")}}-Elemente mit unterschiedlichem Geltungsbereich enthalten. Das erste `<style>`-Element gilt global für das gesamte Dokument. Das zweite ist auf die Shadow Root beschränkt, die aufgrund des Attributs `shadowrootmode` anstelle des `<template>`-Elements erzeugt wird.

```html
<p hidden>
  ⛔ Your browser doesn't support <code>shadowrootmode</code> attribute yet.
</p>
<article>
  <style>
    p {
      padding: 8px;
      background-color: wheat;
    }
  </style>
  <p>I'm in the DOM.</p>
</article>
<article>
  <template shadowrootmode="open">
    <style>
      p {
        padding: 8px;
        background-color: plum;
      }
    </style>
    <p>I'm in the shadow DOM.</p>
  </template>
</article>
```

```js
const isShadowRootModeSupported = Object.hasOwn(
  HTMLTemplateElement.prototype,
  "shadowRootMode",
);

document
  .querySelector("p[hidden]")
  .toggleAttribute("hidden", isShadowRootModeSupported);
```

{{EmbedGHLiveSample("dom-examples/shadow-dom/shadowrootmode/scoping.html", "", "120")}}

### Deklaratives Shadow DOM mit Fokusweitergabe

Dieses Beispiel zeigt, wie `shadowrootdelegatesfocus` auf eine deklarativ erstellte Shadow Root angewendet wird und welche Auswirkungen dies auf den Fokus hat.

Der Code deklariert zunächst eine Shadow Root innerhalb eines `<div>`-Elements. Dazu verwendet er das `<template>`-Element mit dem Attribut `shadowrootmode`.
Angezeigt werden sowohl ein nicht fokussierbares `<div>` mit Text als auch ein fokussierbares `<input>`-Element.
Außerdem wird CSS verwendet, um Elemente mit {{cssxref(":focus")}} blau darzustellen und das normale Styling des Hostelements festzulegen.

```html
<div>
  <template shadowrootmode="open">
    <style>
      :host {
        display: block;
        border: 1px dotted black;
        padding: 10px;
        margin: 10px;
      }
      :focus {
        outline: 2px solid blue;
      }
    </style>
    <div>Clickable Shadow DOM text</div>
    <input type="text" placeholder="Input inside Shadow DOM" />
  </template>
</div>
```

Der zweite Codeblock ist identisch, setzt jedoch zusätzlich das Attribut `shadowrootdelegatesfocus`. Dadurch wird der Fokus an das erste fokussierbare Element im Baum weitergegeben, wenn ein nicht fokussierbares Element im Baum ausgewählt wird.

```html
<div>
  <template shadowrootmode="open" shadowrootdelegatesfocus>
    <style>
      :host {
        display: block;
        border: 1px dotted black;
        padding: 10px;
        margin: 10px;
      }
      :focus {
        outline: 2px solid blue;
      }
    </style>
    <div>Clickable Shadow DOM text</div>
    <input type="text" placeholder="Input inside Shadow DOM" />
  </template>
</div>
```

Abschließend verwenden wir das folgende CSS, um dem übergeordneten `<div>`-Element einen roten Rahmen zu geben, wenn es den Fokus hat.

```css
div:focus {
  border: 2px solid red;
}
```

Die Ergebnisse sind unten dargestellt.
Beim ersten Rendern des HTML haben die Elemente keine sichtbare Hervorhebung, wie das erste Bild zeigt.
Bei der Shadow Root ohne gesetztes `shadowrootdelegatesfocus` können Sie überall außer auf das `<input>` klicken, ohne dass sich der Fokus ändert. Wenn Sie das `<input>`-Element auswählen, sieht es wie im zweiten Bild aus.

![Screenshot des Codes ohne gesetzten Fokus](template_with_no_focus.png)

Bei der Shadow Root mit gesetztem `shadowrootdelegatesfocus` wird durch Klicken auf den nicht fokussierbaren Text das `<input>`-Element ausgewählt, da es das erste fokussierbare Element im Baum ist.
Dadurch erhält auch das Elternelement den Fokus, wie unten gezeigt.

![Screenshot des Codes mit fokussiertem Element](template_with_focus.png)

### Deklaratives Shadow DOM mit benannter Slot-Zuweisung

Dieses Beispiel zeigt, wie Elemente anhand ihres [Attributs `slot`](/de/docs/Web/API/Element/slot) Slots in einem Shadow DOM zugewiesen werden können. Dabei wird der Wert mit dem Attribut `name` des Slots abgeglichen.

#### HTML

Zunächst definieren wir ein {{HTMLElement("article")}}-Element, das Titel, Metadaten und Inhalt eines Artikels darstellt.

Der Artikel enthält ein `<template>`-Element, das aufgrund des Attributs `shadowrootmode` zu einer Shadow Root wird.
Das Attribut `shadowrootslotassignment` müssen wir nicht setzen, da die benannte Slot-Zuweisung der Standard ist.

Das Template definiert Elemente mit benannten Slots für Informationen zu „header“ und „meta“ sowie einen unbenannten Slot für den „body“-Inhalt.
Die Elemente sind unterschiedlich gestaltet, damit sie sich leicht unterscheiden lassen.

```html
<article id="host">
  <template shadowrootmode="open" shadowrootslotassignment="named">
    <style>
      .header {
        background-color: plum;
      }
      .meta {
        background-color: green;
      }
      .body {
        background-color: lightblue;
      }
    </style>

    <h2 class="header">
      <slot name="title"></slot>
    </h2>

    <div class="meta">
      <slot name="meta"></slot>
    </div>

    <div class="body">
      <slot></slot>
    </div>
  </template>

  <p>
    Text 1 with no slot attribute. Goes into default (unnamed) slot inside the
    "body" div.
  </p>
  <span slot="title">Text for the title slot</span>
  <span slot="meta">Text for the meta slot</span>
  <p>
    Text 2 with no slot attribute. Also goes into default (unnamed) slot inside
    the "body" div.
  </p>
</article>
```

Innerhalb desselben Hosts befinden sich unterhalb des Templates vier Elemente, mit denen die Slots befüllt werden.
Die {{htmlelement("span")}}-Elemente haben `slot`-Attribute, die mit den `name`-Attributen der Slots im Template übereinstimmen, und befüllen die entsprechenden Slots.
Die beiden {{htmlelement("p")}}-Elemente sind unbenannt und werden deshalb beide in das unbenannte `<slot>`-Element im „body“-Element eingefügt.

#### Ergebnisse

Das folgende Beispiel sollte den Inhalt der Slots in den entsprechenden Abschnitten anzeigen.

{{EmbedLiveSample('Declarative shadow DOM with named slot assignment','100', '220px')}}

### Deklaratives Shadow DOM mit manueller Slot-Zuweisung

Dieses Beispiel zeigt, wie Elemente Slots in einem Shadow DOM manuell zugewiesen werden können.

Bei diesem Ansatz muss jedes Element einem bestimmten Slot manuell zugewiesen werden.
Es gibt keine Standardzuweisung. Slots ohne Zuweisung bleiben daher leer.

#### HTML

Zunächst gibt es einen ausgeblendeten Hinweis zur Browser-Unterstützung.
Wenn der Browser das Attribut `shadowrootslotassignment` nicht unterstützt, wird dieser Hinweis später mit JavaScript eingeblendet.

```html
<p id="support-warning" hidden>
  ⛔ Your browser doesn't support the
  <code>shadowrootslotassignment</code> attribute yet.
</p>
```

Als Nächstes definieren wir ein {{HTMLElement("article")}}-Element, das Titel, Metadaten und Inhalt eines Artikels darstellt.
Es enthält ein `<template>`-Element, das aufgrund des Attributs `shadowrootmode` zu einer Shadow Root wird. Da `shadowrootslotassignment="manual"` gesetzt ist, erfolgt die Slot-Zuweisung manuell.

Das Template definiert Elemente mit Slots für Informationen zu „header“, „meta“ und „body“, die sich über ihr Attribut `id` einzeln referenzieren lassen.
Die Elemente sind unterschiedlich gestaltet, damit sie sich leicht unterscheiden lassen.

```html
<article id="host">
  <template shadowrootmode="open" shadowrootslotassignment="manual">
    <style>
      .header {
        background-color: plum;
      }
      .meta {
        background-color: green;
      }
      .body {
        background-color: lightblue;
      }
    </style>

    <h2 class="header">
      <slot id="titleSlot"></slot>
    </h2>

    <div class="meta">
      <slot id="metaSlot"></slot>
    </div>

    <div class="body">
      <slot id="bodySlot"></slot>
    </div>
  </template>

  <span id="text_title">Text for the title slot</span>
  <span id="text_meta">Text for the meta slot</span>
  <p id="text_body_1">Text 1 for body slot.</p>
  <p id="text_body_2">Text 2 for body slot.</p>
</article>
```

Innerhalb desselben Hosts befinden sich unterhalb des Templates vier Elemente, mit denen die Slots befüllt werden.
Auch diese werden über eine ID identifiziert.

#### JavaScript

Das JavaScript für die manuelle Slot-Zuweisung ist unten dargestellt.
Zunächst ermittelt der Code die Slots innerhalb der Shadow Root, dann den einzufügenden Text und weist diesen schließlich dem Slot zu.
Beachten Sie, dass Sie einen Knoten einem bestimmten Slot nur einmal zuweisen können. Wenn Sie mit [`HTMLSlotElement.assign()`](/de/docs/Web/API/HTMLSlotElement/assign) einem Slot mehrere Knoten zuweisen, bestimmt die Reihenfolge der Angabe auch die Reihenfolge, in der sie hinzugefügt werden.

```js
const host = document.querySelector("#host");
const shadow = host.shadowRoot;

// 1. Target your slots
const titleSlot = shadow.querySelector("#titleSlot");
const metaSlot = shadow.querySelector("#metaSlot");
const bodySlot = shadow.querySelector("#bodySlot");

// 2. Target the Elements to slot
const body1Text = document.querySelector("#text_body_1");
const body2Text = document.querySelector("#text_body_2");
const titleText = document.querySelector("#text_title");
const metaText = document.querySelector("#text_meta");

// 3. Manually assign them
titleSlot.assign(titleText);
metaSlot.assign(metaText);
bodySlot.assign(body2Text, body1Text);
```

Der Code zeigt den ausgeblendeten Hinweis an, wenn die Slot-Zuweisung nicht unterstützt wird.

```js
const isShadowRootSlotAssignmentSupported = Object.hasOwn(
  HTMLTemplateElement.prototype,
  "shadowRootSlotAssignment",
);

document
  .querySelector("p[hidden]")
  .toggleAttribute("hidden", isShadowRootSlotAssignmentSupported);
```

#### Ergebnisse

Das folgende Beispiel sollte den Inhalt der Slots in den entsprechenden Abschnitten anzeigen.

{{EmbedLiveSample('Declarative shadow DOM with manual slot assignment','100', '220px')}}

> [!NOTE]
> Wenn das Attribut `shadowrootslotassignment` nicht unterstützt wird, erscheint ein Warnhinweis und der Browser verwendet die Zuweisung `named`.
> Da jedoch weder die Slots noch die einzufügenden Elemente benannt sind, werden alle Elemente in den Titel-Slot eingefügt. Dieser ist der erste unbenannte Slot und damit der Standard-Slot.

### Daten am DocumentFragment werden nicht geklont

Wenn ein [`DocumentFragment`](/de/docs/Web/API/DocumentFragment) als Wert übergeben wird, verschieben [`Node.appendChild`](/de/docs/Web/API/Node/appendChild) und ähnliche Methoden nur die _Kindknoten_ dieses Werts in den Zielknoten. Daher ist es in der Regel besser, Event-Handler an den Kindknoten eines `DocumentFragment` anzubringen als am `DocumentFragment` selbst.

Betrachten Sie das folgende HTML und JavaScript:

#### HTML

```html
<div id="container"></div>

<template id="template">
  <div>Click me</div>
</template>
```

#### JavaScript

```js
const container = document.getElementById("container");
const template = document.getElementById("template");

function clickHandler(event) {
  event.target.append(" — Clicked this div");
}

const firstClone = document.importNode(template.content, true);
firstClone.addEventListener("click", clickHandler);
container.appendChild(firstClone);

const secondClone = document.importNode(template.content, true);
secondClone.children[0].addEventListener("click", clickHandler);
container.appendChild(secondClone);
```

#### Ergebnis

Da `firstClone` ein `DocumentFragment` ist, werden beim Aufruf von `appendChild` nur seine Kindknoten zu `container` hinzugefügt. Die Event-Handler von `firstClone` werden nicht kopiert. Im Gegensatz dazu wird dem ersten _Kindknoten_ von `secondClone` ein Event-Handler hinzugefügt. Dieser wird beim Aufruf von `appendChild` mitkopiert, und ein Klick darauf funktioniert wie erwartet.

{{EmbedLiveSample(' Data on the DocumentFragment is not cloned')}}

### Patching mit `<template for>`

Dieses Beispiel verwendet die Verarbeitungsanweisung `<?marker name="placeholder">` als Platzhalter und fügt später mit `<template for="placeholder">` den Inhalt ein.

```html-nolint
<body>
  <div>
    <?marker name="placeholder">
  </div>
  ...
  <template for="placeholder">Lorem Ipsum...</template>
  ...
</body>
```

Zunächst wird dadurch ein leeres `<div>` gerendert. Nachdem das `<template>`-Element geparst und verarbeitet wurde, wird es wie folgt aktualisiert:

```html-nolint
  <div>
    Lorem Ipsum...
  </div>
```

### Patching eines Bereichs mit `<template for>`

Dieses Beispiel verwendet die Verarbeitungsanweisungen `<?start>` und `<?end>`, um Platzhalterinhalt einzuschließen. Dieser wird zunächst angezeigt und später durch den Inhalt von `<template for>` ersetzt.

```html-nolint
<body>
  <div>
    <?start name="placeholder">
    Loading...
    <?end>
  </div>
  ...
  <template for="placeholder">Lorem Ipsum...</template>
  ...
</body>
```

Zunächst wird das `<div>` mit dem Platzhalterinhalt `Loading...` gerendert. Nachdem das `<template>` geparst und verarbeitet wurde, wird es wie folgt aktualisiert:

```html-nolint
  <div>
    Lorem Ipsum...
  </div>
```

Dieses Beispiel verdeutlicht auch, dass Verarbeitungsanweisungen keine Kindknoten einschließen und keine Verschachtelung bilden. Die Verarbeitungsanweisungen `<?start>` und `<?end>` sind zwar durch ihre Beziehung zu `<template for>` miteinander verknüpft, aber separate [Knoten](/de/docs/Web/API/Node) und keine öffnenden und schließenden Tags. Daher enthalten sie den Inhalt `Loading...` nicht als Kindknoten, was auch an der fehlenden Einrückung zu erkennen ist.

### Patching von `<head>`-Elementen mit `<template for>`

Dieses Beispiel zeigt, dass `<template for>`-Elemente, die direkte Kinder des `<body>`-Elements sind, Marker in `<head>` patchen können.

```html-nolint
<head>
  ...
  <?start name="title"><title>Loading...</title><?end>
  <?start name="meta-description"><meta name="description" contents="Loading..."><?end>
  ...
</head>
<body>
  ...
  <template for="title"><title>The actual title of the page</title></template>
  <template for="meta-description"><meta name="description" contents="This is a meaningful description..."></template>
  ...
</body>
```

Nachdem die `<template>`-Elemente geparst wurden, ergibt sich Folgendes:

```html-nolint
<head>
  ...
  <title>The actual title of the page</title>
  <meta name="description" contents="This is a meaningful description...">
  ...
</head>
<body>
  ...
</body>
```

### Marker in `<template for>` einfügen, um Inhalte später erneut zu patchen

Sie können auch Marker in `<template for>`-Elemente einfügen und so neue Platzhalter erstellen, um denselben Inhalt mehrfach patchen zu können. Vorhandene `name`-Attribute können dabei wiederverwendet werden.

Wenn Sie beispielsweise eine {{Glossary("SPA", "Single-Page-Anwendung (SPA)")}} mit `<template for>` erstellen, möchten Sie möglicherweise `<title>` bei jeder Aktualisierung der Route erneut patchen. Das lässt sich wie folgt umsetzen:

```html-nolint
<head>
  ...
  <?start name="title">
  <title>Loading...</title>
  <?end>
  ...
</head>
<body>
  ...
  <template for="title"><?start name="title"><title>The actual title of the page</title><?end></template>
  ...
</body>
```

Nachdem das `<template>`-Element geparst wurde, ergibt sich Folgendes:

```html-nolint
<head>
  ...
  <?start name="title"><title>The actual title of the page</title><?end>
  ...
</head>
<body>
  ...
</body>
```

Später könnte ein neues `<template for="title">` in das DOM eingefügt werden, um `<title>` erneut zu ersetzen.

## Technische Zusammenfassung

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">
        <a href="/de/docs/Web/HTML/Guides/Content_categories"
          >Inhaltskategorien</a
        >
      </th>
      <td>
        <a href="/de/docs/Web/HTML/Guides/Content_categories#metadata_content"
          >Metadateninhalt</a
        >,
        <a href="/de/docs/Web/HTML/Guides/Content_categories#flow_content"
          >Flussinhalt</a
        >,
        <a href="/de/docs/Web/HTML/Guides/Content_categories#phrasing_content"
          >Formulierungsinhalt</a
        >,
        <a
          href="/de/docs/Web/HTML/Guides/Content_categories#script-supporting_elements"
          >skriptunterstützendes Element</a
        >
      </td>
    </tr>
    <tr>
      <th scope="row">Zulässiger Inhalt</th>
      <td>Keiner (siehe <a href="#usage_notes">Verwendungshinweise</a>)</td>
    </tr>
    <tr>
      <th scope="row">Weglassen von Tags</th>
      <td>Keines; sowohl das Start- als auch das End-Tag sind erforderlich.</td>
    </tr>
    <tr>
      <th scope="row">Zulässige Elternelemente</th>
      <td>
        Jedes Element, das
        <a href="/de/docs/Web/HTML/Guides/Content_categories#metadata_content"
          >Metadateninhalt</a
        >,
        <a href="/de/docs/Web/HTML/Guides/Content_categories#phrasing_content"
          >Formulierungsinhalt</a
        > oder
        <a
          href="/de/docs/Web/HTML/Guides/Content_categories#script-supporting_elements"
          >skriptunterstützende Elemente</a
        > zulässt. Auch als Kind eines {{HTMLElement("colgroup")}}-Elements
        zulässig, das <em>kein</em>
        <a href="/de/docs/Web/HTML/Reference/Elements/colgroup#span"><code>span</code></a>-Attribut
        hat.
      </td>
    </tr>
    <tr>
      <th scope="row">Implizite ARIA-Rolle</th>
      <td>
        <a href="https://w3c.github.io/html-aria/#dfn-no-corresponding-role"
          >Keine entsprechende Rolle</a
        >
      </td>
    </tr>
    <tr>
      <th scope="row">Zulässige ARIA-Rollen</th>
      <td>Keine <code>role</code> zulässig</td>
    </tr>
    <tr>
      <th scope="row">DOM-Schnittstelle</th>
      <td>[`HTMLTemplateElement`](/de/docs/Web/API/HTMLTemplateElement)</td>
    </tr>
  </tbody>
</table>

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- HTML-Attribute [`part`](/de/docs/Web/HTML/Reference/Global_attributes/part) und [`exportparts`](/de/docs/Web/HTML/Reference/Global_attributes/exportparts)
- HTML-Element {{HTMLElement("slot")}}
- CSS-Pseudoklassen {{CSSXref(":has-slotted")}}, {{CSSXref(":host")}}, {{CSSXref(":host_function", ":host()")}} und {{CSSXref(":host-context", ":host-context()")}}
- CSS-Pseudoelemente {{CSSXref("::part")}} und {{CSSXref("::slotted")}}
- Schnittstelle [`ShadowRoot`](/de/docs/Web/API/ShadowRoot)
- [Templates und Slots verwenden](/de/docs/Web/API/Web_components/Using_templates_and_slots)
- Modul [CSS-Scoping](/de/docs/Web/CSS/Guides/Scoping)
- [Deklaratives Shadow DOM (mit HTML)](/de/docs/Web/API/Web_components/Using_shadow_DOM#declaratively_with_html) in _Shadow DOM verwenden_
- [Deklaratives Shadow DOM](https://web.dev/articles/declarative-shadow-dom) auf web.dev (2023)
