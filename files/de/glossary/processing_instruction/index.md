---
title: Verarbeitungsanweisung
slug: Glossary/Processing_instruction
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

Eine **Verarbeitungsanweisung** erweitert ein {{Glossary("HTML", "HTML")}}- oder {{Glossary("XML", "XML")}}-{{Glossary("element", "Element")}} um eine Anweisung für eine bestimmte Anwendung. Anwendungen, die die Anweisung nicht erkennen, können sie ignorieren.

Verarbeitungsanweisungen beginnen mit `<?` und enden mit `?>` (nur in HTML können sie auch lediglich mit `>` enden). Sie enthalten ein `target` (oder einen Namen) und können dazwischen ein oder mehrere Attribute enthalten. In Browsern, die sie nicht unterstützen, werden Verarbeitungsanweisungen als Kommentare interpretiert und im DOM-Baum als [`Comment`](/de/docs/Web/API/Comment)-Objekte dargestellt.

## XML-Beispiel

In XML können Sie ein Stylesheet einbinden, das festlegt, wie das XML dargestellt wird:

```xml
<?xml-stylesheet href="styles.css"?>
```

## HTML-Beispiel

In HTML wurden Verarbeitungsanweisungen eingeführt, um [Patching mit `<template for>`](/de/docs/Web/HTML/Reference/Elements/template#out-of-order_patching) zu ermöglichen:

```xml
<body>
  <div>
    <?start name="placeholder">
    Loading...
    <?end>
  </div>
  ...
  <template for="placeholder">
    Lorem Ipsum...
  </template>
  ...
</body>
```

Beachten Sie, dass Verarbeitungsanweisungen keine Verschachtelung erzeugen, da sie flach sind. Das zeigt sich im vorherigen Beispiel daran, dass `Loading...` nicht eingerückt ist.

## Siehe auch

- [`ProcessingInstruction`](/de/docs/Web/API/ProcessingInstruction)
- [`Comment`](/de/docs/Web/API/Comment)
