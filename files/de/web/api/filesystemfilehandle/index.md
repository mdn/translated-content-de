---
title: FileSystemFileHandle
slug: Web/API/FileSystemFileHandle
l10n:
  sourceCommit: 20b0dee5f959d875c900d4508d93fd6e62b8be37
---

{{securecontext_header}}{{APIRef("File System API")}}{{AvailableInWorkers}}

Die **`FileSystemFileHandle`**-Schnittstelle der [File System API](/de/docs/Web/API/File_System_API) repräsentiert ein Handle für einen Dateisystemeintrag. Der Zugriff auf die Schnittstelle erfolgt über die Methode [`window.showOpenFilePicker()`](/de/docs/Web/API/Window/showOpenFilePicker).

Beachten Sie, dass Lese- und Schreibvorgänge von Dateizugriffsberechtigungen abhängen. Diese bleiben nach dem Neuladen einer Seite nicht erhalten, wenn keine weiteren Tabs für denselben Ursprung geöffnet sind. Mit der Methode [`queryPermission`](/de/docs/Web/API/FileSystemHandle/queryPermission) der Schnittstelle [`FileSystemHandle`](/de/docs/Web/API/FileSystemHandle) können Sie den Berechtigungsstatus prüfen, bevor Sie auf eine Datei zugreifen.

{{InheritanceDiagram}}

## Instanzeigenschaften

_Erbt Eigenschaften von der übergeordneten Schnittstelle [`FileSystemHandle`](/de/docs/Web/API/FileSystemHandle)._

## Instanzmethoden

_Erbt Methoden von der übergeordneten Schnittstelle [`FileSystemHandle`](/de/docs/Web/API/FileSystemHandle)._

- [`getFile()`](/de/docs/Web/API/FileSystemFileHandle/getFile)
  - : Gibt ein {{jsxref('Promise')}} zurück, das zu einem [`File`](/de/docs/Web/API/File)-Objekt aufgelöst wird, welches den Zustand des durch das Handle repräsentierten Eintrags auf dem Datenträger abbildet.
- [`createSyncAccessHandle()`](/de/docs/Web/API/FileSystemFileHandle/createSyncAccessHandle)
  - : Gibt ein {{jsxref('Promise')}} zurück, das zu einem [`FileSystemSyncAccessHandle`](/de/docs/Web/API/FileSystemSyncAccessHandle)-Objekt aufgelöst wird, mit dem eine Datei synchron gelesen und beschrieben werden kann. Die synchrone Ausführung bietet Leistungsvorteile, die Methode kann jedoch nur innerhalb dedizierter [Web Worker](/de/docs/Web/API/Web_Workers_API) verwendet werden.
- [`createWritable()`](/de/docs/Web/API/FileSystemFileHandle/createWritable)
  - : Gibt ein {{jsxref('Promise')}} zurück, das zu einem neu erstellten [`FileSystemWritableFileStream`](/de/docs/Web/API/FileSystemWritableFileStream)-Objekt aufgelöst wird, mit dem eine Datei beschrieben werden kann.

## Beispiele

### Eine Datei lesen

Die folgende asynchrone Funktion zeigt einen Dateiauswahldialog an. Nachdem eine Datei ausgewählt wurde, ruft sie mit der Methode `getFile()` das [`File`](/de/docs/Web/API/File)-Objekt ab.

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

Anschließend können Sie den Dateiinhalt mit Methoden von [`File`](/de/docs/Web/API/File) wie [`arrayBuffer()`](/de/docs/Web/API/Blob/arrayBuffer), [`text()`](/de/docs/Web/API/Blob/text) oder [`stream()`](/de/docs/Web/API/Blob/stream) lesen.

### Eine Datei schreiben

Die folgende asynchrone Funktion schreibt den übergebenen Inhalt über das Datei-Handle in die Datei und damit auf den Datenträger.

```js
async function writeFile(fileHandle, contents) {
  // Create a FileSystemWritableFileStream to write to.
  const writable = await fileHandle.createWritable();

  // Write the contents of the file to the stream.
  await writable.write(contents);

  // Close the file and write the contents to disk.
  await writable.close();
}
```

### Eine Datei synchron lesen und schreiben

Die folgende asynchrone Event-Handler-Funktion befindet sich in einem Web Worker. Wenn sie eine Nachricht vom Hauptthread empfängt, führt sie folgende Schritte aus:

- Sie erstellt ein Handle für den synchronen Dateizugriff.
- Sie ermittelt die Dateigröße und erstellt einen {{jsxref("ArrayBuffer")}}, der den Dateiinhalt aufnehmen kann.
- Sie liest den Dateiinhalt in den Puffer.
- Sie kodiert die Nachricht und schreibt sie an das Ende der Datei.
- Sie speichert die Änderungen auf dem Datenträger und schließt das Zugriffs-Handle.

```js
onmessage = async (e) => {
  // Retrieve message sent to work from main script
  const message = e.data;

  // Get handle to draft file
  const root = await navigator.storage.getDirectory();
  const draftHandle = await root.getFileHandle("draft.txt", { create: true });
  // Get sync access handle
  const accessHandle = await draftHandle.createSyncAccessHandle();

  // Get size of the file.
  const fileSize = accessHandle.getSize();
  // Read file content to a buffer.
  const buffer = new DataView(new ArrayBuffer(fileSize));
  const readBuffer = accessHandle.read(buffer, { at: 0 });

  // Write the message to the end of the file.
  const encoder = new TextEncoder();
  const encodedMessage = encoder.encode(message);
  const writeBuffer = accessHandle.write(encodedMessage, { at: readBuffer });

  // Persist changes to disk.
  accessHandle.flush();

  // Always close FileSystemSyncAccessHandle if done.
  accessHandle.close();
};
```

> [!NOTE]
> In früheren Versionen der Spezifikation waren [`close()`](/de/docs/Web/API/FileSystemSyncAccessHandle/close), [`flush()`](/de/docs/Web/API/FileSystemSyncAccessHandle/flush), [`getSize()`](/de/docs/Web/API/FileSystemSyncAccessHandle/getSize) und [`truncate()`](/de/docs/Web/API/FileSystemSyncAccessHandle/truncate) fälschlicherweise als asynchrone Methoden definiert. Ältere Versionen einiger Browser implementieren sie entsprechend. Alle aktuellen Browser, die diese Methoden unterstützen, implementieren sie jedoch als synchrone Methoden.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [File System API](/de/docs/Web/API/File_System_API)
- [Die File System Access API: vereinfachter Zugriff auf lokale Dateien](https://developer.chrome.com/docs/capabilities/web-apis/file-system-access)
