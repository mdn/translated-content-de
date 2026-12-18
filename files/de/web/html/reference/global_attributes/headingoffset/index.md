---
title: Globales HTML-Attribut `headingoffset`
short-title: headingoffset
slug: Web/HTML/Reference/Global_attributes/headingoffset
l10n:
  sourceCommit: 5ddc5e59411055f915a53fe524059a29a979d2f6
---

Das [globale Attribut](/de/docs/Web/HTML/Reference/Global_attributes) **`headingoffset`** erhöht die berechnete Überschriftenebene der [Überschriftenelemente](/de/docs/Web/HTML/Reference/Elements/Heading_Elements) innerhalb des Elements, auf dem es gesetzt ist, ohne die dafür verwendeten Elemente zu ändern.

## Werte

Eine gültige nicht negative Ganzzahl von `0` bis einschließlich `8`. Ein Wert, der nicht als nicht negative Ganzzahl interpretiert werden kann, wird wie ein Offset von `0` behandelt.

## Beschreibung

Jedes Überschriftenelement hat eine **berechnete Überschriftenebene**. Assistive Technologien geben den Wert von [`aria-level`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-level) einer Überschrift aus, falls er vorhanden ist, andernfalls ihre berechnete Überschriftenebene. Ohne `headingoffset` entspricht die berechnete Überschriftenebene der Zahl im Elementnamen: `1` für [`<h1>`](/de/docs/Web/HTML/Reference/Elements/Heading_Elements), `2` für `<h2>` und so weiter.

Das Attribut `headingoffset` wird zu dieser Zahl addiert. Um den Offset einer Überschrift zu ermitteln, beginnt der Browser beim Überschriftenelement selbst, durchläuft dessen Vorfahren – auch über Shadow-DOM-Grenzen hinweg bis zum Shadow-Host – und addiert alle gefundenen `headingoffset`-Werte. Die Offsets summieren sich: Ein `<h1>` innerhalb eines Elements mit `headingoffset="1"`, das sich wiederum innerhalb eines Elements mit `headingoffset="2"` befindet, hat die berechnete Überschriftenebene 4.

Da die Suche beim Überschriftenelement beginnt, zählt auch ein Offset auf der Überschrift selbst: `<h1 headingoffset="2">` hat die berechnete Überschriftenebene 3.

Die Suche endet beim ersten Element mit dem Attribut [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset), nachdem dessen eigener `headingoffset`-Wert addiert wurde.

Die berechnete Überschriftenebene überschreitet nie `9`, auch wenn die Summe der Offsets höher ist. Da HTML keine Überschriftenelemente oberhalb von `<h6>` hat, können die berechneten Überschriftenebenen 7, 8 und 9 nur durch das Attribut `headingoffset` entstehen. Auch das Attribut `aria-level` kann einer Überschrift eine Ebene über 6 zuweisen; es legt jedoch die ausgegebene Ebene fest, nicht die berechnete Überschriftenebene.

Dieses Attribut wirkt sich nur auf die berechnete Überschriftenebene aus. Es ändert nicht:

- den Namen des Elements; CSS-Selektoren wie `h1` stimmen also weiterhin überein;
- die [ARIA-Rolle](/de/docs/Web/Accessibility/ARIA/Reference/Roles/heading_role) des Elements, die `heading` bleibt;
- ein explizit gesetztes Attribut `aria-level` auf der Überschrift, dessen Wert assistive Technologien anstelle der berechneten Überschriftenebene ausgeben.

Da die Standardstile des Browsers für Überschriften die berechnete Überschriftenebene verwenden, verändert ein Offset die standardmäßige Schriftgröße und die Außenabstände einer Überschrift. Beispielsweise erhält ein `<h1>` mit der berechneten Überschriftenebene 2 dieselben Standardstile wie ein `<h2>`.

Da sich der Offset aus der Überschrift und ihren Vorfahren ergibt, kann eine wiederverwendbare Komponente stets dasselbe Markup für ihre Überschrift verwenden, etwa ein `<h1>` für ihren Titel. Sie können dieses Markup dann auf jeder Ebene einer Seite verwenden, ohne die Überschriften der Komponente zu ändern. Dadurch vermeiden Sie auch das Barrierefreiheitsproblem, das entsteht, wenn ein Überschriftenelement wegen seiner Schriftgröße ausgewählt wird.

## Barrierefreiheit

Personen, die Screenreader verwenden, navigieren anhand von Überschriften und verlassen sich auf deren Ebenen, um die Struktur einer Seite zu verstehen. Verwenden Sie `headingoffset`, damit diese Ebenen der visuellen Struktur der Seite entsprechen, und überprüfen Sie das Ergebnis mit einem Screenreader oder dem Barrierefreiheits-Inspektor des Browsers.

In Browsern, die dieses Attribut nicht unterstützen, behalten Überschriften die durch ihren Elementnamen vorgegebene Ebene. Das Markup muss daher auch ohne den Offset sinnvoll sein.

## Beispiele

### Überschriften in einer Komponente verschieben

In diesem Beispiel wird dieselbe Komponentenstruktur zweimal verwendet: ein `<article>` mit einem `<h1>`-Titel. Die zweite Komponente ist in eine `<section>` eingebettet, die ihre Überschriften um eine Ebene verschiebt.

```html
<h1>Insect guide</h1>

<article>
  <h1>Beetles</h1>
  <p>A beetle has a hardened forewing.</p>
</article>

<section headingoffset="1">
  <h1>Appendix</h1>
  <article>
    <h1>Beetles, revisited</h1>
    <p>The same component, one level deeper.</p>
  </article>
</section>
```

Die berechneten Überschriftenebenen sind:

- `Insect guide`: Ebene 1
- `Beetles`: Ebene 1
- `Appendix`: Ebene 2
- `Beetles, revisited`: Ebene 2

### Offsets summieren

Offsets verschachtelter Elemente werden addiert. Daher hat dieses `<h2>` die berechnete Überschriftenebene 5:

```html
<article headingoffset="1">
  <section headingoffset="2">
    <h2>Level 5</h2>
  </section>
</article>
```

### Offset begrenzen

Ein Element mit dem Attribut [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset) verhindert, dass die Offsets seiner Vorfahren auf seine Nachkommen angewendet werden. Das ist nützlich für Inhalte, die nicht Teil der umgebenden Dokumentstruktur sind, beispielsweise einen Dialog:

```html
<section headingoffset="2">
  <h1>Level 3</h1>

  <dialog headingreset>
    <h1>Level 1</h1>
  </dialog>
</section>
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`HTMLElement.headingOffset`](/de/docs/Web/API/HTMLElement/headingOffset), das dieses Attribut widerspiegelt
- Globales Attribut [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset)
- Elemente [`<h1>`–`<h6>`](/de/docs/Web/HTML/Reference/Elements/Heading_Elements)
- Attribut [`aria-level`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-level)
- [ARIA: Rolle `heading`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/heading_role)
