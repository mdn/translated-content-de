---
title: cookies
slug: Mozilla/Add-ons/WebExtensions/API/cookies
l10n:
  sourceCommit: 5d263f16ed54b120ac8cbf4dadcc758e1ed19472
---

Ermöglicht Erweiterungen, Cookies abzurufen, zu setzen und zu entfernen sowie über Änderungen an ihnen benachrichtigt zu werden.

## Berechtigungen

Damit eine Erweiterung diese API verwenden kann, muss sie in ihrer Datei [manifest.json](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json) die [API-Berechtigung](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions#api_permissions) `"cookies"` sowie [Host-Berechtigungen](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions#host_permissions) für alle Websites angeben, auf deren Cookies sie zugreifen möchte. Die Erweiterung kann alle Cookies abrufen, setzen oder entfernen, die von einer URL gelesen, geschrieben oder gelöscht werden können, die den Host-Berechtigungen entspricht. Zum Beispiel:

- `http://*.example.com/`
  - : Eine Erweiterung mit dieser Host-Berechtigung kann:
    - Ein nicht sicheres Cookie für `www.example.com` mit einem beliebigen Pfad lesen.
    - Ein sicheres oder nicht sicheres Cookie für `www.example.com` mit einem beliebigen Pfad schreiben.

    Sie kann _nicht_:
    - Ein sicheres Cookie für `www.example.com` lesen.

- `http://www.example.com/`
  - : Eine Erweiterung mit dieser Host-Berechtigung kann:
    - Ein nicht sicheres Cookie für `www.example.com` mit einem beliebigen Pfad lesen.
    - Ein nicht sicheres Cookie für `.example.com` mit einem beliebigen Pfad lesen.
    - Ein sicheres oder nicht sicheres Cookie für `www.example.com` mit einem beliebigen Pfad schreiben.
    - Ein sicheres oder nicht sicheres Cookie für `.example.com` mit einem beliebigen Pfad schreiben.

    Sie kann _nicht_:
    - Ein Cookie für `foo.example.com` lesen oder schreiben.
    - Ein Cookie für `foo.www.example.com` lesen oder schreiben.

- `*://*.example.com/`
  - : Eine Erweiterung mit dieser Host-Berechtigung kann:
    - Ein sicheres oder nicht sicheres Cookie für `www.example.com` mit einem beliebigen Pfad lesen oder schreiben.

## Tracking-Schutz

Tracker verwenden Cookies von Drittanbietern, also Cookies, die von einer anderen Website als der gerade besuchten gesetzt werden, um festzustellen, welche Websites Sie besuchen. Zum Beispiel:

1. Sie besuchen `a-shopping-site.com`, das `ad-tracker.com` nutzt, um Werbung im Web auszuliefern. `ad-tracker.com` setzt ein Cookie, das der Domain `ad-tracker.com` zugeordnet ist. Während Sie sich auf `a-shopping-site.com` befinden, erhält `ad-tracker.com` Informationen über die Produkte, die Sie sich ansehen.
2. Anschließend besuchen Sie `a-news-site.com`, das ebenfalls `ad-tracker.com` nutzt, um Werbung auszuliefern. `ad-tracker.com` liest sein Cookie und verwendet die auf `a-shopping-site.com` gesammelten Informationen, um zu entscheiden, welche Werbung Ihnen angezeigt wird.

Firefox bietet zwei Funktionen, um Tracking zu verhindern: [dynamische Partitionierung](#speicherpartitionierung) und [First-Party-Isolation](#first-party-isolation). Diese Funktionen trennen Cookies voneinander, sodass Tracker keine Verbindung zwischen besuchten Websites herstellen können. Im vorangehenden Beispiel kann `ad-tracker.com` das auf `a-news-site.com` erstellte Cookie daher nicht sehen, wenn Sie `a-shopping-site.com` besuchen.

Seit Firefox 103 wird standardmäßig die dynamische Partitionierung verwendet. Wenn jedoch der Benutzer oder eine Erweiterung die First-Party-Isolation aktiviert, hat diese Vorrang vor der dynamischen Partitionierung.

> [!NOTE]
> Wenn beim privaten Surfen die dynamische Partitionierung verwendet wird, werden Cookies beim normalen Surfen möglicherweise nicht partitioniert. Weitere Informationen finden Sie unter [Status der Partitionierung in Firefox](/de/docs/Web/Privacy/Guides/State_Partitioning#status_of_partitioning_in_firefox).

### Speicherpartitionierung

Bei der [dynamischen Partitionierung](/de/docs/Web/Privacy/Guides/State_Partitioning#dynamic_partitioning) partitioniert Firefox den Speicher, auf den JavaScript-APIs zugreifen können, nach der jeweils übergeordneten Website. Zugleich ermöglicht Firefox, wo es für gängige Anwendungsfälle erforderlich ist, einen geeigneten Zugriff auf nicht partitionierten Speicher. Diese Funktion wird schrittweise eingeführt. Einzelheiten zur Implementierung finden Sie unter [Status der Partitionierung in Firefox](/de/docs/Web/Privacy/Guides/State_Partitioning#status_of_partitioning_in_firefox).

Speicherpartitionen werden anhand der URL der übergeordneten {{Glossary("Site", "Website")}} einschließlich ihres Schemas identifiziert. Wenn die dynamische Partitionierung aktiv ist, ist dieser Schlüsselwert über die Eigenschaft `partitionKey.topLevelSite` der cookies-API verfügbar, zum Beispiel `partitionKey: {topLevelSite: "http://site"}`.

Im Allgemeinen verwenden Dokumente auf der obersten Ebene nicht partitionierten Speicher, während iframes von Drittanbietern partitionierten Speicher verwenden. Wenn kein Partitionsschlüssel ermittelt werden kann, wird standardmäßig nicht partitionierter Speicher verwendet. Beispielsweise können alle HTTP(S)-Websites als Partitionsschlüssel verwendet werden, `moz-extension:-`-URLs hingegen nicht. Daher verwenden iframes in Erweiterungsdokumenten von Firefox keinen partitionierten Speicher.

Standardmäßig arbeiten {{WebExtAPIRef("cookies.get()")}}, {{WebExtAPIRef("cookies.getAll()")}}, {{WebExtAPIRef("cookies.set()")}} und {{WebExtAPIRef("cookies.remove()")}} mit Cookies im nicht partitionierten Speicher. Um mit diesen APIs auf Cookies im partitionierten Speicher zuzugreifen, muss `topLevelSite` in `partitionKey` gesetzt werden. Eine Ausnahme bildet `getAll`: Wenn `partitionKey` ohne `topLevelSite` gesetzt wird, gibt es Cookies aus partitioniertem und nicht partitioniertem Speicher zurück. {{WebExtAPIRef("cookies.onChanged")}} wird für jedes Cookie ausgelöst, auf das die Erweiterung zugreifen kann, einschließlich Cookies im partitionierten Speicher. Damit das richtige Cookie geändert wird, sollten Erweiterungen die Eigenschaft `cookie.partitionKey` aus dem Ereignis auslesen und ihren Wert an {{WebExtAPIRef("cookies.set()")}} und {{WebExtAPIRef("cookies.remove()")}} übergeben.

### First-Party-Isolation

Wenn die First-Party-Isolation aktiviert ist, werden Cookies anhand der Domain der ursprünglich vom Benutzer besuchten Seite unterschieden (im Wesentlichen der Domain, die dem Benutzer in der Adressleiste angezeigt wird und auch als „First-Party-Domain“ bezeichnet wird).

Benutzer können die First-Party-Isolation durch Anpassung der Browserkonfiguration aktivieren. Erweiterungen können sie über die Einstellung {{WebExtAPIRef("privacy.websites","firstPartyIsolate")}} in der API {{WebExtAPIRef("privacy")}} festlegen. Beachten Sie, dass die First-Party-Isolation im [Tor Browser](https://www.torproject.org/) standardmäßig aktiviert ist.

Die `cookies`-API stellt die First-Party-Domain über das Attribut `firstPartyDomain` dar. Bei allen Cookies, die bei aktivierter First-Party-Isolation gesetzt werden, enthält dieses Attribut die Domain der ursprünglich besuchten Seite. Im vorangehenden Beispiel ist das für das eine Cookie `a-shopping-site.com` und für das andere `a-news-site.com`. Wenn die First-Party-Isolation deaktiviert ist, ist diese Eigenschaft bei allen von Websites gesetzten Cookies eine leere Zeichenfolge.

Die APIs {{WebExtAPIRef("cookies.get()")}}, {{WebExtAPIRef("cookies.getAll()")}}, {{WebExtAPIRef("cookies.set()")}} und {{WebExtAPIRef("cookies.remove()")}} akzeptieren alle die Option `firstPartyDomain`.

Wenn die First-Party-Isolation aktiviert ist, müssen Sie diese Option angeben. Andernfalls schlägt der API-Aufruf fehl und gibt ein abgelehntes Promise zurück. Für `get()`, `set()` und `remove()` müssen Sie einen Zeichenfolgenwert übergeben. Bei `getAll()` können Sie hier auch `null` übergeben. Dadurch werden alle Cookies abgerufen, unabhängig davon, ob sie einen nicht leeren Wert für `firstPartyDomain` haben.

Wenn die First-Party-Isolation deaktiviert ist, ist der Parameter `firstPartyDomain` optional und hat standardmäßig den Wert einer leeren Zeichenfolge. Mit einer nicht leeren Zeichenfolge können Sie Cookies mit First-Party-Isolation abrufen oder ändern. Ebenso gibt `getAll()` alle Cookies zurück, wenn `null` als `firstPartyDomain` übergeben wird.

## Typen

- {{WebExtAPIRef("cookies.Cookie")}}
  - : Stellt Informationen über ein HTTP-Cookie dar.
- {{WebExtAPIRef("cookies.CookieStore")}}
  - : Stellt einen Cookie-Speicher im Browser dar.
- {{WebExtAPIRef("cookies.OnChangedCause")}}
  - : Gibt den Grund für die Änderung eines Cookies an.
- {{WebExtAPIRef("cookies.SameSiteStatus")}}
  - : Stellt den Same-Site-Status des Cookies dar.

## Methoden

- {{WebExtAPIRef("cookies.get()")}}
  - : Ruft Informationen über ein einzelnes Cookie ab.
- {{WebExtAPIRef("cookies.getAll()")}}
  - : Ruft alle Cookies ab, die einem bestimmten Satz von Filtern entsprechen.
- {{WebExtAPIRef("cookies.set()")}}
  - : Setzt ein Cookie mit den angegebenen Cookie-Daten; dabei können vorhandene gleichwertige Cookies überschrieben werden.
- {{WebExtAPIRef("cookies.remove()")}}
  - : Löscht ein Cookie anhand seines Namens.
- {{WebExtAPIRef("cookies.getAllCookieStores()")}}
  - : Listet alle vorhandenen Cookie-Speicher auf.

## Ereignishandler

- {{WebExtAPIRef("cookies.onChanged")}}
  - : Wird ausgelöst, wenn ein Cookie gesetzt oder entfernt wird.

{{WebExtExamples("h2")}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf der API [`chrome.cookies`](https://developer.chrome.com/docs/extensions/reference/api/cookies) von Chromium. Diese Dokumentation wurde aus [`cookies.json`](https://chromium.googlesource.com/chromium/src/+/main/extensions/common/api/cookies.json) im Chromium-Code abgeleitet.

<!--
// Copyright 2015 The Chromium Authors. All rights reserved.
//
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are
// met:
//
//    * Redistributions of source code must retain the above copyright
// notice, this list of conditions and the following disclaimer.
//    * Redistributions in binary form must reproduce the above
// copyright notice, this list of conditions and the following disclaimer
// in the documentation and/or other materials provided with the
// distribution.
//    * Neither the name of Google Inc. nor the names of its
// contributors may be used to endorse or promote products derived from
// this software without specific prior written permission.
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
// "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
// LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
// A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
// OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
// LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
// DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
// THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
// (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
// OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
-->
