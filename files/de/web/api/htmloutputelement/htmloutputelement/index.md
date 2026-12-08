---
title: "HTMLOutputElement: HTMLOutputElement()-Konstruktor"
short-title: HTMLOutputElement()
slug: Web/API/HTMLOutputElement/HTMLOutputElement
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("HTML DOM")}}

Der **`HTMLOutputElement()`**-Konstruktor erstellt ein neues [`HTMLOutputElement`](/de/docs/Web/API/HTMLOutputElement)-Objekt.

> [!NOTE]
> Derzeit implementiert nur Safari diesen Konstruktor. Für eine breitere Kompatibilität wird daher empfohlen, [`Document.createElement()`](/de/docs/Web/API/Document/createElement) zu verwenden – siehe das [Beispiel unten](#ein_output-element_programmatisch_erstellen).

## Syntax

```js-nolint
new HTMLOutputElement()
```

### Parameter

Keine.

### Rückgabewert

Ein neues [`HTMLOutputElement`](/de/docs/Web/API/HTMLOutputElement)-Objekt.

### Ausnahmen

- {{jsxref("TypeError")}}
  - : Wird in Browsern, die diesen Konstruktor nicht unterstützen, mit der Meldung `"Illegal constructor"` ausgelöst.

## Beispiele

### Ein output-Element programmatisch erstellen

> [!NOTE]
> In der Praxis würden Sie {{htmlelement("output")}}-Elemente normalerweise mit [`Document.createElement()`](/de/docs/Web/API/Document/createElement) statt mit diesem Konstruktor erstellen, da `createElement()` von allen Browsern unterstützt wird.

Dieses Beispiel erstellt mit dem `HTMLOutputElement()`-Konstruktor ein {{htmlelement("output")}}-Element und fügt es in ein Formular ein, das zwei Zahlen addiert.

```html
<form id="my-form">
  <label>
    Number one
    <input type="number" id="a" value="5" />
  </label>
  +
  <label>
    Number two
    <input type="number" id="b" value="3" />
  </label>
  =
  <span id="output-container"></span>
</form>
<p id="warning" hidden>
  ⚠️ Your browser does not support the
  <code>HTMLOutputElement()</code> constructor.
</p>
```

```css hidden
body {
  font-family: system-ui;
}

input {
  width: 3rem;
  font-size: inherit;
}

p {
  padding: 0.25rem;
  background-color: #fff2cc;
}
```

```js
try {
  new HTMLOutputElement();
} catch {
  document.getElementById("warning").hidden = false;
}

const output = new HTMLOutputElement();
output.id = "result";
output.setAttribute("for", "a b");
document.getElementById("output-container").appendChild(output);

function updateResult() {
  const a = document.getElementById("a");
  const b = document.getElementById("b");
  output.value = a.valueAsNumber + b.valueAsNumber;
}

document.getElementById("my-form").addEventListener("input", updateResult);
updateResult();
```

{{EmbedLiveSample("creating_an_output_element_programmatically", "", "150")}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`HTMLOutputElement`](/de/docs/Web/API/HTMLOutputElement)
- {{HTMLElement("output")}}
- [`Document.createElement()`](/de/docs/Web/API/Document/createElement)
