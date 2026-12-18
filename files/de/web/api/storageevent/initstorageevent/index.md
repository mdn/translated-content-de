---
title: "StorageEvent: Methode initStorageEvent()"
short-title: initStorageEvent()
slug: Web/API/StorageEvent/initStorageEvent
l10n:
  sourceCommit: ff0e04fa1189a516b026ef4856d0e636868543d2
---

{{ApiRef("Web Storage API")}}

Die Methode **`StorageEvent.initStorageEvent()`** wird verwendet, um den Wert eines [`StorageEvent`](/de/docs/Web/API/StorageEvent) zu initialisieren.

## Syntax

```js-nolint
initStorageEvent(type)
initStorageEvent(type, canBubble)
initStorageEvent(type, canBubble, cancelable)
initStorageEvent(type, canBubble, cancelable, key)
initStorageEvent(type, canBubble, cancelable, key, oldValue)
initStorageEvent(type, canBubble, cancelable, key, oldValue, newValue)
initStorageEvent(type, canBubble, cancelable, key, oldValue, newValue, url)
initStorageEvent(type, canBubble, cancelable, key, oldValue, newValue, url, storageArea)
```

### Parameter

- `type`
  - : Der Name des Ereignisses.
- `canBubble` {{optional_inline}}
  - : Ein boolescher Wert, der angibt, ob sich das Ereignis im DOM nach oben ausbreitet.
- `cancelable` {{optional_inline}}
  - : Ein boolescher Wert, der angibt, ob das Ereignis abgebrochen werden kann.
- `key` {{optional_inline}}
  - : Der Schlüssel, dessen Wert sich durch dieses Ereignis ändert.
- `oldValue` {{optional_inline}}
  - : Der bisherige Wert des Schlüssels.
- `newValue` {{optional_inline}}
  - : Der neue Wert des Schlüssels.
- `url` {{optional_inline}}
  - : Die URL des Dokuments, das die Änderung auslöst.
- `storageArea` {{optional_inline}}
  - : Das [`Storage`](/de/docs/Web/API/Storage)-Objekt, das den Speicherbereich repräsentiert, in dem dieses Ereignis aufgetreten ist.

### Rückgabewert

Keiner ({{jsxref("undefined")}}).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Web Storage API](/de/docs/Web/API/Web_Storage_API)
- Der Konstruktor, der anstelle dieser veralteten Methode verwendet werden sollte: [`StorageEvent()`](/de/docs/Web/API/StorageEvent/StorageEvent).
