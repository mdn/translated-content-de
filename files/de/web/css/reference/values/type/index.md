---
title: "`type()`-CSS-Funktion"
short-title: type()
slug: Web/CSS/Reference/Values/type
l10n:
  sourceCommit: 54134480731aef3ceae9145dc52010ec6007704e
---

Mit der **`type()`**-[CSS](/de/docs/Web/CSS)-[Funktion](/de/docs/Web/CSS/Reference/Values/Functions) können Sie einen bestimmten Datentyp angeben. Sie wird von den folgenden CSS-Funktionen verwendet:

- Von der {{cssxref("attr()")}}-Funktion, um den Datentyp anzugeben, in den ein Attributwert geparst werden soll.
- Von der {{cssxref("@function")}}-At-Regel, um die zulässigen Datentypen für Parameter und Rückgabewerte [benutzerdefinierter CSS-Funktionen](/de/docs/Web/CSS/Guides/Custom_functions_and_mixins/Using_custom_functions) anzugeben.

> [!NOTE]
> Der Wert des {{cssxref("@property/syntax", "syntax")}}-Deskriptors der {{cssxref("@property")}}-At-Regel verwendet dieselbe `<syntax>`, um die zulässigen Datentypen für registrierte [benutzerdefinierte Eigenschaften](/de/docs/Web/CSS/Reference/Properties/--*) festzulegen. Dort wird die Syntax jedoch immer als Zeichenfolge angegeben.

## Syntax

```css
/* Single value */
type(<color>)
type(auto)

/* "|" combinator for multiple types */
type(<length> | <percentage>)

/* Space-separated list of values */
type(<color>+)

/* Comma-separated list of values */
type(<length>#)

/* Multiple keywords */
type(red | blue | green)

/* Combination of data type and keyword */
type(<percentage> | auto)

/* Universal syntax value */
type(*)
```

### Parameter

Die Syntax der `type()`-Funktion lautet:

```plain
type(<syntax>)
```

Der Parameter `<syntax>` ist ein Ausdruck, der den Datentyp definiert. Er kann die folgenden Formen annehmen:

- `<ident>`
  - : Ein CSS-Schlüsselwortwert ohne spitze Klammern.

- `<syntax-type>`
  - : Ein Typname in spitzen Klammern, der einen CSS-Datentyp darstellt. Die folgenden Datentypen werden unterstützt:
    - `<angle>`
      - : Akzeptiert jeden gültigen {{cssxref("angle")}}-Wert.
    - `<color>`
      - : Akzeptiert jeden gültigen {{cssxref("&lt;color&gt;")}}-Wert.
    - `<custom-ident>`
      - : Akzeptiert jeden gültigen {{cssxref("&lt;custom-ident&gt;")}}-Wert.
    - `<image>`
      - : Akzeptiert jeden gültigen {{cssxref("image")}}-Wert.
    - `<integer>`
      - : Akzeptiert jeden gültigen {{cssxref("&lt;integer&gt;")}}-Wert.
    - `<length>`
      - : Akzeptiert jeden gültigen {{cssxref("&lt;length&gt;")}}-Wert.
    - `<length-percentage>`
      - : Akzeptiert jeden gültigen {{cssxref("&lt;length&gt;")}}- oder {{cssxref("&lt;percentage&gt;")}}-Wert sowie jeden gültigen {{cssxref("calc()")}}-Ausdruck, der `<length>`- und `<percentage>`-Werte kombiniert.
    - `<number>`
      - : Akzeptiert jeden gültigen {{cssxref("&lt;number&gt;")}}-Wert.
    - `<percentage>`
      - : Akzeptiert jeden gültigen {{cssxref("&lt;percentage&gt;")}}-Wert.
    - `<resolution>`
      - : Akzeptiert jeden gültigen {{cssxref("resolution")}}-Wert.
    - `<string>`
      - : Akzeptiert jeden gültigen {{cssxref("&lt;string&gt;")}}-Wert.
    - `<time>`
      - : Akzeptiert jeden gültigen {{cssxref("&lt;time&gt;")}}-Wert.
    - `<transform-function>`
      - : Akzeptiert jeden gültigen {{cssxref("&lt;transform-function&gt;")}}-Wert.
    - `<transform-list>`
      - : Akzeptiert eine Liste gültiger {{cssxref("&lt;transform-function&gt;")}}-Werte. Dies entspricht `"<transform-function>+"`; darauf darf kein `+`- oder `#`-Token folgen.
    - `<url>`
      - : Akzeptiert jeden gültigen {{cssxref("url_value", "&lt;url&gt;")}}-Wert.

- `*`
  - : Die universelle Syntax.

Sie können `<syntax-type>`-Werte mit den folgenden Tokens kombinieren:

- `+`
  - : Eine durch Leerzeichen getrennte Liste von Werten wird erwartet.
- `#`
  - : Eine durch Kommas getrennte Liste von Werten wird erwartet.

Darüber hinaus können Sie das Token `|` als Trennzeichen verwenden, wenn Sie mehrere Werte angeben oder `<ident>`- und `<syntax-type>`-Werte für die erwartete Syntax kombinieren.

### Rückgabewert

Eine Datentypdefinition.

## Beschreibung

Die `type()`-Funktion wird verwendet, um einen Datentyp zu definieren. Sie kann als Teilmenge der allgemeinen Wertdefinitionssyntax betrachtet werden, mit der die gültigen Werte für jede CSS-Eigenschaft und -Funktion festgelegt werden.

Meistens wird `type()` verwendet, um einen einzelnen Datentyp anzugeben. Im folgenden Beispiel setzt die {{cssxref("attr()")}}-Funktion die Eigenschaft {{cssxref("background-color")}} auf den Wert des benutzerdefinierten Attributs `data-background`. Als erforderlicher Datentyp für den Wert ist {{cssxref("&lt;color>")}} angegeben.

```css
background-color: attr(data-background type(<color>), red);
```

Sie könnten auch ein bestimmtes Schlüsselwort vorschreiben (beispielsweise `type(blue)`), doch das wäre übermäßig einschränkend.

Mit `type(*)` ist jeder gültige CSS-Wert zulässig. Dies ist die universelle Syntax; sie kann weder vervielfacht noch mit anderen Syntaxkomponenten kombiniert werden.

### Mehrere zulässige Typen angeben

Sie können das Token `|` als Trennzeichen verwenden, um mehrere zulässige Datentypen, Schlüsselwörter oder eine Kombination aus beidem anzugeben. Zum Beispiel:

- `type(<length> | <percentage>)`
- `type(red | green)`
- `type(<length> | auto)`

Das folgende Beispiel zeigt, wie sich mit einer {{cssxref("@function")}}-At-Regel eine [benutzerdefinierte Funktion](/de/docs/Web/CSS/Guides/Custom_functions_and_mixins/Using_custom_functions) definieren lässt, die zwei Farbparameter annimmt. Sie gibt den ersten zurück, es sei denn, die Breite des Viewports beträgt weniger als `700px`. In diesem Fall gibt sie den zweiten zurück. Für den ersten Parameter sind `red` oder `green` zulässig, während der zweite `blue` sein muss.

```css
@function --color-choice(--color1 type(red | green), --color2 blue) {
  result: var(--color1);
  @media (width < 700px) {
    result: var(--color2);
  }
}
```

> [!NOTE]
> Bei Datentypen für `@function` können Sie die `type()`-Funktion weglassen und nur den Wert angeben, wenn genau ein Datentyp oder Schlüsselwort festgelegt wird. Das ist bei der Typdefinition `blue` in der vorherigen benutzerdefinierten Funktion der Fall. Bei der `attr()`-Funktion ist das nicht möglich.

### Listen von Typen angeben

Sie können die Tokens `+` und `#` an einen `<syntax-type>` anhängen, um anzugeben, dass eine durch Leerzeichen beziehungsweise eine durch Kommas getrennte Liste erwartet wird. Zum Beispiel:

- Ein Parameter vom Typ `<color>+` erwartet eine durch Leerzeichen getrennte Liste von `<color>`-Werten, beispielsweise `red blue #a60000 rgb(234 45 100)`.
- Ein Parameter vom Typ `<length>#` erwartet eine durch Kommas getrennte Liste von `<length>`-Werten, beispielsweise `30px, 1em, 15vw`.

Sie können mehrere Typangaben mit `|` als Trennzeichen kombinieren. Beispielsweise würde `<color># | <integer>#` entweder eine durch Kommas getrennte Liste von `<color>`-Werten oder eine durch Kommas getrennte Liste von `<integer>`-Werten erwarten.

## Formale Syntax

{{csssyntax}}

## Beispiele

Weitere Beispiele finden Sie in der Dokumentation zu {{cssxref("attr()")}} und {{cssxref("@function")}}.

### Einfache Datentypdefinition für `@function`

Dieses Beispiel definiert eine benutzerdefinierte CSS-Funktion, die mehrere Zeichenfolgen kombiniert.

#### HTML

Das HTML enthält ein einzelnes {{htmlelement("section")}}-Element mit Textinhalt.

```html live-sample___basic-data-type
<section>What you gonna say?</section>
```

#### CSS

Im CSS definieren wir zunächst eine `@function` namens `--combine-strings`. Sie hat einen Parameter namens `--strings`, dessen Datentyp als ein oder mehrere durch Leerzeichen getrennte `<string>`-Werte angegeben ist. Die Funktion gibt die Zeichenfolgen zurück und hängt am Ende ein Leerzeichen und ein Herz-Emoji an.

```css-nolint live-sample___basic-data-type
@function --combine-strings(--strings type(<string>+)) {
  result: var(--strings) " ❤️";
}
```

Anschließend legen wir einige grundlegende Stile für das `<section>`-Element fest und verwenden die Funktion `--combine-strings()`, um den Wert seiner {{cssxref("content")}}-Eigenschaft anzugeben. Als Argument übergeben wir zwei durch Leerzeichen getrennte Zeichenfolgen.

```css live-sample___basic-data-type
section {
  font-family: system-ui;
  background-color: lime;
  padding: 20px;
}

section::after {
  content: --combine-strings("hello" "goodbye");
}
```

#### Ergebnis

{{ EmbedLiveSample('basic-data-type', '100%', '70') }}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{cssxref("@function")}}-At-Regel
- {{cssxref("attr()")}}-Funktion
- [Benutzerdefinierte CSS-Funktionen verwenden](/de/docs/Web/CSS/Guides/Custom_functions_and_mixins/Using_custom_functions)
