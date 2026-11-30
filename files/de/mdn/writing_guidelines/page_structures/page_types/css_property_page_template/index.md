---
title: Vorlage für eine CSS-Property-Seite
slug: MDN/Writing_guidelines/Page_structures/Page_types/CSS_property_page_template
l10n:
  sourceCommit: 941d0926a5a5ff24fc422f394539c8a011ed5af8
---

> [!NOTE]
> _Entfernen Sie diesen Hinweisblock vor der Veröffentlichung._
>
> ---
>
> **Frontmatter der Seite:**
>
> Das Frontmatter am Anfang der Seite definiert die „Seitenmetadaten“.
> Passen Sie die Werte für die jeweilige Property an.
>
> ```md
> ---
> title: name-of-the-property
> slug: Web/CSS/Reference/Properties/name-of-the-property
> page-type: css-property OR css-shorthand-property
> status:
>   - deprecated
>   - experimental
>   - non-standard
> browser-compat: css.properties.name-of-the-property
> sidebar: cssref
> ---
> ```
>
> - **title**
>   - : Der Wert von `title` wird am Anfang der Seite angezeigt. Das Titelformat lautet _name-of-the-property_.
>     Beispielsweise hat die Property {{cssxref("background-color")}} den Titel _background-color_.
> - **slug**
>   - : Der Wert von `slug` ist der letzte Teil des URL-Pfads nach `https://developer.mozilla.org/de/docs/`. Er hat das Format `Web/CSS/Reference/Properties/name-of-the-property`.
>     Beispielsweise lautet der Slug für die Property {{cssxref("background-color")}} `Web/CSS/Reference/Properties/background-color`. Bei einem mehrteiligen Bestandteil wie `Getting_started` wird im Slug ein Unterstrich verwendet, wie in `/de/docs/Learn_web_development/Core/Structuring_content`.
> - **page-type**
>   - : Der Wert von `page-type` für CSS-Properties ist `css-property`. Für eine CSS-Shorthand-Property lautet er `css-shorthand-property`. Beispielsweise ist der Wert von `page-type` für die Property [animation](/de/docs/Web/CSS/Reference/Properties/animation) `css-shorthand-property`, weil sie eine Shorthand-Property ist. Für die Property [animation-delay](/de/docs/Web/CSS/Reference/Properties/animation-delay) lautet er dagegen `css-property`.
> - **status**
>   - : Kennzeichnungen, die den Status dieses Features beschreiben. Das Array kann einen oder mehrere der folgenden Werte enthalten: `experimental`, `deprecated`, `non-standard`. Setzen Sie diesen Schlüssel nicht manuell: Er wird automatisch anhand der Werte in den Browser-Kompatibilitätsdaten für das Feature gesetzt. Siehe [„Wie Feature-Status hinzugefügt oder aktualisiert werden“](/de/docs/MDN/Writing_guidelines/Page_structures/Feature_status#how_feature_statuses_are_added_or_updated).
> - **browser-compat**
>   - : Ersetzen Sie den Platzhalterwert <code>css.properties.NameOfTheProperty</code> durch den Abfragestring für die Property im [Repository für Browser-Kompatibilitätsdaten](https://github.com/mdn/browser-compat-data/tree/main/css/properties). Im Abschnitt _Weitere Makros auf der Seite_ dieses Hinweisblocks erfahren Sie, wie dieses Schlüssel-Wert-Paar zum Erzeugen der Abschnitte _Spezifikationen_ und _Browser-Kompatibilität_ verwendet wird.
> - **sidebar**
>   - : Für alle CSS-Leitfaden- und Referenzseiten lautet der Wert `cssref`.
>     Weitere Informationen finden Sie unter [Seitenstrukturen: Seitenleisten](/de/docs/MDN/Writing_guidelines/Page_structures/Sidebars).
>
> ---
>
> **Makros am Seitenanfang**
>
> Am Anfang des Inhaltsbereichs (direkt unter dem Frontmatter der Seite) stehen mehrere Makroaufrufe.
> Diese Makros werden automatisch von der Toolchain hinzugefügt (Sie müssen sie nicht selbst hinzufügen oder entfernen):
>
> - `\{{SeeCompatTable}}`: Dieses Makro erzeugt einen Hinweis **Experimentell**, der kennzeichnet, dass die Technologie [experimentell](/de/docs/MDN/Writing_guidelines/Experimental_deprecated_obsolete#experimental) ist.
>   Wenn die Technologie experimentell ist und in Firefox hinter einer Einstellung verborgen ist, sollten Sie außerdem einen Eintrag dafür auf der Seite [Experimentelle Features in Firefox](/de/docs/Mozilla/Firefox/Experimental_features) ergänzen.
> - `\{{Non-standard_Header}}` – dieses Makro erzeugt einen Hinweis **Nicht standardisiert**, der darauf hinweist, dass das Feature nicht Teil einer Spezifikation ist.
>
> Aktualisieren oder löschen Sie die folgenden Makros gemäß den nachstehenden Hinweisen:
>
> Fügen Sie Makros für Statushinweise nicht manuell hinzu. Wie Sie diese Status zur Seite hinzufügen, erfahren Sie im Abschnitt [„Wie Feature-Status hinzugefügt oder aktualisiert werden“](/de/docs/MDN/Writing_guidelines/Page_structures/Feature_status#how_feature_statuses_are_added_or_updated).
>
> Beispiele für die Hinweise **Experimentell**, **Veraltet** und **Nicht standardisiert** stehen direkt nach diesem Hinweisblock.
>
> ---
>
> **Weitere Makros auf der Seite**
>
> - Abschnitt zur formalen Syntax: Der Inhalt des Abschnitts _Formale Syntax_ wird mit dem Makro `\{{CSSSyntax}}` erzeugt. Dieses Makro ruft Daten aus den Spezifikationen über das [npm-Paket @webref/css](https://www.npmjs.com/package/@webref/css) ab.
> - Abschnitt zur formalen Definition: Der Inhalt des Abschnitts _Formale Definition_ wird mit dem Makro `\{{CSSInfo}}` erzeugt. Damit für diesen Abschnitt Daten verfügbar sind, muss in der Datendatei [properties.json](https://github.com/mdn/data/blob/main/css/properties.json) im Repository `mdn/data` ein passender Eintrag für die entsprechende Property vorhanden sein. Weitere Informationen finden Sie auf der Seite [Properties](https://github.com/mdn/data/blob/main/css/properties.md).
> - Abschnitte zu Spezifikationen und Browser-Kompatibilität: Das Build-Tool verwendet automatisch das Schlüssel-Wert-Paar `browser-compat` aus dem Frontmatter der Seite, um Daten in die Abschnitte _Spezifikationen_ und _Browser-Kompatibilität_ einzufügen. Dabei ersetzt es die Makros `\{{Specifications}}` beziehungsweise `\{{Compat}}` in diesen Abschnitten.
>
>   Möglicherweise müssen Sie zunächst einen Eintrag für die Property und ihre Spezifikation in unserem <a href="https://github.com/mdn/browser-compat-data">Repository für Browser-Kompatibilitätsdaten</a> erstellen oder aktualisieren.
>   Informationen zum Hinzufügen und Bearbeiten von Einträgen finden Sie in unserem [Leitfaden zu Kompatibilitätstabellen](/de/docs/MDN/Writing_guidelines/Page_structures/Compatibility_tables).
>
> _Denken Sie daran, diesen Hinweisblock vor der Veröffentlichung zu entfernen._

{{SeeCompatTable}}{{Non-standard_Header}}

Beginnen Sie den Seiteninhalt mit einem einleitenden Absatz, der die Property nennt und beschreibt, was sie bewirkt.
Idealerweise besteht dieser Absatz aus ein oder zwei kurzen Sätzen. Alle weiteren Erläuterungen gehören, falls erforderlich, in den Abschnitt „Beschreibung“.

## Ausprobieren

Dieser Abschnitt wird vom Makro `InteractiveExample` erzeugt.
Dazu gehören die Abschnittsüberschrift „Ausprobieren“ und der Code-Editor.
Weitere Informationen finden Sie im Abschnitt [Interaktive Beispiele](/de/docs/MDN/Writing_guidelines/Page_structures/Code_examples#interactive_examples) unserer _Schreibrichtlinien_.

## Enthaltene Properties

Fügen Sie diesen Abschnitt nur bei Shorthand-Properties wie [animation](/de/docs/Web/CSS/Reference/Properties/animation) hinzu, um alle zugehörigen Longhand-Properties aufzulisten.

Leiten Sie die Werte je nach Kontext mit einem der folgenden Sätze ein:

```md
This property is a shorthand for the following CSS properties:

This property is a shorthand for the following logical properties:

This property is a shorthand for the following physical properties:
```

### Longhand-Properties, die nur zurückgesetzt werden

Fügen Sie diesen Abschnitt nur bei Shorthand-Properties wie [animation](/de/docs/Web/CSS/Reference/Properties/animation) hinzu, um alle Longhand-Properties aufzulisten, die lediglich zurückgesetzt werden: Die Shorthand-Property setzt sie zurück, kann aber keine Werte für sie festlegen.

Leiten Sie die Properties mit folgendem Text ein:

```md
This property resets the following CSS properties to their initial values:
```

## Syntax

Zeigen Sie die üblichen Anwendungsfälle in einem Codeblock und beschreiben Sie die Teilwerte, aus denen sich ein vollständiger Wert zusammensetzt.

```css
/* Insert code block showing common use cases */
/* or categories of values */
```

### Werte

Erklären Sie mit einem Satz wie einem der folgenden, wie sich der Wert der Property zusammensetzt:

```md
This property is specified as one value:

This property is specified as one of the following keyword values:

This property is specified as a single value from the following list:

This property is specified as a space-separated list of the following values:
```

Lassen Sie auf den Satz eine Definitionsliste folgen, die für jeden Teilwert einen Begriff und eine Definition enthält. Wenn für einen Werttyp eine MDN-Referenzseite vorhanden ist, verlinken Sie diese beim Begriff.

- `subvalue1`
  - : Beschreiben Sie den Teilwert, seinen Datentyp und seine Bedeutung.
- `subvalue2`
  - : Beschreiben Sie den Teilwert, seinen Datentyp und seine Bedeutung.

> [!WARNING]
> Fügen Sie auf CSS-Seiten keine [Inline-Statusmakros](/de/docs/MDN/Writing_guidelines/Page_structures/Feature_status#feature_status_icons_in_definition_lists) hinzu.

## Beschreibung

Beschreiben Sie die Property und erklären Sie, wie sie funktioniert. Erläutern Sie in diesem Abschnitt verwandte Begriffe und nennen Sie Anwendungsfälle für die Property.

Wenn die Property Teil einer Shorthand-Property ist, zeigen Sie alternative Möglichkeiten, den Wert zu deklarieren:

```md
The `property-name` property, along with the \{{cssxref("sibling-property")}} property, can also be set by using the \{{cssxref("shorthand-property")}} shorthand.
```

## Barrierefreiheit

Dieser Abschnitt ist optional. Fügen Sie Richtlinien zur Barrierefreiheit, Best Practices und mögliche Probleme hinzu, die Entwickler bei der Verwendung dieser Property beachten sollten. Gegebenenfalls können Sie auch Umgehungsmöglichkeiten oder Lösungen nennen.

## Formale Definition

`\{{CSSInfo}}`

_Um dieses Makro zu verwenden, entfernen Sie im Markdown-Dokument die Backticks und den Backslash._

## Formale Syntax

`\{{CSSSyntax}}`

_Um dieses Makro zu verwenden, entfernen Sie im Markdown-Dokument die Backticks und den Backslash._

## Beispiele

Beachten Sie, dass wir auch dann die Pluralform „Beispiele“ verwenden, wenn die Seite nur ein Beispiel enthält.

### Eine aussagekräftige Überschrift hinzufügen

Jedes Beispiel muss eine H3-Überschrift (`###`) haben, die das Beispiel benennt. Die Überschrift sollte beschreiben, was das Beispiel zeigt. „Ein einfaches Beispiel“ sagt beispielsweise nichts über das Beispiel aus und ist daher keine gute Überschrift. „Grundlegende Verwendung“ ist dagegen als Überschrift für das erste Beispiel geeignet, wenn es nur die Zuweisung eines Werts zeigt und danach komplexere Beispiele folgen. Die Überschrift sollte kurz sein. Für eine längere Beschreibung verwenden Sie den Absatz nach der Überschrift.

Weitere Informationen finden Sie in unserem Leitfaden zum Hinzufügen von [Codebeispielen](/de/docs/MDN/Writing_guidelines/Page_structures/Code_examples).

> [!NOTE]
> Manchmal möchten Sie auf Beispiele auf einer anderen Seite verlinken.
>
> **Szenario 1:** Wenn Sie einige Beispiele auf dieser Seite und weitere Beispiele auf einer anderen Seite haben:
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
> **Szenario 2:** Wenn Sie _nur_ auf einer anderen Seite Beispiele haben und keine auf dieser Seite:
>
> Fügen Sie keine H3-Überschriften hinzu, sondern setzen Sie die Links direkt unter die H2-Überschrift „Beispiele“. Zum Beispiel:
>
> ```md
> ## Examples
>
> For examples of this API, see [the page on fetch()](https://example.org/).
> ```

## Spezifikationen

`\{{Specifications}}`

_Um dieses Makro zu verwenden, entfernen Sie im Markdown-Dokument die Backticks und den Backslash._

## Browser-Kompatibilität

`\{{Compat}}`

_Um dieses Makro zu verwenden, entfernen Sie im Markdown-Dokument die Backticks und den Backslash._

## Siehe auch

Fügen Sie Links zu Referenzseiten und Leitfäden hinzu, die sich auf die aktuelle Property beziehen. Verlinken Sie außerdem das CSS-Modul, zu dem die Property gehört. Weitere Hinweise finden Sie im Abschnitt [„Siehe auch“](/de/docs/MDN/Writing_guidelines/Writing_style_guide#see_also_section) des _Stilleitfadens_.

- link1
- link2
- module_link
- external_link (year)
