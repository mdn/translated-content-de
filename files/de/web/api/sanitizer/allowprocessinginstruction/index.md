---
title: "Sanitizer: Methode allowProcessingInstruction()"
short-title: allowProcessingInstruction()
slug: Web/API/Sanitizer/allowProcessingInstruction
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("HTML Sanitizer API")}}

Die Methode **`allowProcessingInstruction()`** der Schnittstelle [`Sanitizer`](/de/docs/Web/API/Sanitizer) legt fest, dass die angegebene {{Glossary("processing_instruction", "Verarbeitungsanweisung")}} in der Ausgabe zulässig ist, wenn der Sanitizer verwendet wird.

## Syntax

```js-nolint
allowProcessingInstruction(processingInstruction)
```

### Parameter

- `processingInstruction`
  - : Eine Zeichenfolge, die das Ziel der zuzulassenden Verarbeitungsanweisung angibt, oder ein Objekt mit der folgenden Eigenschaft:
    - `target`
      - : Eine Zeichenfolge, die das Ziel der Verarbeitungsanweisung enthält.

### Rückgabewert

`true`, wenn die Konfiguration durch den Aufruf so geändert wurde, dass die Verarbeitungsanweisung zulässig ist, und `false`, wenn die Konfiguration nicht geändert wurde (gewöhnlich, weil die Verarbeitungsanweisung bereits zulässig war, möglicherweise aber auch, weil die Änderung nicht vorgenommen werden konnte).

## Beschreibung

Die Methode `allowProcessingInstruction()` legt fest, dass die angegebene Verarbeitungsanweisung in der Ausgabe zulässig ist, wenn der Sanitizer verwendet wird.

Die Methode kann sowohl mit einer [Zulassungskonfiguration](/de/docs/Web/API/HTML_Sanitizer_API#allow_configurations) als auch mit einer [Entfernungskonfiguration](/de/docs/Web/API/HTML_Sanitizer_API#remove_configurations) verwendet werden.
Bei einer Zulassungskonfiguration wird die angegebene Verarbeitungsanweisung dem Array `processingInstructions` hinzugefügt.
Bei einer Entfernungskonfiguration wird die Verarbeitungsanweisung aus dem Array `processingInstructions` entfernt (sofern sie darin enthalten ist).

Der folgende Code erstellt beispielsweise einen `Sanitizer` mit einer Zulassungskonfiguration, die `<?start>`-Verarbeitungsanweisungen zulässt. Anschließend ruft er `allowProcessingInstruction()` auf, um zusätzlich `<?end>`-Verarbeitungsanweisungen zuzulassen.

```js
const sanitizer = new Sanitizer({ processingInstructions: ["start"] });
sanitizer.allowElement("end");
```

## Beispiele

### Verarbeitungsanweisungen zulassen

Dieses Beispiel zeigt, wie mit `allowProcessingInstruction()` Ziele von Verarbeitungsanweisungen zur [`processingInstructions`-Konfiguration](/de/docs/Web/API/SanitizerConfig#processinginstructions) des Sanitizers hinzugefügt werden (der Liste zulässiger Verarbeitungsanweisungen).

```js
const sanitizer = new Sanitizer({
  processingInstructions: ["start", "end"],
});

console.log(JSON.stringify(sanitizer.get().processingInstructions));
sanitizer.allowProcessingInstruction("marker");
console.log(JSON.stringify(sanitizer.get().processingInstructions));

// Output:
// [{"target":"end"},{"target":"start"}]
// [{"target":"end"},{"target":"marker"},{"target":"start"}]

const untrustedString = '<?start name="placeholder">Loading...<?end><?other>';
const element = document.querySelector("h1");
element.setHTMLUnsafe(untrustedString, { sanitizer });
console.log(document.querySelector("h1").innerHTML);

// Output:
// <?start name="placeholder"?>Loading...<?end ?>
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
