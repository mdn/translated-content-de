---
title: "`<footer>`-HTML-Element für Fußbereiche"
short-title: <footer>
slug: Web/HTML/Reference/Elements/footer
l10n:
  sourceCommit: ea44523accc72919fbe4abf0b36d8ed32b7bd9c8
---

Das **`<footer>`**-Element von [HTML](/de/docs/Web/HTML) stellt einen Fußbereich für das nächstgelegene übergeordnete Element dar, das [gliedernden Inhalt](/de/docs/Web/HTML/Guides/Content_categories#sectioning_content) enthält oder eine [Gliederungswurzel](/de/docs/Web/HTML/Reference/Elements/Heading_Elements#labeling_section_content) bildet. Ein `<footer>` enthält üblicherweise Informationen über die Autorin oder den Autor des Abschnitts, Urheberrechtsangaben oder Links zu verwandten Dokumenten.

{{InteractiveExample("HTML Demo: &lt;footer&gt;", "tabbed-standard")}}

```html interactive-example
<article>
  <h1>How to be a wizard</h1>
  <ol>
    <li>Grow a long, majestic beard.</li>
    <li>Wear a tall, pointed hat.</li>
    <li>Have I mentioned the beard?</li>
  </ol>
  <footer>
    <p>© 2018 Gandalf</p>
  </footer>
</article>
```

```css interactive-example
article {
  min-height: 100%;
  display: grid;
  grid-template-rows: auto 1fr auto;
}

footer {
  display: flex;
  justify-content: center;
  padding: 5px;
  background-color: #45a1ff;
  color: white;
}
```

## Attribute

Dieses Element unterstützt nur die [globalen Attribute](/de/docs/Web/HTML/Reference/Global_attributes).

## Hinweise zur Verwendung

- Platzieren Sie Informationen über die Autorin oder den Autor in einem {{HTMLElement("address")}}-Element, das innerhalb des `<footer>`-Elements stehen kann.
- Wenn das nächstgelegene übergeordnete Element, das gliedernden Inhalt enthält oder eine Gliederungswurzel bildet, das `body`-Element ist, gilt der Fußbereich für die gesamte Seite.
- Das `<footer>`-Element ist kein gliedernder Inhalt und leitet daher keinen neuen Abschnitt in der [Gliederung](/de/docs/Web/HTML/Reference/Elements/Heading_Elements) ein.

## Barrierefreiheit

Das `<footer>`-Element definiert einen [`contentinfo`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role)-Orientierungspunkt, wenn sein Kontext das {{HTMLElement('body')}}-Element ist.

Wenn das `<footer>`-Element innerhalb des {{HTMLElement('main')}}-Elements, eines gliedernden Elements wie {{HTMLElement('article')}}, {{HTMLElement('section')}}, {{HTMLElement('nav')}} oder {{HTMLElement('aside')}} oder eines Elements mit derselben ARIA-Rolle wie die implizite ARIA-Rolle eines dieser Elemente steht, hat es stattdessen die Rolle [`sectionfooter`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/sectionfooter_role) und gilt nicht mehr als Orientierungspunkt. In diesem Fall kann es mit [`aria-label`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) oder [`aria-labelledby`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) beschriftet werden.

Browser und unterstützende Technologien stellen die Rolle `sectionfooter` eines `<footer>`-Elements möglicherweise nicht bereit, wenn es keinen zugänglichen Namen hat, nicht fokussierbar ist und keine anderen globalen ARIA-Attribute besitzt.

Vor Safari 13 wurde die [Orientierungspunktrolle](/de/docs/Learn_web_development/Core/Accessibility/WAI-ARIA_basics#signpostslandmarks) `contentinfo` von [VoiceOver](https://help.apple.com/voiceover/info/guide/) nicht korrekt bereitgestellt. Wenn Sie ältere Safari-Versionen unterstützen müssen, fügen Sie dem `footer`-Element `role="contentinfo"` hinzu, damit der Orientierungspunkt korrekt bereitgestellt wird.

- Siehe auch: [WebKit Bugzilla: 146930 – AX: Native HTML-Elemente (header, footer, main, aside, nav) sollten genauso funktionieren wie ARIA-Orientierungspunkte, tun dies aber manchmal nicht](https://webkit.org/b/146930)

## Beispiele

```html
<body>
  <h3>FIFA World Cup top goalscorers</h3>
  <ol>
    <li>Miroslav Klose, 16</li>
    <li>Ronaldo Nazário, 15</li>
    <li>Gerd Müller, 14</li>
  </ol>

  <footer>
    <small>
      Copyright © 2023 Football History Archives. All Rights Reserved.
    </small>
  </footer>
</body>
```

```css
footer {
  text-align: center;
  padding: 5px;
  background-color: #abbaba;
  color: black;
}
```

{{EmbedLiveSample('Examples')}}

## Technische Zusammenfassung

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">
        <a href="/de/docs/Web/HTML/Guides/Content_categories">Inhaltskategorien</a>
      </th>
      <td>
        <a href="/de/docs/Web/HTML/Guides/Content_categories#flow_content">Fließender Inhalt</a>, wahrnehmbarer Inhalt.
      </td>
    </tr>
    <tr>
      <th scope="row">Zulässiger Inhalt</th>
      <td>
        <a href="/de/docs/Web/HTML/Guides/Content_categories#flow_content">Fließender Inhalt</a>, jedoch ohne untergeordnete <code>&#x3C;footer></code>- oder
        {{HTMLElement("header")}}-Elemente.
      </td>
    </tr>
    <tr>
      <th scope="row">Auslassen von Tags</th>
      <td>Keines; sowohl das Start- als auch das End-Tag sind erforderlich.</td>
    </tr>
    <tr>
      <th scope="row">Zulässige Elternelemente</th>
      <td>
        Jedes Element, das
        <a href="/de/docs/Web/HTML/Guides/Content_categories#flow_content">fließenden Inhalt</a> zulässt. Beachten Sie, dass ein <code>&#x3C;footer></code>-Element kein
        Nachfahre eines {{HTMLElement("address")}}-, {{HTMLElement("header")}}- oder anderen
        <code>&#x3C;footer></code>-Elements sein darf.
      </td>
    </tr>
    <tr>
      <th scope="row">Implizite ARIA-Rolle</th>
      <td>
        <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role">contentinfo</a> oder
        <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/sectionfooter_role">sectionfooter</a>,
        wenn das Element ein Nachfahre eines
        <a href="/de/docs/Web/HTML/Reference/Elements/article">article</a>-,
        <a href="/de/docs/Web/HTML/Reference/Elements/aside">aside</a>-,
        <a href="/de/docs/Web/HTML/Reference/Elements/main">main</a>-,
        <a href="/de/docs/Web/HTML/Reference/Elements/nav">nav</a>- oder
        <a href="/de/docs/Web/HTML/Reference/Elements/section">section</a>-Elements ist oder eines
        Elements mit der Rolle
        <code><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/article_role">article</a></code>,
        <code><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/complementary_role">complementary</a></code>,
        <code><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/main_role">main</a></code>,
        <code><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/navigation_role">navigation</a></code>
        oder
        <code><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/region_role">region</a></code>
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

- Weitere abschnittsbezogene Elemente: {{HTMLElement("body")}}, {{HTMLElement("nav")}}, {{HTMLElement("article")}}, {{HTMLElement("aside")}}, {{HTMLElement("Heading_Elements", "h1")}}, {{HTMLElement("Heading_Elements", "h2")}}, {{HTMLElement("Heading_Elements", "h3")}}, {{HTMLElement("Heading_Elements", "h4")}}, {{HTMLElement("Heading_Elements", "h5")}}, {{HTMLElement("Heading_Elements", "h6")}}, {{HTMLElement("hgroup")}}, {{HTMLElement("header")}}, {{HTMLElement("section")}}, {{HTMLElement("address")}}
- [HTML-Abschnitte und -Gliederungen verwenden](/de/docs/Web/HTML/Reference/Elements/Heading_Elements)
- [ARIA: Rolle „contentinfo“](/de/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role)
