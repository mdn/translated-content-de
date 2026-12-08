---
title: dominant-baseline
slug: Web/SVG/Reference/Attribute/dominant-baseline
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

Das Attribut **`dominant-baseline`** legt die dominante Grundlinie fest. Diese Grundlinie wird verwendet, um den Text und die Inhalte auf Inline-Ebene einer Box auszurichten. Das Attribut bestimmt außerdem die standardmäßige Ausrichtungsgrundlinie für alle Boxen, die im Ausrichtungskontext der Box an der Grundlinienausrichtung beteiligt sind.

Es wird verwendet, um eine skalierte Grundlinientabelle zu bestimmen oder neu zu bestimmen. Eine skalierte Grundlinientabelle ist ein zusammengesetzter Wert mit drei Komponenten:

1. einem Grundlinienbezeichner für die dominante Grundlinie,
2. einer Grundlinientabelle und
3. einer Schriftgröße für die Grundlinientabelle.

Einige Werte der Eigenschaft bestimmen alle drei Komponenten neu. Andere setzen nur die Schriftgröße der Grundlinientabelle neu fest. Wenn der Anfangswert `auto` zu einem unerwünschten Ergebnis führen würde, kann mit dieser Eigenschaft die gewünschte skalierte Grundlinientabelle ausdrücklich festgelegt werden.

Wenn die verwendete Schriftart keine Grundlinientabelle enthält oder der Grundlinientabelle ein Eintrag für die gewünschte Grundlinie fehlt, kann der Browser deren Position anhand von Heuristiken bestimmen.

> [!NOTE]
> Als Präsentationsattribut hat `dominant-baseline` auch eine entsprechende CSS-Eigenschaft: {{cssxref("dominant-baseline")}}. Wenn beide angegeben sind, hat die CSS-Eigenschaft Vorrang.

Sie können dieses Attribut mit den folgenden SVG-Elementen verwenden:

- {{SVGElement("text")}}
- {{SVGElement("textPath")}}
- {{SVGElement("tspan")}}

## Beispiel

```css hidden
html,
body,
svg {
  height: 100%;
}

text {
  font:
    bold 14px "Helvetica",
    "Verdana",
    "Arial",
    sans-serif;
}
```

```html
<svg viewBox="0 0 200 120" xmlns="http://www.w3.org/2000/svg">
  <path d="M20,20 L180,20 M20,50 L180,50 M20,80 L180,80" stroke="grey" />

  <text dominant-baseline="auto" x="30" y="20">Auto</text>
  <text dominant-baseline="middle" x="30" y="50">Middle</text>
  <text dominant-baseline="hanging" x="30" y="80">Hanging</text>
</svg>
```

{{EmbedLiveSample("Example", "200", "120")}}

## Verwendungshinweise

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">Wert</th>
      <td>
        <code>auto</code>
        <a href="/de/docs/Web/CSS/Guides/Values_and_units/Value_definition_syntax#single_bar">|</a>
        <code>text-bottom</code> | <code>alphabetic</code> |
        <code>ideographic</code> | <code>middle</code> | <code>central</code> |
        <code>mathematical</code> | <code>hanging</code> | <code>text-top</code>
      </td>
    </tr>
    <tr>
      <th scope="row">Standardwert</th>
      <td><code>auto</code></td>
    </tr>
    <tr>
      <th scope="row">Animierbar</th>
      <td>diskret</td>
    </tr>
  </tbody>
</table>

- `auto`
  - : Wenn diese Eigenschaft auf einem {{SVGElement("text")}}-Element vorkommt, hängt der berechnete Wert vom Wert des Attributs {{SVGAttr("writing-mode")}} ab.

    Wenn {{SVGAttr("writing-mode")}} horizontal ist, hat die dominant-baseline-Komponente den Wert `alphabetic`. Wenn {{SVGAttr("writing-mode")}} dagegen vertikal ist, hat sie den Wert `central`.

    Wenn diese Eigenschaft auf einem {{SVGElement("tspan")}}- oder {{SVGElement("textPath")}}-Element vorkommt, bleiben die dominant-baseline-Komponente und die Grundlinientabelle dieselben wie beim übergeordneten Textinhaltselement.

    Wenn der berechnete Wert von {{SVGAttr("baseline-shift")}} die Grundlinie tatsächlich verschiebt, wird die Schriftgröße der Grundlinientabelle auf den Wert des Attributs {{SVGAttr("font-size")}} des Elements gesetzt, auf dem das Attribut `dominant-baseline` vorkommt. Andernfalls bleibt die Schriftgröße der Grundlinientabelle dieselbe wie die des Elements.

    Wenn kein übergeordnetes Textinhaltselement vorhanden ist, wird der Wert der skalierten Grundlinientabelle wie oben für {{SVGElement("text")}}-Elemente gebildet.

- `use-script` {{deprecated_inline}}
  - : Die dominant-baseline-Komponente und die Grundlinientabelle werden anhand des vorherrschenden Schriftsystems des Zeicheninhalts festgelegt. {{SVGAttr("writing-mode")}} wird unabhängig davon, ob der Wert horizontal oder vertikal ist, verwendet, um den passenden Satz von Grundlinientabellen auszuwählen. Anhand der dominanten Grundlinie wird dann die zu dieser Grundlinie gehörende Grundlinientabelle ausgewählt. Die Schriftgröße der Grundlinientabelle wird auf den Wert des Attributs {{SVGAttr("font-size")}} des Elements gesetzt, auf dem das Attribut `dominant-baseline` vorkommt.
- `no-change` {{deprecated_inline}}
  - : Die dominante Grundlinie, die Grundlinientabelle und deren Schriftgröße bleiben dieselben wie beim übergeordneten Textinhaltselement.
- `reset-size` {{deprecated_inline}}
  - : Die dominante Grundlinie und die Grundlinientabelle bleiben unverändert, aber die Schriftgröße der Grundlinientabelle wird auf den Wert des Attributs {{SVGAttr("font-size")}} dieses Elements geändert. Dadurch wird die Grundlinientabelle für die aktuelle {{SVGAttr("font-size")}} neu skaliert.
- `ideographic`
  - : Der Grundlinienbezeichner für die dominante Grundlinie wird auf `ideographic` gesetzt. Die abgeleitete Grundlinientabelle wird anhand der `ideographic`-Grundlinientabelle der Schriftart erstellt, und ihre Schriftgröße wird auf den Wert des Attributs {{SVGAttr("font-size")}} dieses Elements geändert.
- `alphabetic`
  - : Der Grundlinienbezeichner für die dominante Grundlinie wird auf `alphabetic` gesetzt. Die abgeleitete Grundlinientabelle wird anhand der `alphabetic`-Grundlinientabelle der Schriftart erstellt, und ihre Schriftgröße wird auf den Wert des Attributs {{SVGAttr("font-size")}} dieses Elements geändert.
- `hanging`
  - : Der Grundlinienbezeichner für die dominante Grundlinie wird auf `hanging` gesetzt. Die abgeleitete Grundlinientabelle wird anhand der `hanging`-Grundlinientabelle der Schriftart erstellt, und ihre Schriftgröße wird auf den Wert des Attributs {{SVGAttr("font-size")}} dieses Elements geändert.
- `mathematical`
  - : Der Grundlinienbezeichner für die dominante Grundlinie wird auf `mathematical` gesetzt. Die abgeleitete Grundlinientabelle wird anhand der `mathematical`-Grundlinientabelle der Schriftart erstellt, und ihre Schriftgröße wird auf den Wert des Attributs {{SVGAttr("font-size")}} dieses Elements geändert.
- `central`
  - : Der Grundlinienbezeichner für die dominante Grundlinie wird auf `central` gesetzt. Die abgeleitete Grundlinientabelle wird aus den definierten Grundlinien einer Grundlinientabelle der Schriftart erstellt. Diese Grundlinientabelle wird anhand der folgenden Prioritätsreihenfolge der Grundlinientabellennamen ausgewählt: `ideographic`, `alphabetic`, `hanging`, `mathematical`. Die Schriftgröße der Grundlinientabelle wird auf den Wert des Attributs {{SVGAttr("font-size")}} dieses Elements geändert.
- `middle`
  - : Der Grundlinienbezeichner für die dominante Grundlinie wird auf `middle` gesetzt. Die abgeleitete Grundlinientabelle wird aus den definierten Grundlinien einer Grundlinientabelle der Schriftart erstellt. Diese Grundlinientabelle wird anhand der folgenden Prioritätsreihenfolge der Grundlinientabellennamen ausgewählt: `alphabetic`, `ideographic`, `hanging`, `mathematical`. Die Schriftgröße der Grundlinientabelle wird auf den Wert des Attributs {{SVGAttr("font-size")}} dieses Elements geändert.
- `text-after-edge`
  - : Der Grundlinienbezeichner für die dominante Grundlinie wird auf `text-after-edge` gesetzt. Die abgeleitete Grundlinientabelle wird aus den definierten Grundlinien einer Grundlinientabelle der Schriftart erstellt. Welche Grundlinientabelle der Schriftart verwendet wird, hängt vom Browser ab. Die Schriftgröße der Grundlinientabelle wird auf den Wert des Attributs {{SVGAttr("font-size")}} dieses Elements geändert.
- `text-before-edge`
  - : Der Grundlinienbezeichner für die dominante Grundlinie wird auf `text-before-edge` gesetzt. Die abgeleitete Grundlinientabelle wird aus den definierten Grundlinien einer Grundlinientabelle der Schriftart erstellt. Welche Grundlinientabelle der Schriftart verwendet wird, hängt vom Browser ab. Die Schriftgröße der Grundlinientabelle wird auf den Wert des Attributs {{SVGAttr("font-size")}} dieses Elements geändert.
- `text-top` {{experimental_inline}}
  - : Dieser Wert verwendet die Oberkante des em-Quadrats als Grundlinie.

### SVG

```html
<svg
  width="400"
  height="300"
  viewBox="0 0 300 300"
  xmlns="http://www.w3.org/2000/svg">
  <!-- Materialization of anchors -->
  <path
    d="M60,20 L60,270
           M30,20 L400,20
           M30,70 L400,70
           M30,120 L400,120
           M30,170 L400,170
           M30,220 L400,220
           M30,270 L400,270"
    stroke="grey" />

  <!-- Anchors in action -->
  <text dominant-baseline="auto" x="70" y="20">auto</text>
  <text dominant-baseline="middle" x="70" y="70">middle</text>
  <text dominant-baseline="hanging" x="70" y="170">hanging</text>
  <text dominant-baseline="mathematical" x="70" y="220">mathematical</text>
  <text dominant-baseline="text-top" x="70" y="270">text-top</text>

  <!-- Materialization of anchors -->
  <circle cx="60" cy="20" r="3" fill="red" />
  <circle cx="60" cy="70" r="3" fill="red" />
  <circle cx="60" cy="120" r="3" fill="red" />
  <circle cx="60" cy="170" r="3" fill="red" />
  <circle cx="60" cy="220" r="3" fill="red" />
  <circle cx="60" cy="270" r="3" fill="red" />

  <style>
    <![CDATA[
      text {
        font: bold 30px Verdana, Helvetica, Arial, sans-serif;
      }
      ]]>
  </style>
</svg>
```

### Ergebnis

{{EmbedLiveSample("Usage_notes", "300", "330")}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- CSS-Eigenschaft {{cssxref('dominant-baseline')}}
