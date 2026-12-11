---
title: HTTP-Header
short-title: Headers
slug: Web/HTTP/Reference/Headers
l10n:
  sourceCommit: be35405059b9fb289689a9c168e0833fb76faa29
---

**HTTP-Header** ermöglichen es Client und Server, mit einer Anfrage oder Antwort zusätzliche Informationen zu übermitteln.
In HTTP/1.X besteht ein Header aus einem Namen, bei dem die Groß- und Kleinschreibung keine Rolle spielt, gefolgt von einem Doppelpunkt, optionalem Leerraum, der ignoriert wird, und schließlich seinem Wert (zum Beispiel: `Allow: POST`).
In HTTP/2 und neueren Versionen werden Header in Entwicklerwerkzeugen kleingeschrieben angezeigt (`accept: */*`). Einer besonderen Gruppe von [Pseudo-Headern](/de/docs/Web/HTTP/Guides/Messages#pseudo-headers) wird ein Doppelpunkt vorangestellt (`:status: 200`).
Weitere Informationen zur Syntax der einzelnen Protokollversionen finden Sie auf der Seite [HTTP-Nachrichten](/de/docs/Web/HTTP/Guides/Messages).

Benutzerdefinierte proprietäre Header wurden früher mit dem Präfix `X-` versehen. Diese Konvention wurde jedoch 2012 aufgegeben, weil sie Probleme verursachte, wenn aus nicht standardisierten Feldern standardisierte Felder wurden. Dies wird in [RFC 6648](https://datatracker.ietf.org/doc/html/rfc6648) beschrieben. Weitere Header sind im [IANA HTTP Field Name Registry](https://www.iana.org/assignments/http-fields) aufgeführt, dessen ursprünglicher Inhalt in [RFC 4229](https://datatracker.ietf.org/doc/html/rfc4229) definiert wurde.
Das IANA-Register führt Header einschließlich [Informationen zu ihrem Status](https://github.com/protocol-registries/http-fields?tab=readme-ov-file#choosing-the-right-status) auf.

Header lassen sich nach ihrem Kontext gruppieren:

- {{Glossary("Request_header", "Request-Header")}}
  - : Enthalten weitere Informationen über die abzurufende Ressource oder über den Client, der sie anfordert.
- {{Glossary("Response_header", "Response-Header")}}
  - : Enthalten zusätzliche Informationen über die Antwort, etwa über ihren Speicherort oder den Server, der sie bereitstellt.
- {{Glossary("Representation_header", "Repräsentations-Header")}}
  - : Enthalten Informationen über den Body der Ressource, etwa ihren [MIME-Typ](/de/docs/Web/HTTP/Guides/MIME_types) oder die verwendete Kodierung beziehungsweise Komprimierung.
- {{Glossary("Payload_header", "Payload-Header")}}
  - : Enthalten von der Repräsentation unabhängige Informationen über die Nutzdaten, darunter die Inhaltslänge und die für die Übertragung verwendete Kodierung.

Header lassen sich auch danach gruppieren, wie {{Glossary("Proxy_server", "Proxys")}} sie behandeln:

- End-to-End-Header
  - : Diese Header _müssen_ an den endgültigen Empfänger der Nachricht übermittelt werden: bei einer Anfrage an den Server und bei einer Antwort an den Client. Zwischengeschaltete Proxys müssen diese Header unverändert weiterleiten, und Caches müssen sie speichern.
- Hop-by-Hop-Header
  - : Diese Header sind nur für eine einzelne Verbindung auf Transportebene relevant und _dürfen nicht_ von Proxys weitergeleitet oder zwischengespeichert werden. Beachten Sie, dass nur Hop-by-Hop-Header mithilfe des Headers {{HTTPHeader("Connection")}} festgelegt werden können.

## Authentifizierung

- {{HTTPHeader("WWW-Authenticate")}}
  - : Definiert die Authentifizierungsmethode, die für den Zugriff auf eine Ressource verwendet werden soll.
- {{HTTPHeader("Authorization")}}
  - : Enthält die Anmeldedaten, mit denen sich ein User-Agent gegenüber einem Server authentifiziert.
- {{HTTPHeader("Proxy-Authenticate")}}
  - : Definiert die Authentifizierungsmethode, die für den Zugriff auf eine Ressource hinter einem Proxyserver verwendet werden soll.
- {{HTTPHeader("Proxy-Authorization")}}
  - : Enthält die Anmeldedaten, mit denen sich ein User-Agent gegenüber einem Proxyserver authentifiziert.

## Caching

- {{HTTPHeader("Age")}}
  - : Die Zeit in Sekunden, die sich das Objekt bereits in einem Proxy-Cache befindet.
- {{HTTPHeader("Cache-Control")}}
  - : Direktiven für Caching-Mechanismen in Anfragen und Antworten.
- {{HTTPHeader("Clear-Site-Data")}}
  - : Löscht Browserdaten (z. B. Cookies, Speicher und Cache), die mit der anfragenden Website verknüpft sind.
- {{HTTPHeader("Expires")}}
  - : Datum und Uhrzeit, ab denen die Antwort als veraltet gilt.
- {{HTTPHeader("No-Vary-Search")}} {{experimental_inline}}
  - : Gibt Regeln an, die festlegen, wie sich die Abfrageparameter einer URL auf den Abgleich mit dem Cache auswirken. Diese Regeln bestimmen, ob dieselbe URL mit unterschiedlichen URL-Parametern als separate Einträge im Browser-Cache gespeichert werden soll.

## Compression Dictionary Transport

[Compression Dictionary Transport](/de/docs/Web/HTTP/Guides/Compression_dictionary_transport) verwendet ein gemeinsam genutztes Komprimierungswörterbuch, um die Übertragungsgröße von HTTP-Antworten zu verringern, anstatt das standardmäßige statische Wörterbuch der {{Glossary("Brotli_compression", "Brotli-Komprimierung")}} oder {{Glossary("Zstandard_compression", "Zstandard-Komprimierung")}} zu verwenden.

- {{HTTPHeader("Available-Dictionary")}}
  - : Ein Browser kann mit diesem Request-Header angeben, welches seiner verfügbaren Wörterbücher der Server am besten für die Komprimierung verwenden kann.
- {{HTTPHeader("Dictionary-ID")}}
  - : Wird verwendet, wenn einem Browser bereits ein Wörterbuch für eine Ressource zur Verfügung steht und der Server im Header `Use-As-Dictionary` eine `id` für das Wörterbuch angegeben hat.
    Anfragen für Ressourcen, die das Wörterbuch verwenden können, enthalten einen Header `Available-Dictionary` und die vom Server bereitgestellte `id` des Wörterbuchs im Header `Dictionary-ID`.
- {{HTTPHeader("Use-As-Dictionary")}}
  - : Führt die Kriterien auf, nach denen das Wörterbuch für zukünftige Anfragen verwendet werden kann.

## Bedingte Anfragen

- {{HTTPHeader("Last-Modified")}}
  - : Das Datum der letzten Änderung der Ressource, mit dem mehrere Versionen derselben Ressource verglichen werden können. Es ist weniger genau als {{HTTPHeader("ETag")}}, lässt sich in manchen Umgebungen aber leichter berechnen. Bedingte Anfragen mit {{HTTPHeader("If-Modified-Since")}} und {{HTTPHeader("If-Unmodified-Since")}} verwenden diesen Wert, um das Verhalten der Anfrage zu ändern.
- {{HTTPHeader("ETag")}}
  - : Eine eindeutige Zeichenfolge, die die Version der Ressource identifiziert. Bedingte Anfragen mit {{HTTPHeader("If-Match")}} und {{HTTPHeader("If-None-Match")}} verwenden diesen Wert, um das Verhalten der Anfrage zu ändern.
- {{HTTPHeader("If-Match")}}
  - : Macht die Anfrage bedingt und wendet die Methode nur an, wenn die gespeicherte Ressource mit einem der angegebenen ETags übereinstimmt.
- {{HTTPHeader("If-None-Match")}}
  - : Macht die Anfrage bedingt und wendet die Methode nur an, wenn die gespeicherte Ressource mit _keinem_ der angegebenen ETags übereinstimmt. Dies wird verwendet, um Caches zu aktualisieren (bei sicheren Anfragen) oder das Hochladen einer neuen Ressource zu verhindern, wenn bereits eine vorhanden ist.
- {{HTTPHeader("If-Modified-Since")}}
  - : Macht die Anfrage bedingt und erwartet, dass die Ressource nur übertragen wird, wenn sie nach dem angegebenen Datum geändert wurde. So werden Daten nur übertragen, wenn der Cache veraltet ist.
- {{HTTPHeader("If-Unmodified-Since")}}
  - : Macht die Anfrage bedingt und erwartet, dass die Ressource nur übertragen wird, wenn sie nach dem angegebenen Datum nicht geändert wurde. Damit lässt sich sicherstellen, dass ein neues Fragment eines bestimmten Bereichs mit vorherigen Fragmenten konsistent ist. Der Header kann auch verwendet werden, um beim Ändern vorhandener Dokumente eine optimistische Nebenläufigkeitskontrolle zu implementieren.
- {{HTTPHeader("Vary")}}
  - : Legt fest, wie Request-Header abgeglichen werden, um zu entscheiden, ob eine zwischengespeicherte Antwort verwendet werden kann, statt eine neue vom Ursprungsserver anzufordern.

## Verbindungsverwaltung

- {{HTTPHeader("Connection")}}
  - : Steuert, ob die Netzwerkverbindung nach Abschluss der aktuellen Transaktion geöffnet bleibt.
- {{HTTPHeader("Keep-Alive")}}
  - : Steuert, wie lange eine persistente Verbindung geöffnet bleiben soll.

## Inhaltsaushandlung

Weitere Informationen finden Sie im Artikel zur [Inhaltsaushandlung](/de/docs/Web/HTTP/Guides/Content_negotiation).

- {{HTTPHeader("Accept")}}
  - : Informiert den Server darüber, welche {{Glossary("MIME_type", "Datentypen")}} zurückgesendet werden können.
- {{HTTPHeader("Accept-Encoding")}}
  - : Der Kodierungsalgorithmus, üblicherweise ein [Komprimierungsalgorithmus](/de/docs/Web/HTTP/Guides/Compression), der auf die zurückgesendete Ressource angewendet werden kann.
- {{HTTPHeader("Accept-Language")}}
  - : Informiert den Server darüber, in welcher natürlichen Sprache die Antwort erwartet wird. Dies ist ein Hinweis und unterliegt nicht unbedingt vollständig der Kontrolle des Benutzers: Der Server sollte stets darauf achten, eine ausdrückliche Auswahl des Benutzers (etwa die Wahl einer Sprache aus einem Dropdown-Menü) nicht zu überschreiben.
- {{HTTPHeader("Accept-Patch")}}
  - : Ein Response-Header für die _Aushandlung des Anfrageinhalts_, der angibt, welche [Medientypen](/de/docs/Web/HTTP/Guides/MIME_types) der Server in einer {{HTTPMethod("PATCH")}}-Anfrage verarbeiten kann.
- {{HTTPHeader("Accept-Post")}}
  - : Ein Response-Header für die _Aushandlung des Anfrageinhalts_, der angibt, welche [Medientypen](/de/docs/Web/HTTP/Guides/MIME_types) der Server in einer {{HTTPMethod("POST")}}-Anfrage verarbeiten kann.
- {{HTTPHeader("Accept-Query")}}
  - : Ein Response-Header für die _Aushandlung des Anfrageinhalts_, der angibt, welche [Medientypen](/de/docs/Web/HTTP/Guides/MIME_types) der Server in einer {{HTTPMethod("QUERY")}}-Anfrage verarbeiten kann.

## Steuerung

- {{HTTPHeader("Expect")}}
  - : Gibt Erwartungen an, die der Server erfüllen muss, um die Anfrage ordnungsgemäß zu verarbeiten.
- {{HTTPHeader("Max-Forwards")}}
  - : Gibt bei Verwendung von [`TRACE`](/de/docs/Web/HTTP/Reference/Methods/TRACE) die maximale Anzahl von Hops an, die eine Anfrage durchlaufen darf, bevor sie an den Absender zurückgesendet wird.

## Cookies

- {{HTTPHeader("Cookie")}}
  - : Enthält gespeicherte [HTTP-Cookies](/de/docs/Web/HTTP/Guides/Cookies), die der Server zuvor mit dem Header {{HTTPHeader("Set-Cookie")}} gesendet hat.
- {{HTTPHeader("Set-Cookie")}}
  - : Sendet Cookies vom Server an den User-Agent.

## CORS

Weitere Informationen finden Sie in der [CORS-Dokumentation](/de/docs/Web/HTTP/Guides/CORS).

- {{HTTPHeader("Access-Control-Allow-Credentials")}}
  - : Gibt an, ob die Antwort auf die Anfrage zugänglich gemacht werden darf, wenn das Credentials-Flag auf „true“ gesetzt ist.
- {{HTTPHeader("Access-Control-Allow-Headers")}}
  - : Wird als Antwort auf eine {{Glossary("Preflight_request", "Preflight-Anfrage")}} verwendet, um anzugeben, welche HTTP-Header bei der eigentlichen Anfrage verwendet werden dürfen.
- {{HTTPHeader("Access-Control-Allow-Methods")}}
  - : Gibt als Antwort auf eine Preflight-Anfrage die Methoden an, die beim Zugriff auf die Ressource zulässig sind.
- {{HTTPHeader("Access-Control-Allow-Origin")}}
  - : Gibt an, ob die Antwort freigegeben werden darf.
- {{HTTPHeader("Access-Control-Expose-Headers")}}
  - : Führt die Namen der Header auf, die als Teil der Antwort zugänglich gemacht werden dürfen.
- {{HTTPHeader("Access-Control-Max-Age")}}
  - : Gibt an, wie lange das Ergebnis einer Preflight-Anfrage zwischengespeichert werden darf.
- {{HTTPHeader("Access-Control-Request-Headers")}}
  - : Wird beim Senden einer Preflight-Anfrage verwendet, um dem Server mitzuteilen, welche HTTP-Header bei der eigentlichen Anfrage verwendet werden.
- {{HTTPHeader("Access-Control-Request-Method")}}
  - : Wird beim Senden einer Preflight-Anfrage verwendet, um dem Server mitzuteilen, welche [HTTP-Methode](/de/docs/Web/HTTP/Reference/Methods) bei der eigentlichen Anfrage verwendet wird.
- {{HTTPHeader("Origin")}}
  - : Gibt an, von welchem Ursprung eine Fetch-Anfrage ausgeht.
- {{HTTPHeader("Timing-Allow-Origin")}}
  - : Gibt die Ursprünge an, die Werte von Attributen einsehen dürfen, die über Funktionen der [Resource Timing API](/de/docs/Web/API/Performance_API/Resource_timing) abgerufen werden. Aufgrund von Cross-Origin-Beschränkungen würden diese Werte andernfalls als null gemeldet.

## Downloads

- {{HTTPHeader("Content-Disposition")}}
  - : Gibt an, ob die übertragene Ressource inline angezeigt werden soll (das Standardverhalten ohne diesen Header) oder ob sie wie ein Download behandelt werden soll und der Browser einen „Speichern unter“-Dialog anzeigen soll.

## Integritäts-Digests

- {{HTTPHeader("Content-Digest")}} {{experimental_inline}}
  - : Stellt einen {{Glossary("hash_function", "Digest")}} des in einer HTTP-Nachricht enthaltenen Oktettstroms (des Nachrichteninhalts) bereit, der von {{HTTPHeader("Content-Encoding")}} und {{HTTPHeader("Content-Range")}} abhängt.
- {{HTTPHeader("Repr-Digest")}} {{experimental_inline}}
  - : Stellt vor der Übertragung einen {{Glossary("hash_function", "Digest")}} der ausgewählten Repräsentation der Zielressource bereit.
    Anders als {{HTTPHeader("Content-Digest")}} berücksichtigt dieser Digest weder {{HTTPHeader("Content-Encoding")}} noch {{HTTPHeader("Content-Range")}}.
- {{HTTPHeader("Want-Content-Digest")}} {{experimental_inline}}
  - : Gibt an, dass ein Header {{HTTPHeader("Content-Digest")}} gewünscht wird.
    Er ist das `Content-`-Gegenstück zu {{HTTPHeader("Want-Repr-Digest")}}.
- {{HTTPHeader("Want-Repr-Digest")}} {{experimental_inline}}
  - : Gibt an, dass ein Header {{HTTPHeader("Repr-Digest")}} gewünscht wird.
    Er ist das `Repr-`-Gegenstück zu {{HTTPHeader("Want-Content-Digest")}}.

## Integritätsrichtlinie

- {{HTTPHeader("Integrity-Policy")}}
  - : Stellt sicher, dass alle Ressourcen eines bestimmten Typs, die der User-Agent lädt, durch [Subresource Integrity](/de/docs/Web/Security/Defenses/Subresource_Integrity) abgesichert sind.
- {{HTTPHeader("Integrity-Policy-Report-Only")}}
  - : Meldet Ressourcen, die der User-Agent lädt und die gegen die Anforderungen von [Subresource Integrity](/de/docs/Web/Security/Defenses/Subresource_Integrity) verstoßen würden, wenn die Integritätsrichtlinie (mithilfe des Headers `Integrity-Policy`) durchgesetzt würde.

## Informationen zum Nachrichten-Body

- {{HTTPHeader("Content-Length")}}
  - : Die Größe der Ressource als dezimale Anzahl von Bytes.
- {{HTTPHeader("Content-Type")}}
  - : Gibt den Medientyp der Ressource an.
- {{HTTPHeader("Content-Encoding")}}
  - : Gibt den Komprimierungsalgorithmus an.
- {{HTTPHeader("Content-Language")}}
  - : Beschreibt die für die Zielgruppe vorgesehene natürliche Sprache beziehungsweise die vorgesehenen Sprachen, damit Benutzer Inhalte anhand ihrer bevorzugten Sprache unterscheiden können.
- {{HTTPHeader("Content-Location")}}
  - : Gibt einen alternativen Speicherort für die zurückgegebenen Daten an.

## Nachrichtensignaturen

- {{HTTPHeader("Accept-Signature")}}
  - : Der Header [`Accept-Signature`](https://www.rfc-editor.org/info/rfc9421/#section-5.1) fordert eine signierte Antwort oder eine nachfolgende signierte Anfrage an und gibt die zu signierenden Komponenten sowie Signaturparameter an.
- {{HTTPHeader("Signature")}}
  - : Der Header [`Signature`](https://www.rfc-editor.org/info/rfc9421/#section-4.2) enthält einen oder mehrere gekennzeichnete Signaturwerte. Jede Kennzeichnung entspricht einem Eintrag in `Signature-Input`.
- {{HTTPHeader("Signature-Input")}}
  - : Der Header [`Signature-Input`](https://www.rfc-editor.org/info/rfc9421/#section-4.1) gibt die geordnete Liste der Nachrichtenkomponenten an, die von jeder Signatur abgedeckt werden, sowie zugehörige Metadaten wie Erstellungszeitpunkt und Schlüsselkennung.

> [!NOTE]
> Diese Definitionen folgen RFC 9421. Der [Entwurf zu Signed HTTP Exchanges (SXG)](https://wicg.github.io/webpackage/draft-yasskin-http-origin-signed-responses.html) definiert ebenfalls `Accept-Signature` und `Signature`, allerdings mit inkompatibler Semantik, sowie einen separaten Header `Signed-Headers`. Chromium ist jedoch der einzige Browser mit einer SXG-Implementierung und unterstützt diese nicht als HTTP-Header.

## Präferenzen

Clients können Präferenzen in Anfragen senden, um optionale Verhaltensweisen für Anfragen und Antworten anzugeben.
Wenn für den Client andernfalls unklar wäre, ob eine Präferenz angewendet wurde, kann die Serverantwort dies angeben.
Browser bieten keine native Unterstützung für das Senden von Präferenzen über diese Header; sie werden in benutzerdefinierten, implementierungsspezifischen Clients verwendet.

- {{HTTPHeader("Prefer")}}
  - : Gibt Präferenzen für bestimmte Verhaltensweisen des Servers bei der Verarbeitung einer Anfrage an. Beispielsweise kann damit ein minimaler Antwortinhalt (`return=minimal`) oder eine asynchrone Verarbeitung (`respond-async`) angefordert werden. Unterstützt der Server den Header nicht, verarbeitet er die Anfrage wie üblich.
- {{HTTPHeader("Preference-Applied")}}
  - : Informiert den Client darüber, welche im Header `Prefer` angegebenen Präferenzen der Server angewendet hat. Dieser reine Response-Header macht die Behandlung der Präferenzen nachvollziehbar.

## Proxys

- {{HTTPHeader("Forwarded")}}
  - : Enthält Informationen von der dem Client zugewandten Seite von Proxyservern, die verändert werden oder verloren gehen, wenn sich ein Proxy im Anfragepfad befindet.
- {{HTTPHeader("Via")}}
  - : Wird von Forward- und Reverse-Proxys hinzugefügt und kann sowohl in Request- als auch in Response-Headern vorkommen.

## Bereichsanfragen

Mit HTTP-[Bereichsanfragen](/de/docs/Web/HTTP/Guides/Range_requests) kann ein Client einen Teil einer Ressource vom Server anfordern.
Bereichsanfragen sind beispielsweise für Mediaplayer mit wahlfreiem Zugriff, Datenwerkzeuge, die nur einen Teil einer großen Datei benötigen, und Download-Manager nützlich, mit denen Benutzer einen Download anhalten und fortsetzen können.

- {{HTTPHeader("Accept-Ranges")}}
  - : Gibt an, ob der Server Bereichsanfragen unterstützt und, falls ja, in welcher Einheit der Bereich angegeben werden kann.
- {{HTTPHeader("Range")}}
  - : Gibt den Teil eines Dokuments an, den der Server zurückgeben soll.
- {{HTTPHeader("If-Range")}}
  - : Erstellt eine bedingte Bereichsanfrage, die nur erfüllt wird, wenn das angegebene ETag oder Datum mit der entfernten Ressource übereinstimmt. So wird verhindert, dass zwei Bereiche aus inkompatiblen Versionen der Ressource heruntergeladen werden.
- {{HTTPHeader("Content-Range")}}
  - : Gibt an, an welcher Stelle im vollständigen Nachrichten-Body eine Teilnachricht einzuordnen ist.

## Weiterleitungen

- {{HTTPHeader("Location")}}
  - : Gibt die URL an, zu der eine Seite weitergeleitet werden soll.
- {{HTTPHeader("Refresh")}}
  - : Weist den Browser an, die Seite neu zu laden oder zu einer anderen Seite weiterzuleiten. Verwendet denselben Wert wie das Element `meta` mit [`http-equiv="refresh"`](/de/docs/Web/HTML/Reference/Elements/meta/http-equiv).

## Anfragekontext

- {{HTTPHeader("From")}}
  - : Enthält die Internet-E-Mail-Adresse eines menschlichen Benutzers, der den anfragenden User-Agent steuert.
- {{HTTPHeader("Host")}}
  - : Gibt den Domainnamen des Servers (für virtuelles Hosting) und optional die TCP-Portnummer an, auf der der Server Verbindungen entgegennimmt.
- {{HTTPHeader("Referer")}}
  - : Die Adresse der vorherigen Webseite, auf der sich der Link zur aktuell angeforderten Seite befand.
- {{HTTPHeader("Referrer-Policy")}}
  - : Regelt, welche Referrer-Informationen im Header {{HTTPHeader("Referer")}} bei Anfragen mitgesendet werden.
- {{HTTPHeader("User-Agent")}}
  - : Enthält eine charakteristische Zeichenfolge, anhand der die Kommunikationspartner im Netzwerkprotokoll den Anwendungstyp, das Betriebssystem, den Softwareanbieter oder die Softwareversion des anfragenden User-Agents identifizieren können.

## Antwortkontext

- {{HTTPHeader("Allow")}}
  - : Führt die HTTP-Anfragemethoden auf, die eine Ressource unterstützt.
- {{HTTPHeader("Server")}}
  - : Enthält Informationen über die Software, mit der der Ursprungsserver die Anfrage verarbeitet.

## Sicherheit

- {{HTTPHeader("Cross-Origin-Embedder-Policy")}} (COEP)
  - : Ermöglicht es einem Server, eine Einbettungsrichtlinie für ein bestimmtes Dokument festzulegen.
- {{HTTPHeader("Cross-Origin-Opener-Policy")}} (COOP)
  - : Verhindert, dass andere Domains ein Fenster öffnen oder steuern.
- {{HTTPHeader("Cross-Origin-Resource-Policy")}} (CORP)
  - : Verhindert, dass andere Domains die Antwort der Ressourcen lesen, für die dieser Header gilt. Siehe auch den [Artikel zur Erläuterung von CORP](/de/docs/Web/Security/Practical_implementation_guides/CORP).
- {{HTTPHeader("Content-Security-Policy")}} ({{Glossary("CSP", "CSP")}})
  - : Steuert, welche Ressourcen der User-Agent für eine bestimmte Seite laden darf.
- {{HTTPHeader("Content-Security-Policy-Report-Only")}}
  - : Ermöglicht es Webentwicklern, mit Richtlinien zu experimentieren, indem sie deren Auswirkungen überwachen, ohne die Richtlinien durchzusetzen. Diese Berichte über Verstöße bestehen aus {{Glossary("JSON", "JSON")}}-Dokumenten, die per HTTP-`POST`-Anfrage an den angegebenen URI gesendet werden.
- {{HTTPHeader("Expect-CT")}} {{deprecated_inline}}
  - : Ermöglicht Websites, Berichte und die Durchsetzung von [Certificate Transparency](/de/docs/Web/Security/Defenses/Certificate_Transparency) zu aktivieren, um die Verwendung fehlerhaft ausgestellter Zertifikate für die Website zu erkennen.
- {{HTTPHeader("Permissions-Policy")}}
  - : Bietet einen Mechanismus, um die Verwendung von Browserfunktionen im eigenen Frame einer Website und in den von ihr eingebetteten {{htmlelement("iframe")}}-Elementen zu erlauben oder zu verweigern.
- {{HTTPHeader("Reporting-Endpoints")}} {{experimental_inline}}
  - : Response-Header, mit dem Websitebetreiber einen oder mehrere Endpunkte für den Empfang von Fehlermeldungen festlegen können, etwa Berichte über CSP-Verstöße, Berichte zu {{HTTPHeader("Cross-Origin-Opener-Policy")}} oder andere allgemeine Verstöße.
- {{HTTPHeader("Strict-Transport-Security")}} ({{Glossary("HSTS", "HSTS")}})
  - : Erzwingt die Kommunikation über HTTPS statt über HTTP.
- {{HTTPHeader("Upgrade-Insecure-Requests")}}
  - : Signalisiert dem Server, dass der Client eine verschlüsselte und authentifizierte Antwort bevorzugt und die Direktive {{CSP("upgrade-insecure-requests")}} erfolgreich verarbeiten kann.
- {{HTTPHeader("X-Content-Type-Options")}}
  - : Deaktiviert MIME-Sniffing und zwingt den Browser, den in {{HTTPHeader("Content-Type")}} angegebenen Typ zu verwenden.
- {{HTTPHeader("X-Frame-Options")}} (XFO)
  - : Gibt an, ob ein Browser eine Seite in einem {{HTMLElement("frame")}}, {{HTMLElement("iframe")}}, {{HTMLElement("embed")}} oder {{HTMLElement("object")}} darstellen darf.
- {{HTTPHeader("X-Permitted-Cross-Domain-Policies")}}
  - : Eine Cross-Domain-Richtliniendatei kann Clients wie Adobe Acrobat oder Apache Flex erlauben, Daten über Domain-Grenzen hinweg zu verarbeiten, die andernfalls aufgrund der [Same-Origin-Policy](/de/docs/Web/Security/Defenses/Same-origin_policy) eingeschränkt wären.
    Der Header `X-Permitted-Cross-Domain-Policies` setzt solche Richtliniendateien außer Kraft, damit Clients unerwünschte Anfragen weiterhin blockieren.
- {{HTTPHeader("X-Powered-By")}}
  - : Kann von Hosting-Umgebungen oder anderen Frameworks gesetzt werden und enthält Informationen über diese, ohne der Anwendung oder ihren Besuchern einen Nutzen zu bieten. Entfernen Sie diesen Header, um potenzielle Sicherheitslücken nicht offenzulegen.
- {{HTTPHeader("X-XSS-Protection")}}
  - : Aktiviert die Filterung von Cross-Site-Scripting.

### Fetch-Metadaten-Request-Header

{{Glossary("Fetch_metadata_request_header", "Fetch-Metadaten-Request-Header")}} liefern Informationen über den Kontext, aus dem eine Anfrage stammt. Ein Server kann anhand des Ursprungs der Anfrage und der vorgesehenen Verwendung der Ressource entscheiden, ob er die Anfrage zulässt.

- {{HTTPHeader("Sec-Fetch-Site")}}
  - : Gibt die Beziehung zwischen dem Ursprung des Initiators einer Anfrage und dem Ursprung ihres Ziels an. Es handelt sich um einen strukturierten Header, dessen Wert ein Token mit den möglichen Werten `cross-site`, `same-origin`, `same-site` und `none` ist.
- {{HTTPHeader("Sec-Fetch-Mode")}}
  - : Teilt dem Server den Modus der Anfrage mit. Es handelt sich um einen strukturierten Header, dessen Wert ein Token mit den möglichen Werten `cors`, `navigate`, `no-cors`, `same-origin` und `websocket` ist.
- {{HTTPHeader("Sec-Fetch-User")}}
  - : Gibt an, ob eine Navigationsanfrage durch eine Benutzeraktion ausgelöst wurde. Es handelt sich um einen strukturierten Header mit einem booleschen Wert: `?0` für „false“ und `?1` für „true“.
- {{HTTPHeader("Sec-Fetch-Dest")}}
  - : Gibt das Ziel der Anfrage an. Es handelt sich um einen strukturierten Header, dessen Wert ein Token mit den möglichen Werten `audio`, `audioworklet`, `document`, `embed`, `empty`, `font`, `image`, `manifest`, `object`, `paintworklet`, `report`, `script`, `serviceworker`, `sharedworker`, `style`, `track`, `video`, `worker` und `xslt` ist.

Die folgenden Request-Header gehören nicht _im engeren Sinne_ zu den Fetch-Metadaten-Request-Headern, liefern aber ebenfalls Informationen darüber, wie eine Ressource verwendet werden soll. Ein Server kann diese Informationen nutzen, um sein Caching-Verhalten oder die zurückgegebenen Informationen anzupassen:

- {{HTTPHeader("Sec-Purpose")}}
  - : Gibt den Zweck der Anfrage an, wenn die Ressource nicht zur unmittelbaren Verwendung durch den User-Agent angefordert wird. Der Header hat derzeit einen möglichen Wert: `prefetch`. Dieser gibt an, dass die Ressource vorsorglich für eine mögliche spätere Navigation abgerufen wird.
- {{HTTPHeader("Service-Worker-Navigation-Preload")}}
  - : Ein Request-Header, der bei einer vorsorglichen Anfrage gesendet wird, um während des Starts eines Service Workers eine Ressource mit [`fetch()`](/de/docs/Web/API/Window/fetch) abzurufen. Der mit [`NavigationPreloadManager.setHeaderValue()`](/de/docs/Web/API/NavigationPreloadManager/setHeaderValue) festgelegte Wert kann einem Server mitteilen, dass er eine andere Ressource als bei einem gewöhnlichen `fetch()`-Aufruf zurückgeben soll.

## Header für den Fetch-Speicherzugriff

Diese Header ermöglichen einen erweiterten Ablauf für die [Storage Access API](/de/docs/Web/API/Storage_Access_API).

- {{HTTPHeader("Sec-Fetch-Storage-Access")}}
  - : Gibt den „Speicherzugriffsstatus“ für den aktuellen Fetch-Kontext an. Dieser lautet entweder `none`, `inactive` oder `active`.
    Der Server kann mit `Activate-Storage-Access` antworten, um den Browser aufzufordern, eine `inactive`-Berechtigung zu aktivieren und die Anfrage zu wiederholen. Ist der Status `active`, kann er den Browser auffordern, eine Ressource mit Zugriff auf ihre Drittanbieter-Cookies zu laden.
- {{HTTPHeader("Activate-Storage-Access")}}
  - : Wird als Antwort auf `Sec-Fetch-Storage-Access` verwendet, um anzugeben, dass der Browser eine bestehende Berechtigung für sicheren Zugriff aktivieren und die Anfrage mit Cookies wiederholen kann. Wenn bereits eine aktivierte Berechtigung vorliegt, kann er stattdessen eine Ressource mit Cookie-Zugriff laden.

## Server-sent Events

- {{HTTPHeader("Reporting-Endpoints")}}
  - : Response-Header zur Angabe von Serverendpunkten, an die der Browser bei Verwendung der [Reporting API](/de/docs/Web/API/Reporting_API) Warn- und Fehlerberichte senden soll.
- {{HTTPHeader("Report-To")}} {{deprecated_inline}} {{non-standard_inline}}
  - : Response-Header zur Angabe von Serverendpunkten, an die der Browser bei Verwendung der [Reporting API](/de/docs/Web/API/Reporting_API) Warn- und Fehlerberichte senden soll.

## Übertragungskodierung

- {{HTTPHeader("Transfer-Encoding")}}
  - : Gibt die Art der Kodierung an, mit der die Ressource sicher an den Benutzer übertragen wird.
- {{HTTPHeader("TE")}}
  - : Gibt an, welche Übertragungskodierungen der User-Agent akzeptiert.
- {{HTTPHeader("Trailer")}}
  - : Ermöglicht es dem Absender, zusätzliche Felder am Ende einer in Chunks übertragenen Nachricht einzufügen.

## WebSockets

Header, die von der [WebSockets API](/de/docs/Web/API/WebSockets_API) beim [WebSocket-Handshake](/de/docs/Web/API/WebSockets_API/Writing_WebSocket_servers#the_websocket_handshake) verwendet werden:

- {{HTTPHeader("Sec-WebSocket-Accept")}}
  - : Response-Header, der angibt, dass der Server bereit ist, die Verbindung auf eine WebSocket-Verbindung umzustellen.
- {{HTTPHeader("Sec-WebSocket-Extensions")}}
  - : In Anfragen gibt dieser Header die vom Client unterstützten WebSocket-Erweiterungen in der Reihenfolge seiner Präferenz an.
    In Antworten gibt er die Erweiterung an, die der Server aus den Präferenzen des Clients ausgewählt hat.
- {{HTTPHeader("Sec-WebSocket-Key")}}
  - : Request-Header mit einem Schlüssel, der bestätigt, dass der Client ausdrücklich beabsichtigt, eine `WebSocket`-Verbindung zu öffnen.
- {{HTTPHeader("Sec-WebSocket-Protocol")}}
  - : In Anfragen gibt dieser Header die vom Client unterstützten Unterprotokolle in der Reihenfolge seiner Präferenz an.
    In Antworten gibt er das Unterprotokoll an, das der Server aus den Präferenzen des Clients ausgewählt hat.
- {{HTTPHeader("Sec-WebSocket-Version")}}
  - : In Anfragen gibt dieser Header die vom Client verwendete Version des WebSocket-Protokolls an.
    In Antworten wird er nur gesendet, wenn der Server die angeforderte Protokollversion nicht unterstützt. Dann führt er die vom Server unterstützten Versionen auf.

## Sonstige

- {{HTTPHeader("Alt-Svc")}}
  - : Führt alternative Möglichkeiten auf, diesen Dienst zu erreichen.
- {{HTTPHeader("Alt-Used")}}
  - : Identifiziert den verwendeten alternativen Dienst.
- {{HTTPHeader("Date")}}
  - : Enthält Datum und Uhrzeit der Erstellung der Nachricht.
- {{HTTPHeader("Link")}}
  - : Dieses Entity-Header-Feld ermöglicht die Serialisierung eines oder mehrerer Links in HTTP-Headern. Es entspricht semantisch dem HTML-Element {{HTMLElement("link")}}.
- {{HTTPHeader("Retry-After")}}
  - : Gibt an, wie lange der User-Agent warten soll, bevor er eine weitere Anfrage sendet.
- {{HTTPHeader("Server-Timing")}}
  - : Übermittelt eine oder mehrere Metriken und Beschreibungen für den jeweiligen Anfrage-Antwort-Zyklus.
- {{HTTPHeader("Service-Worker")}}
  - : Wird beim Abrufen der Skriptressource eines Service Workers mitgesendet.
    Dieser Header hilft Administratoren, Anfragen nach Service-Worker-Skripten zu Überwachungszwecken zu protokollieren.
- {{HTTPHeader("Service-Worker-Allowed")}}
  - : Wird verwendet, um die [Pfadbeschränkung](/de/docs/Web/API/Service_Worker_API/Using_Service_Workers#why_is_my_service_worker_failing_to_register) aufzuheben, indem der Header [in die Antwort auf das Service-Worker-Skript](https://w3c.github.io/ServiceWorker/#service-worker-script-response) aufgenommen wird.
- {{HTTPHeader("SourceMap")}}
  - : Verweist auf eine {{Glossary("source_map", "Source Map")}}, damit Debugger den ursprünglichen Quellcode statt des generierten oder transformierten Codes schrittweise durchlaufen können.
- {{HTTPHeader("Upgrade")}}
  - : Mit diesem ausschließlich für HTTP/1.1 vorgesehenen Header kann eine bereits bestehende Client-Server-Verbindung auf ein anderes Protokoll umgestellt werden, wobei dasselbe Transportprotokoll verwendet wird. Beispielsweise kann ein Client damit eine Verbindung von HTTP 1.1 auf HTTP 2.0 oder eine HTTP- beziehungsweise HTTPS-Verbindung auf WebSocket umstellen.
- {{HTTPHeader("Priority")}}
  - : Gibt einen Hinweis auf die Priorität einer bestimmten Ressourcenanfrage auf einer bestimmten Verbindung.
    Der Wert kann in einer Anfrage gesendet werden, um die Priorität des Clients anzugeben, oder in einer Antwort, wenn der Server die Priorität der Anfrage ändern möchte.

## Experimentelle Header

### Header für Attribution Reporting

Mit der [Attribution Reporting API](/de/docs/Web/API/Attribution_Reporting_API) können Entwickler Conversions messen – beispielsweise wenn ein Benutzer auf eine in einer Website eingebettete Anzeige klickt und anschließend den Artikel auf der Website des Anbieters kauft – und Berichte über diese Conversions abrufen. Die API kommt ohne Tracking-Cookies von Drittanbietern aus. Stattdessen verwendet sie verschiedene Header, um **Quellen** und **Auslöser** zu registrieren, die zur Erkennung einer Conversion einander zugeordnet werden.

- {{HTTPHeader("Attribution-Reporting-Eligible")}}
  - : Gibt an, dass die Antwort auf die aktuelle Anfrage am Attribution Reporting teilnehmen kann, indem sie entweder eine Attributionsquelle oder einen Auslöser registriert.
- {{HTTPHeader("Attribution-Reporting-Register-Source")}}
  - : Wird als Teil einer Antwort auf eine Anfrage mit dem Header `Attribution-Reporting-Eligible` gesendet und dient zur Registrierung einer Attributionsquelle.
- {{HTTPHeader("Attribution-Reporting-Register-Trigger")}}
  - : Wird als Teil einer Antwort auf eine Anfrage mit dem Header `Attribution-Reporting-Eligible` gesendet und dient zur Registrierung eines Attributionsauslösers.

### Client Hints

HTTP-[Client Hints](/de/docs/Web/HTTP/Guides/Client_hints) sind Request-Header, die nützliche Informationen über den Client bereitstellen, etwa den Gerätetyp und die Netzwerkbedingungen. So können Server die bereitgestellten Inhalte an diese Bedingungen anpassen.

Server fordern die gewünschten Client-Hint-Header mit {{HTTPHeader("Accept-CH")}} beim Client an. Der Client kann die angeforderten Header anschließend in spätere Anfragen aufnehmen.

- {{HTTPHeader("Accept-CH")}}
  - : Server können die Unterstützung für Client Hints über das Header-Feld `Accept-CH` oder ein entsprechendes HTML-Element `<meta>` mit dem Attribut [`http-equiv`](/de/docs/Web/HTML/Reference/Elements/meta/http-equiv) bekannt geben.
- {{HTTPHeader("Critical-CH")}} {{experimental_inline}}
  - : Server verwenden `Critical-CH` zusammen mit {{HTTPHeader("Accept-CH")}}, um anzugeben, dass akzeptierte Client Hints zugleich [kritische Client Hints](/de/docs/Web/HTTP/Guides/Client_hints#critical_client_hints) sind.

Die verschiedenen Kategorien von Client Hints sind nachfolgend aufgeführt.

#### User-Agent-Client-Hints

[UA-Client-Hints](/de/docs/Web/HTTP/Guides/Client_hints#user_agent_client_hints) sind Request-Header, die Informationen über den User-Agent, die Plattform beziehungsweise Architektur, auf der er ausgeführt wird, sowie über Benutzereinstellungen auf dem User-Agent oder der Plattform bereitstellen:

- {{HTTPHeader("Sec-CH-UA")}} {{experimental_inline}}
  - : Marke und Version des User-Agents.
- {{HTTPHeader("Sec-CH-UA-Arch")}} {{experimental_inline}}
  - : Architektur der zugrunde liegenden Plattform des User-Agents.
- {{HTTPHeader("Sec-CH-UA-Bitness")}} {{experimental_inline}}
  - : Bitbreite der zugrunde liegenden CPU-Architektur des User-Agents (beispielsweise 64 Bit).
- {{HTTPHeader("Sec-CH-UA-Form-Factors")}} {{experimental_inline}}
  - : Formfaktoren des User-Agents, die beschreiben, wie der Benutzer mit ihm interagiert.
- {{HTTPHeader("Sec-CH-UA-Full-Version")}} {{deprecated_inline}}
  - : Vollständige Versionszeichenfolge des User-Agents.
- {{HTTPHeader("Sec-CH-UA-Full-Version-List")}} {{experimental_inline}}
  - : Vollständige Version jeder Marke in der Markenliste des User-Agents.
- {{HTTPHeader("Sec-CH-UA-Mobile")}} {{experimental_inline}}
  - : Gibt an, dass der User-Agent auf einem Mobilgerät ausgeführt wird oder allgemein eine „mobile“ Benutzererfahrung bevorzugt.
- {{HTTPHeader("Sec-CH-UA-Model")}} {{experimental_inline}}
  - : Gerätemodell des User-Agents.
- {{HTTPHeader("Sec-CH-UA-Platform")}} {{experimental_inline}}
  - : Zugrunde liegendes Betriebssystem beziehungsweise zugrunde liegende Plattform des User-Agents.
- {{HTTPHeader("Sec-CH-UA-Platform-Version")}} {{experimental_inline}}
  - : Version des zugrunde liegenden Betriebssystems des User-Agents.
- {{HTTPHeader("Sec-CH-UA-WoW64")}} {{experimental_inline}}
  - : Gibt an, ob die Binärdatei des User-Agents unter einem 64-Bit-Windows im 32-Bit-Modus ausgeführt wird.
- {{HTTPHeader("Sec-CH-Prefers-Color-Scheme")}} {{experimental_inline}}
  - : Präferenz des Benutzers für ein dunkles oder helles Farbschema.
- {{HTTPHeader("Sec-CH-Prefers-Reduced-Motion")}} {{experimental_inline}}
  - : Präferenz des Benutzers für weniger Animationen und Verschiebungen des Inhaltslayouts.
- {{HTTPHeader("Sec-CH-Prefers-Reduced-Transparency")}} {{experimental_inline}}
  - : Request-Header, der die Präferenz des User-Agents für reduzierte Transparenz angibt.

> [!NOTE]
> User-Agent-Client-Hints sind innerhalb von [Fenced Frames](/de/docs/Web/API/Fenced_frame_API) nicht verfügbar, da sie auf der Delegation über eine [Permissions Policy](/de/docs/Web/HTTP/Guides/Permissions_Policy) beruhen, die zur Offenlegung von Daten missbraucht werden könnte.

#### Client Hints für Geräte und responsive Bilder

- {{HTTPHeader("Sec-CH-Device-Memory")}} {{experimental_inline}}
  - : Ungefähre Größe des verfügbaren Arbeitsspeichers des Clients. Dies ist Teil der [Device Memory API](/de/docs/Web/API/Device_Memory_API).
- {{HTTPHeader("Sec-CH-DPR")}} {{experimental_inline}}
  - : Request-Header, der das Gerätepixelverhältnis des Clients angibt (die Anzahl physischer {{Glossary("device_pixel", "Gerätepixel")}} pro {{Glossary("CSS_pixel", "CSS-Pixel")}}).
- {{HTTPHeader("Sec-CH-Viewport-Height")}} {{experimental_inline}}
  - : Request-Header, der die Höhe des Layout-Viewports des Clients in {{Glossary("CSS_pixel", "CSS-Pixeln")}} angibt.
- {{HTTPHeader("Sec-CH-Viewport-Width")}} {{experimental_inline}}
  - : Request-Header, der die Breite des Layout-Viewports des Clients in {{Glossary("CSS_pixel", "CSS-Pixeln")}} angibt.
- {{HTTPHeader("Sec-CH-Width")}} {{experimental_inline}}
  - : Request-Header, der die Breite des Bildes in {{Glossary("CSS_pixel", "CSS-Pixeln")}} angibt.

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

Netzwerk-Client-Hints ermöglichen es einem Server, die gesendeten Informationen anhand der Benutzerauswahl sowie der Netzwerkbandbreite und -latenz auszuwählen.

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
  - : Request-Header, der die Tracking-Präferenz des Benutzers angibt (Do Not Track).
    Zugunsten von Global Privacy Control (GPC) veraltet. GPC wird Servern über den Header {{HTTPHeader("Sec-GPC")}} mitgeteilt und ist für Clients über [`navigator.globalPrivacyControl`](/de/docs/Web/API/Navigator/globalPrivacyControl) zugänglich.
- {{HTTPHeader("Tk")}} {{deprecated_inline}} {{non-standard_inline}}
  - : Response-Header, der den für die zugehörige Anfrage geltenden Tracking-Status angibt. Wird zusammen mit DNT verwendet.
- {{HTTPHeader("Sec-GPC")}} {{non-standard_inline}} {{experimental_inline}}
  - : Gibt an, ob der Benutzer damit einverstanden ist, dass eine Website oder ein Dienst seine personenbezogenen Daten an Dritte verkauft oder weitergibt.

### Sicherheit

- {{HTTPHeader("Origin-Agent-Cluster")}} {{experimental_inline}}
  - : Response-Header, der angibt, dass das zugehörige [`Document`](/de/docs/Web/API/Document) in einem _nach Ursprung getrennten [Agent-Cluster](https://tc39.es/ecma262/#sec-agent-clusters)_ platziert werden soll.
    Diese Isolation ermöglicht es User-Agents, implementierungsspezifische Ressourcen wie Prozesse oder Threads effizienter auf Agent-Cluster zu verteilen.

### Server-sent Events

- {{HTTPHeader("NEL")}} {{experimental_inline}}
  - : Definiert einen Mechanismus, mit dem Entwickler eine Richtlinie für Berichte über Netzwerkfehler festlegen können.

### Topics API

Die Topics API bietet Entwicklern einen Mechanismus zur Umsetzung von Anwendungsfällen wie interessenbezogener Werbung (IBA).
Weitere Informationen finden Sie in der Dokumentation zur [Topics API](/de/docs/Web/API/Topics_API).

- {{HTTPHeader("Observe-Browsing-Topics")}} {{experimental_inline}} {{non-standard_inline}}
  - : Response-Header, mit dem Interessengebiete, die aus der URL einer aufrufenden Website abgeleitet wurden, als beobachtet markiert werden. Dies geschieht in der Antwort auf eine Anfrage, die von einer Funktion zur Nutzung der Topics API erzeugt wurde.
- {{HTTPHeader("Sec-Browsing-Topics")}} {{experimental_inline}} {{non-standard_inline}}
  - : Request-Header, der die für den aktuellen Benutzer ausgewählten Interessengebiete zusammen mit der zugehörigen Anfrage sendet. Eine Werbetechnologie-Plattform kann damit eine personalisierte Anzeige auswählen.

### Sonstige

- {{HTTPHeader("Early-Data")}} {{experimental_inline}}
  - : Gibt an, dass die Anfrage in TLS-Early-Data übertragen wurde.
- {{HTTPHeader("Idempotency-Key")}} {{experimental_inline}}
  - : Stellt einen eindeutigen Schlüssel für `POST`- und `PATCH`-Anfragen bereit, damit diese idempotent ausgeführt werden können.
- {{HTTPHeader("Set-Login")}} {{experimental_inline}}
  - : Response-Header, den ein föderierter Identitätsanbieter (IdP) sendet, um seinen Anmeldestatus festzulegen, also anzugeben, ob im aktuellen Browser Benutzer beim IdP angemeldet sind.
    Der Browser speichert diesen Status und verwendet ihn für die [FedCM API](/de/docs/Web/API/FedCM_API).
- {{HTTPHeader("Speculation-Rules")}} {{experimental_inline}}
  - : Stellt eine Liste von URLs zu Textressourcen bereit, die JSON-Definitionen von [Spekulationsregeln](/de/docs/Web/API/Speculation_Rules_API) enthalten. Wenn die Antwort ein HTML-Dokument ist, werden diese Regeln zum Spekulationsregelsatz des Dokuments hinzugefügt.
- {{HTTPHeader("Sec-Speculation-Tags")}} {{experimental_inline}}
  - : Enthält einen oder mehrere Tag-Werte aus den Spekulationsregeln, die zur Spekulation geführt haben. So kann ein Server erkennen, welche Regeln eine Spekulation ausgelöst haben, und sie gegebenenfalls blockieren.
- {{HTTPHeader("Supports-Loading-Mode")}} {{experimental_inline}}
  - : Wird von einem Navigationsziel gesetzt, um die Verwendung verschiedener risikoreicherer Lademodi zuzulassen. Beispielsweise erfordert [Prerendering](/de/docs/Web/API/Speculation_Rules_API#using_prerendering) zwischen unterschiedlichen Ursprüngen derselben Site den Wert `credentialed-prerender` für `Supports-Loading-Mode`.

## Nicht standardisierte Header

- {{HTTPHeader("X-Forwarded-For")}} {{non-standard_inline}}
  - : Identifiziert die ursprünglichen IP-Adressen eines Clients, der über einen HTTP-Proxy oder Load Balancer eine Verbindung zu einem Webserver herstellt.
- {{HTTPHeader("X-Forwarded-Host")}} {{non-standard_inline}}
  - : Identifiziert den ursprünglich angeforderten Host, über den ein Client eine Verbindung zu Ihrem Proxy oder Load Balancer hergestellt hat.
- {{HTTPHeader("X-Forwarded-Proto")}} {{non-standard_inline}}
  - : Identifiziert das Protokoll (HTTP oder HTTPS), mit dem ein Client eine Verbindung zu Ihrem Proxy oder Load Balancer hergestellt hat.
- {{HTTPHeader("X-DNS-Prefetch-Control")}} {{non-standard_inline}}
  - : Steuert das DNS-Prefetching. Bei dieser Funktion lösen Browser Domainnamen vorsorglich auf: sowohl für Links, denen der Benutzer möglicherweise folgt, als auch für URLs von Elementen, auf die das Dokument verweist, etwa Bilder, CSS und JavaScript.
- {{HTTPHeader("X-Robots-Tag")}} {{non-standard_inline}}
  - : Der HTTP-Header [`X-Robots-Tag`](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag) gibt an, wie eine Webseite in öffentlichen Suchmaschinenergebnissen indexiert werden soll. Der Header entspricht [`<meta name="robots">`](/de/docs/Web/HTML/Reference/Elements/meta/name/robots)-Elementen.

## Veraltete Header

- {{HTTPHeader("Pragma")}} {{deprecated_inline}}
  - : Implementierungsspezifischer Header, der an beliebiger Stelle der Anfrage-Antwort-Kette unterschiedliche Auswirkungen haben kann. Er dient der Abwärtskompatibilität mit HTTP/1.0-Caches, in denen der Header `Cache-Control` noch nicht vorhanden ist.
- {{HTTPHeader("Warning")}} {{deprecated_inline}}
  - : Allgemeine Warninformationen zu möglichen Problemen.

## Siehe auch

- [Wikipedia-Seite mit einer Liste von HTTP-Headern](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields)
- [IANA-Register](https://www.iana.org/assignments/http-fields)
- [HTTP-Arbeitsgruppe](https://httpwg.org/specs/)
