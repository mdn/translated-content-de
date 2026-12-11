---
title: HTTP-Header
short-title: Headers
slug: Web/HTTP/Reference/Headers
l10n:
  sourceCommit: 6d2e3efdf9ac0f62935d504c1fe87f5128e81f37
---

**HTTP-Header** ermöglichen es Client und Server, mit einer Anfrage oder Antwort zusätzliche Informationen zu übermitteln.
In HTTP/1.X besteht ein Header aus einem Namen, bei dem die Groß- und Kleinschreibung keine Rolle spielt, einem Doppelpunkt, optionalem Leerraum, der ignoriert wird, und schließlich einem Wert (zum Beispiel `Allow: POST`).
In HTTP/2 und neueren Versionen werden Header in Entwicklertools in Kleinbuchstaben angezeigt (`accept: */*`). Einer besonderen Gruppe von [Pseudo-Headern](/de/docs/Web/HTTP/Guides/Messages#pseudo-headers) wird ein Doppelpunkt vorangestellt (`:status: 200`).
Weitere Informationen zur Syntax der einzelnen Protokollversionen finden Sie auf der Seite [HTTP-Nachrichten](/de/docs/Web/HTTP/Guides/Messages).

Benutzerdefinierte, proprietäre Header wurden früher mit dem Präfix `X-` verwendet. Diese Konvention wurde jedoch 2012 in [RFC 6648](https://datatracker.ietf.org/doc/html/rfc6648) verworfen, da sie Schwierigkeiten verursachte, wenn nicht standardisierte Felder standardisiert wurden. Weitere Header sind im [IANA HTTP Field Name Registry](https://www.iana.org/assignments/http-fields) aufgeführt, dessen ursprünglicher Inhalt in [RFC 4229](https://datatracker.ietf.org/doc/html/rfc4229) definiert wurde.
Das IANA-Register führt Header auf, einschließlich [Informationen zu ihrem Status](https://github.com/protocol-registries/http-fields?tab=readme-ov-file#choosing-the-right-status).

Header lassen sich nach ihrem Kontext gruppieren:

- {{Glossary("Request_header", "Anfrage-Header")}}
  - : Enthalten weitere Informationen über die abzurufende Ressource oder über den Client, der sie anfordert.
- {{Glossary("Response_header", "Antwort-Header")}}
  - : Enthalten zusätzliche Informationen über die Antwort, etwa ihren Speicherort oder den Server, der sie bereitstellt.
- {{Glossary("Representation_header", "Repräsentations-Header")}}
  - : Enthalten Informationen über den Inhalt der Ressource, etwa ihren [MIME-Typ](/de/docs/Web/HTTP/Guides/MIME_types) oder eine angewendete Kodierung beziehungsweise Komprimierung.
- {{Glossary("Payload_header", "Nutzdaten-Header")}}
  - : Enthalten von der Repräsentation unabhängige Informationen über die Nutzdaten, darunter die Inhaltslänge und die für die Übertragung verwendete Kodierung.

Header lassen sich auch danach gruppieren, wie {{Glossary("Proxy_server", "Proxys")}} sie behandeln:

- End-to-End-Header
  - : Diese Header _müssen_ an den endgültigen Empfänger der Nachricht übertragen werden: bei einer Anfrage an den Server, bei einer Antwort an den Client. Zwischengeschaltete Proxys müssen sie unverändert weiterleiten, und Caches müssen sie speichern.
- Hop-by-Hop-Header
  - : Diese Header sind nur für eine einzelne Verbindung auf Transportebene relevant und _dürfen_ von Proxys _nicht_ weitergeleitet oder zwischengespeichert werden. Beachten Sie, dass sich nur Hop-by-Hop-Header über den Header {{HTTPHeader("Connection")}} festlegen lassen.

## Authentifizierung

- {{HTTPHeader("WWW-Authenticate")}}
  - : Definiert die Authentifizierungsmethode für den Zugriff auf eine Ressource.
- {{HTTPHeader("Authorization")}}
  - : Enthält die Anmeldedaten, mit denen sich ein User-Agent bei einem Server authentifiziert.
- {{HTTPHeader("Proxy-Authenticate")}}
  - : Definiert die Authentifizierungsmethode für den Zugriff auf eine Ressource hinter einem Proxyserver.
- {{HTTPHeader("Proxy-Authorization")}}
  - : Enthält die Anmeldedaten, mit denen sich ein User-Agent bei einem Proxyserver authentifiziert.

## Caching

- {{HTTPHeader("Age")}}
  - : Gibt in Sekunden an, wie lange sich das Objekt bereits in einem Proxy-Cache befindet.
- {{HTTPHeader("Cache-Control")}}
  - : Enthält Anweisungen für Caching-Mechanismen in Anfragen und Antworten.
- {{HTTPHeader("Clear-Site-Data")}}
  - : Löscht Browserdaten (z. B. Cookies, Speicher und Cache), die mit der anfordernden Website verknüpft sind.
- {{HTTPHeader("Expires")}}
  - : Gibt Datum und Uhrzeit an, ab denen die Antwort als veraltet gilt.
- {{HTTPHeader("No-Vary-Search")}} {{experimental_inline}}
  - : Legt Regeln dafür fest, wie die Abfrageparameter einer URL den Abgleich mit dem Cache beeinflussen. Diese Regeln bestimmen, ob dieselbe URL mit unterschiedlichen URL-Parametern als separate Einträge im Browser-Cache gespeichert werden soll.

## Compression Dictionary Transport

[Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport) ermöglicht es, die Übertragungsgröße von HTTP-Antworten mithilfe eines gemeinsam genutzten Komprimierungswörterbuchs zu verringern, statt das statische Standardwörterbuch der {{Glossary("Brotli_compression", "Brotli-Komprimierung")}} oder {{Glossary("Zstandard_compression", "Zstandard-Komprimierung")}} zu verwenden.

- {{HTTPHeader("Available-Dictionary")}}
  - : Mit diesem Anfrage-Header kann ein Browser das beste ihm verfügbare Wörterbuch angeben, das der Server für die Komprimierung verwenden kann.
- {{HTTPHeader("Dictionary-ID")}}
  - : Wird verwendet, wenn einem Browser bereits ein Wörterbuch für eine Ressource zur Verfügung steht und der Server im Header `Use-As-Dictionary` eine `id` für dieses Wörterbuch angegeben hat.
    Anfragen nach Ressourcen, für die das Wörterbuch verwendet werden kann, enthalten einen Header `Available-Dictionary` und die vom Server bereitgestellte Wörterbuch-`id` im Header `Dictionary-ID`.
- {{HTTPHeader("Use-As-Dictionary")}}
  - : Führt die Kriterien auf, unter denen das Wörterbuch für zukünftige Anfragen verwendet werden kann.

## Bedingte Anfragen

- {{HTTPHeader("Last-Modified")}}
  - : Das Datum der letzten Änderung der Ressource, das zum Vergleich mehrerer Versionen derselben Ressource verwendet wird. Es ist weniger genau als {{HTTPHeader("ETag")}}, lässt sich in manchen Umgebungen aber leichter berechnen. Bedingte Anfragen mit {{HTTPHeader("If-Modified-Since")}} und {{HTTPHeader("If-Unmodified-Since")}} verwenden diesen Wert, um das Verhalten der Anfrage zu ändern.
- {{HTTPHeader("ETag")}}
  - : Eine eindeutige Zeichenfolge, die die Version der Ressource identifiziert. Bedingte Anfragen mit {{HTTPHeader("If-Match")}} und {{HTTPHeader("If-None-Match")}} verwenden diesen Wert, um das Verhalten der Anfrage zu ändern.
- {{HTTPHeader("If-Match")}}
  - : Macht die Anfrage bedingt und wendet die Methode nur an, wenn die gespeicherte Ressource mit einem der angegebenen ETags übereinstimmt.
- {{HTTPHeader("If-None-Match")}}
  - : Macht die Anfrage bedingt und wendet die Methode nur an, wenn die gespeicherte Ressource mit _keinem_ der angegebenen ETags übereinstimmt. Dies wird verwendet, um Caches zu aktualisieren (bei sicheren Anfragen) oder zu verhindern, dass eine neue Ressource hochgeladen wird, wenn sie bereits vorhanden ist.
- {{HTTPHeader("If-Modified-Since")}}
  - : Macht die Anfrage bedingt und erwartet, dass die Ressource nur übertragen wird, wenn sie nach dem angegebenen Datum geändert wurde. So werden Daten nur übertragen, wenn der Cache veraltet ist.
- {{HTTPHeader("If-Unmodified-Since")}}
  - : Macht die Anfrage bedingt und erwartet, dass die Ressource nur übertragen wird, wenn sie nach dem angegebenen Datum nicht geändert wurde. Dadurch lässt sich sicherstellen, dass ein neues Fragment eines bestimmten Bereichs mit vorherigen Fragmenten übereinstimmt, oder eine optimistische Nebenläufigkeitskontrolle beim Ändern bestehender Dokumente umsetzen.
- {{HTTPHeader("Vary")}}
  - : Bestimmt, wie Anfrage-Header abgeglichen werden, um zu entscheiden, ob eine zwischengespeicherte Antwort verwendet werden kann, statt eine neue vom Ursprungsserver anzufordern.

## Verbindungsverwaltung

- {{HTTPHeader("Connection")}}
  - : Steuert, ob die Netzwerkverbindung nach Abschluss der aktuellen Transaktion geöffnet bleibt.
- {{HTTPHeader("Keep-Alive")}}
  - : Steuert, wie lange eine persistente Verbindung geöffnet bleiben soll.

## Inhaltsaushandlung

Weitere Einzelheiten finden Sie im Artikel zur [Inhaltsaushandlung](/de/docs/Web/HTTP/Guides/Content_negotiation).

- {{HTTPHeader("Accept")}}
  - : Informiert den Server darüber, welche {{Glossary("MIME_type", "Datentypen")}} zurückgesendet werden können.
- {{HTTPHeader("Accept-Encoding")}}
  - : Gibt den Kodierungsalgorithmus an, in der Regel einen [Komprimierungsalgorithmus](/de/docs/Web/HTTP/Guides/Compression), der auf die zurückgesendete Ressource angewendet werden kann.
- {{HTTPHeader("Accept-Language")}}
  - : Informiert den Server darüber, in welcher natürlichen Sprache die Antwort erwartet wird. Dies ist ein Hinweis und liegt nicht unbedingt vollständig unter der Kontrolle der Nutzer: Der Server sollte stets darauf achten, eine ausdrückliche Sprachwahl (etwa über ein Dropdown-Menü) nicht zu überschreiben.
- {{HTTPHeader("Accept-Patch")}}
  - : Ein Antwort-Header für die _Inhaltsaushandlung von Anfragen_, der angibt, welche [Medientypen](/de/docs/Web/HTTP/Guides/MIME_types) der Server in einer {{HTTPMethod("PATCH")}}-Anfrage verarbeiten kann.
- {{HTTPHeader("Accept-Post")}}
  - : Ein Antwort-Header für die _Inhaltsaushandlung von Anfragen_, der angibt, welche [Medientypen](/de/docs/Web/HTTP/Guides/MIME_types) der Server in einer {{HTTPMethod("POST")}}-Anfrage verarbeiten kann.
- {{HTTPHeader("Accept-Query")}}
  - : Ein Antwort-Header für die _Inhaltsaushandlung von Anfragen_, der angibt, welche [Medientypen](/de/docs/Web/HTTP/Guides/MIME_types) der Server in einer {{HTTPMethod("QUERY")}}-Anfrage verarbeiten kann.

## Steuerung

- {{HTTPHeader("Expect")}}
  - : Gibt Erwartungen an, die der Server erfüllen muss, um die Anfrage ordnungsgemäß zu verarbeiten.
- {{HTTPHeader("Max-Forwards")}}
  - : Gibt bei Verwendung von [`TRACE`](/de/docs/Web/HTTP/Reference/Methods/TRACE) die maximale Anzahl an Stationen an, die die Anfrage durchlaufen darf, bevor sie an den Absender zurückgesendet wird.

## Cookies

- {{HTTPHeader("Cookie")}}
  - : Enthält gespeicherte [HTTP-Cookies](/de/docs/Web/HTTP/Guides/Cookies), die der Server zuvor mit dem Header {{HTTPHeader("Set-Cookie")}} gesendet hat.
- {{HTTPHeader("Set-Cookie")}}
  - : Sendet Cookies vom Server an den User-Agent.

## CORS

Weitere Informationen finden Sie in der [CORS-Dokumentation](/de/docs/Web/HTTP/Guides/CORS).

- {{HTTPHeader("Access-Control-Allow-Credentials")}}
  - : Gibt an, ob die Antwort auf die Anfrage zugänglich gemacht werden darf, wenn das Anmeldedaten-Flag gesetzt ist.
- {{HTTPHeader("Access-Control-Allow-Headers")}}
  - : Wird als Antwort auf eine {{Glossary("Preflight_request", "Preflight-Anfrage")}} verwendet, um anzugeben, welche HTTP-Header bei der eigentlichen Anfrage verwendet werden dürfen.
- {{HTTPHeader("Access-Control-Allow-Methods")}}
  - : Gibt als Antwort auf eine Preflight-Anfrage die Methoden an, die beim Zugriff auf die Ressource erlaubt sind.
- {{HTTPHeader("Access-Control-Allow-Origin")}}
  - : Gibt an, ob die Antwort geteilt werden darf.
- {{HTTPHeader("Access-Control-Expose-Headers")}}
  - : Listet die Namen der Header auf, die als Teil der Antwort zugänglich gemacht werden dürfen.
- {{HTTPHeader("Access-Control-Max-Age")}}
  - : Gibt an, wie lange die Ergebnisse einer Preflight-Anfrage zwischengespeichert werden dürfen.
- {{HTTPHeader("Access-Control-Request-Headers")}}
  - : Wird beim Senden einer Preflight-Anfrage verwendet, um dem Server mitzuteilen, welche HTTP-Header bei der eigentlichen Anfrage verwendet werden.
- {{HTTPHeader("Access-Control-Request-Method")}}
  - : Wird beim Senden einer Preflight-Anfrage verwendet, um dem Server mitzuteilen, welche [HTTP-Methode](/de/docs/Web/HTTP/Reference/Methods) bei der eigentlichen Anfrage verwendet wird.
- {{HTTPHeader("Origin")}}
  - : Gibt an, von welchem Ursprung ein Abruf ausgeht.
- {{HTTPHeader("Timing-Allow-Origin")}}
  - : Gibt die Ursprünge an, die Werte von Attributen sehen dürfen, die über Funktionen der [Resource Timing API](/de/docs/Web/API/Performance_API/Resource_timing) abgerufen werden. Aufgrund von Cross-Origin-Beschränkungen würden diese Werte andernfalls als null gemeldet.

## Downloads

- {{HTTPHeader("Content-Disposition")}}
  - : Gibt an, ob die übertragene Ressource direkt angezeigt werden soll (das Standardverhalten ohne diesen Header) oder wie ein Download behandelt werden soll, sodass der Browser einen „Speichern unter“-Dialog anzeigt.

## Integritäts-Digests

- {{HTTPHeader("Content-Digest")}} {{experimental_inline}}
  - : Stellt einen {{Glossary("hash_function", "Digest")}} des in einer HTTP-Nachricht enthaltenen Oktettstroms (des Nachrichteninhalts) bereit, der von {{HTTPHeader("Content-Encoding")}} und {{HTTPHeader("Content-Range")}} abhängt.
- {{HTTPHeader("Repr-Digest")}} {{experimental_inline}}
  - : Stellt einen {{Glossary("hash_function", "Digest")}} der ausgewählten Repräsentation der Zielressource vor der Übertragung bereit.
    Anders als {{HTTPHeader("Content-Digest")}} berücksichtigt dieser Digest weder {{HTTPHeader("Content-Encoding")}} noch {{HTTPHeader("Content-Range")}}.
- {{HTTPHeader("Want-Content-Digest")}} {{experimental_inline}}
  - : Gibt an, dass ein {{HTTPHeader("Content-Digest")}}-Header gewünscht wird.
    Er ist das `Content-`-Gegenstück zu {{HTTPHeader("Want-Repr-Digest")}}.
- {{HTTPHeader("Want-Repr-Digest")}} {{experimental_inline}}
  - : Gibt an, dass ein {{HTTPHeader("Repr-Digest")}}-Header gewünscht wird.
    Er ist das `Repr-`-Gegenstück zu {{HTTPHeader("Want-Content-Digest")}}.

## Integritätsrichtlinie

- {{HTTPHeader("Integrity-Policy")}}
  - : Stellt sicher, dass alle Ressourcen eines bestimmten Typs, die der User-Agent lädt, Garantien für die [Subresource Integrity](/de/docs/Web/Security/Defenses/Subresource_Integrity) bieten.
- {{HTTPHeader("Integrity-Policy-Report-Only")}}
  - : Meldet vom User-Agent geladene Ressourcen, die gegen die Anforderungen an die [Subresource Integrity](/de/docs/Web/Security/Defenses/Subresource_Integrity) verstoßen würden, wenn die Integritätsrichtlinie (über den Header `Integrity-Policy`) durchgesetzt würde.

## Informationen zum Nachrichteninhalt

- {{HTTPHeader("Content-Length")}}
  - : Die Größe der Ressource als dezimale Anzahl von Bytes.
- {{HTTPHeader("Content-Type")}}
  - : Gibt den Medientyp der Ressource an.
- {{HTTPHeader("Content-Encoding")}}
  - : Gibt den Komprimierungsalgorithmus an.
- {{HTTPHeader("Content-Language")}}
  - : Beschreibt die natürlichen Sprachen, die für das Zielpublikum vorgesehen sind, damit Nutzer Inhalte anhand ihrer bevorzugten Sprache unterscheiden können.
- {{HTTPHeader("Content-Location")}}
  - : Gibt einen alternativen Speicherort für die zurückgegebenen Daten an.

## Nachrichtensignaturen

- {{HTTPHeader("Accept-Signature")}}
  - : Der Header [`Accept-Signature`](https://www.rfc-editor.org/info/rfc9421/#section-5.1) fordert eine signierte Antwort oder eine nachfolgende signierte Anfrage an und gibt dabei die zu signierenden Komponenten sowie Signaturparameter an.
- {{HTTPHeader("Signature")}}
  - : Der Header [`Signature`](https://www.rfc-editor.org/info/rfc9421/#section-4.2) enthält einen oder mehrere mit Bezeichnungen versehene Signaturwerte. Jede Bezeichnung entspricht einem Eintrag in `Signature-Input`.
- {{HTTPHeader("Signature-Input")}}
  - : Der Header [`Signature-Input`](https://www.rfc-editor.org/info/rfc9421/#section-4.1) identifiziert die geordnete Liste der Nachrichtenkomponenten, die von der jeweiligen Signatur abgedeckt werden, sowie deren Metadaten, etwa den Erstellungszeitpunkt und die Schlüsselkennung.

> [!NOTE]
> Diese Definitionen folgen RFC 9421. Der [Entwurf zu Signed HTTP Exchanges (SXG)](https://wicg.github.io/webpackage/draft-yasskin-http-origin-signed-responses.html) definiert ebenfalls `Accept-Signature` und `Signature`, allerdings mit inkompatibler Semantik, sowie einen eigenständigen Header `Signed-Headers`. Die einzige SXG-Implementierung in einem Browser, Chromium, unterstützt diese jedoch nicht als HTTP-Header.

## Präferenzen

Clients können in Anfragen Präferenzen übermitteln, um optionales Verhalten für Anfragen und Antworten anzugeben.
Die Serverantwort kann angeben, ob eine Präferenz angewendet wurde, wenn dies für den Client andernfalls nicht eindeutig wäre.
Browser unterstützen das Senden von Präferenzen über diese Header nicht nativ; sie werden in benutzerdefinierten, implementierungsspezifischen Clients verwendet.

- {{HTTPHeader("Prefer")}}
  - : Gibt Präferenzen für bestimmte Verhaltensweisen des Servers bei der Verarbeitung der Anfrage an. Beispielsweise kann damit ein minimaler Antwortinhalt (`return=minimal`) oder eine asynchrone Verarbeitung (`respond-async`) angefordert werden. Wenn der Header nicht unterstützt wird, verarbeitet der Server die Anfrage wie gewohnt.
- {{HTTPHeader("Preference-Applied")}}
  - : Teilt dem Client mit, welche im Header `Prefer` angegebenen Präferenzen der Server angewendet hat. Dieser Header wird nur in Antworten verwendet und macht die Behandlung der Präferenzen nachvollziehbar.

## Proxys

- {{HTTPHeader("Forwarded")}}
  - : Enthält Informationen von der clientseitigen Schnittstelle von Proxyservern, die verändert werden oder verloren gehen, wenn ein Proxy an der Weiterleitung der Anfrage beteiligt ist.
- {{HTTPHeader("Via")}}
  - : Wird von Forward- und Reverse-Proxys hinzugefügt und kann sowohl in Anfrage- als auch in Antwort-Headern vorkommen.

## Bereichsanfragen

HTTP-[Bereichsanfragen](/de/docs/Web/HTTP/Guides/Range_requests) ermöglichen es Clients, nur einen Teil einer Ressource vom Server anzufordern.
Sie sind nützlich für Anwendungen wie Mediaplayer mit wahlfreiem Zugriff, Datenwerkzeuge, die nur einen Teil einer großen Datei benötigen, und Download-Manager, mit denen Nutzer Downloads anhalten und fortsetzen können.

- {{HTTPHeader("Accept-Ranges")}}
  - : Gibt an, ob der Server Bereichsanfragen unterstützt und, falls ja, in welcher Einheit der Bereich angegeben werden kann.
- {{HTTPHeader("Range")}}
  - : Gibt den Teil eines Dokuments an, den der Server zurückgeben soll.
- {{HTTPHeader("If-Range")}}
  - : Erstellt eine bedingte Bereichsanfrage, die nur erfüllt wird, wenn das angegebene ETag oder Datum mit der entfernten Ressource übereinstimmt. So wird verhindert, dass zwei Bereiche aus unterschiedlichen, inkompatiblen Versionen der Ressource heruntergeladen werden.
- {{HTTPHeader("Content-Range")}}
  - : Gibt an, an welcher Stelle im vollständigen Nachrichteninhalt eine Teilnachricht einzuordnen ist.

## Weiterleitungen

- {{HTTPHeader("Location")}}
  - : Gibt die URL an, zu der eine Seite weitergeleitet werden soll.
- {{HTTPHeader("Refresh")}}
  - : Weist den Browser an, die Seite neu zu laden oder zu einer anderen Seite weiterzuleiten. Akzeptiert denselben Wert wie das `meta`-Element mit [`http-equiv="refresh"`](/de/docs/Web/HTML/Reference/Elements/meta/http-equiv).

## Anfragekontext

- {{HTTPHeader("From")}}
  - : Enthält die Internet-E-Mail-Adresse einer Person, die den anfragenden User-Agent steuert.
- {{HTTPHeader("Host")}}
  - : Gibt den Domainnamen des Servers (für virtuelles Hosting) und optional die TCP-Portnummer an, auf der der Server Verbindungen entgegennimmt.
- {{HTTPHeader("Referer")}}
  - : Die Adresse der vorherigen Webseite, von der aus einem Link zur aktuell angeforderten Seite gefolgt wurde.
- {{HTTPHeader("Referrer-Policy")}}
  - : Regelt, welche Referrer-Informationen im Header {{HTTPHeader("Referer")}} bei Anfragen übermittelt werden.
- {{HTTPHeader("User-Agent")}}
  - : Enthält eine charakteristische Zeichenfolge, anhand derer Kommunikationspartner im Netzwerk den Anwendungstyp, das Betriebssystem, den Softwareanbieter oder die Softwareversion des anfragenden User-Agents identifizieren können.

## Antwortkontext

- {{HTTPHeader("Allow")}}
  - : Listet die HTTP-Anfragemethoden auf, die eine Ressource unterstützt.
- {{HTTPHeader("Server")}}
  - : Enthält Informationen über die Software, mit der der Ursprungsserver die Anfrage verarbeitet.

## Sicherheit

- {{HTTPHeader("Cross-Origin-Embedder-Policy")}} (COEP)
  - : Ermöglicht es einem Server, eine Einbettungsrichtlinie für ein bestimmtes Dokument festzulegen.
- {{HTTPHeader("Cross-Origin-Embedder-Policy-Report-Only")}}
  - : Meldet im Modus `no-cors` geladene Cross-Origin-Ressourcen, die durch {{HTTPHeader("Cross-Origin-Embedder-Policy")}} blockiert würden, ohne sie zu blockieren.
- {{HTTPHeader("Cross-Origin-Opener-Policy")}} (COOP)
  - : Verhindert, dass andere Domains ein Fenster öffnen oder steuern.
- {{HTTPHeader("Cross-Origin-Resource-Policy")}} (CORP)
  - : Verhindert, dass andere Domains die Antwort der Ressourcen lesen, auf die dieser Header angewendet wird. Siehe auch den [Artikel zur Erklärung von CORP](/de/docs/Web/Security/Practical_implementation_guides/CORP).
- {{HTTPHeader("Content-Security-Policy")}} ({{Glossary("CSP", "CSP")}})
  - : Steuert, welche Ressourcen der User-Agent für eine bestimmte Seite laden darf.
- {{HTTPHeader("Content-Security-Policy-Report-Only")}}
  - : Ermöglicht Webentwicklern, Richtlinien zu erproben, indem sie deren Auswirkungen überwachen, ohne sie durchzusetzen. Die Berichte über Verstöße bestehen aus {{Glossary("JSON", "JSON")}}-Dokumenten, die per HTTP-`POST`-Anfrage an die angegebene URI gesendet werden.
- {{HTTPHeader("Expect-CT")}} {{deprecated_inline}}
  - : Ermöglicht es Websites, Berichte und die Durchsetzung von [Certificate Transparency](/de/docs/Web/Security/Defenses/Certificate_Transparency) zu aktivieren, um die Verwendung fehlerhaft ausgestellter Zertifikate für die Website zu erkennen.
- {{HTTPHeader("Permissions-Policy")}}
  - : Bietet einen Mechanismus, um die Nutzung von Browserfunktionen im eigenen Frame einer Website sowie in eingebetteten {{htmlelement("iframe")}}s zu erlauben oder zu verbieten.
- {{HTTPHeader("Reporting-Endpoints")}} {{experimental_inline}}
  - : Antwort-Header, mit dem Websitebetreiber einen oder mehrere Endpunkte für den Empfang von Fehlern wie Berichten über CSP-Verstöße, {{HTTPHeader("Cross-Origin-Opener-Policy")}}-Berichten oder anderen allgemeinen Verstößen angeben können.
- {{HTTPHeader("Strict-Transport-Security")}} ({{Glossary("HSTS", "HSTS")}})
  - : Erzwingt die Kommunikation über HTTPS statt über HTTP.
- {{HTTPHeader("Upgrade-Insecure-Requests")}}
  - : Signalisiert dem Server, dass der Client eine verschlüsselte und authentifizierte Antwort bevorzugt und die Direktive {{CSP("upgrade-insecure-requests")}} verarbeiten kann.
- {{HTTPHeader("X-Content-Type-Options")}}
  - : Deaktiviert MIME-Sniffing und zwingt den Browser, den in {{HTTPHeader("Content-Type")}} angegebenen Typ zu verwenden.
- {{HTTPHeader("X-Frame-Options")}} (XFO)
  - : Gibt an, ob ein Browser eine Seite in einem {{HTMLElement("frame")}}, {{HTMLElement("iframe")}}, {{HTMLElement("embed")}} oder {{HTMLElement("object")}} darstellen darf.
- {{HTTPHeader("X-Permitted-Cross-Domain-Policies")}}
  - : Eine domänenübergreifende Richtliniendatei kann Clients wie Adobe Acrobat oder Apache Flex die Verarbeitung von Daten über Domain-Grenzen hinweg erlauben, die durch die [Same-Origin-Policy](/de/docs/Web/Security/Defenses/Same-origin_policy) andernfalls eingeschränkt wäre.
    Der Header `X-Permitted-Cross-Domain-Policies` überschreibt solche Richtliniendateien, sodass Clients unerwünschte Anfragen weiterhin blockieren.
- {{HTTPHeader("X-Powered-By")}}
  - : Kann von Hosting-Umgebungen oder anderen Frameworks gesetzt werden und enthält Informationen über sie, ohne der Anwendung oder ihren Besuchern einen Nutzen zu bieten. Entfernen Sie diesen Header, um potenzielle Schwachstellen nicht offenzulegen.
- {{HTTPHeader("X-XSS-Protection")}}
  - : Aktiviert die Filterung von Cross-Site-Scripting.

### Fetch-Metadata-Anfrage-Header

{{Glossary("Fetch_metadata_request_header", "Fetch-Metadata-Anfrage-Header")}} liefern Informationen über den Kontext, aus dem eine Anfrage stammt. Ein Server kann anhand der Herkunft der Anfrage und der vorgesehenen Verwendung der Ressource entscheiden, ob er die Anfrage zulässt.

- {{HTTPHeader("Sec-Fetch-Site")}}
  - : Gibt die Beziehung zwischen dem Ursprung des Anfrageauslösers und dem Ursprung des Ziels an. Es handelt sich um einen strukturierten Header, dessen Wert ein Token mit den möglichen Werten `cross-site`, `same-origin`, `same-site` und `none` ist.
- {{HTTPHeader("Sec-Fetch-Mode")}}
  - : Teilt einem Server den Modus der Anfrage mit. Es handelt sich um einen strukturierten Header, dessen Wert ein Token mit den möglichen Werten `cors`, `navigate`, `no-cors`, `same-origin` und `websocket` ist.
- {{HTTPHeader("Sec-Fetch-User")}}
  - : Gibt an, ob eine Navigationsanfrage durch eine Nutzeraktivierung ausgelöst wurde. Es handelt sich um einen strukturierten Header mit einem booleschen Wert: `?0` für falsch und `?1` für wahr.
- {{HTTPHeader("Sec-Fetch-Dest")}}
  - : Gibt das Ziel der Anfrage an. Es handelt sich um einen strukturierten Header, dessen Wert ein Token mit den möglichen Werten `audio`, `audioworklet`, `document`, `embed`, `empty`, `font`, `image`, `manifest`, `object`, `paintworklet`, `report`, `script`, `serviceworker`, `sharedworker`, `style`, `track`, `video`, `worker` und `xslt` ist.

Die folgenden Anfrage-Header gehören nicht _im engeren Sinne_ zu den „Fetch-Metadata-Anfrage-Headern“, liefern aber ebenfalls Informationen darüber, wie eine Ressource verwendet werden soll. Ein Server kann sie nutzen, um sein Caching-Verhalten oder die zurückgegebenen Informationen anzupassen:

- {{HTTPHeader("Sec-Purpose")}}
  - : Gibt den Zweck der Anfrage an, wenn die Ressource nicht unmittelbar vom User-Agent verwendet werden soll. Der Header hat derzeit einen möglichen Wert: `prefetch`. Dieser gibt an, dass die Ressource vorsorglich für eine mögliche spätere Navigation abgerufen wird.
- {{HTTPHeader("Service-Worker-Navigation-Preload")}}
  - : Ein Anfrage-Header, der bei einer vorsorglichen Anfrage zum Abrufen einer Ressource mittels [`fetch()`](/de/docs/Web/API/Window/fetch) während des Starts eines Service Workers gesendet wird. Der mit [`NavigationPreloadManager.setHeaderValue()`](/de/docs/Web/API/NavigationPreloadManager/setHeaderValue) festgelegte Wert kann einem Server signalisieren, dass er eine andere Ressource als bei einem gewöhnlichen `fetch()`-Aufruf zurückgeben soll.

## Header für den Speicherzugriff beim Abrufen

Diese Header ermöglichen einen erweiterten Ablauf für die [Storage Access API](/de/docs/Web/API/Storage_Access_API).

- {{HTTPHeader("Sec-Fetch-Storage-Access")}}
  - : Gibt den Status des Speicherzugriffs für den aktuellen Abrufkontext an: `none`, `inactive` oder `active`.
    Der Server kann mit `Activate-Storage-Access` antworten und den Browser auffordern, eine `inactive`-Berechtigung zu aktivieren und die Anfrage zu wiederholen. Bei `active` kann er damit veranlassen, dass eine Ressource mit Zugriff auf ihre Drittanbieter-Cookies geladen wird.
- {{HTTPHeader("Activate-Storage-Access")}}
  - : Wird als Antwort auf `Sec-Fetch-Storage-Access` verwendet, um anzugeben, dass der Browser eine bestehende Berechtigung für sicheren Zugriff aktivieren und die Anfrage mit Cookies wiederholen kann. Ist die Berechtigung bereits aktiviert, kann er eine Ressource mit Cookie-Zugriff laden.

## Server-Sent Events

- {{HTTPHeader("Reporting-Endpoints")}}
  - : Antwort-Header zur Angabe von Serverendpunkten, an die der Browser bei Verwendung der [Reporting API](/de/docs/Web/API/Reporting_API) Warn- und Fehlerberichte senden soll.
- {{HTTPHeader("Report-To")}} {{deprecated_inline}} {{non-standard_inline}}
  - : Antwort-Header zur Angabe von Serverendpunkten, an die der Browser bei Verwendung der [Reporting API](/de/docs/Web/API/Reporting_API) Warn- und Fehlerberichte senden soll.

## Übertragungskodierung

- {{HTTPHeader("Transfer-Encoding")}}
  - : Gibt die Kodierungsform an, mit der die Ressource sicher an den Nutzer übertragen wird.
- {{HTTPHeader("TE")}}
  - : Gibt an, welche Übertragungskodierungen der User-Agent akzeptiert.
- {{HTTPHeader("Trailer")}}
  - : Ermöglicht es dem Absender, am Ende einer in Blöcke aufgeteilten Nachricht zusätzliche Felder einzufügen.

## WebSockets

Header, die von der [WebSockets API](/de/docs/Web/API/WebSockets_API) beim [WebSocket-Handshake](/de/docs/Web/API/WebSockets_API/Writing_WebSocket_servers#the_websocket_handshake) verwendet werden:

- {{HTTPHeader("Sec-WebSocket-Accept")}}
  - : Antwort-Header, der angibt, dass der Server bereit ist, auf eine WebSocket-Verbindung umzusteigen.
- {{HTTPHeader("Sec-WebSocket-Extensions")}}
  - : In Anfragen gibt dieser Header die vom Client unterstützten WebSocket-Erweiterungen in der bevorzugten Reihenfolge an.
    In Antworten gibt er die Erweiterung an, die der Server anhand der Präferenzen des Clients ausgewählt hat.
- {{HTTPHeader("Sec-WebSocket-Key")}}
  - : Anfrage-Header mit einem Schlüssel, der bestätigt, dass der Client ausdrücklich beabsichtigt, einen `WebSocket` zu öffnen.
- {{HTTPHeader("Sec-WebSocket-Protocol")}}
  - : In Anfragen gibt dieser Header die vom Client unterstützten Unterprotokolle in der bevorzugten Reihenfolge an.
    In Antworten gibt er das Unterprotokoll an, das der Server anhand der Präferenzen des Clients ausgewählt hat.
- {{HTTPHeader("Sec-WebSocket-Version")}}
  - : In Anfragen gibt dieser Header die Version des WebSocket-Protokolls an, die der Client verwendet.
    In Antworten wird er nur gesendet, wenn der Server die angeforderte Protokollversion nicht unterstützt, und listet die unterstützten Versionen auf.

## Sonstiges

- {{HTTPHeader("Alt-Svc")}}
  - : Listet alternative Wege auf, über die dieser Dienst erreichbar ist.
- {{HTTPHeader("Alt-Used")}}
  - : Identifiziert den verwendeten alternativen Dienst.
- {{HTTPHeader("Date")}}
  - : Enthält Datum und Uhrzeit der Erstellung der Nachricht.
- {{HTTPHeader("Link")}}
  - : Dieses Entity-Header-Feld ermöglicht es, einen oder mehrere Links in HTTP-Headern zu serialisieren. Es ist semantisch gleichwertig mit dem HTML-Element {{HTMLElement("link")}}.
- {{HTTPHeader("Retry-After")}}
  - : Gibt an, wie lange der User-Agent warten soll, bevor er eine Folgeanfrage sendet.
- {{HTTPHeader("Server-Timing")}}
  - : Übermittelt eine oder mehrere Metriken und Beschreibungen für den jeweiligen Anfrage-Antwort-Zyklus.
- {{HTTPHeader("Service-Worker")}}
  - : Wird beim Abrufen der Skriptressource eines Service Workers mitgesendet.
    Dieser Header hilft Administratoren, Anfragen nach Service-Worker-Skripten zu Überwachungszwecken zu protokollieren.
- {{HTTPHeader("Service-Worker-Allowed")}}
  - : Wird verwendet, um die [Pfadbeschränkung](/de/docs/Web/API/Service_Worker_API/Using_Service_Workers#why_is_my_service_worker_failing_to_register) aufzuheben, indem dieser Header [in die Antwort für das Service-Worker-Skript](https://w3c.github.io/ServiceWorker/#service-worker-script-response) aufgenommen wird.
- {{HTTPHeader("SourceMap")}}
  - : Verweist auf eine {{Glossary("source_map", "Source Map")}}, damit Debugger statt des generierten oder transformierten Codes den ursprünglichen Quellcode schrittweise durchlaufen können.
- {{HTTPHeader("Upgrade")}}
  - : Dieser nur in HTTP/1.1 verfügbare Header kann eine bereits bestehende Client-Server-Verbindung auf ein anderes Protokoll umstellen, ohne das Transportprotokoll zu wechseln. So kann ein Client beispielsweise eine Verbindung von HTTP 1.1 auf HTTP 2.0 oder eine HTTP- beziehungsweise HTTPS-Verbindung auf WebSocket umstellen.
- {{HTTPHeader("Priority")}}
  - : Gibt einen Hinweis auf die Priorität einer bestimmten Ressourcenanfrage innerhalb einer bestimmten Verbindung.
    Der Wert kann in einer Anfrage gesendet werden, um die Priorität des Clients anzugeben, oder in einer Antwort, wenn der Server die Anfrage neu priorisiert.

## Experimentelle Header

### Header für Attribution Reporting

Die [Attribution Reporting API](/de/docs/Web/API/Attribution_Reporting_API) ermöglicht es Entwicklern, Conversions zu messen – beispielsweise wenn ein Nutzer auf eine auf einer Website eingebettete Anzeige klickt und anschließend auf der Website des Anbieters den beworbenen Artikel kauft – und Berichte darüber abzurufen. Dabei verwendet sie keine Tracking-Cookies von Drittanbietern, sondern verschiedene Header, um **Quellen** und **Trigger** zu registrieren, deren Zuordnung eine Conversion anzeigt.

- {{HTTPHeader("Attribution-Reporting-Eligible")}}
  - : Gibt an, dass die Antwort auf die aktuelle Anfrage an Attribution Reporting teilnehmen kann, indem eine Attributionsquelle oder ein Attributionstrigger registriert wird.
- {{HTTPHeader("Attribution-Reporting-Register-Source")}}
  - : Wird in die Antwort auf eine Anfrage aufgenommen, die einen Header `Attribution-Reporting-Eligible` enthielt, und dient zur Registrierung einer Attributionsquelle.
- {{HTTPHeader("Attribution-Reporting-Register-Trigger")}}
  - : Wird in die Antwort auf eine Anfrage aufgenommen, die einen Header `Attribution-Reporting-Eligible` enthielt, und dient zur Registrierung eines Attributionstriggers.

### Client Hints

HTTP-[Client Hints](/de/docs/Web/HTTP/Guides/Client_hints) sind Anfrage-Header, die nützliche Informationen über den Client bereitstellen, etwa den Gerätetyp und die Netzwerkbedingungen. Dadurch können Server die bereitgestellten Inhalte an diese Bedingungen anpassen.

Server fordern die für sie relevanten Client-Hint-Header mithilfe von {{HTTPHeader("Accept-CH")}} beim Client an. Dieser kann die angeforderten Header anschließend in weitere Anfragen aufnehmen.

- {{HTTPHeader("Accept-CH")}}
  - : Server können die Unterstützung für Client Hints über das Header-Feld `Accept-CH` oder ein entsprechendes HTML-Element `<meta>` mit dem Attribut [`http-equiv`](/de/docs/Web/HTML/Reference/Elements/meta/http-equiv) bekannt geben.
- {{HTTPHeader("Critical-CH")}} {{experimental_inline}}
  - : Server verwenden `Critical-CH` zusammen mit {{HTTPHeader("Accept-CH")}}, um anzugeben, dass akzeptierte Client Hints zugleich [kritische Client Hints](/de/docs/Web/HTTP/Guides/Client_hints#critical_client_hints) sind.

Die verschiedenen Kategorien von Client Hints sind nachfolgend aufgeführt.

#### User-Agent-Client-Hints

[UA-Client-Hints](/de/docs/Web/HTTP/Guides/Client_hints#user_agent_client_hints) sind Anfrage-Header, die Informationen über den User-Agent, die Plattform beziehungsweise Architektur, auf der er ausgeführt wird, sowie über Präferenzen bereitstellen, die im User-Agent oder auf der Plattform festgelegt wurden:

- {{HTTPHeader("Sec-CH-UA")}} {{experimental_inline}}
  - : Marke und Version des User-Agents.
- {{HTTPHeader("Sec-CH-UA-Arch")}} {{experimental_inline}}
  - : Architektur der zugrunde liegenden Plattform des User-Agents.
- {{HTTPHeader("Sec-CH-UA-Bitness")}} {{experimental_inline}}
  - : Bitbreite der zugrunde liegenden CPU-Architektur des User-Agents (beispielsweise „64“ Bit).
- {{HTTPHeader("Sec-CH-UA-Form-Factors")}} {{experimental_inline}}
  - : Formfaktoren des User-Agents, die beschreiben, wie Nutzer mit ihm interagieren.
- {{HTTPHeader("Sec-CH-UA-Full-Version")}} {{deprecated_inline}}
  - : Vollständige Versionszeichenfolge des User-Agents.
- {{HTTPHeader("Sec-CH-UA-Full-Version-List")}} {{experimental_inline}}
  - : Vollständige Version jeder Marke in der Markenliste des User-Agents.
- {{HTTPHeader("Sec-CH-UA-Mobile")}} {{experimental_inline}}
  - : Gibt an, dass der User-Agent auf einem Mobilgerät ausgeführt wird oder allgemein eine „mobile“ Nutzungserfahrung bevorzugt.
- {{HTTPHeader("Sec-CH-UA-Model")}} {{experimental_inline}}
  - : Gerätemodell des User-Agents.
- {{HTTPHeader("Sec-CH-UA-Platform")}} {{experimental_inline}}
  - : Zugrunde liegendes Betriebssystem beziehungsweise zugrunde liegende Plattform des User-Agents.
- {{HTTPHeader("Sec-CH-UA-Platform-Version")}} {{experimental_inline}}
  - : Version des zugrunde liegenden Betriebssystems des User-Agents.
- {{HTTPHeader("Sec-CH-UA-WoW64")}} {{experimental_inline}}
  - : Gibt an, ob die ausführbare Datei des User-Agents unter 64-Bit-Windows im 32-Bit-Modus ausgeführt wird.
- {{HTTPHeader("Sec-CH-Prefers-Color-Scheme")}} {{experimental_inline}}
  - : Präferenz des Nutzers für ein dunkles oder helles Farbschema.
- {{HTTPHeader("Sec-CH-Prefers-Reduced-Motion")}} {{experimental_inline}}
  - : Präferenz des Nutzers für weniger Animationen und Verschiebungen des Inhaltslayouts.
- {{HTTPHeader("Sec-CH-Prefers-Reduced-Transparency")}} {{experimental_inline}}
  - : Anfrage-Header, der angibt, dass der User-Agent eine geringere Transparenz bevorzugt.

> [!NOTE]
> User-Agent-Client-Hints sind innerhalb von [Fenced Frames](/de/docs/Web/API/Fenced_frame_API) nicht verfügbar, da sie auf der Delegation über die [Permissions Policy](/de/docs/Web/HTTP/Guides/Permissions_Policy) beruhen, die zur Offenlegung von Daten genutzt werden könnte.

#### Client Hints für Geräte und responsive Bilder

- {{HTTPHeader("Sec-CH-Device-Memory")}} {{experimental_inline}}
  - : Ungefähre Größe des verfügbaren Arbeitsspeichers des Clients. Dies ist Teil der [Device Memory API](/de/docs/Web/API/Device_Memory_API).
- {{HTTPHeader("Sec-CH-DPR")}} {{experimental_inline}}
  - : Anfrage-Header, der das Geräte-Pixelverhältnis des Clients angibt (die Anzahl physischer {{Glossary("device_pixel", "Gerätepixel")}} pro {{Glossary("CSS_pixel", "CSS-Pixel")}}).
- {{HTTPHeader("Sec-CH-Viewport-Height")}} {{experimental_inline}}
  - : Anfrage-Header, der die Höhe des Layout-Viewports des Clients in {{Glossary("CSS_pixel", "CSS-Pixeln")}} angibt.
- {{HTTPHeader("Sec-CH-Viewport-Width")}} {{experimental_inline}}
  - : Anfrage-Header, der die Breite des Layout-Viewports des Clients in {{Glossary("CSS_pixel", "CSS-Pixeln")}} angibt.
- {{HTTPHeader("Sec-CH-Width")}} {{experimental_inline}}
  - : Anfrage-Header, der die Breite des Bildes in {{Glossary("CSS_pixel", "CSS-Pixeln")}} angibt.

##### Veraltete Client Hints für Geräte und responsive Bilder

- {{HTTPHeader("Device-Memory")}} {{deprecated_inline}} {{non-standard_inline}}
  - : Standardisiert als {{HTTPHeader("Sec-CH-Device-Memory")}}
- {{HTTPHeader("DPR")}} {{deprecated_inline}} {{non-standard_inline}}
  - : Standardisiert als {{HTTPHeader("Sec-CH-DPR")}}
- {{HTTPHeader("Viewport-Width")}} {{deprecated_inline}} {{non-standard_inline}}
  - : Standardisiert als {{HTTPHeader("Sec-CH-Viewport-Width")}}
- {{HTTPHeader("Width")}} {{deprecated_inline}} {{non-standard_inline}}
  - : Standardisiert als {{HTTPHeader("Sec-CH-Width")}}

#### Netzwerk-Client-Hints

Netzwerk-Client-Hints ermöglichen es einem Server, anhand der Nutzerpräferenzen sowie der Bandbreite und Latenz des Netzwerks zu entscheiden, welche Informationen er sendet.

- {{HTTPHeader("Downlink")}} {{experimental_inline}}
  - : Ungefähre Bandbreite der Verbindung des Clients zum Server in Mbit/s. Dies ist Teil der [Network Information API](/de/docs/Web/API/Network_Information_API).
- {{HTTPHeader("ECT")}} {{experimental_inline}}
  - : Der {{Glossary("effective_connection_type", "effektive Verbindungstyp")}} („Netzwerkprofil“), der am besten zur Latenz und Bandbreite der Verbindung passt. Dies ist Teil der [Network Information API](/de/docs/Web/API/Network_Information_API).
- {{HTTPHeader("RTT")}} {{experimental_inline}}
  - : Umlaufzeit (RTT) auf Anwendungsebene in Millisekunden, einschließlich der Verarbeitungszeit des Servers. Dies ist Teil der [Network Information API](/de/docs/Web/API/Network_Information_API).
- {{HTTPHeader("Save-Data")}} {{experimental_inline}}
  - : Die Zeichenfolge `on`, die angibt, dass der User-Agent einen geringeren Datenverbrauch bevorzugt.

### Datenschutz

- {{HTTPHeader("DNT")}} {{deprecated_inline}} {{non-standard_inline}}
  - : Anfrage-Header, der die Tracking-Präferenz des Nutzers angibt („Do Not Track“).
    Er wurde zugunsten von Global Privacy Control (GPC) verworfen. GPC wird Servern über den Header {{HTTPHeader("Sec-GPC")}} mitgeteilt und ist für Clients über [`navigator.globalPrivacyControl`](/de/docs/Web/API/Navigator/globalPrivacyControl) zugänglich.
- {{HTTPHeader("Tk")}} {{deprecated_inline}} {{non-standard_inline}}
  - : Antwort-Header, der den Tracking-Status angibt, der für die zugehörige Anfrage galt. Wird zusammen mit DNT verwendet.
- {{HTTPHeader("Sec-GPC")}} {{non-standard_inline}} {{experimental_inline}}
  - : Gibt an, ob der Nutzer der Weitergabe oder dem Verkauf seiner personenbezogenen Daten durch eine Website oder einen Dienst an Dritte zustimmt.

### Sicherheit

- {{HTTPHeader("Origin-Agent-Cluster")}} {{experimental_inline}}
  - : Antwort-Header, der angibt, dass das zugehörige [`Document`](/de/docs/Web/API/Document) in einem _nach Ursprung getrennten [Agent-Cluster](https://tc39.es/ecma262/#sec-agent-clusters)_ platziert werden soll.
    Diese Isolierung ermöglicht es User-Agents, implementierungsspezifische Ressourcen wie Prozesse oder Threads effizienter auf Agent-Cluster zu verteilen.

### Server-Sent Events

- {{HTTPHeader("NEL")}} {{experimental_inline}}
  - : Definiert einen Mechanismus, mit dem Entwickler eine Richtlinie für die Meldung von Netzwerkfehlern festlegen können.

### Topics API

Die Topics API bietet Entwicklern einen Mechanismus, um Anwendungsfälle wie interessenbasierte Werbung (IBA) umzusetzen.
Weitere Informationen finden Sie in der Dokumentation zur [Topics API](/de/docs/Web/API/Topics_API).

- {{HTTPHeader("Observe-Browsing-Topics")}} {{experimental_inline}} {{non-standard_inline}}
  - : Antwort-Header, mit dem Interessenthemen, die aus der URL einer aufrufenden Website abgeleitet wurden, als in der Antwort beobachtet markiert werden. Die zugehörige Anfrage wird von einer Funktion erzeugt, die die Topics API aktiviert.
- {{HTTPHeader("Sec-Browsing-Topics")}} {{experimental_inline}} {{non-standard_inline}}
  - : Anfrage-Header, der die für den aktuellen Nutzer ausgewählten Themen zusammen mit der zugehörigen Anfrage übermittelt. Eine Werbetechnologieplattform verwendet diese Themen, um eine personalisierte Anzeige auszuwählen.

### Sonstiges

- {{HTTPHeader("Early-Data")}} {{experimental_inline}}
  - : Gibt an, dass die Anfrage über TLS Early Data übertragen wurde.
- {{HTTPHeader("Idempotency-Key")}} {{experimental_inline}}
  - : Stellt einen eindeutigen Schlüssel für `POST`- und `PATCH`-Anfragen bereit, mit dem diese idempotent ausgeführt werden können.
- {{HTTPHeader("Set-Login")}} {{experimental_inline}}
  - : Antwort-Header, mit dem ein föderierter Identitätsanbieter (IdP) seinen Anmeldestatus festlegt, also angibt, ob im aktuellen Browser Nutzer beim IdP angemeldet sind.
    Der Browser speichert diesen Status und verwendet ihn für die [FedCM API](/de/docs/Web/API/FedCM_API).
- {{HTTPHeader("Speculation-Rules")}} {{experimental_inline}}
  - : Stellt eine Liste von URLs bereit, die auf Textressourcen mit JSON-Definitionen von [Speculation Rules](/de/docs/Web/API/Speculation_Rules_API) verweisen. Handelt es sich bei der Antwort um ein HTML-Dokument, werden diese Regeln zum Regelsatz des Dokuments hinzugefügt.
- {{HTTPHeader("Sec-Speculation-Tags")}} {{experimental_inline}}
  - : Enthält einen oder mehrere Tag-Werte aus den Speculation Rules, die zur spekulativen Aktion geführt haben. So kann ein Server erkennen, welche Regeln die Aktion ausgelöst haben, und sie gegebenenfalls blockieren.
- {{HTTPHeader("Supports-Loading-Mode")}} {{experimental_inline}}
  - : Wird von einem Navigationsziel gesetzt, um die Verwendung verschiedener Lademodi mit höherem Risiko ausdrücklich zuzulassen. Beispielsweise erfordert [Prerendering](/de/docs/Web/API/Speculation_Rules_API#using_prerendering) über Ursprungsgrenzen hinweg innerhalb derselben Website den Wert `credentialed-prerender` für `Supports-Loading-Mode`.

## Nicht standardisierte Header

- {{HTTPHeader("X-Forwarded-For")}} {{non-standard_inline}}
  - : Identifiziert die ursprünglichen IP-Adressen eines Clients, der über einen HTTP-Proxy oder Load-Balancer eine Verbindung zu einem Webserver herstellt.
- {{HTTPHeader("X-Forwarded-Host")}} {{non-standard_inline}}
  - : Identifiziert den ursprünglich angeforderten Host, über den ein Client eine Verbindung zu Ihrem Proxy oder Load-Balancer hergestellt hat.
- {{HTTPHeader("X-Forwarded-Proto")}} {{non-standard_inline}}
  - : Identifiziert das Protokoll (HTTP oder HTTPS), über das ein Client eine Verbindung zu Ihrem Proxy oder Load-Balancer hergestellt hat.
- {{HTTPHeader("X-DNS-Prefetch-Control")}} {{non-standard_inline}}
  - : Steuert DNS-Prefetching. Dabei lösen Browser Domainnamen vorsorglich auf – sowohl für Links, denen Nutzer möglicherweise folgen, als auch für URLs von im Dokument referenzierten Elementen wie Bildern, CSS und JavaScript.
- {{HTTPHeader("X-Robots-Tag")}} {{non-standard_inline}}
  - : Der HTTP-Header [`X-Robots-Tag`](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag) gibt an, wie eine Webseite in den Ergebnissen öffentlicher Suchmaschinen indexiert werden soll. Der Header entspricht [`<meta name="robots">`](/de/docs/Web/HTML/Reference/Elements/meta/name/robots)-Elementen.

## Veraltete Header

- {{HTTPHeader("Pragma")}} {{deprecated_inline}}
  - : Implementierungsspezifischer Header, der an verschiedenen Stellen der Anfrage-Antwort-Kette unterschiedliche Auswirkungen haben kann. Er dient der Abwärtskompatibilität mit HTTP/1.0-Caches, bei denen der Header `Cache-Control` noch nicht vorhanden ist.
- {{HTTPHeader("Warning")}} {{deprecated_inline}}
  - : Allgemeine Warninformationen zu möglichen Problemen.

## Siehe auch

- [Wikipedia-Seite zur Liste der HTTP-Header]‌(https://en.wikipedia.org/wiki/List_of_HTTP_header_fields)
- [IANA-Register](https://www.iana.org/assignments/http-fields)
- [HTTP-Arbeitsgruppe](https://httpwg.org/specs/)
