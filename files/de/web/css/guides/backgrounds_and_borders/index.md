---
title: CSS-Hintergründe und -Rahmen
short-title: Hintergründe und Rahmen
slug: Web/CSS/Guides/Backgrounds_and_borders
l10n:
  sourceCommit: c9bd79b922249ab12372c2aaba4effbe7caf12ad
---

Das Modul **CSS backgrounds and borders** stellt Eigenschaften bereit, mit denen Sie Elementen Hintergründe, Rahmen, abgerundete Ecken und Box-Schatten hinzufügen können.

Sie können unterschiedliche Rahmenstile verwenden, darunter Rahmen aus Bildern beliebigen Typs – von Rasterbildern bis zu CSS-Verläufen. Rahmen können eckig oder abgerundet sein; für jede Ecke lässt sich ein eigener Radius festlegen. Elemente können auch dann abgerundet sein, wenn sie keinen sichtbaren Rahmen haben.

Box-Schatten können innen oder außen liegen, einzeln oder mehrfach auftreten und eine durchgehende Farbe haben oder ins Transparente übergehen. Ein äußerer Box-Schatten wirft einen Schatten, als wäre die Border-Box des Elements undurchsichtig. Ein innerer Box-Schatten wirft einen Schatten, als wäre alles außerhalb der Innenkante des Paddings undurchsichtig. Der Schatten kann eine durchgehende Farbe haben oder sich über eine Ausdehnungsdistanz erstrecken, wobei die Schattenfarbe ins Transparente übergeht.

Mit den Eigenschaften dieses Moduls können Sie außerdem festlegen, ob Zellen innerhalb einer {{HTMLElement("table")}} gemeinsame oder getrennte Rahmen haben.

## Hintergründe, Rahmen und Box-Schatten in Aktion

Dieses Beispiel für Rahmen, Hintergründe und Box-Schatten verwendet zentrierte Hintergrundbilder aus linearen und radialen Verläufen. Mehrere Box-Schatten lassen den Rahmen hervortreten. Für das linke Element ist ein Rahmenbild festgelegt. Das rechte Element hat einen abgerundeten, gepunkteten Rahmen.

```html hidden live-sample___backgrounds
<article>
  <div></div>
  <div></div>
</article>
```

```css hidden live-sample___backgrounds
article {
  display: flex;
  gap: 10px;
}
div {
  color: #58ade3;
  height: 320px;
  width: 240px;
  padding: 20px;
  margin: 10px;
  border: dotted 15px; /* defaults to `currentColor` */
  border-radius: 100px 0;
  background-image:
    radial-gradient(
      circle,
      transparent 60%,
      currentColor 60% 70%,
      transparent 70%
    ),
    linear-gradient(45deg, currentColor, white),
    linear-gradient(transparent, transparent);
  /* the third transparent background image was added to provide space for the background color to show through */
  background-color: currentColor;
  background-position: center;
  background-size:
    60px 60px,
    120px 120px;
  background-clip: content-box, content-box, padding-box;
  box-shadow:
    inset 5px 5px 5px rgb(0 0 0 / 0.4),
    inset -5px -5px 5px rgb(0 0 0 / 0.4),
    5px 5px 5px rgb(0 0 0 / 0.4),
    -5px -5px 5px rgb(0 0 0 / 0.4);
}
div:first-of-type {
  border-radius: 0;
  border-image-source: repeating-conic-gradient(
    from 3deg at 25% 25%,
    currentColor 0 3deg,
    transparent 3deg 6deg
  );
  border-image-slice: 30;
}
```

{{EmbedLiveSample("backgrounds", "", "450px")}}

Die Hintergrundbilder werden mit {{cssxref("background-image")}} definiert und mit {{cssxref("background-position")}} zentriert. Unterschiedliche Werte der Eigenschaft {{cssxref("background-clip")}} sorgen dafür, dass die mehreren Hintergrundbilder auf die Content-Box begrenzt bleiben. Die Hintergrundfarbe wird auf die Padding-Box begrenzt. Dadurch scheint der Hintergrund nicht durch die transparenten Bereiche des {{cssxref("border-image")}} und des mit {{cssxref("border-style", "dotted")}} gestalteten {{cssxref("border")}}. Die abgerundeten Ecken des rechten Elements entstehen durch die Eigenschaft {{cssxref("border-radius")}}. Eine einzige {{cssxref("box-shadow")}}-Deklaration legt alle inneren und äußeren Schatten fest.

## Referenz

### Eigenschaften

- {{cssxref("background-attachment")}}
- {{cssxref("background-clip")}}
- {{cssxref("background-color")}}
- {{cssxref("background-image")}}
- {{cssxref("background-origin")}}
- {{cssxref("background-position")}}
- {{cssxref("background-repeat")}}
- {{cssxref("background-size")}}
- {{cssxref("background")}}-Kurzschreibweise
- {{cssxref("background-position-x")}}
- {{cssxref("background-position-y")}}
- {{cssxref("border-bottom-color")}}
- {{cssxref("border-bottom-style")}}
- {{cssxref("border-bottom-width")}}
- {{cssxref("border-bottom")}}-Kurzschreibweise
- {{cssxref("border-left-color")}}
- {{cssxref("border-left-style")}}
- {{cssxref("border-left-width")}}
- {{cssxref("border-left")}}-Kurzschreibweise
- {{cssxref("border-right-color")}}
- {{cssxref("border-right-style")}}
- {{cssxref("border-right-width")}}
- {{cssxref("border-right")}}-Kurzschreibweise
- {{cssxref("border-top-color")}}
- {{cssxref("border-top-style")}}
- {{cssxref("border-top-width")}}
- {{cssxref("border-top")}}-Kurzschreibweise
- {{cssxref("border-color")}}-Kurzschreibweise
- {{cssxref("border-style")}}-Kurzschreibweise
- {{cssxref("border-width")}}-Kurzschreibweise
- {{cssxref("border")}}-Kurzschreibweise
- {{cssxref("border-bottom-left-radius")}}
- {{cssxref("border-bottom-right-radius")}}
- {{cssxref("border-top-left-radius")}}
- {{cssxref("border-top-right-radius")}}
- {{cssxref("border-radius")}}-Kurzschreibweise
- {{cssxref("border-image-outset")}}
- {{cssxref("border-image-repeat")}}
- {{cssxref("border-image-slice")}}
- {{cssxref("border-image-source")}}
- {{cssxref("border-image-width")}}
- {{cssxref("border-image")}}-Kurzschreibweise
- {{cssxref("box-shadow")}}

Level 4 des CSS-backgrounds-Moduls führt außerdem die Eigenschaften `background-position-block`, `background-position-inline`, `background-repeat-x`, `background-repeat-y`, `background-repeat-block`, `background-repeat-inline` und `background-tbd` ein. Derzeit unterstützt kein Browser diese Funktionen.

### Datentypen

- {{cssxref("line-style")}} als Aufzählungstyp

## Leitfäden

- [Mehrere Hintergründe verwenden](/de/docs/Web/CSS/Guides/Backgrounds_and_borders/Using_multiple_backgrounds)
  - : Einen oder mehrere Hintergründe für ein Element festlegen.
- [Hintergrundbilder in der Größe anpassen](/de/docs/Web/CSS/Guides/Backgrounds_and_borders/Resizing_background_images)
  - : Größe und Wiederholungsverhalten von Hintergrundbildern ändern.
- [SVG-Hintergründe skalieren](/de/docs/Web/CSS/Guides/Backgrounds_and_borders/Scaling_SVG_backgrounds)
  - : Wie sich das SVG-Seitenverhältnis, SVG-Abmessungen und die CSS-Eigenschaft `background-size` auf die Skalierung von SVG-Hintergrundbildern auswirken.
- [CSS-Verläufe verwenden](/de/docs/Web/CSS/Guides/Images/Using_gradients)
  - : CSS-Verläufe erstellen und als Hintergrundbilder verwenden.
- [CSS lernen: Hintergründe und Rahmen](/de/docs/Learn_web_development/Core/Styling_basics/Backgrounds_and_borders)
  - : Lernen Sie, wie Sie dekorative Bilder mithilfe von CSS-Hintergrundbildern einbinden.
- [CSS lernen: das Boxmodell](/de/docs/Learn_web_development/Core/Styling_basics/Box_model)
  - : Lernen Sie, wie Rahmen und andere Eigenschaften des Boxmodells das CSS-Boxmodell beeinflussen.

## Verwandte Konzepte

- {{cssxref("border-block-end-color")}}
- {{cssxref("border-block-start-color")}}
- {{cssxref("border-inline-end-color")}}
- {{cssxref("border-inline-start-color")}}
- {{cssxref("border-block-end-style")}}
- {{cssxref("border-block-start-style")}}
- {{cssxref("border-inline-end-style")}}
- {{cssxref("border-inline-start-style")}}
- {{cssxref("border-block-end-width")}}
- {{cssxref("border-block-start-width")}}
- {{cssxref("border-inline-end-width")}}
- {{cssxref("border-inline-start-width")}}
- {{cssxref("border-start-start-radius")}}
- {{cssxref("border-start-end-radius")}}
- {{cssxref("border-end-start-radius")}}
- {{cssxref("border-end-end-radius")}}
- {{cssxref("box-sizing")}}
- {{cssxref("box-decoration-break")}}
- {{cssxref("text-shadow")}}
- {{cssxref("url_value", "&lt;url&gt;")}}-Datentyp
- {{cssxref("url")}}-Datentyp
- {{cssxref("image")}}-Datentyp
- {{cssxref("position")}}-Datentyp
- [`currentColor`](/de/docs/Web/CSS/Reference/Values/color_value#currentcolor_keyword)-Schlüsselwort

## Spezifikationen

{{Specifications}}

## Siehe auch

- {{cssxref("filter")}}
- {{cssxref("backdrop-filter")}}
- [`drop-shadow()`](/de/docs/Web/CSS/Reference/Values/filter-function/drop-shadow)-Filterfunktion
- [HTML-Elemente mit CSS einfärben](/de/docs/Web/CSS/Guides/Colors/Applying_color)
- Werkzeuge:
  - [Generator für Rahmenbilder](/de/docs/Web/CSS/Guides/Backgrounds_and_borders/Border-image_generator)
  - [Generator für abgerundete Ecken](/de/docs/Web/CSS/Guides/Backgrounds_and_borders/Border-radius_generator)
  - [Generator für Box-Schatten](/de/docs/Web/CSS/Guides/Backgrounds_and_borders/Box-shadow_generator)
