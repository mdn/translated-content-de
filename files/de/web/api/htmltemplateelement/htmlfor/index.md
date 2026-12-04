---
title: "HTMLTemplateElement: Eigenschaft htmlFor"
short-title: content
slug: Web/API/HTMLTemplateElement/htmlFor
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

Die Eigenschaft **`htmlFor`** der Schnittstelle [`HTMLTemplateElement`](/de/docs/Web/API/HTMLTemplateElement) enthält die ID des Processing-Instruction-Markers, der durch den Inhalt des zugehörigen `<template>`-Elements ersetzt werden soll. Sie spiegelt den Wert des Inhaltsattributs [`for`](/de/docs/Web/HTML/Reference/Elements/template#for) wider und wird verwendet, um diesen Wert zu setzen und abzurufen.

## Wert

Ein String mit der ID des Processing-Instruction-Markers, der durch den Inhalt dieses `<template>`-Elements ersetzt werden soll.

## Beschreibung

Das Attribut `for` eines `<template>`-Elements wird für [Out-of-Order-Patching von Templates](/de/docs/Web/HTML/Reference/Elements/template#out-of-order_patching) mithilfe von `<?marker>`- und `<?start>`/`<?end>`-{{Glossary("processing_instruction", "Processing-Instruction-Markern")}} verwendet. Diese Marker werden durch den Inhalt des `<template>`-Elements ersetzt, wenn es geparst und verarbeitet wird.

Die Eigenschaft `htmlFor` ermöglicht den Zugriff auf den Attributwert über JavaScript. `htmlFor` wird anstelle von `for` verwendet, um einen Konflikt mit dem reservierten JavaScript-Wort `for` zu vermeiden ([dies ist inzwischen nicht mehr zwingend erforderlich und könnte sich daher künftig ändern](https://github.com/whatwg/html/issues/9379)).

## Beispiele

### Grundlegende Verwendung

```html
<template for="my-identifier"> Lorem Ipsum... </template>
```

```js
console.log(document.querySelector("template").htmlFor);
// my-identifier
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`HTMLTemplateElement`](/de/docs/Web/API/HTMLTemplateElement)
