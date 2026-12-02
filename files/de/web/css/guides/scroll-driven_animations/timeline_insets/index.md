---
title: Insets für Timelines verstehen
slug: Web/CSS/Guides/Scroll-driven_animations/Timeline_insets
l10n:
  sourceCommit: 72aed6ccb177c3121f9895079173a7be7d8977f0
---

Standardmäßig verfolgen [View-Progress-Timelines](/de/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#view_progress_timelines) Elemente über den gesamten [Anbindungsbereich der Animation](/de/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names#the_animation_attachment_range). Der Fortschrittspunkt `0%` liegt am Anfang des Bereichs, der Fortschrittspunkt `100%` am Ende. Sie können den Anbindungsbereich ändern, indem Sie einen [Timeline-Bereichsnamen](/de/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names) festlegen. Mit längen- oder prozentbasierten Inset-Werten können Sie außerdem die Position der Fortschrittspunkte `0%` und `100%` innerhalb des Bereichs anpassen.

Dieser Leitfaden erklärt, wie Sie die Animationstimeline mithilfe von längen- oder prozentbasierten Inset-Werten auf einen bestimmten Teil des Timeline-Bereichs begrenzen.

## Animationstimeline: Grundlagen

[CSS-Animationen](/de/docs/Web/CSS/Guides/Animations) entstehen, indem Sie benannte {{cssxref("@keyframes")}}-Animationen definieren, die das Verhalten einer Animation festlegen, und die Keyframe-Animation anschließend anhand ihres Namens einem Element zuweisen.

Die Animationstimeline des Elements wird durch die Eigenschaft {{cssxref("animation-timeline")}} festgelegt. Sie bestimmt, wie und wann das Element die Keyframes durchläuft. Standardmäßig ist die Timeline zeitbasiert und verwendet die zeitbasierte Standard-Timeline des Dokuments, [`DocumentTimeline`](/de/docs/Web/API/DocumentTimeline).

Das Modul für [scrollgesteuerte CSS-Animationen](/de/docs/Web/CSS/Guides/Scroll-driven_animations) definiert Scroll-Progress- und View-Progress-Timelines. Mit ihnen lassen sich Eigenschaftswerte entlang einer scrollbasierten Timeline animieren, statt entlang der standardmäßigen zeitbasierten Dokument-Timeline. In diesem Artikel behandeln wir nur View-Progress-Timelines, da [Scroll-Progress-Timelines](/de/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#scroll_progress_timelines) für Timeline-Insets nicht relevant sind.

### View-Progress-Timelines

Bei [View-Progress-Timelines](/de/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#view_progress_timelines) hängt der Fortschritt einer Animation von der Sichtbarkeit eines Elements ab, nicht vom Zeitverlauf. Der Fortschritt durch die Keyframes ist an die Position und Sichtbarkeit des animierten Elements innerhalb des Scroll-Containers gebunden. Die Animation läuft vorwärts oder rückwärts, während sich das Element entsprechend durch den Scrollport bewegt. Sie läuft nur, solange mindestens ein Teil des Elements im Scrollport sichtbar ist, und hält an, wenn das Scrollen anhält.

```css live-sample___svg_view
.animated_element {
  animation-name: nameOfAnimation;
  animation-timeline: view();
}
```

Durch Festlegen von {{cssxref("animation-name")}} wird die Animation auf das ausgewählte Element angewendet.

> [!NOTE]
> Die Eigenschaft `animation-timeline` sollte immer nach allen Deklarationen der Kurzschreibweise `animation` stehen. Die Kurzschreibweise kann `animation-timeline` zwar nicht festlegen, setzt die Timeline aber auf die standardmäßige zeitbasierte Dokument-Timeline zurück.

> [!NOTE]
> In allen Beispielen ist der {{Glossary("scroll_container", "Scroll-Container")}} `250px` hoch. Wir verwenden die Standardwerte für {{cssxref("animation-iteration-count")}} (`1`), {{cssxref("animation-delay")}} (`0s`) und {{cssxref("animation-direction")}} (`normal`). Wir setzen {{cssxref("animation-timing-function")}} auf `step-end` und {{cssxref("animation-fill-mode")}} auf `forward`, damit deutlicher zu erkennen ist, ob die Animation noch nicht begonnen hat, gerade läuft oder abgeschlossen ist. Weitere Informationen finden Sie im [Leitfaden zur Verwendung von CSS-Animationen](/de/docs/Web/CSS/Guides/Animations/Using).

Wenn Sie nach oben scrollen, schreitet die Animation voran. Wenn Sie nach unten scrollen, läuft sie rückwärts.

{{EmbedLiveSample("initial", "100%", "400")}}

In diesem Beispiel läuft die Animation, sobald ein beliebiger Teil des animierten Elements im Scrollport sichtbar ist. Standardmäßig beginnen View-Progress-Animationen genau dann, wenn die obere Kante des Elements auf die untere Kante des Scroll-Containers trifft. Sie enden bei einem Fortschritt von `100%`, wenn die Endkante des Elements auf die Anfangskante des Containers trifft – unabhängig von der Größe des Elements. Die Animation wird also standardmäßig angewendet, solange irgendein Teil des Elements im Scrollport sichtbar ist.

### Anbindungsbereiche von Animationen

Wenn in einer [View-Progress-Timeline](/de/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#view_progress_timelines) keine Eigenschaften für den Animationsbereich definiert sind, ist `<timeline-range-name>` gleich `normal`, was standardmäßig `cover` entspricht. Die Animation wird angewendet, solange ein beliebiger Teil des animierten Elements sichtbar ist. Der standardmäßige **Anbindungsbereich der Animation** ergibt sich somit aus der Höhe des Scroll-Containers plus der Höhe des animierten Elements; die zusätzliche Höhe liegt an der Endkante des Scrollbereichs. In unserem Beispiel ist der Scroll-Container `250px` hoch und das animierte Element `50px`, `250px` oder `500px`. Der vertikale Anbindungsbereich beträgt entsprechend `300px`, `500px` oder `750px`.

Der Fortschrittspunkt `0%` wird erreicht, wenn die Anfangskante des animierten Elements an der Endkante in den Scrollport eintritt. `100%` werden erreicht, wenn die Endkante des Elements den Scrollport über dessen Anfangskante verlässt. Beim vertikalen Scrollen sind dies die oberen und unteren Kanten von Element und Scrollport. Beim horizontalen Scrollen sind es – abhängig vom Schreibmodus – die linken und rechten beziehungsweise die rechten und linken Kanten.

Das folgende Diagramm zeigt die Position des animierten Elements bei den Fortschrittspunkten `0%` und `100%` für die drei Elementgrößen:

```html hidden live-sample___svg_view
<div>
  <svg viewBox="-1 -1 462 1252" xmlns="http://www.w3.org/2000/svg">
    <title>Default view progress timeline</title>
    <rect class="container" width="350" height="250" x="0" y="500" />
    <rect class="small end" width="100" height="50" x="10" y="450" />
    <rect class="medium end" width="100" height="250" x="125" y="250" />
    <rect class="large end" width="100" height="500" x="240" y="0" />
    <rect class="small start" width="100" height="50" x="10" y="750" />
    <rect class="medium start" width="100" height="250" x="125" y="750" />
    <rect class="large start" width="100" height="500" x="240" y="750" />
    <text y="520" x="360">100%</text>
    <line x1="0" x2="350" y1="500" y2="500" />
    <line x1="0" x2="350" y1="750" y2="750" />
    <text y="760" x="360">0%</text>
  </svg>
</div>
```

{{EmbedLiveSample("svg_view", "100%", "720")}}

Die gelben Elemente zeigen die Position des Elements, wenn der `from`-Keyframe angewendet wird – also bei `0%` Fortschritt des Animationsbereichs. Rot zeigt die Position des animierten Elements relativ zum Scrollport, wenn der `to`-Keyframe angewendet wird. Dies ist das Ende der Animation bei `100%` Fortschritt. Grau stellt den Scrollport dar.

Standardmäßig wird das Element animiert, während es „sichtbar“ ist. Diese Standarddefinition von „sichtbar“ passt jedoch möglicherweise nicht zu Ihren Anforderungen. Sie können festlegen, welche Kanten den Anbindungsbereich der Animation begrenzen, und anschließend dessen Anfang und Ende mithilfe der Animationsbereich-Eigenschaften versetzen.

### Eigenschaften des Animationsbereichs

Mit den {{cssxref("animation-range")}}-Eigenschaften können Sie einen benannten Timeline-Bereich wie `contain` oder `exit-crossing` angeben. Dadurch wird statt des standardmäßigen `cover`-Bereichs ein anderer Bereich verwendet. Zusätzlich können Sie einen {{cssxref("length-percentage")}}-Wert angeben, der den Anbindungsbereich von dessen Anfang aus einrückt. Prozentwerte beziehen sich auf den benannten beziehungsweise standardmäßigen Timeline-Bereich.

Benannte Timeline-Bereiche legen die Abschnitte einer [`ViewTimeline`](/de/docs/Web/API/ViewTimeline) fest, die den Bereich einer Animation bilden. Sie bestimmen damit Anfang und Ende des Anbindungsbereichs der Animation.

Die Eigenschaft `animation-range` ist eine Kurzschreibweise für {{cssxref("animation-range-start")}} und {{cssxref("animation-range-end")}}. `animation-range-start` legt die Position des animierten Elements beim Beginn der Animation fest. `animation-range-end` legt dessen Position beim Ende der Animation fest.

Im [Leitfaden zu Timeline-Bereichsnamen](/de/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names) erfahren Sie mehr über die verschiedenen benannten Bereiche. Dieser Leitfaden konzentriert sich darauf, wie Inset-Werte vom Typ {{cssxref("length-percentage")}} funktionieren.

## Insets mit Längenwerten festlegen

Die Eigenschaften `animation-range-start` und `animation-range-end` akzeptieren jeweils einen benannten Animationsbereich, einen Versatzwert vom Typ {{cssxref("length-percentage")}} oder beides. Jeder Längen- oder Prozentversatz wird vom _Anfang_ des Anbindungsbereichs der Animation aus gemessen.

Bei einem {{cssxref("length")}}-Wert ist der Versatz vergleichsweise leicht nachvollziehbar. Hier verwenden wir `animation-range-start` und `animation-range-end`, um die Animationstimeline einzurücken. Dadurch wird ein Teil des gesamten Anbindungsbereichs des Elements als aktives Intervall festgelegt. Die `<length>`-Werte geben Abstände vom Anfang des standardmäßigen `normal`-Anbindungsbereichs an.

```css live-sample___inset_length
.animated_element {
  animation-range-start: 1em;
  animation-range-end: 125px;
}
```

Anfang und Ende des Animationsbereichs liegen `1em` beziehungsweise `125px` vom Anfang des Anbindungsbereichs entfernt. Da der standardmäßige Timeline-Bereich `normal` ist und zu `cover` aufgelöst wird, liegt der Anfang des Anbindungsbereichs an der Block-Endkante des Containers.

```css hidden live-sample___inset_length
:root {
  --start: 1em;
  --end: 125px;
}

article {
  background-image: linear-gradient(
    to top,
    transparent calc(var(--start) - 1px),
    #cccccc calc(var(--start) - 1px) calc(var(--start) + 1px),
    transparent calc(var(--start) + 1px) calc(var(--end) - 1px),
    #cccccc calc(var(--end) - 1px) calc(var(--end) + 1px),
    transparent calc(var(--end) + 1px)
  );
}
```

{{EmbedLiveSample("inset_length", "100%", "400")}}

Wir haben Linien im Abstand von `1em` und `125px` zur Block-Endkante des Scroll-Containers hinzugefügt. Die Animation beginnt, wenn die Block-Anfangskante des animierten Elements die `1em`-Linie erreicht, und endet, wenn sie die `125px`-Linie erreicht.

Da der Anbindungsbereich sowohl für den Anfangs- als auch für den End-Inset zu `cover` aufgelöst wird, ist die Position der Insets hier recht einfach zu bestimmen.

### Einfluss benannter Bereiche auf Längenversätze

Der Versatz wird immer vom Anfang des zugehörigen Animationsbereichs aus gemessen. In diesem Beispiel setzen wir `animation-range-start` auf `50px` vom Anfang des standardmäßigen `normal`-Bereichs und `animation-range-end` auf `100px` vom Anfang des ausdrücklich festgelegten `entry`-Bereichs:

```css live-sample___different_length
.animated_element {
  animation-range-start: 50px;
  animation-range-end: entry 100px;
}
```

```html hidden live-sample___different_length live-sample___exit_length live-sample___exit_percent live-sample___center
<main>
  <article>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <p>Scroll down ⇩</p>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <section class="triple">
      <div>
        <i id="A" class="animated_element">50px</i>
        <i id="B" class="animated_element">250px</i>
        <i id="C" class="animated_element">500px</i>
      </div>
    </section>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <p>Scroll up ⇧</p>
  </article>
</main>
```

{{EmbedLiveSample("different_length", "100%", "310")}}

Da sowohl der `normal`- als auch der `entry`-Bereich an der Endkante des Containers beginnen, startet die Animation, wenn die Anfangskante des animierten Elements `50px` vom unteren Rand des Scrollports entfernt ist. Sie endet bei `100%` Fortschritt, wenn diese Kante `100px` vom unteren Rand entfernt ist – unabhängig von der Größe des Elements. Die Größe des `entry`-Bereichs unterscheidet sich zwar bei den drei Elementgrößen, spielt in diesem Fall aber keine Rolle.

### Längenversätze bei unterschiedlichen Bereichen

Die Größe des Bereichs ist relevant, wenn der Bereich nicht an der Endkante des Elements beginnt, wie bei `exit` und `exit-crossing`, oder wenn der Versatz ein Prozentwert ist. Zusammen mit der Möglichkeit, unterschiedliche Animationsbereichsnamen zu kombinieren, macht dies Versätze bei View-Progress-Timelines etwas schwieriger zu verstehen als [Timeline-Bereichsnamen](/de/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names) ohne Versatz.

Wenn Sie beispielsweise `exit` als Timeline-Bereichsnamen festlegen, ist die Größe des animierten Elements wichtig, weil sie die Position der Endkante des Bereichs bestimmt.

```css live-sample___exit_length
.animated_element {
  animation-range-start: entry 60px;
  animation-range-end: exit 75px;
}
```

Sowohl bei `entry` als auch bei `exit` entspricht die Größe des Bereichs der Größe des animierten Elements, höchstens jedoch der Größe des Scrollports. Daher entsprechen die Höhen der `entry`- und `exit`-Bereiche in den Beispielen mit `50px` und `250px` der Höhe des Elements. Im Beispiel mit `500px` wird die Bereichsgröße dagegen auf die Höhe des Scrollports von `250px` begrenzt.

{{EmbedLiveSample("exit_length", "100%", "310")}}

Wir haben zur Veranschaulichung einige Linien hinzugefügt: Die untere blaue Linie liegt `60px` von der Endkante des Scrollports entfernt, die obere rote Linie `75px` von derselben Kante. Dort beginnen beziehungsweise enden die Animationsbereiche.

Dieses Beispiel verdeutlicht mehrere wichtige Eigenschaften, die wir im Folgenden genauer erläutern:

- Versätze werden [von den jeweiligen benannten Bereichen aus gemessen](#messung_ab_der_anfangskante_des_bereichs).
- Versätze können [außerhalb der Scrollport-Kanten liegen](#außerhalb_der_scrollport-kanten).
- [Bereiche können in ihrer Größe begrenzt werden](#auswirkungen_der_begrenzung_der_bereichsgröße), wenn das animierte Element größer als der Scrollport ist.

#### Messung ab der Anfangskante des Bereichs

Da sich die Position eines Versatzes immer auf den Anfang des in der Deklaration angegebenen Animationsbereichs bezieht, beginnt die Animation bei allen drei Elementen, wenn ihre Anfangskante den Punkt `60px` vom Anfang des `entry`-Bereichs entfernt überquert.

Der Wert von `animation-range-end` legt fest, bei welcher Position die Animation endet. `exit 75px` bedeutet im Wesentlichen: „wenn `75px` des animierten Elements die Anfangskante des Scrollports passiert haben“. Das geschieht je nach Elementgröße an unterschiedlichen Stellen. Beim `50px` hohen Element tritt dieser Zustand erst `25px` nach dem Verlassen des Scrollports ein, wenn das Element nicht mehr sichtbar ist. Bei den `250px` und `500px` hohen Elementen liegt das Ende des Animationsbereichs dort, wo ihre untere Endkante die obere blaue Linie schneidet – `75px` von der Endkante des Scrollports entfernt. Warum sind ihre Endversätze gleich? Wegen der [Begrenzung der Bereichsgröße](#auswirkungen_der_begrenzung_der_bereichsgröße)! Die maximale Größe des benannten Animationsbereichs wird auf die Größe des Scrollports begrenzt. Der `exit`-Bereich ist daher für beide Elemente gleich groß, ebenso wie die Versätze an seinem Ende.

#### Außerhalb der Scrollport-Kanten

Bei unserem `50px` hohen Element ist der `exit`-Bereich `50px` hoch und grenzt an die Anfangskante des Scrollports. Wenn Sie für ein Element, das weniger als `75px` hoch ist, `animation-range-end: exit 75px` festlegen, liegt das Bereichsende außerhalb des Scrollports: Der Punkt `75px` vom Anfang des `exit`-Bereichs entfernt befindet sich jenseits der Anfangskante des Scrollports. In unserem Beispiel endet der Animationsbereich des `50px` hohen Elements, wenn dessen Anfangskante `75px` über die Anfangskante des Scrollports hinausbewegt wurde. Die Animation erreicht den `to`-Keyframe und löst das Ereignis [`animationend`](/de/docs/Web/API/Element/animationend_event) erst aus, wenn das Element um `25px` aus dem sichtbaren Bereich herausgescrollt wurde – sofern dies möglich ist.

Die Animation endet auch dann, wenn das Ende ihres Bereichs außerhalb des Scrollports liegt, solange bis zu diesem Punkt gescrollt werden kann. Hätten wir `animation-range-end: exit 250px` festgelegt, würde die Animation bei den mittelgroßen und großen Elementen enden, sobald deren Endkante den Scrollport an der Anfangskante des Containers verlässt.

Beim Endwert `exit 250px` endet die Animation des kleinen Elements möglicherweise nicht, weil nach dem Element eventuell nicht genügend Inhalt vorhanden ist, um bis zum Endpunkt zu scrollen.

#### Auswirkungen der Begrenzung der Bereichsgröße

Bei unserem `250px` hohen Container entspricht der `exit`-Bereich der Containergröße, wenn das animierte Element `250px` oder `500px` hoch ist. Der Bereich beginnt dann an der Endkante des Scroll-Containers. Bei einem Versatz von `75px` endet die Animation, wenn die Endkante des Elements `75px` von der Endkante des Scroll-Containers entfernt ist. Dies wird durch die obere rote Linie dargestellt.

Da sich die Position des Versatzes immer auf den Anfang des benannten oder standardmäßigen Animationsbereichs bezieht, beeinflusst die Begrenzung der Bereichsgröße in unserem Beispiel `animation-range-end` des großen Elements. Wir setzen das Bereichsende auf `exit 75px`, also `75px` vom Anfang des `exit`-Bereichs entfernt. Wenn das Element genauso groß wie der Scrollport ist (unser `250px`-Element) oder größer (unser `500px`-Element), liegt das Ende des Animationsbereichs `75px` von der Endkante des Scrollports entfernt. Dies entspricht `75px` vom Anfang des auf die Scrollportgröße begrenzten `exit`-Bereichs.

```css hidden live-sample___exit_length
article {
  background-image: linear-gradient(
    to top,
    transparent 59.5px,
    blue 59.5px 60.5px,
    transparent 60.5px 74.5px,
    red 74.5px 75.5px,
    transparent 75.5px /* 174.5px,
    green 174.5px 154.5px,
    transparent 175.5px*/
  );
}
.animated_element {
  align-self: flex-end;
}
```

```css hidden live-sample___different_length live-sample___exit_length live-sample___exit_percent live-sample___center
@layer setup {
  #A {
    height: 50px;
  }
  #B {
    height: 250px;
  }
  #C {
    height: 500px;
  }
  div {
    display: flex;
    gap: 1em;
  }
  main {
    padding: 20px 0 0 20px;
    margin-bottom: 2em;
  }
  article {
    outline: 3px dashed;
    width: 475px;
    margin: auto;
    overflow: scroll;
    position: relative;
    height: 250px;
    box-sizing: content-box;
    background-image: linear-gradient(
      to top,
      transparent 49.5px,
      #666666 49.5px 50.5px,
      transparent 50.5px 99.5px,
      #666666 99.5px 100.5px,
      transparent 100.5px
    );
    background-origin: content-box;
  }

  p {
    padding: 10px;
    margin: 10px;
  }

  .animated_element {
    --clr: yellow;
    background-color: hsl(from var(--clr) h s calc(l * 1.4));
    display: block;
    animation: showAnim step-end 1 forwards;
    animation-timeline: view();
    flex: 1 0 auto;
  }

  i {
    font-family: sans-serif;
    font-size: 1.5rem;
  }

  @keyframes showAnim {
    from {
      --clr: green;
    }
    to {
      --clr: red;
    }
  }
  @layer no-support {
    @supports not (animation-timeline: view()) {
      body::before {
        content: "Your browser doesn't support view progress scrolling.";
        background-color: wheat;
        display: block;
        text-align: center;
      }
    }
  }
}
```

### Negative Längenwerte

Bisher waren alle Versätze größer als null. Auch negative Längenwerte sind jedoch zulässig. Ein negativer Versatz für `animation-range-start` verlängert den Bereich, während ein negativer Versatz für `animation-range-end` ihn verkürzt.

Vergleichen wir die negativen Insets mit den Werten `0`:

```css live-sample___exit_length_negative
#A {
  animation-range-start: contain -25px;
  animation-range-end: exit -25px;
}
#B {
  animation-range-start: contain 0;
  animation-range-end: exit 0;
}
```

{{EmbedLiveSample("exit_length_negative", "100%", "380")}}

Der erste Animationsbereich ist um `25px` in Richtung der Endkante des Containers versetzt.

```css hidden live-sample___exit_length_negative
fieldset.double {
  display: none;
}
#A::after {
  content: " (-25px)";
}
#B::after {
  content: " (0)";
}
```

## Insets mit Prozentwerten festlegen

Wie Längenwerte geben auch Prozentwerte Versätze vom _Anfang_ des Anbindungsbereichs der Animation an. Die Prozentwerte beziehen sich auf die Ausdehnung des Timeline-Bereichs, nicht auf den Scrollport. Deshalb sind sie für die meisten Menschen weniger intuitiv als Längenwerte – auch wenn diese ebenfalls nicht immer leicht nachzuvollziehen sind.

Hier verwenden wir `animation-range-start` und `animation-range-end`, um die Animationstimeline einzurücken. Wir nutzen dieselben Eigenschaften wie zuvor, legen aber `<percentage>`-Werte statt `<length>`-Werten fest:

```css live-sample___inset_percent
.animated_element {
  animation-range-start: 20%;
  animation-range-end: 60%;
}
```

```css hidden live-sample___inset_percent live-sample___inset_cover
i {
  background-image: linear-gradient(
    to bottom,
    transparent calc(20% - 1px),
    #33333333 calc(20% - 1px) calc(20% + 1px),
    transparent calc(20% + 1px) calc(60% - 1px),
    #33333333 calc(60% - 1px) calc(60% + 1px),
    transparent calc(60% + 1px)
  );
}
article {
  --total: calc(var(--animElHeight) + 250px);
  background-image:
    linear-gradient(
      to top,
      transparent 0 calc(var(--total) * 0.2 - 1px),
      green calc(var(--total) * 0.2 - 1px) calc((var(--total) * 0.2) + 1px),
      transparent calc(var(--total) * 0.2 + 1px)
    ),
    linear-gradient(
      to top,
      transparent 0 calc(var(--total) * 0.6 - 1px),
      red calc(var(--total) * 0.6 - 1px) calc((var(--total) * 0.6) + 1px),
      transparent calc(var(--total) * 0.6 + 1px)
    ),
    linear-gradient(
      to top,
      transparent 0 calc(var(--containerHeight) * 0.2 - 0.5px),
      #33333333 calc(var(--containerHeight) * 0.2 - 0.5px)
        calc(var(--containerHeight) * 0.2 + 0.5px),
      transparent calc(var(--containerHeight) * 0.2 + 0.5px)
        calc(var(--containerHeight) * 0.6 - 0.5px),
      #33333333 calc(var(--containerHeight) * 0.6 - 0.5px)
        calc(var(--containerHeight) * 0.6 + 0.5px),
      transparent 0 calc(var(--containerHeight) * 0.6 + 0.5px)
    );
  background-attachment: local, local, fixed;
}
```

Damit beginnt das aktive Intervall bei `20%` des standardmäßigen Anbindungsbereichs und endet bei `60%` desselben Bereichs. Der standardmäßige `normal`-Anbindungsbereich verhält sich wie [`cover`](/de/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names#cover) und umfasst die Höhe des Scroll-Containers plus die Höhe des animierten Elements. Der Bereich unterscheidet sich daher je nach ausgewähltem Optionsfeld.

{{EmbedLiveSample("inset_percent", "100%", "400")}}

Zur Veranschaulichung verlaufen zwei dunkle Linien durch den Container. Sie markieren die Punkte `20%` und `60%` des gesamten Animationsbereichs. Die Animation beginnt, wenn die Block-Anfangskante den `20%`-Punkt erreicht, der durch die untere grüne Linie markiert ist. Sie endet, wenn die Block-Anfangskante `60%` des `normal`-Bereichs durchlaufen hat, also an der oberen roten Linie.

Nur beim `50px` hohen Element befindet sich dessen Oberkante noch im Scrollport, wenn die Animation endet. Bei Auswahl von `250px` oder `500px` sind keine oberen roten Linien zu sehen, weil das Ende des Animationsbereichs außerhalb des Scrollports liegt.

Je nach Höhe des animierten Elements liegt die `20%`-Marke `60px`, `100px` oder `150px` von der Endkante des Scrollports entfernt. Sie wird durch die grüne Linie dargestellt, die immer im Scrollport liegt. Die `60%`-Marke liegt `180px`, `300px` oder `450px` von derselben Kante entfernt. Sie wird durch eine rote Linie dargestellt, die nur beim `50px` hohen Element sichtbar ist.

Zur Veranschaulichung verlaufen außerdem zwei hellgraue Linien bei `20%` und `60%` der Scrollporthöhe durch den Container. Sie liegen `50px` beziehungsweise `150px` vom unteren Rand des Scrollports entfernt. Da sich die Prozentwerte von `animation-range-*` auf den Timeline-Bereich und nicht auf den Scrollport beziehen, zeigen diese Linien lediglich, dass die Prozentmarken **nicht** übereinstimmen. Zusätzlich verlaufen zwei waagerechte hellgraue Linien bei den jeweiligen `20%`- und `60%`-Marken durch jedes animierte Element. Wenn die Animation eines Elements beginnt beziehungsweise endet, stimmen diese Linien mit den hellgrauen Linien des Scrollports überein.

Die folgende Abbildung zeigt die Positionen der animierten Elemente beim Beginn der Animation (dem `0%`-Keyframe) und bei ihrem Ende (dem `100% keyframe`). Zum Vergleich zeigt sie sowohl die Insets der vorigen Demonstration als auch die Timeline ohne Insets.

```html hidden live-sample___svg_insets2
<div>
  <svg viewBox="-1 -1 482 1252" xmlns="http://www.w3.org/2000/svg">
    <title>Default view progress timeline with insets</title>
    <rect class="container" width="350" height="250" x="0" y="500" />
    <rect class="small end" width="100" height="50" x="10" y="571" />
    <rect class="medium end" width="100" height="250" x="120" y="450" />
    <rect class="large end" width="100" height="500" x="230" y="300" />
    <rect class="small start" width="100" height="50" x="10" y="689" />
    <rect class="medium start" width="100" height="250" x="120" y="649" />
    <rect class="large start" width="100" height="500" x="230" y="600" />
    <rect width="96" height="48" x="122" y="602" fill="url(#g)" />
    <rect width="96" height="198" x="232" y="527" fill="url(#g)" />
    <text y="610" x="385">60%</text>
    <line x1="0" x2="385" y1="600" y2="600" />
    <line x1="0" x2="385" y1="700" y2="700" />
    <text y="710" x="385">20%</text>
  </svg>
  <svg viewBox="-1 -1 482 1252" xmlns="http://www.w3.org/2000/svg">
    <title>Default view progress timeline</title>
    <rect class="container" width="350" height="250" x="0" y="500" />
    <rect class="small end" width="100" height="50" x="10" y="450" />
    <rect class="medium end" width="100" height="250" x="125" y="250" />
    <rect class="large end" width="100" height="500" x="240" y="0" />
    <rect class="small start" width="100" height="50" x="10" y="750" />
    <rect class="medium start" width="100" height="250" x="125" y="750" />
    <rect class="large start" width="100" height="500" x="240" y="750" />
    <text y="520" x="385">100%</text>
    <line x1="0" x2="385" y1="500" y2="500" />
    <line x1="0" x2="385" y1="750" y2="750" />
    <text y="760" x="390">0%</text>
  </svg>
</div>
```

{{EmbedLiveSample("svg_insets2", "100%", "710")}}

Wie zuvor zeigt Gelb die Position des Elements, wenn der `from`-Keyframe angewendet wird, Rot die Position beim `to`-Keyframe und Grau den Scrollport. Die schraffierten Bereiche zeigen, wo sich die roten und gelben Darstellungen der Elemente überlappen. Zur Veranschaulichung haben wir gestrichelte schwarze horizontale Linien bei `20%` und `60%` der Scrollporthöhe eingefügt, jeweils vom unteren Rand aus gemessen.

Die Animation beginnt erst, wenn das Element die `20%`-Marke des Anbindungsbereichs erreicht. Je nach Elementgröße liegt dieser Punkt `60px`, `100px` oder `150px` vom unteren Rand des Scrollports entfernt. Die Position des Elements an diesem Punkt – wenn der `from`- beziehungsweise `0%`-Keyframe angewendet wird – ist gelb dargestellt.

Rot zeigt die Position des animierten Elements relativ zum Scrollport, wenn der `to`- beziehungsweise `100%`-Keyframe angewendet wird und die Animation endet. Je nach Elementgröße liegt dieser Punkt `180px`, `300px` oder `450px` vom unteren Rand des Scrollports entfernt. Die Animation läuft, während sich das Element zwischen der `from`- und der `to`-Position befindet.

Vielleicht ist Ihnen an den gestrichelten horizontalen Linien etwas aufgefallen: Beim Beginn der Animation liegt die Linie, die `20%` von der Endkante des Scrollports entfernt ist, auch `20%` von der _Oberkante_ des animierten Elements entfernt. Beim Ende der Animation liegt die Linie, die `60%` von der Endkante des Scrollports entfernt ist, auch `60%` von der _Oberkante_ des Elements entfernt. Dies wurde in der interaktiven Demonstration durch die sehr hellgrauen Linien veranschaulicht.

### Die Größe des animierten Elements ist wichtig

Wie wir beim [Festlegen von Insets mit Längenwerten](#insets_mit_längenwerten_festlegen) gesehen haben, kann die Größe des animierten Elements einen Unterschied machen. Bei Animationsbereichen beziehen sich Prozentwerte auf die Größe des Anbindungsbereichs, nicht auf den Scrollport. Bei den meisten benannten Bereichen hängt die Größe des Anbindungsbereichs teilweise von der Elementgröße ab. Weil Prozentwerte auf der Bereichsgröße beruhen, beeinflusst der benannte Bereich die berechnete Größe der Insets. Je nach Bereichsname kann sich auch die Anfangsposition ändern. Das wirkt sich auf die Position des Bereichs und damit auf die Position der Fortschrittspunkte aus.

In diesem Beispiel definieren wir einen aktiven Bereich, der `40%` der Größe des animierten Elements umfasst:

```css live-sample___exit_percent
.animated_element {
  animation-range-start: exit-crossing -20%;
  animation-range-end: exit-crossing 20%;
}
```

```css hidden live-sample___exit_percent
article {
  background-image: none;
}
body .animated_element {
  align-self: start;
}
```

{{EmbedLiveSample("exit_percent", "100%", "400")}}

Die Animation erstreckt sich über `40%` des Anbindungsbereichs. Achten Sie beim Scrollen darauf, wie der Bereich mit zunehmender Elementgröße länger wird. Bei `exit-crossing` wird der Animationsbereich nicht gekürzt: Er entspricht der Größe des animierten Elements, auch wenn dieses größer als der Scrollport ist. Der Bereich grenzt an die Anfangskante des Scrollports und reicht bei größeren Elementen über dessen Endkante hinaus.

Mit den Insets `-20%` und `20%` erstreckt sich die Animation des `50px` hohen Elements über `20px`: Sie beginnt, wenn dessen Endkante `-10px` vom Bereichsanfang entfernt ist – also `60px` davon, den Bildschirm zu verlassen – und endet, wenn die Endkante noch `40px` vom Verlassen des Bildschirms entfernt ist. Das mittelgroße Element wird über `100px` animiert: Die Animation beginnt, wenn seine Endkante `-50px` vom Bereichsanfang entfernt ist, also `50px` außerhalb der Endkante des Scrollports, und endet, wenn die Endkante `50px` innerhalb des Scrollports liegt. Das große Element wird über `200px` animiert. Die Animation beginnt, wenn seine Unterkante `600px` von der Anfangskante des Containers entfernt ist und nur `150px` des Elements sichtbar sind. Sie endet, wenn die Unterkante `400px` von dieser Anfangskante entfernt ist und `100px` über die Anfangskante hinausgescrollt wurden.

### Prozentwerte bezogen auf den Scrollport

Beim Festlegen von Prozentversätzen ist `contain` der am einfachsten nachzuvollziehende benannte Timeline-Bereich. Bei `contain` entspricht die Größe des Animationsbereichs der Größe des Scrollports. Anfangs- und Endprozentwerte beziehen sich daher auf den Scrollport. Wenn Sie Versätze verwenden, kann es deshalb sinnvoll sein, `contain` festzulegen, statt den Bereich beim Standardwert zu belassen, der zu `cover` aufgelöst wird.

Der `contain`-Bereich _enthält_ die Animation vollständig innerhalb des Scrollports. Er beschreibt den Bereich, in dem die Hauptbox entweder vollständig innerhalb ihres Sichtbarkeitsbereichs im Scrollport liegt oder diesen vollständig bedeckt. Bei `contain` kann ein Element, das höchstens so groß wie der Scrollport ist, vollständig sichtbar sein. Ist das Element allerdings genauso groß wie der Container, erstreckt sich die Animation über `0px`. Das bedeutet, dass sie zwar ausgeführt wird, für Benutzer aber nicht sichtbar ist.

Mit anderen Worten: Ohne die Größe des Containers oder der animierten Elemente kennen zu müssen, können wir die Animation auf die Mitte des Scrollports beschränken. Ist das Element genauso groß wie der Scrollport, läuft die Animation allerdings über `0px`.

```css live-sample___center
.animated_element {
  animation-range-start: contain 25%;
  animation-range-end: contain 75%;
}
```

```css hidden live-sample___center
article {
  background-image: linear-gradient(
    transparent 25%,
    #ededed 25% 75%,
    transparent 75%
  );
}
body .animated_element {
  align-self: center;
}

.animated_element {
  background-image:
    linear-gradient(black, black), linear-gradient(black, black);
  background-size: 1px 1px;
  background-position:
    center 25%,
    center 75%;
  background-repeat: repeat-x;
}
```

{{EmbedLiveSample("center", "100%", "310")}}

Die horizontalen Linien markieren die mittlere Hälfte des Scrollports und die mittlere Hälfte jedes animierten Elements.

```html hidden live-sample___svg_contain live-sample___svg_insets2 live-sample___svg_view
<svg class="gradient">
  <title>Striped repeating gradient</title>
  <defs>
    <linearGradient
      id="g"
      x1="0"
      y1="0"
      x2="20"
      y2="20"
      spreadMethod="repeat"
      gradientUnits="userSpaceOnUse">
      <stop offset="50%" stop-color="red" />
      <stop offset="50%" stop-color="yellow" />
    </linearGradient>
  </defs>
</svg>
```

```css hidden live-sample___svg_contain live-sample___svg_insets2 live-sample___svg_view
body::before {
  display: block;
  text-align: center;
  font-family: sans-serif;
  font-size: 1.5rem;
}
div {
  display: flex;
  gap: 20px;
}
svg {
  width: 260px;
}
rect {
  stroke: black;
  stroke-width: 3;
}
.start {
  fill: yellow;
}
.end {
  fill: red;
}
.container {
  fill: #dedede;
}
text {
  font: 40px monospace;
  fill: black;
}
line {
  stroke: black;
  stroke-width: 2;
  stroke-dasharray: 7;
}
.gradient {
  height: 1px;
  width: 1px;
  position: absolute;
  top: -100px;
}
```

```html hidden live-sample___initial live-sample___entry_exit live-sample___inset_percent live-sample___inset_length live-sample___inset_cover live-sample___inset_contain live-sample___cover_contain live-sample___exit_length_negative live-sample___entry_crossing live-sample___exit_crossing
<main>
  <article>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <p>Scroll down ⇩</p>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <section class="one animated_element">
      <div>
        <i>Animated Element</i>
        <span></span>
      </div>
    </section>
    <section class="double">
      <div>
        <i id="A" class="animated_element">A</i>
        <i id="B" class="animated_element">B</i>
      </div>
    </section>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <p>Scroll up ⇧</p>
  </article>
</main>
```

```html hidden live-sample___initial live-sample___entry_exit live-sample___inset_percent live-sample___inset_length live-sample___inset_cover live-sample___inset_contain live-sample___cover_contain live-sample___entry_crossing live-sample___exit_crossing live-sample___exit_length_negative
<fieldset>
  <legend>Select the height of the animated element</legend>

  <label><input name="height" value="50" type="radio" checked /> 50px</label>
  <label><input name="height" value="250" type="radio" /> 250px</label>
  <label><input name="height" value="500" type="radio" /> 500px</label>
</fieldset>
<fieldset class="double">
  <legend>Select the animation range</legend>

  <label><input name="range" value="20" type="radio" checked />20% / 60%</label>
  <label><input name="range" value="0" type="radio" /> 0% / 100%</label>
</fieldset>
```

```css hidden live-sample___initial live-sample___entry_exit live-sample___inset_percent live-sample___inset_length live-sample___inset_cover live-sample___inset_contain live-sample___cover_contain live-sample___exit_length_negative live-sample___entry_crossing live-sample___exit_crossing
@layer {
  :root {
    --animElHeight: 50px;
    --animElHeightWord: "50px";
    --barColor: black;
    padding-top: 20px;
    --containerHeight: 250px;
  }
  body:has(input[value="250"]:checked) {
    --animElHeight: 250px;
    --animElHeightWord: "250px";
  }
  body:has(input[value="500"]:checked) {
    --animElHeight: 500px;
    --animElHeightWord: "500px";
  }
  main {
    padding: 20px 0 0 20px;
    margin-bottom: 2em;
  }
  article {
    outline: 3px dashed;
    width: 475px;
    margin: auto;
    overflow: scroll;
    position: relative;
    height: var(--containerHeight);
    box-sizing: content-box;
  }

  p {
    padding: 10px;
    margin: 10px;
  }

  section {
    --clr: yellow;
    --words: "Animation not started";
    position: relative;
    margin: 20px;
    text-align: center;
  }
  .one,
  .double i {
    animation: showAnim step-end 1 forwards;
    animation-timeline: view();
  }
  i,
  .animated_element {
    background-color: hsl(from var(--clr) h s calc(l * 1.4));
    display: block;
    height: var(--animElHeight);
    line-height: var(--animElHeight);
  }
  span {
    background-color: hsl(from var(--clr) h s 90%);
    border: 5px solid hsl(from var(--clr) h s 20%);
    min-width: 250px;
    height: 30px;
    line-height: 30px;
  }
  span,
  i {
    font-family: sans-serif;
    font-size: 1.5rem;
  }
  span::before {
    content: var(--words);
  }
  span {
    position: fixed;
    top: 10px;
    left: 10px;
    padding: 10px;
  }
  i::after {
    content: " ( " var(--animElHeightWord) " )";
  }
  label {
    padding-right: 2em;
  }
  legend {
    margin-top: 2em;
  }

  @keyframes showAnim {
    from {
      --clr: green;
      --words: "Currently animating";
    }
    to {
      --clr: red;
      --words: "Animation complete";
    }
  }
  body::before {
    display: block;
    text-align: center;
    font-family: sans-serif;
    font-size: 1.5rem;
  }

  @layer no-support {
    @supports not (animation-timeline: view()) {
      body::before {
        content: "Your browser doesn't support view progress scrolling.";
        background-color: wheat;
        display: block;
        text-align: center;
      }
    }
  }
}
```

```css hidden live-sample___initial live-sample___inset_percent live-sample___inset_length live-sample___inset_cover live-sample___inset_contain
.double {
  display: none;
}
```

```css hidden live-sample___cover_contain live-sample___exit_length_negative live-sample___entry_crossing live-sample___exit_crossing live-sample___entry_exit
.one {
  display: none;
}
.double div {
  display: flex;
  gap: 10px;
}
```

## Siehe auch

- Datentyp {{cssxref("timeline-range-name")}}
- [Keyframe-Selektoren](/de/docs/Web/CSS/Reference/Selectors/Keyframe_selectors)
- [Timelines für scrollgesteuerte Animationen](/de/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines)
- Modul für [scrollgesteuerte Animationen](/de/docs/Web/CSS/Guides/Scroll-driven_animations)
- Modul für [CSS-Animationen](/de/docs/Web/CSS/Guides/Animations)
- [Web Animations API](/de/docs/Web/API/Web_Animations_API)
