---
title: "SourceBuffer: mode-Eigenschaft"
short-title: mode
slug: Web/API/SourceBuffer/mode
l10n:
  sourceCommit: b2fffe0449f6163d7fdb1d66e0169eab93b9c5f3
---

{{APIRef("Media Source Extensions")}}{{AvailableInWorkers("window_and_dedicated")}}

Die **`mode`**-Eigenschaft der [`SourceBuffer`](/de/docs/Web/API/SourceBuffer)-Schnittstelle steuert, ob Mediensegmente in beliebiger Reihenfolge oder nur in einer festen Abfolge an den `SourceBuffer` angehängt werden können.

Die beiden möglichen Werte sind:

- `segments`: Die Zeitstempel der Mediensegmente bestimmen die Reihenfolge, in der die Segmente abgespielt werden.
  Die Segmente können in beliebiger Reihenfolge an den `SourceBuffer` angehängt werden.
- `sequence`: Die Reihenfolge, in der die Segmente an den `SourceBuffer` angehängt werden, bestimmt ihre Abspielreihenfolge.
  Für die Segmente werden automatisch Zeitstempel erzeugt, die dieser Reihenfolge entsprechen.

Der Wert von `mode` wird zunächst beim Erstellen des `SourceBuffer` mit [`MediaSource.addSourceBuffer()`](/de/docs/Web/API/MediaSource/addSourceBuffer) festgelegt.
Er hängt vom [Byte-Stream-Format](/de/docs/Web/API/Media_Source_Extensions_API#byte_stream_formats) des Mediums ab: Bei Formaten, für die der Browser die Zeitstempel erzeugt (`audio/mpeg` und `audio/aac`), ist er `sequence`, bei allen anderen Formaten `segments`.

Bei Formaten, für die der Browser die Zeitstempel erzeugt, kann der Wert nicht in `segments` geändert werden.
Sie können den Wert jedoch von `segments` in `sequence` ändern.
Segmente, die nach dieser Änderung angehängt werden, werden in der Reihenfolge ihres Anhängens abgespielt. Neue Zeitstempel werden erzeugt, die diese Reihenfolge widerspiegeln.

Diese Eigenschaft kann nicht geändert werden, während der `SourceBuffer` einen Aufruf von [`appendBuffer()`](/de/docs/Web/API/SourceBuffer/appendBuffer) oder [`remove()`](/de/docs/Web/API/SourceBuffer/remove) verarbeitet.

## Wert

Ein String.

### Ausnahmen

Beim Festlegen eines neuen Werts für diese Eigenschaft können die folgenden Ausnahmen ausgelöst werden:

- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn das [`SourceBuffer`](/de/docs/Web/API/SourceBuffer)-Objekt gerade aktualisiert wird (d.h. seine Eigenschaft [`SourceBuffer.updating`](/de/docs/Web/API/SourceBuffer/updating) derzeit `true` ist), das zuletzt an diesen `SourceBuffer` angehängte Mediensegment unvollständig ist oder dieser `SourceBuffer` aus der [`MediaSource`](/de/docs/Web/API/MediaSource) entfernt wurde.
- {{jsxref("TypeError")}}
  - : Wird ausgelöst, wenn versucht wird, den Wert für ein [Byte-Stream-Format](/de/docs/Web/API/Media_Source_Extensions_API#byte_stream_formats), bei dem der Browser die Zeitstempel erzeugt, auf `segments` zu setzen, beispielsweise für `audio/mpeg` oder `audio/aac`.

## Beispiele

Dieser Codeausschnitt setzt den Modus von `sourceBuffer` auf `'sequence'`, falls er derzeit auf `'segments'` gesetzt ist. Dadurch richtet sich die Abspielreihenfolge nach der Reihenfolge, in der die Mediensegmente angehängt werden.

```js
const curMode = sourceBuffer.mode;
if (curMode === "segments") {
  sourceBuffer.mode = "sequence";
}
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`MediaSource`](/de/docs/Web/API/MediaSource)
- [`SourceBufferList`](/de/docs/Web/API/SourceBufferList)
