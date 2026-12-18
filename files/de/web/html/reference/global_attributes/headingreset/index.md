---
title: Globales HTML-Attribut `headingreset`
short-title: headingreset
slug: Web/HTML/Reference/Global_attributes/headingreset
l10n:
  sourceCommit: 5ddc5e59411055f915a53fe524059a29a979d2f6
---

Das [globale Attribut](/de/docs/Web/HTML/Reference/Global_attributes) **`headingreset`** verhindert, dass sich die Werte von [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset) übergeordneter Elemente auf die [Überschriftenelemente](/de/docs/Web/HTML/Reference/Elements/Heading_Elements) innerhalb des Elements auswirken, für das es gesetzt ist.

## Werte

Dies ist ein {{Glossary("Boolean/HTML", "boolesches Attribut")}}; es wirkt, sobald es vorhanden ist. Ein zugewiesener Wert wird ignoriert. Daher haben `headingreset`, `headingreset=""` und `headingreset="false"` dieselbe Wirkung.

## Beschreibung

Wenn ein Browser die [Überschriftenebene](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset#description) eines Überschriftenelements berechnet, durchläuft er die Kette der übergeordneten Elemente und addiert die gefundenen [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset)-Werte. Das Attribut `headingreset` beendet diesen Durchlauf: Offsets, die für das Element selbst festgelegt sind, zählen weiterhin, aber Offsets weiter übergeordneter Elemente werden nicht berücksichtigt.

Verwenden Sie dieses Attribut für Inhalte, die nicht zur Struktur des umgebenden Dokuments gehören, etwa ein {{htmlelement("dialog")}}, ein Popover oder Markup, das aus einer anderen Quelle eingefügt wurde. Die Überschriften in diesen Inhalten werden dann nicht von Offsets der umgebenden Seite beeinflusst.

Wenn für ein Element sowohl `headingoffset` als auch `headingreset` gesetzt sind, gilt sein eigener Offset; alle Offsets übergeordneter Elemente werden verworfen.

## Beispiele

### Überschriftenebenen in einem Dialog zurücksetzen

In diesem Beispiel verschiebt `<section>` die Ebenen seiner Überschriften um `2`, sodass die Überschrift direkt darin auf Ebene 3 liegt. Für das Element `<dialog>` ist `headingreset` gesetzt. Daher wirkt sich der Offset des Abschnitts nicht auf die Überschrift im Dialog aus; sie bleibt auf Ebene 1:

```html
<section headingoffset="2">
  <h1>Level 3</h1>

  <dialog headingreset>
    <h1>Level 1</h1>
    <p>The offset of the section does not apply here.</p>
  </dialog>
</section>
```

### `headingreset` und `headingoffset` für dasselbe Element verwenden

In diesem Beispiel wirkt sich der äußere Offset von `3` nicht auf die Überschrift aus. Nur der Offset des Elements mit `headingreset` gilt, sodass die Überschrift auf Ebene 2 liegt:

```html
<div headingoffset="3">
  <div headingreset headingoffset="1">
    <h1>Level 2</h1>
  </div>
</div>
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`HTMLElement.headingReset`](/de/docs/Web/API/HTMLElement/headingReset), das dieses Attribut widerspiegelt
- Das globale Attribut [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset)
- Die Elemente [`<h1>`–`<h6>`](/de/docs/Web/HTML/Reference/Elements/Heading_Elements)
- Das Attribut [`aria-level`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-level)
