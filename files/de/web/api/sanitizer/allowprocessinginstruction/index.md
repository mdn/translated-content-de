---
title: "Sanitizer: Methode allowProcessingInstruction()"
short-title: allowProcessingInstruction()
slug: Web/API/Sanitizer/allowProcessingInstruction
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("HTML Sanitizer API")}}{{SeeCompatTable}}

Die Methode **`allowProcessingInstruction()`** der [`Sanitizer`](/de/docs/Web/API/Sanitizer)-Schnittstelle legt fest, dass die angegebene {{Glossary("processing_instruction", "Verarbeitungsanweisung")}} in der Ausgabe zulässig ist, wenn der Sanitizer verwendet wird.

## Syntax

```js-nolint
allowProcessingInstruction(processingInstruction)
```

### Parameter

- `processingInstruction`
  - : Ein String, der das Ziel der zulässigen Verarbeitungsanweisung angibt, oder ein Objekt mit der folgenden Eigenschaft:
    - `target`
      - : Ein String, der das Ziel der Verarbeitungsanweisung enthält.

### Rückgabewert

`true`, wenn die Konfiguration durch den Vorgang so geändert wurde, dass die Verarbeitungsanweisung zulässig ist, und `false`, wenn die Konfiguration nicht geändert wurde (in der Regel, weil die Verarbeitungsanweisung bereits zulässig war, möglicherweise aber auch, weil die Änderung nicht vorgenommen werden konnte).

## Beschreibung

Die Methode `allowProcessingInstruction()` legt fest, dass die angegebene Verarbeitungsanweisung in der Ausgabe zulässig ist, wenn der Sanitizer verwendet wird.

Die Methode kann sowohl mit einer [Allow-Konfiguration](/de/docs/Web/API/HTML_Sanitizer_API#allow_configurations) als auch mit einer [Remove-Konfiguration](/de/docs/Web/API/HTML_Sanitizer_API#remove_configurations) verwendet werden.
Bei einer Allow-Konfiguration wird die angegebene Verarbeitungsanweisung zum Array `processingInstructions` hinzugefügt.
Bei einer Remove-Konfiguration wird die Verarbeitungsanweisung aus dem Array `processingInstructions` entfernt (sofern sie darin enthalten ist).

Der folgende Code erstellt beispielsweise einen Allow-`Sanitizer`, der `<?start>`-Verarbeitungsanweisungen zulässt, und ruft anschließend `allowProcessingInstruction()` auf, um zusätzlich `<?end>`-Verarbeitungsanweisungen zuzulassen.

```js
const sanitizer = new Sanitizer({ processingInstructions: ["start"] });
sanitizer.allowElement("end");
```

## Beispiele

### Verarbeitungsanweisungen zulassen

Dieses Beispiel zeigt, wie `allowProcessingInstruction()` verwendet wird, um der [`processingInstructions`-Konfiguration](/de/docs/Web/API/SanitizerConfig#processinginstructions) des Sanitizers Ziele von Verarbeitungsanweisungen hinzuzufügen (der Liste der zulässigen Verarbeitungsanweisungen).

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
