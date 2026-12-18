---
title: "ARIA: Rolle sectionfooter"
short-title: sectionfooter
slug: Web/Accessibility/ARIA/Reference/Roles/sectionfooter_role
l10n:
  sourceCommit: ea44523accc72919fbe4abf0b36d8ed32b7bd9c8
---

Die Rolle `sectionfooter` kennzeichnet Informationen zu einem Abschnitt einer Seite, etwa Angaben zur Autorenschaft, Links zu verwandten Dokumenten oder Urheberrechtsinformationen, die nur für diesen Abschnitt gelten.

```html
<article>
  <h2>Everyday Pad Thai</h2>
  <!-- article content -->
  <div role="sectionfooter">
    <p>Written by Dara. <a href="#">More recipes by Dara</a>.</p>
  </div>
</article>
```

Dies ist der Footer eines Artikels. Es wird empfohlen, stattdessen das Element {{HTMLElement('footer')}} zu verwenden:

```html
<article>
  <h2>Everyday Pad Thai</h2>
  <!-- article content -->
  <footer>
    <p>Written by Dara. <a href="#">More recipes by Dara</a>.</p>
  </footer>
</article>
```

## Beschreibung

Die Rolle `sectionfooter` kennzeichnet den Footer des Abschnitts, in dem sich das Element befindet, beispielsweise eines {{HTMLElement('article')}}, eines {{HTMLElement('section')}} oder eines Elements mit der Rolle [`region`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/region_role). Sie ist das Gegenstück auf Abschnittsebene zur Landmark-Rolle [`contentinfo`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role). Eine `contentinfo`-Landmark enthält Informationen über die gesamte Seite oder Website, beispielsweise Urheberrechtsinformationen und Datenschutzhinweise, die auf jeder Seite zu finden sind. Ein `sectionfooter` enthält dagegen nur Informationen über den eigenen Abschnitt.

Die Rolle `sectionfooter` ist keine [Landmark-Rolle](/de/docs/Web/Accessibility/ARIA/Reference/Roles#3._landmark_roles). Eine Seite kann daher so viele Abschnitts-Footer haben, wie sie Abschnitte hat.

Ein {{HTMLElement('footer')}}-Element hat die Rolle `sectionfooter`, wenn es sich in beliebiger Verschachtelungstiefe innerhalb eines {{HTMLElement('article')}}, {{HTMLElement('aside')}}, {{HTMLElement('main')}}, {{HTMLElement('nav')}} oder {{HTMLElement('section')}} befindet. Andernfalls hat es die Rolle `contentinfo`.

### Zugehörige ARIA-Rollen, -Zustände und -Eigenschaften

- [`aria-label`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) und [`aria-labelledby`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby)
  - : Geben Sie dem Abschnitts-Footer einen zugänglichen Namen. Browser und assistive Technologien stellen die Rolle `sectionfooter` eines Elements möglicherweise nicht bereit, wenn es keinen zugänglichen Namen hat, nicht fokussierbar ist und keine anderen globalen ARIA-Attribute besitzt.

> [!NOTE]
> Wenn Sie das Element {{HTMLElement('footer')}} innerhalb eines Abschnitts verwenden, wird damit automatisch vermittelt, dass das Element die Rolle `sectionfooter` hat. Bevorzugen Sie das semantische HTML-Element gegenüber der ARIA-Rolle.

## Bewährte Vorgehensweisen

### HTML bevorzugen

Wenn Sie ein {{HTMLElement('footer')}}-Element innerhalb eines {{HTMLElement('article')}}, {{HTMLElement('aside')}}, {{HTMLElement('main')}}, {{HTMLElement('nav')}} oder {{HTMLElement('section')}} verwenden, erhält es die Rolle `sectionfooter`. Verwenden Sie nach Möglichkeit `<footer>` statt `role="sectionfooter"`.

### `contentinfo` für den Website-Footer verwenden

Verwenden Sie `sectionfooter` nicht für Inhalte, die auf jeder Seite einer Website wiederholt werden. Verwenden Sie dafür die Rolle [`contentinfo`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role) oder ein `<footer>`-Element, das nicht in ein abschnittsbildendes Element verschachtelt ist.

## Beispiele

### Website-Footer und Artikel-Footer

Im folgenden Beispiel hat die Seite zwei {{HTMLElement('footer')}}-Elemente. Das erste ist in ein {{HTMLElement('article')}} verschachtelt und hat daher die Rolle `sectionfooter`. Das zweite ist ein direktes Kindelement von {{HTMLElement('body')}} und hat daher die Rolle `contentinfo`.

```html
<body>
  <main>
    <article>
      <h2>Everyday Pad Thai</h2>
      <!-- article content -->
      <footer>
        <p>
          Filed under <a href="#">Noodles</a> and <a href="#">Thai</a>.
          <a href="#">Leave a comment</a>.
        </p>
      </footer>
    </article>
  </main>
  <footer>
    <p>© 2026 Recipes. <a href="#">Privacy policy</a>.</p>
  </footer>
</body>
```

## Spezifikationen

{{Specifications}}

## Siehe auch

- Das Element {{HTMLElement('footer')}}
- [ARIA: Rolle `contentinfo`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role)
- [ARIA: Rolle `sectionheader`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/sectionheader_role)
- [ARIA: Rolle `region`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/region_role)
- [HTML-Abschnitte und Dokumentgliederungen verwenden](/de/docs/Web/HTML/Reference/Elements/Heading_Elements)
