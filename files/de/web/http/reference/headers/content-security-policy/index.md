---
title: Content-Security-Policy (CSP) header
short-title: Content-Security-Policy
slug: Web/HTTP/Reference/Headers/Content-Security-Policy
l10n:
  sourceCommit: 36bfabf968e076e3f04248b42ee53773084f2a98
---

Der HTTP-Antwort-Header **`Content-Security-Policy`** ermöglicht es Website-Administratoren, zu steuern, welche Ressourcen der User Agent für eine bestimmte Seite laden darf.
Von wenigen Ausnahmen abgesehen legen Richtlinien hauptsächlich Server-Origins und Script-Endpunkte fest.
Dies trägt zum Schutz vor {{Glossary("cross-site_scripting", "Cross-Site-Scripting-Angriffen")}} bei.

Verstöße können über die [Reporting API](/de/docs/Web/API/Reporting_API) gemeldet werden.
Berichte können auf der Seite, für die die Richtlinie durchgesetzt wird, mithilfe eines [`ReportingObserver`](/de/docs/Web/API/ReportingObserver) beobachtet und an Server-Endpunkte gesendet werden. Diese Endpunkte werden in einem {{HTTPHeader("Reporting-Endpoints")}}-HTTP-Antwort-Header definiert und mit der CSP-Direktive {{CSP("report-to")}} ausgewählt.
Weitere Informationen finden Sie unter [`CSPViolationReport`](/de/docs/Web/API/CSPViolationReport).

Der [Leitfaden zur Content Security Policy (CSP)](/de/docs/Web/HTTP/Guides/CSP) erläutert, wie eine CSP an den Browser übermittelt wird, wie sie aussieht und welche Anwendungsfälle und Strategien für ihre Einführung es gibt.

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">Header-Typ</th>
      <td>{{Glossary("Response_header", "Antwort-Header")}}</td>
    </tr>
  </tbody>
</table>

## Syntax

```http
Content-Security-Policy: <policy-directive>; <policy-directive>
```

Dabei besteht `<policy-directive>` aus:
`<directive> <value>` ohne interne Satzzeichen.

## Direktiven

### Fetch-Direktiven

Fetch-Direktiven steuern, von welchen Orten bestimmte Ressourcentypen geladen werden dürfen.

- {{CSP("child-src")}}
  - : Definiert die gültigen Quellen für [Web Workers](/de/docs/Web/API/Web_Workers_API) und verschachtelte Browsing-Kontexte, die über Elemente wie
    {{HTMLElement("frame")}} und {{HTMLElement("iframe")}} geladen werden.

    [Fallback](#fallbacks) für `frame-src` und `worker-src`.

- {{CSP("connect-src")}}
  - : Beschränkt die URLs, die über Script-Schnittstellen geladen werden können.
- {{CSP("default-src")}}
  - : Dient als Fallback für die anderen {{Glossary("Fetch_directive", "Fetch-Direktiven")}}.

    [Fallback](#fallbacks) für alle anderen Fetch-Direktiven.

- {{CSP("fenced-frame-src")}} {{experimental_inline}}
  - : Gibt gültige Quellen für verschachtelte Browsing-Kontexte an, die in {{HTMLElement("fencedframe")}}-Elemente geladen werden.
- {{CSP("font-src")}}
  - : Gibt gültige Quellen für Schriftarten an, die über {{cssxref("@font-face")}} geladen werden.
- {{CSP("frame-src")}}
  - : Gibt gültige Quellen für verschachtelte Browsing-Kontexte an, die in Elemente wie
    {{HTMLElement("frame")}} und {{HTMLElement("iframe")}} geladen werden.
- {{CSP("img-src")}}
  - : Gibt gültige Quellen für Bilder und Favicons an.
- {{CSP("manifest-src")}}
  - : Gibt gültige Quellen für Anwendungsmanifestdateien an.
- {{CSP("media-src")}}
  - : Gibt gültige Quellen für Medien an, die über die Elemente {{HTMLElement("audio")}},
    {{HTMLElement("video")}} und {{HTMLElement("track")}} geladen werden.
- {{CSP("object-src")}}
  - : Gibt gültige Quellen für die Elemente {{HTMLElement("object")}} und {{HTMLElement("embed")}} an.
- {{CSP("prefetch-src")}} {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : Gibt gültige Quellen für Ressourcen an, die vorab geladen oder gerendert werden sollen.
- {{CSP("script-src")}}
  - : Gibt gültige Quellen für JavaScript- und WebAssembly-Ressourcen an.

    [Fallback](#fallbacks) für `script-src-elem` und `script-src-attr`.

- {{CSP("script-src-elem")}}
  - : Gibt gültige Quellen für JavaScript-{{HTMLElement("script")}}-Elemente an.
- {{CSP("script-src-attr")}}
  - : Gibt gültige Quellen für Inline-Event-Handler in JavaScript an.
- {{CSP("style-src")}}
  - : Gibt gültige Quellen für Stylesheets an.

    [Fallback](#fallbacks) für `style-src-elem` und `style-src-attr`.

- {{CSP("style-src-elem")}}
  - : Gibt gültige Quellen für Stylesheets in {{HTMLElement("style")}}-Elementen und
    {{HTMLElement("link")}}-Elementen mit `rel="stylesheet"` an.
- {{CSP("style-src-attr")}}
  - : Gibt gültige Quellen für Inline-Styles an, die auf einzelne DOM-Elemente angewendet werden.
- {{CSP("worker-src")}}
  - : Gibt gültige Quellen für Scripts von [`Worker`](/de/docs/Web/API/Worker), [`SharedWorker`](/de/docs/Web/API/SharedWorker) oder
    [`ServiceWorker`](/de/docs/Web/API/ServiceWorker) an.

Für alle Fetch-Direktiven kann der einzelne Wert `'none'` angegeben werden, um den jeweiligen Ressourcentyp vollständig zu blockieren. Alternativ können ein oder mehrere _Quellausdrücke_ angegeben werden, die gültige Quellen für diesen Ressourcentyp festlegen. Weitere Einzelheiten finden Sie unter [Syntax von Fetch-Direktiven](#syntax_von_fetch-direktiven).

#### Fallbacks

Einige Fetch-Direktiven dienen als Fallback für andere, spezifischere Direktiven. Wenn die spezifischere Direktive nicht angegeben ist, wird die Fallback-Direktive verwendet, um die Richtlinie für den betreffenden Ressourcentyp festzulegen.

- `default-src` ist ein Fallback für alle anderen Fetch-Direktiven.
- `script-src` ist ein Fallback für `script-src-attr` und `script-src-elem`.
- `style-src` ist ein Fallback für `style-src-attr` und `style-src-elem`.
- `child-src` ist ein Fallback für `frame-src` und `worker-src`.

Beispiele:

- Wenn `img-src` fehlt, aber `default-src` angegeben ist, gilt die durch `default-src` festgelegte Richtlinie für Bilder.
- Wenn `script-src-elem` fehlt, aber `script-src` angegeben ist, gilt die durch `script-src` festgelegte Richtlinie für `<script>`-Elemente.
- Wenn sowohl `script-src-elem` als auch `script-src` fehlen, aber `default-src` angegeben ist, gilt die durch `default-src` festgelegte Richtlinie für `<script>`-Elemente.

### Dokumentdirektiven

Dokumentdirektiven regeln die Eigenschaften eines Dokuments oder einer [Worker](/de/docs/Web/API/Web_Workers_API)-Umgebung, für das bzw. die eine Richtlinie gilt.

- {{CSP("base-uri")}}
  - : Beschränkt die URLs, die im {{HTMLElement("base")}}-Element eines Dokuments verwendet werden können.
- {{CSP("sandbox")}}
  - : Aktiviert für die angeforderte Ressource eine Sandbox, ähnlich dem Attribut
    [`sandbox`](/de/docs/Web/HTML/Reference/Elements/iframe#sandbox) von {{HTMLElement("iframe")}}.

### Navigationsdirektiven

Navigationsdirektiven regeln beispielsweise, zu welchen Orten ein Benutzer navigieren oder ein Formular absenden kann.

- {{CSP("form-action")}}
  - : Beschränkt die URLs, die aus einem bestimmten Kontext als Ziel für das Absenden eines Formulars verwendet werden können.
- {{CSP("frame-ancestors")}}
  - : Gibt gültige übergeordnete Kontexte an, die eine Seite über {{HTMLElement("frame")}},
    {{HTMLElement("iframe")}}, {{HTMLElement("object")}} oder {{HTMLElement("embed")}} einbetten dürfen.

### Reporting-Direktiven

Reporting-Direktiven steuern, wohin der Browser CSP-Berichte wie Verstoßberichte und [Hash-Berichte](#report-hash_algorithm) sendet. Sie gelten für Richtlinien, die sowohl über `Content-Security-Policy` als auch über {{HTTPHeader("Content-Security-Policy-Report-Only")}} übermittelt werden.

- {{CSP("report-to")}}
  - : Stellt dem Browser ein Token bereit, das den Reporting-Endpunkt oder die Gruppe von Endpunkten kennzeichnet, an die CSP-Berichte gesendet werden sollen.
    Die durch das Token bezeichneten Endpunkte werden über andere HTTP-Header bereitgestellt, etwa {{HTTPHeader("Reporting-Endpoints")}} und {{HTTPHeader("Report-To")}} {{deprecated_inline}}.

    > [!WARNING]
    > Diese Direktive soll [`report-uri`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/report-uri) ersetzen.
    > Wenn eine Richtlinie beide Direktiven enthält, ignorieren Browser, die `report-to` unterstützen, `report-uri`.
    > Sie können beide Direktiven wie gezeigt angeben (wobei `endpoint_name` der Name eines separat bereitgestellten Endpunkts ist):
    >
    > ```http
    > Content-Security-Policy: …; report-uri https://endpoint.example.com; report-to endpoint_name
    > ```

### Weitere Direktiven

- {{CSP("require-trusted-types-for")}}
  - : Erzwingt [Trusted Types](/de/docs/Web/API/Trusted_Types_API) an DOM-XSS-Injection-Sinks.
- {{CSP("trusted-types")}}
  - : Dient dazu, eine Positivliste von [Trusted Types](/de/docs/Web/API/Trusted_Types_API)-Richtlinien festzulegen.
    Mit Trusted Types können Anwendungen DOM-XSS-Injection-Sinks so absichern, dass diese anstelle von Strings nur noch typisierte Werte akzeptieren, die sich nicht fälschen lassen.
- {{CSP("upgrade-insecure-requests")}}
  - : Weist User Agents an, alle unsicheren URLs einer Website (die über HTTP bereitgestellt werden) so zu behandeln, als wären sie durch sichere URLs (die über HTTPS bereitgestellt werden) ersetzt worden.
    Diese Direktive ist für Websites mit vielen unsicheren älteren URLs gedacht, die umgeschrieben werden müssen.

### Veraltete Direktiven

- {{CSP("block-all-mixed-content")}} {{deprecated_inline}}
  - : Verhindert das Laden von Ressourcen über HTTP, wenn die Seite über HTTPS geladen wird.

- {{CSP("report-uri")}} {{deprecated_inline}}
  - : Stellt dem Browser eine URL bereit, an die Berichte über CSP-Verstöße gesendet werden sollen.
    Diese Direktive wurde durch [`report-to`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/report-to) ersetzt.

## Syntax von Fetch-Direktiven

Alle Fetch-Direktiven können auf eine der folgenden Arten angegeben werden:

- mit dem einzelnen Wert `'none'`, der angibt, dass der betreffende Ressourcentyp vollständig blockiert werden soll
- mit einem oder mehreren _Quellausdrücken_, die gültige Quellen für diesen Ressourcentyp angeben.

Jeder Quellausdruck hat eine der unten aufgeführten Formen. Nicht alle Formen sind für jede Fetch-Direktive zulässig. Welche Formen jeweils gelten, erfahren Sie in der Dokumentation der entsprechenden Fetch-Direktive.

Die Formate `<host-source>` und `<scheme-source>` dürfen nicht in Anführungszeichen stehen. Alle anderen Formate müssen in einfache Anführungszeichen gesetzt werden.

### 'nonce-\<nonce_value>'

Dieser Wert besteht aus dem String `nonce-`, gefolgt von einem {{Glossary("Nonce", "Nonce")}}-Wert. Der Nonce-Wert darf beliebige Zeichen aus {{Glossary("Base64#base64_characters", "Base64")}} oder {{Glossary("Base64#url_and_filename_safe_base64", "URL-sicherem Base64")}} verwenden.

Dieser String ist ein Zufallswert, den der Server für jede HTTP-Antwort erzeugt. Zum Beispiel:

```plain
'nonce-416d1177-4d12-4e3b-b7c9-f6c409789fb8'
```

Der Server kann denselben Wert anschließend als Wert des Attributs `nonce` für alle {{htmlelement("script")}}- oder {{htmlelement("style")}}-Ressourcen verwenden, die aus dem Dokument geladen werden sollen.

Der Browser vergleicht den Wert aus der CSP-Direktive mit dem Wert im Elementattribut und lädt die Ressource nur, wenn die Werte übereinstimmen.

Wenn eine Direktive eine Nonce und `unsafe-inline` enthält, ignoriert der Browser `unsafe-inline`.

Weitere Informationen zur Verwendung finden Sie unter [Nonces](/de/docs/Web/HTTP/Guides/CSP#nonces) im CSP-Leitfaden.

> [!NOTE]
> Nonce-Quellausdrücke gelten nur für {{htmlelement("script")}}- und {{htmlelement("style")}}-Elemente.

### '\<hash_algorithm>-<hash_value>'

Dieser Wert besteht aus einem String, der einen Hash-Algorithmus bezeichnet, gefolgt von `-` und einem Hash-Wert. Der Hash-Wert darf beliebige Zeichen aus {{Glossary("Base64#base64_characters", "Base64")}} oder {{Glossary("Base64#url_and_filename_safe_base64", "URL-sicherem Base64")}} verwenden.

- Die Kennung des Hash-Algorithmus muss `sha256`, `sha384` oder `sha512` sein.
- Der Hash-Wert ist der Base64-kodierte {{Glossary("hash_function", "Hash")}} einer `<script>`- oder `<style>`-Ressource, berechnet mit einer der folgenden Hash-Funktionen: SHA-256, SHA-384 oder SHA-512.

Zum Beispiel:

```plain
'sha256-cd9827ad...'
```

Wenn der Browser das Dokument empfängt, berechnet er Hashes für den Inhalt aller `<script>`- und `<style>`-Elemente, vergleicht die Ergebnisse mit den Hashes in der CSP-Direktive und lädt eine Ressource nur bei einer Übereinstimmung.

Wenn das Element eine externe Ressource lädt (beispielsweise über das Attribut [`src`](/de/docs/Web/HTML/Reference/Elements/script#src)), muss außerdem das Attribut [`integrity`](/de/docs/Web/HTML/Reference/Elements/script#integrity) für das Element gesetzt sein.

Wenn eine Direktive einen Hash und `unsafe-inline` enthält, ignoriert der Browser `unsafe-inline`.

Weitere Informationen zur Verwendung finden Sie unter [Hashes](/de/docs/Web/HTTP/Guides/CSP#hashes) im CSP-Leitfaden.

> [!NOTE]
> Hash-Quellausdrücke gelten nur für {{htmlelement("script")}}- und {{htmlelement("style")}}-Elemente.

### \<host-source>

Die [URL](/de/docs/Web/URI) oder IP-Adresse eines {{Glossary("host", "Hosts")}}, der eine gültige Quelle für die Ressource ist.

Schema, Portnummer und Pfad sind optional.

Wenn das Schema fehlt, wird das Schema der Origin des Dokuments verwendet.

Beim Abgleich von Schemas sind Upgrades auf sichere Schemas zulässig. Zum Beispiel:

- `http://example.com` erlaubt auch Ressourcen von `https://example.com`.
- `ws://example.org` erlaubt auch Ressourcen von `wss://example.org`.

Platzhalter (`'*'`) können für Subdomains, Host-Adressen und Portnummern verwendet werden. Sie geben an, dass jeweils alle zulässigen Werte gültig sind. Zum Beispiel:

- `http://*.example.com` erlaubt Ressourcen von jeder Subdomain von `example.com` über HTTP oder HTTPS.

Pfade, die mit `/` enden, entsprechen jedem Pfad, dessen Präfix sie sind. Zum Beispiel:

- `example.com/api/` erlaubt Ressourcen von `example.com/api/users/new`.

Pfade, die nicht mit `/` enden, müssen exakt übereinstimmen. Zum Beispiel:

- `https://example.com/file.js` erlaubt Ressourcen von `https://example.com/file.js`, aber nicht von `https://example.com/file.js/file2.js`.

### \<scheme-source>

Ein [Schema](/de/docs/Web/URI/Reference/Schemes) wie `https:`. Der Doppelpunkt ist erforderlich.

Upgrades auf sichere Schemas sind zulässig. Daher gilt:

- `http:` erlaubt auch Ressourcen, die über HTTPS geladen werden.
- `ws:` erlaubt auch Ressourcen, die über WSS geladen werden.

### 'self'

Ressourcen des angegebenen Typs dürfen nur von derselben {{Glossary("origin", "Origin")}} wie das Dokument geladen werden.

Upgrades auf sichere Schemas sind zulässig. Zum Beispiel:

- Wenn das Dokument von `http://example.com` bereitgestellt wird, erlaubt eine CSP mit `'self'` auch Ressourcen von `https://example.com`.
- Wenn das Dokument von `ws://example.org` bereitgestellt wird, erlaubt eine CSP mit `'self'` auch Ressourcen von `wss://example.org`.

### 'trusted-types-eval'

Wenn eine CSP eine `default-src`- oder `script-src`-Direktive enthält, sind JavaScript-Funktionen, die ihre Argumente als JavaScript auswerten, standardmäßig deaktiviert.
Dazu gehören [`eval()`](/de/docs/Web/JavaScript/Reference/Global_Objects/eval), das Argument [`code`](/de/docs/Web/API/Window/setTimeout#code) von [`setTimeout()`](/de/docs/Web/API/Window/setTimeout) und der Konstruktor {{jsxref("Function/Function()", "Function()")}}.

Mit dem Schlüsselwort `trusted-types-eval` kann dieser Schutz aufgehoben werden, allerdings nur, wenn [Trusted Types](/de/docs/Web/API/Trusted_Types_API) erzwungen und diesen Funktionen anstelle von Strings übergeben werden.
Dies ermöglicht die dynamische Auswertung von Strings als JavaScript, aber erst nachdem die Eingaben eine Transformationsfunktion durchlaufen haben. Diese kann die Eingaben [bereinigen](/de/docs/Web/Security/Attacks/XSS#sanitization), um potenziell gefährliches Markup zu entfernen.

Wenn diese Methoden mit Trusted Types verwendet werden, muss `trusted-types-eval` anstelle von [`'unsafe-eval'`](#unsafe-eval) verwendet werden.
Dadurch bleibt der Zugriff auf die Methoden in Browsern blockiert, die Trusted Types nicht unterstützen.

> [!NOTE]
> Entwickler sollten `trusted-types-eval` und diese Methoden nur verwenden, wenn dies unbedingt erforderlich ist.
> Trusted Types stellen sicher, dass Eingaben eine Transformationsfunktion durchlaufen. Sie stellen nicht sicher, dass die Transformation die Eingaben tatsächlich sicher macht – und das kann sehr schwierig umzusetzen sein.

Weitere Informationen zur Verwendung finden Sie unter [`eval()` und ähnliche APIs](/de/docs/Web/HTTP/Guides/CSP#eval_and_similar_apis) im CSP-Leitfaden.

### 'unsafe-eval'

Wenn eine CSP eine `default-src`- oder `script-src`-Direktive enthält, sind JavaScript-Funktionen, die ihre Argumente als JavaScript auswerten, standardmäßig deaktiviert.
Dazu gehören [`eval()`](/de/docs/Web/JavaScript/Reference/Global_Objects/eval), das Argument [`code`](/de/docs/Web/API/Window/setTimeout#code) von [`setTimeout()`](/de/docs/Web/API/Window/setTimeout) und der Konstruktor {{jsxref("Function/Function()", "Function()")}}.

Mit dem Schlüsselwort `unsafe-eval` kann dieser Schutz aufgehoben werden, sodass Strings dynamisch als JavaScript ausgewertet werden können.

> [!WARNING]
> Entwickler sollten `'unsafe-eval'` vermeiden, da es einen großen Teil des Zwecks einer CSP zunichtemacht.
> Wenn diese Methoden verwendet werden müssen, bietet ['trusted-types-eval'](#trusted-types-eval) eine „potenziell“ sicherere Alternative.

Weitere Informationen zur Verwendung finden Sie unter [`eval()` und ähnliche APIs](/de/docs/Web/HTTP/Guides/CSP#eval_and_similar_apis) im CSP-Leitfaden.

### 'wasm-unsafe-eval'

Wenn eine CSP eine `default-src`- oder `script-src`-Direktive enthält, darf eine Seite WebAssembly standardmäßig nicht mit Funktionen wie [`WebAssembly.compileStreaming()`](/de/docs/WebAssembly/Reference/JavaScript_interface/compileStreaming_static) kompilieren.

Mit dem Schlüsselwort `wasm-unsafe-eval` kann dieser Schutz aufgehoben werden. Dies ist eine wesentlich sicherere Alternative zu `'unsafe-eval'`, da es die allgemeine Auswertung von JavaScript nicht aktiviert.

### 'unsafe-inline'

Wenn eine CSP eine `default-src`- oder `script-src`-Direktive enthält, darf Inline-JavaScript standardmäßig nicht ausgeführt werden. Dazu gehören:

- Inline-`<script>`-Tags
- Inline-Event-Handler-Attribute
- `javascript:`-URLs.

Entsprechend wird Inline-CSS nicht geladen, wenn eine CSP `default-src` oder eine `style-src`-Direktive enthält. Dazu gehören:

- Inline-`<style>`-Tags
- [`style`](/de/docs/Web/API/HTMLElement/style)-Attribute.

Mit dem Schlüsselwort `unsafe-inline` kann dieser Schutz aufgehoben werden, sodass alle diese Formen geladen werden dürfen.

> [!WARNING]
> Entwickler sollten `'unsafe-inline'` vermeiden, da es einen großen Teil des Zwecks einer CSP zunichtemacht.

Weitere Informationen zur Verwendung finden Sie unter [Inline-JavaScript](/de/docs/Web/HTTP/Guides/CSP#inline_javascript) im CSP-Leitfaden.

### 'unsafe-hashes'

Wenn eine CSP eine `default-src`- oder `script-src`-Direktive enthält, dürfen Inline-Event-Handler-Attribute wie `onclick` und Inline-`style`-Attribute standardmäßig nicht ausgeführt werden.

Der Ausdruck `'unsafe-hashes'` erlaubt dem Browser, [Hash-Ausdrücke](#hash_algorithm-hash_value) für Inline-Event-Handler und `style`-Attribute zu verwenden. Eine CSP könnte beispielsweise eine Direktive wie diese enthalten:

```http
script-src 'unsafe-hashes' 'sha256-cd9827ad...'
```

Wenn der Hash-Wert mit dem Hash des Werts eines Inline-Event-Handler-Attributs oder eines `style`-Attributs übereinstimmt, darf der Code ausgeführt werden.

> [!WARNING]
> Der Wert `'unsafe-hashes'` ist unsicher.
>
> Insbesondere ermöglicht er einen Angriff, bei dem der Inhalt eines Inline-Event-Handler-Attributs als Inline-`<script>`-Element in das Dokument eingeschleust wird. Angenommen, der Inline-Event-Handler lautet:
>
> ```html
> <button onclick="transferAllMyMoney()">Transfer all my money</button>
> ```
>
> Wenn ein Angreifer ein Inline-`<script>`-Element mit diesem Code einschleusen kann, erlaubt die CSP dessen automatische Ausführung.
>
> Dennoch ist `'unsafe-hashes'` wesentlich sicherer als `'unsafe-inline'`.

### 'inline-speculation-rules'

Wenn eine CSP eine `default-src`- oder `script-src`-Direktive enthält, darf Inline-JavaScript standardmäßig nicht ausgeführt werden. `'inline-speculation-rules'` erlaubt dem Browser, Inline-`<script>`-Elemente zu laden, deren Attribut [`type`](/de/docs/Web/HTML/Reference/Elements/script/type) den Wert [`speculationrules`](/de/docs/Web/HTML/Reference/Elements/script/type/speculationrules) hat.

Weitere Informationen finden Sie unter [Speculation Rules API](/de/docs/Web/API/Speculation_Rules_API).

### 'strict-dynamic'

Das Schlüsselwort `'strict-dynamic'` bewirkt, dass sich das Vertrauen, das einem Script durch eine [Nonce](#nonce-nonce_value) oder einen [Hash](#hash_algorithm-hash_value) gewährt wird, auf Scripts erstreckt, die dieses Script dynamisch lädt. Das kann beispielsweise geschehen, indem es mit [`Document.createElement()`](/de/docs/Web/API/Document/createElement) neue `<script>`-Tags erstellt und sie anschließend mit [`Node.appendChild()`](/de/docs/Web/API/Node/appendChild) in das Dokument einfügt.

Wenn dieses Schlüsselwort in einer Direktive vorhanden ist, werden alle folgenden Quellausdrücke ignoriert:

- [\<host-source>](#host-source)
- [\<scheme-source>](#scheme-source)
- [`'self'`](#self)
- [`'unsafe-inline'`](#unsafe-inline)

Weitere Informationen zur Verwendung finden Sie unter [Das Schlüsselwort `strict-dynamic`](/de/docs/Web/HTTP/Guides/CSP#the_strict-dynamic_keyword) im CSP-Leitfaden.

### 'report-sample'

Wenn dieser Ausdruck in einer Direktive enthalten ist, die Scripts oder Styles steuert, und die Direktive dazu führt, dass der Browser Inline-Scripts, Inline-Styles oder Event-Handler-Attribute blockiert, enthält der vom Browser erzeugte [Verstoßbericht](/de/docs/Web/HTTP/Guides/CSP#violation_reporting) eine Eigenschaft [`sample`](/de/docs/Web/API/CSPViolationReport/sample) mit den ersten 40 Zeichen der blockierten Ressource.

### 'report-\<hash_algorithm>'

Die Schlüsselwörter `'report-sha256'`, `'report-sha384'` und `'report-sha512'` weisen den Browser an, Berichte mit den URLs und Hashes externer Scripts zu erzeugen, die vom Dokument geladen werden. Sie wählen jeweils SHA-256, SHA-384 beziehungsweise SHA-512 als Algorithmus zur Berechnung der Hashes aus.

Diese Schlüsselwörter gelten für {{CSP("script-src")}} und {{CSP("script-src-elem")}} oder für {{CSP("default-src")}}, wenn es als Fallback für diese Direktiven dient. Sie beeinflussen nicht, ob Scripts geladen oder ausgeführt werden.

Hash-Berichte werden nur für Scripts erzeugt. Selbst wenn ein Schlüsselwort in `default-src` enthalten ist, aktiviert es keine Hash-Berichte für Bilder, Stylesheets, Schriftarten oder andere Ressourcen, die keine Scripts sind. Auch Inline-Scripts und Event-Handler erzeugen keine Hash-Berichte.

Wenn eine Direktive mehrere dieser Schlüsselwörter enthält, wählt der Browser für die Hash-Berechnung den stärksten Algorithmus: SHA-512 hat Vorrang vor SHA-384 und SHA-384 vor SHA-256.

Hash-Berichte haben den Typ `"csp-hash"` und werden über die [Reporting API](/de/docs/Web/API/Reporting_API) an den Endpunkt gesendet, den die {{CSP("report-to")}}-Direktive der Richtlinie auswählt. Für jedes Script wird ein Bericht gesendet, unabhängig davon, ob es gegen die Richtlinie verstößt. Hash-Berichte können sowohl für Richtlinien mit {{HTTPHeader("Content-Security-Policy")}} als auch mit {{HTTPHeader("Content-Security-Policy-Report-Only")}} erzeugt werden. Seitenscripts können sie nicht mit [`ReportingObserver`](/de/docs/Web/API/ReportingObserver) beobachten, und sie können nicht über die {{CSP("report-uri")}}-Direktive gesendet werden.

Konfigurationsdetails und einen Beispielbericht finden Sie unter [Scripts mit Hash-Berichten überwachen](/de/docs/Web/HTTP/Guides/CSP#monitoring_scripts_with_hash_reporting) im CSP-Leitfaden.

## CSP in Workern

[Worker](/de/docs/Web/API/Worker) unterliegen im Allgemeinen _nicht_ der Content Security Policy des Dokuments (oder übergeordneten Workers), von dem sie erstellt wurden. Um eine Content Security Policy für einen Worker festzulegen, setzen Sie einen `Content-Security-Policy`-Antwort-Header für die Anfrage, mit der das Worker-Script selbst angefordert wird.

Eine Ausnahme besteht, wenn die Origin des Worker-Scripts ein global eindeutiger Bezeichner ist (beispielsweise wenn seine URL das Schema data oder blob verwendet). In diesem Fall übernimmt der Worker die Content Security Policy des Dokuments oder Workers, von dem er erstellt wurde.

## Mehrere Content Security Policies

Der CSP-Mechanismus erlaubt es, mehrere Richtlinien für eine Ressource festzulegen, unter anderem über den `Content-Security-Policy`-Header, den {{HTTPHeader("Content-Security-Policy-Report-Only")}}-Header und ein {{HTMLElement("meta")}}-Element.

Sie können den `Content-Security-Policy`-Header mehrfach verwenden, wie im folgenden Beispiel. Beachten Sie dabei insbesondere die Direktive {{CSP("connect-src")}}. Obwohl die zweite Richtlinie die Verbindung erlauben würde, enthält die erste Richtlinie `connect-src 'none'`. Zusätzliche Richtlinien können die Möglichkeiten der geschützten Ressource _nur weiter einschränken_. Daher ist keine Verbindung zulässig, und `connect-src 'none'` wird als strengste Richtlinie durchgesetzt.

```http
Content-Security-Policy: default-src 'self' http://example.com;
                          connect-src 'none';
Content-Security-Policy: connect-src http://example.com/;
                          script-src http://example.com/
```

## Beispiele

### Unsicheren Inline-Code deaktivieren und nur HTTPS-Ressourcen zulassen

Dieser HTTP-Header legt als Standardrichtlinie fest, dass Ressourcen (Bilder, Schriftarten, Scripts usw.) nur über HTTPS geladen werden dürfen.
Da `unsafe-inline` und `unsafe-eval` nicht festgelegt sind, werden Inline-Scripts blockiert.

```http
Content-Security-Policy: default-src https:
```

Dieselben Einschränkungen können über das HTML-Element {{htmlelement("meta")}} angewendet werden.

```html
<meta http-equiv="Content-Security-Policy" content="default-src https:" />
```

### Inline-Code und HTTPS-Ressourcen zulassen, aber Plugins deaktivieren

Diese Richtlinie könnte auf einer bestehenden Website verwendet werden, deren umfangreicher Inline-Code nicht ohne Weiteres korrigiert werden kann. Sie stellt sicher, dass Ressourcen nur über HTTPS geladen werden, und deaktiviert Plugins:

```http
Content-Security-Policy: default-src https: 'unsafe-eval' 'unsafe-inline'; object-src 'none'
```

### Verstöße beim Testen melden, aber nicht unterbinden

Dieses Beispiel legt dieselben Einschränkungen wie das vorherige Beispiel fest, verwendet dafür jedoch den Header {{httpheader("Content-Security-Policy-Report-Only")}} und die Direktive {{CSP("report-to")}}.
Dieser Ansatz wird beim Testen verwendet, um Verstöße zu melden, ohne die Ausführung von Code zu blockieren.

Endpunkte (URLs), an die Berichte gesendet werden, werden über den HTTP-Antwort-Header {{HTTPHeader("Reporting-Endpoints")}} definiert.

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
```

Anschließend wird in der CSP-Richtlinie mit der Direktive {{CSP("report-to")}} ein bestimmter Endpunkt als Ziel für Berichte ausgewählt.

```http
Content-Security-Policy-Report-Only: default-src https:; report-uri /csp-violation-report-url/; report-to csp-endpoint
```

Beachten Sie, dass oben auch die Direktive {{CSP("report-uri")}} {{deprecated_inline}} angegeben ist, damit Browser, die `report-to` nicht unterstützen, weiterhin Berichte senden.

Weitere Beispiele finden Sie unter [Content Security Policy (CSP) implementieren](/de/docs/Web/Security/Practical_implementation_guides/CSP).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{HTTPHeader("Content-Security-Policy-Report-Only")}}
- CSP-Direktive {{CSP("report-to")}}
- {{httpheader("Reporting-Endpoints")}}
- [`CSPViolationReport`](/de/docs/Web/API/CSPViolationReport)
- [Reporting API](/de/docs/Web/API/Reporting_API)
- [Grundlagen: Content Security Policy](/de/docs/Web/HTTP/Guides/CSP)
- [Content Security in WebExtensions](/de/docs/Mozilla/Add-ons/WebExtensions/Content_Security_Policy)
- [Eine strenge Richtlinie einführen](https://csp.withgoogle.com/docs/strict-csp.html)
- [CSP Evaluator](https://github.com/google/csp-evaluator) – Evaluieren Sie Ihre
  Content Security Policy
