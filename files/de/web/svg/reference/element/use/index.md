---
title: <use>
slug: Web/SVG/Reference/Element/use
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

Das Element **`<use>`** entnimmt Knoten aus einem SVG-Dokument und dupliziert sie an anderer Stelle.
Die Wirkung ist dieselbe, als würden die Knoten tief in ein nicht zugängliches DOM geklont und anschließend an der Stelle des `<use>`-Elements eingefügt – ähnlich wie bei geklonten {{HTMLElement("template")}}-Elementen.

## Verwendungskontext

{{svginfo}}

## Attribute

### Globale Attribute

- [Kernattribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Ereignisattribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### ARIA-Attribute

- [ARIA-Attribute](/de/docs/Web/SVG/Reference/Attribute#aria_attributes)

### Spezifische Attribute

- {{SVGAttr("href")}}
  - : Die URL eines Elements oder Fragments, das dupliziert werden soll. Einzelheiten zu häufigen Fallstricken finden Sie unter [Hinweise zur Verwendung](#hinweise_zur_verwendung).<br/> _Wertetyp_: [**`<URL>`**](/de/docs/Web/SVG/Guides/Content_type#url); _Standardwert_: keiner; _Animierbar_: **ja**
- {{SVGAttr("xlink:href")}} {{deprecated_inline}}
  - : Eine [`<IRI>`](/de/docs/Web/SVG/Guides/Content_type#iri)-Referenz auf ein Element oder Fragment, das dupliziert werden soll. Wenn sowohl {{SVGAttr("href")}} als auch {{SVGAttr("xlink:href")}} vorhanden sind, wird der Wert von {{SVGAttr("href")}} verwendet.<br/> _Wertetyp_: [**`<IRI>`**](/de/docs/Web/SVG/Guides/Content_type#iri); _Standardwert_: keiner; _Animierbar_: **ja**
    > [!WARNING]
    > Seit SVG 2 ist das Attribut {{SVGAttr("xlink:href")}} zugunsten von {{SVGAttr("href")}} veraltet. Weitere Informationen finden Sie auf der Seite zu {{SVGAttr("xlink:href")}}.
- {{SVGAttr("x")}}
  - : Die x-Koordinate einer zusätzlichen abschließenden Verschiebung, die auf das `<use>`-Element angewendet wird.<br/> _Wertetyp_: [**`<coordinate>`**](/de/docs/Web/SVG/Guides/Content_type#coordinate); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("y")}}
  - : Die y-Koordinate einer zusätzlichen abschließenden Verschiebung, die auf das `<use>`-Element angewendet wird.<br/> _Wertetyp_: [**`<coordinate>`**](/de/docs/Web/SVG/Guides/Content_type#coordinate); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("width")}}
  - : Die Breite des `<use>`-Elements.<br/> _Wertetyp_: [**`<length>`**](/de/docs/Web/SVG/Guides/Content_type#length); _Standardwert_: `0`; _Animierbar_: **ja**
- {{SVGAttr("height")}}
  - : Die Höhe des `<use>`-Elements.<br/> _Wertetyp_: [**`<length>`**](/de/docs/Web/SVG/Guides/Content_type#length); _Standardwert_: `0`; _Animierbar_: **ja**

> [!NOTE]
> `width` und `height` haben bei `<use>`-Elementen keine Wirkung, sofern das referenzierte Element keinen [viewBox](/de/docs/Web/SVG/Reference/Attribute/viewBox) hat. Sie wirken sich also nur aus, wenn `<use>` auf ein `<svg>`- oder `<symbol>`-Element verweist.

> [!NOTE]
> Seit SVG 2 sind `x`, `y`, `width` und `height` _Geometrieeigenschaften_. Das bedeutet, dass diese Attribute für das Element auch als CSS-Eigenschaften verwendet werden können.

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle [`SVGUseElement`](/de/docs/Web/API/SVGUseElement).

## Beispiel

Das folgende Beispiel zeigt, wie Sie mit dem `<use>`-Element mehrere Kreise mit unterschiedlichen Füll- und Konturfarben zeichnen.

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 30 10" xmlns="http://www.w3.org/2000/svg">
  <circle id="myCircle" cx="5" cy="5" r="4" />
  <use href="#myCircle" x="10" fill="blue" />
  <use href="#myCircle" x="20" fill="white" stroke="red" />
</svg>
```

{{EmbedLiveSample('Example', 200, 200)}}

## Hinweise zur Verwendung

Die meisten Attribute auf `<use>` werden ignoriert, wenn das entsprechende Attribut bereits auf dem von `<use>` _referenzierten_ Element definiert ist. (Dies unterscheidet sich davon, wie CSS-Stilattribute zuvor in der Kaskade festgelegte Werte überschreiben.)
Wenn das referenzierte Element das entsprechende Attribut bereits definiert hat, können **nur** die Attribute {{SVGAttr("x")}}, {{SVGAttr("y")}}, {{SVGAttr("width")}}, {{SVGAttr("height")}} und {{SVGAttr("href")}} auf dem `<use>`-Element eine Wirkung haben, wie weiter unten beschrieben. _Alle anderen Attribute_, die auf dem referenzierten Element nicht gesetzt sind, **werden** jedoch auf das `<use>`-Element angewendet.

Da die geklonten Knoten nicht zugänglich sind, ist Vorsicht geboten, wenn Sie ein `<use>`-Element und seine geklonten Nachfahren mit [CSS](/de/docs/Web/CSS) gestalten. Es ist nicht garantiert, dass CSS-Eigenschaften vom geklonten DOM geerbt werden, es sei denn, Sie fordern dies ausdrücklich mithilfe der [CSS-Vererbung](/de/docs/Web/CSS/Guides/Cascade/Inheritance) an.

Aus Sicherheitsgründen können Browser die [Same-Origin-Policy](/de/docs/Web/Security/Defenses/Same-origin_policy) auf `<use>`-Elemente anwenden und das Laden einer URL einer anderen Origin im Attribut {{SVGAttr("href")}} verweigern. Derzeit gibt es keine definierte Möglichkeit, eine Cross-Origin-Richtlinie für `<use>`-Elemente festzulegen.

### Ressourcen aus externen Dateien über `<use>` laden

Sie können Knoten aus einer externen SVG-Datei über das `<use>`-Element laden, indem Sie den Pfad zur Datei angeben, gefolgt von einem URL-Fragment, das auf die `id` des zu ladenden Knotens verweist:

```html
<svg>
  <use href="../assets/my-svg.svg#my-fragment"></use>
</svg>
```

Früher war das URL-Fragment immer erforderlich, selbst wenn Sie das gesamte SVG-Dokument laden wollten. In diesem Fall erhielt das SVG-Wurzelelement eine `id`:

```html
<svg xmlns="http://www.w3.org/2000/svg" id="my-fragment">
  <circle cx="150" cy="100" r="80" fill="green" />
</svg>
```

Moderne Implementierungen wurden jedoch so aktualisiert, dass Sie auf das gesamte externe Dokument ohne URL-Fragment verweisen können, wenn Sie es vollständig laden möchten. Eine `id` auf dem Wurzelelement des SVG-Dokuments ist dann nicht mehr erforderlich:

```html
<svg>
  <use href="../assets/my-svg.svg"></use>
</svg>
```

Informationen zur Browser-Unterstützung finden Sie in der Tabelle zur [Browser-Kompatibilität](#browser-kompatibilität).

### Ressourcen aus Daten-URIs über `<use>` laden

Das Laden von Ressourcen über Daten-URIs im Attribut `href` ist aus Sicherheitsgründen veraltet. Dies gilt für `<use href="data:..."` und auch dann, wenn `href` mit der Methode [`set`](/de/docs/Web/SVG/Reference/Element/set) oder [`setAttribute`](/de/docs/Web/API/Element/setAttribute) gesetzt wird.

Informationen zur Browser-Unterstützung finden Sie auch hier in der Tabelle zur [Browser-Kompatibilität](#browser-kompatibilität).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
