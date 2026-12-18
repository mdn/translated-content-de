---
title: Content-Security-Policy (CSP) header
short-title: Content-Security-Policy
slug: Web/HTTP/Reference/Headers/Content-Security-Policy
l10n:
  sourceCommit: 4e0d95b83d6cb560aeabb5b8d3b5d457deb26748
---

Der HTTP-Response-Header **`Content-Security-Policy`** ermöglicht es Website-Administratoren, zu steuern, welche Ressourcen der User Agent für eine bestimmte Seite laden darf.
Mit wenigen Ausnahmen legen die Richtlinien vor allem Server-Origins und Script-Endpunkte fest.
Dies hilft, Angriffe durch {{Glossary("cross-site_scripting", "Cross-Site-Scripting")}} abzuwehren.

Verstöße können über die [Reporting API](/de/docs/Web/API/Reporting_API) gemeldet werden.
Meldungen können auf der Seite, für die die Richtlinie gilt, mithilfe eines [`ReportingObserver`](/de/docs/Web/API/ReportingObserver) erfasst und an Server-Endpunkte gesendet werden. Diese werden in einem {{HTTPHeader("Reporting-Endpoints")}}-HTTP-Response-Header definiert und über die CSP-Direktive {{CSP("report-to")}} ausgewählt.
Weitere Informationen finden Sie unter [`CSPViolationReport`](/de/docs/Web/API/CSPViolationReport).

Einzelheiten dazu, wie eine CSP an den Browser übermittelt wird, wie sie aussieht und welche Anwendungsfälle und Bereitstellungsstrategien es gibt, finden Sie im [Leitfaden zur Content Security Policy (CSP)](/de/docs/Web/HTTP/Guides/CSP).

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">Header-Typ</th>
      <td>{{Glossary("Response_header", "Response-Header")}}</td>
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
  - : Definiert gültige Quellen für [Web Workers](/de/docs/Web/API/Web_Workers_API) und verschachtelte Browsing-Kontexte, die mit Elementen wie
    {{HTMLElement("frame")}} und {{HTMLElement("iframe")}} geladen werden.

    [Fallback](#fallbacks) für `frame-src` und `worker-src`.

- {{CSP("connect-src")}}
  - : Schränkt die URLs ein, die über Script-Schnittstellen geladen werden können.
- {{CSP("default-src")}}
  - : Dient als Fallback für die anderen {{Glossary("Fetch_directive", "Fetch-Direktiven")}}.

    [Fallback](#fallbacks) für alle anderen Fetch-Direktiven.

- {{CSP("fenced-frame-src")}} {{experimental_inline}}
  - : Gibt gültige Quellen für verschachtelte Browsing-Kontexte an, die in {{HTMLElement("fencedframe")}}-Elemente geladen werden.
- {{CSP("font-src")}}
  - : Gibt gültige Quellen für Schriftarten an, die mit {{cssxref("@font-face")}} geladen werden.
- {{CSP("frame-src")}}
  - : Gibt gültige Quellen für verschachtelte Browsing-Kontexte an, die in Elemente wie
    {{HTMLElement("frame")}} und {{HTMLElement("iframe")}} geladen werden.
- {{CSP("img-src")}}
  - : Gibt gültige Quellen für Bilder und Favicons an.
- {{CSP("manifest-src")}}
  - : Gibt gültige Quellen für Anwendungsmanifestdateien an.
- {{CSP("media-src")}}
  - : Gibt gültige Quellen für Medien an, die mit den Elementen {{HTMLElement("audio")}},
    {{HTMLElement("video")}} und {{HTMLElement("track")}} geladen werden.
- {{CSP("object-src")}}
  - : Gibt gültige Quellen für die Elemente {{HTMLElement("object")}} und {{HTMLElement("embed")}} an.
- {{CSP("prefetch-src")}} {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : Gibt gültige Quellen an, die vorab geladen oder vorgerendert werden können.
- {{CSP("script-src")}}
  - : Gibt gültige Quellen für JavaScript- und WebAssembly-Ressourcen an.

    [Fallback](#fallbacks) für `script-src-elem` und `script-src-attr`.

- {{CSP("script-src-elem")}}
  - : Gibt gültige Quellen für JavaScript-{{HTMLElement("script")}}-Elemente an.
- {{CSP("script-src-attr")}}
  - : Gibt gültige Quellen für JavaScript-Inline-Event-Handler an.
- {{CSP("style-src")}}
  - : Gibt gültige Quellen für Stylesheets an.

    [Fallback](#fallbacks) für `style-src-elem` und `style-src-attr`.

- {{CSP("style-src-elem")}}
  - : Gibt gültige Quellen für Stylesheets in {{HTMLElement("style")}}-Elementen und
    {{HTMLElement("link")}}-Elementen mit `rel="stylesheet"` an.
- {{CSP("style-src-attr")}}
  - : Gibt gültige Quellen für Inline-Styles an, die auf einzelne DOM-Elemente angewendet werden.
- {{CSP("worker-src")}}
  - : Gibt gültige Quellen für [`Worker`](/de/docs/Web/API/Worker)-, [`SharedWorker`](/de/docs/Web/API/SharedWorker)- oder
    [`ServiceWorker`](/de/docs/Web/API/ServiceWorker)-Scripts an.

Für alle Fetch-Direktiven kann der einzelne Wert `'none'` angegeben werden, um den jeweiligen Ressourcentyp vollständig zu blockieren. Alternativ können ein oder mehrere Werte als _Quellenausdrücke_ angegeben werden, die gültige Quellen für diesen Ressourcentyp bezeichnen. Weitere Einzelheiten finden Sie unter [Syntax von Fetch-Direktiven](#syntax_von_fetch-direktiven).

#### Fallbacks

Einige Fetch-Direktiven dienen als Fallback für andere, spezifischere Direktiven. Wenn die spezifischere Direktive nicht angegeben ist, wird der Fallback verwendet, um eine Richtlinie für diesen Ressourcentyp bereitzustellen.

- `default-src` ist ein Fallback für alle anderen Fetch-Direktiven.
- `script-src` ist ein Fallback für `script-src-attr` und `script-src-elem`.
- `style-src` ist ein Fallback für `style-src-attr` und `style-src-elem`.
- `child-src` ist ein Fallback für `frame-src` und `worker-src`.

Beispiele:

- Wenn `img-src` fehlt, aber `default-src` vorhanden ist, gilt die durch `default-src` definierte Richtlinie für Bilder.
- Wenn `script-src-elem` fehlt, aber `script-src` vorhanden ist, gilt die durch `script-src` definierte Richtlinie für `<script>`-Elemente.
- Wenn sowohl `script-src-elem` als auch `script-src` fehlen, aber `default-src` vorhanden ist, gilt die durch `default-src` definierte Richtlinie für `<script>`-Elemente.

### Dokument-Direktiven

Dokument-Direktiven regeln die Eigenschaften einer Dokument- oder [Worker](/de/docs/Web/API/Web_Workers_API)-Umgebung, für die eine Richtlinie gilt.

- {{CSP("base-uri")}}
  - : Schränkt die URLs ein, die im {{HTMLElement("base")}}-Element
    eines Dokuments verwendet werden können.
- {{CSP("sandbox")}}
  - : Aktiviert für die angeforderte Ressource eine Sandbox, ähnlich dem
    [`sandbox`](/de/docs/Web/HTML/Reference/Elements/iframe#sandbox)-Attribut von {{HTMLElement("iframe")}}.

### Navigationsdirektiven

Navigationsdirektiven regeln beispielsweise, zu welchen Orten ein Benutzer navigieren oder ein Formular senden kann.

- {{CSP("form-action")}}
  - : Schränkt die URLs ein, die aus einem bestimmten Kontext als Ziel für eine
    Formularübermittlung verwendet werden können.
- {{CSP("frame-ancestors")}}
  - : Gibt gültige übergeordnete Kontexte an, die eine Seite mithilfe von {{HTMLElement("frame")}},
    {{HTMLElement("iframe")}}, {{HTMLElement("object")}} oder {{HTMLElement("embed")}} einbetten dürfen.

### Reporting-Direktiven

Reporting-Direktiven steuern die Ziel-URL für CSP-Verstoßmeldungen in `Content-Security-Policy` und {{HTTPHeader("Content-Security-Policy-Report-Only")}}.

- {{CSP("report-to")}}
  - : Stellt dem Browser ein Token bereit, das den Reporting-Endpunkt oder die Gruppe von Endpunkten identifiziert, an die Informationen über CSP-Verstöße gesendet werden sollen.
    Die Endpunkte, für die das Token steht, werden über andere HTTP-Header wie {{HTTPHeader("Reporting-Endpoints")}} und {{HTTPHeader("Report-To")}} {{deprecated_inline}} bereitgestellt.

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
  - : Dient dazu, eine Liste zulässiger [Trusted Types](/de/docs/Web/API/Trusted_Types_API)-Richtlinien anzugeben.
    Mit Trusted Types können Anwendungen DOM-XSS-Injection-Sinks so absichern, dass sie anstelle von Strings nur typisierte Werte akzeptieren, die nicht vorgetäuscht werden können.
- {{CSP("upgrade-insecure-requests")}}
  - : Weist User Agents an, alle unsicheren URLs einer Website (die über HTTP bereitgestellt werden) so zu behandeln, als wären sie durch sichere URLs (die über HTTPS bereitgestellt werden) ersetzt worden.
    Diese Direktive ist für Websites mit vielen älteren, unsicheren URLs gedacht, die umgeschrieben werden müssen.

### Veraltete Direktiven

- {{CSP("block-all-mixed-content")}} {{deprecated_inline}}
  - : Verhindert das Laden von Ressourcen über HTTP, wenn die Seite über HTTPS geladen wird.

- {{CSP("report-uri")}} {{deprecated_inline}}
  - : Stellt dem Browser eine URL bereit, an die Meldungen über CSP-Verstöße gesendet werden sollen.
    Diese Direktive wurde durch [`report-to`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/report-to) abgelöst.

## Syntax von Fetch-Direktiven

Alle Fetch-Direktiven können auf eine der folgenden Arten angegeben werden:

- als einzelner Wert `'none'`, der angibt, dass der jeweilige Ressourcentyp vollständig blockiert werden soll
- als ein oder mehrere Werte in Form von _Quellenausdrücken_, die gültige Quellen für diesen Ressourcentyp angeben.

Jeder Quellenausdruck hat eine der unten aufgeführten Formen. Beachten Sie, dass nicht alle Formen für jede Fetch-Direktive gelten. Welche Formen jeweils zulässig sind, erfahren Sie in der Dokumentation der betreffenden Fetch-Direktive.

Die Formate `<host-source>` und `<scheme-source>` dürfen nicht in Anführungszeichen stehen; alle anderen Formate müssen in einfache Anführungszeichen eingeschlossen werden.

### 'nonce-\<nonce_value>'

Dieser Wert besteht aus dem String `nonce-`, gefolgt von einem {{Glossary("Nonce", "Nonce")}}-Wert. Der Nonce-Wert darf beliebige Zeichen aus {{Glossary("Base64#base64_characters", "Base64")}} oder {{Glossary("Base64#url_and_filename_safe_base64", "URL-sicherem Base64")}} enthalten.

Dieser String ist ein Zufallswert, den der Server für jede HTTP-Antwort erzeugt. Beispiel:

```plain
'nonce-416d1177-4d12-4e3b-b7c9-f6c409789fb8'
```

Der Server kann denselben Wert dann als Wert des `nonce`-Attributs aller {{htmlelement("script")}}- oder {{htmlelement("style")}}-Ressourcen einfügen, die aus dem Dokument geladen werden sollen.

Der Browser vergleicht den Wert aus der CSP-Direktive mit dem Wert des Elementattributs und lädt die Ressource nur, wenn die Werte übereinstimmen.

Wenn eine Direktive eine Nonce und `unsafe-inline` enthält, ignoriert der Browser `unsafe-inline`.

Weitere Informationen zur Verwendung finden Sie unter [Nonces](/de/docs/Web/HTTP/Guides/CSP#nonces) im CSP-Leitfaden.

> [!NOTE]
> Nonce-Quellenausdrücke gelten nur für {{htmlelement("script")}}- und {{htmlelement("style")}}-Elemente.

### '\<hash_algorithm>-<hash_value>'

Dieser Wert besteht aus einem String, der einen Hash-Algorithmus bezeichnet, gefolgt von `-` und einem Hash-Wert. Der Hash-Wert darf beliebige Zeichen aus {{Glossary("Base64#base64_characters", "Base64")}} oder {{Glossary("Base64#url_and_filename_safe_base64", "URL-sicherem Base64")}} enthalten.

- Die Kennung des Hash-Algorithmus muss `sha256`, `sha384` oder `sha512` sein.
- Der Hash-Wert ist der Base64-kodierte {{Glossary("hash_function", "Hash")}} einer `<script>`- oder `<style>`-Ressource, berechnet mit einer der folgenden Hash-Funktionen: SHA-256, SHA-384 oder SHA-512.

Beispiel:

```plain
'sha256-cd9827ad...'
```

Wenn der Browser das Dokument empfängt, berechnet er Hashes für die Inhalte aller `<script>`- und `<style>`-Elemente, vergleicht das Ergebnis mit den Hashes in der CSP-Direktive und lädt die Ressource nur bei einer Übereinstimmung.

Wenn das Element eine externe Ressource lädt, beispielsweise über das Attribut [`src`](/de/docs/Web/HTML/Reference/Elements/script#src), muss für das Element auch das Attribut [`integrity`](/de/docs/Web/HTML/Reference/Elements/script#integrity) gesetzt sein.

Wenn eine Direktive einen Hash und `unsafe-inline` enthält, ignoriert der Browser `unsafe-inline`.

Weitere Informationen zur Verwendung finden Sie unter [Hashes](/de/docs/Web/HTTP/Guides/CSP#hashes) im CSP-Leitfaden.

> [!NOTE]
> Hash-Quellenausdrücke gelten nur für {{htmlelement("script")}}- und {{htmlelement("style")}}-Elemente.

### \<host-source>

Die [URL](/de/docs/Web/URI) oder IP-Adresse eines {{Glossary("host", "Hosts")}}, der eine gültige Quelle für die Ressource ist.

Scheme, Portnummer und Pfad sind optional.

Wenn das Scheme fehlt, wird das Scheme der Origin des Dokuments verwendet.

Beim Abgleich von Schemes sind Upgrades auf sichere Schemes zulässig. Beispiele:

- `http://example.com` erlaubt auch Ressourcen von `https://example.com`.
- `ws://example.org` erlaubt auch Ressourcen von `wss://example.org`.

Wildcards (`'*'`) können für Subdomains, Hostadressen und Portnummern verwendet werden. Sie geben an, dass jeweils alle zulässigen Werte gültig sind. Beispiel:

- `http://*.example.com` erlaubt Ressourcen von jeder Subdomain von `example.com` über HTTP oder HTTPS.

Pfade, die mit `/` enden, stimmen mit jedem Pfad überein, dessen Präfix sie sind. Beispiel:

- `example.com/api/` erlaubt Ressourcen von `example.com/api/users/new`.

Pfade, die nicht mit `/` enden, müssen exakt übereinstimmen. Beispiel:

- `https://example.com/file.js` erlaubt Ressourcen von `https://example.com/file.js`, aber nicht von `https://example.com/file.js/file2.js`.

### \<scheme-source>

Ein [Scheme](/de/docs/Web/URI/Reference/Schemes), beispielsweise `https:`. Der Doppelpunkt ist erforderlich.

Upgrades auf sichere Schemes sind zulässig. Daher gilt:

- `http:` erlaubt auch Ressourcen, die über HTTPS geladen werden.
- `ws:` erlaubt auch Ressourcen, die über WSS geladen werden.

### 'self'

Ressourcen des angegebenen Typs dürfen nur von derselben {{Glossary("origin", "Origin")}} wie das Dokument geladen werden.

Upgrades auf sichere Schemes sind zulässig. Beispiele:

- Wenn das Dokument von `http://example.com` bereitgestellt wird, erlaubt eine CSP mit `'self'` auch Ressourcen von `https://example.com`.
- Wenn das Dokument von `ws://example.org` bereitgestellt wird, erlaubt eine CSP mit `'self'` auch Ressourcen von `wss://example.org`.

### 'trusted-types-eval'

Wenn eine CSP eine `default-src`- oder `script-src`-Direktive enthält, sind JavaScript-Funktionen, die ihre Argumente als JavaScript auswerten, standardmäßig deaktiviert.
Dazu gehören [`eval()`](/de/docs/Web/JavaScript/Reference/Global_Objects/eval), das Argument [`code`](/de/docs/Web/API/Window/setTimeout#code) von [`setTimeout()`](/de/docs/Web/API/Window/setTimeout) und der Konstruktor {{jsxref("Function/Function()", "Function()")}}.

Mit dem Schlüsselwort `trusted-types-eval` kann dieser Schutz aufgehoben werden, allerdings nur, wenn [Trusted Types](/de/docs/Web/API/Trusted_Types_API) erzwungen und diesen Funktionen anstelle von Strings übergeben werden.
Dadurch ist die dynamische Auswertung von Strings als JavaScript möglich, jedoch erst, nachdem die Eingaben eine Transformationsfunktion durchlaufen haben. Diese kann die Eingaben [bereinigen](/de/docs/Web/Security/Attacks/XSS#sanitization), um potenziell gefährliches Markup zu entfernen, bevor sie eingefügt werden.

Bei Verwendung dieser Methoden mit Trusted Types muss `trusted-types-eval` anstelle von [`'unsafe-eval'`](#unsafe-eval) verwendet werden.
So bleibt der Zugriff auf die Methoden in Browsern blockiert, die Trusted Types nicht unterstützen.

> [!NOTE]
> Entwickler sollten `trusted-types-eval` und diese Methoden nur verwenden, wenn es unbedingt erforderlich ist.
> Trusted Types stellen sicher, dass Eingaben eine Transformationsfunktion durchlaufen – nicht aber, dass diese Transformation die Eingaben sicher macht (was sehr schwierig korrekt umzusetzen sein kann).

Weitere Informationen zur Verwendung finden Sie unter [`eval()` und ähnliche APIs](/de/docs/Web/HTTP/Guides/CSP#eval_and_similar_apis) im CSP-Leitfaden.

### 'unsafe-eval'

Wenn eine CSP eine `default-src`- oder `script-src`-Direktive enthält, sind JavaScript-Funktionen, die ihre Argumente als JavaScript auswerten, standardmäßig deaktiviert.
Dazu gehören [`eval()`](/de/docs/Web/JavaScript/Reference/Global_Objects/eval), das Argument [`code`](/de/docs/Web/API/Window/setTimeout#code) von [`setTimeout()`](/de/docs/Web/API/Window/setTimeout) und der Konstruktor {{jsxref("Function/Function()", "Function()")}}.

Mit dem Schlüsselwort `unsafe-eval` kann dieser Schutz aufgehoben werden, sodass Strings dynamisch als JavaScript ausgewertet werden können.

> [!WARNING]
> Entwickler sollten `'unsafe-eval'` vermeiden, da es einen großen Teil des Zwecks einer CSP zunichtemacht.
> [`'trusted-types-eval'`](#trusted-types-eval) bietet eine „potenziell“ sicherere Alternative, falls die Verwendung dieser Methoden erforderlich ist.

Weitere Informationen zur Verwendung finden Sie unter [`eval()` und ähnliche APIs](/de/docs/Web/HTTP/Guides/CSP#eval_and_similar_apis) im CSP-Leitfaden.

### 'wasm-unsafe-eval'

Wenn eine CSP eine `default-src`- oder `script-src`-Direktive enthält, darf eine Seite WebAssembly standardmäßig nicht mit Funktionen wie [`WebAssembly.compileStreaming()`](/de/docs/WebAssembly/Reference/JavaScript_interface/compileStreaming_static) kompilieren.

Mit dem Schlüsselwort `wasm-unsafe-eval` kann dieser Schutz aufgehoben werden. Dies ist eine wesentlich sicherere Alternative zu `'unsafe-eval'`, da dadurch nicht die allgemeine Auswertung von JavaScript ermöglicht wird.

### 'unsafe-inline'

Wenn eine CSP eine `default-src`- oder `script-src`-Direktive enthält, darf Inline-JavaScript standardmäßig nicht ausgeführt werden. Dazu gehören:

- Inline-`<script>`-Tags
- Inline-Event-Handler-Attribute
- `javascript:`-URLs.

Ebenso wird Inline-CSS nicht geladen, wenn eine CSP eine `default-src`- oder `style-src`-Direktive enthält. Dazu gehören:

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

Das Schlüsselwort `'strict-dynamic'` sorgt dafür, dass das Vertrauen, das einem Script durch eine [Nonce](#nonce-nonce_value) oder einen [Hash](#hash_algorithm-hash_value) gewährt wird, auch für Scripts gilt, die dieses Script dynamisch lädt. Dies kann beispielsweise geschehen, indem es mit [`Document.createElement()`](/de/docs/Web/API/Document/createElement) neue `<script>`-Tags erstellt und sie anschließend mit [`Node.appendChild()`](/de/docs/Web/API/Node/appendChild) in das Dokument einfügt.

Wenn dieses Schlüsselwort in einer Direktive vorhanden ist, werden die folgenden Quellenausdruckswerte alle ignoriert:

- [\<host-source>](#host-source)
- [\<scheme-source>](#scheme-source)
- [`'self'`](#self)
- [`'unsafe-inline'`](#unsafe-inline)

Weitere Informationen zur Verwendung finden Sie unter [Das Schlüsselwort `strict-dynamic`](/de/docs/Web/HTTP/Guides/CSP#the_strict-dynamic_keyword) im CSP-Leitfaden.

### 'report-sample'

Wenn dieser Ausdruck in einer Direktive enthalten ist, die Scripts oder Styles steuert, und die Direktive den Browser dazu veranlasst, Inline-Scripts, Inline-Styles oder Event-Handler-Attribute zu blockieren, enthält die vom Browser erzeugte [Verstoßmeldung](/de/docs/Web/HTTP/Guides/CSP#violation_reporting) eine Eigenschaft [`sample`](/de/docs/Web/API/CSPViolationReport/sample) mit den ersten 40 Zeichen der blockierten Ressource.

## CSP in Workern

Für [Worker](/de/docs/Web/API/Worker) gilt im Allgemeinen _nicht_ die Content Security Policy des Dokuments (oder übergeordneten Workers), das sie erstellt hat. Um eine Content Security Policy für einen Worker festzulegen, setzen Sie einen `Content-Security-Policy`-Response-Header für die Anfrage nach dem Worker-Script selbst.

Eine Ausnahme besteht, wenn die Origin des Worker-Scripts ein global eindeutiger Bezeichner ist (beispielsweise wenn seine URL das Scheme data oder blob verwendet). In diesem Fall übernimmt der Worker die Content Security Policy des Dokuments oder Workers, das beziehungsweise der ihn erstellt hat.

## Mehrere Content Security Policies

Der CSP-Mechanismus erlaubt es, mehrere Richtlinien für eine Ressource anzugeben, unter anderem über den `Content-Security-Policy`-Header, den Header {{HTTPHeader("Content-Security-Policy-Report-Only")}} und ein {{HTMLElement("meta")}}-Element.

Sie können den `Content-Security-Policy`-Header mehrfach verwenden, wie im folgenden Beispiel. Beachten Sie hier besonders die Direktive {{CSP("connect-src")}}. Obwohl die zweite Richtlinie die Verbindung erlauben würde, enthält die erste Richtlinie `connect-src 'none'`. Zusätzliche Richtlinien können die Möglichkeiten der geschützten Ressource _nur weiter einschränken_. Daher wird keine Verbindung erlaubt, und `connect-src 'none'` wird als strengste Richtlinie durchgesetzt.

```http
Content-Security-Policy: default-src 'self' http://example.com;
                          connect-src 'none';
Content-Security-Policy: connect-src http://example.com/;
                          script-src http://example.com/
```

## Beispiele

### Unsicheren Inline-Code deaktivieren und nur HTTPS-Ressourcen erlauben

Dieser HTTP-Header legt als Standardrichtlinie fest, dass Ressourcen (Bilder, Schriftarten, Scripts usw.) nur über HTTPS geladen werden dürfen.
Da `unsafe-inline` und `unsafe-eval` nicht angegeben sind, werden Inline-Scripts blockiert.

```http
Content-Security-Policy: default-src https:
```

Dieselben Einschränkungen können mit dem HTML-Element {{htmlelement("meta")}} angewendet werden.

```html
<meta http-equiv="Content-Security-Policy" content="default-src https:" />
```

### Inline-Code und HTTPS-Ressourcen erlauben, aber Plugins deaktivieren

Diese Richtlinie könnte auf einer bestehenden Website verwendet werden, die zu viel Inline-Code enthält, um ihn zu überarbeiten. Sie stellt sicher, dass Ressourcen nur über HTTPS geladen werden, und deaktiviert Plugins:

```http
Content-Security-Policy: default-src https: 'unsafe-eval' 'unsafe-inline'; object-src 'none'
```

### Verstöße beim Testen melden, aber nicht durchsetzen

Dieses Beispiel legt dieselben Einschränkungen wie das vorherige fest, verwendet dafür jedoch den Header {{httpheader("Content-Security-Policy-Report-Only")}} und die Direktive {{CSP("report-to")}}.
Dieser Ansatz wird beim Testen verwendet, um Verstöße zu melden, ohne die Ausführung von Code zu blockieren.

Endpunkte (URLs), an die Meldungen gesendet werden sollen, werden über den HTTP-Response-Header {{HTTPHeader("Reporting-Endpoints")}} definiert.

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
```

Ein bestimmter Endpunkt wird dann in der CSP-Richtlinie mit der Direktive {{CSP("report-to")}} als Meldeziel ausgewählt.

```http
Content-Security-Policy-Report-Only: default-src https:; report-uri /csp-violation-report-url/; report-to csp-endpoint
```

Beachten Sie, dass oben auch die Direktive {{CSP("report-uri")}} {{deprecated_inline}} angegeben ist, damit Browser ohne Unterstützung für `report-to` weiterhin Meldungen senden.

Weitere Beispiele finden Sie unter [Implementierung einer Content Security Policy (CSP)](/de/docs/Web/Security/Practical_implementation_guides/CSP).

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
- [Mehr erfahren: Content Security Policy](/de/docs/Web/HTTP/Guides/CSP)
- [Content Security in WebExtensions](/de/docs/Mozilla/Add-ons/WebExtensions/Content_Security_Policy)
- [Eine strenge Richtlinie einführen](https://csp.withgoogle.com/docs/strict-csp.html)
- [CSP Evaluator](https://github.com/google/csp-evaluator) – Bewerten Sie Ihre
  Content Security Policy
