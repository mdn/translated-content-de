---
title: "WebGL2RenderingContext: Methode getUniformBlockIndex()"
short-title: getUniformBlockIndex()
slug: Web/API/WebGL2RenderingContext/getUniformBlockIndex
l10n:
  sourceCommit: ff0e04fa1189a516b026ef4856d0e636868543d2
---

{{APIRef("WebGL")}}{{AvailableInWorkers}}

Die Methode **`WebGL2RenderingContext.getUniformBlockIndex()`** der [WebGL 2 API](/de/docs/Web/API/WebGL_API) ruft den Index eines Uniform Blocks innerhalb eines [`WebGLProgram`](/de/docs/Web/API/WebGLProgram) ab.

## Syntax

```js-nolint
getUniformBlockIndex(program, uniformBlockName)
```

### Parameter

- `program`
  - : Ein [`WebGLProgram`](/de/docs/Web/API/WebGLProgram), das den Uniform Block enthält.
- `uniformBlockName`
  - : Eine Zeichenfolge, die den Namen des Uniform Blocks angibt, dessen Index abgerufen werden soll.

### Rückgabewert

Ein [`GLuint`](/de/docs/Web/API/WebGL_API/Types), der den Index des Uniform Blocks angibt.

## Beispiele

```js
// Assuming a shader with the following declaration:
// uniform UBOData {
//   mat4 foo;
// } instanceName;

// use the block name, not the instance name:
const blockIndex = gl.getUniformBlockIndex(program, "UBOData");
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`WebGL2RenderingContext.getUniformIndices()`](/de/docs/Web/API/WebGL2RenderingContext/getUniformIndices)
