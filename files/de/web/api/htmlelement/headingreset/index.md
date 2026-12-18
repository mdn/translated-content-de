---
title: "HTMLElement: Eigenschaft headingReset"
short-title: headingReset
slug: Web/API/HTMLElement/headingReset
l10n:
  sourceCommit: 5ddc5e59411055f915a53fe524059a29a979d2f6
---

{{APIRef("HTML DOM")}}

Die Eigenschaft **`headingReset`** der Schnittstelle [`HTMLElement`](/de/docs/Web/API/HTMLElement) gibt an, ob das Element verhindert, dass sich die Überschriften-Offsets seiner Vorfahren auf die darin enthaltenen [Überschriftenelemente](/de/docs/Web/HTML/Reference/Elements/Heading_Elements) auswirken.

Sie spiegelt den Wert des globalen HTML-Attributs [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset) wider.

## Wert

Ein boolescher Wert.

Die Eigenschaft ist `true`, wenn das Element das Attribut `headingreset` hat, andernfalls `false`. Wenn Sie sie auf `true` setzen, wird das Attribut hinzugefügt; wenn Sie sie auf `false` setzen, wird es entfernt.

## Beschreibung

Das Zurücksetzen von Überschriften-Offsets ist für Inhalte nützlich, die nicht zur Struktur des umgebenden Dokuments gehören, etwa ein {{htmlelement("dialog")}}, ein Popover oder Markup, das aus einer anderen Quelle eingefügt wurde. Die Überschriften in solchen Inhalten werden dann unabhängig davon, wo die Inhalte auf der Seite platziert werden, nicht von den Offsets der umgebenden Seite beeinflusst.

Das Setzen der Eigenschaft per Skript ist nützlich, wenn Ihr Code solche Inhalte erstellt oder verschiebt und nicht wissen kann, wo auf der Seite sie schließlich erscheinen. Beispielsweise kann ein [benutzerdefiniertes Element](/de/docs/Web/API/Web_components/Using_custom_elements), das in seinem [Shadow DOM](/de/docs/Web/API/Web_components/Using_shadow_DOM) einen Dialog erstellt, `headingReset` für den Dialog setzen. Ohne das Zurücksetzen würden die Überschriften des Dialogs die Offsets der Seite um das benutzerdefinierte Element übernehmen. Das liegt daran, dass der Browser Überschriften-Offsets auch über die Grenze zwischen einem Shadow DOM und der Seite hinweg addiert.

Wenn `headingReset` `true` ist, wirken sich die Offsets, die für Vorfahren mit dem Attribut [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset) festgelegt sind, nicht auf die Überschriften innerhalb des Elements aus. Ein Offset, der für das Element selbst festgelegt ist, gilt weiterhin.

## Beispiele

### Überschriften-Offsets für ein Panel zurücksetzen

In diesem Beispiel wird mit einem Kontrollkästchen `headingReset` für ein Panel ein- und ausgeschaltet.

#### HTML

Der Abschnitt hat einen `headingoffset` von `2`. Daher beginnt die `<h1>`-Überschrift innerhalb des Panels auf einer [berechneten Überschriftenebene](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset#description) von 3.

```html
<section headingoffset="2">
  <h1>Section title</h1>
  <div id="panel">
    <h1>Panel title</h1>
  </div>
</section>
<label>
  <input type="checkbox" id="reset" />
  Reset heading offsets for the panel
</label>
<pre id="log"></pre>
```

#### JavaScript

Wenn sich der Zustand des Kontrollkästchens ändert, setzt der Code `headingReset` für das Panel entsprechend dem Zustand des Kontrollkästchens. Anschließend gibt er den Wert der Eigenschaft und die Information aus, ob das Panel das Attribut `headingreset` hat.

```js
const panel = document.getElementById("panel");
const checkbox = document.getElementById("reset");
const log = document.getElementById("log");

function logReset() {
  log.textContent = `headingReset: ${panel.headingReset}\n`;
  log.textContent += `has headingreset attribute: ${panel.hasAttribute("headingreset")}`;
}

if ("headingReset" in panel) {
  checkbox.addEventListener("change", () => {
    panel.headingReset = checkbox.checked;
    logReset();
  });

  logReset();
} else {
  log.textContent = "headingReset is not supported in this browser.";
}
```

#### Ergebnis

Aktivieren Sie das Kontrollkästchen, damit sich der Offset des Abschnitts nicht mehr auf das Panel auswirkt. Die berechnete Überschriftenebene des Paneltitels ändert sich dadurch von 3 auf 1; auch seine Größe sollte sich sichtbar ändern.

{{EmbedLiveSample("Resetting heading offsets for a panel", "100%", 250)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`HTMLElement.headingOffset`](/de/docs/Web/API/HTMLElement/headingOffset)
- Globales HTML-Attribut [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset)
- Elemente [`<h1>`–`<h6>`](/de/docs/Web/HTML/Reference/Elements/Heading_Elements)
