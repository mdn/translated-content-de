---
title: "Sanitizer: Methode removeProcessingInstruction()"
short-title: removeProcessingInstruction()
slug: Web/API/Sanitizer/removeProcessingInstruction
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("HTML Sanitizer API")}}{{SeeCompatTable}}

Die Methode **`removeProcessingInstruction()`** der Schnittstelle [`Sanitizer`](/de/docs/Web/API/Sanitizer) entfernt eine zuvor erlaubte {{Glossary("processing_instruction", "Verarbeitungsanweisung")}} aus einer Sanitizer-Konfiguration.

## Syntax

```js-nolint
removeProcessingInstruction(processingInstruction)
```

### Parameter

- `processingInstruction`
  - : Ein String, der das Ziel der zu entfernenden Verarbeitungsanweisung angibt, oder ein Objekt mit der folgenden Eigenschaft:
    - `target`
      - : Ein String, der das Ziel der Verarbeitungsanweisung enthält.

### Rückgabewert

`true`, wenn der Vorgang die Konfiguration so geändert hat, dass die Verarbeitungsanweisung nicht mehr erlaubt ist, und `false`, wenn sie bereits nicht erlaubt war.

Beachten Sie, dass `false` zurückgegeben werden kann, wenn die interne Konfiguration:

- ein [`processingInstructions`](/de/docs/Web/API/SanitizerConfig#processingInstructions)-Array definiert und die Verarbeitungsanweisung darin bereits nicht enthalten ist (sie muss daher nicht entfernt werden)
- stattdessen ein [`removeElements`](/de/docs/Web/API/SanitizerConfig#removeelements)-Array definiert und die angegebene Verarbeitungsanweisung darin bereits vorhanden ist (und daher bereits herausgefiltert wird)

## Beispiele

### Verarbeitungsanweisungen entfernen

Dieses Beispiel zeigt, wie `removeProcessingInstruction()` verwendet wird, um eine Verarbeitungsanweisung aus der [`processingInstructions`-Konfiguration](/de/docs/Web/API/SanitizerConfig#processinginstructions) des Sanitizers zu entfernen (der Liste der erlaubten Verarbeitungsanweisungen).

```js
const sanitizer = new Sanitizer({
  processingInstructions: ["start", "end", "marker"],
});

console.log(JSON.stringify(sanitizer.get().processingInstructions));
sanitizer.removeProcessingInstruction("marker");
console.log(JSON.stringify(sanitizer.get().processingInstructions));

// Output:
// [{"target":"end"},{"target":"marker"},{"target":"start"}]
// [{"target":"end"},{"target":"start"}]

const untrustedString =
  '<?start name="placeholder">Loading...<?end><?marker name="placeholder2">';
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
