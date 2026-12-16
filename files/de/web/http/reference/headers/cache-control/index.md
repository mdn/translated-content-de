---
title: Cache-Control header
short-title: Cache-Control
slug: Web/HTTP/Reference/Headers/Cache-Control
l10n:
  sourceCommit: 5594ad425195a36bf2d0eafcedaedc0cb08f54d3
---

Der HTTP-Header **`Cache-Control`** enthält sowohl in Anfragen als auch in Antworten _Direktiven_ (Anweisungen), die das [Caching](/de/docs/Web/HTTP/Guides/Caching) in Browsern und gemeinsam genutzten Caches (z. B. Proxys und CDNs) steuern.

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">Header-Typ</th>
      <td>
        {{Glossary("Request_header", "Anfrage-Header")}},
        {{Glossary("Response_header", "Antwort-Header")}}
      </td>
    </tr>
    <tr>
      <th scope="row">{{Glossary("Forbidden_request_header", "Verbotener Anfrage-Header")}}</th>
      <td>Nein</td>
    </tr>
    <tr>
      <th scope="row">
        {{Glossary("CORS-safelisted_response_header", "CORS-safelisted-Antwort-Header")}}
      </th>
      <td>Ja</td>
    </tr>
  </tbody>
</table>

## Syntax

```http
Cache-Control: <directive>, <directive>, ...
```

Für Cache-Direktiven gelten folgende Regeln:

- Bei Cache-Direktiven wird nicht zwischen Groß- und Kleinschreibung unterschieden. Dennoch wird Kleinschreibung empfohlen, da einige Implementierungen Direktiven in Großbuchstaben nicht erkennen.
- Mehrere Direktiven sind zulässig und müssen durch Kommas getrennt werden (z. B. `Cache-control: max-age=180, public`).
- Einige Direktiven haben ein optionales Argument. Ist ein Argument vorhanden, wird es durch ein Gleichheitszeichen (`=`) vom Namen der Direktive getrennt. Die Argumente dieser Direktiven sind üblicherweise Ganzzahlen und stehen daher nicht in Anführungszeichen (z. B. `Cache-control: max-age=12`).

### Cache-Direktiven

Die folgende Tabelle enthält die standardisierten `Cache-Control`-Direktiven:

| Anfrage                               | Antwort                                             |
| ------------------------------------- | --------------------------------------------------- |
| [`max-age`](#max-age_2)               | [`max-age`](#max-age)                               |
| [`max-stale`](#max-stale)             | -                                                   |
| [`min-fresh`](#min-fresh)             | -                                                   |
| -                                     | [`s-maxage`](#s-maxage)                             |
| [`no-cache`](#no-cache_2)             | [`no-cache`](#no-cache)                             |
| [`no-store`](#no-store_2)             | [`no-store`](#no-store)                             |
| [`no-transform`](#no-transform_2)     | [`no-transform`](#no-transform)                     |
| [`only-if-cached`](#only-if-cached)   | -                                                   |
| -                                     | [`must-revalidate`](#must-revalidate)               |
| -                                     | [`proxy-revalidate`](#proxy-revalidate)             |
| -                                     | [`must-understand`](#must-understand)               |
| -                                     | [`private`](#private)                               |
| -                                     | [`public`](#public)                                 |
| -                                     | [`immutable`](#immutable)                           |
| -                                     | [`stale-while-revalidate`](#stale-while-revalidate) |
| [`stale-if-error`](#stale-if-error_2) | [`stale-if-error`](#stale-if-error)                 |

Hinweis: Informationen zur Unterstützung finden Sie in der [Kompatibilitätstabelle](#browser-kompatibilität). User Agents sollten Direktiven ignorieren, die sie nicht erkennen.

## Begriffe

Dieser Abschnitt definiert die in diesem Dokument verwendeten Begriffe. Einige davon stammen aus der Spezifikation.

- (HTTP-)Cache
  - : Eine Implementierung, die Anfragen und Antworten zur Wiederverwendung bei späteren Anfragen aufbewahrt. Ein Cache kann gemeinsam genutzt oder privat sein.
- Gemeinsam genutzter Cache
  - : Ein Cache zwischen dem Ursprungsserver und den Clients (z. B. ein Proxy oder CDN). Er speichert eine Antwort und verwendet sie für mehrere Benutzer wieder. Daher sollten Entwickler vermeiden, dass personalisierte Inhalte in einem gemeinsam genutzten Cache gespeichert werden.
- Privater Cache
  - : Ein Cache auf dem Client. Er wird auch _lokaler Cache_ oder _Browser-Cache_ genannt. Er kann personalisierte Inhalte für einen einzelnen Benutzer speichern und wiederverwenden.
- Antwort speichern
  - : Eine Antwort in Caches speichern, wenn sie cachebar ist. Die gespeicherte Antwort wird jedoch nicht immer unverändert wiederverwendet. (Üblicherweise bedeutet „cachen“, eine Antwort zu speichern.)
- Antwort wiederverwenden
  - : Gespeicherte Antworten für spätere Anfragen wiederverwenden.
- Antwort revalidieren
  - : Beim Ursprungsserver nachfragen, ob eine gespeicherte Antwort noch [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist. Die Revalidierung erfolgt üblicherweise über eine bedingte Anfrage.
- Aktuelle Antwort
  - : Bezeichnet eine [aktuelle](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) Antwort. Je nach Anfrage-Direktiven kann sie üblicherweise für spätere Anfragen wiederverwendet werden.
- Veraltete Antwort
  - : Bezeichnet eine [veraltete Antwort](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age). Sie kann üblicherweise nicht unverändert wiederverwendet werden. Caches müssen veraltete Antworten nicht sofort entfernen, da eine Revalidierung ergeben kann, dass die Antwort wieder [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist.
- Alter
  - : Die Zeit seit der Erzeugung einer Antwort. Sie ist ein Kriterium dafür, ob eine Antwort [aktuell oder veraltet](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist.

## Direktiven

Dieser Abschnitt beschreibt Direktiven, die das Caching beeinflussen – sowohl Antwort- als auch Anfrage-Direktiven.

### Antwort-Direktiven

#### `max-age`

Die Antwort-Direktive `max-age=N` gibt an, dass die Antwort bis _N_ Sekunden nach ihrer Erzeugung [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) bleibt.

```http
Cache-Control: max-age=604800
```

Sie gibt an, dass Caches diese Antwort speichern und für spätere Anfragen wiederverwenden können, solange sie [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist.

Beachten Sie, dass `max-age` sich nicht auf die seit dem Empfang der Antwort verstrichene Zeit bezieht, sondern auf die Zeit seit ihrer Erzeugung auf dem Ursprungsserver.
Wenn andere Caches auf dem Netzwerkpfad der Antwort diese beispielsweise 100 Sekunden lang speichern (angegeben durch das Antwort-Header-Feld `Age`), zieht der Browser-Cache 100 Sekunden von ihrer [Gültigkeitsdauer](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ab.

Ist der Wert von `max-age` negativ (z. B. `-1`) oder keine Ganzzahl (z. B. `3599.99`), ist das Cache-Verhalten nicht festgelegt. Caches wird empfohlen, den Wert wie `0` zu behandeln (siehe den Abschnitt [Calculating Freshness Lifetime](https://httpwg.org/specs/rfc9111.html#calculating.freshness.lifetime) der HTTP-Spezifikation).

```http
Cache-Control: max-age=604800
Age: 100
```

#### `s-maxage`

Die Antwort-Direktive `s-maxage` gibt an, wie lange eine Antwort in einem gemeinsam genutzten Cache [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) bleibt.
Private Caches ignorieren `s-maxage`. Für gemeinsam genutzte Caches hat die Direktive Vorrang vor einem vorhandenen Wert aus `max-age` oder dem Header `Expires`.

```http
Cache-Control: s-maxage=604800
```

#### `no-cache`

Die Antwort-Direktive `no-cache` gibt an, dass die Antwort in Caches gespeichert werden darf, aber vor jeder Wiederverwendung beim Ursprungsserver validiert werden muss – auch wenn der Cache keine Verbindung zum Ursprungsserver hat.

```http
Cache-Control: no-cache
```

Wenn Caches bei der Wiederverwendung gespeicherter Inhalte stets prüfen sollen, ob es Aktualisierungen gibt, verwenden Sie `no-cache`. Die Direktive verpflichtet Caches, jede Anfrage beim Ursprungsserver zu revalidieren.

Beachten Sie, dass `no-cache` nicht „nicht cachen“ bedeutet. `no-cache` erlaubt Caches, eine Antwort zu speichern, verlangt aber ihre Revalidierung vor der Wiederverwendung. Wenn Sie verhindern möchten, dass eine Antwort gespeichert wird, verwenden Sie `no-store`.

> [!NOTE]
> Die Direktive `no-cache` garantiert keine Revalidierung bei der Navigation im Verlauf, etwa über die Schaltfläche <kbd>Zurück</kbd>.
> Wenn der Back/Forward-Cache ({{Glossary("bfcache", "bfcache")}}) verwendet wird, stellt der Browser einen Schnappschuss der Seite wieder her, ohne sie zu revalidieren.
> Auch wenn bfcache nicht verwendet wird, kann der Browser die gespeicherte Antwort ohne Revalidierung bereitstellen.
> Dies ist [laut Spezifikation zulässig](https://httpwg.org/specs/rfc7234.html#history.lists), da die Navigation im Verlauf üblicherweise als Wiederherstellung eines Schnappschusses einer früheren Sitzung behandelt wird und nicht als neue Anfrage für eine bereits besuchte Seite.

#### `must-revalidate`

Die Antwort-Direktive `must-revalidate` gibt an, dass die Antwort in Caches gespeichert und wiederverwendet werden darf, solange sie [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist. Sobald die Antwort [veraltet](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist, muss sie vor der Wiederverwendung beim Ursprungsserver validiert werden.

Üblicherweise wird `must-revalidate` zusammen mit `max-age` verwendet.

```http
Cache-Control: max-age=604800, must-revalidate
```

HTTP erlaubt Caches, [veraltete Antworten](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) wiederzuverwenden, wenn sie keine Verbindung zum Ursprungsserver haben. `must-revalidate` verhindert dies: Entweder wird die gespeicherte Antwort beim Ursprungsserver revalidiert oder es wird eine Antwort mit dem Status 504 (Gateway Timeout) erzeugt.

> [!NOTE]
> Die Direktive `must-revalidate` garantiert keine Revalidierung bei der Navigation im Verlauf, etwa über die Schaltfläche <kbd>Zurück</kbd>.
> Wenn der Back/Forward-Cache ({{Glossary("bfcache", "bfcache")}}) verwendet wird, stellt der Browser einen Schnappschuss der Seite wieder her, ohne sie zu revalidieren.
> Auch wenn bfcache nicht verwendet wird, kann der Browser die gespeicherte Antwort ohne Revalidierung bereitstellen.
> Dies ist [laut Spezifikation zulässig](https://httpwg.org/specs/rfc7234.html#history.lists), da die Navigation im Verlauf üblicherweise als Wiederherstellung eines Schnappschusses einer früheren Sitzung behandelt wird und nicht als neue Anfrage für eine bereits besuchte Seite.

#### `proxy-revalidate`

Die Antwort-Direktive `proxy-revalidate` entspricht `must-revalidate`, gilt aber ausschließlich für gemeinsam genutzte Caches.

#### `no-store`

Die Antwort-Direktive `no-store` gibt an, dass kein Cache – weder ein privater noch ein gemeinsam genutzter – diese Antwort speichern sollte.

```http
Cache-Control: no-store
```

#### `private`

Die Antwort-Direktive `private` gibt an, dass die Antwort nur in einem privaten Cache gespeichert werden darf (z. B. in einem lokalen Browser-Cache).

```http
Cache-Control: private
```

Sie sollten `private` für benutzerspezifische Inhalte hinzufügen, insbesondere für Antworten nach der Anmeldung und für Sitzungen, die über Cookies verwaltet werden.

Fehlt `private` bei einer Antwort mit personalisierten Inhalten, kann diese in einem gemeinsam genutzten Cache gespeichert und für mehrere Benutzer wiederverwendet werden. Dadurch können personenbezogene Daten offengelegt werden.

Sie sollten `private` auch für Antworten setzen, die eine [Content Security Policy (CSP) nonce](/de/docs/Web/HTTP/Guides/CSP#nonces) enthalten. Da gemeinsam genutzte Caches Antworten mit Nonces nicht automatisch vom Caching ausschließen, kann das Weglassen von `private` dazu führen, dass dieselbe Nonce an mehrere Benutzer ausgeliefert und damit der XSS-Schutz umgangen wird.

#### `public`

Die Antwort-Direktive `public` gibt an, dass die Antwort in einem gemeinsam genutzten Cache gespeichert werden darf. Antworten auf Anfragen mit einem `Authorization`-Header-Feld dürfen normalerweise nicht in einem gemeinsam genutzten Cache gespeichert werden. Mit der Direktive `public` ist dies jedoch möglich.

```http
Cache-Control: public
```

Bei Seiten, die durch Basic Auth oder Digest Auth geschützt sind, sendet der Browser in der Regel Anfragen mit dem Header `Authorization`. Das bedeutet, dass der Zugriff auf die Antwort auf berechtigte Benutzer (mit Benutzerkonten) beschränkt ist und sie grundsätzlich nicht in einem gemeinsam genutzten Cache gespeichert werden darf – selbst wenn sie `max-age` enthält.

Mit der Direktive `public` können Sie diese Einschränkung aufheben.

```http
Cache-Control: public, max-age=604800
```

Beachten Sie, dass auch `s-maxage` oder `must-revalidate` diese Einschränkung aufheben.

Wenn eine Anfrage keinen `Authorization`-Header enthält oder die Antwort bereits `s-maxage` oder `must-revalidate` verwendet, benötigen Sie `public` nicht.

#### `must-understand`

Die Antwort-Direktive `must-understand` gibt an, dass ein Cache die Antwort nur speichern sollte, wenn er die vom Statuscode abhängigen Anforderungen an das Caching versteht.

Für ein Fallback-Verhalten sollte `must-understand` mit `no-store` kombiniert werden.

```http
Cache-Control: must-understand, no-store
```

Unterstützt ein Cache `must-understand` nicht, ignoriert er die Direktive. Ist auch `no-store` vorhanden, wird die Antwort nicht gespeichert.

Unterstützt ein Cache `must-understand`, speichert er die Antwort unter Berücksichtigung der Caching-Anforderungen, die sich aus ihrem Statuscode ergeben.

#### `no-transform`

Einige zwischengeschaltete Systeme verändern Inhalte aus unterschiedlichen Gründen. Beispielsweise konvertieren manche Bilder, um die Übertragungsgröße zu verringern. In einigen Fällen ist das für den Inhaltsanbieter unerwünscht.

`no-transform` gibt an, dass zwischengeschaltete Systeme den Inhalt der Antwort nicht verändern sollten – unabhängig davon, ob sie einen Cache implementieren.

#### `immutable`

Die Antwort-Direktive `immutable` gibt an, dass die Antwort nicht aktualisiert wird, solange sie [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist.

```http
Cache-Control: public, max-age=604800, immutable
```

Eine bewährte Vorgehensweise für statische Ressourcen besteht darin, Versionsnummern oder Hashes in ihre URLs aufzunehmen und die Ressourcen selbst nie zu verändern. Stattdessen werden sie bei Bedarf durch _neue_ Versionen mit anderen Versionsnummern oder Hashes ersetzt, sodass sich auch ihre URLs unterscheiden. Dieses Muster heißt **Cache Busting**.

```html
<script src="https://example.com/react.0.0.0.js"></script>
```

Wenn ein Benutzer eine Seite neu lädt, sendet der Browser bedingte Anfragen zur Validierung an den Ursprungsserver. Für solche statischen Ressourcen ist eine Revalidierung jedoch selbst beim Neuladen unnötig, da sie nie verändert werden.
`immutable` teilt einem Cache mit, dass die Antwort unveränderlich ist, solange sie [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist, und vermeidet solche unnötigen bedingten Anfragen an den Server.

Wenn Sie für Ressourcen Cache Busting verwenden und einen langen `max-age`-Wert festlegen, können Sie zusätzlich `immutable` angeben, um Revalidierungen zu vermeiden.

#### `stale-while-revalidate`

Die Antwort-Direktive `stale-while-revalidate` gibt an, dass ein Cache eine veraltete Antwort wiederverwenden darf, während er sie revalidiert.

```http
Cache-Control: max-age=604800, stale-while-revalidate=86400
```

Im obigen Beispiel ist die Antwort 7 Tage (604800 Sekunden) lang [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age).
Danach ist sie [veraltet](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age). Der Cache darf sie aber für Anfragen am folgenden Tag (86400 Sekunden) weiterverwenden, sofern er die Antwort im Hintergrund revalidiert.

Durch die Revalidierung wird die Antwort im Cache wieder [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age). Für Clients wirkt es daher so, als wäre sie in diesem Zeitraum durchgehend [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) gewesen. Die durch die Revalidierung entstehende Verzögerung bleibt ihnen praktisch verborgen.

Geht in diesem Zeitraum keine Anfrage ein, bleibt die Antwort im Cache [veraltet](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age), und bei der nächsten Anfrage erfolgt eine reguläre Revalidierung.

#### `stale-if-error`

Die Antwort-Direktive `stale-if-error` gibt an, dass ein Cache bei einem Fehler eine [veraltete Antwort](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) wiederverwenden darf – unabhängig davon, ob ein vorgelagerter Server den Fehler erzeugt oder er lokal entsteht. Als Fehler gilt hier jede Antwort mit dem Statuscode 500, 502, 503 oder 504.

```http
Cache-Control: max-age=604800, stale-if-error=86400
```

Im obigen Beispiel ist die Antwort 7 Tage (604800 Sekunden) lang [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age). Danach ist sie [veraltet](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age), darf bei einem Fehler aber noch einen weiteren Tag (86400 Sekunden) verwendet werden.

Nach Ablauf dieses Zeitraums erhält der Client die jeweils erzeugte Fehlerantwort.

### Anfrage-Direktiven

#### `no-cache`

Die Anfrage-Direktive `no-cache` fordert Caches auf, die Antwort vor der Wiederverwendung beim Ursprungsserver zu validieren.

```http
Cache-Control: no-cache
```

Mit `no-cache` können Clients die neueste Antwort anfordern, selbst wenn im Cache bereits eine [aktuelle](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) Antwort liegt.

Browser fügen Anfragen üblicherweise `no-cache` hinzu, wenn Benutzer das Neuladen einer Seite **erzwingen**.

#### `no-store`

Mit der Anfrage-Direktive `no-store` kann ein Client verlangen, dass Caches weder die Anfrage noch die zugehörige Antwort speichern – selbst wenn die Antwort des Ursprungsservers gespeichert werden dürfte.

```http
Cache-Control: no-store
```

#### `max-age`

Die Anfrage-Direktive `max-age=N` gibt an, dass der Client eine gespeicherte Antwort akzeptiert, die innerhalb der letzten _N_ Sekunden auf dem Ursprungsserver erzeugt wurde. _N_ kann jede nicht negative Ganzzahl sein, einschließlich `0`.

```http
Cache-Control: max-age=10800
```

Wurde im obigen Fall die Antwort mit `Cache-Control: max-age=10800` vor mehr als 3 Stunden erzeugt (berechnet anhand von `max-age` und dem Header `Age`), darf der Cache sie nicht wiederverwenden.

Viele Browser verwenden diese Direktive beim **Neuladen**, wie im Folgenden erläutert.

```http
Cache-Control: max-age=0
```

`max-age=0` ist eine Ausweichlösung für `no-cache`, da viele ältere Cache-Implementierungen (HTTP/1.0) `no-cache` nicht unterstützen. Aus Gründen der Abwärtskompatibilität verwenden Browser beim „Neuladen“ noch immer `max-age=0`. Um ein „erzwungenes Neuladen“ auszulösen, verwenden sie alternativ `no-cache`.

Ist der Wert von `max-age` negativ (z. B. `-1`) oder keine Ganzzahl (z. B. `3599.99`), ist das Cache-Verhalten nicht festgelegt. Caches wird empfohlen, den Wert wie `0` zu behandeln.

> [!NOTE]
> Die Direktive `max-age` garantiert keine Revalidierung bei der Navigation im Verlauf, etwa über die Schaltfläche <kbd>Zurück</kbd>.
> Wenn der Back/Forward-Cache ({{Glossary("bfcache", "bfcache")}}) verwendet wird, stellt der Browser einen Schnappschuss der Seite wieder her, ohne sie zu revalidieren.
> Auch wenn bfcache nicht verwendet wird, kann der Browser die gespeicherte Antwort ohne Revalidierung bereitstellen.
> Dies ist [laut Spezifikation zulässig](https://httpwg.org/specs/rfc7234.html#history.lists), da die Navigation im Verlauf üblicherweise als Wiederherstellung eines Schnappschusses einer früheren Sitzung behandelt wird und nicht als neue Anfrage für eine bereits besuchte Seite.

#### `max-stale`

Die Anfrage-Direktive `max-stale=N` gibt an, dass der Client eine gespeicherte Antwort akzeptiert, die seit höchstens _N_ Sekunden [veraltet](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist.
Wird kein Wert für _N_ angegeben, akzeptiert der Client eine veraltete Antwort unabhängig davon, wie lange sie bereits veraltet ist.

```http
Cache-Control: max-stale=3600
```

Eine Anfrage mit dem obigen Header gibt beispielsweise an, dass der Browser eine Antwort aus dem Cache akzeptiert, die innerhalb der letzten Stunde veraltet ist.

Clients können diesen Header verwenden, wenn der Ursprungsserver nicht erreichbar oder zu langsam ist und sie Antworten aus Caches akzeptieren können, auch wenn diese etwas älter sind.

Beachten Sie, dass die wichtigsten Browser Anfragen mit `max-stale` nicht unterstützen.

#### `min-fresh`

Die Anfrage-Direktive `min-fresh=N` gibt an, dass der Client eine gespeicherte Antwort akzeptiert, die noch mindestens _N_ Sekunden lang [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist.

```http
Cache-Control: min-fresh=600
```

Wurde im obigen Fall die Antwort mit `Cache-Control: max-age=3600` vor 51 Minuten in Caches gespeichert, darf der Cache sie nicht wiederverwenden.

Clients können diesen Header verwenden, wenn ein Benutzer verlangt, dass die Antwort nicht nur [aktuell](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist, sondern auch für einen bestimmten Zeitraum aktuell bleibt.

Beachten Sie, dass die wichtigsten Browser Anfragen mit `min-fresh` nicht unterstützen.

#### `no-transform`

Hat dieselbe Bedeutung wie `no-transform` für eine Antwort, gilt hier aber für eine Anfrage.

#### `only-if-cached`

Der Client gibt an, dass eine bereits im Cache gespeicherte Antwort zurückgegeben werden soll. Wenn ein Cache eine Antwort gespeichert hat, wird sie zurückgegeben – auch wenn sie veraltet ist. Ist keine gespeicherte Antwort verfügbar, wird eine Antwort mit dem Status [504 Gateway Timeout](/de/docs/Web/HTTP/Reference/Status/504) zurückgegeben.

#### `stale-if-error`

Die Anfrage-Direktive `stale-if-error` gibt an, dass der Browser bei einem Fehler von einem zwischengeschalteten Server für einen bestimmten Ursprung veraltete Inhalte erhalten möchte.
Kein Browser unterstützt diese Direktive (siehe [Browser-Kompatibilität](#browser-kompatibilität)).

## Anwendungsfälle

### Speicherung verhindern

Wenn eine Antwort nicht in Caches gespeichert werden soll, verwenden Sie die Direktive `no-store`.

```http
Cache-Control: no-store
```

Beachten Sie, dass `no-cache` bedeutet: „Die Antwort darf gespeichert, aber erst nach einer Validierung wiederverwendet werden.“ Die Direktive verhindert also nicht das Speichern einer Antwort.

```http example-bad
Cache-Control: no-cache
```

Wenn Direktiven einander widersprechen, sollte theoretisch die restriktivste Direktive gelten. Das folgende Beispiel ist daher im Grunde sinnlos, weil `private`, `no-cache`, `max-age=0` und `must-revalidate` im Widerspruch zu `no-store` stehen.

```http example-bad
# conflicted
Cache-Control: private, no-cache, no-store, max-age=0, must-revalidate

# equivalent to
Cache-Control: no-store
```

### Statische Ressourcen mit Cache Busting cachen

Wenn Sie statische Ressourcen mit Versions- oder Hash-Mechanismen erstellen, können Sie das Caching gut steuern, indem Sie eine Versionsnummer oder einen Hash zum Dateinamen oder zum Query-String hinzufügen.

Zum Beispiel:

```html
<!-- index.html -->
<script src="/assets/react.min.js"></script>
<img src="/assets/hero.png" width="900" height="400" />
```

Die Version der React-Bibliothek ändert sich, wenn Sie die Bibliothek aktualisieren. Auch `hero.png` ändert sich, wenn Sie das Bild bearbeiten. Deshalb ist es schwierig, diese Ressourcen mit `max-age` im Cache zu speichern.

In einem solchen Fall können Sie eine bestimmte, nummerierte Version der Bibliothek verwenden und den Hash des Bildes in dessen URL aufnehmen.

```html
<!-- index.html -->
<script src="/assets/react.0.0.0min.js"></script>
<img src="/assets/hero.png?hash=deadbeef" width="900" height="400" />
```

Sie können einen langen `max-age`-Wert und `immutable` hinzufügen, da sich der Inhalt nie ändern wird.

```http
# /assets/*
Cache-Control: max-age=31536000, immutable
```

Wenn Sie die Bibliothek aktualisieren oder das Bild bearbeiten, sollte der neue Inhalt eine neue URL erhalten. Bereits gespeicherte Cache-Einträge werden dann nicht wiederverwendet. Dieses Muster heißt „Cache Busting“.

Verwenden Sie `no-cache`, um sicherzustellen, dass die HTML-Antwort selbst nicht ohne Revalidierung aus dem Cache bereitgestellt wird. `no-cache` kann eine Revalidierung auslösen, sodass der Client die neue Version der HTML-Antwort und der statischen Ressourcen erhält.

```http
# /index.html
Cache-Control: no-cache
```

Hinweis: Wenn `index.html` durch Basic Authentication oder Digest Authentication geschützt ist, werden Dateien unter `/assets` nicht im gemeinsam genutzten Cache gespeichert. Sollen Dateien unter `/assets/` dort gespeichert werden, benötigen Sie zusätzlich `public`, `s-maxage` oder `must-revalidate`.

### Immer aktuelle Inhalte

Bei dynamisch erzeugten Inhalten oder statischen Inhalten, die häufig aktualisiert werden, sollen Benutzer stets die neueste Version erhalten.

Wenn Sie keinen `Cache-Control`-Header hinzufügen, weil die Antwort nicht gecacht werden soll, kann das zu einem unerwarteten Ergebnis führen. Caches dürfen sie heuristisch speichern. Wenn Sie Anforderungen an das Caching haben, sollten Sie diese daher stets ausdrücklich im `Cache-Control`-Header angeben.

Wenn Sie der Antwort `no-cache` hinzufügen, wird sie beim Server revalidiert. So können Sie jedes Mal eine [aktuelle](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) Antwort bereitstellen. Hat der Client bereits die neueste Version, können Sie stattdessen mit `304 Not Modified` antworten.

```http
Cache-Control: no-cache
```

Die meisten HTTP/1.0-Caches unterstützen die Direktive `no-cache` nicht. Daher wurde früher `max-age=0` als Ausweichlösung verwendet. `max-age=0` allein kann jedoch dazu führen, dass eine [veraltete Antwort](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) wiederverwendet wird, wenn Caches keine Verbindung zum Ursprungsserver haben. `must-revalidate` verhindert das. Deshalb entspricht das folgende Beispiel `no-cache`.

```http
Cache-Control: max-age=0, must-revalidate
```

Heute können Sie stattdessen einfach `no-cache` verwenden.

### Einen bereits gespeicherten Cache leeren

Es gibt keine Cache-Direktiven, mit denen sich bereits gespeicherte Antworten aus Caches auf _zwischengeschalteten_ Servern entfernen lassen.

Stellen Sie sich vor, Clients oder Caches speichern für einen Pfad eine [aktuelle](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) Antwort, sodass keine Anfrage mehr an den Server gesendet wird. Der Server kann für diesen Pfad dann nichts unternehmen.

Mit [`Clear-Site-Data: cache`](/de/docs/Web/HTTP/Reference/Headers/Clear-Site-Data#cache) können Sie alle im Browser-Cache gespeicherten Antworten einer Website löschen. Verwenden Sie dies daher mit Bedacht.
Gemeinsam genutzte oder zwischengeschaltete Caches sind davon nicht betroffen.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [HTTP-Caching](/de/docs/Web/HTTP/Guides/Caching)
- [Caching-Tutorial für Webautoren und Webmaster](https://mnot.net/cache_docs/)
- [Bewährte Caching-Verfahren und Fallstricke bei max-age](https://jakearchibald.com/2016/caching-best-practices/)
- [Cache-Control einfach erklärt](https://csswizardry.com/2019/03/cache-control-for-civilians/)
- [RFC 9111 – HTTP-Caching](https://httpwg.org/specs/rfc9111.html)
- [RFC 5861 – HTTP-Cache-Control-Erweiterungen für veraltete Inhalte](https://httpwg.org/specs/rfc5861.html)
- [RFC 8246 – Unveränderliche HTTP-Antworten](https://httpwg.org/specs/rfc8246.html)
