---
title: "HTMLElement: headingOffset-Eigenschaft"
short-title: headingOffset
slug: Web/API/HTMLElement/headingOffset
l10n:
  sourceCommit: 5ddc5e59411055f915a53fe524059a29a979d2f6
---

{{APIRef("HTML DOM")}}

Die Eigenschaft **`headingOffset`** der Schnittstelle [`HTMLElement`](/de/docs/Web/API/HTMLElement) gibt an, um wie viele Stufen das Element die [berechnete Überschriftenebene](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset#description) der darin enthaltenen [Überschriftenelemente](/de/docs/Web/HTML/Reference/Elements/Heading_Elements) erhöht.

Sie spiegelt den Wert des globalen HTML-Attributs [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset) wider.

## Wert

Eine Zahl von `0` bis einschließlich `8`.

Die Eigenschaft gibt `0` zurück, wenn das Attribut fehlt oder sein Wert nicht als nicht negative Ganzzahl interpretiert werden kann. Ist der Attributwert größer als `8`, gibt die Eigenschaft `8` zurück.

Wenn Sie die Eigenschaft setzen, erhält das Attribut die angegebene Zahl – auch wenn sie größer als `8` ist. Ist die Zahl negativ, wird das Attribut stattdessen auf `0` gesetzt. Beim anschließenden Auslesen gibt die Eigenschaft dennoch höchstens `8` zurück.

## Beschreibung

Mit Überschriften-Offsets können Sie wiederverwendbare Inhalte wie eine Karte oder einen Artikel schreiben, dessen Hauptüberschrift ein `<h1>` ist. Ein Offset auf einem Element, das den Inhalt umschließt, ermöglicht es, diesen an beliebiger Stelle innerhalb einer Seite einzusetzen: Seine Überschriften werden dabei entsprechend neu eingeordnet. Die so ermittelte Ebene jeder Überschrift ist ihre berechnete Überschriftenebene. Sie bestimmt die Standardformatierung der Überschriften und wird sowohl für den Abgleich mit der Pseudoklasse {{cssxref(":heading_function", ":heading()")}} als auch für die Überschriftenebene verwendet, die {{Glossary("screen_reader", "Screenreader")}} ausgeben.

Das Setzen der Eigenschaft per Skript ist nützlich, wenn Ihr Code solche Inhalte in die Seite einfügt. Beispielsweise kann ein Skript, das nach einer `<h2>`-Überschrift einen Artikel einfügt, `headingOffset` auf dem Container des Artikels auf `2` setzen. Dadurch wird das `<h1>` des Artikels zu einer Überschrift der Ebene 3.

Der Wert von `headingOffset` ist der auf diesem Element festgelegte Offset, nicht die berechnete Überschriftenebene.

Wie der Browser die Offsets zur berechneten Überschriftenebene jeder Überschrift addiert, ist beim Attribut [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset) beschrieben.

## Beispiele

### Überschriften-Offset eines Abschnitts ändern

In diesem Beispiel erhöhen zwei Schaltflächen den Überschriften-Offset eines {{htmlelement("section")}}-Elements beziehungsweise setzen ihn zurück. Bei jeder Änderung des Offsets protokolliert das Beispiel sowohl den Wert der Eigenschaft als auch den Wert des Attributs.

#### HTML

Der Abschnitt enthält eine `<h1>`-Überschrift, deren berechnete Überschriftenebene anfangs 1 ist.

```html
<section id="section">
  <h1>Section title</h1>
</section>
<button id="increase">Increase offset</button>
<button id="reset">Reset offset</button>
<pre id="log"></pre>
```

#### JavaScript

Die Funktion `logOffset()` schreibt den aktuellen Wert von `headingOffset` und den Wert des Attributs `headingoffset` in das Protokoll. Die Schaltfläche „Offset erhöhen“ addiert `1` zu `headingOffset`, und die Schaltfläche „Offset zurücksetzen“ setzt den Wert auf `0`.

```js
const section = document.getElementById("section");
const log = document.getElementById("log");

function logOffset() {
  log.textContent = `headingOffset: ${section.headingOffset}\n`;
  log.textContent += `headingoffset attribute: ${section.getAttribute("headingoffset")}`;
}

if ("headingOffset" in section) {
  document.getElementById("increase").addEventListener("click", () => {
    section.headingOffset += 1;
    logOffset();
  });

  document.getElementById("reset").addEventListener("click", () => {
    section.headingOffset = 0;
    logOffset();
  });

  logOffset();
} else {
  log.textContent = "headingOffset is not supported in this browser.";
}
```

#### Ergebnis

Klicken Sie auf „Offset erhöhen“, um die berechnete Überschriftenebene der `<h1>`-Überschrift zu erhöhen. Mit steigender Ebene wird die Überschrift kleiner, da die Standardschriftgröße des Browsers für eine Überschrift von ihrer berechneten Überschriftenebene abhängt. Die Standardformatierung der HTML-Spezifikation weist Überschriften der Ebenen 6 bis 9 dieselbe Schriftgröße zu. Daher wird die Überschrift nach fünf Klicks nicht mehr kleiner.

Nach acht Klicks gibt die Eigenschaft `8` zurück. Ein weiterer Klick setzt das Attribut auf `9`, weil der Code zum aktuellen Wert `8` den Wert `1` addiert. Die Eigenschaft gibt weiterhin `8` zurück, da ihr Rückgabewert nie größer als `8` ist.

{{EmbedLiveSample("Changing the heading offset of a section", "100%", 250)}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`HTMLElement.headingReset`](/de/docs/Web/API/HTMLElement/headingReset)
- Globales HTML-Attribut [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset)
- Elemente [`<h1>`–`<h6>`](/de/docs/Web/HTML/Reference/Elements/Heading_Elements)
