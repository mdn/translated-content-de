---
title: Überblick über Scroll Anchoring
short-title: Overview
slug: Web/CSS/Guides/Scroll_anchoring/Overview
l10n:
  sourceCommit: 43036a83fff41db9f84a7f2e3b4b75203abbbeb0
---

Wenn Sie das Web nutzen, kennen Sie wahrscheinlich das Problem, das Scroll Anchoring löst: Sie öffnen über eine langsame Verbindung eine lange Seite und beginnen zu scrollen, um den Inhalt zu lesen. Während Sie lesen, springt der gerade sichtbare Teil der Seite plötzlich an eine andere Position. Das passiert, weil weiter oben im Inhalt große Bilder oder andere Elemente geladen wurden.

Scroll Anchoring ist eine Browserfunktion, die solche Sprünge verhindern soll, wenn Inhalte erst geladen werden, nachdem Sie bereits zu einem anderen Teil des Dokuments gescrollt haben.

## Wie funktioniert es?

Scroll Anchoring passt die Scrollposition an, um Änderungen außerhalb des Viewports auszugleichen. Dadurch bleibt die Stelle des Dokuments, die Sie gerade betrachten, im Viewport. Ihre Scrollposition kann sich dabei ändern, gemessen daran, wie _weit_ Sie sich durch das Dokument bewegt haben.

## Wie aktiviere ich Scroll Anchoring?

Scroll Anchoring ist in Browsern, die es unterstützen, standardmäßig aktiviert. Der Browser berücksichtigt jedoch, wenn es per CSS für eine Seite deaktiviert wurde. Um das Standardverhalten auf Ihrer Seite wiederherzustellen, entfernen Sie `overflow-anchor: none` oder setzen Sie `overflow-anchor: auto` für das Element, für das Scroll Anchoring deaktiviert wurde.

Scroll Anchoring gleicht nur Layoutänderungen aus. Eine Seite kann den Viewport weiterhin direkt verschieben, beispielsweise durch einen Aufruf von [`Window.scrollTo()`](/de/docs/Web/API/Window/scrollTo).

## Wie kann ich Fehler untersuchen?

Wenn sich Ihre Seite bei aktiviertem Scroll Anchoring nicht wie erwartet verhält, liegt das wahrscheinlich daran, dass ein `scroll`-Event-Listener die zusätzliche Scrollbewegung zum Ausgleich der Bewegung des Ankerknotens nicht berücksichtigt.

Sie können in Firefox prüfen, ob das Deaktivieren von Scroll Anchoring das Problem behebt, indem Sie `layout.css.scroll-anchoring.enabled` unter `about:config` auf `false` setzen. Mit der Einstellung `layout.css.scroll-anchoring.highlight` können Sie außerdem prüfen, welchen Knoten Firefox als Anker verwendet. Der Ankerknoten wird dann violett hervorgehoben.

Wenn ein Knoten als Anker ungeeignet erscheint, können Sie ihn wie unten beschrieben mit {{cssxref("overflow-anchor")}} ausschließen.

## Wie kann ich es deaktivieren?

Das [CSS-Modul für Scroll Anchoring](/de/docs/Web/CSS/Guides/Scroll_anchoring) stellt die Eigenschaft {{cssxref("overflow-anchor")}} bereit. Damit können Sie Scroll Anchoring für das gesamte Dokument oder einen Teil davon deaktivieren.

Die einzigen möglichen Werte sind `auto` und `none`:

- `auto` ermöglicht es dem Browser, das Element bei der Auswahl eines Ankers zu berücksichtigen.
- `none` bedeutet, dass Sie Scroll Anchoring für das Dokument oder einen Teil davon ausdrücklich deaktivieren.

Um Scroll Anchoring für das gesamte Dokument zu deaktivieren, können Sie die Eigenschaft für das {{htmlelement("body")}}-Element setzen:

```css
body {
  overflow-anchor: none;
}
```

Um Scroll Anchoring für einen Abschnitt des Dokuments zu deaktivieren, setzen Sie `overflow-anchor: none` für das Containerelement des Abschnitts:

```css
.container {
  overflow-anchor: none;
}
```

Wenn Sie `overflow-anchor: auto` für ein untergeordnetes Element eines Elements setzen, für das Scroll Anchoring deaktiviert wurde, kann dieses untergeordnete Element dadurch nicht als Anker für denselben Scroll-Container verwendet werden. Ein verschachtelter Scroll-Container kann seine eigene Scrollbewegung weiterhin verankern, sofern nicht auch für ihn `overflow-anchor: none` gesetzt ist.

### Auslöser für die Unterdrückung

Es gibt einige _Auslöser für die Unterdrückung_, die Scroll Anchoring dort deaktivieren, wo es problematisch sein könnte. Tritt einer dieser Auslöser beim Ankerknoten oder einem seiner Vorgängerelemente auf, wird das Anchoring unterdrückt.

Zu diesen Auslösern gehören Änderungen am berechneten Wert einer der folgenden Eigenschaften:

- {{cssxref("top")}}, {{cssxref("left")}}, {{cssxref("right")}} oder {{cssxref("bottom")}}
- {{cssxref("margin")}} oder {{cssxref("padding")}}
- Eigenschaften im Zusammenhang mit {{cssxref("width")}} oder {{cssxref("height")}}
- {{cssxref("transform")}} und die einzelnen Transformations­eigenschaften {{cssxref("translate")}}, {{cssxref("scale")}} und {{cssxref("rotate")}}

Außerdem deaktivieren Änderungen an {{cssxref("position")}} an beliebiger Stelle innerhalb des {{Glossary("scroll_container", "Scroll-Containers")}} Scroll Anchoring.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

Wenn Sie Stile abhängig davon anwenden möchten, ob Scroll Anchoring deaktiviert werden kann, prüfen Sie mit einer [`@supports`-Feature-Abfrage](/de/docs/Web/CSS/Reference/At-rules/@supports), ob die Eigenschaft `overflow-anchor` unterstützt wird.

## Siehe auch

- [Ursprüngliche Erläuterung zu Scroll Anchoring](https://github.com/WICG/ScrollAnchoring/blob/master/explainer.md) von WICG (2016)
- [Scroll Anchoring für Webentwickler](https://blog.chromium.org/2017/04/scroll-anchoring-for-web-developers.html) von Chromium (2017)
