---
title: Content Security Policy (CSP)
slug: Web/HTTP/Guides/CSP
l10n:
  sourceCommit: 36bfabf968e076e3f04248b42ee53773084f2a98
---

**Content Security Policy** (CSP) ist eine Funktion, die dazu beiträgt, bestimmte Arten von Sicherheitsbedrohungen zu verhindern oder deren Risiko zu verringern. Sie besteht aus einer Reihe von Anweisungen, die eine Website an einen Browser übermittelt. Diese Anweisungen schränken ein, was der Code der Website tun darf.

Der wichtigste Anwendungsfall für CSP ist die Steuerung der Ressourcen, insbesondere der JavaScript-Ressourcen, die ein Dokument laden darf. Dies dient vor allem als Schutz vor {{Glossary("cross-site_scripting", "Cross-Site-Scripting")}}-Angriffen (XSS), bei denen Angreifer schädlichen Code in die Website einschleusen können, die angegriffen wird.

Eine CSP kann auch anderen Zwecken dienen, etwa dem Schutz vor [Clickjacking](/de/docs/Web/Security/Attacks/Clickjacking) und der Sicherstellung, dass die Seiten einer Website über HTTPS geladen werden.

In diesem Leitfaden beschreiben wir zunächst, wie eine CSP an den Browser übermittelt wird und wie sie grundsätzlich aufgebaut ist.

Anschließend erläutern wir, wie Sie sie verwenden können, um:

1. [zu steuern, welche Ressourcen geladen werden](#laden_von_ressourcen_steuern), und so vor XSS zu schützen.
2. [die Einbettung einzuschränken](#schutz_vor_clickjacking), und so vor Clickjacking zu schützen.
3. [unsichere Anfragen auf HTTPS umzustellen](#unsichere_anfragen_auf_https_umstellen), damit möglichst alle Ressourcen über HTTPS bereitgestellt werden.
4. [die Verwendung von Trusted Types vorzuschreiben](#trusted_types_vorschreiben), um clientseitige XSS-Angriffe abzuwehren.

Die verschiedenen Anwendungsfälle sind voneinander unabhängig: Wenn Sie einen Schutz vor Clickjacking hinzufügen möchten, aber keine Maßnahmen gegen XSS, können Sie nur die dafür erforderlichen Direktiven hinzufügen.

Abschließend beschreiben wir [Strategien zur Einführung einer CSP](#ihre_richtlinie_testen) und Werkzeuge, die diesen Prozess erleichtern.

## Überblick über CSP

Eine CSP sollte im Response-Header {{httpheader("Content-Security-Policy")}} an den Browser übermittelt werden. Er sollte für alle Antworten auf alle Anfragen gesetzt werden, nicht nur für das Hauptdokument.

Sie können die CSP auch über das Attribut [`http-equiv`](/de/docs/Web/HTML/Reference/Elements/meta/http-equiv) des {{htmlelement("meta")}}-Elements Ihres Dokuments angeben. Das ist für manche Anwendungsfälle nützlich, beispielsweise für eine clientseitig gerenderte {{Glossary("SPA", "Single-Page-Anwendung")}}, die nur statische Ressourcen verwendet: So sind Sie nicht auf eine Serverinfrastruktur angewiesen. Allerdings unterstützt diese Möglichkeit nicht alle CSP-Funktionen.

Die Richtlinie wird als Folge von _Direktiven_ angegeben, die durch Semikolons getrennt sind. Jede Direktive steuert einen anderen Aspekt der Sicherheitsrichtlinie. Sie besteht aus einem Namen, gefolgt von einem Leerzeichen und einem Wert. Verschiedene Direktiven können unterschiedliche Syntaxregeln haben.

Betrachten Sie beispielsweise die folgende CSP:

```http
Content-Security-Policy: default-src 'self'; img-src 'self' example.com
```

Sie legt zwei Direktiven fest:

- Die Direktive `default-src` wird auf `'self'` gesetzt.
- Die Direktive `img-src` wird auf `'self' example.com` gesetzt.

![Eine CSP, aufgeteilt in ihre Direktiven.](csp-overview.svg)

Die erste Direktive, `default-src`, weist den Browser an, nur Ressourcen mit demselben Origin wie das Dokument zu laden, sofern nicht spezifischere Direktiven für andere Ressourcentypen eine andere Richtlinie festlegen. Die zweite Direktive, `img-src`, erlaubt das Laden von Bildern mit demselben Origin oder von `example.com`.

Im nächsten Abschnitt betrachten wir die Möglichkeiten zur Steuerung des Ladens von Ressourcen – die Hauptfunktion einer CSP.

## Laden von Ressourcen steuern

Mit einer CSP lässt sich steuern, welche Ressourcen ein Dokument laden darf. Dies wird vor allem zum Schutz vor Cross-Site-Scripting-Angriffen (XSS) verwendet.

In diesem Abschnitt sehen wir uns zunächst an, wie die Steuerung des Ladens von Ressourcen vor XSS schützen kann. Danach betrachten wir die Mittel, die CSP zur Steuerung geladener Ressourcen bietet. Abschließend beschreiben wir eine besonders empfohlene Strategie, die als „strikte CSP“ bezeichnet wird.

### XSS und das Laden von Ressourcen

Bei einem Cross-Site-Scripting-Angriff (XSS) können Angreifer eigenen Code im Kontext der angegriffenen Website ausführen. Dieser Code kann dann alles tun, was auch der eigene Code der Website tun könnte, beispielsweise:

- auf den Inhalt geladener Seiten der Website zugreifen oder ihn ändern
- auf Inhalte im lokalen Speicher zugreifen oder sie ändern
- HTTP-Anfragen mit den Anmeldedaten der Benutzer ausführen und sich dadurch als diese ausgeben oder auf sensible Daten zugreifen

Ein XSS-Angriff ist möglich, wenn eine Website Eingaben akzeptiert, die von Angreifern stammen könnten – beispielsweise URL-Parameter oder Kommentare zu einem Blogbeitrag – und sie ohne _Bereinigung_ in eine Seite einfügt. Bereinigung bedeutet hier, sicherzustellen, dass die Eingabe nicht als JavaScript ausgeführt werden kann.

Websites sollten sich vor XSS schützen, indem sie solche Eingaben bereinigen, bevor sie sie in eine Seite einfügen.

> [!NOTE]
> Eine CSP kann auf zwei verschiedene Arten zum Schutz vor XSS beitragen:
>
> - Sie kann dabei helfen sicherzustellen, dass Eingaben vor ihrer Verwendung im Client bereinigt werden. Dies behandeln wir später unter [Trusted Types vorschreiben](#trusted_types_vorschreiben).
> - Durch die Steuerung des Ladens von Ressourcen kann eine CSP eine zusätzliche Schutzschicht gegen XSS bieten und die Website auch dann schützen, wenn die Bereinigung fehlschlägt. Diesen XSS-Schutz behandeln wir in diesem Abschnitt.

Wenn die Bereinigung fehlschlägt, kann eingeschleuster schädlicher Code im Dokument verschiedene Formen annehmen, darunter:

- Ein {{htmlelement("script")}}-Tag, das auf eine schädliche Quelle verweist:

  ```html
  <script src="https://evil.example.com/hacker.js"></script>
  ```

- Ein `<script>`-Tag mit eingebettetem JavaScript:

  ```html
  <script>
    console.log("You've been hacked!");
  </script>
  ```

- Ein Inline-Event-Handler:

  ```html
  <img
    onmouseover="console.log(`You've been hacked!`)"
    src="thumbnail.jpg"
    alt="" />
  ```

- Eine `javascript:`-URL:

  ```html
  <iframe src="javascript:console.log(`You've been hacked!`)"></iframe>
  ```

- Ein String-Argument für eine unsichere API wie [`eval()`](/de/docs/Web/JavaScript/Reference/Global_Objects/eval):

  ```js
  eval("console.log(`You've been hacked!`)");
  ```

Durch die Steuerung des Ladens von Ressourcen kann eine CSP vor all diesen Formen schützen. Mit einer CSP können Sie:

- zulässige Quellen für JavaScript-Dateien und andere Ressourcen festlegen und so das Laden von `https://evil.example.com` verhindern
- Inline-Script-Tags deaktivieren
- nur Script-Tags mit dem richtigen {{Glossary("Nonce", "Nonce")}} oder Hash zulassen
- Inline-Event-Handler deaktivieren
- `javascript:`-URLs deaktivieren
- gefährliche APIs wie `eval()` deaktivieren

Im nächsten Abschnitt gehen wir auf die Möglichkeiten ein, die CSP dafür bietet.

> [!NOTE]
> Eine CSP ersetzt nicht die Bereinigung von Eingaben. Websites sollten Eingaben bereinigen _und_ eine CSP festlegen, um mehrere Schutzschichten gegen XSS zu schaffen.

### Fetch-Direktiven

Mit Fetch-Direktiven legen Sie fest, welche Ressourcen einer bestimmten Kategorie ein Dokument laden darf – etwa JavaScript, CSS-Stylesheets, Bilder oder Schriftarten.

Für verschiedene Ressourcentypen gibt es unterschiedliche Fetch-Direktiven. Beispielsweise:

- [`script-src`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src) legt zulässige Quellen für JavaScript fest.
- [`style-src`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/style-src) legt zulässige Quellen für CSS-Stylesheets fest.
- [`img-src`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/img-src) legt zulässige Quellen für Bilder fest.

Eine besondere Fetch-Direktive ist `default-src`. Sie legt eine Ersatzrichtlinie für alle Ressourcen fest, deren Direktiven nicht ausdrücklich aufgeführt sind.

Die vollständige Liste der Fetch-Direktiven finden Sie in der [Referenzdokumentation](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#fetch_directives).

Jede Fetch-Direktive enthält entweder allein das Schlüsselwort `'none'` oder einen oder mehrere durch Leerzeichen getrennte _Quellausdrücke_. Sind mehrere Quellausdrücke angegeben, ist eine Ressource zulässig, sobald einer der Ausdrücke sie erlaubt.

Die folgende CSP legt beispielsweise zwei Fetch-Direktiven fest:

- `default-src` erhält den einzelnen Quellausdruck `'self'`.
- `img-src` erhält zwei Quellausdrücke: `'self'` und `example.com`.

![CSP-Diagramm mit Quellausdrücken](csp-source-expressions.svg)

Das bewirkt Folgendes:

- Bilder müssen entweder denselben Origin wie das Dokument haben oder von `example.com` geladen werden.
- Alle anderen Ressourcen müssen denselben Origin wie das Dokument haben.

In den nächsten Abschnitten beschreiben wir einige Möglichkeiten, das Laden von Ressourcen mit Quellausdrücken zu steuern. Obwohl wir sie einzeln erläutern, lassen sich diese Ausdrücke im Allgemeinen kombinieren: Eine Fetch-Direktive kann beispielsweise sowohl Nonces als auch Hostnamen enthalten.

#### Ressourcen blockieren

Um einen Ressourcentyp vollständig zu blockieren, verwenden Sie das Schlüsselwort `'none'`. Die folgende Direktive blockiert beispielsweise alle {{htmlelement("object")}}- und {{htmlelement("embed")}}-Ressourcen:

```http
Content-Security-Policy: object-src 'none'
```

`'none'` kann innerhalb einer Direktive nicht mit anderen Methoden kombiniert werden. Werden neben `'none'` weitere Quellausdrücke angegeben, werden diese in der Praxis ignoriert.

#### Nonces

Ein `nonce` ist die empfohlene Methode, um das Laden von {{htmlelement("script")}}- und {{htmlelement("style")}}-Ressourcen einzuschränken.

Dazu erzeugt der Server für jede HTTP-Antwort einen zufälligen Wert und nimmt ihn in eine `script-src`- und/oder `style-src`-Direktive auf:

```http
Content-Security-Policy:
  script-src 'nonce-416d1177-4d12-4e3b-b7c9-f6c409789fb8'
```

Anschließend setzt der Server diesen Wert als Wert des Attributs `nonce` für alle `<script>`- und/oder `<style>`-Tags, die er in das Dokument aufnehmen möchte.

Der Browser vergleicht die beiden Werte und lädt die Ressource nur, wenn sie übereinstimmen. Selbst wenn Angreifer JavaScript in die Seite einschleusen können, kennen sie den Nonce nicht, den der Server verwenden wird. Der Browser verweigert daher die Ausführung des Scripts.

Damit dieser Ansatz funktioniert, darf es für Angreifer nicht möglich sein, den Nonce zu erraten.

**In der Praxis bedeutet das, dass der Nonce für jede HTTP-Antwort unterschiedlich und nicht vorhersagbar sein muss.**

Das bedeutet wiederum, dass der Server kein statisches HTML bereitstellen kann, da er jedes Mal einen neuen Nonce einfügen muss. Üblicherweise verwendet der Server dafür eine Template-Engine.

Sie sollten außerdem verhindern, dass gemeinsam genutzte [HTTP-Caches](/de/docs/Web/HTTP/Guides/Caching) – etwa CDNs oder Reverse-Proxys – Antworten mit einem Nonce speichern und erneut verwenden. Die HTTP-Caching-Spezifikationen verlangen von gemeinsam genutzten Caches nicht, Antworten mit einem CSP-Nonce als nicht zwischenspeicherbar zu behandeln. Eine zwischengespeicherte Antwort könnte daher mit demselben Nonce an mehrere Benutzer ausgeliefert werden. Angreifer könnten den Nonce dadurch erfahren und die Richtlinie umgehen. Setzen Sie bei Antworten mit Nonces den Header {{httpheader("Cache-Control")}} mit der Direktive [`private`](/de/docs/Web/HTTP/Reference/Headers/Cache-Control#private) (`Cache-Control: private`), um die gemeinsame Zwischenspeicherung zu verhindern. Anders als `no-store`, das die Zwischenspeicherung vollständig deaktiviert, erlaubt diese Einstellung weiterhin das Caching im Browser.

Der folgende Ausschnitt aus [Express](/de/docs/Learn_web_development/Extensions/Server-side/Express_Nodejs)-Code veranschaulicht das:

```js
function content(nonce) {
  return `
    <script nonce="${nonce}" src="/main.js"></script>
    <script nonce="${nonce}">console.log("hello!");</script>
    <h1>Hello world</h1> 
    `;
}

app.get("/", (req, res) => {
  const nonce = crypto.randomUUID();
  res.setHeader("Cache-Control", "private");
  res.setHeader("Content-Security-Policy", `script-src 'nonce-${nonce}'`);
  res.send(content(nonce));
});
```

Bei jeder Anfrage erzeugt der Server einen neuen Nonce und fügt ihn sowohl in die CSP als auch in die {{htmlelement("script")}}-Tags des zurückgegebenen Dokuments ein. Beachten Sie, dass der Server:

- für jede Anfrage einen neuen Nonce erzeugt
- Nonces sowohl für externe als auch für Inline-Scripts verwenden kann
- für alle `<script>`-Tags im Dokument denselben Nonce verwendet
- `Cache-Control: private` für die Antwort setzt

Wichtig ist, dass der Server die Nonces mithilfe einer Template-Verarbeitung einfügt und sie nicht einfach in alle `<script>`-Tags einsetzt. Andernfalls könnte er unbeabsichtigt auch Scripts, die von Angreifern eingeschleust wurden, mit Nonces versehen.

Nonces können nur für Elemente verwendet werden, die ein Attribut `nonce` besitzen – also nur für `<script>`- und `<style>`-Elemente.

#### Hashes

Fetch-Direktiven können auch einen Hash eines Scripts verwenden, um dessen Integrität sicherzustellen. Bei dieser Methode führt der Server folgende Schritte aus:

1. Er berechnet mit einer {{Glossary("hash_function", "Hashfunktion")}} – SHA-256, SHA-384 oder SHA-512 – einen Hash des Script-Inhalts.
2. Er kodiert das Ergebnis mit {{Glossary("Base64", "Base64")}}.
3. Er stellt eine Kennung für den verwendeten Hashalgorithmus voran: `sha256-`, `sha384-` oder `sha512-`.

Anschließend fügt er das Ergebnis der Direktive hinzu:

```http
Content-Security-Policy: script-src 'sha256-cd9827ad...'
```

Wenn der Browser das Dokument empfängt, berechnet er den Hash des Scripts, vergleicht ihn mit dem Wert aus dem Header und lädt das Script nur, wenn die Werte übereinstimmen.

Damit diese Methode für externe Scripts funktioniert, müssen sie außerdem das Attribut [`integrity`](/de/docs/Web/HTML/Reference/Elements/script#integrity) enthalten.

Der folgende Ausschnitt aus Express-Code veranschaulicht das:

```js
const hash1 = "sha256-ex2O7MWOzfczthhKm6azheryNVoERSFrPrdvxRtP8DI=";
const hash2 = "sha256-H/eahVJiG1zBXPQyXX0V6oaxkfiBdmanvfG9eZWSuEc=";

const csp = `script-src '${hash1}' '${hash2}'`;
const content = `
  <script src="./main.js" integrity="${hash2}"></script>
  <script>console.log("hello!");</script>
    <h1>Hello world</h1> 
    `;

app.get("/", (req, res) => {
  res.setHeader("Content-Security-Policy", csp);
  res.send(content);
});
```

Beachten Sie:

- Für jedes Script im Dokument gibt es einen eigenen Hash.
- Für das externe Script „main.js“ geben wir zusätzlich das Attribut `integrity` mit demselben Wert an.
- Anders als im Beispiel mit Nonces können sowohl die CSP als auch der Inhalt statisch sein, da die Hashes gleich bleiben. Hashbasierte Richtlinien eignen sich daher besser für statische Seiten oder Websites, die auf clientseitiges Rendering setzen.

> [!NOTE]
> CSP kann Hashes nicht nur verwenden, um Scripts zuzulassen, sondern auch, um die von einem Dokument geladenen Scripts zu erfassen.
> Enthält die Direktive, die Scripts steuert – beispielsweise `script-src` –, eines der Schlüsselwörter `'report-sha256'`, `'report-sha384'` oder `'report-sha512'`, sendet der Browser für jedes vom Dokument geladene Script einen Bericht. Dieser enthält die URL des Scripts und einen mit dem angegebenen Algorithmus berechneten Hash seines Inhalts.
> Diese Schlüsselwörter haben keinen Einfluss darauf, ob Scripts geladen oder ausgeführt werden.
> Weitere Informationen finden Sie unter [Scripts mit Hash-Berichten überwachen](#scripts_mit_hash-berichten_überwachen).

#### Schemabasierte Richtlinien

Fetch-Direktiven können ein Schema wie `https:` aufführen, um Ressourcen zu erlauben, die über dieses Schema bereitgestellt werden. So kann eine Richtlinie beispielsweise HTTPS für das Laden aller Ressourcen vorschreiben:

```http
Content-Security-Policy: default-src https:
```

#### Standortbasierte Richtlinien

Fetch-Direktiven können das Laden von Ressourcen anhand ihres Standorts steuern.

Das Schlüsselwort `'self'` erlaubt Ressourcen mit demselben Origin wie das Dokument:

```http
Content-Security-Policy: img-src 'self'
```

Sie können auch einen oder mehrere Hostnamen angeben, gegebenenfalls mit Wildcards. Dann sind nur Ressourcen zulässig, die von diesen Hosts bereitgestellt werden. Dies kann beispielsweise verwendet werden, um Inhalte von einem vertrauenswürdigen CDN zuzulassen.

```http
Content-Security-Policy: img-src *.example.org
```

Sie können mehrere Standorte angeben. Die folgende Direktive erlaubt nur Bilder, die denselben Origin wie das aktuelle Dokument haben, von einer Subdomain von „example.org“ oder von „example.com“ bereitgestellt werden:

```http
Content-Security-Policy: img-src 'self' *.example.org  example.com
```

#### Inline-JavaScript

Wenn eine CSP eine `default-src`- oder `script-src`-Direktive enthält, darf Inline-JavaScript nur ausgeführt werden, wenn zusätzliche Maßnahmen es ausdrücklich erlauben. Dazu gehören:

- JavaScript innerhalb eines `<script>`-Elements auf der Seite:

  ```html
  <script>
    console.log("Hello from an inline script");
  </script>
  ```

- JavaScript in einem Inline-Event-Handler-Attribut:

  ```html
  <img src="x" onerror="console.log('Hello from an inline event handler')" />
  ```

- JavaScript in einer `javascript:`-URL:

  ```html
  <a href="javascript:console.log('Hello from a javascript: URL')">Click me</a>
  ```

Mit dem Schlüsselwort `unsafe-inline` lässt sich diese Einschränkung aufheben. Die folgende Direktive verlangt beispielsweise, dass alle Ressourcen denselben Origin haben, erlaubt aber Inline-JavaScript:

```http example-bad
Content-Security-Policy: default-src 'self' 'unsafe-inline'
```

> [!WARNING]
> Entwickler sollten `'unsafe-inline'` vermeiden, da es einen großen Teil des Zwecks einer CSP zunichtemacht. Inline-JavaScript ist einer der häufigsten Wege für XSS-Angriffe. Zu den grundlegenden Zielen einer CSP gehört es, seine unkontrollierte Verwendung zu verhindern.

Inline-`<script>`-Elemente sind zulässig, wenn sie wie oben beschrieben durch einen Nonce oder einen Hash geschützt sind.

Enthält eine Direktive Nonce- oder Hash-Ausdrücke, ignorieren Browser das Schlüsselwort `unsafe-inline`.

#### `eval()` und ähnliche APIs

Wie bei Inline-JavaScript gilt: Wenn eine CSP eine `default-src`- oder `script-src`-Direktive enthält, dürfen `eval()` und ähnliche APIs nicht ausgeführt werden. Dazu gehören unter anderem:

- [`eval()`](/de/docs/Web/JavaScript/Reference/Global_Objects/eval) selbst:

  ```js
  eval('console.log("hello from eval()")');
  ```

- Der Konstruktor {{jsxref("Function/Function()", "Function()")}}:

  ```js
  const sum = new Function("a", "b", "return a + b");
  ```

- Das String-Argument von [`setTimeout()`](/de/docs/Web/API/Window/setTimeout) und [`setInterval()`](/de/docs/Web/API/Window/setInterval):

  ```js
  setTimeout("console.log('hello from setTimeout')", 1);
  ```

Das Schlüsselwort `unsafe-eval` kann dieses Verhalten aufheben. Wie bei `unsafe-inline` gilt aus denselben Gründen: **Entwickler sollten `unsafe-eval` vermeiden**.

Manchmal ist es schwierig, Verwendungen von `eval()` und den anderen Methoden zu entfernen. In solchen Fällen kann die [Trusted Types API](/de/docs/Web/API/Trusted_Types_API) die Verwendung sicherer machen, indem sie sicherstellt, dass die Eingabe einer festgelegten Richtlinie entspricht.
Um das Verhalten in diesem Fall aufzuheben, sollte das Schlüsselwort `trusted-types-eval` verwendet werden.
Anders als `unsafe-inline` hebt es die Einschränkung nur in Browsern auf, die Trusted Types unterstützen und in denen sie aktiviert sind. In Browsern ohne Unterstützung für Trusted Types bleiben die Methoden somit blockiert.

Anders als `unsafe-inline` wirkt das Schlüsselwort `unsafe-eval` auch in einer Direktive, die Nonce- oder Hash-Ausdrücke enthält.

### Strikte CSP

Um das Laden von Scripts als Schutzmaßnahme gegen XSS zu steuern, wird empfohlen, [Nonce-](#nonces) oder [hashbasierte](#hashes) Fetch-Direktiven zu verwenden. Dies wird als _strikte CSP_ bezeichnet. Eine solche CSP hat gegenüber einer standortbasierten CSP – meist _Allowlist-CSP_ genannt – zwei wesentliche Vorteile:

- Allowlist-CSPs lassen sich schwer korrekt konfigurieren. Häufig erlauben Richtlinien unbeabsichtigt unsichere Domains und bieten dadurch keinen wirksamen Schutz vor XSS (siehe [CSP Is Dead, Long Live CSP! On the Insecurity of Whitelists and the Future of Content Security Policy](https://dl.acm.org/doi/pdf/10.1145/2976749.2978363)).
- Allowlist-CSPs können sehr umfangreich und schwer zu pflegen sein, insbesondere wenn Scripts verwendet werden, über die Sie keine Kontrolle haben. Laut [How I learned to stop worrying and love the Content Security Policy](https://www.netlify.com/blog/general-availability-content-security-policy-csp-nonce-integration/) sollen Entwickler allein für die Einbindung von Google Analytics 187 Google-Domains zur Allowlist hinzufügen.

Eine Nonce-basierte strikte CSP sieht so aus:

```http
Content-Security-Policy:
  script-src 'nonce-{RANDOM}';
  object-src 'none';
  base-uri 'none';
```

In dieser CSP:

- verwenden wir Nonces, um zu steuern, welche JavaScript-Ressourcen geladen werden dürfen
- blockieren wir alle Object-Einbettungen
- blockieren wir jede Verwendung des `<base>`-Elements zum Festlegen einer Basis-URI

Eine hashbasierte strikte CSP ist identisch, verwendet aber Hashes anstelle von Nonces:

```http
Content-Security-Policy:
  script-src 'sha256-{HASHED_SCRIPT}';
  object-src 'none';
  base-uri 'none';
```

Nonce-basierte Direktiven sind leichter zu pflegen, wenn Sie Antworten einschließlich ihres Inhalts dynamisch erzeugen können. Andernfalls müssen Sie hashbasierte Direktiven verwenden. Deren Nachteil ist, dass Sie den Hash bei jeder Änderung am Script-Inhalt neu berechnen und in der Richtlinie aktualisieren müssen.

#### Das Schlüsselwort `strict-dynamic`

Wie oben gezeigt, ist eine strikte CSP schwer umzusetzen, wenn Sie Scripts verwenden, über die Sie keine Kontrolle haben. Lädt ein Script eines Drittanbieters weitere Scripts oder verwendet es Inline-Scripts, scheitert dies, weil das Drittanbieter-Script den Nonce oder Hash nicht weitergibt.

Das Schlüsselwort `strict-dynamic` soll dieses Problem lösen. Es kann in eine Fetch-Direktive aufgenommen werden und bewirkt Folgendes: Hat ein Script einen Nonce oder Hash, darf es weitere Scripts laden, die selbst weder Nonces noch Hashes besitzen. Das einem Script durch einen Nonce oder Hash gewährte Vertrauen wird also an die von ihm geladenen Scripts weitergegeben – und ebenso an Scripts, die diese wiederum laden.

Betrachten Sie beispielsweise ein Dokument wie dieses:

```html
<html lang="en-US">
  <head>
    <script
      src="./main.js"
      integrity="sha256-gEh1+8U9S1vkEuQSmmUMTZjyNSu5tIoECP4UXIEjMTk="></script>
  </head>
  <body>
    <h1>Example page!</h1>
  </body>
</html>
```

Es enthält das Script „main.js“, das ein weiteres Script namens „main2.js“ erstellt und hinzufügt:

```js
console.log("hello");

const scriptElement = document.createElement("script");
scriptElement.src = `main2.js`;

document.head.appendChild(scriptElement);
```

Wir stellen das Dokument mit folgender CSP bereit:

```http
Content-Security-Policy:
  script-src 'sha256-gEh1+8U9S1vkEuQSmmUMTZjyNSu5tIoECP4UXIEjMTk='
```

Das Script „main.js“ darf geladen werden, da sein Hash mit dem Wert in der CSP übereinstimmt. Sein Versuch, „main2.js“ zu laden, schlägt jedoch fehl.

Wenn wir der CSP `'strict-dynamic'` hinzufügen, darf „main.js“ auch „main2.js“ laden:

```http
Content-Security-Policy:
  script-src 'sha256-gEh1+8U9S1vkEuQSmmUMTZjyNSu5tIoECP4UXIEjMTk='
  'strict-dynamic'
```

Das Schlüsselwort `'strict-dynamic'` erleichtert die Erstellung und Pflege Nonce- oder hashbasierter CSPs erheblich, insbesondere wenn eine Website Drittanbieter-Scripts verwendet. Es verringert allerdings die Sicherheit Ihrer CSP: Wenn die eingebundenen Scripts `<script>`-Elemente auf Grundlage potenzieller XSS-Quellen erstellen, schützt die CSP nicht davor.

#### Inline-JavaScript und `eval()` umgestalten

Wie oben beschrieben, ist Inline-JavaScript in einer CSP standardmäßig nicht erlaubt. Mit Nonces oder Hashes können Entwickler Inline-`<script>`-Tags verwenden. Andere nicht erlaubte Muster müssen Sie jedoch durch Umgestaltung des Codes entfernen, darunter Inline-Event-Handler, `javascript:`-URLs und Verwendungen von `eval()`. Inline-Event-Handler sollten beispielsweise in der Regel durch Aufrufe von [`addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener) ersetzt werden:

```html example-bad
<p onclick="console.log('Hello from an inline event handler')">click me</p>
```

```html
<!-- served with the following CSP:
 `script-src 'sha256-AjYfua7yQhrSlg807yyeaggxQ7rP9Lu0Odz7MZv8cL0='`
 -->
<p id="hello">click me</p>
<script>
  const hello = document.querySelector("#hello");
  hello.addEventListener("click", () => {
    console.log("Hello from an inline script");
  });
</script>
```

## Schutz vor Clickjacking

Mit der Direktive [`frame-ancestors`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors) können Sie steuern, welche Dokumente – falls überhaupt – dieses Dokument in einen verschachtelten Browsing-Kontext wie ein {{htmlelement("iframe")}} einbetten dürfen. Dies schützt wirksam vor Clickjacking-Angriffen, da diese darauf angewiesen sind, die angegriffene Website in eine von Angreifern kontrollierte Website einzubetten.

Die Syntax von `frame-ancestors` ist eine Teilmenge der Syntax von Fetch-Direktiven: Sie können entweder allein das Schlüsselwort `'none'` oder einen oder mehrere Quellausdrücke angeben. Als Quellausdrücke sind jedoch nur Schemas, Hostnamen oder das Schlüsselwort `'self'` zulässig.

Wenn Ihre Website nicht eingebettet werden muss, sollten Sie `frame-ancestors` auf `'none'` setzen:

```http
Content-Security-Policy: frame-ancestors 'none'
```

Diese Direktive ist ein flexiblerer Ersatz für den Header {{httpheader("X-Frame-Options")}}.

## Unsichere Anfragen auf HTTPS umstellen

Webentwicklern wird dringend empfohlen, sämtliche Inhalte über HTTPS bereitzustellen. Bei der Umstellung einer Website auf HTTPS kommt es manchmal vor, dass das Hauptdokument bereits über HTTPS bereitgestellt wird, seine Ressourcen aber noch über HTTP geladen werden, beispielsweise durch folgendes Markup:

```html
<script src="http://example.org/my-cat.js"></script>
```

Dies wird als _Mixed Content_ bezeichnet. Unsichere Ressourcen schwächen den Schutz durch HTTPS erheblich. Nach dem von Browsern implementierten [Mixed-Content-Algorithmus](/de/docs/Web/Security/Defenses/Mixed_content) werden unsichere Ressourcen eines über HTTPS bereitgestellten Dokuments als „aktualisierbare Inhalte“ oder „blockierbare Inhalte“ eingestuft. Aktualisierbare Inhalte werden auf HTTPS umgestellt; blockierbare Inhalte werden blockiert, wodurch die Seite möglicherweise nicht mehr richtig funktioniert.

Die endgültige Lösung für Mixed Content besteht darin, alle Ressourcen über HTTPS zu laden. Selbst wenn eine Website tatsächlich alle Inhalte über HTTPS bereitstellen kann, kann es für Entwickler jedoch sehr schwierig oder – bei archivierten Inhalten – praktisch unmöglich sein, sämtliche URLs für das Laden von Ressourcen umzuschreiben.

Die Direktive [`upgrade-insecure-requests`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/upgrade-insecure-requests) soll dieses Problem lösen. Sie hat keinen Wert: Um sie zu setzen, geben Sie lediglich ihren Namen an:

```http
Content-Security-Policy: upgrade-insecure-requests
```

Ist diese Direktive für ein Dokument gesetzt, stellt der Browser HTTP-URLs in den folgenden Fällen automatisch auf HTTPS um:

- Anfragen zum Laden von Ressourcen wie Bildern, Scripts oder Schriftarten
- Navigationsanfragen, etwa zu Linkzielen, die denselben Origin wie das Dokument haben
- Navigationsanfragen in verschachtelten Browsing-Kontexten wie iframes
- Formularübermittlungen

Navigationsanfragen auf oberster Ebene zu einem anderen Origin werden dagegen nicht umgestellt.

Angenommen, das Dokument unter `https://example.org` wird mit einer CSP bereitgestellt, die die Direktive `upgrade-insecure-requests` enthält, und das Dokument enthält folgendes Markup:

```html
<script src="http://example.org/my-cat.js"></script>
<script src="http://not-example.org/another-cat.js"></script>
```

Der Browser stellt beide Anfragen automatisch auf HTTPS um.

Angenommen, das Dokument enthält außerdem Folgendes:

```html
<a href="http://example.org/more-cats">See some more cats!</a>
<a href="http://not-example.org/even-more-cats">More cats, on another site!</a>
```

Der Browser stellt den ersten Link auf HTTPS um, den zweiten jedoch nicht, da dieser zu einem anderen Origin führt.

Diese Direktive ersetzt nicht den Header {{httpheader("Strict-Transport-Security")}} (auch HSTS genannt), da sie externe Links zu einer Website nicht umstellt. Websites sollten sowohl diese Direktive als auch den Header `Strict-Transport-Security` verwenden.

## Trusted Types vorschreiben

Mit den Direktiven [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) und [`trusted-types`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/trusted-types) können Sie clientseitige [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) abwehren. Sie stellen sicher, dass jede Eingabe eine Transformation durchlaufen hat, die sie sicher macht, bevor sie an eine Webplattform-API übergeben wird, die sie andernfalls als Code ausführen könnte.
Mit den Direktiven [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) und [`trusted-types`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/trusted-types) lässt sich die Verwendung der [Trusted Types API](/de/docs/Web/API/Trusted_Types_API) erzwingen.
So können Sie clientseitige [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) abwehren, indem Sie vorschreiben, dass jede Eingabe eine Transformationsfunktion durchlaufen muss. Dadurch besteht die Möglichkeit, sie sicher zu machen, bevor sie an eine Webplattform-API übergeben wird, die sie andernfalls als Code ausführen könnte.

### Injection Sinks und Bereinigung

Einige Webplattform-APIs werden als _Injection Sinks_ bezeichnet. Diese APIs können Eingaben entgegennehmen, meist in Form eines Strings, und sie als Code interpretieren. In diesem Leitfaden haben wir bereits `eval()` kennengelernt; es gibt jedoch viele weitere Injection Sinks, etwa [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) und [`Document.write()`](/de/docs/Web/API/Document/write).

Wenn Angreifer Ihrer Website speziell präparierte Eingaben liefern können und Ihre Website diese an einen solchen Injection Sink übergibt, können sie schädlichen Code ausführen.

Einige Injection Sinks wie `eval()` lassen sich nur sehr schwer sicher verwenden. Wie bereits beschrieben, [blockiert eine CSP sie üblicherweise vollständig](#eval_and_similar_apis). Andere können sicherer gemacht werden, indem unsichere Bestandteile aus den Eingaben entfernt werden. Dieses Verfahren wird als [_Bereinigung_](/de/docs/Web/Security/Attacks/XSS#sanitization) bezeichnet.

### Die Trusted Types API

Mit der [Trusted Types API](/de/docs/Web/API/Trusted_Types_API) können Sie statt Strings _Trusted Types_ an Injection Sinks übergeben. Trusted Types sind Objekte, die entstehen, wenn potenziell gefährliche Eingaben eine Transformationsfunktion durchlaufen. Diese Transformation bereinigt die Eingabe üblicherweise, indem sie Bestandteile entfernt, die eine Ausführung als Code ermöglichen könnten, beispielsweise {{htmlelement("script")}}-Tags.

Standardmäßig kann Ihr Code wählen, ob er Trusted Types oder unbereinigte Strings an Injection Sinks übergibt. Wenn Ihre CSP jedoch die Direktive [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) mit dem Wert `'script'` enthält, erlaubt der Browser Ihrer Website nur noch die Übergabe von Trusted Types an Injection Sinks. Der folgende Code löst beispielsweise eine Ausnahme aus:

```js example-bad
const possiblyXSS = "<p>I might be XSS</p>";
const target = document.querySelector("#target");

target.innerHTML = possiblyXSS;
// Will throw an exception if `require-trusted-types-for` is set
```

Trusted-Type-Objekte werden mithilfe eines benutzerdefinierten _Richtlinienobjekts_ erstellt. Ihr Code kann jede Art von Richtlinienobjekt erstellen – auch eines, dessen Transformationsfunktion die Eingabe gar nicht bereinigt und daher keinen Schutz bietet. Um dieses Risiko zu verringern, können Sie die Direktive [`trusted-types`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/trusted-types) verwenden. Sie führt die Namen zulässiger Richtlinien auf; der Browser erlaubt dann nur die Verwendung dieser benannten Richtlinien.

## Ihre Richtlinie testen

Um die Einführung zu erleichtern, kann eine CSP im Report-Only-Modus bereitgestellt werden.
Die Richtlinie wird dabei nicht durchgesetzt, Verstöße werden jedoch an den in der Richtlinie angegebenen Reporting-Endpunkt gesendet. Mit einem Report-Only-Header können Sie außerdem eine künftige Version einer Richtlinie testen, ohne sie tatsächlich einzuführen.

Sie können Ihre Richtlinie mit dem HTTP-Header {{HTTPHeader("Content-Security-Policy-Report-Only")}} angeben:

```http
Content-Security-Policy-Report-Only: policy
```

Wenn eine Antwort sowohl einen {{HTTPHeader("Content-Security-Policy-Report-Only")}}-Header als auch einen {{HTTPHeader("Content-Security-Policy")}}-Header enthält, werden beide Richtlinien berücksichtigt.
Die im `Content-Security-Policy`-Header angegebene Richtlinie wird durchgesetzt; die Richtlinie im `Content-Security-Policy-Report-Only`-Header erzeugt Berichte, wird aber nicht durchgesetzt.

Anders als eine gewöhnliche Content Security Policy kann eine Report-Only-Richtlinie nicht über ein `<meta>`-Element übermittelt werden.

### Berichte über Verstöße

Die empfohlene Methode zum Melden von CSP-Verstößen ist die [Reporting API](/de/docs/Web/API/Reporting_API): Sie deklarieren Endpunkte in {{HTTPHeader("Reporting-Endpoints")}} und bestimmen einen davon mit der Direktive {{CSP("report-to")}} im `Content-Security-Policy`-Header als Ziel für CSP-Berichte.

> [!WARNING]
> Sie können auch die CSP-Direktive {{CSP("report-uri")}} verwenden, um eine Ziel-URL für Berichte über CSP-Verstöße anzugeben.
> Dabei wird über eine `POST`-Anfrage mit einem {{HTTPHeader("Content-Type")}} von `application/csp-report` ein JSON-Bericht in einem etwas anderen Format gesendet.
> Dieser Ansatz ist veraltet. Sie sollten jedoch beide Direktiven angeben, bis {{CSP("report-to")}} von allen Browsern unterstützt wird.
> Weitere Informationen zu diesem Ansatz finden Sie unter {{CSP("report-uri")}}.

Ein Server kann Clients mit dem HTTP-Response-Header {{HTTPHeader("Reporting-Endpoints")}} mitteilen, wohin sie Berichte senden sollen.
Dieser Header definiert eine oder mehrere Endpunkt-URLs als durch Kommas getrennte Liste.
Um beispielsweise einen Reporting-Endpunkt namens `csp-endpoint` zu definieren, der Berichte unter `https://example.com/csp-reports` entgegennimmt, könnte der Response-Header des Servers so aussehen:

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
```

Wenn Sie mehrere Endpunkte für unterschiedliche Arten von Berichten benötigen, geben Sie diese wie folgt an:

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports",
                     hpkp-endpoint="https://example.com/hpkp-reports"
```

Anschließend können Sie mit der Direktive {{CSP("report-to")}} im `Content-Security-Policy`-Header festlegen, welcher der definierten Endpunkte für Berichte verwendet werden soll.
Um beispielsweise Berichte über CSP-Verstöße bei `default-src` an `https://example.com/csp-reports` zu senden, könnten Sie folgende Response-Header verwenden:

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
Content-Security-Policy: default-src 'self'; report-to csp-endpoint
```

Bei einem CSP-Verstoß sendet der Browser den Bericht als JSON-Objekt über eine HTTP-{{httpmethod("POST")}}-Anfrage an den angegebenen Endpunkt. Der {{HTTPHeader("Content-Type")}} lautet `application/reports+json`.
Der Bericht ist eine serialisierte Form des Objekts [`CSPViolationReport`](/de/docs/Web/API/CSPViolationReport) und enthält eine Eigenschaft `type` mit dem Wert `"csp-violation"`.

Ein typisches Objekt könnte so aussehen:

```json
{
  "age": 53531,
  "body": {
    "blockedURL": "inline",
    "columnNumber": 39,
    "disposition": "enforce",
    "documentURL": "https://example.com/csp-report",
    "effectiveDirective": "script-src-elem",
    "lineNumber": 121,
    "originalPolicy": "default-src 'self'; report-to csp-endpoint-name",
    "referrer": "https://www.google.com/",
    "sample": "console.log(\"lo\")",
    "sourceFile": "https://example.com/csp-report",
    "statusCode": 200
  },
  "type": "csp-violation",
  "url": "https://example.com/csp-report",
  "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/127.0.0.0 Safari/537.36"
}
```

Sie müssen einen Server einrichten, der Berichte mit dem angegebenen JSON-Format und Content-Type entgegennimmt.
Der Server kann die eingehenden Berichte anschließend auf eine Weise speichern oder verarbeiten, die Ihren Anforderungen entspricht.

## Scripts mit Hash-Berichten überwachen

CSP kann Ihnen auch dabei helfen, die externen Scripts zu erfassen, die ein Dokument lädt. Wenn eine Richtlinie eines der Schlüsselwörter `'report-sha256'`, `'report-sha384'` oder `'report-sha512'` enthält, sendet der Browser für jedes geladene Script einen Bericht mit dessen URL und einem Hash seines Inhalts – auch wenn das Script nicht gegen die Richtlinie verstößt. Da sich der Hash eines Scripts bei jeder Änderung seines Inhalts ändert, können Sie so Änderungen an den Scripts erkennen, die Ihre Website verwendet.

Um Hash-Berichte zu aktivieren, fügen Sie eines der Schlüsselwörter `'report-sha*'` der Direktive hinzu, die externe Scripts in Ihrer Richtlinie steuert: {{CSP("script-src-elem")}}, falls vorhanden, andernfalls {{CSP("script-src")}} oder als letzte Möglichkeit {{CSP("default-src")}}. Sind in dieser Direktive mehrere dieser Schlüsselwörter angegeben, wählt der Browser für die Hashberechnung den stärksten Algorithmus: SHA-512 hat Vorrang vor SHA-384 und SHA-384 vor SHA-256.

Hash-Berichte werden nur für Scripts erzeugt. Wenn Sie `default-src` ein Schlüsselwort `'report-sha*'` hinzufügen, werden keine Berichte für Bilder, Stylesheets, Schriftarten oder andere Ressourcen erzeugt, die keine Scripts sind. Auch Inline-Scripts und Event-Handler erzeugen keine Hash-Berichte.

Definieren Sie wie bei [Berichten über Verstöße](#berichte_über_verstöße) einen Endpunkt in {{HTTPHeader("Reporting-Endpoints")}} und wählen Sie ihn mit der Direktive {{CSP("report-to")}} aus. Beispiel:

```http
Reporting-Endpoints: csp-endpoint="https://example.com/reports"
Content-Security-Policy: script-src 'self' 'report-sha256'; report-to csp-endpoint
```

Diese Richtlinie erlaubt Scripts mit demselben Origin und aktiviert SHA-256-Hash-Berichte für externe Scripts. Das Schlüsselwort `'report-sha256'` hat keinen Einfluss darauf, ob Scripts geladen oder ausgeführt werden: Sie werden durch `'self'` zugelassen. Damit Hash-Berichte funktionieren, benötigen Scripts kein Attribut [`integrity`](/de/docs/Web/HTML/Reference/Elements/script#integrity).

Berichte über Verstöße gegen diese Richtlinie werden an denselben Endpunkt gesendet. Ihr Server kann die beiden Berichtsarten anhand ihres `type` unterscheiden: `"csp-hash"` für Hash-Berichte und `"csp-violation"` für Berichte über Verstöße.

Wenn ein Dokument unter `https://example.com/` ein Script unter `https://example.com/main.js` lädt, reiht der Browser einen Bericht mit dem Typ `"csp-hash"` zum Senden ein. Er sendet Berichte in einer HTTP-{{HTTPMethod("POST")}}-Anfrage mit einem {{HTTPHeader("Content-Type")}} von `application/reports+json` an `https://example.com/reports`. Der Anfragetext ist ein JSON-Array von Berichten. Ein Anfragetext mit einem Hash-Bericht könnte so aussehen:

```json
[
  {
    "age": 12,
    "type": "csp-hash",
    "url": "https://example.com/",
    "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/133.0.0.0 Safari/537.36",
    "body": {
      "documentURL": "https://example.com/",
      "subresourceURL": "https://example.com/main.js",
      "hash": "sha256-1XF/E08XndkoxwN6eIa5J89hYn3OVZ/UyB8BrU5jgzk=",
      "type": "subresource",
      "destination": "script"
    }
  }
]
```

Das Feld `url` des Berichts bezeichnet das Dokument, das das Script geladen hat. Sein Feld `body` enthält:

- `documentURL`: Die URL des Dokuments, das das Script geladen hat.
- `subresourceURL`: Die URL des Scripts.
- `hash`: Die Kennung des Algorithmus, gefolgt von `-` und dem Base64-kodierten Hash des Script-Inhalts.
- `type`: Die Art der Ressource, für die der Hash berechnet wurde. Der Wert ist immer `"subresource"`.
- `destination`: Die [destination](/de/docs/Web/API/Request/destination) der Anfrage, in diesem Beispiel `"script"`.

Der Hash wird für Scripts mit demselben Origin sowie für mit [CORS](/de/docs/Web/HTTP/Guides/CORS) abgerufene Cross-Origin-Scripts aufgenommen. Für ein ohne CORS geladenes Cross-Origin-Script wird ebenfalls ein Bericht erzeugt, `hash` ist dann jedoch ein leerer String. Um Hashes für Cross-Origin-Scripts zu erhalten, fügen Sie dem {{htmlelement("script")}}-Element das Attribut [`crossorigin`](/de/docs/Web/HTML/Reference/Elements/script#crossorigin) hinzu und konfigurieren Sie den Server, der das Script bereitstellt, so, dass er CORS-Anfragen von Ihrer Website erlaubt.

Hash-Berichte werden ausschließlich an den Reporting-Endpunkt gesendet: Scripts auf der Seite können sie weder mit [`ReportingObserver`](/de/docs/Web/API/ReportingObserver) noch über das Ereignis [`securitypolicyviolation`](/de/docs/Web/API/Element/securitypolicyviolation_event) beobachten. Sie können auch nicht über {{CSP("report-uri")}} gesendet werden.

Sie können die Schlüsselwörter `'report-sha*'` auch in einer {{HTTPHeader("Content-Security-Policy-Report-Only")}}-Richtlinie verwenden. So können Sie die von einem Dokument geladenen Scripts erfassen, ohne die Richtlinie durchzusetzen.

## Siehe auch

- [CSP-Fehler und -Warnungen](/de/docs/Web/HTTP/Guides/CSP/Errors)
- [Cross-Site-Scripting mit einer strikten Content Security Policy eindämmen](https://web.dev/articles/strict-csp) auf web.dev (2024)
- [Content Security Policy: Ein erfolgreiches Durcheinander zwischen Härtung und Risikominderung](https://infocondb.org/con/locomocosec/locomocosec-2019/content-security-policy-a-successful-mess-between-hardening-and-mitigation)
- [Content Security Policy – Spickzettel](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) auf owasp.org
- [CSP Evaluator](https://csp-evaluator.withgoogle.com/)
