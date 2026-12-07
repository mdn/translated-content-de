---
title: "blob: URLs"
short-title: "blob:"
slug: Web/URI/Reference/Schemes/blob
l10n:
  sourceCommit: d03614fe98630cafaed2f89463a7be2dca5da32b
---

**Blob-URLs (oder Objekt-URLs)** sind URLs mit dem Präfix `blob:`. Sie ermöglichen die Verwendung von [`Blob`](/de/docs/Web/API/Blob)- und [`MediaSource`](/de/docs/Web/API/MediaSource)-Objekten mit APIs, die nur URLs akzeptieren, etwa dem Element {{HTMLElement("img")}}. Mit Blob-URLs können Sie außerdem zu lokal erzeugten Daten navigieren und deren Download auslösen. Blob-URLs sind als opake Bezeichner konzipiert (das heißt, Sie sollten sie nicht selbst schreiben). Verwenden Sie zu ihrer Verwaltung die Funktionen [`URL.createObjectURL()`](/de/docs/Web/API/URL/createObjectURL_static) und [`URL.revokeObjectURL()`](/de/docs/Web/API/URL/revokeObjectURL_static).

Blob-URLs ähneln [Daten-URLs](/de/docs/Web/URI/Reference/Schemes/data), da beide Ressourcen im Arbeitsspeicher als URLs darstellen können. Der Unterschied besteht darin, dass Daten-URLs die Ressourcen direkt enthalten und starken Größenbeschränkungen unterliegen. Blob-URLs benötigen dagegen ein zugrunde liegendes `Blob`- oder `MediaSource`-Objekt und können größere Ressourcen darstellen.

## Syntax

```url
blob:<origin>/<uuid>
```

- `blob:`
  - : Das Schema der URL.
- `<origin>`
  - : Der [Ursprung](/de/docs/Web/API/URL/origin) des Erstellers dieser URL. Wenn der Ursprung des Erstellers opak ist, ist dieser Teil implementierungsabhängig.
- `<uuid>`
  - : Eine {{Glossary("UUID", "UUID")}}.

## Hinweise zur Verwendung

### Speicherverwaltung

Bei jedem Aufruf von `createObjectURL()` wird eine neue Objekt-URL erstellt, auch wenn Sie bereits eine für dasselbe Objekt erstellt haben. Jede dieser URLs müssen Sie mit [`URL.revokeObjectURL()`](/de/docs/Web/API/URL/revokeObjectURL_static) freigeben, sobald Sie sie nicht mehr benötigen. Solange mindestens eine Objekt-URL aktiv ist, kann das zugrunde liegende Objekt nicht von der Garbage Collection bereinigt werden. Dies kann zu Speicherlecks führen.

Browser geben Objekt-URLs automatisch frei, wenn das Dokument entladen wird. Für eine optimale Leistung und Speichernutzung sollten Sie sie jedoch nach Möglichkeit ausdrücklich freigeben, sobald dies gefahrlos möglich ist.

Geben Sie eine Objekt-URL allerdings nicht zu früh frei. Das folgende Vorgehen ist ein häufiges Anti-Pattern:

```js example-bad
const url = URL.createObjectURL(blob);
img.src = url;
img.addEventListener("load", () => {
  URL.revokeObjectURL(url);
});
document.body.appendChild(img);
```

Wenn Sie die Blob-URL unmittelbar nach dem Rendern des Bildes widerrufen, kann der Benutzer nicht mehr mit dem Bild interagieren, beispielsweise es per Rechtsklick speichern oder in einem neuen Tab öffnen. In langlebigen Anwendungen sollten Sie Objekt-URLs erst widerrufen, wenn die Ressource für den Benutzer nicht mehr zugänglich ist, etwa nachdem das Bild aus dem DOM entfernt wurde.

### Speicherpartitionierung

Der Zugriff auf Ressourcen über Blob-URLs unterliegt denselben Einschränkungen wie andere Speichermechanismen, also der [Zustandspartitionierung](/de/docs/Web/Privacy/Guides/State_Partitioning). Blob-URLs sind mit dem Ursprung ihres Erstellers verknüpft, der in der URL selbst gespeichert ist. Sie können nur aus Umgebungen abgerufen werden, deren Speicherschlüssel mit dem der Erstellungsumgebung übereinstimmt. Für _Navigationen_ zu Blob-URLs gilt diese Einschränkung nicht. Browser können bei Website-übergreifenden Navigationen zu einer Blob-URL jedoch Datenschutzmaßnahmen wie [`noopener`](/de/docs/Web/HTML/Reference/Attributes/rel/noopener) erzwingen.

Eine weitere Ausnahme von der Speicherschlüssel-Einschränkung besteht darin, dass ein aus einer Blob-URL geladenes Top-Level-Dokument seine eigene URL abrufen kann, selbst wenn sich die Speicherschlüssel unterscheiden. Wenn beispielsweise ein {{HTMLElement("iframe")}} eines Drittanbieters eine Blob-URL für eine Mediendatei erstellt und sie mit [`Window.open()`](/de/docs/Web/API/Window/open) in einem neuen Fenster öffnet, zeigt der Browser die Datei in einem eigens dafür erzeugten Dokument an. Dessen Medienelement kann die Blob-URL weiterhin laden.

### Objekt-URLs für Medienstreams verwenden

In älteren Versionen der Media-Source-Spezifikation musste für einen [`MediaStream`](/de/docs/Web/API/MediaStream) eine Objekt-URL erstellt werden, um ihn mit einem {{HTMLElement("video")}}-Element zu verknüpfen. Das ist nicht mehr erforderlich, und Browser stellen die Unterstützung dafür ein.

> [!WARNING]
> Wenn Ihr Code noch `createObjectURL()` verwendet, um Streams mit Medienelementen zu verknüpfen, müssen Sie ihn so aktualisieren, dass [`srcObject`](/de/docs/Web/API/HTMLMediaElement/srcObject) direkt auf den `MediaStream` gesetzt wird.

### Abrufen mit dem Range-Header

Blob-URLs unterstützen Anfragen mit dem [`Range`](/de/docs/Web/HTTP/Reference/Headers/Range)-Header, um nur Teile des Inhalts abzurufen. Das ist besonders bei großen Blobs nützlich: Sie können nur die benötigten Teile statt des gesamten Inhalts abrufen. Ein Beispiel finden Sie unter [Abrufen eines Bereichs aus einer Blob-URL](/de/docs/Web/HTTP/Reference/Headers/Range#fetching_a_range_from_a_blob_url).

## Beispiele

### Gültige Blob-URLs

```url
blob:https://example.org/40a5fb5a-d56d-4a33-b4e2-0acf6a8e5f64
```

### Blob-URLs erstellen

In diesem Beispiel erstellen wir zunächst ein [`Blob`](/de/docs/Web/API/Blob) aus einem {{HTMLElement("canvas")}}, erzeugen dafür eine Blob-URL und weisen die URL schließlich einem {{HTMLElement("img")}}-Element zu.

```js
const canvas = document.querySelector("canvas");
canvas.toBlob((blob) => {
  const img = document.createElement("img");
  img.src = URL.createObjectURL(blob);
  document.body.appendChild(img);
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Dateien in Webanwendungen verwenden](/de/docs/Web/API/File_API/Using_files_from_web_applications)
- [Objekt-URLs zum Anzeigen von Bildern verwenden](/de/docs/Web/API/File_API/Using_files_from_web_applications#example_using_object_urls_to_display_images)
- [`URL.createObjectURL()`](/de/docs/Web/API/URL/createObjectURL_static)
- [`URL.revokeObjectURL()`](/de/docs/Web/API/URL/revokeObjectURL_static)
- [IANA-Liste der URI-Schemata](https://www.iana.org/assignments/uri-schemes)
