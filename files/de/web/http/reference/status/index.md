---
title: HTTP-Antwortstatuscodes
slug: Web/HTTP/Reference/Status
l10n:
  sourceCommit: 77bc3cd58bad9a95a48ed5aff36c32f25448d590
---

HTTP-Antwortstatuscodes geben an, ob eine bestimmte [HTTP](/de/docs/Web/HTTP)-Anfrage erfolgreich abgeschlossen wurde.
Die Antworten sind in fünf Klassen unterteilt:

1. [Informative Antworten](#informative_antworten) (`100` – `199`)
2. [Erfolgreiche Antworten](#erfolgreiche_antworten) (`200` – `299`)
3. [Weiterleitungsnachrichten](#weiterleitungsnachrichten) (`300` – `399`)
4. [Client-Fehlerantworten](#client-fehlerantworten) (`400` – `499`)
5. [Server-Fehlerantworten](#server-fehlerantworten) (`500` – `599`)

Die unten aufgeführten Statuscodes sind in [RFC 9110](https://httpwg.org/specs/rfc9110.html#overview.of.status.codes) definiert.

> [!NOTE]
> Wenn Sie eine Antwort erhalten, die hier nicht aufgeführt ist, handelt es sich um eine nicht standardisierte Antwort, die möglicherweise spezifisch für die Serversoftware ist.

## Informative Antworten

- {{HTTPStatus(100, "100 Continue")}}
  - : Diese Zwischenantwort gibt an, dass der Client die Anfrage fortsetzen oder die Antwort ignorieren soll, wenn die Anfrage bereits abgeschlossen ist.
- {{HTTPStatus(101, "101 Switching Protocols")}}
  - : Dieser Code wird als Antwort auf einen {{HTTPHeader("Upgrade")}}-Anfrageheader des Clients gesendet und gibt an, zu welchem Protokoll der Server wechselt.
- `102 Processing` {{deprecated_inline}}
  - : Dieser Code wurde im Zusammenhang mit {{Glossary("WebDAV", "Web Distributed Authoring (WebDAV")}} verwendet, um anzuzeigen, dass der Server eine Anfrage erhalten hatte, zum Zeitpunkt der Antwort aber noch kein Status verfügbar war.
    Der Statuscode wurde erstmals in {{RFC("2518")}} eingeführt, jedoch in {{RFC("4918")}} aus WebDAV entfernt.
    Der Antwortcode gilt als veraltet und wird nicht mehr verwendet.
- {{HTTPStatus(103, "103 Early Hints")}}
  - : Dieser Statuscode ist hauptsächlich für die Verwendung mit dem {{HTTPHeader("Link")}}-Header vorgesehen. Er ermöglicht dem User Agent, Ressourcen [vorab zu laden](/de/docs/Web/HTML/Reference/Attributes/rel/preload), während der Server eine Antwort vorbereitet, oder [vorab eine Verbindung](/de/docs/Web/HTML/Reference/Attributes/rel/preconnect) zu einem Ursprung herzustellen, von dem die Seite Ressourcen benötigt.

## Erfolgreiche Antworten

- {{HTTPStatus(200, "200 OK")}}
  - : Die Anfrage war erfolgreich. Das Ergebnis und die Bedeutung von „erfolgreich“ hängen von der HTTP-Methode ab:
    - {{HTTPMethod("GET")}}: Die Ressource wurde abgerufen und im Nachrichtenkörper übertragen.
    - {{HTTPMethod("HEAD")}}: Die Antwort enthält Repräsentationsheader, aber keinen Nachrichtenkörper.
    - {{HTTPMethod("PUT")}} oder {{HTTPMethod("POST")}}: Die Ressource, die das Ergebnis der Aktion beschreibt, wird im Nachrichtenkörper übertragen.
    - {{HTTPMethod("TRACE")}}: Der Nachrichtenkörper enthält die Anfrage so, wie sie beim Server eingegangen ist.
- {{HTTPStatus(201, "201 Created")}}
  - : Die Anfrage war erfolgreich, und infolgedessen wurde eine neue Ressource erstellt. Dies ist typischerweise die Antwort auf {{HTTPMethod("POST")}}-Anfragen oder manche {{HTTPMethod("PUT")}}-Anfragen.
- {{HTTPStatus(202, "202 Accepted")}}
  - : Die Anfrage wurde empfangen, aber noch nicht verarbeitet.
    Diese Antwort macht keine Aussage über das Ergebnis, da es in HTTP keine Möglichkeit gibt, später eine asynchrone Antwort über den Ausgang der Anfrage zu senden.
    Sie ist für Fälle vorgesehen, in denen ein anderer Prozess oder Server die Anfrage bearbeitet, oder für die Stapelverarbeitung.
- {{HTTPStatus(203, "203 Non-Authoritative Information")}}
  - : Dieser Antwortcode bedeutet, dass die zurückgegebenen Metadaten nicht genau den auf dem Ursprungsserver verfügbaren entsprechen, sondern aus einer lokalen Kopie oder der Kopie eines Drittanbieters stammen.
    Dies wird meist bei Spiegelservern oder Sicherungskopien einer anderen Ressource verwendet.
    Außer in diesem speziellen Fall ist die Antwort {{HTTPStatus(200, "200 OK")}} diesem Status vorzuziehen.
- {{HTTPStatus(204, "204 No Content")}}
  - : Für diese Anfrage gibt es keinen Inhalt zu senden, die Header sind jedoch nützlich.
    Der User Agent kann seine zwischengespeicherten Header für diese Ressource mit den neuen aktualisieren.
- {{HTTPStatus(205, "205 Reset Content")}}
  - : Weist den User Agent an, das Dokument zurückzusetzen, von dem die Anfrage gesendet wurde.
- {{HTTPStatus(206, "206 Partial Content")}}
  - : Dieser Antwortcode wird als Antwort auf eine [Bereichsanfrage](/de/docs/Web/HTTP/Guides/Range_requests) verwendet, wenn der Client einen oder mehrere Teile einer Ressource angefordert hat.
- {{HTTPStatus(207, "207 Multi-Status")}} ({{Glossary("WebDAV", "WebDAV")}})
  - : Übermittelt Informationen über mehrere Ressourcen, wenn mehrere Statuscodes zutreffen könnten.
- {{HTTPStatus(208, "208 Already Reported")}} ({{Glossary("WebDAV", "WebDAV")}})
  - : Wird innerhalb eines `<dav:propstat>`-Antwortelements verwendet, um zu vermeiden, dass die internen Mitglieder mehrerer Bindungen an dieselbe Sammlung wiederholt aufgelistet werden.
- {{HTTPStatus(226, "226 IM Used")}} ([HTTP-Delta-Codierung](https://datatracker.ietf.org/doc/html/rfc3229))
  - : Der Server hat eine {{HTTPMethod("GET")}}-Anfrage für die Ressource erfüllt. Die Antwort ist eine Repräsentation des Ergebnisses einer oder mehrerer auf die aktuelle Instanz angewendeter Instanzmanipulationen.

## Weiterleitungsnachrichten

- {{HTTPStatus(300, "300 Multiple Choices")}}
  - : Bei der [vom Agent gesteuerten Inhaltsaushandlung](/de/docs/Web/HTTP/Guides/Content_negotiation#agent-driven_negotiation) gibt es für die Anfrage mehr als eine mögliche Antwort, und der User Agent oder der Benutzer soll eine davon auswählen.
    Es gibt kein standardisiertes Verfahren, mit dem Clients automatisch eine der Antworten auswählen können. Daher wird dieser Status selten verwendet.
- {{HTTPStatus(301, "301 Moved Permanently")}}
  - : Die URL der angeforderten Ressource wurde dauerhaft geändert. Die neue URL wird in der Antwort angegeben.
- {{HTTPStatus(302, "302 Found")}}
  - : Dieser Antwortcode bedeutet, dass die URI der angeforderten Ressource _vorübergehend_ geändert wurde.
    Die URI könnte sich künftig erneut ändern. Daher sollte der Client bei zukünftigen Anfragen dieselbe URI verwenden.
- {{HTTPStatus(303, "303 See Other")}}
  - : Der Server sendet diese Antwort, um den Client anzuweisen, die angeforderte Ressource mit einer {{HTTPMethod("GET")}}-Anfrage unter einer anderen URI abzurufen.
- {{HTTPStatus(304, "304 Not Modified")}}
  - : Dieser Status wird für die Zwischenspeicherung verwendet.
    Er teilt dem Client mit, dass die Antwort nicht geändert wurde und er deshalb weiterhin dieselbe [zwischengespeicherte](/de/docs/Web/HTTP/Guides/Caching) Version der Antwort verwenden kann.
- `305 Use Proxy` {{deprecated_inline}}
  - : Wurde in einer früheren Version der HTTP-Spezifikation definiert, um anzugeben, dass eine angeforderte Antwort über einen Proxy abgerufen werden muss.
    Dieser Status wurde wegen Sicherheitsbedenken hinsichtlich der In-Band-Konfiguration eines Proxys als veraltet eingestuft.
- `306 unused`
  - : Dieser Antwortcode wird nicht mehr verwendet, ist aber reserviert. Er wurde in einer früheren Version der HTTP/1.1-Spezifikation verwendet.
- {{HTTPStatus(307, "307 Temporary Redirect")}}
  - : Der Server sendet diese Antwort, um den Client anzuweisen, die angeforderte Ressource unter einer anderen URI mit derselben Methode abzurufen, die in der vorherigen Anfrage verwendet wurde.
    Dies hat dieselbe Bedeutung wie der Antwortcode `302 Found`, mit dem Unterschied, dass der User Agent die verwendete HTTP-Methode _nicht_ ändern darf: Wurde für die erste Anfrage {{HTTPMethod("POST")}} verwendet, muss für die weitergeleitete Anfrage `POST` verwendet werden.
- {{HTTPStatus(308, "308 Permanent Redirect")}}
  - : Dies bedeutet, dass sich die Ressource jetzt dauerhaft unter einer anderen URI befindet, die im {{HTTPHeader("Location")}}-Antwortheader angegeben wird.
    Dies hat dieselbe Bedeutung wie der HTTP-Antwortcode `301 Moved Permanently`, mit dem Unterschied, dass der User Agent die verwendete HTTP-Methode _nicht_ ändern darf: Wurde für die erste Anfrage {{HTTPMethod("POST")}} verwendet, muss für die zweite Anfrage `POST` verwendet werden.

## Client-Fehlerantworten

- {{HTTPStatus(400, "400 Bad Request")}}
  - : Der Server kann oder will die Anfrage nicht verarbeiten, weil er einen Clientfehler annimmt (z. B. eine fehlerhafte Anfragesyntax, eine ungültige Strukturierung der Anfragenachricht oder eine irreführende Weiterleitung der Anfrage).
- {{HTTPStatus(401, "401 Unauthorized")}}
  - : Obwohl der HTTP-Standard „unauthorized“ angibt, bedeutet diese Antwort inhaltlich „nicht authentifiziert“.
    Das heißt, der Client muss sich authentifizieren, um die angeforderte Antwort zu erhalten.
- {{HTTPStatus(402, "402 Payment Required")}}
  - : Dieser Code war ursprünglich für digitale Zahlungssysteme vorgesehen. Der Statuscode wird jedoch selten verwendet, und es gibt keine standardisierte Konvention dafür.
- {{HTTPStatus(403, "403 Forbidden")}}
  - : Der Client hat keine Zugriffsrechte auf den Inhalt. Deshalb verweigert der Server die Bereitstellung der angeforderten Ressource.
    Anders als bei `401 Unauthorized` ist die Identität des Clients dem Server bekannt.
- {{HTTPStatus(404, "404 Not Found")}}
  - : Der Server kann die angeforderte Ressource nicht finden.
    Im Browser bedeutet dies, dass die URL nicht erkannt wird.
    Bei einer API kann es auch bedeuten, dass der Endpunkt gültig ist, die Ressource selbst aber nicht existiert.
    Server können diese Antwort auch anstelle von `403 Forbidden` senden, um die Existenz einer Ressource vor einem nicht autorisierten Client zu verbergen.
    Dieser Antwortcode ist aufgrund seines häufigen Auftretens im Web wahrscheinlich der bekannteste.
- {{HTTPStatus(405, "405 Method Not Allowed")}}
  - : Die [Anfragemethode](/de/docs/Web/HTTP/Reference/Methods) ist dem Server bekannt, wird von der Zielressource aber nicht unterstützt.
    Beispielsweise kann eine API `DELETE` für eine Ressource oder die Methode `TRACE` grundsätzlich nicht zulassen.
- {{HTTPStatus(406, "406 Not Acceptable")}}
  - : Diese Antwort wird gesendet, wenn der Webserver nach einer [servergesteuerten Inhaltsaushandlung](/de/docs/Web/HTTP/Guides/Content_negotiation#server-driven_content_negotiation) keinen Inhalt findet, der den vom User Agent angegebenen Kriterien entspricht.
- {{HTTPStatus(407, "407 Proxy Authentication Required")}}
  - : Dies ähnelt `401 Unauthorized`, allerdings ist eine Authentifizierung gegenüber einem Proxy erforderlich.
- {{HTTPStatus(408, "408 Request Timeout")}}
  - : Einige Server senden diese Antwort bei einer inaktiven Verbindung, auch wenn der Client zuvor keine Anfrage gesendet hat.
    Sie bedeutet, dass der Server diese ungenutzte Verbindung schließen möchte.
    Diese Antwort wird häufiger verwendet, seit einige Browser Mechanismen zum vorzeitigen Aufbau von HTTP-Verbindungen einsetzen, um das Surfen zu beschleunigen.
    Manche Server schließen eine Verbindung, ohne diese Nachricht zu senden.
- {{HTTPStatus(409, "409 Conflict")}}
  - : Diese Antwort wird gesendet, wenn eine Anfrage mit dem aktuellen Zustand des Servers in Konflikt steht.
    Bei der entfernten Webbearbeitung mit {{Glossary("WebDAV", "WebDAV")}} werden `409`-Antworten als Fehlermeldungen an den Client gesendet, damit ein Benutzer den Konflikt möglicherweise beheben und die Anfrage erneut senden kann.
- {{HTTPStatus(410, "410 Gone")}}
  - : Diese Antwort wird gesendet, wenn der angeforderte Inhalt dauerhaft vom Server gelöscht wurde und keine Weiterleitungsadresse vorhanden ist.
    Von Clients wird erwartet, dass sie ihre zwischengespeicherten Einträge und Links zu der Ressource entfernen.
    Laut HTTP-Spezifikation ist dieser Statuscode für „zeitlich begrenzte Werbeangebote“ vorgesehen.
    APIs müssen gelöschte Ressourcen nicht zwingend mit diesem Statuscode kennzeichnen.
- {{HTTPStatus(411, "411 Length Required")}}
  - : Der Server hat die Anfrage abgelehnt, weil das Headerfeld {{HTTPHeader("Content-Length")}} nicht definiert ist, der Server es aber benötigt.
- {{HTTPStatus(412, "412 Precondition Failed")}}
  - : Bei [bedingten Anfragen](/de/docs/Web/HTTP/Guides/Conditional_requests) hat der Client in seinen Headern Vorbedingungen angegeben, die der Server nicht erfüllt.
- {{HTTPStatus(413, "413 Content Too Large")}}
  - : Der Anfragekörper überschreitet die vom Server festgelegten Größenbeschränkungen.
    Der Server kann die Verbindung schließen oder ein {{HTTPHeader("Retry-After")}}-Headerfeld zurückgeben.
- {{HTTPStatus(414, "414 URI Too Long")}}
  - : Die vom Client angeforderte URI ist länger, als der Server verarbeiten möchte.
- {{HTTPStatus(415, "415 Unsupported Media Type")}}
  - : Das Medienformat der angeforderten Daten wird vom Server nicht unterstützt. Daher lehnt der Server die Anfrage ab.
- {{HTTPStatus(416, "416 Range Not Satisfiable")}}
  - : Die im `Range`-Headerfeld der Anfrage angegebenen [Bereiche](/de/docs/Web/HTTP/Guides/Range_requests) können nicht bereitgestellt werden.
    Möglicherweise liegt der angeforderte Bereich außerhalb der Größe der Daten der Zielressource.
- {{HTTPStatus(417, "417 Expectation Failed")}}
  - : Dieser Antwortcode bedeutet, dass der Server die im {{HTTPHeader("Expect")}}-Anfrageheaderfeld angegebene Erwartung nicht erfüllen kann.
- {{HTTPStatus(418, "418 I'm a teapot")}}
  - : Der Server weigert sich, mit einer Teekanne Kaffee zu kochen.
- {{HTTPStatus(421, "421 Misdirected Request")}}
  - : Die Anfrage wurde an einen Server gerichtet, der keine Antwort darauf erzeugen kann.
    Diese Antwort kann von einem Server gesendet werden, der nicht dafür konfiguriert ist, Antworten für die Kombination aus Schema und Authority in der Anfrage-URI zu erzeugen.
- {{HTTPStatus(422, "422 Unprocessable Content")}}
  - : Die Anfrage war korrekt formatiert, konnte aber aufgrund semantischer Fehler nicht verarbeitet werden.
- {{HTTPStatus(423, "423 Locked")}} ({{Glossary("WebDAV", "WebDAV")}})
  - : Die Ressource, auf die zugegriffen wird, ist gesperrt.
- {{HTTPStatus(424, "424 Failed Dependency")}} ({{Glossary("WebDAV", "WebDAV")}})
  - : Die Anfrage ist fehlgeschlagen, weil eine vorherige Anfrage fehlgeschlagen ist.
- {{HTTPStatus(425, "425 Too Early")}} {{experimental_inline}}
  - : Gibt an, dass der Server das Risiko nicht eingehen möchte, eine Anfrage zu verarbeiten, die erneut gesendet werden könnte.
- {{HTTPStatus(426, "426 Upgrade Required")}}
  - : Der Server lehnt es ab, die Anfrage mit dem aktuellen Protokoll auszuführen, ist dazu aber möglicherweise bereit, nachdem der Client zu einem anderen Protokoll gewechselt hat.
    Der Server sendet in einer 426-Antwort einen {{HTTPHeader("Upgrade")}}-Header, um das erforderliche Protokoll oder die erforderlichen Protokolle anzugeben.
- {{HTTPStatus(428, "428 Precondition Required")}}
  - : Der Ursprungsserver verlangt, dass die Anfrage [bedingt](/de/docs/Web/HTTP/Guides/Conditional_requests) ist.
    Diese Antwort soll das Problem „verlorener Aktualisierungen“ verhindern: Ein Client ruft mit {{HTTPMethod("GET")}} den Zustand einer Ressource ab, ändert ihn und sendet ihn mit {{HTTPMethod("PUT")}} an den Server zurück. Wenn zwischenzeitlich ein Dritter den Zustand auf dem Server geändert hat, entsteht ein Konflikt.
- {{HTTPStatus(429, "429 Too Many Requests")}}
  - : Der Benutzer hat innerhalb eines bestimmten Zeitraums zu viele Anfragen gesendet ({{Glossary("Rate_limit", "Ratenbegrenzung")}}).
- {{HTTPStatus(431, "431 Request Header Fields Too Large")}}
  - : Der Server möchte die Anfrage nicht verarbeiten, weil ihre Headerfelder zu groß sind.
    Die Anfrage kann erneut gesendet werden, nachdem die Größe der Anfrageheaderfelder reduziert wurde.
- {{HTTPStatus(451, "451 Unavailable For Legal Reasons")}}
  - : Der User Agent hat eine Ressource angefordert, die aus rechtlichen Gründen nicht bereitgestellt werden darf, beispielsweise eine von einer Regierung zensierte Webseite.

## Server-Fehlerantworten

- {{HTTPStatus(500, "500 Internal Server Error")}}
  - : Der Server ist auf eine Situation gestoßen, mit der er nicht umgehen kann.
    Dieser Fehler ist allgemein gehalten und gibt an, dass der Server keinen passenderen `5XX`-Statuscode für die Antwort finden kann.
- {{HTTPStatus(501, "501 Not Implemented")}}
  - : Die Anfragemethode wird vom Server nicht unterstützt und kann nicht verarbeitet werden. Die einzigen Methoden, die Server unterstützen müssen (und für die sie diesen Code daher nicht zurückgeben dürfen), sind {{HTTPMethod("GET")}} und {{HTTPMethod("HEAD")}}.
- {{HTTPStatus(502, "502 Bad Gateway")}}
  - : Diese Fehlerantwort bedeutet, dass der Server bei seiner Tätigkeit als Gateway eine ungültige Antwort erhalten hat, als er eine für die Verarbeitung der Anfrage benötigte Antwort abrufen wollte.
- {{HTTPStatus(503, "503 Service Unavailable")}}
  - : Der Server ist nicht bereit, die Anfrage zu verarbeiten.
    Häufige Ursachen sind Wartungsarbeiten oder eine Überlastung des Servers.
    Zusammen mit dieser Antwort sollte eine benutzerfreundliche Seite gesendet werden, die das Problem erklärt.
    Diese Antwort sollte für vorübergehende Zustände verwendet werden. Der HTTP-Header {{HTTPHeader("Retry-After")}} sollte nach Möglichkeit die geschätzte Zeit bis zur Wiederherstellung des Dienstes enthalten.
    Der Webmaster muss auch auf die mit dieser Antwort gesendeten Header zur Zwischenspeicherung achten, da Antworten auf solche vorübergehenden Zustände normalerweise nicht zwischengespeichert werden sollten.
- {{HTTPStatus(504, "504 Gateway Timeout")}}
  - : Diese Fehlerantwort wird ausgegeben, wenn der Server als Gateway fungiert und nicht rechtzeitig eine Antwort erhält.
- {{HTTPStatus(505, "505 HTTP Version Not Supported")}}
  - : Die in der Anfrage verwendete HTTP-Version wird vom Server nicht unterstützt.
- {{HTTPStatus(506, "506 Variant Also Negotiates")}}
  - : Der Server weist einen internen Konfigurationsfehler auf: Bei der Inhaltsaushandlung ist die ausgewählte Variante so konfiguriert, dass sie selbst eine Inhaltsaushandlung durchführt. Dadurch entstehen bei der Erstellung von Antworten zirkuläre Verweise.
- {{HTTPStatus(507, "507 Insufficient Storage")}} ({{Glossary("WebDAV", "WebDAV")}})
  - : Die Methode konnte für die Ressource nicht ausgeführt werden, weil der Server die für den erfolgreichen Abschluss der Anfrage benötigte Repräsentation nicht speichern kann.
- {{HTTPStatus(508, "508 Loop Detected")}} ({{Glossary("WebDAV", "WebDAV")}})
  - : Der Server hat bei der Verarbeitung der Anfrage eine Endlosschleife erkannt.
- {{HTTPStatus(510, "510 Not Extended")}}
  - : Die Client-Anfrage gibt eine HTTP-Erweiterung ({{RFC("2774")}}) an, die zur Verarbeitung der Anfrage verwendet werden soll, aber nicht unterstützt wird.
- {{HTTPStatus(511, "511 Network Authentication Required")}}
  - : Gibt an, dass sich der Client authentifizieren muss, um Netzwerkzugriff zu erhalten.

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Liste der HTTP-Statuscodes auf Wikipedia](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)
- [Offizielles IANA-Verzeichnis der HTTP-Statuscodes](https://www.iana.org/assignments/http-status-codes)
- [Hinweise zur Entfernung von „102 Processing“ in RFC 4918](https://www.rfc-editor.org/info/rfc4918/#section-21.4)
