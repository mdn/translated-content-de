---
title: "`quotes` CSS property"
short-title: quotes
slug: Web/CSS/Reference/Properties/quotes
l10n:
  sourceCommit: 9137f8ccd1918ddf41ea1a3fa002e0354a82d001
---

Die [CSS](/de/docs/Web/CSS)-Eigenschaft **`quotes`** legt fest, welche Anführungszeichen der Browser für die Schlüsselwortwerte `open-quote` und `close-quote` der CSS-Eigenschaft {{cssxref("content")}} verwendet.

{{InteractiveExample("CSS Demo: quotes")}}

```css interactive-example-choice
quotes: none;
```

```css interactive-example-choice
quotes: initial;
```

```css interactive-example-choice
quotes: "'" "'";
```

```css interactive-example-choice
quotes: "„" "“" "‚" "‘";
```

```css interactive-example-choice
quotes: "«" "»" "‹" "›";
```

```html interactive-example
<section id="default-example">
  <q id="example-element"
    >Show us the wonder-working <q>Brothers,</q> let them come out publicly—and
    we will believe in them!</q
  >
</section>
```

```css interactive-example
q {
  font-size: 1.2rem;
}
```

## Syntax

```css
/* Keyword values */
quotes: none;
quotes: auto;
quotes: match-parent;

/* <string> values */
quotes: "«" "»"; /* Set open-quote and close-quote to use French quotation marks */
quotes: "«" "»" "‹" "›"; /* Set two levels of quotation marks */

/* Global values */
quotes: inherit;
quotes: initial;
quotes: revert;
quotes: revert-layer;
quotes: unset;
```

### Werte

Diese Eigenschaft wird als eines der folgenden Schlüsselwörter oder als durch Leerzeichen getrennte Liste von `<string>`-Werten angegeben:

- `none`
  - : Legt fest, dass die Werte `open-quote` und `close-quote` der Eigenschaft {{cssxref("content")}} keine Anführungszeichen erzeugen – so, als wären jeweils `no-open-quote` und `no-close-quote` gesetzt.
- `auto`
  - : Legt fest, dass die typografisch passenden Anführungszeichen für die geerbte Sprache verwendet werden sollen. Diese kann beispielsweise über das Attribut [`lang`](/de/docs/Web/HTML/Reference/Global_attributes/lang) eines übergeordneten Elements festgelegt sein. Dies ist der Standardwert.
- `match-parent`
  - : Legt fest, dass Anführungszeichen aus demselben Satz von Anführungszeichenpaaren wie beim übergeordneten Element verwendet werden sollen, auch wenn sich die Sprache des Elements von der des übergeordneten Elements unterscheidet. Welches öffnende und schließende Paar verwendet wird, hängt von der Verschachtelungsebene des Zitats ab.
- {{cssxref("&lt;string&gt;")}}
  - : Legt ein oder mehrere Paare von Anführungszeichen als durch Leerzeichen getrennte Liste von Zeichenfolgenpaaren fest, beispielsweise `"«" "»" "‹" "›"`. Jedes Anführungszeichen ist eine in doppelte (`"`) oder einfache (`'`) Anführungszeichen eingeschlossene Zeichenfolge und kann leer sein (`""`). Bei jedem Paar wird die erste Zeichenfolge als Wert für `open-quote` und die zweite als Wert für `close-quote` verwendet. Die Liste muss eine gerade Anzahl von Zeichenfolgen enthalten und darf keine Schlüsselwörter enthalten; andernfalls ist die Deklaration ungültig.

    Das erste Paar steht für die äußerste Ebene des Zitats. Das zweite Paar steht, falls vorhanden, für die erste verschachtelte Ebene. Das nächste Paar wird für zweifach verschachtelte Ebenen verwendet und so weiter. Ist die Verschachtelungstiefe größer als die Anzahl der Paare, wird das letzte Paar im `quotes`-Wert wiederholt.

## Beschreibung

Die Eigenschaft `quotes` legt die Anführungszeichen fest, die von den Schlüsselwörtern `open-quote` und `close-quote` der Eigenschaft {{cssxref("content")}} verwendet werden. Dazu gehören die Anführungszeichen von {{htmlelement("q")}}-Elementen, die Browser mithilfe von `open-quote` und `close-quote` hinzufügen.

Die Eigenschaft `quotes` ist relevant, wenn die Eigenschaft {{cssxref("content")}} eines Elements oder Pseudoelements auf einen [`<quote>`](/de/docs/Web/CSS/Reference/Properties/content#quote)-Wert gesetzt ist.
Das häufigste Beispiel ist das {{htmlelement("q")}}-Element: User Agents fügen vor beziehungsweise nach seinem Inhalt `content: open-quote` und `content: close-quote` als [generierten Inhalt](/de/docs/Web/CSS/Reference/Properties/content) hinzu.

Welche Zeichen üblicherweise als Anführungszeichen verwendet werden, hängt von der Sprache ab. Jede Sprache verfügt in der Regel über eine Liste mit einem oder mehreren Anführungszeichenpaaren, mit denen Zitate und darin verschachtelte Zitate gekennzeichnet werden. Das erste Paar umschließt ein Zitat, das nächste Paar ein darin verschachteltes Zitat und so weiter.

Welches Paar verwendet wird, hängt von der **Tiefe** beziehungsweise Verschachtelungsebene des Zitats ab. Die _Tiefe_ ergibt sich aus der Anzahl der Vorkommen von `open-quote` oder `no-open-quote` im gesamten generierten Text vor dem aktuellen Vorkommen, abzüglich der Anzahl der schließenden Anführungszeichen in Form von `close-quote` oder `no-close-quote`. Bei einer Tiefe von `0` wird das erste Paar verwendet, bei `1` das zweite und so weiter. Ist die Tiefe eines Zitats größer als die Anzahl der Anführungszeichenpaare, wird das letzte Paar der Reihe verwendet.

Die meisten Sprachen haben nur zwei Anführungszeichenpaare: das erste für gewöhnliche Zitate und das zweite für verschachtelte Zitate, unabhängig von deren Verschachtelungstiefe. Im Englischen werden beispielsweise `“` und `”` um ein Zitat gesetzt und `‘` und `’` um alle tiefer verschachtelten Zitate. Im Deutschen werden `„` und `“`, danach `‚` und `‘` verwendet; im Japanischen `「` und `」`, danach `『` und `』`.

Die Eigenschaft `quotes` wird vererbt. Ein verschachteltes Zitat verwendet daher dieselben Anführungszeichen wie sein übergeordnetes Element, sofern Sie dafür keinen anderen Wert festlegen, etwa einen anderen `quotes`-Wert innerhalb eines `q q`-Selektorblocks. Ein anderer Wert setzt die Verschachtelungstiefe nicht zurück: Welches Paar verwendet wird, hängt weiterhin davon ab, wie tief das Zitat im gesamten Dokument verschachtelt ist, und nicht davon, wo der neue Wert festgelegt wurde.

### Sprachabhängige Anführungszeichen

Wenn `quotes` auf `auto` gesetzt ist oder den anfänglichen Wert `auto` beibehält, erhält jeder generierte Inhalt mit `open-quote` oder `close-quote` – etwa bei einem `<q>`-Element – Anführungszeichen entsprechend der Sprache seines übergeordneten Elements. Diese Sprache wird, sofern vorhanden, durch das Attribut [`lang`](/de/docs/Web/HTML/Reference/Global_attributes/lang) des übergeordneten Elements festgelegt. Andernfalls wird sie vom nächstgelegenen Vorfahren mit gesetztem `lang`-Attribut geerbt. Das `lang`-Attribut des Zitats selbst wird nicht verwendet, da es üblich ist, zitierten Text mit den Anführungszeichen des umgebenden Textes zu kennzeichnen, nicht mit denen der zitierten Sprache. Deshalb erhält beispielsweise ein französischer Text, der in einem englischen Absatz zitiert wird, normalerweise englische Anführungszeichen.

Auch jedes verschachtelte Zitat erhält Anführungszeichen entsprechend der Sprache seines übergeordneten Elements, wobei das Paar seiner Verschachtelungsebene verwendet wird. Wenn also ein deutsches Zitat (`<q lang="de">`) innerhalb eines japanischen Zitats (`<q lang="ja">`) verschachtelt ist, erhält es die japanischen Anführungszeichen der zweiten Ebene (`『` und `』`) – unabhängig von der Sprache des Dokuments (beispielsweise `<html lang="en">`). Das japanische Zitat erhält dagegen die Anführungszeichen der ersten Ebene entsprechend der Sprache seines Vorfahren.

### Einen Anführungszeichensatz für verschachtelte Zitate verwenden

Mit dem Wert `match-parent` verwenden die Werte `open-quote` und `close-quote` eines Elements denselben Anführungszeichensatz wie sein übergeordnetes Element, unabhängig von der Sprache des Elements. Verschachtelte Elemente erben denselben Satz, auch wenn sie eine andere Sprache haben. Wenn der `quotes`-Wert des übergeordneten Elements `auto` ist, wird der Satz für dessen Sprache verwendet. Ist beispielsweise ein japanisches Zitat in einem englischen Absatz auf `match-parent` gesetzt, erhält ein darin enthaltenes deutsches Zitat die englischen Anführungszeichen der zweiten Ebene (`‘` und `’`). Verwendet das übergeordnete Element benutzerdefinierte Anführungszeichen, verwendet das verschachtelte zitierte Element denselben Satz.

### Benutzerdefinierte Anführungszeichen

Mit dem Wert `<string>` können Sie einen benutzerdefinierten Anführungszeichensatz mit beliebig vielen Paaren definieren. Sie können für alle Sprachen eines Dokuments einheitliche Anführungszeichen festlegen, andere Zeichen für tiefere Verschachtelungsebenen definieren oder sogar andere Inhalte als Anführungszeichen einfügen (siehe [Text als Anführungszeichen und leere Anführungszeichen](#text_als_anführungszeichen_und_leere_anführungszeichen)).

Wenn Sie Anführungszeichen anhand der Sprache des Zitats verwenden möchten, legen Sie mit `quotes` benutzerdefinierte Anführungszeichen fest und wählen Sie Zitate in der jeweiligen Sprache mit der Pseudoklasse {{cssxref(":lang()")}} aus:

```css
q:lang(fr) {
  quotes: "«" "»";
}
```

### Anführungszeichen entfernen

Der Wert `none` verhindert, dass der Browser Anführungszeichen einfügt. Das ist nützlich, wenn die Anführungszeichen bereits im Text stehen oder Zitate anders dargestellt werden. Dadurch verhalten sich `open-quote` und `close-quote` wie die Schlüsselwörter `no-open-quote` und `no-close-quote`. Diese Werte ändern die Verschachtelungsebene, ohne Anführungszeichen einzufügen. Ein Zitat auf der ersten Ebene mit `quotes: none` erhält durch generierten Inhalt keine Anführungszeichen, zählt aber weiterhin als Verschachtelungsebene. Ein darin verschachteltes Zitat mit generierten Anführungszeichen erhält daher das Paar der zweiten Ebene.

## Formale Definition

{{cssinfo}}

## Formale Syntax

{{csssyntax}}

## Beispiele

### Standardmäßige Anführungszeichen und Überschreibungen

Dieses Beispiel vergleicht die vom semantischen HTML-Element `<q>` bereitgestellten standardmäßigen Anführungszeichen mit solchen, die wir über die CSS-Eigenschaft `quotes` definieren.

#### HTML

```html
<ul>
  <li>
    Default quotes:
    <p lang="ru">
      <q
        >Митч Макконнелл - это человек, который знает о России и ее влиянии
        меньше, чем даже Дональд Трамп, и <q>я ничего не знаю</q>, сказал
        Трамп</q
      >, - писал Раджу.
    </p>
  </li>
  <li class="specialQuotes">
    Defined by <code>quotes</code> property:
    <p lang="ru">
      <q
        >Митч Макконнелл - это человек, который знает о России и ее влиянии
        меньше, чем даже Дональд Трамп, и <q>я ничего не знаю</q>, сказал
        Трамп</q
      >, - писал Раджу.
    </p>
  </li>
</ul>
```

#### CSS

Der Anfangswert von `quotes` ist [`auto`](#auto). In diesem Beispiel ist für den ersten Listeneintrag `quotes: auto` gesetzt. Er erhält daher die standardmäßigen Anführungszeichen für die angegebene Sprache – genau wie ohne gesetzte `quotes`-Eigenschaft. Der zweite Listeneintrag legt fest, welche Anführungszeichen für Zitate und verschachtelte Zitate verwendet werden. Diese Anführungszeichen werden für Nachfahren eines Elements mit der Klasse `specialQuotes` unabhängig von der Sprache verwendet, also auch unabhängig von gesetzten Werten des Attributs [`lang`](/de/docs/Web/HTML/Reference/Global_attributes/lang).

```css
li {
  quotes: auto;
}

.specialQuotes {
  quotes: "“" "”" "‘" "’";
}
```

#### Ergebnis

{{EmbedLiveSample('default_quotes_and_overrides', "100%", 200)}}

Standardmäßig stellen Browser sprachabhängige Anführungszeichen bereit, wenn das Element `<q>` verwendet wird. Ist die Eigenschaft `quotes` definiert, überschreiben ihre Werte die Browser-Standardeinstellungen. Da die Eigenschaft `quotes` vererbt wird, setzen wir sie auf dem `<li>`-Element mit der Klasse `specialQuotes`, während die Anführungszeichen auf die `<q>`-Elemente angewendet werden.

Beachten Sie, dass jedes öffnende und schließende Anführungszeichen entsprechend der Verschachtelungstiefe durch eine der Zeichenfolgen aus dem `quotes`-Wert ersetzt wird.

### Automatische Anführungszeichen

Dieses Beispiel zeigt, wie Anführungszeichen mit `auto`, dem Anfangswert von `quotes`, standardmäßig funktionieren.

#### HTML

```html
<ul>
  <li lang="fr">
    <q>Ceci est une citation française.</q>
  </li>
  <li lang="ru">
    <q>Это русская цитата</q>
  </li>
  <li lang="de">
    <q>Dies ist ein deutsches Zitat</q>
  </li>
  <li lang="en">
    <q>This is an English quote.</q>
  </li>
</ul>
```

#### CSS

```css
q {
  quotes: auto;
}
li:not(:last-of-type) {
  border-bottom: 1px solid;
}
```

```css hidden
li {
  padding: 0.5em 0;
}
```

#### Ergebnis

{{EmbedLiveSample('Auto_quotes', "100%", 200)}}

Beachten Sie, dass das Attribut [`lang`](/de/docs/Web/HTML/Reference/Global_attributes/lang) auf einem Vorfahren des `<q>`-Elements steht, nicht auf dem `<q>`-Element selbst. Wenn ein Zitat eine andere Sprache als der umgebende Text hat, wird es üblicherweise mit den Anführungszeichen der Sprache des umgebenden Textes gekennzeichnet, nicht mit denen der Sprache des Zitats.

### Mit generiertem Inhalt

In diesem Beispiel verwenden wir statt des Elements `<q>` die Pseudoelemente {{cssxref("::before")}} und {{cssxref("::after")}}, um vor und nach dem Inhalt jedes Elements mit einem bestimmten Klassennamen Anführungszeichen hinzuzufügen.

#### HTML

```html
<p>
  <span class="quote">I should be using quotes</span>, I thought,
  <span class="quote"
    >But why use semantic HTML elements when I can add classes to
    <span class="quote">ALL THE THINGS!</span>?
  </span>
</p>
```

#### CSS

```css
.quote {
  quotes: '"' '"' "'" "'";
}
.quote::before {
  content: open-quote;
}
.quote::after {
  content: close-quote;
}
```

#### Ergebnis

{{EmbedLiveSample('With generated content', "100%", 80)}}

### Text als Anführungszeichen und leere Anführungszeichen

Dieses Beispiel zeigt die Verwendung von `<string>`-Werten, die keine Anführungszeichen sind. Wir erstellen öffnende „Anführungszeichen“, die die sprechende Person angeben, statt Anführungszeichen hinzuzufügen. Da es keine sichtbaren öffnenden Anführungszeichen gibt, verwenden wir leere schließende Anführungszeichen.

#### HTML

```html
<ul>
  <li><q data-speaker="karen">Hello</q></li>
  <li><q data-speaker="chad">Hi</q></li>
  <li><q data-speaker="karen">this conversation is not interesting</q></li>
  <li>
    <q data-speaker="pat"
      >OMG! <q>Hi</q>? Seriously? at least <q>hello</q> is five letters long.</q
    >
  </li>
</ul>
```

#### CSS

Bei jedem `quotes`-Wert setzen wir das öffnende „Anführungszeichen“ auf einen Hinweis auf die sprechende Person und das schließende Anführungszeichen auf eine leere Zeichenfolge, da visuell nichts geschlossen werden muss. Für verschachtelte Zitate setzen wir `auto`. Dadurch werden sie mit den verschachtelten Anführungszeichen umschlossen, die für die geerbte Sprache des übergeordneten Elements üblich sind. Da `quotes` vererbt wird und wir die verschachtelten `<q>`-Elemente auf `auto` zurücksetzen, verwenden sie die Anführungszeichen der Sprache statt des Textes, der beim übergeordneten Element die sprechende Person angibt. Dieser Text bildet ein Zitat auf der ersten Ebene. Die verschachtelten `<q>`-Elemente befinden sich daher auf der zweiten Ebene und werden mit den Anführungszeichen der zweiten Ebene der Sprache dargestellt.

```css
[data-speaker="karen" i] {
  quotes: "She said: " "";
}
[data-speaker="chad" i] {
  quotes: "He said: " "";
}
[data-speaker="pat" i] {
  quotes: "They said: " "";
}
[data-speaker] q {
  quotes: auto;
}
```

```css hidden
li {
  padding: 0.5em 0;
}
```

#### Ergebnis

{{EmbedLiveSample('Text as quotes and empty quotes', "100%", 200)}}

### Verschachtelte Zitate in einer anderen Sprache

Dieses Beispiel vergleicht `auto` und `match-parent` für Zitate, die in anderssprachigen Zitaten verschachtelt sind – mit und ohne benutzerdefinierte Anführungszeichen.

#### HTML

Jeder der folgenden Listeneinträge enthält einen englischen Absatz, der japanischen Text zitiert. Dieser zitiert deutschen Text, der wiederum französischen Text zitiert. Der Text jedes Zitats nennt seine Sprache, sodass Sie erkennen können, welche Anführungszeichen es erhält.

Die ersten beiden Listeneinträge verwenden die standardmäßigen Anführungszeichen für das äußerste Zitat. Die letzten beiden haben die Klasse `custom`, mit der wir benutzerdefinierte Anführungszeichen festlegen.

```html
<ul>
  <li class="auto">
    <code>auto</code>:
    <p lang="en">
      English
      <q lang="ja"
        >日本語 <q lang="de">Deutsch <q lang="fr">français</q></q></q
      >
    </p>
  </li>
  <li class="match-parent">
    <code>match-parent</code>:
    <p lang="en">
      English
      <q lang="ja"
        >日本語 <q lang="de">Deutsch <q lang="fr">français</q></q></q
      >
    </p>
  </li>
  <li class="custom auto">
    <code>auto</code> with custom quotes:
    <p lang="en">
      English
      <q lang="ja"
        >日本語 <q lang="de">Deutsch <q lang="fr">français</q></q></q
      >
    </p>
  </li>
  <li class="custom match-parent">
    <code>match-parent</code> with custom quotes:
    <p lang="en">
      English
      <q lang="ja"
        >日本語 <q lang="de">Deutsch <q lang="fr">français</q></q></q
      >
    </p>
  </li>
</ul>
```

#### CSS

Die Klasse `custom` legt zwei Ebenen von Anführungszeichen fest, die das äußerste Zitat erbt. Im ersten benutzerdefinierten Beispiel verwendet die `auto`-Regel den Selektor `q q`. Dieser trifft nur auf `<q>`-Elemente zu, die innerhalb anderer `<q>`-Elemente verschachtelt sind; das äußerste Zitat behält die geerbten Anführungszeichen. Das zweite `custom`-Beispiel verwendet die `match-parent`-Regel, die für alle Zitate gilt. Das äußerste Zitat erhält seine Anführungszeichen daher vom Absatz, und verschachtelte Zitate erben diesen Satz.

```css
.custom {
  quotes: "$" "&" "#" "@";
}

.auto q q {
  quotes: auto;
}

.match-parent q {
  quotes: match-parent;
}
```

```css hidden
li {
  padding: 0.5em 0;
}

p {
  margin: 0.25em 0 0;
}

@supports not (quotes: match-parent) {
  body::before {
    content: "Your browser doesn't support the 'match-parent' value of the 'quotes' property.";
    background-color: wheat;
    display: block;
    text-align: center;
    padding: 1rem 0;
  }
}
```

#### Ergebnis

{{EmbedLiveSample("Nested quotes in a different language", "100%", 380)}}

Mit `auto` erhält jedes verschachtelte Zitat Anführungszeichen entsprechend der Sprache seines übergeordneten Elements:

- Das japanische Zitat steht in einem Absatz mit `lang="en"` (Englisch) und erhält daher englische Anführungszeichen (`“` und `”`): `“日本語 …”`. Bei benutzerdefinierten Anführungszeichen verwendet es stattdessen das erste benutzerdefinierte Paar (`$` und `&`), das es vom Listeneintrag erbt: `$日本語 …&`.
- Das deutsche Zitat steht innerhalb des japanischen Zitats (`lang="ja"`) und erhält daher japanische Anführungszeichen der zweiten Ebene (`『` und `』`): `『Deutsch …』`. Dies gilt auch bei benutzerdefinierten Anführungszeichen, da `auto` diese ersetzt.
- Das französische Zitat steht innerhalb des deutschen Zitats (`lang="de"`) und erhält daher deutsche Anführungszeichen der zweiten Ebene (`‚` und `‘`): `‚français‘`. Auch dies gilt bei benutzerdefinierten Anführungszeichen.

Mit `match-parent` verwenden die verschachtelten Zitate denselben Satz wie das äußerste Zitat:

- Das japanische Zitat steht in einem Absatz mit `lang="en"` (Englisch) und verwendet daher den englischen Satz. Da es das äußerste Zitat ist, erhält es das erste Paar (`“` und `”`): `“日本語 …”`. Bei benutzerdefinierten Anführungszeichen hat der Absatz die benutzerdefinierten Anführungszeichen vom Listeneintrag geerbt. Das japanische Zitat verwendet daher diesen Satz und erhält dessen erstes Paar (`$` und `&`): `$日本語 …&`.
- Das deutsche und das französische Zitat erben den englischen Satz, obwohl ihre `lang`-Attribute andere Werte haben. Sie erhalten daher englische Anführungszeichen der zweiten Ebene (`‘` und `’`): `‘Deutsch …’` und `‘français’`. Bei benutzerdefinierten Anführungszeichen erben sie den benutzerdefinierten Satz: Das deutsche Zitat erhält das zweite Paar (`#` und `@`): `#Deutsch …@`. Das französische Zitat ist tiefer verschachtelt, als Paare vorhanden sind, und verwendet deshalb erneut das letzte Paar: `#français@`.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Modul zu [generiertem CSS-Inhalt](/de/docs/Web/CSS/Guides/Generated_content)
- {{ Cssxref("contain") }}
- {{ Cssxref("content") }}
