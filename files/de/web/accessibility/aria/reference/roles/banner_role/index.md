---
title: "ARIA: banner-Rolle"
short-title: banner
slug: Web/Accessibility/ARIA/Reference/Roles/banner_role
l10n:
  sourceCommit: ea44523accc72919fbe4abf0b36d8ed32b7bd9c8
---

Die `banner`-Rolle kennzeichnet einen globalen Website-Header. Dieser enthält üblicherweise ein Logo, den Unternehmensnamen, eine Suchfunktion und möglicherweise die globale Navigation oder einen Slogan. Er befindet sich in der Regel am oberen Rand der Seite.

Standardmäßig hat das HTML-Element {{htmlelement("header")}} dieselbe Bedeutung wie der `banner`-Landmark, es sei denn, es ist ein Nachfahre von {{htmlelement("aside")}}, {{htmlelement("article")}}, {{htmlelement("main")}}, {{htmlelement("nav")}} oder {{htmlelement("section")}}. In diesem Fall stellt {{htmlelement("header")}} eine [`sectionheader`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/sectionheader_role)-Rolle bereit und entspricht nicht dem websiteweiten Banner.

## Beschreibung

Eine `banner`-Landmark-Rolle überschreibt die implizite ARIA-Rolle des Elements, auf das sie angewendet wird. Sie sollte Inhalten vorbehalten bleiben, die websiteweit auf jeder Seite wiederkehren und sich in der Regel am oberen Rand befinden.

Das Banner enthält typischerweise ein Logo oder die Unternehmensidentität und möglicherweise eine websitespezifische Suchfunktion. Es ist im Allgemeinen das, was ein Marketingteam als „Header“ oder „oberes Banner“ der Website bezeichnen würde. Wenn für dieses Banner kein [`header`-Element](/de/docs/Web/HTML/Reference/Elements/header) verwendet wird, sollte `role="banner"` gesetzt werden, um das Banner für assistive Technologien als Landmark zu kennzeichnen.

Assistive Technologien können das `header`-Element einer Seite als `banner` erkennen, wenn es ein Nachfahre des [`body`-Elements](/de/docs/Web/HTML/Reference/Elements/body) ist und sich nicht innerhalb eines `article`-, `aside`-, `main`-, `nav`- oder `section`-Unterabschnitts befindet.

Jede Seite kann eine `banner`-Landmark haben, sollte aber im Allgemeinen nur ein einziges Element mit dieser Rolle enthalten. Bei einer Seite mit verschachtelten `document`- und/oder `application`-Rollen kann jede verschachtelte `document`- oder `application`-Rolle ebenfalls eine `banner`-Landmark haben. Wenn eine Seite mehr als eine `banner`-Landmark enthält, sollte jede einen eindeutigen zugänglichen Namen haben.

### Zugehörige ARIA-Rollen, Zustände und Eigenschaften

Keine.

### Tastaturinteraktionen

Keine.

### Erforderliche JavaScript-Funktionen

Keine.

## Bewährte Vorgehensweisen

Bei Verwendung des Elements {{HTMLElement('header')}} wird automatisch vermittelt, dass das Element die Rolle `banner` hat. Verwenden Sie nach Möglichkeit das semantische `<header>`-Element anstelle der `banner`-Rolle.

Am besten verwenden Sie das `header`-Element und stellen sicher, dass es kein Nachfahre eines Unterabschnitts der Seite ist. Manchmal haben Sie jedoch keinen Zugriff auf das zugrunde liegende HTML. In diesem Fall können Sie dem Element, das als `banner` bereitgestellt werden soll, die Rolle `banner` mit JavaScript zuweisen. Eine solche Kennzeichnung des Seitenbanners trägt dazu bei, die Barrierefreiheit der Website zu verbessern.

## Beispiele

Hier ist ein Beispielbanner mit einem Link zum Überspringen zur Navigation, einem Logo, einem Titel und einem Untertitel. Da es sich um den Haupt-Header der Website handelt, haben wir dem umschließenden Element die `banner`-Landmark-Rolle zugewiesen.

```html
<div role="banner">
  <a href="#main" id="skipToMain" class="skiptocontent">Skip To main content</a>
  <img src="images/w3c.png" alt="W3C Logo" />
  <h1>ARIA Landmarks</h1>
  <p>Identifying page subsections for easy navigation</p>
  <nav>…</nav>
</div>
```

Wir hätten das obige Beispiel auch mit dem HTML-Element `header` schreiben können:

```html
<header>
  <a href="#main" id="skipToMain" class="skiptocontent">Skip To main content</a>
  <img src="images/w3c.png" alt="W3C Logo" />
  <h1>ARIA Landmarks</h1>
  <p>Identifying page subsections for easy navigation</p>
  <nav>…</nav>
</header>
```

## Spezifikationen

{{Specifications}}

## Siehe auch

- [HTML-Element `header`](/de/docs/Web/HTML/Reference/Elements/header)
- [WC3-Beispiel für Landmarks](https://www.w3.org/WAI/ARIA/apg/patterns/landmarks/examples/banner.html)
