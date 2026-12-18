---
title: CSS-Funktion `cross-fade()`
short-title: cross-fade()
slug: Web/CSS/Reference/Values/cross-fade
l10n:
  sourceCommit: 50e946451d65f64643cdc45afcabdd42340b99e5
---

Die **`cross-fade()`**-[CSS](/de/docs/Web/CSS)-[Funktion](/de/docs/Web/CSS/Reference/Values/Functions) kann verwendet werden, um zwei oder mehr Bilder mit einer festgelegten Transparenz zu überblenden.
Sie eignet sich für viele einfache Bildbearbeitungen, etwa um ein Bild mit einer Volltonfarbe einzufärben oder einen bestimmten Bereich der Seite hervorzuheben, indem ein Bild mit einem radialen Farbverlauf kombiniert wird.

## Syntax

> [!WARNING]
> Die Spezifikation und die aktuellen Implementierungen verwenden unterschiedliche Syntaxvarianten.
> Zuerst wird die Syntax der Spezifikation erläutert.

### Syntax der Spezifikation

Die Funktion `cross-fade()` nimmt eine Liste von Bildern entgegen. Für jedes Bild kann ein Prozentwert angegeben werden, der festlegt, mit welcher Deckkraft es beim Überblenden mit den anderen Bildern erhalten bleibt. Der Prozentwert muss ohne Anführungszeichen geschrieben werden, das Symbol `'%'` enthalten und zwischen 0% und 100% liegen.

Die Funktion kann in CSS überall dort verwendet werden, wo auch eine gewöhnliche Bildreferenz verwendet werden kann.

#### Prozentwerte für die Überblendung

Betrachten Sie den Prozentwert als Deckkraftwert für jedes Bild. Ein Wert von 0% bedeutet, dass das Bild vollständig transparent ist, während es bei einem Wert von 100% vollständig deckend ist.

```css
cross-fade(url("white.png") 0%, url("black.png") 100%); /* fully black */
cross-fade(url("white.png") 25%, url("black.png") 75%); /* 25% white, 75% black */
cross-fade(url("white.png") 50%, url("black.png") 50%); /* 50% white, 50% black */
cross-fade(url("white.png") 75%, url("black.png") 25%); /* 75% white, 25% black */
cross-fade(url("white.png") 100%, url("black.png") 0%); /* fully white */
cross-fade(url("green.png") 75%, url("red.png") 75%); /* both green and red at 75% */
```

Wenn Prozentwerte weggelassen werden, werden alle angegebenen Prozentwerte addiert und von `100%` abgezogen.
Ist das Ergebnis größer als 0%, wird es gleichmäßig auf alle Bilder ohne angegebenen Prozentwert verteilt.

Im einfachsten Fall werden zwei Bilder ineinander überblendet. Dafür muss nur für eines der Bilder ein Prozentwert angegeben werden; der Wert für das andere ergibt sich entsprechend.
Wird beispielsweise für das erste Bild ein Wert von 0% angegeben, ist nur das zweite Bild zu sehen. Bei 100% ist nur das erste Bild zu sehen.
Bei einem Wert von 25% wird das erste Bild mit 25% und das zweite mit 75% Deckkraft dargestellt. Bei einem Wert von 75% ist es umgekehrt: Das erste Bild wird mit 75% und das zweite mit 25% Deckkraft dargestellt.

Das obige Beispiel hätte auch so geschrieben werden können:

```css
cross-fade(url("white.png") 0%, url("black.png")); /* fully black */
cross-fade(url("white.png") 25%, url("black.png")); /* 25% white, 75% black */
cross-fade(url("white.png"), url("black.png")); /* 50% white, 50% black */
cross-fade(url("white.png") 75%, url("black.png")); /* 75% white, 25% black */
cross-fade(url("white.png") 100%, url("black.png")); /* fully white */
cross-fade(url("green.png") 75%, url("red.png") 75%); /* both green and red at 75% */
```

Wenn keine Prozentwerte angegeben werden, haben beide Bilder eine Deckkraft von 50% und werden zu gleichen Teilen überblendet.
Im obigen 50%/50%-Beispiel mussten die Prozentwerte nicht angegeben werden: Wenn ein Prozentwert fehlt, werden die angegebenen Prozentwerte addiert und von 100% abgezogen.
Ist das Ergebnis größer als 0, wird es gleichmäßig auf alle Bilder ohne angegebenen Prozentwert verteilt.

Im letzten Beispiel beträgt die Summe der beiden Prozentwerte nicht 100%. Daher behalten beide Bilder ihre jeweils angegebene Deckkraft.

Wenn keine Prozentwerte angegeben werden und drei Bilder enthalten sind, hat jedes Bild eine Deckkraft von 33,33%. Die beiden folgenden Zeilen sind (fast) identisch:

```css
cross-fade(url("red.png"), url("yellow.png"), url("blue.png")); /* all three will be 33.3333% opaque */
cross-fade(url("red.png") 33.33%, url("yellow.png") 33.33%, url("blue.png") 33.33%);
```

### Ältere, implementierte Syntax

```css
cross-fade( <image>, <image>, <percentage> )
```

Die Spezifikation der Funktion `cross-fade()` erlaubt mehrere Bilder, für die jeweils unabhängig voneinander Transparenzwerte festgelegt werden können.
Das war nicht immer so.
Die ursprüngliche Syntax, die in einigen Browsern implementiert wurde, erlaubte nur zwei Bilder. Ihre Transparenzwerte mussten zusammen genau 100% ergeben.
Die ursprüngliche Syntax wird von Safari unterstützt sowie mit dem Präfix `-webkit-` von Chrome, Opera und anderen Blink-basierten Browsern.

```css
cross-fade(url("white.png"), url("black.png"), 0%);   /* fully white */
cross-fade(url("white.png"), url("black.png"), 25%);  /* 75% white, 25% black */
cross-fade(url("white.png"), url("black.png"), 50%);  /* 50% white, 50% black */
cross-fade(url("white.png"), url("black.png"), 75%);  /* 25% white, 75% black */
cross-fade(url("white.png"), url("black.png"), 100%); /* fully black */
```

In der implementierten Syntax werden zuerst die beiden durch ein Komma getrennten Bilder angegeben, gefolgt von einem weiteren Komma und einem erforderlichen Prozentwert. Fehlt das Komma oder der Prozentwert, ist der Wert ungültig.
Der Prozentwert gibt die Deckkraft des zweiten angegebenen Bildes an. Er wird von 100% abgezogen; die Differenz ist die Deckkraft des ersten Bildes.

Das grün-rote Beispiel (mit Prozentwerten, die zusammen 150% ergeben) und das gelb-rot-blaue Beispiel (mit drei Bildern) aus dem Abschnitt zur Syntax der Spezifikation sind mit dieser Implementierung nicht möglich.

## Formale Syntax

{{csssyntax}}

## Barrierefreiheit

Browser stellen assistiven Technologien keine besonderen Informationen über Hintergrundbilder zur Verfügung. Das ist vor allem für Screenreader wichtig: Ein Screenreader kündigt ein Hintergrundbild nicht an und vermittelt seinen Nutzern daher keine darin enthaltenen Informationen.
Wenn das Bild Informationen enthält, die für das Verständnis des übergeordneten Zwecks der Seite wesentlich sind, sollten diese Informationen stattdessen semantisch im Dokument beschrieben werden.
Achten Sie bei der Verwendung von Hintergrundbildern auf einen ausreichenden Farbkontrast, damit Text sowohl über dem Bild als auch bei fehlenden Bildern gut lesbar ist.

- [MDN: WCAG verstehen – Erläuterungen zu Richtlinie 1.1](/de/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable#guideline_1.1_—_providing_text_alternatives_for_non-text_content)
- [Erfolgskriterium 1.1.1 verstehen | W3C Understanding WCAG 2.0](https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html)

## Beispiele

### Ältere Syntax für die Überblendung

#### HTML

```html
<div class="cross-fade"></div>
```

#### CSS

```css
.cross-fade {
  width: 300px;
  height: 300px;
  background-image: -webkit-cross-fade(url("br.png"), url("tr.png"), 75%);
  background-image: cross-fade(url("br.png"), url("tr.png"), 75%);
}
```

#### Ergebnis

{{EmbedLiveSample("Older_syntax_for_cross-fade", "330", "330")}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("image")}}
- {{cssxref("url_value", "&lt;url&gt;")}}
- {{cssxref("image/image", "image()")}}
- {{cssxref("image/image-set", "image-set()")}}
- {{cssxref("element")}}
- [CSS-Farbverläufe verwenden](/de/docs/Web/CSS/Guides/Images/Using_gradients)
- Farbverlaufsfunktionen: {{cssxref("gradient/linear-gradient", "linear-gradient()")}}, {{cssxref("gradient/radial-gradient", "radial-gradient()")}}, {{cssxref("gradient/repeating-linear-gradient", "repeating-linear-gradient()")}}, {{cssxref("gradient/repeating-radial-gradient", "repeating-radial-gradient()")}}, {{cssxref("gradient/conic-gradient", "conic-gradient()")}}, {{cssxref("gradient/repeating-conic-gradient", "repeating-conic-gradient()")}}
