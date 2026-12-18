---
title: "OverconstrainedError: Konstruktor OverconstrainedError()"
short-title: OverconstrainedError()
slug: Web/API/OverconstrainedError/OverconstrainedError
l10n:
  sourceCommit: ff0e04fa1189a516b026ef4856d0e636868543d2
---

{{APIRef("Media Capture and Streams")}}

Der Konstruktor **`OverconstrainedError()`** erstellt ein neues [`OverconstrainedError`](/de/docs/Web/API/OverconstrainedError)-Objekt. Es zeigt an, dass die gewünschten Fähigkeiten für den aktuellen [`MediaStreamTrack`](/de/docs/Web/API/MediaStreamTrack) derzeit nicht erfüllt werden können.
Wenn dieser Fehler bei einem `MediaStreamTrack` ausgelöst wird, wird der Track stummgeschaltet, bis entweder die aktuellen Constraints erfüllt werden können oder erfüllbare Constraints angewendet werden.

## Syntax

```js-nolint
new OverconstrainedError(constraint)
new OverconstrainedError(constraint, message)
```

### Parameter

- `constraint`
  - : Der Constraint, der nicht erfüllt wurde.
- `message` {{optional_inline}}
  - : Text für die `message`-Eigenschaft des Fehlers. Der Standardwert ist eine leere Zeichenfolge.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
