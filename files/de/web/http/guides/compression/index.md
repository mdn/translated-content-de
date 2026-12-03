---
title: Komprimierung in HTTP
slug: Web/HTTP/Guides/Compression
l10n:
  sourceCommit: 27483a45834696d16c25960abf2035f5a451b297
---

**Komprimierung** ist eine wichtige Möglichkeit, die Leistung einer Website zu verbessern. Bei manchen Dokumenten reduziert sie die Größe um bis zu 70 % und senkt so den Bedarf an Bandbreite. Im Laufe der Jahre sind die Algorithmen effizienter geworden, und Clients und Server unterstützen neue Verfahren.

In der Praxis müssen Webentwickler Komprimierungsmechanismen nicht selbst implementieren: Browser und Server bringen sie bereits mit. Sie müssen jedoch sicherstellen, dass der Server entsprechend konfiguriert ist. Komprimierung findet auf drei verschiedenen Ebenen statt:

- Zunächst werden manche Dateiformate mit speziell dafür optimierten Verfahren komprimiert.
- Anschließend kann eine allgemeine Komprimierung auf HTTP-Ebene erfolgen: Die Ressource wird durchgehend komprimiert übertragen.
- Schließlich kann Komprimierung auf Verbindungsebene zwischen zwei Knoten einer HTTP-Verbindung stattfinden.

## Komprimierung von Dateiformaten

Jeder Datentyp enthält eine gewisse Redundanz, also _ungenutzten Platz_. Bei Text kann der Anteil redundanter Daten bis zu 60 % betragen; bei anderen Medien wie Audio und Video kann er noch deutlich höher sein. Anders als Text benötigen diese Medientypen viel Speicherplatz. Daher wurde früh deutlich, dass ihre Speicherung optimiert und Platz eingespart werden musste. Ingenieure entwickelten dafür Komprimierungsalgorithmen, die auf bestimmte Dateiformate zugeschnitten sind. Diese Algorithmen lassen sich in zwei große Kategorien einteilen:

- _Verlustfreie Komprimierung_: Die Daten bleiben nach dem Komprimieren und Dekomprimieren unverändert. Sie stimmen Byte für Byte mit dem Original überein.
  Bei Bildern verwenden `gif` und `png` verlustfreie Komprimierung.
- _Verlustbehaftete Komprimierung_: Die Originaldaten werden dabei auf eine Weise verändert, die für Nutzer möglichst nicht wahrnehmbar ist.
  Videoformate im Web sind verlustbehaftet; auch das Bildformat `jpeg` ist verlustbehaftet.

Einige Formate, etwa `webp`, unterstützen sowohl verlustfreie als auch verlustbehaftete Komprimierung. Bei verlustbehafteten Verfahren lässt sich in der Regel einstellen, wie stark komprimiert wird – entsprechend steigt oder sinkt die Qualität. Für eine gute Website-Performance sollten Dateien möglichst stark komprimiert werden, ohne dass ihre Qualität unter ein akzeptables Maß fällt. Ein mit einem Werkzeug erzeugtes Bild ist möglicherweise nicht ausreichend für das Web optimiert. Es empfiehlt sich daher, Werkzeuge zu verwenden, die bei der erforderlichen Qualität möglichst stark komprimieren. Dafür gibt es [zahlreiche spezialisierte Werkzeuge](https://www.creativebloq.com/design/image-compression-tools-1132865).

Verlustbehaftete Komprimierungsalgorithmen sind in der Regel effizienter als verlustfreie.

> [!NOTE]
> Da Komprimierungsverfahren auf bestimmte Dateitypen abgestimmt sind, bringt eine zweite Komprimierung normalerweise keinen Vorteil. Sie ist sogar oft kontraproduktiv: Der zusätzliche Aufwand – etwa für ein Wörterbuch, das die Ausgangsgröße erhöht – kann größer sein als die zusätzliche Einsparung. Die Datei wird dann größer. Verwenden Sie die beiden folgenden Verfahren nicht für Dateien in einem bereits komprimierten Format.

## Ende-zu-Ende-Komprimierung

Die größten Leistungsverbesserungen für Websites lassen sich durch Ende-zu-Ende-Komprimierung erzielen. Dabei komprimiert der Server den Body einer Nachricht. Dieser bleibt unverändert, bis er den Client erreicht: Zwischenliegende Knoten verändern ihn nicht.

<!--
%%{init: { "sequence": { "wrap": true, "width": 175, "noteAlign": "center", "messageAlign": "left" }} }%%

sequenceDiagram
    participant Client
    participant Proxy1 as Proxy
    participant Proxy2 as Proxy
    participant Server

    Note over Client: Resource requested.
    Client->>Server:
    Note over Server: Resource is compressed and returned.
    Server->>Client:
    Note over Proxy1,Proxy2: Intermediate nodes do not uncompress the body.
    Note over Client: Client decompresses the body.
-->

![Ein Server sendet einen komprimierten HTTP-Body über Netzwerkknoten an einen Client. Der Body wird an keinem Zwischenknoten dekomprimiert, sondern erst beim Client.](httpenco1.svg)

Alle modernen Browser und Server unterstützen Ende-zu-Ende-Komprimierung. Sie müssen lediglich aushandeln, welcher Komprimierungsalgorithmus verwendet wird. Diese Algorithmen sind für Text optimiert. In den 1990er-Jahren entwickelte sich die Komprimierungstechnik rasch weiter, und zahlreiche aufeinanderfolgende Algorithmen kamen als Optionen hinzu. Heute sind nur noch zwei relevant: `gzip` als verbreitetster Algorithmus und `br` als neuerer Herausforderer.

Zur Auswahl des Algorithmus verwenden Browser und Server die [proaktive Inhaltsaushandlung](/de/docs/Web/HTTP/Guides/Content_negotiation). Der Browser sendet einen {{HTTPHeader("Accept-Encoding")}}-Header mit den unterstützten Algorithmen und deren Priorität. Der Server wählt einen davon aus, komprimiert damit den Body der Antwort und teilt dem Browser seine Wahl über den {{HTTPHeader("Content-Encoding")}}-Header mit. Da die Repräsentation anhand ihrer Kodierung ausgehandelt wurde, muss der Server in der Antwort außerdem einen {{HTTPHeader("Vary")}}-Header senden, der mindestens {{HTTPHeader("Accept-Encoding")}} enthält. So können Caches die verschiedenen Repräsentationen der Ressource zwischenspeichern.

<!--
%%{init: { "sequence": { "wrap": true, "width":380, "noteAlign": "center", "messageAlign": "left" }} }%%

sequenceDiagram
    participant Client
    participant Server

    Note over Client: The client signifies its ability to understand two compression algorithms.
    Client->>Server: GET /doc HTTP/1.1<br/>Accept-Encoding: br, gzip
    Note over Server: The resource is sent compressed. The Vary header indicates that content negotiation has been used to select the algorithm.
    Server->>Client: HTTP/1.1 200 OK<br/>Content-Encoding: br<br/>Vary: Accept-Encoding
-->

![Ein Client fordert Inhalte mit dem Header „Accept-Encoding: br, gzip“ an. Der Server antwortet mit einem per Brotli komprimierten Body sowie den erforderlichen Headern „Content-Encoding“ und „Vary“.](httpcompression1.svg)

Da Komprimierung die Leistung deutlich verbessert, empfiehlt es sich, sie für alle Dateien zu aktivieren – außer für bereits komprimierte Dateien wie Bilder, Audiodateien und Videos.

Apache unterstützt Komprimierung über [mod_deflate](https://httpd.apache.org/docs/current/mod/mod_deflate.html), Nginx über [ngx_http_gzip_module](https://nginx.org/en/docs/http/ngx_http_gzip_module.html) und IIS über das Element [`<httpCompression>`](https://learn.microsoft.com/en-us/iis/configuration/system.webServer/httpCompression/).

## Übertragung von Komprimierungswörterbüchern

Moderne Komprimierungsformate wie {{Glossary("Brotli_compression", "Brotli-Komprimierung")}} und {{Glossary("Zstandard_compression", "Zstandard-Komprimierung")}} können Wörterbücher mit häufig verwendeten Daten nutzen. Dadurch lässt sich eine stärkere Komprimierung erzielen, als wenn nur auf Daten innerhalb der zu komprimierenden Datei verwiesen wird. Bei HTTP-Antworten wird dafür üblicherweise das im jeweiligen Format enthaltene vordefinierte statische Wörterbuch verwendet. Beispielsweise ist [das statische Brotli-Wörterbuch im Quellcode verfügbar](https://github.com/google/brotli/blob/master/csharp/org/brotli/dec/Dictionary.cs).

Mit [Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport) können Entwickler eine Ressource festlegen, die bei späteren Anfragen als Wörterbuch dient. Das kann eine eigens dafür vorgesehene Wörterbuchdatei oder eine bereits vorhandene Ressource sein – beispielsweise `app.v1.js` als Wörterbuch beim Herunterladen von `app.v2.js`. Dadurch verbessern sich in der Regel die Komprimierung und somit die Ladezeit. Im Beispiel mit `app.vX.js` müsste größtenteils nur der Unterschied zwischen den beiden Versionen heruntergeladen werden. Für die gemeinsamen Bytes könnte auf die bereits heruntergeladene Datei `app.v1.js` verwiesen werden.

## Hop-by-Hop-Komprimierung

Die Hop-by-Hop-Komprimierung ähnelt der Ende-zu-Ende-Komprimierung, unterscheidet sich aber in einem wesentlichen Punkt: Nicht der Server komprimiert die Ressource und erstellt damit eine Repräsentation, die anschließend übertragen wird. Stattdessen wird der Body der Nachricht zwischen jeweils zwei Knoten auf dem Weg zwischen Client und Server komprimiert. Aufeinanderfolgende Verbindungen zwischen Zwischenknoten können dabei _unterschiedliche_ Komprimierungsverfahren verwenden.

<!--
%%{init: { "sequence": { "wrap": true, "width": 130, "noteAlign": "center", "messageAlign": "left" }} }%%

sequenceDiagram
    participant Client
    participant N1 as Node
    participant N2 as Node
    participant N3 as Node
    participant Server

    Client->>N1: Uncompressed
    Note left of Client: Client sends an uncompressed body.
    Note over N1,N3: Intermediate nodes send the body with or without compression on a hop-by-hop basis.
    N1->>N2: Uncompressed
    N2->>N3: Compressed
    N3->>Server: Uncompressed
    Note right of Server: The server receives an uncompressed body.
-->

![Ein Server sendet einen unkomprimierten HTTP-Body über Netzwerkknoten an einen Client. Je nach den „Transfer-Encoding“-Headern komprimieren und dekomprimieren Knoten im Netzwerk den Body, bevor er den Client erreicht.](httpte1.svg)

Dafür verwendet HTTP einen Mechanismus, der der Inhaltsaushandlung bei der Ende-zu-Ende-Komprimierung ähnelt: Der Knoten, der die Anfrage überträgt, signalisiert mit dem {{HTTPHeader("TE")}}-Header, welche Verfahren er unterstützt. Der andere Knoten wählt ein geeignetes Verfahren aus, wendet es an und gibt seine Wahl im {{HTTPHeader("Transfer-Encoding")}}-Header an.

<!--
%%{init: { "sequence": { "wrap": true, "width": 175, "noteAlign": "center" }} }%%

sequenceDiagram
    participant Client
    participant Node1 as Node
    participant Node2 as Node
    participant Server

    Note over Client: Request message
    Client->>Node1: GET /doc HTTP/1.1

    Note over Node1: Shows support for compression while forwarding message.
    Node1->>Node2: GET /doc HTTP/1.1<br/>TE: gzip, br

    Note over Node2: Forwards message
    Node2->>Server: GET /doc HTTP/1.1

    Note over Server: Returns resource in an uncompressed body.
    Server->>Node2: HTTP/1.1 200 OK

    Note over Node2: Compresses body and forwards message.
    Node2->>Node1: HTTP/1.1 200 OK<br/>Transfer-Encoding: br

    Note over Node1: Decompresses resource and returns message to Client.
    Node1->>Client: HTTP/1.1 200 OK
-->

![Ein Client fordert Inhalte von einem Server an, ohne Header zur Komprimierung zu senden. Der Server antwortet mit einem unkomprimierten Body. Knoten im Netzwerk komprimieren und dekomprimieren den Body, bevor er den Client erreicht.](httpcomp2.svg)

In der Praxis ist die Hop-by-Hop-Komprimierung für Server und Client transparent und wird selten verwendet. {{HTTPHeader("TE")}} und {{HTTPHeader("Transfer-Encoding")}} werden hauptsächlich verwendet, um Antworten in Chunks zu senden. So kann die Übertragung einer Ressource beginnen, ohne dass ihre Länge bekannt ist.

Die Verwendung von {{HTTPHeader("Transfer-Encoding")}} und Komprimierung zwischen einzelnen Knoten ist so selten, dass die meisten Server – etwa Apache, Nginx und IIS – keine einfache Möglichkeit zur Konfiguration bieten. Eine solche Konfiguration erfolgt üblicherweise auf Proxy-Ebene.

## Siehe auch

- [Leitfaden zu Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport)
- Glossareinträge:
  - {{Glossary("Brotli_compression", "Brotli-Komprimierung")}}
  - {{Glossary("Gzip_compression", "Gzip-Komprimierung")}}
  - {{Glossary("Lossless_compression", "Verlustfreie Komprimierung")}}
  - {{Glossary("Lossy_compression", "Verlustbehaftete Komprimierung")}}
  - {{Glossary("Zstandard_compression", "Zstandard-Komprimierung")}}
  - {{Glossary("Compression_Dictionary_Transport", "Compression Dictionary Transport")}}
