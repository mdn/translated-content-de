---
title: Vorlage für eine SVG-Elementseite
slug: MDN/Writing_guidelines/Page_structures/Page_types/SVG_element_page_template
l10n:
  sourceCommit: c13b00883ebc9fdb2984999eefb6622357cd4795
---

> [!NOTE]
> _Entfernen Sie diesen gesamten erläuternden Hinweis vor der Veröffentlichung._
>
> ---
>
> **Frontmatter der Seite:**
>
> Das Frontmatter am Anfang der Seite definiert die „Seitenmetadaten“.
> Passen Sie die Werte an das jeweilige Element an.
>
> ```md
> ---
> title: <NameOfTheElement>
> slug: Web/SVG/Reference/Element/NameOfTheElement
> page-type: svg-element
> status:
>   - deprecated
>   - experimental
>   - non-standard
> browser-compat: svg.elements.NameOfTheElement
> sidebar: svgref
> ---
> ```
>
> - **title**
>   - : Titelüberschrift, die oben auf der Seite angezeigt wird.
>     Formatieren Sie sie als **<**_NameOfTheElement_**>**.
>     Beispielsweise hat das Element „[g](/de/docs/Web/SVG/Reference/Element/g)“ den _title_ `<g>`.
> - **slug**
>   - : Der Teil des URL-Pfads nach `https://developer.mozilla.org/de/docs/`.
>     Er hat ein Format wie `Web/SVG/Reference/Element/NameOfTheElement`.
> - **page-type**
>   - : Immer `svg-element`.
> - **status**
>   - : Kennzeichnungen für den Status dieses Features. Ein Array, das einen oder mehrere der folgenden Werte enthalten kann: `experimental`, `deprecated`, `non-standard`. Setzen Sie diesen Schlüssel nicht manuell: Er wird automatisch anhand der Werte in den Browser-Kompatibilitätsdaten für das Feature gesetzt. Siehe [„Wie Feature-Status hinzugefügt oder aktualisiert werden“](/de/docs/MDN/Writing_guidelines/Page_structures/Feature_status#how_feature_statuses_are_added_or_updated).
> - **browser-compat**
>   - : Ersetzen Sie den Platzhalterwert `svg.elements.NameOfTheElement` durch den Abfrageschlüssel für das Element im [Repository für Browser-Kompatibilitätsdaten](https://github.com/mdn/browser-compat-data).
>     Die Toolchain verwendet diesen Schlüssel automatisch, um die Abschnitte zur Kompatibilität und zur Spezifikation auszufüllen (anstelle der Makros `\{{Compat}}` und `\{{Specifications}}`).
>
>     Möglicherweise müssen Sie zunächst einen Eintrag für das Element in unserem [Repository für Browser-Kompatibilitätsdaten](https://github.com/mdn/browser-compat-data) erstellen oder aktualisieren. Der Eintrag muss auch Angaben zur Spezifikation enthalten.
>     Weitere Informationen finden Sie in unserem [Leitfaden dazu](/de/docs/MDN/Writing_guidelines/Page_structures/Compatibility_tables).
> - **sidebar**
>   - : Für alle SVG-Leitfaden- und Referenzseiten lautet der Wert `svgref`.
>     Einzelheiten finden Sie unter [Seitenstrukturen: Seitenleisten](/de/docs/MDN/Writing_guidelines/Page_structures/Sidebars).
>
> ---
>
> **Makros am Seitenanfang**
>
> Direkt nach dem Frontmatter stehen am Anfang des Inhaltsabschnitts mehrere Makros.
> Diese Makros werden automatisch durch Werkzeuge eingefügt. Fügen Sie sie daher nicht selbst hinzu und entfernen Sie sie nicht:
>
> - `\{{SeeCompatTable}}` — erzeugt einen Hinweis **Dies ist eine experimentelle Technologie**, der anzeigt, dass die Technologie [experimentell](/de/docs/MDN/Writing_guidelines/Experimental_deprecated_obsolete#experimental) ist.
>   Falls sie experimentell ist und in Firefox hinter einer Einstellung verborgen ist, sollten Sie auch einen Eintrag dafür auf der Seite [Experimentelle Features in Firefox](/de/docs/Mozilla/Firefox/Experimental_features) ergänzen.
> - `\{{Non-standard_Header}}` — erzeugt einen Hinweis **Nicht standardisiert**, der anzeigt, dass das Feature nicht Teil einer Spezifikation ist.
>
> Weitere Informationen finden Sie unter [„Wie Feature-Status hinzugefügt oder aktualisiert werden“](/de/docs/MDN/Writing_guidelines/Page_structures/Feature_status#how_feature_statuses_are_added_or_updated).
>
> Beispiele für die Hinweise **Experimentell**, **Veraltet** und **Nicht standardisiert** folgen nach diesem Hinweisblock.
>
> _Denken Sie daran, diesen gesamten erläuternden Hinweis vor der Veröffentlichung zu entfernen._

{{SeeCompatTable}}{{Non-standard_Header}}

Beginnen Sie den Seiteninhalt mit einem einleitenden Absatz: Nennen Sie zuerst das Element und beschreiben Sie, was es tut.
Idealerweise umfasst der Absatz ein oder zwei kurze Sätze.

## Verwendungskontext

`\{{svginfo}}`

Damit hier die richtigen Informationen erscheinen, ergänzen Sie das Element im Makro `\{{svginfo}}`, falls noch kein Eintrag dafür vorhanden ist.

_Um dieses Makro zu verwenden, entfernen Sie die Backticks und den Backslash in der Markdown-Datei._

## Attribute

Wenn das Element keine eigenen Attribute hat, wie etwa `<desc>`, lassen Sie die H3-Überschriften in diesem Abschnitt weg.
Schreiben Sie stattdessen „Dieses Element umfasst nur die folgenden globalen Attribute:“ und fügen Sie danach die Links zu den Core-Attributen und Event-Attributen ein.

### Globale Attribute

- [Core-Attribute](/de/docs/Web/SVG/Reference/Attribute#core_attributes)
- [Event-Attribute](/de/docs/Web/SVG/Reference/Attribute#event_attributes)

### ARIA-Attribute

Nehmen Sie diesen Abschnitt nur auf, wenn die Definition des Elements in der Spezifikation „ARIA-Attribute“ unter seinen Attributen aufführt.
Lassen Sie ihn bei allen anderen Elementen weg.

- [ARIA-Attribute](/de/docs/Web/SVG/Reference/Attribute#aria_attributes)

Wenn die Tabelle zu den [impliziten und zulässigen ARIA-Semantiken](https://svgwg.org/svg2-draft/struct.html#implicit-aria-semantics) in der Spezifikation für das Element angibt, dass „keine Rolle zugewiesen werden darf“, fügen Sie nach dem Link hinzu: „Das Attribut `role` kann für dieses Element nicht verwendet werden.“

### Spezifische Attribute

- Fügen Sie eine Aufzählung der eigenen SVG-Attribute des Elements hinzu.
- Verlinken Sie gegebenenfalls auf [Präsentationsattribute](/de/docs/Web/SVG/Reference/Attribute#presentation_attributes).
- Verlinken Sie gegebenenfalls auf [Attribute für die bedingte Verarbeitung](/de/docs/Web/SVG/Reference/Attribute#conditional_processing_attributes).

## DOM-Schnittstelle

Dieses Element implementiert die Schnittstelle `\{{domxref("NameOfSVGElement")}}`.

## Beispiele

Beachten Sie, dass wir die Mehrzahl „Beispiele“ verwenden, auch wenn die Seite nur ein Beispiel enthält.

### Eine aussagekräftige Überschrift

Jedes Beispiel muss eine H3-Überschrift (`###`) haben, die das Beispiel benennt. Die Überschrift sollte beschreiben, was das Beispiel zeigt. „Ein einfaches Beispiel“ sagt beispielsweise nichts über das Beispiel aus und ist daher keine geeignete Überschrift. Halten Sie die Überschrift kurz. Verwenden Sie für eine ausführlichere Beschreibung den Absatz nach der Überschrift.

Weitere Informationen finden Sie in unserem Leitfaden zum Hinzufügen von [Codebeispielen](/de/docs/MDN/Writing_guidelines/Page_structures/Code_examples).

> [!NOTE]
> Manchmal möchten Sie auf Beispiele auf einer anderen Seite verlinken.
>
> **Szenario 1:** Wenn sich einige Beispiele auf dieser Seite und weitere Beispiele auf einer anderen Seite befinden:
>
> Fügen Sie für jedes Beispiel auf dieser Seite eine H3-Überschrift (`###`) hinzu und danach eine abschließende H3-Überschrift (`###`) mit dem Text „Weitere Beispiele“, unter der Sie auf die Beispiele auf anderen Seiten verlinken können. Zum Beispiel:
>
> ```md
> ## Examples
>
> ### Using the fetch API
>
> Example of Fetch
>
> ### More examples
>
> Links to more examples on other pages
> ```
>
> **Szenario 2:** Wenn es _nur_ auf einer anderen Seite Beispiele gibt und auf dieser Seite keine:
>
> Fügen Sie keine H3-Überschriften hinzu, sondern platzieren Sie die Links direkt unter der H2-Überschrift „Beispiele“. Zum Beispiel:
>
> ```md
> ## Examples
>
> For examples of this API, see [the page on fetch()](https://example.org/).
> ```

## Spezifikationen

`\{{Specifications}}`

_Um dieses Makro zu verwenden, entfernen Sie die Backticks und den Backslash in der Markdown-Datei._

## Browser-Kompatibilität

`\{{Compat}}`

_Um dieses Makro zu verwenden, entfernen Sie die Backticks und den Backslash in der Markdown-Datei._

## Siehe auch

Fügen Sie Links zu Referenzseiten und Leitfäden hinzu, die sich auf das aktuelle Element beziehen. Weitere Hinweise finden Sie im [Abschnitt „Siehe auch“](/de/docs/MDN/Writing_guidelines/Writing_style_guide#see_also_section) des _Schreibstilleitfadens_.

- link1
- link2
- external_link (Jahr)
