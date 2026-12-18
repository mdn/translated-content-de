---
title: "ARIA: sectionheader-Rolle"
short-title: sectionheader
slug: Web/Accessibility/ARIA/Reference/Roles/sectionheader_role
l10n:
  sourceCommit: ea44523accc72919fbe4abf0b36d8ed32b7bd9c8
---

Die `sectionheader`-Rolle kennzeichnet den einleitenden Inhalt eines Seitenabschnitts, etwa dessen Überschrift, einen einleitenden Text oder Metadaten wie Autor und Veröffentlichungsdatum.

```html
<article>
  <div role="sectionheader">
    <h2>Everyday Pad Thai</h2>
    <p>Posted on <time datetime="2026-09-23">September 23</time> by Dara.</p>
  </div>
  <!-- article content -->
</article>
```

Dies ist der Header eines Artikels. Es wird empfohlen, stattdessen das Element {{HTMLElement('header')}} zu verwenden:

```html
<article>
  <header>
    <h2>Everyday Pad Thai</h2>
    <p>Posted on <time datetime="2026-09-23">September 23</time> by Dara.</p>
  </header>
  <!-- article content -->
</article>
```

## Beschreibung

Die `sectionheader`-Rolle kennzeichnet den Header des Abschnitts, in dem das Element verschachtelt ist, beispielsweise eines {{HTMLElement('article')}}- oder {{HTMLElement('section')}}-Elements oder eines Elements mit der Rolle [`region`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/region_role). Sie ist das Gegenstück auf Abschnittsebene zur Landmark-Rolle [`banner`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role). Ein `banner` enthält seitenübergreifende Inhalte, die auf jeder Seite wiederholt werden, etwa das Logo und die globale Navigation. Ein `sectionheader` leitet dagegen nur den eigenen Abschnitt ein.

Die `sectionheader`-Rolle ist keine [Landmark-Rolle](/de/docs/Web/Accessibility/ARIA/Reference/Roles#3._landmark_roles). Daher kann eine Seite so viele Abschnitts-Header enthalten, wie sie Abschnitte hat.

Ein {{HTMLElement('header')}}-Element hat die Rolle `sectionheader`, wenn es in beliebiger Tiefe in einem {{HTMLElement('article')}}-, {{HTMLElement('aside')}}-, {{HTMLElement('main')}}-, {{HTMLElement('nav')}}- oder {{HTMLElement('section')}}-Element verschachtelt ist. Andernfalls hat es die Rolle `banner`.

### Zugehörige ARIA-Rollen, -Zustände und -Eigenschaften

- [`aria-label`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) und [`aria-labelledby`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby)
  - : Geben dem Abschnitts-Header einen zugänglichen Namen. Browser und unterstützende Technologien stellen die `sectionheader`-Rolle eines Elements möglicherweise nicht bereit, wenn es keinen zugänglichen Namen hat, nicht fokussierbar ist und keine anderen globalen ARIA-Attribute besitzt.

> [!NOTE]
> Die Verwendung des Elements {{HTMLElement('header')}} innerhalb eines Abschnitts vermittelt automatisch, dass das Element die Rolle `sectionheader` hat. Bevorzugen Sie das semantische HTML-Element gegenüber der ARIA-Rolle.

## Bewährte Vorgehensweisen

### HTML bevorzugen

Ein {{HTMLElement('header')}}-Element innerhalb eines {{HTMLElement('article')}}-, {{HTMLElement('aside')}}-, {{HTMLElement('main')}}-, {{HTMLElement('nav')}}- oder {{HTMLElement('section')}}-Elements erhält die Rolle `sectionheader`. Verwenden Sie nach Möglichkeit `<header>` statt `role="sectionheader"`.

### `banner` für den Website-Header verwenden

Verwenden Sie `sectionheader` nicht für Header-Inhalte, die auf jeder Seite einer Website wiederholt werden. Verwenden Sie stattdessen ein `<header>`-Element, das nicht in einem abschnittsbildenden Element verschachtelt ist, oder die Rolle [`banner`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role).

## Beispiele

### Website-Header und Artikel-Header

Im folgenden Beispiel hat die Seite zwei {{HTMLElement('header')}}-Elemente. Das erste ist ein direktes Kindelement von {{HTMLElement('body')}} und hat daher die Rolle `banner`. Das zweite ist in einem {{HTMLElement('article')}}-Element verschachtelt und hat daher die Rolle `sectionheader`.

```html
<body>
  <header>
    <a href="/">Recipes</a>
    <nav>
      <!-- site navigation -->
    </nav>
  </header>
  <main>
    <article>
      <header>
        <h2>Everyday Pad Thai</h2>
        <p>
          Posted on <time datetime="2026-09-23">September 23</time> by Dara.
        </p>
      </header>
      <!-- article content -->
    </article>
  </main>
</body>
```

## Spezifikationen

{{Specifications}}

## Siehe auch

- Das Element {{HTMLElement('header')}}
- [ARIA: `banner`-Rolle](/de/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role)
- [ARIA: `sectionfooter`-Rolle](/de/docs/Web/Accessibility/ARIA/Reference/Roles/sectionfooter_role)
- [ARIA: `region`-Rolle](/de/docs/Web/Accessibility/ARIA/Reference/Roles/region_role)
- [HTML-Abschnitte und Gliederungen verwenden](/de/docs/Web/HTML/Reference/Elements/Heading_Elements)
