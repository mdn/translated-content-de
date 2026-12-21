---
title: "FileSystemFileHandle: Methode getFile()"
short-title: getFile()
slug: Web/API/FileSystemFileHandle/getFile
l10n:
  sourceCommit: 20b0dee5f959d875c900d4508d93fd6e62b8be37
---

{{securecontext_header}}{{APIRef("File System API")}}{{AvailableInWorkers}}

Die Methode **`getFile()`** des Interfaces [`FileSystemFileHandle`](/de/docs/Web/API/FileSystemFileHandle) gibt ein {{jsxref('Promise')}} zurück, das mit einem [`File`](/de/docs/Web/API/File)-Objekt erfüllt wird. Dieses Objekt repräsentiert den Zustand der Datei auf dem Datenträger, auf die das Handle verweist.

Wenn sich die Datei auf dem Datenträger nach dem Aufruf dieser Methode ändert oder entfernt wird, kann das zurückgegebene [`File`](/de/docs/Web/API/File)-Objekt wahrscheinlich nicht mehr gelesen werden.

## Syntax

```js-nolint
getFile()
```

### Parameter

Keine.

### Rückgabewert

Ein {{jsxref('Promise')}}, das mit einem [`File`](/de/docs/Web/API/File)-Objekt erfüllt wird.

### Ausnahmen

- `NotAllowedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn [`PermissionStatus.state`](/de/docs/Web/API/PermissionStatus/state) im Modus `read` nicht `granted` ist.
- `NotFoundError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Wird ausgelöst, wenn der aktuelle Eintrag nicht gefunden wird.

## Beispiele

Die folgende asynchrone Funktion zeigt eine Dateiauswahl an und verwendet nach der Auswahl einer Datei die Methode `getFile()`, um das [`File`](/de/docs/Web/API/File)-Objekt abzurufen.

```js
async function getTheFile() {
  const pickerOpts = {
    types: [
      {
        description: "Images",
        accept: {
          "image/*": [".png", ".gif", ".jpeg", ".jpg"],
        },
      },
    ],
    excludeAcceptAllOption: true,
    multiple: false,
  };

  // open file picker
  const [fileHandle] = await window.showOpenFilePicker(pickerOpts);
  // get the File object
  const file = await fileHandle.getFile();
  return file;
}
```

Anschließend können Sie den Inhalt der Datei mit Methoden von [`File`](/de/docs/Web/API/File) wie [`arrayBuffer()`](/de/docs/Web/API/Blob/arrayBuffer), [`text()`](/de/docs/Web/API/Blob/text) oder [`stream()`](/de/docs/Web/API/Blob/stream) lesen.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [File System API](/de/docs/Web/API/File_System_API)
- [Die File System Access API: vereinfachter Zugriff auf lokale Dateien](https://developer.chrome.com/docs/capabilities/web-apis/file-system-access)
