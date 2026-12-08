---
title: Seitenverhältnis
slug: Glossary/Aspect_ratio
l10n:
  sourceCommit: 9ffbd7f36d7ef64f287eba6ede6084320eb81bca
---

Ein **Seitenverhältnis** ist das proportionale Verhältnis zwischen der Breite und der Höhe eines Elements oder eines {{Glossary("viewport", "Viewports")}}. Es wird als {{cssxref("ratio")}} aus zwei Zahlen dargestellt.

Ein Seitenverhältnis sorgt dafür, dass die vorgesehenen Proportionen eines Elements erhalten bleiben – unabhängig davon, ob es sich um ein intrinsisches Seitenverhältnis wie bei Bildern und Videos handelt oder ob es von außen festgelegt wurde. Sie können auch das Seitenverhältnis eines Elements oder Viewports abfragen, was bei der Entwicklung flexibler Komponenten und Layouts hilfreich ist.

In CSS wird der Datentyp {{cssxref("ratio")}} als `width / height` geschrieben (z. B. `1 / 1` für ein Quadrat oder `16 / 9` für Breitbild) oder als einzelne Zahl. In diesem Fall steht die Zahl für die Breite und die Höhe beträgt `1`.

```css
.wideBox {
  aspect-ratio: 5 / 2;
}
.tallBox {
  aspect-ratio: 0.25;
}
```

In SVG wird das Seitenverhältnis durch das vierwertige Attribut [`viewBox`](/de/docs/Web/SVG/Reference/Attribute/viewBox) definiert. Die ersten beiden Werte sind die kleinsten X- und Y-Ursprungskoordinaten, die das SVG haben kann. Die letzten beiden Werte geben die Breite und Höhe an und bestimmen damit das Seitenverhältnis des SVG.

```svg
<svg viewBox="0 0 300 100" xmlns="http://www.w3.org/2000/svg"></svg>
```

In JavaScript-APIs liefert die Abfrage eines Seitenverhältnisses eine Gleitkommazahl mit doppelter Genauigkeit zurück, die die Breite geteilt durch die Höhe darstellt. Sie können JavaScript auch verwenden, um das Seitenverhältnis eines Elements festzulegen. Wenn Sie beispielsweise mit der Eigenschaft [`MediaTrackConstraints.aspectRatio`](/de/docs/Web/API/MediaTrackConstraints/aspectRatio) eine Seitenverhältnisvorgabe für ein Video mit 1920 × 1080 festlegen, ergibt sich 16/9 beziehungsweise 1920/1080, also `1.7777777778`:

```js
const constraints = {
  width: 1920,
  height: 1080,
  aspectRatio: 1.777777778,
};

myTrack.applyConstraints(constraints);
```

## Siehe auch

- CSS-Eigenschaft {{cssxref("aspect-ratio")}}
- Leitfaden [Seitenverhältnisse verstehen](/de/docs/Web/CSS/Guides/Box_sizing/Aspect_ratios)
- Modul [CSS Box Sizing](/de/docs/Web/CSS/Guides/Box_sizing)
- Verwandte Glossarbegriffe:
  - {{Glossary("intrinsic_size", "intrinsische Größe")}}
- CSS-Eigenschaftswerte {{cssxref("min-content")}}, {{cssxref("max-content")}} und {{cssxref("fit-content")}}.
