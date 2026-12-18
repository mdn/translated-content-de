---
title: CSSStyleDeclaration
slug: Web/API/CSSStyleDeclaration
l10n:
  sourceCommit: 857068b9e557859f7f4351f8714506a1688bca0f
---

{{APIRef("CSSOM")}}

Die Schnittstelle **`CSSStyleDeclaration`** ist die Basisklasse für Objekte, die CSS-Deklarationsblöcke mit unterschiedlichen unterstützten Arten von CSS-Stilinformationen darstellen:

- [`CSSStyleProperties`](/de/docs/Web/API/CSSStyleProperties) — in einem Stylesheet deklarierte CSS-Stile ([`CSSStyleRule.style`](/de/docs/Web/API/CSSStyleRule/style)), Inline-Stile für ein Element wie [`HTMLElement`](/de/docs/Web/API/HTMLElement/style), [`SVGElement`](/de/docs/Web/API/SVGElement/style) und [`MathMLElement`](/de/docs/Web/API/MathMLElement/style) oder der berechnete Stil für ein Element, der von [`Window.getComputedStyle()`](/de/docs/Web/API/Window/getComputedStyle) zurückgegeben wird.
- [`CSSPageDescriptors`](/de/docs/Web/API/CSSPageDescriptors) — Stile für die CSS-{{cssxref("@page")}}-[At-Regel](/de/docs/Web/CSS/Guides/Syntax/At-rules).

Die Schnittstelle stellt Stilinformationen sowie verschiedene stilbezogene Methoden und Eigenschaften bereit.
Beispielsweise bietet sie [`getPropertyValue()`](/de/docs/Web/API/CSSStyleDeclaration/getPropertyValue), um den Wert einer CSS-Eigenschaft mit Bindestrichen im Namen wie `border-top` abzurufen. Wegen der Bindestriche im Namen kann auf eine solche Eigenschaft nicht direkt mit der Punktnotation zugegriffen werden.

> [!NOTE]
> In früheren Versionen der Spezifikation wurde `CSSStyleDeclaration` zur Darstellung aller CSS-Deklarationsblöcke verwendet. Einige Browser und Browserversionen tun dies möglicherweise noch immer (siehe die Browser-Kompatibilitätstabellen für die oben genannten APIs).
> Im Allgemeinen funktioniert derselbe Website-Code sowohl in alten als auch in neuen Versionen. Einige Eigenschaften, die von einer `CSSStyleDeclaration` zurückgegeben werden, sind in einem bestimmten Kontext jedoch möglicherweise nicht relevant.

## Attribute

- [`CSSStyleDeclaration.cssText`](/de/docs/Web/API/CSSStyleDeclaration/cssText)
  - : Textdarstellung des Deklarationsblocks, sofern dieser über [`HTMLElement.style`](/de/docs/Web/API/HTMLElement/style) bereitgestellt wird.
    Das Setzen dieses Attributs ändert den Inline-Stil.
    Wenn Sie eine Textdarstellung eines berechneten Deklarationsblocks benötigen, können Sie diese mit `JSON.stringify()` erhalten.
- [`CSSStyleDeclaration.length`](/de/docs/Web/API/CSSStyleDeclaration/length) {{ReadOnlyInline}}
  - : Die Anzahl der Eigenschaften.
    Siehe die Methode [`item()`](/de/docs/Web/API/CSSStyleDeclaration/item) weiter unten.
- [`CSSStyleDeclaration.parentRule`](/de/docs/Web/API/CSSStyleDeclaration/parentRule) {{ReadOnlyInline}}
  - : Die übergeordnete [`CSSRule`](/de/docs/Web/API/CSSRule).

### CSS-Eigenschaften

- [`CSSStyleDeclaration.cssFloat`](/de/docs/Web/API/CSSStyleDeclaration/cssFloat) {{deprecated_inline}}
  - : Spezieller Alias für die CSS-Eigenschaft {{CSSxRef("float")}}.
- Benannte Eigenschaften von `CSSStyleDeclaration`
  - : Attribute mit Bindestrichen und in Camel-Case-Schreibweise für alle unterstützten CSS-Eigenschaften.

## Instanzmethoden

- [`CSSStyleDeclaration.getPropertyPriority()`](/de/docs/Web/API/CSSStyleDeclaration/getPropertyPriority)
  - : Gibt die optionale Priorität „important“ zurück.
- [`CSSStyleDeclaration.getPropertyValue()`](/de/docs/Web/API/CSSStyleDeclaration/getPropertyValue)
  - : Gibt den Wert einer Eigenschaft anhand ihres Namens zurück.
- [`CSSStyleDeclaration.item()`](/de/docs/Web/API/CSSStyleDeclaration/item)
  - : Gibt den Namen einer CSS-Eigenschaft anhand ihres Index zurück oder eine leere Zeichenfolge, wenn der Index außerhalb des gültigen Bereichs liegt.
- [`CSSStyleDeclaration.removeProperty()`](/de/docs/Web/API/CSSStyleDeclaration/removeProperty)
  - : Entfernt eine Eigenschaft aus dem CSS-Deklarationsblock.
- [`CSSStyleDeclaration.setProperty()`](/de/docs/Web/API/CSSStyleDeclaration/setProperty)
  - : Ändert eine vorhandene CSS-Eigenschaft oder erstellt eine neue CSS-Eigenschaft im Deklarationsblock.
- [`CSSStyleDeclaration.getPropertyCSSValue()`](/de/docs/Web/API/CSSStyleDeclaration/getPropertyCSSValue) {{deprecated_inline}} {{non-standard_inline}}
  - : **Nur über getComputedStyle in Firefox unterstützt.** Gibt den Wert der Eigenschaft als [`CSSPrimitiveValue`](/de/docs/Web/API/CSSPrimitiveValue) zurück oder `null` für [Kurzschreibweise-Eigenschaften](/de/docs/Web/CSS/Guides/Cascade/Shorthand_properties).

## Beispiel

```js
const styleObj = document.styleSheets[0].cssRules[0].style;
console.log(styleObj.cssText);

for (let i = styleObj.length; i--;) {
  const nameString = styleObj[i];
  styleObj.removeProperty(nameString);
}

console.log(styleObj.cssText);
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
