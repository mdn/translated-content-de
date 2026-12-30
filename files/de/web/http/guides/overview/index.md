---
title: Überblick über HTTP
slug: Web/HTTP/Guides/Overview
l10n:
  sourceCommit: ecfc8ec2a133dd293c08f4d91862ac43d7c49df2
---

**HTTP** ist ein {{Glossary("protocol", "Protokoll")}} zum Abrufen von Ressourcen wie HTML-Dokumenten.
Es bildet die Grundlage für jeden Datenaustausch im Web und ist ein Client-Server-Protokoll. Das bedeutet, dass Anfragen vom Empfänger der Daten ausgehen, in der Regel vom Webbrowser.
Ein vollständiges Dokument setzt sich normalerweise aus Ressourcen wie Textinhalten, Layoutanweisungen, Bildern, Videos und Skripten zusammen.

![Ein einzelnes Webdokument, das aus mehreren Ressourcen von verschiedenen Servern zusammengesetzt ist.](https://mdn.github.io/shared-assets/images/diagrams/http/overview/fetching-a-page.svg)

Clients und Server kommunizieren, indem sie einzelne Nachrichten austauschen – im Gegensatz zu einem kontinuierlichen Datenstrom.
Die vom Client gesendeten Nachrichten heißen _Requests_ (Anfragen), die vom Server als Antwort gesendeten Nachrichten _Responses_ (Antworten).

![HTTP als Protokoll der Anwendungsschicht, oberhalb von TCP (Transportschicht) und IP (Netzwerkschicht) und unterhalb der Darstellungsschicht.](https://mdn.github.io/shared-assets/images/diagrams/http/overview/http-layers.svg)

HTTP wurde Anfang der 1990er-Jahre entwickelt und ist ein erweiterbares Protokoll, das sich im Laufe der Zeit weiterentwickelt hat.
Es ist ein Protokoll der Anwendungsschicht, das über {{Glossary("TCP", "TCP")}} oder über eine mit {{Glossary("TLS", "TLS")}} verschlüsselte TCP-Verbindung übertragen wird.
{{Glossary("HTTP_3", "HTTP/3")}} verwendet stattdessen {{Glossary("QUIC", "QUIC")}}, ein auf {{Glossary("UDP", "UDP")}} aufbauendes Transportprotokoll, das zuverlässige Übertragung und Verschlüsselung bietet.
Dank seiner Erweiterbarkeit wird HTTP nicht nur zum Abrufen von Hypertextdokumenten, sondern auch von Bildern und Videos sowie zum Übermitteln von Inhalten an Server verwendet, beispielsweise von Ergebnissen aus HTML-Formularen.
Mit HTTP können auch Teile von Dokumenten abgerufen werden, um Webseiten bei Bedarf zu aktualisieren.

## Komponenten HTTP-basierter Systeme

HTTP ist ein Client-Server-Protokoll: Anfragen werden von einer Entität gesendet, dem User-Agent (oder einem Proxy in dessen Auftrag).
Meistens ist der User-Agent ein Webbrowser. Er kann aber auch etwas anderes sein, beispielsweise ein Robot, der das Web durchsucht, um den Index einer Suchmaschine aufzubauen und zu pflegen.

Jede einzelne Anfrage wird an einen Server gesendet, der sie verarbeitet und eine als _Response_ bezeichnete Antwort liefert.
Zwischen Client und Server befinden sich zahlreiche Entitäten, die zusammenfassend als {{Glossary("Proxy_server", "Proxys")}} bezeichnet werden. Sie führen unterschiedliche Aufgaben aus und fungieren beispielsweise als Gateways oder {{Glossary("Cache", "Caches")}}.

![Eine HTTP-Anfrage von einem Client, die über mehrere Proxys an einen Server weitergeleitet wird, und eine Antwort, die auf demselben Weg zum Client zurückkehrt.](https://mdn.github.io/shared-assets/images/diagrams/http/overview/client-server-chain.svg)

Tatsächlich befinden sich zwischen einem Browser und dem Server, der die Anfrage verarbeitet, noch weitere Geräte, darunter Router und Modems.
Dank des Schichtenmodells des Webs bleiben diese Geräte in der Netzwerk- und Transportschicht verborgen.
HTTP befindet sich darüber, auf der Anwendungsschicht.
Die darunterliegenden Schichten sind zwar für die Diagnose von Netzwerkproblemen wichtig, für die Beschreibung von HTTP aber größtenteils unerheblich.

### Client: der User-Agent

Ein _User-Agent_ ist jedes Werkzeug, das im Auftrag eines Benutzers handelt.
Diese Rolle übernimmt vor allem der Webbrowser. Sie kann aber auch von Programmen übernommen werden, mit denen Softwareentwickler ihre Anwendungen debuggen.

Der Browser ist **immer** die Entität, die eine Anfrage einleitet.
Der Server tut dies nie (auch wenn im Laufe der Jahre Mechanismen hinzugefügt wurden, die vom Server initiierte Nachrichten simulieren).

Um eine Webseite anzuzeigen, sendet der Browser zunächst eine Anfrage zum Abrufen des HTML-Dokuments, das die Seite repräsentiert.
Anschließend parst er die Datei und sendet weitere Anfragen für auszuführende Skripte, Layoutinformationen (CSS) und in der Seite enthaltene Unterressourcen (meist Bilder und Videos).
Dann führt der Webbrowser diese Ressourcen zusammen und stellt das vollständige Dokument, die Webseite, dar.
Vom Browser ausgeführte Skripte können später weitere Ressourcen abrufen; der Browser aktualisiert die Webseite entsprechend.

Eine Webseite ist ein Hypertextdokument.
Das bedeutet, dass einige Teile des angezeigten Inhalts Links sind. Diese können aktiviert werden (gewöhnlich durch einen Mausklick), um eine neue Webseite abzurufen. So können Benutzer ihren User-Agent steuern und durch das Web navigieren.
Der Browser übersetzt diese Aktionen in HTTP-Anfragen und interpretiert die HTTP-Antworten, um dem Benutzer die Ergebnisse verständlich darzustellen.

### Der Webserver

Auf der anderen Seite des Kommunikationskanals steht der Server, der das vom Client angeforderte Dokument _bereitstellt_.
Nach außen erscheint ein Server als einzelner Rechner. Tatsächlich kann er jedoch aus mehreren Servern bestehen, die sich die Last teilen (Load Balancing), oder weitere Software umfassen, etwa Caches, einen Datenbankserver oder E-Commerce-Server. Diese können das Dokument bei Bedarf ganz oder teilweise erzeugen.

Ein Server muss kein einzelner Rechner sein: Auf demselben Rechner können mehrere Instanzen von Serversoftware betrieben werden.
Mit HTTP/1.1 und dem {{HTTPHeader("Host")}}-Header können sie sogar dieselbe IP-Adresse verwenden.

### Proxys

Zwischen Webbrowser und Server leiten zahlreiche Rechner und Geräte die HTTP-Nachrichten weiter.
Aufgrund des Schichtenmodells des Web-Stacks arbeiten die meisten davon auf der Transport-, Netzwerk- oder physischen Ebene. Auf der HTTP-Ebene bleiben sie unsichtbar, können die Leistung aber erheblich beeinflussen.
Systeme, die auf der Anwendungsschicht arbeiten, werden allgemein als **Proxys** bezeichnet.
Sie können transparent sein und empfangene Anfragen unverändert weiterleiten. Nicht transparente Proxys verändern dagegen eine Anfrage, bevor sie sie an den Server weitergeben.
Proxys können zahlreiche Aufgaben übernehmen:

- Caching (der Cache kann öffentlich oder privat sein, wie der Browser-Cache)
- Filterung (etwa durch einen Antivirenscan oder eine Kindersicherung)
- Load Balancing (damit mehrere Server unterschiedliche Anfragen bearbeiten können)
- Authentifizierung (um den Zugriff auf verschiedene Ressourcen zu kontrollieren)
- Protokollierung (um Verlaufsinformationen zu speichern)

## Grundlegende Aspekte von HTTP

### HTTP ist einfach

HTTP ist grundsätzlich so gestaltet, dass Menschen es lesen können. Das gilt trotz der zusätzlichen Komplexität, die HTTP/2 durch die Kapselung von HTTP-Nachrichten in Frames mit sich bringt.
Menschen können HTTP-Nachrichten lesen und verstehen. Das erleichtert Entwicklern das Testen und verringert die Komplexität für Einsteiger.

### HTTP ist erweiterbar

Die mit HTTP/1.0 eingeführten [HTTP-Header](/de/docs/Web/HTTP/Reference/Headers) erleichtern es, das Protokoll zu erweitern und neue Möglichkeiten auszuprobieren.
Neue Funktionen können sogar eingeführt werden, indem sich Client und Server auf die Bedeutung eines neuen Headers einigen.

### HTTP ist zustandslos, aber nicht sitzungslos

HTTP ist zustandslos: Zwischen zwei Anfragen, die nacheinander über dieselbe Verbindung ausgeführt werden, besteht keine Verknüpfung.
Das kann für Benutzer problematisch sein, die zusammenhängend mit bestimmten Seiten interagieren möchten, beispielsweise mit einem Warenkorb in einem Onlineshop.
Obwohl HTTP selbst zustandslos ist, ermöglichen HTTP-Cookies zustandsbehaftete Sitzungen.
Dank der Erweiterbarkeit durch Header werden HTTP-Cookies in den Ablauf eingebunden. So kann bei jeder HTTP-Anfrage derselbe Kontext beziehungsweise Zustand innerhalb einer Sitzung verwendet werden.

### HTTP und Verbindungen

Eine Verbindung wird auf der Transportschicht gesteuert und liegt damit grundsätzlich außerhalb des Zuständigkeitsbereichs von HTTP.
HTTP setzt nicht voraus, dass das zugrunde liegende Transportprotokoll verbindungsorientiert ist. Es muss lediglich _zuverlässig_ sein, also keine Nachrichten verlieren (oder in einem solchen Fall zumindest einen Fehler melden).
Von den beiden am häufigsten verwendeten Transportprotokollen im Internet ist TCP zuverlässig, UDP dagegen nicht.
HTTP/2 und frühere Versionen verwenden daher das verbindungsorientierte TCP, während HTTP/3 QUIC verwendet, das UDP um zuverlässige Übertragung ergänzt.

Bevor Client und Server eine HTTP-Anfrage und -Antwort austauschen können, müssen sie eine Verbindung herstellen.
Bei TCP erfordert dieser Vorgang mehrere Hin- und Rückübertragungen.
Standardmäßig öffnet HTTP/1.0 für jedes HTTP-Anfrage-Antwort-Paar eine eigene TCP-Verbindung.
Das ist weniger effizient, als eine einzelne TCP-Verbindung gemeinsam zu nutzen, wenn mehrere Anfragen kurz hintereinander gesendet werden.

Um diesen Nachteil abzumildern, führte HTTP/1.1 _Pipelining_ (das sich als schwierig zu implementieren erwies) und _persistente Verbindungen_ ein: Die zugrunde liegende TCP-Verbindung lässt sich mithilfe des {{HTTPHeader("Connection")}}-Headers teilweise steuern.
HTTP/2 ging noch einen Schritt weiter und führte Multiplexing von Nachrichten über eine einzelne Verbindung ein. Dadurch kann die Verbindung aktiv bleiben und effizienter genutzt werden.

HTTP/3 verwendet stattdessen QUIC als Transportprotokoll.
QUIC baut auf UDP auf und bietet zuverlässige, per Multiplexing übertragene Datenströme mit integrierter TLS-Verschlüsselung. Das verkürzt die Latenz beim Verbindungsaufbau und vermeidet {{Glossary("head_of_line_blocking", "Head-of-Line-Blocking")}} zwischen Datenströmen.

## Was sich mit HTTP steuern lässt

Die Erweiterbarkeit von HTTP hat im Laufe der Zeit mehr Kontrollmöglichkeiten und Funktionen für das Web ermöglicht.
Caching und Authentifizierung gehörten schon früh zur Funktionalität von HTTP.
Die Möglichkeit, die _Origin-Beschränkung_ zu lockern, kam dagegen erst in den 2010er-Jahren hinzu.

Hier sind einige häufig verwendete Funktionen, die sich mit HTTP steuern lassen:

- _[Caching](/de/docs/Web/HTTP/Guides/Caching)_:
  HTTP kann steuern, wie Dokumente zwischengespeichert werden.
  Der Server kann Proxys und Clients vorgeben, was sie wie lange zwischenspeichern sollen.
  Der Client kann zwischengeschaltete Cache-Proxys anweisen, das gespeicherte Dokument zu ignorieren.
- _Lockerung der Origin-Beschränkung_:
  Um Ausspähung und andere Eingriffe in die Privatsphäre zu verhindern, erzwingen Webbrowser eine strikte Trennung zwischen Websites.
  Nur Seiten mit **demselben Origin** können auf alle Informationen einer Webseite zugreifen.
  Diese Einschränkung kann für Server hinderlich sein. HTTP-Header können die strikte Trennung jedoch serverseitig lockern, sodass ein Dokument Informationen aus verschiedenen Domains zusammenführen kann. Dafür kann es sogar sicherheitsbezogene Gründe geben.
- _Authentifizierung_:
  Manche Seiten sind möglicherweise geschützt, sodass nur bestimmte Benutzer darauf zugreifen können.
  HTTP kann eine grundlegende Authentifizierung ermöglichen, entweder mithilfe des {{HTTPHeader("WWW-Authenticate")}}-Headers und ähnlicher Header oder durch das Einrichten einer bestimmten Sitzung mit [HTTP-Cookies](/de/docs/Web/HTTP/Guides/Cookies).
- _[Proxys und Tunneling](/de/docs/Web/HTTP/Guides/Proxy_servers_and_tunneling)_:
  Server oder Clients befinden sich häufig in Intranets und verbergen ihre tatsächliche IP-Adresse vor anderen Rechnern.
  HTTP-Anfragen durchlaufen dann Proxys, um diese Netzwerkgrenze zu überwinden.
  Nicht alle Proxys sind HTTP-Proxys.
  Das SOCKS-Protokoll arbeitet beispielsweise auf einer niedrigeren Ebene.
  Solche Proxys können auch andere Protokolle wie FTP verarbeiten.
- _Sitzungen_:
  Mit HTTP-Cookies lassen sich Anfragen mit dem Zustand auf dem Server verknüpfen.
  Dadurch entstehen Sitzungen, obwohl HTTP grundsätzlich ein zustandsloses Protokoll ist.
  Das ist nicht nur für Warenkörbe in Onlineshops nützlich, sondern auch für jede Website, auf der Benutzer die Ausgabe konfigurieren können.

## HTTP-Ablauf

Wenn ein Client mit einem Server kommunizieren möchte – sei es mit dem Zielserver oder einem zwischengeschalteten Proxy –, führt er die folgenden Schritte aus:

1. Eine Verbindung öffnen: Über die Verbindung werden eine oder mehrere Anfragen gesendet und Antworten empfangen.
   Bei HTTP/2 und früheren Versionen handelt es sich um eine TCP-Verbindung, bei HTTP/3 um eine QUIC-Verbindung.
   Der Client kann eine neue Verbindung öffnen, eine bestehende wiederverwenden oder mehrere Verbindungen zu den Servern öffnen.

2. Eine HTTP-Nachricht senden: HTTP-Nachrichten sind vor HTTP/2 für Menschen lesbar.
   Bei HTTP/2 sind diese Nachrichten in Frames gekapselt und können daher nicht direkt gelesen werden. Das Prinzip bleibt jedoch gleich.
   Zum Beispiel:

   ```http
   GET / HTTP/1.1
   Host: developer.mozilla.org
   Accept-Language: fr
   ```

3. Die vom Server gesendete Antwort lesen, beispielsweise:

   ```http
   HTTP/1.1 200 OK
   Date: Sat, 09 Oct 2010 14:28:02 GMT
   Server: Apache
   Last-Modified: Tue, 01 Dec 2009 20:18:22 GMT
   ETag: "51142bc1-7449-479b075b2891b"
   Accept-Ranges: bytes
   Content-Length: 29769
   Content-Type: text/html

   <!doctype html>… (here come the 29769 bytes of the requested web page)
   ```

4. Die Verbindung schließen oder für weitere Anfragen wiederverwenden.

Wenn HTTP-Pipelining aktiviert ist, können mehrere Anfragen gesendet werden, ohne auf den vollständigen Empfang der ersten Antwort zu warten.
HTTP-Pipelining hat sich in bestehenden Netzwerken, in denen ältere Software neben modernen Versionen eingesetzt wird, als schwierig zu implementieren erwiesen.
In HTTP/2 wurde HTTP-Pipelining durch das robustere Multiplexing von Anfragen in Frames abgelöst.

## HTTP-Nachrichten

HTTP-Nachrichten, wie sie in HTTP/1.1 und früheren Versionen definiert sind, können von Menschen gelesen werden.
In HTTP/2 sind diese Nachrichten in eine binäre Struktur, einen _Frame_, eingebettet. Das ermöglicht Optimierungen wie die Komprimierung von Headern und Multiplexing.
Auch wenn bei dieser HTTP-Version nur ein Teil der ursprünglichen HTTP-Nachricht gesendet wird, bleibt die Semantik jeder Nachricht unverändert. Der Client stellt die ursprüngliche HTTP/1.1-Anfrage (virtuell) wieder her.
Daher ist es hilfreich, HTTP/2-Nachrichten im HTTP/1.1-Format zu verstehen.

Es gibt zwei Arten von HTTP-Nachrichten: Anfragen und Antworten. Jede hat ihr eigenes Format.

### Anfragen

Ein Beispiel für eine HTTP-Anfrage:

![Überblick über eine HTTP-GET-Anfrage mit Headern](https://mdn.github.io/shared-assets/images/diagrams/http/overview/http-request.svg)

Anfragen bestehen aus den folgenden Bestandteilen:

- Einer HTTP-[Methode](/de/docs/Web/HTTP/Reference/Methods), meist einem Verb wie {{HTTPMethod("GET")}} oder {{HTTPMethod("POST")}} oder einem Substantiv wie {{HTTPMethod("OPTIONS")}} oder {{HTTPMethod("HEAD")}}. Sie legt fest, welchen Vorgang der Client ausführen möchte.
  Üblicherweise möchte ein Client eine Ressource abrufen (mit `GET`) oder den Wert eines [HTML-Formulars](/de/docs/Learn_web_development/Extensions/Forms) übermitteln (mit `POST`). In anderen Fällen können weitere Vorgänge erforderlich sein.
- Dem Pfad der abzurufenden Ressource: Das ist die URL der Ressource ohne Bestandteile, die bereits aus dem Kontext hervorgehen, beispielsweise ohne das {{Glossary("protocol", "Protokoll")}} (`http://`), die {{Glossary("domain", "Domain")}} (hier `developer.mozilla.org`) oder den TCP-{{Glossary("port", "Port")}} (hier `80`).
- Der Version des HTTP-Protokolls.
- Optionalen [Headern](/de/docs/Web/HTTP/Reference/Headers), die den Servern zusätzliche Informationen übermitteln.
- Bei manchen Methoden wie `POST` einem Body, ähnlich wie bei Antworten, der die gesendete Ressource enthält.

### Antworten

Ein Beispiel für eine Antwort:

![Überblick über eine HTTP-Antwort mit „200 OK“ auf eine GET-Anfrage einschließlich der Antwort-Header.](https://mdn.github.io/shared-assets/images/diagrams/http/overview/http-response.svg)

Antworten bestehen aus den folgenden Bestandteilen:

- Der verwendeten Version des HTTP-Protokolls.
- Einem [Statuscode](/de/docs/Web/HTTP/Reference/Status), der angibt, ob die Anfrage erfolgreich war und warum beziehungsweise warum nicht.
- Einer Statusmeldung, einer kurzen, nicht verbindlichen Beschreibung des Statuscodes.
- HTTP-[Headern](/de/docs/Web/HTTP/Reference/Headers), wie bei Anfragen.
- Optional einem Body, der die abgerufene Ressource enthält.

## Auf HTTP basierende APIs

Die am häufigsten verwendete HTTP-basierte API ist die [Fetch API](/de/docs/Web/API/Fetch_API), mit der sich HTTP-Anfragen aus JavaScript heraus senden lassen. Die Fetch API ersetzt die [`XMLHttpRequest`](/de/docs/Web/API/XMLHttpRequest)-API.

Eine weitere API, [Server-Sent Events](/de/docs/Web/API/Server-sent_events), ermöglicht es einem Server, über HTTP als Transportmechanismus Ereignisse an den Client zu senden. Die Kommunikation erfolgt dabei nur in eine Richtung.
Über die [`EventSource`](/de/docs/Web/API/EventSource)-Schnittstelle öffnet der Client eine Verbindung und richtet Event-Handler ein.
Der Browser des Clients wandelt die im HTTP-Datenstrom eintreffenden Nachrichten automatisch in entsprechende [`Event`](/de/docs/Web/API/Event)-Objekte um. Anschließend leitet er sie an die für den jeweiligen [`type`](/de/docs/Web/API/Event/type) registrierten Event-Handler weiter, sofern der Typ bekannt ist. Falls kein typspezifischer Event-Handler eingerichtet wurde, leitet er sie an den [`onmessage`](/de/docs/Web/API/EventSource/message_event)-Event-Handler weiter.

## Fazit

HTTP ist ein erweiterbares Protokoll, das sich leicht verwenden lässt.
Die Client-Server-Struktur und die Möglichkeit, Header hinzuzufügen, ermöglichen es HTTP, sich zusammen mit den wachsenden Möglichkeiten des Webs weiterzuentwickeln.

HTTP/2 erhöht zwar die Komplexität etwas, indem es HTTP-Nachrichten zur Verbesserung der Leistung in Frames einbettet. Die grundlegende Struktur der Nachrichten ist jedoch seit HTTP/1.0 gleich geblieben.
Der Ablauf einer Sitzung bleibt einfach und kann mit einem [HTTP-Netzwerkmonitor](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/index.html) untersucht und debuggt werden.

## Siehe auch

- [Entwicklung von HTTP](/de/docs/Web/HTTP/Guides/Evolution_of_HTTP)
- Glossarbegriffe:
  - {{Glossary("HTTP", "HTTP")}}
  - {{Glossary("HTTP_2", "HTTP/2")}}
  - {{Glossary("HTTP_3", "HTTP/3")}}
  - {{Glossary("QUIC", "QUIC")}}
