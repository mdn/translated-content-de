---
title: HTML-Element `<header>`
short-title: <header>
slug: Web/HTML/Reference/Elements/header
l10n:
  sourceCommit: ea44523accc72919fbe4abf0b36d8ed32b7bd9c8
---

Das **`<header>`**-Element von [HTML](/de/docs/Web/HTML) steht für einleitende Inhalte, typischerweise eine Gruppe einleitender Elemente oder Navigationshilfen. Es kann Überschriftenelemente, aber auch ein Logo, ein Suchformular, einen Autorennamen und andere Elemente enthalten.

{{InteractiveExample("HTML Demo: &lt;header&gt;", "tabbed-standard")}}

```html interactive-example
<header>
  <a class="logo" href="#">Cute Puppies Express!</a>
</header>

<article>
  <header>
    <h1>Beagles</h1>
    <time>08.12.2014</time>
  </header>
  <p>
    I love beagles <em>so</em> much! Like, really, a lot. They're adorable and
    their ears are so, so snugly soft!
  </p>
</article>
```

```css interactive-example
.logo {
  background: left / cover
    url("/shared-assets/images/examples/puppy-header.jpg");
  display: flex;
  height: 120px;
  align-items: center;
  justify-content: center;
  font:
    bold calc(1em + 2 * (100vw - 120px) / 100) "Dancing Script",
    fantasy;
  color: #ff0083;
  text-shadow: black 2px 2px 0.2rem;
}

header > h1 {
  margin-bottom: 0;
}

header > time {
  font: italic 0.7rem sans-serif;
}
```

## Attribute

Dieses Element unterstützt nur die [globalen Attribute](/de/docs/Web/HTML/Reference/Global_attributes).

## Verwendungshinweise

Wenn das `<header>`-Element weder in [gliedernden Inhalten](/de/docs/Web/HTML/Guides/Content_categories#sectioning_content) noch in {{htmlelement("main")}} oder einem Element mit derselben ARIA-Rolle wie der impliziten ARIA-Rolle dieser Elemente verschachtelt ist, entspricht seine Bedeutung der seitenweiten Landmark-Rolle [`banner`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role). Es definiert einen globalen Seitenkopf, der üblicherweise ein Logo, einen Unternehmensnamen, eine Suchfunktion und möglicherweise die globale Navigation oder einen Slogan enthält. Er befindet sich in der Regel am Anfang der Seite.

Ist das `<header>`-Element dagegen in einem der genannten Elemente verschachtelt, verliert es seinen Landmark-Status und steht für eine Gruppe einleitender Elemente oder Navigationshilfen für den umgebenden Abschnitt. Es enthält üblicherweise die Überschrift des umgebenden Abschnitts (ein Element von `h1` bis `h6`) und optional eine Unterüberschrift; dies ist jedoch **nicht** erforderlich.

### Historische Verwendung

Das `<header>`-Element existierte bereits ganz am Anfang von HTML für Überschriften. Es ist auf [der allerersten Website](https://info.cern.ch/) zu sehen. Später wurden Überschriften durch [`<h1>` bis `<h6>`](/de/docs/Web/HTML/Reference/Elements/Heading_Elements) dargestellt, sodass `<header>` eine andere Rolle übernehmen konnte.

## Barrierefreiheit

Das `<header>`-Element definiert eine Landmark mit der Rolle [`banner`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role), wenn sein Kontext das Element {{HTMLElement('body')}} ist.

Wenn es innerhalb des Elements {{HTMLElement('main')}}, eines gliedernden Elements wie {{HTMLElement('article')}}, {{HTMLElement('section')}}, {{HTMLElement('nav')}} oder {{HTMLElement('aside')}} oder eines Elements mit derselben ARIA-Rolle wie der impliziten ARIA-Rolle dieser Elemente platziert wird, hat das `<header>`-Element stattdessen die Rolle [`sectionheader`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/sectionheader_role) und gilt nicht mehr als Landmark. In diesem Fall kann es mit [`aria-label`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) oder [`aria-labelledby`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) beschriftet werden.

Browser und Hilfstechnologien stellen die Rolle `sectionheader` eines `<header>` möglicherweise nicht bereit, wenn es keinen zugänglichen Namen hat, nicht fokussierbar ist und keine anderen globalen ARIA-Attribute besitzt.

## Beispiele

### Seitenkopf

```html
<header>
  <h1>Main Page Title</h1>
  <img src="mdn-logo-sm.png" alt="MDN logo" />
</header>
```

#### Ergebnis

{{EmbedLiveSample('Page Header')}}

### Artikelkopf

```html
<article>
  <header>
    <h2>The Planet Earth</h2>
    <p>
      Posted on Wednesday, <time datetime="2017-10-04">4 October 2017</time> by
      Jane Smith
    </p>
  </header>
  <p>
    We live on a planet that's blue and green, with so many things still unseen.
  </p>
  <p><a href="https://example.com/the-planet-earth/">Continue reading…</a></p>
</article>
```

#### Ergebnis

{{EmbedLiveSample('Article Header')}}

## Technische Zusammenfassung

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">
        <a href="/de/docs/Web/HTML/Guides/Content_categories"
          >Inhaltskategorien</a
        >
      </th>
      <td>
        <a href="/de/docs/Web/HTML/Guides/Content_categories#flow_content"
          >Flussinhalt</a
        >,
        <a href="/de/docs/Web/HTML/Guides/Content_categories#palpable_content"
          >wahrnehmbarer Inhalt</a
        >.
      </td>
    </tr>
    <tr>
      <th scope="row">Zulässiger Inhalt</th>
      <td>
        <a href="/de/docs/Web/HTML/Guides/Content_categories#flow_content"
          >Flussinhalt</a
        >, jedoch ohne <code>&#x3C;header></code> oder
        {{HTMLElement("footer")}} als Nachfahren.
      </td>
    </tr>
    <tr>
      <th scope="row">Weglassen von Tags</th>
      <td>Keines; sowohl das Start- als auch das End-Tag sind erforderlich.</td>
    </tr>
    <tr>
      <th scope="row">Zulässige Elternelemente</th>
      <td>
        Jedes Element, das
        <a href="/de/docs/Web/HTML/Guides/Content_categories#flow_content"
          >Flussinhalt</a
        > akzeptiert. Beachten Sie, dass ein <code>&#x3C;header></code>-Element
        kein Nachfahre von {{HTMLElement("address")}},
        {{HTMLElement("footer")}} oder einem anderen
        <code>&lt;header&gt;</code>-Element sein darf.
      </td>
    </tr>
    <tr>
      <th scope="row">Implizite ARIA-Rolle</th>
      <td>
        <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role">banner</a
        > oder
        <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/sectionheader_role"
          >sectionheader</a
        >,
        wenn das Element ein Nachfahre eines
        <code><a href="/de/docs/Web/HTML/Reference/Elements/article">article</a></code
        >-, <code><a href="/de/docs/Web/HTML/Reference/Elements/aside">aside</a></code
        >-, <code><a href="/de/docs/Web/HTML/Reference/Elements/main">main</a></code
        >-, <code><a href="/de/docs/Web/HTML/Reference/Elements/nav">nav</a></code>- oder
        <code><a href="/de/docs/Web/HTML/Reference/Elements/section">section</a></code>-Elements
        oder eines Elements mit der Rolle
        <code
          ><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/article_role"
            >article</a
          ></code
        >,
        <code
          ><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/complementary_role"
            >complementary</a
          ></code
        >,
        <code
          ><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/main_role"
            >main</a
          ></code
        >,
        <code
          ><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/navigation_role"
            >navigation</a
          ></code
        >
        oder
        <code
          ><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/region_role"
            >region</a
          ></code
        > ist.
      </td>
    </tr>
    <tr>
      <th scope="row">Zulässige ARIA-Rollen</th>
      <td>
        <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/group_role"><code>group</code></a>, <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/presentation_role"><code>presentation</code></a> oder
        <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/none_role"><code>none</code></a>
      </td>
    </tr>
    <tr>
      <th scope="row">DOM-Schnittstelle</th>
      <td>[`HTMLElement`](/de/docs/Web/API/HTMLElement)</td>
    </tr>
  </tbody>
</table>

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Weitere Elemente zur Gliederung von Inhalten: {{HTMLElement("body")}}, {{HTMLElement("nav")}}, {{HTMLElement("article")}}, {{HTMLElement("aside")}}, {{HTMLElement("Heading_Elements", "h1")}}, {{HTMLElement("Heading_Elements", "h2")}}, {{HTMLElement("Heading_Elements", "h3")}}, {{HTMLElement("Heading_Elements", "h4")}}, {{HTMLElement("Heading_Elements", "h5")}}, {{HTMLElement("Heading_Elements", "h6")}}, {{HTMLElement("footer")}}, {{HTMLElement("section")}}, {{HTMLElement("address")}}.
