---
title: Globales HTML-Attribut `headingreset`
short-title: headingreset
slug: Web/HTML/Reference/Global_attributes/headingreset
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

Das **globale Attribut `headingreset`** verhindert, dass sich die Werte von [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset) auf übergeordneten Elementen auf die [Überschriftenelemente](/de/docs/Web/HTML/Reference/Elements/Heading_Elements) innerhalb des Elements auswirken, für das es gesetzt ist. Es gehört zu den [globalen Attributen](/de/docs/Web/HTML/Reference/Global_attributes).

## Werte

Dies ist ein {{Glossary("Boolean/HTML", "boolesches Attribut")}}; es ist wirksam, sobald es vorhanden ist. Ein zugewiesener Wert wird ignoriert. Daher haben `headingreset`, `headingreset=""` und `headingreset="false"` alle dieselbe Wirkung.

## Beschreibung

Wenn ein Browser die [Überschriftenebene](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset#description) eines Überschriftenelements berechnet, durchläuft er die Kette der übergeordneten Elemente und addiert die gefundenen [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset)-Werte. Das Attribut `headingreset` beendet diesen Durchlauf: Ein Offset auf dem Element selbst wird weiterhin berücksichtigt, Offsets von darüberliegenden Elementen jedoch nicht.

Verwenden Sie dieses Attribut für Inhalte, die nicht zur Struktur des umgebenden Dokuments gehören, etwa für ein {{htmlelement("dialog")}}, ein Popover oder aus einer anderen Quelle eingefügtes Markup. Die Überschriften darin erhalten dann die Ebene, die ihrem Elementnamen entspricht.

Wenn ein Element sowohl `headingoffset` als auch `headingreset` trägt, wird sein eigener Offset angewendet; alle Offsets darüber werden verworfen.

## Beispiele

### Überschriftenebenen in einem Dialog zurücksetzen

In diesem Beispiel verschiebt das `<section>`-Element die Ebene seiner Überschriften um `2`. Die Überschrift direkt darin befindet sich daher auf Ebene 3. Das `<dialog>`-Element trägt `headingreset`. Deshalb wirkt sich der Offset des Abschnitts nicht auf die Überschrift im Dialog aus; sie bleibt auf Ebene 1:

```html
<section headingoffset="2">
  <h1>Level 3</h1>

  <dialog headingreset>
    <h1>Level 1</h1>
    <p>The offset of the section does not apply here.</p>
  </dialog>
</section>
```

### `headingreset` und `headingoffset` auf demselben Element verwenden

In diesem Beispiel wirkt sich der äußere Offset von `3` nicht auf die Überschrift aus. Nur der Offset auf dem Element mit `headingreset` wird angewendet. Die Überschrift befindet sich daher auf Ebene 2:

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

- Globales Attribut [`headingoffset`](/de/docs/Web/HTML/Reference/Global_attributes/headingoffset)
- Elemente [`<h1>`–`<h6>`](/de/docs/Web/HTML/Reference/Elements/Heading_Elements)
- Attribut [`aria-level`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-level)
