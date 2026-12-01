---
title: CSS-Wertfunktionen
short-title: Functions
slug: Web/CSS/Reference/Values/Functions
l10n:
  sourceCommit: 8ccbb2a6a7f6df549f6e594c420051b3caa145e9
---

**CSS-Wertfunktionen** sind Ausdrücke, die spezielle Datenverarbeitungen oder Berechnungen ausführen und einen [CSS-Wert](/de/docs/Web/CSS/Guides/Values_and_units) für eine [CSS](/de/docs/Web/CSS)-Eigenschaft zurückgeben. CSS-Wertfunktionen stellen komplexere [Datentypen](/de/docs/Web/CSS/Reference/Values/Data_types) dar und können Eingabeargumente verwenden, um den Rückgabewert zu berechnen.

## Syntax

```plain
selector {
  property: function([argument]? [, argument]!);
}
```

Die Wertsyntax beginnt mit dem **Namen der Funktion**, gefolgt von einer öffnenden Klammer `(`. Danach folgen die Argumente; eine schließende Klammer `)` beendet die Funktion.

Funktionen können mehrere Argumente annehmen, die ähnlich wie CSS-Eigenschaftswerte formatiert sind. Leerraum innerhalb der Klammern ist zulässig, aber optional. In manchen Funktionsschreibweisen werden mehrere Argumente durch Kommas getrennt, in anderen durch Leerzeichen.

> [!NOTE]
> CSS-Wertfunktionen werden als Eigenschaftswerte verwendet und sollten nicht mit Pseudoklassen verwechselt werden. [Funktionale Pseudoklassen](/de/docs/Web/CSS/Reference/Selectors/Pseudo-classes#functional_pseudo-classes), [sprachbezogene Pseudoklassen](/de/docs/Web/CSS/Reference/Selectors/Pseudo-classes#linguistic_pseudo-classes) und mehrere [baumstrukturelle Pseudoklassen](/de/docs/Web/CSS/Reference/Selectors/Pseudo-classes#tree-structural_pseudo-classes) benötigen Parameterwerte, sind aber keine Wertfunktionen. Auch bedingte At-Regeln sind keine Wertfunktionen; dort dienen die Klammern zur Gruppierung.

## Transformationsfunktionen

Der CSS-[Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) {{CSSxRef("&lt;transform-function&gt;")}} stellt eine Transformation des Erscheinungsbilds dar. Er wird als Wert der Eigenschaft {{CSSxRef("transform")}} verwendet.

### Verschiebungsfunktionen

- {{CSSxRef("transform-function/translateX", "translateX()")}}
  - : Verschiebt ein Element horizontal.
- {{CSSxRef("transform-function/translateY", "translateY()")}}
  - : Verschiebt ein Element vertikal.
- {{CSSxRef("transform-function/translateZ", "translateZ()")}}
  - : Verschiebt ein Element entlang der z-Achse.
- {{CSSxRef("transform-function/translate", "translate()")}}
  - : Verschiebt ein Element in der 2D-Ebene.
- {{CSSxRef("transform-function/translate3d", "translate3d()")}}
  - : Verschiebt ein Element im 3D-Raum.

### Rotationsfunktionen

- {{CSSxRef("transform-function/rotateX", "rotateX()")}}
  - : Dreht ein Element um die horizontale Achse.
- {{CSSxRef("transform-function/rotateY", "rotateY()")}}
  - : Dreht ein Element um die vertikale Achse.
- {{CSSxRef("transform-function/rotateZ", "rotateZ()")}}
  - : Dreht ein Element um die z-Achse.
- {{CSSxRef("transform-function/rotate", "rotate()")}}
  - : Dreht ein Element um einen festen Punkt in der 2D-Ebene.
- {{CSSxRef("transform-function/rotate3d", "rotate3d()")}}
  - : Dreht ein Element um eine feste Achse im 3D-Raum.

### Skalierungsfunktionen

- {{CSSxRef("transform-function/scaleX", "scaleX()")}}
  - : Vergrößert oder verkleinert ein Element horizontal.
- {{CSSxRef("transform-function/scaleY", "scaleY()")}}
  - : Vergrößert oder verkleinert ein Element vertikal.
- {{CSSxRef("transform-function/scaleZ", "scaleZ()")}}
  - : Vergrößert oder verkleinert ein Element entlang der z-Achse.
- {{CSSxRef("transform-function/scale", "scale()")}}
  - : Vergrößert oder verkleinert ein Element in der 2D-Ebene.
- {{CSSxRef("transform-function/scale3d", "scale3d()")}}
  - : Vergrößert oder verkleinert ein Element im 3D-Raum.

### Scherungsfunktionen

- {{CSSxRef("transform-function/skewX", "skewX()")}}
  - : Schert ein Element in horizontaler Richtung.
- {{CSSxRef("transform-function/skewY", "skewY()")}}
  - : Schert ein Element in vertikaler Richtung.
- {{CSSxRef("transform-function/skew", "skew()")}}
  - : Schert ein Element in der 2D-Ebene.

### Matrixfunktionen

- {{CSSxRef("transform-function/matrix", "matrix()")}}
  - : Beschreibt eine homogene 2D-Transformationsmatrix.
- {{CSSxRef("transform-function/matrix3d", "matrix3d()")}}
  - : Beschreibt eine 3D-Transformation als homogene 4×4-Matrix.

### Perspektivfunktionen

- {{CSSxRef("transform-function/perspective", "perspective()")}}
  - : Legt den Abstand zwischen dem Betrachter und der z=0-Ebene fest.

## Mathematische Funktionen

Mit mathematischen Funktionen lassen sich numerische CSS-Werte als mathematische Ausdrücke schreiben.

Jede der folgenden Seiten enthält ausführliche Informationen zur Syntax der jeweiligen mathematischen Funktion, Daten zur Browser-Kompatibilität, Beispiele und mehr. Eine umfassende Einführung finden Sie unter [CSS-Mathematikfunktionen verwenden](/de/docs/Web/CSS/Guides/Values_and_units/Using_math_functions).

### Grundrechenarten

- {{cssxref("calc()")}}
  - : Führt grundlegende arithmetische Berechnungen mit numerischen Werten durch.
- {{cssxref("calc-size()")}}
  - : Führt Berechnungen mit intrinsischen Größenwerten wie `auto`, `fit-content` und `max-content` durch, die von `calc()` nicht unterstützt werden.

### Vergleichsfunktionen

- {{cssxref("min()")}}
  - : Berechnet den kleinsten Wert aus einer Liste von Werten.
- {{cssxref("max()")}}
  - : Berechnet den größten Wert aus einer Liste von Werten.
- {{cssxref("clamp()")}}
  - : Berechnet den mittleren Wert aus einem Mindestwert, einem bevorzugten Wert und einem Höchstwert.

### Funktionen für abgestufte Werte

- {{cssxref("round()")}}
  - : Berechnet anhand einer Rundungsstrategie eine gerundete Zahl.
- {{cssxref("mod()")}}
  - : Berechnet beim Teilen einer Zahl durch eine andere den Modulo-Wert (mit demselben Vorzeichen wie der Divisor).
- {{cssxref("progress()")}}
  - : Berechnet die Position eines Werts zwischen zwei anderen Werten – einem Start- und einem Endwert. Das Ergebnis gibt den Fortschritt zwischen Start- und Endwert an: 0 steht für den Start und 1 für das Ende.
- {{cssxref("rem()")}}
  - : Berechnet beim Teilen einer Zahl durch eine andere den Rest (mit demselben Vorzeichen wie der Dividend).

### Trigonometrische Funktionen

- {{cssxref("sin()")}}
  - : Berechnet den trigonometrischen Sinus einer Zahl.
- {{cssxref("cos()")}}
  - : Berechnet den trigonometrischen Kosinus einer Zahl.
- {{cssxref("tan()")}}
  - : Berechnet den trigonometrischen Tangens einer Zahl.
- {{cssxref("asin()")}}
  - : Berechnet den Arkussinus einer Zahl.
- {{cssxref("acos()")}}
  - : Berechnet den Arkuskosinus einer Zahl.
- {{cssxref("atan()")}}
  - : Berechnet den Arkustangens einer Zahl.
- {{cssxref("atan2()")}}
  - : Berechnet den Arkustangens aus zwei Zahlen in einer Ebene.

### Exponentialfunktionen

- {{cssxref("pow()")}}
  - : Berechnet eine Basis potenziert mit einer Zahl.
- {{cssxref("sqrt()")}}
  - : Berechnet die Quadratwurzel einer Zahl.
- {{cssxref("hypot()")}}
  - : Berechnet die Quadratwurzel aus der Summe der Quadrate ihrer Argumente.
- {{cssxref("log()")}}
  - : Berechnet den Logarithmus einer Zahl.
- {{cssxref("exp()")}}
  - : Berechnet `e` potenziert mit einer Zahl.

### Zufallswertfunktionen

- {{cssxref("random")}}
  - : Erzeugt einen Zufallswert zwischen einem Mindest- und einem Höchstwert.
- {{cssxref("random-item")}}
  - : Wählt einen zufälligen Wert aus einer Liste von Werten aus.

### Vorzeichenfunktionen

- {{cssxref("abs()")}}
  - : Berechnet den Absolutwert einer Zahl.
- {{cssxref("sign()")}}
  - : Bestimmt das Vorzeichen (positiv oder negativ) einer Zahl.

## Filterfunktionen

Der CSS-[Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) {{cssxref("filter-function")}} stellt einen grafischen Effekt dar, der das Erscheinungsbild eines Eingabebilds verändern kann. Er wird in den Eigenschaften {{CSSxRef("filter")}} und {{CSSxRef("backdrop-filter")}} verwendet.

- {{CSSxRef("filter-function/blur", "blur()")}}
  - : Erhöht die gaußsche Unschärfe eines Bilds.
- {{CSSxRef("filter-function/brightness", "brightness()")}}
  - : Hellt ein Bild auf oder dunkelt es ab.
- {{CSSxRef("filter-function/contrast", "contrast()")}}
  - : Erhöht oder verringert den Kontrast eines Bilds.
- {{CSSxRef("filter-function/drop-shadow", "drop-shadow()")}}
  - : Fügt hinter einem Bild einen Schlagschatten hinzu.
- {{CSSxRef("filter-function/grayscale", "grayscale()")}}
  - : Wandelt ein Bild in Graustufen um.
- {{CSSxRef("filter-function/hue-rotate", "hue-rotate()")}}
  - : Verändert den gesamten Farbton eines Bilds.
- {{CSSxRef("filter-function/invert", "invert()")}}
  - : Kehrt die Farben eines Bilds um.
- {{CSSxRef("filter-function/opacity", "opacity()")}}
  - : Macht ein Bild transparent.
- {{CSSxRef("filter-function/saturate", "saturate()")}}
  - : Verändert die gesamte Farbsättigung eines Bilds.
- {{CSSxRef("filter-function/sepia", "sepia()")}}
  - : Verstärkt den Sepiaeffekt eines Bilds.

## Farbfunktionen

Der CSS-[Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) {{CSSxRef("color_value","&lt;color&gt;")}} legt verschiedene Farbdarstellungen fest.

- {{CSSxRef("color_value/rgb", "rgb()")}}
  - : Definiert eine Farbe anhand ihrer Rot-, Grün-, Blau- und Alpha-Komponenten (Transparenz).
- {{CSSxRef("color_value/hsl", "hsl()")}}
  - : Definiert eine Farbe anhand ihrer Farbton-, Sättigungs-, Helligkeits- und Alpha-Komponenten (Transparenz).
- {{CSSxRef("color_value/hwb", "hwb()")}}
  - : Definiert eine Farbe anhand ihrer Farbton-, Weißanteil- und Schwarzanteil-Komponenten.
- {{CSSxRef("color_value/lch", "lch()")}}
  - : Definiert eine Farbe anhand ihrer Helligkeits-, Chroma- und Farbton-Komponenten.
- {{CSSxRef("color_value/oklch", "oklch()")}}
  - : Definiert eine Farbe anhand ihrer Helligkeits-, Chroma-, Farbton- und Alpha-Komponenten (Transparenz).
- {{CSSxRef("color_value/lab", "lab()")}}
  - : Definiert eine Farbe anhand ihrer Helligkeit sowie ihrer Abstände auf der a- und der b-Achse im Lab-Farbraum.
- {{CSSxRef("color_value/oklab", "oklab()")}}
  - : Definiert eine Farbe anhand ihrer Helligkeit, ihrer Abstände auf der a- und der b-Achse im Lab-Farbraum sowie ihres Alpha-Werts (Transparenz).
- {{CSSxRef("color_value/color", "color()")}}
  - : Gibt einen bestimmten Farbraum anstelle des impliziten sRGB-Farbraums an.
- {{CSSxRef("color_value/color-mix", "color-mix()")}}
  - : Mischt zwei Farbwerte in einem bestimmten Farbraum in einem festgelegten Verhältnis.
- {{CSSxRef("color_value/contrast-color", "contrast-color()")}}
  - : Gibt eine Farbe mit maximalem Farbkontrast zu einer angegebenen Farbe zurück.
- {{CSSxRef("color_value/device-cmyk", "device-cmyk()")}}
  - : Definiert CMYK-Farben geräteabhängig.
- {{CSSXref("color_value/alpha", "alpha()")}}
  - : Gibt eine Farbe mit verändertem Alpha-Kanal (Transparenz) zurück.
- {{CSSXref("color_value/light-dark", "light-dark()")}}
  - : Gibt abhängig vom aktuellen Farbschema eine von zwei angegebenen Farben zurück.
- {{cssxref("dynamic-range-limit-mix()")}}
  - : Erstellt eine benutzerdefinierte Obergrenze für die Leuchtdichte, indem verschiedene {{cssxref("dynamic-range-limit")}}-Schlüsselwörter in festgelegten Prozentanteilen gemischt werden.

## Bildfunktionen

Der CSS-[Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) {{cssxref("image")}} ermöglicht die grafische Darstellung von Bildern oder Farbverläufen.

### Farbverlaufsfunktionen

- {{CSSxRef("gradient/linear-gradient","linear-gradient()")}}
  - : Lineare Farbverläufe lassen Farben entlang einer gedachten Linie allmählich ineinander übergehen.
- {{CSSxRef("gradient/radial-gradient","radial-gradient()")}}
  - : Radiale Farbverläufe lassen Farben von einem Mittelpunkt (Ursprung) aus allmählich ineinander übergehen.
- {{CSSxRef("gradient/conic-gradient", "conic-gradient()")}}
  - : Konische Farbverläufe lassen Farben entlang eines Kreises allmählich ineinander übergehen.
- {{CSSxRef("gradient/repeating-linear-gradient","repeating-linear-gradient()")}}
  - : Ähnelt `linear-gradient()` und nimmt dieselben Argumente an, wiederholt die Farbstopps jedoch unbegrenzt in alle Richtungen, um den gesamten Container auszufüllen.
- {{CSSxRef("gradient/repeating-radial-gradient","repeating-radial-gradient()")}}
  - : Ähnelt `radial-gradient()` und nimmt dieselben Argumente an, wiederholt die Farbstopps jedoch unbegrenzt in alle Richtungen, um den gesamten Container auszufüllen.
- {{CSSxRef("gradient/repeating-conic-gradient","repeating-conic-gradient()")}}
  - : Ähnelt `conic-gradient()` und nimmt dieselben Argumente an, wiederholt die Farbstopps jedoch unbegrenzt in alle Richtungen, um den gesamten Container auszufüllen.

### Bildfunktionen

- {{CSSxRef("image/image","image()")}}
  - : Definiert einen {{cssxref("image")}}-Wert ähnlich dem Typ {{cssxref("url_value", "&lt;url&gt;")}}, bietet jedoch zusätzliche Möglichkeiten: Sie können unter anderem die Ausrichtung des Bilds und Ersatzbilder für den Fall festlegen, dass das bevorzugte Bild nicht unterstützt wird.
- {{CSSxRef("image/image-set","image-set()")}}
  - : Wählt aus einer angegebenen Menge das am besten geeignete CSS-Bild aus, insbesondere für Bildschirme mit hoher Pixeldichte.
- {{cssxref("cross-fade()")}}
  - : Überblendet zwei oder mehr Bilder mit einer festgelegten Transparenz.
- {{cssxref("element()")}}
  - : Definiert einen {{cssxref("image")}}-Wert, der aus einem beliebigen HTML-Element erzeugt wird.
- {{CSSxRef("image/paint", "paint()")}}
  - : Definiert einen {{cssxref("image")}}-Wert, der mit einem PaintWorklet erzeugt wird.

## Zählerfunktionen

CSS-Zählerfunktionen werden in der Regel mit der Eigenschaft {{CSSxRef("content")}} verwendet. Theoretisch können sie jedoch überall eingesetzt werden, wo {{CSSxRef("&lt;string&gt;")}} unterstützt wird.

- {{cssxref("counter()")}}
  - : Gibt eine Zeichenfolge zurück, die den aktuellen Wert des benannten Zählers darstellt, sofern dieser vorhanden ist.
- {{cssxref("counters()")}}
  - : Ermöglicht verschachtelte Zähler und gibt eine zusammengesetzte Zeichenfolge mit den aktuellen Werten der benannten Zähler zurück, sofern diese vorhanden sind.
- {{cssxref("symbols()")}}
  - : Definiert Zählerstile direkt als Wert einer Eigenschaft.

## Formfunktionen

### Grundformen

Der CSS-[Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) {{cssxref("basic-shape")}} stellt eine grafische Form dar. Er wird in den Eigenschaften {{CSSxRef("clip-path")}}, {{CSSxRef("offset-path")}} und {{CSSxRef("shape-outside")}} verwendet.

- {{CSSxRef("basic-shape/circle","circle()")}}
  - : Definiert einen Kreis.
- {{CSSxRef("basic-shape/ellipse","ellipse()")}}
  - : Definiert eine Ellipse.
- {{CSSxRef("basic-shape/inset","inset()")}}
  - : Definiert ein eingerücktes Rechteck.
- {{CSSxRef("basic-shape/rect","rect()")}}
  - : Definiert ein Rechteck anhand der Abstände vom oberen und linken Rand der Referenzbox.
- {{CSSxRef("basic-shape/xywh","xywh()")}}
  - : Definiert ein Rechteck anhand der angegebenen Abstände vom oberen und linken Rand der Referenzbox sowie der Breite und Höhe des Rechtecks.
- {{CSSxRef("basic-shape/polygon","polygon()")}}
  - : Definiert ein Polygon.
- {{CSSxRef("basic-shape/path", "path()")}}
  - : Nimmt eine SVG-Pfadzeichenfolge entgegen, anhand der eine Form gezeichnet werden kann.
- {{CSSxRef("basic-shape/shape", "shape()")}}
  - : Nimmt eine durch Kommas getrennte Liste von Befehlen entgegen, die die zu zeichnende Form definieren.

### Weitere Formfunktionen

- {{cssxref("ray()")}}
  - : Kann mit {{cssxref("offset-path")}} verwendet werden und definiert das Liniensegment, dem ein animiertes Element folgen kann.
- {{CSSxRef("superellipse()")}}
  - : Definiert die Krümmung einer Ellipse. Die Funktion kann verwendet werden, um einen {{cssxref("corner-shape-value")}} für {{cssxref("corner-shape")}} sowie dessen [Bestandteil-](/de/docs/Web/CSS/Reference/Properties/corner-shape#constituent_properties) und [verwandte Eigenschaften](/de/docs/Web/CSS/Reference/Properties/corner-shape#properties_that_follow_corner-shape) festzulegen.

## Referenzfunktionen

Die folgenden Funktionen werden als Eigenschaftswerte verwendet, um auf einen an anderer Stelle definierten Wert zu verweisen:

- {{cssxref("attr()")}}
  - : Verwendet die für ein HTML-Element definierten Attribute.
- {{cssxref("env()")}}
  - : Verwendet eine vom User-Agent definierte Umgebungsvariable.
- {{cssxref("if()")}}
  - : Legt einen Eigenschaftswert abhängig vom Ergebnis einer [Style-Query](/de/docs/Web/CSS/Guides/Containment/Container_size_and_style_queries#container_style_queries), [Media-Query](/de/docs/Web/CSS/Guides/Media_queries/Using) oder [Feature-Query](/de/docs/Web/CSS/Guides/Conditional_rules/Using_feature_queries) fest.
- {{cssxref("url_function", "url()")}}
  - : Verwendet eine Datei von der angegebenen URL.
- {{cssxref("var()")}}
  - : Verwendet den Wert einer benutzerdefinierten Eigenschaft anstelle eines Teils des Werts einer anderen Eigenschaft.

## Grid-Funktionen

Die folgenden Funktionen werden verwendet, um ein [CSS-Grid](/de/docs/Web/CSS/Guides/Grid_layout) zu definieren:

- {{cssxref("fit-content()")}}
  - : Begrenzt eine angegebene Größe anhand der Formel `min(maximum size, max(minimum size, argument))` auf eine verfügbare Größe.
- {{cssxref("minmax()")}}
  - : Definiert einen Größenbereich, der größer oder gleich _min_ und kleiner oder gleich _max_ ist.
- {{cssxref("repeat()")}}
  - : Stellt einen wiederholten Abschnitt der Spurenliste dar und ermöglicht so eine große Anzahl von Spalten oder Zeilen mit einem wiederkehrenden Muster.

## Schriftfunktionen

CSS-Schriftfunktionen werden mit der Eigenschaft {{CSSxRef("font-variant-alternates")}} verwendet, um den Einsatz alternativer Glyphen zu steuern.

- {{CSSxRef("font-variant-alternates#stylistic", "stylistic()")}}
  - : Aktiviert stilistische Alternativen für einzelne Zeichen. Der Parameter ist ein schriftspezifischer Name, dem eine Zahl zugeordnet ist. Er entspricht dem OpenType-Wert `salt`, beispielsweise `salt 2`.
- {{CSSxRef("font-variant-alternates#styleset", "styleset()")}}
  - : Aktiviert stilistische Alternativen für Zeichengruppen. Der Parameter ist ein schriftspezifischer Name, dem eine Zahl zugeordnet ist. Er entspricht dem OpenType-Wert `ssXY`, beispielsweise `ss02`.
- {{CSSxRef("font-variant-alternates#character-variant", "character-variant()")}}
  - : Aktiviert bestimmte stilistische Alternativen für Zeichen. Die Funktion ähnelt `styleset()`, erzeugt aber keine aufeinander abgestimmten Glyphen für eine Zeichengruppe; einzelne Zeichen erhalten unabhängige und nicht notwendigerweise aufeinander abgestimmte Stile. Der Parameter ist ein schriftspezifischer Name, dem eine Zahl zugeordnet ist. Er entspricht dem OpenType-Wert `cvXY`, beispielsweise `cv02`.
- {{CSSxRef("font-variant-alternates#swash", "swash()")}}
  - : Aktiviert [Schwungbuchstaben](https://en.wikipedia.org/wiki/Swash_%28typography%29). Der Parameter ist ein schriftspezifischer Name, dem eine Zahl zugeordnet ist. Er entspricht den OpenType-Werten `swsh` und `cswh`, beispielsweise `swsh 2` und `cswh 2`.
- {{CSSxRef("font-variant-alternates#ornaments", "ornaments()")}}
  - : Aktiviert Ornamente wie [Fleurons](https://en.wikipedia.org/wiki/Fleuron_%28typography%29) und andere Zierglyphen. Der Parameter ist ein schriftspezifischer Name, dem eine Zahl zugeordnet ist. Er entspricht dem OpenType-Wert `ornm`, beispielsweise `ornm 2`.
- {{CSSxRef("font-variant-alternates#annotation", "annotation()")}}
  - : Aktiviert Anmerkungszeichen wie eingekreiste Ziffern oder invertierte Zeichen. Der Parameter ist ein schriftspezifischer Name, dem eine Zahl zugeordnet ist. Er entspricht dem OpenType-Wert `nalt`, beispielsweise `nalt 2`.

## Easing-Funktionen

Der CSS-[Datentyp](/de/docs/Web/CSS/Reference/Values/Data_types) {{cssxref("easing-function")}} stellt eine mathematische Funktion dar. Er wird in Übergangs- und Animationseigenschaften verwendet:

- {{cssxref("easing-function/linear", "linear()")}}
  - : Easing-Funktion, die zwischen ihren Punkten linear interpoliert.
- {{cssxref("easing-function/cubic-bezier", "cubic-bezier()")}}
  - : Easing-Funktion, die eine kubische Bézierkurve definiert.
- {{cssxref("easing-function/steps", "steps()")}}
  - : Durchläuft eine festgelegte Anzahl von Stufen während des Übergangs, wobei jede Stufe gleich lange angezeigt wird.

## Animationsfunktionen

Die folgenden Funktionen werden als Werte verschiedener {{CSSxRef("animation-timeline")}}-Eigenschaften verwendet:

- {{cssxref("animation-timeline/scroll", "scroll()")}}
  - : Setzt die {{cssxref("animation-timeline")}} eines Elements auf eine _anonyme Scroll-Fortschritts-Timeline_.
- {{cssxref("animation-timeline/view", "view()")}}
  - : Setzt die {{cssxref("animation-timeline")}} eines Elements auf eine _anonyme Ansichtsfortschritts-Timeline_.

## Funktionen zur Ankerpositionierung

Funktionen zur Ankerpositionierung werden verwendet, um ankerpositionierte Elemente relativ zur Position und Größe ihrer zugehörigen Ankerelemente zu positionieren und zu dimensionieren.

- {{cssxref("anchor()")}}
  - : Gibt eine Länge relativ zur Position der Kanten des zugehörigen Ankerelements eines ankerpositionierten Elements zurück.
- {{cssxref("anchor-size()")}}
  - : Gibt eine Länge relativ zur Größe des zugehörigen Ankerelements zurück.

## Funktionen zur Baumzählung

Die folgenden Funktionen geben einen Ganzzahlwert auf Grundlage des DOM-Baums zurück, statt wie die meisten CSS-Werte den flachen Baum zu verwenden:

- {{cssxref("sibling-index()")}}
  - : Gibt eine Ganzzahl zurück, die die Position des ausgewählten Elements unter seinen Geschwisterelementen angibt.
- {{cssxref("sibling-count()")}}
  - : Gibt eine Ganzzahl zurück, die die Gesamtzahl der Geschwisterelemente einschließlich des ausgewählten Elements angibt.

## Alphabetischer Index der Funktionen

- {{cssxref("-moz-image-rect")}} {{non-standard_inline}} {{deprecated_inline}}
- {{cssxref("abs")}}
- {{cssxref("acos")}}
- {{cssxref("alpha")}}
- {{cssxref("anchor")}}
- {{cssxref("anchor-size")}}
- {{cssxref("asin")}}
- {{cssxref("atan")}}
- {{cssxref("atan2")}}
- {{cssxref("attr")}}
- {{cssxref("filter-function/blur", "blur()")}}
- {{cssxref("filter-function/brightness", "brightness()")}}
- {{cssxref("calc")}}
- {{cssxref("calc-size")}} {{experimental_inline}}
- {{cssxref("basic-shape/circle", "circle()")}}
- {{cssxref("clamp")}}
- {{cssxref("color_value/color", "color()")}}
- {{cssxref("color_value/color-mix", "color-mix()")}}
- {{cssxref("gradient/conic-gradient", "conic-gradient()")}}
- {{cssxref("filter-function/contrast", "contrast()")}}
- {{cssxref("color_value/contrast-color", "contrast-color()")}}
- {{cssxref("cos")}}
- {{cssxref("counter")}}
- {{cssxref("counters")}}
- {{cssxref("cross-fade")}}
- {{cssxref("easing-function/cubic-bezier", "cubic-bezier()")}}
- {{cssxref("color_value/device-cmyk", "device-cmyk()")}}
- {{cssxref("filter-function/drop-shadow", "drop-shadow()")}}
- {{cssxref("dynamic-range-limit-mix")}} {{experimental_inline}}
- {{cssxref("element")}} {{experimental_inline}}
- {{cssxref("basic-shape/ellipse", "ellipse()")}}
- {{cssxref("env")}}
- {{cssxref("exp")}}
- {{cssxref("fit-content()")}}
- {{cssxref("filter-function/grayscale", "grayscale()")}}
- {{cssxref("color_value/hsl", "hsl()")}}
- {{cssxref("filter-function/hue-rotate", "hue-rotate()")}}
- {{cssxref("color_value/hwb", "hwb()")}}
- {{cssxref("hypot")}}
- {{cssxref("if")}} {{experimental_inline}}
- {{cssxref("image/image", "image()")}}
- {{cssxref("image/image-set", "image-set()")}}
- {{cssxref("basic-shape/inset", "inset()")}}
- {{cssxref("filter-function/invert", "invert()")}}
- {{cssxref("color_value/lab", "lab()")}}
- {{cssxref("@import/layer_function", "layer()")}}
- {{cssxref("color_value/lch", "lch()")}}
- {{cssxref("color_value/light-dark", "light-dark()")}}
- {{cssxref("easing-function/linear", "linear()")}}
- {{cssxref("gradient/linear-gradient", "linear-gradient()")}}
- {{cssxref("log")}}
- {{cssxref("transform-function/matrix", "matrix()")}}
- {{cssxref("transform-function/matrix3d", "matrix3d()")}}
- {{cssxref("max")}}
- {{cssxref("min")}}
- {{cssxref("minmax")}}
- {{cssxref("mod")}}
- {{cssxref("color_value/oklab", "oklab()")}}
- {{cssxref("color_value/oklch", "oklch()")}}
- {{cssxref("filter-function/opacity", "opacity()")}}
- {{cssxref("image/paint", "paint()")}}
- {{cssxref("font-palette/palette-mix", "palette-mix()")}}
- {{cssxref("basic-shape/path", "path()")}}
- {{cssxref("transform-function/perspective", "perspective()")}}
- {{cssxref("basic-shape/polygon", "polygon()")}}
- {{cssxref("pow")}}
- {{cssxref("progress")}}
- {{cssxref("gradient/radial-gradient", "radial-gradient()")}}
- {{cssxref("random")}}
- {{cssxref("random-item")}}
- {{cssxref("ray")}}
- {{cssxref("basic-shape/rect", "rect()")}}
- {{cssxref("rem")}}
- {{cssxref("repeat")}}
- {{cssxref("gradient/repeating-conic-gradient", "repeating-conic-gradient()")}}
- {{cssxref("gradient/repeating-linear-gradient", "repeating-linear-gradient()")}}
- {{cssxref("gradient/repeating-radial-gradient", "repeating-radial-gradient()")}}
- {{cssxref("color_value/rgb", "rgb()")}}
- {{cssxref("transform-function/rotate", "rotate()")}}
- {{cssxref("transform-function/rotate3d", "rotate3d()")}}
- {{cssxref("transform-function/rotateX", "rotateX()")}}
- {{cssxref("transform-function/rotateY", "rotateY()")}}
- {{cssxref("transform-function/rotateZ", "rotateZ()")}}
- {{cssxref("round")}}
- {{cssxref("filter-function/saturate", "saturate()")}}
- {{cssxref("transform-function/scale", "scale()")}}
- {{cssxref("transform-function/scale3d", "scale3d()")}}
- {{cssxref("transform-function/scaleX", "scaleX()")}}
- {{cssxref("transform-function/scaleY", "scaleY()")}}
- {{cssxref("transform-function/scaleZ", "scaleZ()")}}
- {{cssxref("animation-timeline/scroll", "scroll()")}}
- {{cssxref("filter-function/sepia", "sepia()")}}
- {{cssxref("basic-shape/shape", "shape()")}}
- {{cssxref("sibling-count")}}
- {{cssxref("sibling-index")}}
- {{cssxref("sign")}}
- {{cssxref("sin")}}
- {{cssxref("transform-function/skew", "skew()")}}
- {{cssxref("transform-function/skewx", "skewx()")}}
- {{cssxref("transform-function/skewy", "skewy()")}}
- {{cssxref("sqrt")}}
- {{cssxref("easing-function/steps", "steps()")}}
- {{cssxref("superellipse")}} {{experimental_inline}}
- {{cssxref("symbols")}}
- {{cssxref("tan")}}
- {{cssxref("transform-function/translate", "translate()")}}
- {{cssxref("transform-function/translate3d", "translate3d()")}}
- {{cssxref("transform-function/translateX", "translateX()")}}
- {{cssxref("transform-function/translateY", "translateY()")}}
- {{cssxref("transform-function/translateZ", "translateZ()")}}
- {{cssxref("type")}} {{experimental_inline}}
- {{cssxref("url_function", "url()")}}
- {{cssxref("var")}}
- {{cssxref("animation-timeline/view", "view()")}}
- {{cssxref("basic-shape/xywh", "xywh()")}}

## Siehe auch

- Modul [CSS-Werte und -Einheiten](/de/docs/Web/CSS/Guides/Values_and_units)
- [Lernen: Werte und Einheiten](/de/docs/Learn_web_development/Core/Styling_basics/Values_and_units)
