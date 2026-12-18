---
title: "Touch: Touch()-Konstruktor"
short-title: Touch()
slug: Web/API/Touch/Touch
l10n:
  sourceCommit: ff0e04fa1189a516b026ef4856d0e636868543d2
---

{{APIRef("Touch Events")}}

Der **`Touch()`**-Konstruktor erstellt ein neues [`Touch`](/de/docs/Web/API/Touch)-Objekt.

## Syntax

```js-nolint
new Touch(options)
```

### Parameter

- `options`
  - : Ein Objekt mit den folgenden Feldern:
    - `identifier`
      - : Ein Wert vom Typ `long`, der die Identifikationsnummer des Berührungspunkts angibt.
    - `target`
      - : Ein [`EventTarget`](/de/docs/Web/API/EventTarget)-Objekt, das Element, auf dem der Berührungspunkt lag, als die Berührung der Oberfläche begann.
    - `clientX` {{optional_inline}}
      - : Standardmäßig `0`; ein Wert vom Typ `double`, der die horizontale Position der Berührung im Client-Fenster auf dem Bildschirm des Benutzers ohne Scrollversatz angibt.
    - `clientY` {{optional_inline}}
      - : Standardmäßig `0`; ein Wert vom Typ `double`, der die vertikale Position der Berührung im Client-Fenster auf dem Bildschirm des Benutzers ohne Scrollversatz angibt.
    - `screenX` {{optional_inline}}
      - : Standardmäßig `0`; ein Wert vom Typ `double`, der die horizontale Position der Berührung auf dem Bildschirm des Benutzers angibt.
    - `screenY` {{optional_inline}}
      - : Standardmäßig `0`; ein Wert vom Typ `double`, der die vertikale Position der Berührung auf dem Bildschirm des Benutzers angibt.
    - `pageX` {{optional_inline}}
      - : Standardmäßig `0`; ein Wert vom Typ `double`, der die horizontale Position der Berührung im Client-Fenster auf dem Bildschirm des Benutzers einschließlich des Scrollversatzes angibt.
    - `pageY` {{optional_inline}}
      - : Standardmäßig `0`; ein Wert vom Typ `double`, der die vertikale Position der Berührung im Client-Fenster auf dem Bildschirm des Benutzers einschließlich des Scrollversatzes angibt.
    - `radiusX` {{optional_inline}}
      - : Standardmäßig `0`; ein Wert vom Typ `float`, der den Radius der Ellipse angibt, die die Berührungsfläche (z. B. Finger oder Eingabestift) entlang der durch `rotationAngle` angegebenen Achse möglichst eng umschließt. Die Angabe erfolgt in CSS-Pixeln mit derselben Skalierung wie `screenX`; `0`, wenn kein Wert bekannt ist. Der Wert darf nicht negativ sein.
    - `radiusY` {{optional_inline}}
      - : Standardmäßig `0`; ein Wert vom Typ `float`, der den Radius der Ellipse angibt, die die Berührungsfläche (z. B. Finger oder Eingabestift) entlang der Achse senkrecht zu der durch `rotationAngle` angegebenen Achse möglichst eng umschließt. Die Angabe erfolgt in CSS-Pixeln mit derselben Skalierung wie `screenY`; `0`, wenn kein Wert bekannt ist. Der Wert darf nicht negativ sein.
    - `rotationAngle` {{optional_inline}}
      - : Standardmäßig `0`; ein Wert vom Typ `float`, der den Winkel (in Grad) angibt, um den die durch `radiusX` und `radiusY` beschriebene Ellipse im Uhrzeigersinn um ihren Mittelpunkt gedreht ist; `0`, wenn kein Wert bekannt ist. Der Wert muss größer oder gleich `0` und kleiner als `90` sein. Wenn die durch `radiusX` und `radiusY` beschriebene Ellipse kreisförmig ist, hat `rotationAngle` keine Auswirkung. Der User Agent kann in diesem Fall `0` oder einen beliebigen anderen Wert im zulässigen Bereich verwenden. Beispielsweise kann der User Agent den Wert von `rotationAngle` aus dem vorherigen Berührungsereignis verwenden, um plötzliche Änderungen zu vermeiden.
    - `force` {{optional_inline}}
      - : Standardmäßig `0`; ein Wert vom Typ `float`, der den relativen Wert des ausgeübten Drucks im Bereich von `0` bis `1` angibt. Dabei steht `0` für keinen Druck und `1` für den höchsten Druck, den das Berührungsgerät erfassen kann; `0`, wenn kein Wert bekannt ist. In Umgebungen, in denen die Druckkraft bekannt ist, können der durch das Attribut `force` dargestellte absolute Druck und die Empfindlichkeit für verschiedene Druckstufen variieren.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`TouchEvent`](/de/docs/Web/API/TouchEvent), die Schnittstelle der Objekte, die dieser Konstruktor erstellt.
