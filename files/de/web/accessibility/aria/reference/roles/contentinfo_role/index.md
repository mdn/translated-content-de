---
title: "ARIA: contentinfo-Rolle"
short-title: contentinfo
slug: Web/Accessibility/ARIA/Reference/Roles/contentinfo_role
l10n:
  sourceCommit: ea44523accc72919fbe4abf0b36d8ed32b7bd9c8
---

Die Rolle `contentinfo` kennzeichnet einen Footer mit Informationen wie Urheberrechtsangaben, Navigationslinks und Datenschutzhinweisen, der auf jeder Seite einer Website zu finden ist. Dieser Abschnitt wird üblicherweise als Footer bezeichnet.

```html
<div role="contentinfo">
  <h2>Footer</h2>
  <!-- footer content -->
</div>
```

Dies ist der Footer einer Website. Es wird empfohlen, stattdessen das Element {{HTMLElement('footer')}} zu verwenden:

```html
<footer>
  <h2>Footer</h2>
  <!-- footer content -->
</footer>
```

## Beschreibung

Die Rolle `contentinfo` ist [eine Landmarke](/de/docs/Web/Accessibility/ARIA/Reference/Roles#3._landmark_roles), die den Footer einer Seite kennzeichnet. Mithilfe von Landmarken können assistive Technologien größere Abschnitte eines Dokuments schnell erkennen und ansteuern. Jede Seite sollte auf der obersten Ebene nur eine `contentinfo`-Landmarke enthalten.

Jede Seite sollte nur eine `contentinfo`-Landmarke enthalten, die entweder durch das Element {{HTMLElement('footer')}} oder durch die Angabe `role="contentinfo"` erstellt wird. `contentinfo`-Landmarken in Inhalten, die über ein {{HTMLElement('iframe')}} eingebettet sind, zählen bei dieser Beschränkung nicht mit.

> [!NOTE]
> Das Element {{HTMLElement('footer')}} vermittelt automatisch, dass ein Abschnitt die Rolle `contentinfo` hat. Entwickler sollten stets das passende semantische HTML-Element der Verwendung von ARIA vorziehen und dabei {{HTMLElement('footer#accessibility', 'auf bekannte Probleme in VoiceOver testen')}}.

## Hinweise zur Barrierefreiheit

### Sparsam verwenden

[Landmark-Rollen](/de/docs/Web/Accessibility/ARIA/Reference/Roles#3._landmark_roles) dienen dazu, größere übergeordnete Abschnitte eines Dokuments zu kennzeichnen. Zu viele Landmark-Rollen können in Screenreadern zu einer unübersichtlichen Ausgabe führen und es erschweren, den Gesamtaufbau der Seite zu verstehen.

### Eine `contentinfo`-Landmarke pro Seite

#### Das Element `<body>`

Pro Dokument sollte es nur eine `contentinfo`-Landmarke geben. Sie sollte ein unmittelbares Kindelement des Elements {{HTMLElement('body')}} sein.

#### Umfangreiche Footer

Verschachteln Sie keine weiteren {{HTMLElement('footer')}}-Elemente oder `contentinfo`-Landmarken im Footer des Dokuments. Verwenden Sie stattdessen andere [Elemente zur Inhaltsgliederung](/de/docs/Web/HTML/Reference/Elements#content_sectioning).

## Bewährte Vorgehensweisen

### HTML bevorzugen

Ist das Element {{HTMLElement('footer')}} ein unmittelbares Kindelement von {{HTMLElement('body')}}, vermittelt es automatisch, dass der Abschnitt die Rolle `contentinfo` hat (abgesehen von {{HTMLElement('footer#accessibility', 'einem bekannten Problem')}} in VoiceOver). Verwenden Sie nach Möglichkeit `<footer>`.

Beachten Sie, dass ein `footer`-Element innerhalb eines `article`-, `aside`-, `main`-, `nav`- oder `section`-Elements nicht als `contentinfo` gilt. Es hat stattdessen die Rolle [`sectionfooter`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/sectionfooter_role).

### Landmarken beschriften

#### Mehrere Landmarken

Wenn ein Dokument mehr als eine `contentinfo`-Landmarke oder mehr als ein {{HTMLElement('footer')}}-Element enthält, versehen Sie jede Landmarke mit einer Beschriftung über das Attribut [`aria-label`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label). So können Nutzer assistiver Technologien den Zweck jeder Landmarke schnell erkennen.

```html
<body>
  …

  <article>
    <h2>Everyday Pad Thai</h2>
    <!-- article content -->
    <footer aria-label="Everyday Pad Thai metadata">
      <p>
        Posted on <time datetime="2021-09-23 12:17">September 23</time> by
        <a href="#">Lisa</a>.
      </p>
    </footer>
  </article>

  …

  <footer aria-label="Footer">
    <!-- footer content -->
  </footer>
</body>
```

#### Redundante Beschreibungen

Screenreader geben den Rollentyp einer Landmarke aus. Daher müssen Sie in der Beschriftung nicht beschreiben, um welche Art von Landmarke es sich handelt. Beispielsweise könnte `role="contentinfo"` mit `aria-label="Footer"` redundant als „contentinfo footer“ ausgegeben werden.

### Weitere Vorteile

Bestimmte Technologien, etwa Browser-Erweiterungen, können Listen aller Landmark-Rollen auf einer Seite erstellen. So können auch Nutzer ohne Screenreader größere Abschnitte eines Dokuments schnell erkennen und ansteuern.

- [Browser-Erweiterung Landmarks](https://matatk.agrip.org.uk/landmarks/)

## Beispiele

```html
<body>
  <!-- other page content -->

  <div role="contentinfo">
    <h2>MDN Web Docs</h2>
    <ul>
      <li><a href="#">Web Technologies</a></li>
      <li><a href="#">Learn Web Development</a></li>
      <li><a href="#">About MDN</a></li>
      <li><a href="#">Feedback</a></li>
    </ul>
    <p>
      © 2005-2012 Mozilla and individual contributors. Content is available
      under <a href="#">these licenses</a>.
    </p>
  </div>
</body>
```

## Spezifikationen

{{Specifications}}

## Siehe auch

- Das Element {{HTMLElement('footer')}}
- [HTML-Abschnitte und Gliederungen verwenden](/de/docs/Web/HTML/Reference/Elements/Heading_Elements)
- [Barrierefreie Landmarken | scottohara.me](https://www.scottohara.me/blog/2018/03/03/landmarks.html)
- [Aktualisierung zum Footer-Element | HTML5 Doctor](https://html5doctor.com/the-footer-element-update/)
