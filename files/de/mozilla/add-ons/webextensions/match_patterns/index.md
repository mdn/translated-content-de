---
title: Match-Patterns
slug: Mozilla/Add-ons/WebExtensions/Match_patterns
l10n:
  sourceCommit: e21e38d7e664b58b5ff6f050dc4f43e247d98d11
---

Match-Patterns dienen dazu, Gruppen von URLs anzugeben: Ein Match-Pattern stimmt mit einer bestimmten Menge von URLs überein. Sie werden an mehreren Stellen in WebExtensions-APIs verwendet, insbesondere um festzulegen, in welche Dokumente [Content-Skripte](/de/docs/Mozilla/Add-ons/WebExtensions/Content_scripts) geladen werden und für welche URLs [`webRequest`](/de/docs/Mozilla/Add-ons/WebExtensions/API/webRequest)-Listener registriert werden.

APIs, die Match-Patterns verwenden, akzeptieren normalerweise eine Liste solcher Patterns und führen die entsprechende Aktion aus, wenn die URL mit einem der Patterns übereinstimmt. Ein Beispiel ist der Schlüssel [`content_scripts`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_scripts) in manifest.json.

## Wo Match-Patterns verwendet werden

Match-Patterns werden an mehreren Stellen in manifest.json-Schlüsseln und JavaScript-APIs verwendet:

- Manifest-Schlüssel:
  - [`host_permissions`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/host_permissions) und [`optional_host_permissions`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/optional_host_permissions), um Zugriff auf Hosts anzufordern.
  - [`permissions`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions) und [`optional_permissions`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/optional_permissions), die neben benannten API-Berechtigungen auch Host-Berechtigungen enthalten können (Manifest V2).
    > [!NOTE]
    > Die Angabe von Match-Patterns in `optional_permissions` wird in Manifest V3 [unterstützt, ist aber veraltet](https://bugzil.la/1897580) – und zwar nur in Firefox.
  - Die Felder `matches` und `exclude_matches` von [`content_scripts`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_scripts)-Einträgen.
  - Das Feld `matches` von [`web_accessible_resources`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/web_accessible_resources#manifest_v3_syntax)-Einträgen (nur Manifest V3).
  - Die Felder `show_matches` und `hide_matches` von [`page_action`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/page_action).
  - Das Feld `matches` von [`externally_connectable`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/externally_connectable).
- JavaScript-APIs:
  - Die Eigenschaft `origins` des {{WebExtAPIRef("permissions.Permissions")}}-Objekts, das an {{WebExtAPIRef("permissions.request()")}} übergeben und von anderen {{WebExtAPIRef("permissions")}}-Methoden zurückgegeben wird.
  - Die Eigenschaften `matches` und `excludeMatches` des {{WebExtAPIRef("scripting.RegisteredContentScript")}}-Objekts, das an {{WebExtAPIRef("scripting.registerContentScripts()")}} und {{WebExtAPIRef("scripting.updateContentScripts()")}} übergeben und von {{WebExtAPIRef("scripting.getRegisteredContentScripts()")}} zurückgegeben wird.
  - Die Eigenschaften `matches` und `excludeMatches` des {{WebExtAPIRef("userScripts.RegisteredUserScript")}}-Objekts, das an {{WebExtAPIRef("userScripts.register()")}} und {{WebExtAPIRef("userScripts.update()")}} übergeben und von {{WebExtAPIRef("userScripts.getScripts()")}} zurückgegeben wird.
  - Die Eigenschaften `matches` und `excludeMatches`, die an {{WebExtAPIRef("contentScripts.register()")}} übergeben werden.
  - Die Eigenschaften `documentUrlPatterns` und `targetUrlPatterns`, die an {{WebExtAPIRef("menus.create()")}} und {{WebExtAPIRef("menus.update()")}} übergeben werden.
  - Die Eigenschaft `urls` des {{WebExtAPIRef("webRequest.RequestFilter")}}-Objekts, das zum Filtern von `webRequest`-Ereignissen verwendet und auch von {{WebExtAPIRef("proxy.onRequest")}} genutzt wird.
  - Die Eigenschaft `urls` des Filterobjekts, das an {{WebExtAPIRef("tabs.onUpdated")}} übergeben wird.
  - Die Eigenschaft `url` des Objekts, das an {{WebExtAPIRef("tabs.query()")}} übergeben wird.

> [!NOTE]
> Das Objekt [`events.UrlFilter`](/de/docs/Mozilla/Add-ons/WebExtensions/API/events/UrlFilter), das beispielsweise zum Filtern von `webNavigation`-Ereignissen verwendet wird, sieht ähnlich aus. Es verwendet jedoch einen anderen Mechanismus: Statt der Match-Pattern-Syntax gleicht es URL-Bestandteile mithilfe von Eigenschaften wie `hostContains` und `urlMatches` (einem regulären Ausdruck) ab.

## Aufbau eines Match-Patterns

> [!NOTE]
> Einige Browser unterstützen bestimmte Schemas nicht.
> Weitere Informationen finden Sie in der [Tabelle zur Browser-Kompatibilität](#browser-kompatibilität).

Alle Match-Patterns werden als Zeichenfolgen angegeben. Abgesehen vom speziellen Pattern [`<all_urls>`](#all_urls) bestehen sie aus drei Teilen: _Schema_, _Host_ und _Pfad_. Schema und Host werden durch `://` getrennt.

```plain
<scheme>://<host><path>
```

URLs, die nicht mit `<scheme>://` beginnen, werden mit Patterns der Form `<scheme>:<path>` abgeglichen. Beispielsweise stimmt `data:*` mit allen Daten-URLs überein, `data://*` hingegen nicht. Solche Patterns sind vor allem bei [APIs nützlich, die jedes Schema akzeptieren](#apis,_die_jedes_schema_akzeptieren).

### Schema

Die _Schema_-Komponente kann eine von zwei Formen annehmen:

<table class="fullwidth-table standard-table">
  <thead>
    <tr>
      <th scope="col">Form</th>
      <th scope="col">Übereinstimmungen</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>*</code></td>
      <td>
        In allen Browsern entspricht dies „http“ und „https“.<br>
        In Firefox entspricht es außerdem <a href="/de/docs/Web/API/WebSockets_API">„ws“ und „wss“</a>.
      </td>
    </tr>
    <tr>
      <td>
        Eines von <code>http</code>, <code>https</code>, <code>ws</code>,
   <code>wss</code>, <code>ftp</code> oder <code>file</code>.
      </td>
      <td>Nur das angegebene Schema, wobei gilt:
        <ul>
          <li>Firefox unterstützt „http“, „https“, „ws“, „wss“, „file“ und „ftp“.
          </li>
          <li>Chrome unterstützt „http“, „https“, „ws“, „wss“, „file“ und „ftp“.
          </li>
          <li>Safari unterstützt „http“ und „https“.
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

#### APIs, die jedes Schema akzeptieren

Einige APIs akzeptieren Match-Patterns mit jedem gültig formatierten Schema, nicht nur mit den in der Tabelle aufgeführten Schemas:

- `url` in {{WebExtAPIRef("tabs.query()")}}.
- `targetUrlPatterns` in {{WebExtAPIRef("menus.create()")}} und {{WebExtAPIRef("menus.update()")}}.
- `documentUrlPatterns` in {{WebExtAPIRef("menus.create()")}} und {{WebExtAPIRef("menus.update()")}} (nur Chrome. Zur Implementierung in Firefox siehe [Firefox-Bug 2092258](https://bugzil.la/2092258).)
- Der Filter `urls` in {{WebExtAPIRef("tabs.onUpdated")}} (nur Firefox für Desktop).
- `matches` in den Manifest-Schlüsseln [`externally_connectable`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/externally_connectable) und [`web_accessible_resources`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/web_accessible_resources) (nur Chrome).

Mit diesen APIs können Sie beispielsweise Tabs mit `about:`- oder `blob:`-URLs finden oder einen Kontextmenüeintrag für `magnet:`-Links anzeigen.

Content-Skripte können nicht anhand ihrer URL mit `about:`-, `data:`- oder `blob:`-Dokumenten abgeglichen werden. Um ein Content-Skript in diesen Dokumenten auszuführen, verwenden Sie [`match_origin_as_fallback`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_scripts#match_origin_as_fallback) (oder [`matchOriginAsFallback`](/de/docs/Mozilla/Add-ons/WebExtensions/API/scripting/RegisteredContentScript#matchoriginasfallback) in der `scripting`-API). Damit wird stattdessen der Ursprung des Dokuments abgeglichen.

### Host

Die _Host_-Komponente kann eine dieser Formen annehmen:

<table class="fullwidth-table standard-table">
  <thead>
    <tr>
      <th scope="col">Form</th>
      <th scope="col">Übereinstimmungen</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>*</code></td>
      <td>Jeder Host.</td>
    </tr>
    <tr>
      <td><code>*.</code>, gefolgt von einem Teil des Hostnamens, optional einschließlich eines Ports.</td>
      <td>Der angegebene Host (und Port) sowie alle seine Subdomains.</td>
    </tr>
    <tr>
      <td>Ein vollständiger Hostname ohne Platzhalter, optional einschließlich eines Ports.</td>
      <td>Nur der angegebene Host (und Port).</td>
    </tr>
  </tbody>
</table>

> [!NOTE]
> Firefox unterstützt die Angabe einer Portnummer aufgrund von [Firefox-Bug 1362809](https://bugzil.la/1362809) und [Firefox-Bug 1468162](https://bugzil.la/1468162) nicht.

_host_ ist nur dann optional, wenn das _Schema_ „file“ ist.

Beachten Sie, dass der Platzhalter nur am Anfang stehen darf.

### Pfad

Die _Pfad_-Komponente muss mit `/` beginnen.

Danach kann sie eine beliebige Kombination aus dem Platzhalter `*` und Zeichen enthalten, die in URL-Pfaden oder URL-Abfragezeichenfolgen zulässig sind. Anders als bei _host_ darf der Platzhalter `*` in der _Pfad_-Komponente in der Mitte oder am Ende stehen und mehrfach vorkommen.

Der Wert für _path_ wird mit der Zeichenfolge abgeglichen, die aus dem URL-Pfad und der [URL-Abfragezeichenfolge](https://en.wikipedia.org/wiki/Query_string) besteht. Falls die URL eine Abfragezeichenfolge enthält, gehört auch das dazwischenstehende `?` dazu. Wenn Sie beispielsweise URLs auf beliebigen Domains abgleichen möchten, deren URL-Pfad mit `foo.bar` endet, benötigen Sie ein Array von Match-Patterns wie `["*://*/*foo.bar", "*://*/*foo.bar?*"]`. Das `?*` ist statt eines bloßen `bar*` erforderlich, damit das abschließende `*` auf die URL-Abfragezeichenfolge und nicht auf einen Teil des URL-Pfads angewendet wird.

Weder der [URL-Fragmentbezeichner](https://en.wikipedia.org/wiki/Fragment_identifier) noch das vorangestellte `#` gelten als Teil von _path_; beide werden beim Pattern-Abgleich ignoriert. Ein Match-Pattern, das `#` enthält, stimmt mit keiner URL überein.

### \<all_urls>

Der spezielle Wert `<all_urls>` stimmt mit allen URLs überein, die eines dieser Schemas verwenden:

- **Firefox** und **Chrome**: „http“, „https“, „ws“, „wss“, „ftp“ und „file“. In [APIs, die jedes Schema akzeptieren](#apis,_die_jedes_schema_akzeptieren), stimmt er mit URLs mit jedem beliebigen Schema überein.
- **Safari**: nur „http“ und „https“.

> [!NOTE]
> Der Zugriff auf `file://`-URLs erfordert zusätzlich zur Deklaration von `<all_urls>` oder einem `file://`-Match-Pattern eine Berechtigung durch die Benutzerin oder den Benutzer:
>
> - In Chrome muss auf der Seite `chrome://extensions` für die Erweiterung „Zugriff auf Datei-URLs zulassen“ aktiviert werden.
> - In Firefox 153 und höher muss „Auf lokale Dateien auf Ihrem Computer zugreifen“ aktiviert werden. Weitere Informationen finden Sie unter {{WebExtAPIRef("extension.isAllowedFileSchemeAccess")}}.

## Beispiele

<table class="fullwidth-table standard-table">
  <thead>
    <tr>
      <th scope="col">Pattern</th>
      <th scope="col">Beispiele für Übereinstimmungen</th>
      <th scope="col">Beispiele ohne Übereinstimmung</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <p><code>&#x3C;all_urls></code></p>
        <p>Stimmt mit allen URLs überein.</p>
      </td>
      <td>
        <p><code>http://example.org/</code></p>
        <p><code>https://a.org/some/path/</code></p>
        <p><code>ws://sockets.somewhere.org/</code></p>
        <p><code>wss://ws.example.com/stuff/</code></p>
        <p><code>ftp://files.somewhere.org/</code></p>
      </td>
      <td>
        <p><code>resource://a/b/c/</code><br />(nicht unterstütztes Schema)</p>
        <p>
          <code>ftps://files.somewhere.org/</code><br />(nicht unterstütztes Schema)
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <p><code>*://*/*</code></p>
        <p>Stimmt mit allen HTTP-, HTTPS- und WebSocket-URLs überein.</p>
      </td>
      <td>
        <p><code>http://example.org/</code></p>
        <p><code>https://a.org/some/path/</code></p>
        <p><code>ws://sockets.somewhere.org/</code></p>
        <p><code>wss://ws.example.com/stuff/</code></p>
      </td>
      <td>
        <p><code>ftp://ftp.example.org/</code><br />(Schema stimmt nicht überein)</p>
        <p><code>file:///a/</code><br />(Schema stimmt nicht überein)</p>
      </td>
    </tr>
    <tr>
      <td>
        <p><code>*://*.mozilla.org/*</code></p>
        <p>
          Stimmt mit allen HTTP-, HTTPS- und WebSocket-URLs überein, die auf
          „mozilla.org“ oder einer ihrer Subdomains gehostet werden.
        </p>
      </td>
      <td>
        <p><code>http://mozilla.org/</code></p>
        <p><code>https://mozilla.org/</code></p>
        <p><code>http://a.mozilla.org/</code></p>
        <p><code>http://a.b.mozilla.org/</code></p>
        <p><code>https://b.mozilla.org/path/</code></p>
        <p><code>ws://ws.mozilla.org/</code></p>
        <p><code>wss://secure.mozilla.org/something</code></p>
      </td>
      <td>
        <p><code>ftp://mozilla.org/</code><br />(Schema stimmt nicht überein)</p>
        <p><code>http://mozilla.com/</code><br />(Host stimmt nicht überein)</p>
        <p><code>http://firefox.org/</code><br />(Host stimmt nicht überein)</p>
      </td>
    </tr>
    <tr>
      <td>
        <p><code>*://mozilla.org/</code></p>
        <p>
          Stimmt mit allen HTTP-, HTTPS- und WebSocket-URLs überein, die
          genau unter „mozilla.org/“ gehostet werden.
        </p>
      </td>
      <td>
        <p><code>http://mozilla.org/</code></p>
        <p><code>https://mozilla.org/</code></p>
        <p><code>ws://mozilla.org/</code></p>
        <p><code>wss://mozilla.org/</code></p>
      </td>
      <td>
        <p><code>ftp://mozilla.org/</code><br />(Schema stimmt nicht überein)</p>
        <p><code>http://a.mozilla.org/</code><br />(Host stimmt nicht überein)</p>
        <p><code>http://mozilla.org/a</code><br />(Pfad stimmt nicht überein)</p>
      </td>
    </tr>
    <tr>
    <tr>
      <td>
        <p><code>https://mozilla.org:8080/</code></p>
        <p>
          Stimmt mit allen HTTPS-URLs überein, die unter „mozilla.org/“ auf Port 8080 gehostet werden.
          Hinweis: Ports werden in Chrome unterstützt, nicht jedoch in Firefox.
        </p>
      </td>
      <td>
        <p><code>https://mozilla.org:8080/</code></p>
      </td>
      <td>
        <p><code>http://a.mozilla.org/</code><br />(Host stimmt nicht überein)</p>
        <p><code>http://mozilla.org:8081</code><br />(Host stimmt nicht überein)</p>
      </td>
    </tr>
      <td>
        <p><code>ftp://mozilla.org/</code></p>
        <p>Stimmt nur mit „ftp://mozilla.org/“ überein.</p>
      </td>
      <td><code>ftp://mozilla.org</code></td>
      <td>
        <p><code>http://mozilla.org/</code><br />(Schema stimmt nicht überein)</p>
        <p><code>ftp://sub.mozilla.org/</code><br />(Host stimmt nicht überein)</p>
        <p><code>ftp://mozilla.org/path</code><br />(Pfad stimmt nicht überein)</p>
      </td>
    </tr>
    <tr>
      <td>
        <p><code>https://*/path</code></p>
        <p>Stimmt mit HTTPS-URLs auf beliebigen Hosts überein, deren Pfad „path“ ist.</p>
      </td>
      <td>
        <p><code>https://mozilla.org/path</code></p>
        <p><code>https://a.mozilla.org/path</code></p>
        <p><code>https://something.com/path</code></p>
      </td>
      <td>
        <p><code>http://mozilla.org/path</code><br />(Schema stimmt nicht überein)</p>
        <p><code>https://mozilla.org/path/</code><br />(Pfad stimmt nicht überein)</p>
        <p><code>https://mozilla.org/a</code><br />(Pfad stimmt nicht überein)</p>
        <p><code>https://mozilla.org/</code><br />(Pfad stimmt nicht überein)</p>
        <p>
          <code>https://mozilla.org/path?foo=1</code><br />(Pfad stimmt aufgrund
          der URL-Abfragezeichenfolge nicht überein)
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <p><code>https://*/path/</code></p>
        <p>
          Stimmt mit HTTPS-URLs auf beliebigen Hosts überein, deren Pfad „path/“ ist
          und die keine URL-Abfragezeichenfolge enthalten.
        </p>
      </td>
      <td>
        <p><code>https://mozilla.org/path/</code></p>
        <p><code>https://a.mozilla.org/path/</code></p>
        <p><code>https://something.com/path</code>/</p>
      </td>
      <td>
        <p><code>http://mozilla.org/path/</code><br />(Schema stimmt nicht überein)</p>
        <p><code>https://mozilla.org/path</code><br />(Pfad stimmt nicht überein)</p>
        <p><code>https://mozilla.org/a</code><br />(Pfad stimmt nicht überein)</p>
        <p><code>https://mozilla.org/</code><br />(Pfad stimmt nicht überein)</p>
        <p>
          <code>https://mozilla.org/path/?foo=1</code
          ><br />(Pfad stimmt aufgrund der URL-Abfragezeichenfolge nicht überein)
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <p><code>https://mozilla.org/*</code></p>
        <p>
          Stimmt nur mit HTTPS-URLs unter „mozilla.org“ überein, unabhängig
          von URL-Pfad und URL-Abfragezeichenfolge.
        </p>
      </td>
      <td>
        <p><code>https://mozilla.org/</code></p>
        <p><code>https://mozilla.org/path</code></p>
        <p><code>https://mozilla.org/another</code></p>
        <p><code>https://mozilla.org/path/to/doc</code></p>
        <p><code>https://mozilla.org/path/to/doc?foo=1</code></p>
      </td>
      <td>
        <p><code>http://mozilla.org/path</code><br />(Schema stimmt nicht überein)</p>
        <p><code>https://mozilla.com/path</code><br />(Host stimmt nicht überein)</p>
      </td>
    </tr>
    <tr>
      <td>
        <p><code>https://mozilla.org/a/b/c/</code></p>
        <p>Stimmt nur mit dieser URL oder mit dieser URL und einem beliebigen URL-Fragment überein.</p>
      </td>
      <td>
        <p><code>https://mozilla.org/a/b/c/</code></p>
        <p><code>https://mozilla.org/a/b/c/#section1</code></p>
      </td>
      <td>Alles andere.</td>
    </tr>
    <tr>
      <td>
        <p><code>https://mozilla.org/*/b/*/</code></p>
        <p>
          Stimmt mit HTTPS-URLs unter „mozilla.org“ überein, deren Pfad
          irgendwo in der Mitte die Komponente „b“ enthält. Auch URLs mit
          Abfragezeichenfolgen stimmen überein, wenn die Zeichenfolge mit <code>/</code> endet.
        </p>
      </td>
      <td>
        <p><code>https://mozilla.org/a/b/c/</code></p>
        <p><code>https://mozilla.org/d/b/f/</code></p>
        <p><code>https://mozilla.org/a/b/c/d/</code></p>
        <p><code>https://mozilla.org/a/b/c/d/#section1</code></p>
        <p><code>https://mozilla.org/a/b/c/d/?foo=/</code></p>
        <p>
          <code
            >https://mozilla.org/a?foo=21314&#x26;bar=/b/&#x26;extra=c/</code
          >
        </p>
      </td>
      <td>
        <p><code>https://mozilla.org/b/*/</code><br />(Pfad stimmt nicht überein)</p>
        <p><code>https://mozilla.org/a/b/</code><br />(Pfad stimmt nicht überein)</p>
        <p>
          <code>https://mozilla.org/a/b/c/d/?foo=bar</code><br />(Pfad stimmt
          aufgrund der URL-Abfragezeichenfolge nicht überein)
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <p><code>file:///blah/*</code></p>
        <p>Stimmt mit jeder FILE-URL überein, deren Pfad mit „blah“ beginnt.</p>
      </td>
      <td>
        <p><code>file:///blah/</code></p>
        <p><code>file:///blah/bleh</code></p>
      </td>
      <td><code>file:///bleh/</code><br />(Pfad stimmt nicht überein)</td>
    </tr>
  </tbody>
</table>

### Ungültige oder nicht übereinstimmende Patterns

<table class="fullwidth-table standard-table">
  <thead>
    <tr>
      <th scope="col">Pattern</th>
      <th scope="col">Problem</th>
      <th scope="col">Grund</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>resource://path/</code></td>
      <td>Ungültig</td>
      <td>Nicht unterstütztes Schema.</td>
    </tr>
    <tr>
      <td><code>https://mozilla.org</code></td>
      <td>Ungültig</td>
      <td>Kein Pfad.</td>
    </tr>
    <tr>
      <td><code>https://www.mozilla.org/#section1</code></td>
      <td>Keine Übereinstimmung</td>
      <td>Enthält einen Fragmentbezeichner: Ein vorhandener Fragmentbezeichner wird vor dem Abgleich aus der URL entfernt, mit der das Pattern verglichen wird.</td>
    </tr>
    <tr>
      <td><code>https://mozilla.*.org/</code></td>
      <td>Ungültig</td>
      <td>„*“ muss im Host am Anfang stehen.</td>
    </tr>
    <tr>
      <td><code>https://*zilla.org/</code></td>
      <td>Ungültig</td>
      <td>„*“ muss im Host entweder das einzige Zeichen sein oder von „.“ gefolgt werden.</td>
    </tr>
    <tr>
      <td><code>http*://mozilla.org/</code></td>
      <td>Ungültig</td>
      <td>„*“ muss im Schema das einzige Zeichen sein.</td>
    </tr>
    <tr>
      <td><code>*://*</code></td>
      <td>Ungültig</td>
      <td>Leerer Pfad: Hier muss <code>*://*/*</code> stehen.</td>
    </tr>
    <tr>
      <td><code>file://*</code></td>
      <td>Ungültig</td>
      <td>Leerer Pfad: Hier muss <code>file:///*</code> stehen. Chrome akzeptiert <code>file://*</code>, wenn es in <code>host_permissions</code> deklariert wird, und korrigiert den Eintrag automatisch zu <code>file:///*</code>.</td>
    </tr>
  </tbody>
</table>

## Browser-Kompatibilität

{{Compat}}
