---
title: File System API
slug: Web/API/File_System_API
l10n:
  sourceCommit: 20b0dee5f959d875c900d4508d93fd6e62b8be37
---

{{securecontext_header}}{{DefaultAPISidebar("File System API")}}{{AvailableInWorkers}}

Die **File System API** ermöglicht das Lesen, Schreiben und Verwalten von Dateien. Erweiterungen durch die [**File System Access API**](https://wicg.github.io/file-system-access/) ermöglichen den Zugriff auf Dateien im Dateisystem des Geräts.

Unter [Beziehung zu anderen dateibezogenen APIs](/de/docs/Web/API/File_API#relationship_to_other_file-related_apis) finden Sie einen Vergleich dieser API mit der [File and Directory Entries API](/de/docs/Web/API/File_and_Directory_Entries_API) und der [File API](/de/docs/Web/API/File_API).

## Konzepte und Verwendung

Diese API ermöglicht die Arbeit mit Dateien auf dem lokalen Gerät eines Benutzers oder in einem für ihn zugänglichen Netzwerkdateisystem. Zu ihren Kernfunktionen gehören das Lesen, Schreiben und Speichern von Dateien sowie der Zugriff auf die Verzeichnisstruktur.

Die Interaktion mit Dateien und Verzeichnissen erfolgt überwiegend über Handles. Die übergeordnete Klasse [`FileSystemHandle`](/de/docs/Web/API/FileSystemHandle) bildet die Grundlage für zwei abgeleitete Klassen: [`FileSystemFileHandle`](/de/docs/Web/API/FileSystemFileHandle) für Dateien und [`FileSystemDirectoryHandle`](/de/docs/Web/API/FileSystemDirectoryHandle) für Verzeichnisse.

Ein Handle repräsentiert eine Datei oder ein Verzeichnis auf dem System des Benutzers. Um erstmals Zugriff darauf zu erhalten, können Sie mit Methoden wie [`window.showOpenFilePicker()`](/de/docs/Web/API/Window/showOpenFilePicker) und [`window.showDirectoryPicker()`](/de/docs/Web/API/Window/showDirectoryPicker) einen Datei- oder Verzeichnisauswahldialog anzeigen. Der Benutzer wählt darin eine Datei oder ein Verzeichnis aus. Bei erfolgreicher Auswahl wird ein Handle zurückgegeben.

Sie können auch auf folgenden Wegen Zugriff auf Datei-Handles erhalten:

- Über die Methode [`DataTransferItem.getAsFileSystemHandle()`](/de/docs/Web/API/DataTransferItem/getAsFileSystemHandle) der [HTML Drag and Drop API](/de/docs/Web/API/HTML_Drag_and_Drop_API).
- Über die [File Handling API](https://developer.chrome.com/docs/capabilities/web-apis/file-handling).

Jeder Handle bietet eigene Funktionen; welche zur Verfügung stehen, hängt vom verwendeten Handle ab (Einzelheiten finden Sie unter [Schnittstellen](#schnittstellen)). Anschließend können Sie auf Dateidaten oder auf Informationen über das ausgewählte Verzeichnis einschließlich seiner untergeordneten Einträge zugreifen. Diese API eröffnet Möglichkeiten, die dem Web bislang fehlten. Bei ihrer Entwicklung hatte die Sicherheit jedoch höchste Priorität: Der Zugriff auf Datei- und Verzeichnisdaten ist nur zulässig, wenn der Benutzer ihn ausdrücklich gestattet. Dies gilt nicht für das [ursprungsspezifische private Dateisystem](#ursprungsspezifisches-privates-dateisystem), da es für den Benutzer nicht sichtbar ist.

> [!NOTE]
> Die Ausnahmen, die bei der Verwendung dieser API auftreten können, sind auf den jeweiligen Seiten gemäß der Spezifikation aufgeführt. Das Zusammenspiel zwischen der API und dem zugrunde liegenden Betriebssystem macht die Situation allerdings komplexer. Es gibt einen Vorschlag, [die Zuordnung von Fehlern in der Spezifikation aufzuführen](https://github.com/whatwg/fs/issues/57); dieser enthält auch nützliche ergänzende Informationen.

> [!NOTE]
> Objekte, die auf [`FileSystemHandle`](/de/docs/Web/API/FileSystemHandle) basieren, können auch in einer [IndexedDB](/de/docs/Web/API/IndexedDB_API)-Datenbankinstanz serialisiert oder über [`postMessage()`](/de/docs/Web/API/Window/postMessage) übertragen werden.

### Ursprungsspezifisches privates Dateisystem

Das ursprungsspezifische private Dateisystem (Origin Private File System, OPFS) ist ein Speicherbereich der File System API. Es ist auf den Ursprung der Seite beschränkt und anders als das reguläre Dateisystem für den Benutzer nicht sichtbar. Es bietet Zugriff auf eine besondere Art von Dateien, die stark auf Leistung optimiert ist und das direkte Schreiben an einer bestimmten Position innerhalb der Datei ermöglicht.

Mögliche Anwendungsfälle sind:

- Apps mit dauerhaften Upload-Funktionen
  - Wird eine Datei oder ein Verzeichnis für den Upload ausgewählt, können Sie die Datei in eine lokale Sandbox kopieren und Stück für Stück hochladen.
  - Die App kann einen Upload nach einer Unterbrechung fortsetzen, etwa wenn der Browser geschlossen wird oder abstürzt, die Verbindung unterbrochen wird oder der Computer heruntergefahren wird.

- Videospiele oder andere Apps mit vielen Mediendateien
  - Die App lädt einen oder mehrere große Tar-Archive herunter und entpackt sie lokal in eine Verzeichnisstruktur.
  - Die App lädt Dateien im Hintergrund vorab, sodass der Benutzer ohne Wartezeit mit der nächsten Aufgabe oder dem nächsten Spiellevel fortfahren kann.

- Audio- oder Fotoeditoren mit Offlinezugriff oder lokalem Cache
  - Die App kann Änderungen direkt in Dateien schreiben, beispielsweise nur ID3- oder EXIF-Tags überschreiben, ohne die gesamte Datei neu zu schreiben. Das kann Leistung und Geschwindigkeit verbessern.

- Offline-Videoplayer
  - Die App kann große Dateien (> 1 GB) zur späteren Wiedergabe herunterladen.
  - Die App kann auf teilweise heruntergeladene Dateien zugreifen. So können Sie bereits das erste Kapitel eines Videos ansehen, während der Rest noch heruntergeladen wird – oder auch dann, wenn der Download nicht abgeschlossen werden konnte.

- Offline-E-Mail-Clients
  - Der Client lädt Anhänge herunter und speichert sie lokal.
  - Der Client speichert Anhänge für einen späteren Upload zwischen.

Eine Anleitung zur Verwendung finden Sie unter [Ursprungsspezifisches privates Dateisystem](/de/docs/Web/API/File_System_API/Origin_private_file_system).

### Dateien speichern

- Verwenden Sie bei asynchronen Handles die Schnittstelle [`FileSystemWritableFileStream`](/de/docs/Web/API/FileSystemWritableFileStream). Sobald die zu speichernden Daten als [`Blob`](/de/docs/Web/API/Blob), {{jsxref("String")}}-Objekt, String-Literal oder {{jsxref('ArrayBuffer', 'buffer')}} vorliegen, können Sie einen Stream öffnen und die Daten in einer vorhandenen oder neuen Datei speichern.
- Bei einem synchronen [`FileSystemSyncAccessHandle`](/de/docs/Web/API/FileSystemSyncAccessHandle) schreiben Sie Änderungen mit der Methode [`write()`](/de/docs/Web/API/FileSystemSyncAccessHandle/write) in eine Datei. Optional können Sie [`flush()`](/de/docs/Web/API/FileSystemSyncAccessHandle/flush) aufrufen, wenn die Änderungen zu einem bestimmten Zeitpunkt auf den Datenträger geschrieben werden müssen. Andernfalls können Sie dies dem zugrunde liegenden Betriebssystem überlassen, was in den meisten Fällen ausreichen sollte.

## Schnittstellen

- [`FileSystemChangeRecord`](/de/docs/Web/API/FileSystemChangeRecord) {{experimental_inline}}
  - : Enthält Einzelheiten zu einer einzelnen Änderung, die von einem [`FileSystemObserver`](/de/docs/Web/API/FileSystemObserver) erkannt wurde.
- [`FileSystemHandle`](/de/docs/Web/API/FileSystemHandle)
  - : Ein Objekt, das einen Datei- oder Verzeichniseintrag repräsentiert. Mehrere Handles können denselben Eintrag repräsentieren. In der Regel arbeiten Sie nicht direkt mit `FileSystemHandle`, sondern mit den abgeleiteten Schnittstellen [`FileSystemFileHandle`](/de/docs/Web/API/FileSystemFileHandle) und [`FileSystemDirectoryHandle`](/de/docs/Web/API/FileSystemDirectoryHandle).
- [`FileSystemFileHandle`](/de/docs/Web/API/FileSystemFileHandle)
  - : Stellt einen Handle für einen Dateisystemeintrag bereit, der eine Datei ist.
- [`FileSystemDirectoryHandle`](/de/docs/Web/API/FileSystemDirectoryHandle)
  - : Stellt einen Handle für ein Verzeichnis im Dateisystem bereit.
- [`FileSystemObserver`](/de/docs/Web/API/FileSystemObserver) {{experimental_inline}}
  - : Bietet einen Mechanismus, um Änderungen an ausgewählten Dateien oder Verzeichnissen zu beobachten.
- [`FileSystemSyncAccessHandle`](/de/docs/Web/API/FileSystemSyncAccessHandle)
  - : Stellt einen synchronen Handle für einen Dateisystemeintrag bereit, mit dem direkt auf einer einzelnen Datei auf dem Datenträger gearbeitet wird. Das synchrone Lesen und Schreiben ermöglicht bei wichtigen Methoden eine höhere Leistung, wenn asynchrone Operationen mit erheblichem Mehraufwand verbunden sind, beispielsweise bei [WebAssembly](/de/docs/WebAssembly). Diese Klasse ist nur innerhalb dedizierter [Web Worker](/de/docs/Web/API/Web_Workers_API) für Dateien im [ursprungsspezifischen privaten Dateisystem](#ursprungsspezifisches-privates-dateisystem) verfügbar.
- [`FileSystemWritableFileStream`](/de/docs/Web/API/FileSystemWritableFileStream)
  - : Ein [`WritableStream`](/de/docs/Web/API/WritableStream)-Objekt mit zusätzlichen Hilfsmethoden, das auf einer einzelnen Datei auf dem Datenträger arbeitet.

### Erweiterungen anderer Schnittstellen

- [`Window.showDirectoryPicker()`](/de/docs/Web/API/Window/showDirectoryPicker)
  - : Zeigt einen Auswahldialog an, in dem der Benutzer ein Verzeichnis auswählen kann.
- [`Window.showOpenFilePicker()`](/de/docs/Web/API/Window/showOpenFilePicker)
  - : Zeigt einen Auswahldialog an, in dem der Benutzer eine oder mehrere Dateien auswählen kann.
- [`Window.showSaveFilePicker()`](/de/docs/Web/API/Window/showSaveFilePicker)
  - : Zeigt einen Auswahldialog an, über den der Benutzer eine Datei speichern kann.
- [`DataTransferItem.getAsFileSystemHandle()`](/de/docs/Web/API/DataTransferItem/getAsFileSystemHandle)
  - : Gibt ein {{jsxref('Promise')}} zurück, das bei einer gezogenen Datei mit einem [`FileSystemFileHandle`](/de/docs/Web/API/FileSystemFileHandle) und bei einem gezogenen Verzeichnis mit einem [`FileSystemDirectoryHandle`](/de/docs/Web/API/FileSystemDirectoryHandle) erfüllt wird.
- [`StorageManager.getDirectory()`](/de/docs/Web/API/StorageManager/getDirectory)
  - : Dient zum Abrufen einer Referenz auf ein [`FileSystemDirectoryHandle`](/de/docs/Web/API/FileSystemDirectoryHandle)-Objekt, das den Zugriff auf ein Verzeichnis und dessen Inhalte im [ursprungsspezifischen privaten Dateisystem](/de/docs/Web/API/File_System_API/Origin_private_file_system) ermöglicht. Gibt ein {{jsxref('Promise')}} zurück, das mit einem [`FileSystemDirectoryHandle`](/de/docs/Web/API/FileSystemDirectoryHandle)-Objekt erfüllt wird.

## Beispiele

### Auf Dateien zugreifen

Der folgende Code ermöglicht es dem Benutzer, über einen Dateiauswahldialog eine Datei auszuwählen.

```js
async function getFile() {
  // Open file picker and destructure the result the first handle
  const [fileHandle] = await window.showOpenFilePicker();
  const file = await fileHandle.getFile();
  return file;
}
```

Die folgende asynchrone Funktion zeigt einen Dateiauswahldialog an, in dem nur Bilddateien angeboten werden. Nach der Auswahl ruft sie mit der Methode `getFile()` das [`File`](/de/docs/Web/API/File)-Objekt ab.

```js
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

async function getTheFile() {
  // Open file picker and destructure the result the first handle
  const [fileHandle] = await window.showOpenFilePicker(pickerOpts);

  // get the File object
  const file = await fileHandle.getFile();
  return file;
}
```

Anschließend können Sie den Dateiinhalt mit Methoden von [`File`](/de/docs/Web/API/File) wie [`arrayBuffer()`](/de/docs/Web/API/Blob/arrayBuffer), [`text()`](/de/docs/Web/API/Blob/text) oder [`stream()`](/de/docs/Web/API/Blob/stream) lesen.

### Auf Verzeichnisse zugreifen

Das folgende Beispiel gibt einen Verzeichnis-Handle mit dem angegebenen Namen zurück. Falls das Verzeichnis nicht existiert, wird es erstellt.

```js
const dirName = "directoryToGetName";

// assuming we have a directory handle: 'currentDirHandle'
const subDir = await currentDirHandle.getDirectoryHandle(dirName, {
  create: true,
});
```

Die folgende asynchrone Funktion verwendet `resolve()`, um den Pfad zu einer ausgewählten Datei relativ zu einem angegebenen Verzeichnis-Handle zu ermitteln.

```js
async function returnPathDirectories(directoryHandle) {
  // Get a file handle by showing a file picker:
  const [handle] = await self.showOpenFilePicker();
  if (!handle) {
    // User canceled, or otherwise failed to open a file.
    return;
  }

  // Check if handle exists inside our directory handle
  const relativePaths = await directoryHandle.resolve(handle);

  if (relativePaths === null) {
    // Not inside directory handle
  } else {
    // relativePaths is an array of names, giving the relative path

    for (const name of relativePaths) {
      // log each entry
      console.log(name);
    }
  }
}
```

### In Dateien schreiben

Die folgende asynchrone Funktion öffnet den Auswahldialog zum Speichern einer Datei. Sobald eine Datei ausgewählt wurde, gibt dieser einen [`FileSystemFileHandle`](/de/docs/Web/API/FileSystemFileHandle) zurück. Anschließend wird mit der Methode [`FileSystemFileHandle.createWritable()`](/de/docs/Web/API/FileSystemFileHandle/createWritable) ein beschreibbarer Stream erstellt.

Ein benutzerdefinierter [`Blob`](/de/docs/Web/API/Blob) wird in den Stream geschrieben; danach wird der Stream geschlossen.

```js
async function saveFile() {
  // create a new handle
  const newHandle = await window.showSaveFilePicker();

  // create a FileSystemWritableFileStream to write to
  const writableStream = await newHandle.createWritable();

  // write our file
  await writableStream.write(imgBlob);

  // close the file and write the contents to disk.
  await writableStream.close();
}
```

Die folgenden Beispiele zeigen verschiedene Optionen, die an die Methode `write()` übergeben werden können.

```js
// just pass in the data (no options)
writableStream.write(data);

// writes the data to the stream from the determined position
writableStream.write({ type: "write", position, data });

// updates the current file cursor offset to the position specified
writableStream.write({ type: "seek", position });

// resizes the file to be size bytes long
writableStream.write({ type: "truncate", size });
```

### Dateien im OPFS synchron lesen und schreiben

Dieses Beispiel liest und schreibt eine Datei im [ursprungsspezifischen privaten Dateisystem](#ursprungsspezifisches-privates-dateisystem) synchron.

Die folgende asynchrone Event-Handler-Funktion befindet sich in einem Web Worker. Wenn sie eine Nachricht vom Hauptthread empfängt, führt sie folgende Schritte aus:

- Sie erstellt einen synchronen Datei-Zugriffs-Handle.
- Sie ermittelt die Dateigröße und erstellt einen {{jsxref("ArrayBuffer")}} mit entsprechender Kapazität.
- Sie liest den Dateiinhalt in den Puffer.
- Sie kodiert die Nachricht und schreibt sie an das Ende der Datei.
- Sie schreibt die Änderungen auf den Datenträger und schließt den Zugriffs-Handle.

```js
onmessage = async (e) => {
  // retrieve message sent to work from main script
  const message = e.data;

  // Get handle to draft file in OPFS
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
> In früheren Versionen der Spezifikation waren [`close()`](/de/docs/Web/API/FileSystemSyncAccessHandle/close), [`flush()`](/de/docs/Web/API/FileSystemSyncAccessHandle/flush), [`getSize()`](/de/docs/Web/API/FileSystemSyncAccessHandle/getSize) und [`truncate()`](/de/docs/Web/API/FileSystemSyncAccessHandle/truncate) als asynchrone Methoden definiert, was ihre Verwendung unnötig umständlich machte. Dies wurde inzwischen [geändert](https://github.com/whatwg/fs/issues/7), einige Browser unterstützen die asynchronen Versionen jedoch weiterhin.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Die File System Access API: vereinfachter Zugriff auf lokale Dateien](https://developer.chrome.com/docs/capabilities/web-apis/file-system-access)
- [Das ursprungsspezifische private Dateisystem](https://web.dev/articles/origin-private-file-system)
