---
title: "DragEvent: DragEvent()-Konstruktor"
short-title: DragEvent()
slug: Web/API/DragEvent/DragEvent
l10n:
  sourceCommit: ff0e04fa1189a516b026ef4856d0e636868543d2
---

{{APIRef("HTML Drag and Drop API")}}

Mit diesem Konstruktor wird ein synthetisches [`DragEvent`](/de/docs/Web/API/DragEvent)-Objekt erstellt.

Obwohl diese Schnittstelle über einen Konstruktor verfügt, lässt sich per Skript kein brauchbares [`DataTransfer`](/de/docs/Web/API/DataTransfer)-Objekt erstellen. [`DataTransfer`](/de/docs/Web/API/DataTransfer)-Objekte unterliegen einem Verarbeitungs- und Sicherheitsmodell, das der Browser während Drag-and-Drop-Vorgängen koordiniert.

Diese Schnittstelle erbt Eigenschaften von [`MouseEvent`](/de/docs/Web/API/MouseEvent) und [`Event`](/de/docs/Web/API/Event).

## Syntax

```js-nolint
new DragEvent(type)
new DragEvent(type, dragEventInit)
```

### Parameter

- `type`
  - : Ein String, der den Namen des Events angibt (siehe [DragEvent-Event-Typen](/de/docs/Web/API/DragEvent#event_types)).

- `dragEventInit` {{optional_inline}}
  - : Ein Objekt mit den folgenden Eigenschaften:
    - `dataTransfer` {{optional_inline}}
      - : Ein [`DataTransfer`](/de/docs/Web/API/DataTransfer). Der Standardwert ist `null`.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
