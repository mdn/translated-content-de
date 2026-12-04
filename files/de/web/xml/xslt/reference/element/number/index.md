---
title: <xsl:number>
slug: Web/XML/XSLT/Reference/Element/number
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

Das Element `<xsl:number>` nummeriert Elemente fortlaufend. Es kann auch verwendet werden, um eine Zahl schnell zu formatieren.

## Syntax

```xml
<xsl:number
  count=EXPRESSION
  level="single" | "multiple" | "any"
  from=EXPRESSION
  value=EXPRESSION
  format=FORMAT-STRING
  lang=XML:LANG-CODE
  letter-value="alphabetic" | "traditional"
  grouping-separator=CHARACTER
  grouping-size=NUMBER  />
```

### Erforderliche Attribute

Keine.

### Optionale Attribute

- `count`
  - : Gibt mithilfe eines XPath-Ausdrucks an, was im Quellbaum fortlaufend nummeriert werden soll.
- `level`
  - : Legt fest, wie die Ebenen des Quellbaums bei der Erstellung fortlaufender Nummern berücksichtigt werden. Es gibt drei gültige Werte: `single`, `multiple` und `any`. Der Standardwert ist `single`:
    - `single`
      - : Nummeriert Geschwisterknoten fortlaufend, wie etwa die Einträge einer Liste. Der Prozessor sucht auf der Achse [`ancestor-or-self`](/de/docs/Web/XML/XPath/Reference/Axes#ancestor-or-self) den ersten Knoten, der dem Attribut `count` entspricht. Anschließend zählt er diesen Knoten und alle ihm vorausgehenden Geschwisterknoten, die ebenfalls `count` entsprechen. Falls das Attribut `from` angegeben ist, endet die Zählung bei einem entsprechenden Treffer. Wird kein Treffer gefunden, ist die Sequenz eine leere Liste.
    - `multiple`
      - : Nummeriert Knoten als zusammengesetzte Sequenz, die die hierarchische Position des Knotens widerspiegelt, z. B. 1.2.2.5. (Das verschachtelte Format kann mit dem Attribut `format` angegeben werden, z. B. A.1.1.) Der Prozessor betrachtet alle [`Vorfahren`](/de/docs/Web/XML/XPath/Reference/Axes#ancestor) des aktuellen Knotens sowie den aktuellen Knoten selbst. Falls das Attribut `from` angegeben ist, endet die Betrachtung bei einem entsprechenden Treffer. Für jeden Knoten in dieser Liste, der dem Attribut `count` entspricht, zählt der Prozessor die vorausgehenden Geschwisterknoten, die ebenfalls entsprechen, und addiert eins für den Knoten selbst. Wird kein Treffer gefunden, ist die Sequenz eine leere Liste.
    - `any` (Derzeit nicht unterstützt.)
      - : Nummeriert alle entsprechenden Knoten unabhängig von ihrer Ebene fortlaufend. Dabei werden die Achsen [`ancestor`](/de/docs/Web/XML/XPath/Reference/Axes#ancestor), [`self`](/de/docs/Web/XML/XPath/Reference/Axes#self) und [`preceding`](/de/docs/Web/XML/XPath/Reference/Axes#preceding) berücksichtigt. Der Prozessor beginnt beim aktuellen Knoten und durchläuft die Knoten in umgekehrter Dokumentreihenfolge. Er stoppt, wenn ein Knoten dem Attribut `from` entspricht. Wird kein Knoten gefunden, der dem Attribut `count` entspricht, ist die Sequenz eine leere Liste. Diese Ebene wird derzeit nicht unterstützt.

- `from`
  - : Gibt an, wo die Nummerierung beginnen oder neu beginnen soll. Die Sequenz beginnt mit dem ersten Nachfahren des Knotens, der dem Attribut `from` entspricht.
- `value`
  - : Wendet ein angegebenes Format auf eine Zahl an. Damit lässt sich eine vom Benutzer vorgegebene Zahl – im Gegensatz zur Nummer eines Knotens in einer Sequenz – schnell in einem der Standardformate von `<xsl:number>` formatieren.
- `format`
  - : Legt das Format der erzeugten Zahl fest:
    - `format="1"`
      - : `1 2 3 . . .` (Dies ist das einzige derzeit unterstützte Format.)
    - `format="01"`
      - : `01 02 03 . . . 09 10 11 . . .`
    - `format="a"`
      - : `a b c . . .y z aa ab . . .`
    - `format="A"`
      - : `A B C . . . Y Z AA AB . . .`
    - `format="i"`
      - : `i ii iii iv v . . .`
    - `format="I"`
      - : `I II III IV V . . .`

- `lang` (Derzeit nicht unterstützt.)
  - : Gibt an, welches Alphabet für Nummerierungsformate mit Buchstaben verwendet werden soll.
- `letter-value`
  - : Unterscheidet zwischen Nummerierungssequenzen, die Buchstaben verwenden. Einige Sprachen haben mehrere Nummerierungssysteme mit Buchstaben. Wenn beide Systeme mit demselben Zeichen beginnen, kann eine Mehrdeutigkeit entstehen. Dieses Attribut kann den Wert `alphabetic` oder `traditional` haben. Der Standardwert ist `alphabetic`.
- `grouping-separator`
  - : Gibt an, welches Zeichen als Trennzeichen für Zifferngruppen (z. B. Tausendergruppen) verwendet werden soll. Der Standardwert ist das Komma (`,`).
- `grouping-size`
  - : Gibt die Anzahl der Ziffern einer Zifferngruppe an. Der Standardwert ist `3`.

### Typ

Anweisung; erscheint innerhalb eines Templates.

## Spezifikationen

XSLT, Abschnitt 7.7

## Gecko-Unterstützung

Teilweise Unterstützung. Siehe die Anmerkungen oben.
