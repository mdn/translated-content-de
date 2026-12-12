---
title: Cache-Control header
short-title: Cache-Control
slug: Web/HTTP/Reference/Headers/Cache-Control
l10n:
  sourceCommit: 4c2dd661f375a02207fb78c49b876193224b400b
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
        {{Glossary("CORS-safelisted_response_header", "CORS-safelisted Antwort-Header")}}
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

- Cache-Direktiven unterscheiden nicht zwischen Groß- und Kleinschreibung. Kleinschreibung wird jedoch empfohlen, da einige Implementierungen Direktiven in Großbuchstaben nicht erkennen.
- Mehrere Direktiven sind zulässig und müssen durch Kommas getrennt werden (z. B. `Cache-control: max-age=180, public`).
- Einige Direktiven haben ein optionales Argument. Wird ein Argument angegeben, wird es durch ein Gleichheitszeichen (`=`) vom Namen der Direktive getrennt. In der Regel sind die Argumente Ganzzahlen und stehen daher nicht in Anführungszeichen (z. B. `Cache-control: max-age=12`).

### Cache-Direktiven

Die folgende Tabelle führt die standardmäßigen `Cache-Control`-Direktiven auf:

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

Hinweis: Ob die Direktiven unterstützt werden, können Sie der [Kompatibilitätstabelle](#browser-kompatibilität) entnehmen. User Agents sollten Direktiven ignorieren, die sie nicht erkennen.

## Begriffe

Dieser Abschnitt definiert die in diesem Dokument verwendeten Begriffe. Einige davon stammen aus der Spezifikation.

- (HTTP-)Cache
  - : Implementierung, die Anfragen und Antworten aufbewahrt, um Antworten für spätere Anfragen wiederzuverwenden. Dabei kann es sich um einen gemeinsam genutzten oder einen privaten Cache handeln.
- Gemeinsam genutzter Cache
  - : Cache zwischen dem Ursprungsserver und den Clients (z. B. Proxy oder CDN). Er speichert eine Antwort und verwendet sie für mehrere Benutzer wieder. Deshalb sollten Entwickler vermeiden, personalisierte Inhalte in einem gemeinsam genutzten Cache speichern zu lassen.
- Privater Cache
  - : Cache auf dem Client. Er wird auch _lokaler Cache_ oder _Browser-Cache_ genannt. Er kann personalisierte Inhalte für einen einzelnen Benutzer speichern und wiederverwenden.
- Antwort speichern
  - : Eine Antwort in Caches speichern, wenn sie cachefähig ist. Die gespeicherte Antwort wird jedoch nicht immer unverändert wiederverwendet. (Üblicherweise bedeutet „cachen“, eine Antwort zu speichern.)
- Antwort wiederverwenden
  - : Gespeicherte Antworten für spätere Anfragen wiederverwenden.
- Antwort revalidieren
  - : Den Ursprungsserver fragen, ob die gespeicherte Antwort noch [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist. Die Revalidierung erfolgt in der Regel über eine bedingte Anfrage.
- Frische Antwort
  - : Eine Antwort, die [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist. In der Regel bedeutet dies, dass sie abhängig von den Anfrage-Direktiven für spätere Anfragen wiederverwendet werden kann.
- Veraltete Antwort
  - : Eine [veraltete Antwort](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age). In der Regel kann sie nicht unverändert wiederverwendet werden. Caches müssen veraltete Antworten nicht sofort entfernen, da eine Revalidierung ergeben kann, dass die Antwort wieder [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist.
- Alter
  - : Die Zeit, die seit der Erstellung einer Antwort vergangen ist. Sie ist ein Kriterium dafür, ob eine Antwort [frisch oder veraltet](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist.

## Direktiven

Dieser Abschnitt führt die Direktiven auf, die das Caching beeinflussen – sowohl Antwort- als auch Anfrage-Direktiven.

### Antwort-Direktiven

#### `max-age`

Die Antwort-Direktive `max-age=N` gibt an, dass die Antwort bis _N_ Sekunden nach ihrer Erstellung [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) bleibt.

```http
Cache-Control: max-age=604800
```

Sie gibt an, dass Caches diese Antwort speichern und für spätere Anfragen wiederverwenden können, solange sie [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist.

Beachten Sie, dass `max-age` nicht die seit dem Empfang der Antwort vergangene Zeit angibt, sondern die seit ihrer Erstellung auf dem Ursprungsserver vergangene Zeit.
Wenn andere Caches auf dem Netzwerkweg der Antwort sie beispielsweise 100 Sekunden lang speichern (angegeben durch das Antwort-Header-Feld `Age`), zieht der Browser-Cache 100 Sekunden von ihrer [Frische-Lebensdauer](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ab.

Ist der Wert von `max-age` negativ (z. B. `-1`) oder keine Ganzzahl (z. B. `3599.99`), ist das Caching-Verhalten nicht festgelegt. Caches wird empfohlen, den Wert wie `0` zu behandeln (siehe den Abschnitt [Calculating Freshness Lifetime](https://httpwg.org/specs/rfc9111.html#calculating.freshness.lifetime) der HTTP-Spezifikation).

```http
Cache-Control: max-age=604800
Age: 100
```

#### `s-maxage`

Die Antwort-Direktive `s-maxage` gibt an, wie lange die Antwort in einem gemeinsam genutzten Cache [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) bleibt.
Private Caches ignorieren `s-maxage`. Für gemeinsam genutzte Caches hat die Direktive Vorrang vor einem vorhandenen Wert der Direktive `max-age` oder des Headers `Expires`.

```http
Cache-Control: s-maxage=604800
```

#### `no-cache`

Die Antwort-Direktive `no-cache` gibt an, dass die Antwort in Caches gespeichert werden darf, aber vor jeder Wiederverwendung beim Ursprungsserver validiert werden muss – selbst wenn der Cache keine Verbindung zum Ursprungsserver hat.

```http
Cache-Control: no-cache
```

Wenn Caches bei jeder Wiederverwendung gespeicherter Inhalte prüfen sollen, ob die Inhalte aktualisiert wurden, verwenden Sie `no-cache`. Die Direktive verpflichtet Caches dazu, jede Anfrage beim Ursprungsserver zu revalidieren.

Beachten Sie, dass `no-cache` nicht „nicht cachen“ bedeutet. `no-cache` erlaubt Caches, eine Antwort zu speichern, verlangt aber vor ihrer Wiederverwendung eine Revalidierung. Wenn Sie verhindern möchten, dass die Antwort überhaupt gespeichert wird, verwenden Sie `no-store`.

> [!NOTE]
> Die Direktive `no-cache` garantiert keine Revalidierung bei der Navigation im Browserverlauf, etwa über die Schaltfläche <kbd>Zurück</kbd>.
> Wenn der Back/Forward Cache ({{Glossary("bfcache", "bfcache")}}) verwendet wird, stellt der Browser einen Schnappschuss der Seite wieder her, ohne sie zu revalidieren.
> Auch ohne bfcache kann der Browser die gespeicherte Antwort unter Umständen ohne Revalidierung ausliefern.
> Dies ist [laut Spezifikation zulässig](https://httpwg.org/specs/rfc7234.html#history.lists), da die Navigation im Browserverlauf üblicherweise als Wiederherstellung eines Schnappschusses einer früheren Sitzung behandelt wird und nicht als neue Anfrage für eine zuvor besuchte Seite.

#### `must-revalidate`

Die Antwort-Direktive `must-revalidate` gibt an, dass die Antwort in Caches gespeichert und wiederverwendet werden darf, solange sie [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist. Sobald sie [veraltet](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist, muss sie vor der Wiederverwendung beim Ursprungsserver validiert werden.

Üblicherweise wird `must-revalidate` zusammen mit `max-age` verwendet.

```http
Cache-Control: max-age=604800, must-revalidate
```

HTTP erlaubt Caches, [veraltete Antworten](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) wiederzuverwenden, wenn sie keine Verbindung zum Ursprungsserver haben. `must-revalidate` verhindert dies: Entweder wird die gespeicherte Antwort beim Ursprungsserver revalidiert oder eine Antwort mit dem Status 504 (Gateway Timeout) erzeugt.

> [!NOTE]
> Die Direktive `must-revalidate` garantiert keine Revalidierung bei der Navigation im Browserverlauf, etwa über die Schaltfläche <kbd>Zurück</kbd>.
> Wenn der Back/Forward Cache ({{Glossary("bfcache", "bfcache")}}) verwendet wird, stellt der Browser einen Schnappschuss der Seite wieder her, ohne sie zu revalidieren.
> Auch ohne bfcache kann der Browser die gespeicherte Antwort unter Umständen ohne Revalidierung ausliefern.
> Dies ist [laut Spezifikation zulässig](https://httpwg.org/specs/rfc7234.html#history.lists), da die Navigation im Browserverlauf üblicherweise als Wiederherstellung eines Schnappschusses einer früheren Sitzung behandelt wird und nicht als neue Anfrage für eine zuvor besuchte Seite.

#### `proxy-revalidate`

Die Antwort-Direktive `proxy-revalidate` entspricht `must-revalidate`, gilt aber ausschließlich für gemeinsam genutzte Caches.

#### `no-store`

Die Antwort-Direktive `no-store` gibt an, dass kein Cache – weder ein privater noch ein gemeinsam genutzter – diese Antwort speichern soll.

```http
Cache-Control: no-store
```

#### `private`

Die Antwort-Direktive `private` gibt an, dass die Antwort nur in einem privaten Cache gespeichert werden darf (z. B. in einem lokalen Browser-Cache).

```http
Cache-Control: private
```

Fügen Sie `private` bei personalisierten Inhalten hinzu, insbesondere bei Antworten nach einer Anmeldung und bei Sitzungen, die über Cookies verwaltet werden.

Wenn Sie `private` bei einer Antwort mit personalisierten Inhalten vergessen, kann die Antwort in einem gemeinsam genutzten Cache gespeichert und für mehrere Benutzer wiederverwendet werden. Dadurch können persönliche Informationen offengelegt werden.

Setzen Sie `private` auch bei Antworten, die eine [Nonce für eine Content Security Policy (CSP)](/de/docs/Web/HTTP/Guides/CSP#nonces) enthalten. Gemeinsam genutzte Caches vermeiden das Speichern von Antworten mit Nonces nicht automatisch. Ohne `private` kann daher dieselbe Nonce an mehrere Benutzer ausgeliefert werden, was den Schutz vor XSS schwächt.

#### `public`

Die Antwort-Direktive `public` gibt an, dass die Antwort in einem gemeinsam genutzten Cache gespeichert werden darf. Antworten auf Anfragen mit einem `Authorization`-Header-Feld dürfen normalerweise nicht in einem gemeinsam genutzten Cache gespeichert werden. Mit `public` dürfen solche Antworten dort gespeichert werden.

```http
Cache-Control: public
```

Wenn Seiten durch Basic Auth oder Digest Auth geschützt sind, sendet der Browser Anfragen im Allgemeinen mit dem Header `Authorization`. Das bedeutet, dass der Zugriff auf die Antwort auf berechtigte Benutzer mit einem Konto beschränkt ist. Sie kann daher grundsätzlich nicht in einem gemeinsam genutzten Cache gespeichert werden, selbst wenn sie `max-age` enthält.

Mit `public` können Sie diese Einschränkung aufheben.

```http
Cache-Control: public, max-age=604800
```

Beachten Sie, dass auch `s-maxage` oder `must-revalidate` diese Einschränkung aufheben.

Wenn eine Anfrage keinen `Authorization`-Header enthält oder Sie in der Antwort bereits `s-maxage` oder `must-revalidate` verwenden, benötigen Sie `public` nicht.

#### `must-understand`

Die Antwort-Direktive `must-understand` gibt an, dass ein Cache die Antwort nur speichern soll, wenn er die vom Statuscode abhängigen Anforderungen an das Caching versteht.

Für ein Fallback-Verhalten sollte `must-understand` mit `no-store` kombiniert werden.

```http
Cache-Control: must-understand, no-store
```

Unterstützt ein Cache `must-understand` nicht, ignoriert er die Direktive. Ist auch `no-store` vorhanden, wird die Antwort nicht gespeichert.

Unterstützt ein Cache `must-understand`, speichert er die Antwort unter Berücksichtigung der Anforderungen, die sich aus ihrem Statuscode ergeben.

#### `no-transform`

Manche zwischengeschalteten Systeme verändern Inhalte aus verschiedenen Gründen. Beispielsweise konvertieren einige Bilder, um die Übertragungsgröße zu verringern. In manchen Fällen ist dies für den Inhaltsanbieter unerwünscht.

`no-transform` gibt an, dass kein zwischengeschaltetes System den Inhalt der Antwort verändern soll – unabhängig davon, ob es einen Cache implementiert.

#### `immutable`

Die Antwort-Direktive `immutable` gibt an, dass die Antwort nicht aktualisiert wird, solange sie [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist.

```http
Cache-Control: public, max-age=604800, immutable
```

Eine bewährte Vorgehensweise für statische Ressourcen ist, Versionsnummern oder Hashes in ihre URLs aufzunehmen und die Ressourcen selbst nie zu verändern. Stattdessen werden sie bei Bedarf durch _neue_ Versionen mit neuen Versionsnummern oder Hashes ersetzt, sodass sich auch ihre URLs unterscheiden. Dieses Verfahren heißt **Cache Busting**.

```html
<script src="https://example.com/react.0.0.0.js"></script>
```

Wenn ein Benutzer die Seite im Browser neu lädt, sendet der Browser bedingte Anfragen zur Validierung an den Ursprungsserver. Bei solchen statischen Ressourcen ist eine Revalidierung jedoch selbst beim Neuladen unnötig, da sie nie verändert werden.
`immutable` teilt einem Cache mit, dass die Antwort unveränderlich ist, solange sie [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist, und vermeidet so unnötige bedingte Anfragen an den Server.

Wenn Sie für Ressourcen Cache Busting verwenden und einen langen `max-age`-Zeitraum festlegen, können Sie zusätzlich `immutable` angeben, um Revalidierungen zu vermeiden.

#### `stale-while-revalidate`

Die Antwort-Direktive `stale-while-revalidate` gibt an, dass der Cache eine veraltete Antwort wiederverwenden darf, während er sie im Hintergrund revalidiert.

```http
Cache-Control: max-age=604800, stale-while-revalidate=86400
```

Im obigen Beispiel ist die Antwort sieben Tage (604800 Sekunden) lang [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age).
Nach sieben Tagen ist sie [veraltet](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age). Der Cache darf sie jedoch für Anfragen innerhalb des folgenden Tages (86400 Sekunden) wiederverwenden, sofern er die Antwort im Hintergrund revalidiert.

Durch die Revalidierung ist die Antwort im Cache wieder [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age). Für Clients wirkt es daher, als wäre sie während des gesamten Zeitraums [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) gewesen. Die durch die Revalidierung entstehende Verzögerung bleibt ihnen praktisch verborgen.

Wenn während dieses Zeitraums keine Anfrage erfolgt, bleibt die Antwort im Cache [veraltet](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age), und bei der nächsten Anfrage findet eine normale Revalidierung statt.

#### `stale-if-error`

Die Antwort-Direktive `stale-if-error` gibt an, dass der Cache eine [veraltete Antwort](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) wiederverwenden darf, wenn ein vorgelagerter Server einen Fehler erzeugt oder lokal ein Fehler auftritt. Als Fehler gilt hier jede Antwort mit dem Statuscode 500, 502, 503 oder 504.

```http
Cache-Control: max-age=604800, stale-if-error=86400
```

Im obigen Beispiel ist die Antwort sieben Tage (604800 Sekunden) lang [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age). Danach ist sie [veraltet](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age), darf bei einem Fehler aber noch einen weiteren Tag (86400 Sekunden) verwendet werden.

Nach Ablauf dieses Zeitraums erhält der Client die jeweils erzeugte Fehlerantwort.

### Anfrage-Direktiven

#### `no-cache`

Die Anfrage-Direktive `no-cache` fordert Caches auf, die Antwort vor der Wiederverwendung beim Ursprungsserver zu validieren.

```http
Cache-Control: no-cache
```

Mit `no-cache` können Clients die aktuellste Antwort anfordern, auch wenn sich bereits eine [frische](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) Antwort im Cache befindet.

Browser fügen Anfragen üblicherweise `no-cache` hinzu, wenn Benutzer eine Seite **erzwungen neu laden**.

#### `no-store`

Mit der Anfrage-Direktive `no-store` kann ein Client Caches auffordern, weder die Anfrage noch die zugehörige Antwort zu speichern – selbst wenn die Antwort des Ursprungsservers gespeichert werden dürfte.

```http
Cache-Control: no-store
```

#### `max-age`

Die Anfrage-Direktive `max-age=N` gibt an, dass der Client eine gespeicherte Antwort akzeptiert, die innerhalb der letzten _N_ Sekunden auf dem Ursprungsserver erstellt wurde. _N_ kann jede nicht negative Ganzzahl sein, einschließlich `0`.

```http
Cache-Control: max-age=10800
```

Wurde die Antwort mit `Cache-Control: max-age=10800` im obigen Fall vor mehr als drei Stunden erstellt (berechnet anhand von `max-age` und dem Header `Age`), könnte der Cache sie nicht wiederverwenden.

Viele Browser verwenden diese Direktive beim **Neuladen**, wie nachfolgend erläutert.

```http
Cache-Control: max-age=0
```

`max-age=0` ist ein Ersatz für `no-cache`, da viele alte Cache-Implementierungen (HTTP/1.0) `no-cache` nicht unterstützen. Aus Gründen der Abwärtskompatibilität verwenden Browser beim „Neuladen“ auch heute noch `max-age=0`. Für ein „erzwungenes Neuladen“ verwenden sie alternativ `no-cache`.

Ist der Wert von `max-age` negativ (z. B. `-1`) oder keine Ganzzahl (z. B. `3599.99`), ist das Caching-Verhalten nicht festgelegt. Caches wird empfohlen, den Wert wie `0` zu behandeln.

> [!NOTE]
> Die Direktive `max-age` garantiert keine Revalidierung bei der Navigation im Browserverlauf, etwa über die Schaltfläche <kbd>Zurück</kbd>.
> Wenn der Back/Forward Cache ({{Glossary("bfcache", "bfcache")}}) verwendet wird, stellt der Browser einen Schnappschuss der Seite wieder her, ohne sie zu revalidieren.
> Auch ohne bfcache kann der Browser die gespeicherte Antwort unter Umständen ohne Revalidierung ausliefern.
> Dies ist [laut Spezifikation zulässig](https://httpwg.org/specs/rfc7234.html#history.lists), da die Navigation im Browserverlauf üblicherweise als Wiederherstellung eines Schnappschusses einer früheren Sitzung behandelt wird und nicht als neue Anfrage für eine zuvor besuchte Seite.

#### `max-stale`

Die Anfrage-Direktive `max-stale=N` gibt an, dass der Client eine gespeicherte Antwort akzeptiert, die seit höchstens _N_ Sekunden [veraltet](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist.
Wird kein Wert für _N_ angegeben, akzeptiert der Client eine veraltete Antwort unabhängig von ihrem Alter.

```http
Cache-Control: max-stale=3600
```

Eine Anfrage mit dem obigen Header gibt beispielsweise an, dass der Browser eine gespeicherte Antwort akzeptiert, die innerhalb der letzten Stunde veraltet ist.

Clients können diesen Header verwenden, wenn der Ursprungsserver nicht erreichbar oder zu langsam ist und sie auch eine etwas ältere Antwort aus einem Cache akzeptieren können.

Beachten Sie, dass die gängigen Browser Anfragen mit `max-stale` nicht unterstützen.

#### `min-fresh`

Die Anfrage-Direktive `min-fresh=N` gibt an, dass der Client eine gespeicherte Antwort akzeptiert, die noch mindestens _N_ Sekunden [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) bleibt.

```http
Cache-Control: min-fresh=600
```

Wurde die Antwort mit `Cache-Control: max-age=3600` im obigen Fall vor 51 Minuten in Caches gespeichert, könnte der Cache sie nicht wiederverwenden.

Clients können diesen Header verwenden, wenn ein Benutzer verlangt, dass die Antwort nicht nur [frisch](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) ist, sondern auch für einen bestimmten Zeitraum nicht aktualisiert wird.

Beachten Sie, dass die gängigen Browser Anfragen mit `min-fresh` nicht unterstützen.

#### `no-transform`

Hat dieselbe Bedeutung wie `no-transform` in einer Antwort, gilt jedoch für eine Anfrage.

#### `only-if-cached`

Der Client gibt an, dass eine bereits gespeicherte Antwort zurückgegeben werden soll. Wenn ein Cache eine Antwort gespeichert hat, wird diese zurückgegeben, selbst wenn sie veraltet ist. Ist keine gespeicherte Antwort verfügbar, wird eine Antwort mit dem Status [504 Gateway Timeout](/de/docs/Web/HTTP/Reference/Status/504) zurückgegeben.

#### `stale-if-error`

Die Anfrage-Direktive `stale-if-error` gibt an, dass der Browser bei einem Fehler für einen bestimmten Ursprung auch veraltete Inhalte von einem zwischengeschalteten Server akzeptiert.
Dies wird von keinem Browser unterstützt (siehe [Browser-Kompatibilität](#browser-kompatibilität)).

## Anwendungsfälle

### Speichern verhindern

Wenn eine Antwort nicht in Caches gespeichert werden soll, verwenden Sie die Direktive `no-store`.

```http
Cache-Control: no-store
```

Beachten Sie, dass `no-cache` bedeutet: „Die Antwort darf gespeichert werden, aber vor einer Wiederverwendung muss sie validiert werden.“ Die Direktive verhindert also nicht das Speichern einer Antwort.

```http example-bad
Cache-Control: no-cache
```

Theoretisch sollte bei widersprüchlichen Direktiven die strengste Direktive gelten. Das folgende Beispiel ist daher im Wesentlichen bedeutungslos, da `private`, `no-cache`, `max-age=0` und `must-revalidate` mit `no-store` im Widerspruch stehen.

```http example-bad
# conflicted
Cache-Control: private, no-cache, no-store, max-age=0, must-revalidate

# equivalent to
Cache-Control: no-store
```

### Statische Ressourcen mit „Cache Busting“ cachen

Wenn Sie statische Ressourcen mithilfe von Versionsnummern oder Hashes erstellen, können Sie das Caching gut steuern, indem Sie die Versionsnummer oder den Hash zum Dateinamen oder Query-String hinzufügen.

Zum Beispiel:

```html
<!-- index.html -->
<script src="/assets/react.min.js"></script>
<img src="/assets/hero.png" width="900" height="400" />
```

Die Version der React-Bibliothek ändert sich, wenn Sie die Bibliothek aktualisieren. Auch `hero.png` ändert sich, wenn Sie das Bild bearbeiten. Daher ist es schwierig, diese Ressourcen mit `max-age` zu cachen.

In diesem Fall können Sie eine bestimmte, nummerierte Version der Bibliothek verwenden und den Hash des Bildes in dessen URL aufnehmen.

```html
<!-- index.html -->
<script src="/assets/react.0.0.0min.js"></script>
<img src="/assets/hero.png?hash=deadbeef" width="900" height="400" />
```

Sie können einen langen `max-age`-Zeitraum und `immutable` angeben, da sich die Inhalte unter diesen URLs nie ändern.

```http
# /assets/*
Cache-Control: max-age=31536000, immutable
```

Wenn Sie die Bibliothek aktualisieren oder das Bild bearbeiten, sollten die neuen Inhalte eine neue URL erhalten. Die vorhandenen Cache-Einträge werden dann nicht wiederverwendet. Dieses Verfahren heißt „Cache Busting“.

Verwenden Sie `no-cache`, damit die HTML-Antwort selbst vor der Wiederverwendung revalidiert wird. So kann der Client eine neue Version der HTML-Antwort und der statischen Ressourcen erhalten.

```http
# /index.html
Cache-Control: no-cache
```

Hinweis: Wenn `index.html` durch Basic Authentication oder Digest Authentication geschützt ist, werden Dateien unter `/assets` nicht im gemeinsam genutzten Cache gespeichert. Wenn sich Dateien unter `/assets/` für die Speicherung in einem gemeinsam genutzten Cache eignen, benötigen Sie zusätzlich `public`, `s-maxage` oder `must-revalidate`.

### Immer aktuelle Inhalte

Bei dynamisch erzeugten oder häufig aktualisierten statischen Inhalten möchten Sie sicherstellen, dass Benutzer stets die aktuellste Version erhalten.

Wenn Sie den Header `Cache-Control` weglassen, weil die Antwort nicht gecacht werden soll, kann dies unerwartete Folgen haben: Caches dürfen die Antwort anhand heuristischer Regeln speichern. Wenn Sie Anforderungen an das Caching haben, sollten Sie diese daher immer ausdrücklich im Header `Cache-Control` angeben.

Wenn Sie der Antwort `no-cache` hinzufügen, muss sie beim Server revalidiert werden. So können Sie jedes Mal eine [frische](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) Antwort ausliefern. Hat der Client bereits die aktuelle Version, können Sie stattdessen mit `304 Not Modified` antworten.

```http
Cache-Control: no-cache
```

Die meisten HTTP/1.0-Caches unterstützen die Direktive `no-cache` nicht. Deshalb wurde früher ersatzweise `max-age=0` verwendet. `max-age=0` allein kann jedoch dazu führen, dass eine [veraltete Antwort](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) wiederverwendet wird, wenn ein Cache keine Verbindung zum Ursprungsserver hat. `must-revalidate` verhindert dies. Deshalb ist das folgende Beispiel gleichbedeutend mit `no-cache`.

```http
Cache-Control: max-age=0, must-revalidate
```

Heute können Sie stattdessen einfach `no-cache` verwenden.

### Einen bereits gefüllten Cache leeren

Es gibt keine Cache-Direktiven, mit denen sich bereits gespeicherte Antworten aus Caches auf _zwischengeschalteten_ Servern entfernen lassen.

Stellen Sie sich vor, Clients oder Caches haben für einen Pfad eine [frische](/de/docs/Web/HTTP/Guides/Caching#fresh_and_stale_based_on_age) Antwort gespeichert und senden deshalb keine Anfrage an den Server. Der Server kann für diesen Pfad dann nichts bewirken.

Mit [`Clear-Site-Data: cache`](/de/docs/Web/HTTP/Reference/Headers/Clear-Site-Data#cache) können Sie alle im Browser-Cache gespeicherten Antworten für eine Website löschen. Verwenden Sie dies daher mit Bedacht.
Gemeinsam genutzte oder zwischengeschaltete Caches sind davon nicht betroffen.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [HTTP-Caching](/de/docs/Web/HTTP/Guides/Caching)
- [Caching-Tutorial für Webautoren und Webmaster](https://mnot.net/cache_docs/)
- [Bewährte Caching-Verfahren und Fallstricke bei max-age](https://jakearchibald.com/2016/caching-best-practices/)
- [Cache-Control verständlich erklärt](https://csswizardry.com/2019/03/cache-control-for-civilians/)
- [RFC 9111 – HTTP-Caching](https://httpwg.org/specs/rfc9111.html)
- [RFC 5861 – HTTP-Cache-Control-Erweiterungen für veraltete Inhalte](https://httpwg.org/specs/rfc5861.html)
- [RFC 8246 – Unveränderliche HTTP-Antworten](https://httpwg.org/specs/rfc8246.html)
