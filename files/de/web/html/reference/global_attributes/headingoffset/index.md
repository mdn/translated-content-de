---
title: Globales HTML-Attribut `headingoffset`
short-title: headingoffset
slug: Web/HTML/Reference/Global_attributes/headingoffset
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

Das [globale Attribut](/de/docs/Web/HTML/Reference/Global_attributes) **`headingoffset`** erhöht die berechnete Überschriftenebene der [Überschriftenelemente](/de/docs/Web/HTML/Reference/Elements/Heading_Elements) innerhalb des Elements, für das es gesetzt ist, ohne die dafür verwendeten Elemente zu ändern.

## Werte

Eine gültige nicht negative Ganzzahl von `0` bis einschließlich `8`. Ein Wert, der nicht als nicht negative Ganzzahl interpretiert werden kann, wird als Versatz von `0` behandelt.

## Beschreibung

Jedes Überschriftenelement hat eine **berechnete Überschriftenebene**. Diese Ebene wird Nutzern durch unterstützende Technologien vermittelt. Ohne `headingoffset` entspricht sie der Zahl im Namen des Elements: `1` für [`<h1>`](/de/docs/Web/HTML/Reference/Elements/Heading_Elements), `2` für `<h2>` und so weiter.

Das Attribut `headingoffset` wird zu dieser Zahl addiert. Um den Versatz einer Überschrift zu ermitteln, beginnt der Browser beim Überschriftenelement selbst und durchläuft dessen Vorfahren – auch über Shadow-Grenzen hinweg bis zum Shadow-Host. Dabei addiert er alle gefundenen `headingoffset`-Werte. Die Versätze summieren sich: Ein `<h1>` innerhalb eines Elements mit `headingoffset="1"`, das sich wiederum innerhalb eines Elements mit `headingoffset="2"` befindet, hat die berechnete Überschriftenebene 4.

Da die Suche beim Überschriftenelement beginnt, zählt auch ein Versatz auf der Überschrift selbst: `<h1 headingoffset="2">` hat die berechnete Überschriftenebene 3.

Die Suche endet beim ersten Element mit dem Attribut [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset), nachdem dessen eigener `headingoffset`-Wert addiert wurde.

Die berechnete Überschriftenebene überschreitet nie `9`, auch wenn die Summe der Versätze größer ist. Da HTML kein Überschriftenelement oberhalb von `<h6>` hat, können die Überschriftenebenen 7, 8 und 9 nur durch das Attribut `headingoffset` oder das Attribut [`aria-level`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-level) entstehen.

Dieses Attribut wirkt sich nur auf die berechnete Überschriftenebene aus. Folgendes ändert es nicht:

- Den Namen des Elements: CSS-Selektoren wie `h1` treffen weiterhin darauf zu, und die Standardformatierung der Überschrift bleibt unverändert.
- Die [ARIA-Rolle](/de/docs/Web/Accessibility/ARIA/Reference/Roles/heading_role) des Elements, die `heading` bleibt.
- Ein ausdrücklich auf der Überschrift gesetztes Attribut `aria-level`, das Vorrang vor der berechneten Überschriftenebene hat.

Da der Versatz von der Überschrift und ihren Vorfahren stammt, kann eine wiederverwendbare Komponente stets dieselbe Auszeichnung für ihre Überschrift verwenden, beispielsweise ein `<h1>` für ihren Titel. So können Sie dieselbe Auszeichnung an beliebiger Stelle in der Seitenhierarchie verwenden, ohne die Überschriften der Komponente zu bearbeiten. Dadurch vermeiden Sie auch das Barrierefreiheitsproblem, das entsteht, wenn ein Überschriftenelement wegen seiner Schriftgröße ausgewählt wird.

## Barrierefreiheit

Nutzer von Screenreadern navigieren anhand von Überschriften und verlassen sich auf deren Ebenen, um die Struktur einer Seite zu verstehen. Verwenden Sie `headingoffset`, damit diese Ebenen der visuellen Struktur der Seite entsprechen, und überprüfen Sie das Ergebnis mit einem Screenreader oder dem Barrierefreiheits-Inspektor des Browsers.

In Browsern, die dieses Attribut nicht unterstützen, behalten Überschriften die durch ihren Elementnamen festgelegte Ebene. Die Auszeichnung muss daher auch ohne den Versatz sinnvoll sein.

## Beispiele

### Überschriften in einer Komponente versetzen

In diesem Beispiel wird dieselbe Komponentenstruktur zweimal verwendet: ein `<article>` mit einem `<h1>`-Titel. Das zweite `<article>` ist in einem `<section>` verschachtelt, das seine Überschriften um eine Ebene versetzt.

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

### Versätze summieren

Versätze verschachtelter Elemente werden addiert. Dieses `<h2>` hat daher die berechnete Überschriftenebene 5:

```html
<article headingoffset="1">
  <section headingoffset="2">
    <h2>Level 5</h2>
  </section>
</article>
```

### Den Versatz begrenzen

Ein Element mit dem Attribut [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset) verhindert, dass die Versätze seiner Vorfahren auf seine Nachfahren angewendet werden. Das ist nützlich für Inhalte, die nicht zur umgebenden Dokumentstruktur gehören, etwa einen Dialog:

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

- Globales Attribut [`headingreset`](/de/docs/Web/HTML/Reference/Global_attributes/headingreset)
- Elemente [`<h1>`–`<h6>`](/de/docs/Web/HTML/Reference/Elements/Heading_Elements)
- Attribut [`aria-level`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-level)
- [ARIA: Rolle heading](/de/docs/Web/Accessibility/ARIA/Reference/Roles/heading_role)
