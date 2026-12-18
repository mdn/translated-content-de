---
title: "WebGL2RenderingContext: clearBuffer[fiuv]()-Methode"
short-title: clearBuffer[fiuv]()
slug: Web/API/WebGL2RenderingContext/clearBuffer
l10n:
  sourceCommit: ff0e04fa1189a516b026ef4856d0e636868543d2
---

{{APIRef("WebGL")}}{{AvailableInWorkers}}

Die Methoden **`WebGL2RenderingContext.clearBuffer[fiuv]()`** der [WebGL-2-API](/de/docs/Web/API/WebGL_API) löschen Buffer im aktuell gebundenen Framebuffer.

## Syntax

```js-nolint
clearBufferfv(buffer, drawbuffer, values)
clearBufferfv(buffer, drawbuffer, values, srcOffset)

clearBufferiv(buffer, drawbuffer, values)
clearBufferiv(buffer, drawbuffer, values, srcOffset)

clearBufferuiv(buffer, drawbuffer, values)
clearBufferuiv(buffer, drawbuffer, values, srcOffset)

clearBufferfi(buffer, drawbuffer, depth, stencil)
```

### Parameter

- `buffer`
  - : Ein [`GLenum`](/de/docs/Web/API/WebGL_API/Types), das den zu löschenden Buffer angibt. Mögliche Werte sind:
    - `gl.COLOR`: Farbbuffer.
    - `gl.DEPTH`: Tiefenbuffer.
    - `gl.STENCIL`: Stencil-Buffer.
    - `gl.DEPTH_STENCIL`: Löscht den Tiefen- und den Stencil-Buffer (wird mit `clearBufferfi` verwendet).

- `drawbuffer`
  - : Ein [`GLint`](/de/docs/Web/API/WebGL_API/Types), das den zu löschenden Draw-Buffer angibt.
- `values`
  - : Ein {{jsxref("Array")}} mit Werten vom Typ [`GLint`](/de/docs/Web/API/WebGL_API/Types), [`GLuint`](/de/docs/Web/API/WebGL_API/Types) oder [`GLfloat`](/de/docs/Web/API/WebGL_API/Types) oder ein {{jsxref("Int32Array")}}, {{jsxref("Uint32Array")}} oder {{jsxref("Float32Array")}}, das die Werte angibt, auf die der Buffer gesetzt werden soll.
- `depth`
  - : Ein [`GLfloat`](/de/docs/Web/API/WebGL_API/Types), das den Wert angibt, auf den ein Tiefen-Renderbuffer gesetzt werden soll.
- `stencil`
  - : Ein [`GLint`](/de/docs/Web/API/WebGL_API/Types), das den Wert angibt, auf den der Stencil-Renderbuffer gesetzt werden soll.

### Rückgabewert

Keiner ({{jsxref("undefined")}}).

## Beispiele

```js
gl.clearBufferiv(gl.COLOR, 0, new Int32Array([r, g, b, a]));
gl.clearBufferuiv(gl.COLOR, 0, new Uint32Array([r, g, b, a]));
gl.clearBufferfv(gl.COLOR, 0, new Float32Array([r, g, b, a]));
gl.clearBufferfv(gl.COLOR, 0, [0.0, 0.0, 0.0, 0.0]);
gl.clearBufferfi(gl.DEPTH_STENCIL, 0, 1.0, 0);
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`WebGL2RenderingContext.drawBuffers()`](/de/docs/Web/API/WebGL2RenderingContext/drawBuffers)
