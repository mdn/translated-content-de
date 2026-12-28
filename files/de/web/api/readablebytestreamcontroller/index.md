---
title: ReadableByteStreamController
slug: Web/API/ReadableByteStreamController
l10n:
  sourceCommit: 3083a361ea12999be71adbf91f8c55873cfc1ae7
---

{{APIRef("Streams")}}{{AvailableInWorkers}}

Die **`ReadableByteStreamController`**-Schnittstelle der [Streams API](/de/docs/Web/API/Streams_API) stellt einen Controller für einen [lesbaren Byte-Stream](/de/docs/Web/API/Streams_API/Using_readable_byte_streams) dar.
Sie ermöglicht es, den Zustand und die interne Warteschlange eines [`ReadableStream`](/de/docs/Web/API/ReadableStream) mit einer zugrunde liegenden Byte-Quelle zu steuern. Wenn die interne Warteschlange des Streams leer ist, ermöglicht sie außerdem eine effiziente Übertragung von Daten aus der zugrunde liegenden Quelle an einen Verbraucher ohne Kopieren.

Eine Instanz dieses Controller-Typs wird erstellt, wenn dem [`ReadableStream()`-Konstruktor](/de/docs/Web/API/ReadableStream/ReadableStream#type) ein `underlyingSource`-Objekt mit der Eigenschaft `type="bytes"` als Argument übergeben wird.
Das `underlyingSource`-Objekt kann außerdem die Callback-Funktionen [`start()`](/de/docs/Web/API/ReadableStream/ReadableStream#start) und [`pull()`](/de/docs/Web/API/ReadableStream/ReadableStream#pull) definieren.
Diese werden mit dem Controller als Parameter aufgerufen, um die zugrunde liegende Quelle einzurichten und bei Bedarf Daten anzufordern.

Die zugrunde liegende Quelle verwendet den Controller, um dem Stream über dessen Eigenschaft [`byobRequest`](/de/docs/Web/API/ReadableByteStreamController/byobRequest) oder dessen Methode [`enqueue()`](/de/docs/Web/API/ReadableByteStreamController/enqueue) Daten bereitzustellen.
`byobRequest` ist ein [`ReadableStreamBYOBRequest`](/de/docs/Web/API/ReadableStreamBYOBRequest)-Objekt, das eine ausstehende Anforderung eines Verbrauchers darstellt, Daten ohne Kopieren direkt an ihn zu übertragen.
Wenn `byobRequest` vorhanden ist, muss es zum Übertragen der Daten verwendet werden (verwenden Sie in diesem Fall nicht `enqueue()`)!
Wenn die zugrunde liegende Quelle Daten an den Stream übergeben muss und `byobRequest` den Wert `null` hat, kann die Quelle `enqueue()` aufrufen, um die Daten zur internen Warteschlange des Streams hinzuzufügen.

Beachten Sie, dass `byobRequest` nur im „BYOB-Modus“ erstellt wird, wenn eine Anforderung eines Readers vorliegt und die interne Warteschlange des Streams leer ist.
Der „BYOB-Modus“ ist aktiviert, wenn ein [`ReadableStreamBYOBReader`](/de/docs/Web/API/ReadableStreamBYOBReader) verwendet wird (üblicherweise erstellt durch Aufruf von [`ReadableStream.getReader()`](/de/docs/Web/API/ReadableStream/getReader) mit dem Argument `{ mode: 'byob' }`).
Er ist auch aktiviert, wenn ein Standard-Reader verwendet wird und [`autoAllocateChunkSize`](/de/docs/Web/API/ReadableStream/ReadableStream#autoallocatechunksize) im [`ReadableStream()`-Konstruktor](/de/docs/Web/API/ReadableStream/ReadableStream) angegeben ist.

Eine zugrunde liegende Byte-Quelle kann den Controller auch verwenden, um den Stream mit [`close()`](/de/docs/Web/API/ReadableByteStreamController/close) zu schließen, sobald alle Daten gesendet wurden, und um Fehler der zugrunde liegenden Quelle mit [`error()`](/de/docs/Web/API/ReadableByteStreamController/error) zu melden.
Die Eigenschaft [`desiredSize`](/de/docs/Web/API/ReadableByteStreamController/desiredSize) des Controllers wird verwendet, um „Backpressure“ auszuüben: Sie informiert die zugrunde liegende Quelle über die Größe der internen Warteschlange. Kleine Werte zeigen an, dass sich die Warteschlange füllt, und signalisieren der Quelle, dass sie den Datenzufluss möglichst pausieren oder drosseln sollte.

Obwohl der Controller hauptsächlich von der zugrunde liegenden Byte-Quelle verwendet wird, kann er auch gespeichert und von anderen Teilen des Systems verwendet werden, um dem Stream Signale zu senden.

## Konstruktor

Keiner. `ReadableByteStreamController`-Instanzen werden automatisch erstellt, wenn dem [`ReadableStream()`-Konstruktor](/de/docs/Web/API/ReadableStream/ReadableStream#type) ein `underlyingSource`-Objekt mit der Eigenschaft `type="bytes"` übergeben wird.

## Instanzeigenschaften

- [`ReadableByteStreamController.byobRequest`](/de/docs/Web/API/ReadableByteStreamController/byobRequest) {{ReadOnlyInline}}
  - : Gibt die aktuelle BYOB-Pull-Anforderung zurück oder `null`, wenn keine Anforderung aussteht.
- [`ReadableByteStreamController.desiredSize`](/de/docs/Web/API/ReadableByteStreamController/desiredSize) {{ReadOnlyInline}}
  - : Gibt die gewünschte Größe zurück, um die interne Warteschlange des Streams zu füllen.

## Instanzmethoden

- [`ReadableByteStreamController.close()`](/de/docs/Web/API/ReadableByteStreamController/close)
  - : Schließt den zugehörigen Stream.
- [`ReadableByteStreamController.enqueue()`](/de/docs/Web/API/ReadableByteStreamController/enqueue)
  - : Fügt dem zugehörigen Stream einen Datenblock hinzu.
- [`ReadableByteStreamController.error()`](/de/docs/Web/API/ReadableByteStreamController/error)
  - : Bewirkt, dass alle künftigen Interaktionen mit dem zugehörigen Stream zu einem Fehler führen.

## Beispiele

Der Controller wird von einer zugrunde liegenden Quelle verwendet, um Daten zu übertragen oder in die Warteschlange einzureihen und um zu signalisieren, dass der Stream keine weiteren Daten enthält (geschlossen wurde) oder ein Fehler aufgetreten ist. Außerdem informiert er die zugrunde liegende Quelle mithilfe von [`desiredSize`](/de/docs/Web/API/ReadableByteStreamController/desiredSize) über die gewünschte Datenrate.

Das Beispiel unter [Lesbare Byte-Streams verwenden](/de/docs/Web/API/Streams_API/Using_readable_byte_streams), insbesondere [Einen lesbaren Socket-Push-Byte-Stream erstellen](/de/docs/Web/API/Streams_API/Using_readable_byte_streams#creating_a_readable_socket_push_byte_stream), zeigt die meisten dieser Anwendungsfälle.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Konzepte der Streams API](/de/docs/Web/API/Streams_API)
- [Lesbare Byte-Streams verwenden](/de/docs/Web/API/Streams_API/Using_readable_byte_streams)
- [`ReadableStream`](/de/docs/Web/API/ReadableStream)
- [Web-streams-polyfill](https://github.com/MattiasBuelens/web-streams-polyfill)
