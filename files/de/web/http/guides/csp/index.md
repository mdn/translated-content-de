---
title: Content Security Policy (CSP)
slug: Web/HTTP/Guides/CSP
l10n:
  sourceCommit: 4c2dd661f375a02207fb78c49b876193224b400b
---

**Content Security Policy** (CSP) ist eine Sicherheitsfunktion, die dazu beiträgt, bestimmte Arten von Sicherheitsrisiken zu verhindern oder zu verringern. Sie besteht aus einer Reihe von Anweisungen, die eine Website an einen Browser übermittelt. Diese Anweisungen schränken ein, was der Code der Website tun darf.

Der wichtigste Anwendungsfall für CSP ist die Steuerung der Ressourcen, die ein Dokument laden darf, insbesondere JavaScript-Ressourcen. Dies dient vor allem dem Schutz vor {{Glossary("cross-site_scripting", "Cross-Site-Scripting")}}-Angriffen (XSS), bei denen Angreifer bösartigen Code in die Website eines Opfers einschleusen können.

Eine CSP kann auch anderen Zwecken dienen, etwa dem Schutz vor [Clickjacking](/de/docs/Web/Security/Attacks/Clickjacking) und der Sicherstellung, dass die Seiten einer Website über HTTPS geladen werden.

In diesem Leitfaden beschreiben wir zunächst, wie eine CSP an einen Browser übermittelt wird und wie sie grundsätzlich aufgebaut ist.

Anschließend erläutern wir, wie Sie mit einer CSP:

1. [steuern, welche Ressourcen geladen werden](#steuern_des_ladens_von_ressourcen), um vor XSS zu schützen.
2. [das Einbetten einschränken](#schutz_vor_clickjacking), um vor Clickjacking zu schützen.
3. [unsichere Anfragen auf HTTPS umstellen](#unsichere_anfragen_auf_https_umstellen), damit möglichst alle Ressourcen über HTTPS bereitgestellt werden.
4. [die Verwendung von Trusted Types vorschreiben](#trusted_types_vorschreiben), um clientseitige XSS-Angriffe abzuwehren.

Die verschiedenen Anwendungsfälle sind voneinander unabhängig: Wenn Sie beispielsweise einen Schutz vor Clickjacking, aber keine XSS-Abwehr hinzufügen möchten, können Sie nur die dafür erforderlichen Direktiven festlegen.

Abschließend beschreiben wir [Strategien für die Einführung einer CSP](#ihre_richtlinie_testen) und Werkzeuge, die diesen Prozess erleichtern.

## CSP im Überblick

Eine CSP sollte im {{httpheader("Content-Security-Policy")}}-Antwort-Header an den Browser übermittelt werden. Er sollte für alle Antworten auf alle Anfragen gesetzt werden, nicht nur für das Hauptdokument.

Sie können eine CSP auch über das Attribut [`http-equiv`](/de/docs/Web/HTML/Reference/Elements/meta/http-equiv) des {{htmlelement("meta")}}-Elements Ihres Dokuments festlegen. Das ist für manche Anwendungsfälle nützlich, etwa für eine clientseitig gerenderte {{Glossary("SPA", "Single-Page-App")}}, die nur statische Ressourcen verwendet: So müssen Sie sich nicht auf eine Serverinfrastruktur verlassen. Diese Möglichkeit unterstützt allerdings nicht alle CSP-Funktionen.

Die Richtlinie besteht aus einer Reihe von _Direktiven_, die durch Semikolons getrennt sind. Jede Direktive steuert einen anderen Aspekt der Sicherheitsrichtlinie. Sie besteht aus einem Namen, einem Leerzeichen und einem Wert. Unterschiedliche Direktiven können unterschiedliche Syntaxregeln haben.

Betrachten Sie beispielsweise diese CSP:

```http
Content-Security-Policy: default-src 'self'; img-src 'self' example.com
```

Sie legt zwei Direktiven fest:

- Die Direktive `default-src` wird auf `'self'` gesetzt.
- Die Direktive `img-src` wird auf `'self' example.com` gesetzt.

![Eine CSP, aufgeteilt in ihre Direktiven.](csp-overview.svg)

Die erste Direktive, `default-src`, weist den Browser an, nur Ressourcen zu laden, die denselben Origin wie das Dokument haben, sofern keine spezifischere Direktive für einen Ressourcentyp eine andere Richtlinie festlegt. Die zweite Direktive, `img-src`, erlaubt dem Browser, Bilder mit demselben Origin oder von `example.com` zu laden.

Im nächsten Abschnitt betrachten wir die Möglichkeiten zur Steuerung des Ladens von Ressourcen – die Hauptfunktion einer CSP.

## Steuern des Ladens von Ressourcen

Mit einer CSP lässt sich steuern, welche Ressourcen ein Dokument laden darf. Dies dient in erster Linie dem Schutz vor Cross-Site-Scripting-Angriffen (XSS).

In diesem Abschnitt sehen wir uns zunächst an, wie die Steuerung des Ladens von Ressourcen vor XSS schützen kann. Anschließend betrachten wir die dafür verfügbaren CSP-Funktionen. Zum Schluss beschreiben wir eine besonders empfohlene Strategie, die als „Strict CSP“ bezeichnet wird.

### XSS und das Laden von Ressourcen

Bei einem Cross-Site-Scripting-Angriff (XSS) gelingt es Angreifern, eigenen Code im Kontext der angegriffenen Website auszuführen. Dieser Code kann dann alles tun, was auch der Code der Website selbst tun könnte, zum Beispiel:

- auf den Inhalt geladener Seiten der Website zugreifen oder ihn verändern
- auf Inhalte im lokalen Speicher zugreifen oder sie verändern
- HTTP-Anfragen mit den Anmeldedaten der Benutzer ausführen und sich so als diese ausgeben oder auf sensible Daten zugreifen

Ein XSS-Angriff ist möglich, wenn eine Website Eingaben akzeptiert, die von Angreifern manipuliert worden sein könnten – beispielsweise URL-Parameter oder einen Kommentar zu einem Blogbeitrag –, und sie ohne _Bereinigung_ in eine Seite einfügt. Das bedeutet, dass nicht sichergestellt wird, dass die Eingaben nicht als JavaScript ausgeführt werden können.

Websites sollten sich vor XSS schützen, indem sie solche Eingaben bereinigen, bevor sie sie in eine Seite einfügen.

> [!NOTE]
> Eine CSP kann auf zwei verschiedene Arten zum Schutz vor XSS beitragen:
>
> - Sie kann sicherstellen helfen, dass Eingaben bereinigt werden, bevor sie im Client verwendet werden. Dies besprechen wir später unter [Trusted Types vorschreiben](#trusted_types_vorschreiben).
> - Durch die Steuerung des Ladens von Ressourcen bietet eine CSP eine zusätzliche Schutzschicht gegen XSS, die die Website auch dann schützt, wenn die Bereinigung fehlschlägt. Diesen XSS-Schutz behandeln wir in diesem Abschnitt.

Schlägt die Bereinigung fehl, kann eingeschleuster bösartiger Code in verschiedenen Formen im Dokument auftreten, darunter:

- Ein {{htmlelement("script")}}-Tag, das auf eine bösartige Quelle verweist:

  ```html
  <script src="https://evil.example.com/hacker.js"></script>
  ```

- Ein `<script>`-Tag mit Inline-JavaScript:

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

Durch die Steuerung des Ladens von Ressourcen kann eine CSP vor all diesen Fällen schützen. Mit einer CSP können Sie:

- zulässige Quellen für JavaScript-Dateien und andere Ressourcen festlegen und so das Laden von `https://evil.example.com` verhindern
- Inline-Script-Tags deaktivieren
- nur Script-Tags zulassen, die den richtigen {{Glossary("Nonce", "Nonce")}} oder Hash aufweisen
- Inline-Event-Handler deaktivieren
- `javascript:`-URLs deaktivieren
- gefährliche APIs wie `eval()` deaktivieren

Im nächsten Abschnitt betrachten wir die CSP-Funktionen, mit denen sich dies umsetzen lässt.

> [!NOTE]
> Eine CSP ersetzt nicht die Bereinigung von Eingaben. Websites sollten Eingaben bereinigen _und_ eine CSP festlegen, um einen mehrschichtigen Schutz vor XSS zu schaffen.

### Fetch-Direktiven

Mit Fetch-Direktiven legen Sie fest, welche Ressourcen einer bestimmten Kategorie ein Dokument laden darf – etwa JavaScript, CSS-Stylesheets, Bilder oder Schriftarten.

Für verschiedene Ressourcentypen gibt es unterschiedliche Fetch-Direktiven. Zum Beispiel:

- [`script-src`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src) legt zulässige Quellen für JavaScript fest.
- [`style-src`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/style-src) legt zulässige Quellen für CSS-Stylesheets fest.
- [`img-src`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/img-src) legt zulässige Quellen für Bilder fest.

Eine besondere Fetch-Direktive ist `default-src`. Sie legt eine Ersatzrichtlinie für alle Ressourcen fest, deren Direktiven nicht ausdrücklich aufgeführt sind.

Eine vollständige Liste der Fetch-Direktiven finden Sie in der [Referenzdokumentation](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#fetch_directives).

Als Wert einer Fetch-Direktive wird entweder ausschließlich das Schlüsselwort `'none'` oder mindestens ein _Quellausdruck_ angegeben. Mehrere Quellausdrücke werden durch Leerzeichen getrennt. Wenn mehrere Quellausdrücke aufgeführt sind, ist eine Ressource zulässig, sobald einer davon sie erlaubt.

Die folgende CSP legt beispielsweise zwei Fetch-Direktiven fest:

- `default-src` erhält den einzelnen Quellausdruck `'self'`.
- `img-src` erhält zwei Quellausdrücke: `'self'` und `example.com`.

![CSP-Diagramm mit Quellausdrücken](csp-source-expressions.svg)

Das bewirkt Folgendes:

- Bilder müssen denselben Origin wie das Dokument haben oder von `example.com` geladen werden.
- Alle anderen Ressourcen müssen denselben Origin wie das Dokument haben.

In den nächsten Abschnitten beschreiben wir einige Möglichkeiten, mit Quellausdrücken das Laden von Ressourcen zu steuern. Obwohl wir die Ausdrücke einzeln behandeln, lassen sie sich grundsätzlich kombinieren: Eine einzelne Fetch-Direktive kann beispielsweise sowohl Nonces als auch Hostnamen enthalten.

#### Ressourcen blockieren

Um einen Ressourcentyp vollständig zu blockieren, verwenden Sie das Schlüsselwort `'none'`. Die folgende Direktive blockiert beispielsweise alle {{htmlelement("object")}}- und {{htmlelement("embed")}}-Ressourcen:

```http
Content-Security-Policy: object-src 'none'
```

Beachten Sie, dass `'none'` innerhalb einer Direktive nicht mit anderen Methoden kombiniert werden kann: Wenn neben `'none'` weitere Quellausdrücke angegeben werden, werden diese in der Praxis ignoriert.

#### Nonces

Ein `nonce` ist der empfohlene Ansatz, um das Laden von {{htmlelement("script")}}- und {{htmlelement("style")}}-Ressourcen einzuschränken.

Bei diesem Ansatz erzeugt der Server für jede HTTP-Antwort einen Zufallswert und fügt ihn in eine `script-src`- und/oder `style-src`-Direktive ein:

```http
Content-Security-Policy:
  script-src 'nonce-416d1177-4d12-4e3b-b7c9-f6c409789fb8'
```

Anschließend verwendet der Server diesen Wert als Wert des Attributs `nonce` für alle `<script>`- und/oder `<style>`-Tags, die er in das Dokument aufnehmen möchte.

Der Browser vergleicht die beiden Werte und lädt die Ressource nur, wenn sie übereinstimmen. Der Gedanke dahinter: Selbst wenn Angreifer JavaScript in die Seite einschleusen können, wissen sie nicht, welchen Nonce der Server verwenden wird. Der Browser verweigert daher die Ausführung des Scripts.

Damit dieser Ansatz funktioniert, dürfen Angreifer den Nonce nicht erraten können.

**In der Praxis bedeutet das, dass der Nonce für jede HTTP-Antwort unterschiedlich und nicht vorhersehbar sein muss.**

Das wiederum bedeutet, dass der Server kein statisches HTML ausliefern kann, da er jedes Mal einen neuen Nonce einfügen muss. Üblicherweise verwendet der Server dafür eine Template-Engine.

Außerdem sollten Sie verhindern, dass gemeinsam genutzte [HTTP-Caches](/de/docs/Web/HTTP/Guides/Caching), etwa CDNs oder Reverse-Proxys, Antworten mit einem Nonce speichern und wiederverwenden. Da HTTP-Caching-Spezifikationen nicht verlangen, dass gemeinsam genutzte Caches Antworten mit einem CSP-Nonce als nicht zwischenspeicherbar behandeln, könnte eine zwischengespeicherte Antwort mit demselben Nonce an mehrere Benutzer ausgeliefert werden. Dadurch könnten Angreifer den Nonce erfahren und die Richtlinie umgehen. Um gemeinsames Caching zu verhindern, aber privates Browser-Caching weiterhin zu ermöglichen, setzen Sie für Antworten mit Nonces den {{httpheader("Cache-Control")}}-Header mit der Direktive [`private`](/de/docs/Web/HTTP/Reference/Headers/Cache-Control#private) (`Cache-Control: private`) – nicht `no-store`, das Caching vollständig deaktiviert.

Der folgende Ausschnitt aus [Express](/de/docs/Learn_web_development/Extensions/Server-side/Express_Nodejs) veranschaulicht dies:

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
  res.setHeader("Content-Security-Policy", `script-src 'nonce-${nonce}'`);
  res.send(content(nonce));
});
```

Bei jeder Anfrage erzeugt der Server einen neuen Nonce und fügt ihn sowohl in die CSP als auch in die {{htmlelement("script")}}-Tags des zurückgegebenen Dokuments ein. Beachten Sie, dass der Server:

- für jede Anfrage einen neuen Nonce erzeugt
- Nonces sowohl für externe als auch für Inline-Scripts verwenden kann
- denselben Nonce für alle `<script>`-Tags im Dokument verwendet

Wichtig ist, dass der Server Nonces mithilfe einer Template-Technik einfügt und sie nicht einfach allen `<script>`-Tags hinzufügt. Andernfalls könnte er versehentlich auch Scripts mit Nonces versehen, die von Angreifern eingeschleust wurden.

Nonces können nur für Elemente verwendet werden, die ein `nonce`-Attribut besitzen, also nur für `<script>`- und `<style>`-Elemente.

#### Hashes

Fetch-Direktiven können auch einen Hash des Scripts verwenden, um dessen Integrität sicherzustellen. Bei dieser Methode führt der Server folgende Schritte aus:

1. Er berechnet mit einer {{Glossary("hash_function", "Hashfunktion")}} – SHA-256, SHA-384 oder SHA-512 – einen Hash des Script-Inhalts.
2. Er kodiert das Ergebnis mit {{Glossary("Base64", "Base64")}}.
3. Er stellt ein Präfix voran, das den verwendeten Hashalgorithmus kennzeichnet: `sha256-`, `sha384-` oder `sha512-`.

Anschließend fügt er das Ergebnis der Direktive hinzu:

```http
Content-Security-Policy: script-src 'sha256-cd9827ad...'
```

Wenn der Browser das Dokument empfängt, berechnet er den Hash des Scripts, vergleicht ihn mit dem Wert aus dem Header und lädt das Script nur bei Übereinstimmung.

Damit diese Methode für externe Scripts funktioniert, müssen diese zusätzlich das Attribut [`integrity`](/de/docs/Web/HTML/Reference/Elements/script#integrity) enthalten.

Der folgende Express-Codeausschnitt veranschaulicht dies:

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
- Für das externe Script „main.js“ fügen wir außerdem das Attribut `integrity` mit demselben Wert hinzu.
- Anders als beim Beispiel mit Nonces können sowohl die CSP als auch der Inhalt statisch sein, da die Hashes gleich bleiben. Hashbasierte Richtlinien eignen sich daher besser für statische Seiten oder Websites, die clientseitiges Rendering verwenden.

#### Schemabasierte Richtlinien

Fetch-Direktiven können ein Schema wie `https:` aufführen, um Ressourcen zuzulassen, die über dieses Schema bereitgestellt werden. Damit kann eine Richtlinie beispielsweise für das Laden aller Ressourcen HTTPS vorschreiben:

```http
Content-Security-Policy: default-src https:
```

#### Standortbasierte Richtlinien

Fetch-Direktiven können das Laden von Ressourcen anhand ihres Standorts steuern.

Das Schlüsselwort `'self'` erlaubt Ressourcen, die denselben Origin wie das Dokument selbst haben:

```http
Content-Security-Policy: img-src 'self'
```

Sie können auch einen oder mehrere Hostnamen angeben, gegebenenfalls mit Wildcards. Dann sind nur Ressourcen zulässig, die von diesen Hosts bereitgestellt werden. So können Sie beispielsweise Inhalte von einem vertrauenswürdigen CDN zulassen.

```http
Content-Security-Policy: img-src *.example.org
```

Sie können mehrere Standorte angeben. Die folgende Direktive erlaubt nur Bilder, die denselben Origin wie das aktuelle Dokument haben, von einer Subdomain von „example.org“ oder von „example.com“ bereitgestellt werden:

```http
Content-Security-Policy: img-src 'self' *.example.org  example.com
```

#### Inline-JavaScript

Wenn eine CSP eine `default-src`- oder `script-src`-Direktive enthält, wird Inline-JavaScript nur ausgeführt, wenn es durch zusätzliche Maßnahmen zugelassen wird. Dazu gehören:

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
> Entwickler sollten `'unsafe-inline'` vermeiden, da es einen großen Teil des Zwecks einer CSP zunichtemacht. Inline-JavaScript ist einer der häufigsten XSS-Angriffsvektoren. Ein grundlegendes Ziel einer CSP ist es, seine unkontrollierte Verwendung zu verhindern.

Inline-`<script>`-Elemente sind zulässig, wenn sie wie oben beschrieben durch einen Nonce oder Hash geschützt sind.

Wenn eine Direktive Nonce- oder Hash-Ausdrücke enthält, ignorieren Browser das Schlüsselwort `unsafe-inline`.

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

Mit dem Schlüsselwort `unsafe-eval` lässt sich dieses Verhalten aufheben. Wie bei `unsafe-inline` gilt aus denselben Gründen: **Entwickler sollten `unsafe-eval` vermeiden**.

Manchmal ist es schwierig, die Verwendung von `eval()` und den anderen Methoden zu entfernen. In solchen Fällen kann die [Trusted Types API](/de/docs/Web/API/Trusted_Types_API) die Verwendung sicherer machen, indem sie sicherstellt, dass die Eingabe einer definierten Richtlinie entspricht.
Um das Verhalten in diesem Fall aufzuheben, sollte das Schlüsselwort `trusted-types-eval` verwendet werden.
Anders als `unsafe-inline` hebt es die Einschränkung nur in Browsern auf, in denen Trusted Types unterstützt und aktiviert werden. Dadurch bleiben die Methoden in Browsern ohne Trusted-Types-Unterstützung blockiert.

Anders als `unsafe-inline` funktioniert das Schlüsselwort `unsafe-eval` auch in einer Direktive, die Nonce- oder Hash-Ausdrücke enthält.

### Strict CSP

Um das Laden von Scripts als Schutz vor XSS zu steuern, empfiehlt es sich, [Nonce-](#nonces) oder [Hash-](#hashes)basierte Fetch-Direktiven zu verwenden. Dies wird als _Strict CSP_ bezeichnet. Gegenüber einer standortbasierten CSP, meist _Allowlist-CSP_ genannt, hat dieser CSP-Typ zwei wesentliche Vorteile:

- Allowlist-CSPs sind schwer korrekt einzurichten. Häufig geben solche Richtlinien versehentlich unsichere Domains frei und bieten deshalb keinen wirksamen Schutz vor XSS (siehe [CSP Is Dead, Long Live CSP! On the Insecurity of Whitelists and the Future of Content Security Policy](https://dl.acm.org/doi/pdf/10.1145/2976749.2978363)).
- Allowlist-CSPs können sehr umfangreich und schwer zu pflegen sein, insbesondere wenn Scripts verwendet werden, auf die Sie keinen Einfluss haben. Laut [How I learned to stop worrying and love the Content Security Policy](https://www.netlify.com/blog/general-availability-content-security-policy-csp-nonce-integration/) sollen Entwickler allein für die Einbindung von Google Analytics 187 Google-Domains zur Allowlist hinzufügen.

Eine Nonce-basierte Strict CSP sieht so aus:

```http
Content-Security-Policy:
  script-src 'nonce-{RANDOM}';
  object-src 'none';
  base-uri 'none';
```

In dieser CSP:

- steuern wir mit Nonces, welche JavaScript-Ressourcen geladen werden dürfen
- blockieren wir alle eingebetteten Objekte
- blockieren wir jede Verwendung des `<base>`-Elements zum Festlegen einer Basis-URI

Eine Hash-basierte Strict CSP ist genauso aufgebaut, verwendet jedoch Hashes statt Nonces:

```http
Content-Security-Policy:
  script-src 'sha256-{HASHED_SCRIPT}';
  object-src 'none';
  base-uri 'none';
```

Nonce-basierte Direktiven sind leichter zu pflegen, wenn Sie Antworten einschließlich ihres Inhalts dynamisch erzeugen können. Andernfalls müssen Sie Hash-basierte Direktiven verwenden. Deren Nachteil ist, dass Sie den Hash bei jeder Änderung des Script-Inhalts neu berechnen und eintragen müssen.

#### Das Schlüsselwort `strict-dynamic`

Wie oben dargestellt, ist eine Strict CSP schwierig umzusetzen, wenn Sie Scripts verwenden, auf die Sie keinen Einfluss haben. Lädt ein Script eines Drittanbieters weitere Scripts oder verwendet es Inline-Scripts, schlägt dies fehl, weil das Drittanbieter-Script den Nonce oder Hash nicht weitergibt.

Das Schlüsselwort `strict-dynamic` soll dieses Problem lösen. Es kann in eine Fetch-Direktive aufgenommen werden und bewirkt Folgendes: Wenn ein Script einen Nonce oder Hash besitzt, darf es weitere Scripts laden, die selbst keinen Nonce oder Hash besitzen. Das durch einen Nonce oder Hash gewährte Vertrauen wird also an Scripts weitergegeben, die das ursprüngliche Script lädt – und auch an Scripts, die _diese_ wiederum laden.

Betrachten Sie beispielsweise dieses Dokument:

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

Es enthält das Script „main.js“, das ein weiteres Script, „main2.js“, erstellt und hinzufügt:

```js
console.log("hello");

const scriptElement = document.createElement("script");
scriptElement.src = `main2.js`;

document.head.appendChild(scriptElement);
```

Wir liefern das Dokument mit folgender CSP aus:

```http
Content-Security-Policy:
  script-src 'sha256-gEh1+8U9S1vkEuQSmmUMTZjyNSu5tIoECP4UXIEjMTk='
```

Das Script „main.js“ darf geladen werden, weil sein Hash mit dem Wert in der CSP übereinstimmt. Sein Versuch, „main2.js“ zu laden, schlägt jedoch fehl.

Wenn wir der CSP `'strict-dynamic'` hinzufügen, darf „main.js“ auch „main2.js“ laden:

```http
Content-Security-Policy:
  script-src 'sha256-gEh1+8U9S1vkEuQSmmUMTZjyNSu5tIoECP4UXIEjMTk='
  'strict-dynamic'
```

Das Schlüsselwort `'strict-dynamic'` erleichtert die Erstellung und Pflege Nonce- oder Hash-basierter CSPs erheblich, besonders wenn eine Website Scripts von Drittanbietern verwendet. Allerdings macht es Ihre CSP weniger sicher: Wenn die eingebundenen Scripts `<script>`-Elemente auf Grundlage möglicher XSS-Quellen erstellen, schützt die CSP nicht davor.

#### Inline-JavaScript und `eval()` umgestalten

Wie oben beschrieben, lässt eine CSP Inline-JavaScript standardmäßig nicht zu. Mit Nonces oder Hashes können Entwickler Inline-`<script>`-Tags verwenden. Andere nicht zulässige Muster müssen Sie jedoch aus dem Code entfernen, darunter Inline-Event-Handler, `javascript:`-URLs und die Verwendung von `eval()`. Inline-Event-Handler sollten beispielsweise in der Regel durch Aufrufe von [`addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener) ersetzt werden:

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

Mit der Direktive [`frame-ancestors`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors) lässt sich steuern, welche Dokumente dieses Dokument gegebenenfalls in einen verschachtelten Browsing-Kontext wie ein {{htmlelement("iframe")}} einbetten dürfen. Das schützt wirksam vor Clickjacking-Angriffen, da diese darauf angewiesen sind, die angegriffene Website in eine von Angreifern kontrollierte Website einzubetten.

Die Syntax von `frame-ancestors` ist eine Teilmenge der Syntax von Fetch-Direktiven: Sie können entweder ausschließlich das Schlüsselwort `'none'` oder einen oder mehrere Quellausdrücke angeben. Als Quellausdrücke sind allerdings nur Schemata, Hostnamen und das Schlüsselwort `'self'` zulässig.

Sofern Ihre Website nicht eingebettet werden muss, sollten Sie `frame-ancestors` auf `'none'` setzen:

```http
Content-Security-Policy: frame-ancestors 'none'
```

Diese Direktive ist ein flexiblerer Ersatz für den Header {{httpheader("X-Frame-Options")}}.

## Unsichere Anfragen auf HTTPS umstellen

Webentwicklern wird dringend empfohlen, alle Inhalte über HTTPS bereitzustellen. Bei der Umstellung einer Website auf HTTPS kommt es manchmal vor, dass das Hauptdokument bereits über HTTPS, seine Ressourcen aber noch über HTTP ausgeliefert werden, beispielsweise mit folgendem Markup:

```html
<script src="http://example.org/my-cat.js"></script>
```

Dies wird als _Mixed Content_ bezeichnet. Unsichere Ressourcen schwächen den Schutz durch HTTPS erheblich. Nach dem von Browsern implementierten [Mixed-Content-Algorithmus](/de/docs/Web/Security/Defenses/Mixed_content) werden unsichere Ressourcen eines über HTTPS bereitgestellten Dokuments in „aktualisierbare Inhalte“ und „blockierbare Inhalte“ eingeteilt. Aktualisierbare Inhalte werden auf HTTPS umgestellt, blockierbare Inhalte werden blockiert – was dazu führen kann, dass die Seite nicht mehr richtig funktioniert.

Die endgültige Lösung für Mixed Content besteht darin, alle Ressourcen über HTTPS zu laden. Selbst wenn eine Website tatsächlich alle Inhalte über HTTPS bereitstellen kann, kann es für Entwickler jedoch sehr schwierig oder – bei archivierten Inhalten – praktisch unmöglich sein, alle zum Laden von Ressourcen verwendeten URLs umzuschreiben.

Die Direktive [`upgrade-insecure-requests`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/upgrade-insecure-requests) soll dieses Problem lösen. Sie hat keinen Wert; um sie festzulegen, genügt der Name der Direktive:

```http
Content-Security-Policy: upgrade-insecure-requests
```

Ist diese Direktive für ein Dokument gesetzt, stellt der Browser HTTP-URLs in folgenden Fällen automatisch auf HTTPS um:

- Anfragen zum Laden von Ressourcen wie Bildern, Scripts oder Schriftarten
- Navigationsanfragen, etwa zu Linkzielen, die denselben Origin wie das Dokument haben
- Navigationsanfragen in verschachtelten Browsing-Kontexten wie iframes
- das Absenden von Formularen

Navigationsanfragen auf oberster Ebene zu einem anderen Origin werden dagegen nicht umgestellt.

Angenommen, das Dokument unter `https://example.org` wird mit einer CSP ausgeliefert, die die Direktive `upgrade-insecure-requests` enthält, und das Dokument enthält folgendes Markup:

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

Der Browser stellt den ersten Link auf HTTPS um, den zweiten jedoch nicht, da er zu einem anderen Origin führt.

Diese Direktive ersetzt nicht den Header {{httpheader("Strict-Transport-Security")}} (auch als HSTS bekannt), da sie externe Links zu einer Website nicht umstellt. Websites sollten sowohl diese Direktive als auch den Header `Strict-Transport-Security` verwenden.

## Trusted Types vorschreiben

Mit den Direktiven [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) und [`trusted-types`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/trusted-types) können Sie sich gegen clientseitige [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) schützen. Sie stellen sicher, dass jede Eingabe eine Transformation durchlaufen hat, die sie sicher macht, bevor sie an eine Webplattform-API übergeben wird, die sie andernfalls als Code ausführen könnte.
Mit den Direktiven [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) und [`trusted-types`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/trusted-types) lässt sich die Verwendung der [Trusted Types API](/de/docs/Web/API/Trusted_Types_API) erzwingen.
So können Sie sich gegen clientseitige [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) schützen, indem Sie vorschreiben, dass jede Eingabe eine Transformationsfunktion durchlaufen muss. Dadurch kann sie sicher gemacht werden, bevor sie an eine Webplattform-API übergeben wird, die sie andernfalls als Code ausführen könnte.

### Injection Sinks und Bereinigung

Einige Webplattform-APIs werden als _Injection Sinks_ bezeichnet. Diese APIs können Eingaben entgegennehmen, üblicherweise als String, und sie als Code interpretieren. In diesem Leitfaden haben wir bereits `eval()` kennengelernt. Es gibt jedoch viele weitere Injection Sinks, etwa [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) und [`Document.write()`](/de/docs/Web/API/Document/write).

Wenn Angreifer Ihrer Website speziell präparierte Eingaben bereitstellen können und Ihre Website diese an einen solchen Injection Sink übergibt, können sie bösartigen Code ausführen.

Einige Injection Sinks, etwa `eval()`, lassen sich nur sehr schwer sicher verwenden. Wie bereits beschrieben, [blockiert eine CSP sie üblicherweise vollständig](#eval_and_similar_apis). Andere lassen sich sicherer verwenden, wenn ihre Eingaben verarbeitet werden, um unsichere Bestandteile zu entfernen. Dieses Verfahren wird als [_Bereinigung_](/de/docs/Web/Security/Attacks/XSS#sanitization) bezeichnet.

### Die Trusted Types API

Mit der [Trusted Types API](/de/docs/Web/API/Trusted_Types_API) können Sie _Trusted Types_ statt Strings an Injection Sinks übergeben. Trusted Types sind Objekte, die entstehen, indem potenziell gefährliche Eingaben eine Transformationsfunktion durchlaufen. Diese Transformation bereinigt die Eingaben üblicherweise, indem sie Bestandteile entfernt, durch die sie ausführbar werden könnten – beispielsweise {{htmlelement("script")}}-Tags.

Standardmäßig könnte Ihr Code wahlweise Trusted Types oder unbereinigte Strings an Injection Sinks übergeben. Wenn Sie jedoch die Direktive [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) mit dem Wert `'script'` in Ihre CSP aufnehmen, erlaubt der Browser Ihrer Website nur noch, Trusted Types an Injection Sinks zu übergeben. Der folgende Code löst beispielsweise eine Ausnahme aus:

```js example-bad
const possiblyXSS = "<p>I might be XSS</p>";
const target = document.querySelector("#target");

target.innerHTML = possiblyXSS;
// Will throw an exception if `require-trusted-types-for` is set
```

Trusted-Type-Objekte werden mithilfe eines benutzerdefinierten _Richtlinienobjekts_ erstellt. Ihr Code kann beliebige Richtlinienobjekte erstellen – auch solche, deren Transformationsfunktion die Eingaben gar nicht bereinigt und daher keinen Schutz bietet. Um dieses Risiko zu verringern, können Sie die Direktive [`trusted-types`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/trusted-types) aufnehmen. Sie listet die Namen zulässiger Richtlinien auf; der Browser erlaubt dann nur die Verwendung dieser benannten Richtlinien.

## Ihre Richtlinie testen

Um die Einführung zu erleichtern, kann eine CSP im reinen Berichtsmodus bereitgestellt werden.
Die Richtlinie wird dann nicht durchgesetzt, aber Verstöße werden an den in der Richtlinie angegebenen Meldeendpunkt gesendet. Außerdem können Sie mit einem Header für den reinen Berichtsmodus eine künftige Fassung Ihrer Richtlinie testen, ohne sie tatsächlich einzuführen.

Sie können Ihre Richtlinie mit dem HTTP-Header {{HTTPHeader("Content-Security-Policy-Report-Only")}} festlegen:

```http
Content-Security-Policy-Report-Only: policy
```

Wenn sowohl ein {{HTTPHeader("Content-Security-Policy-Report-Only")}}- als auch ein {{HTTPHeader("Content-Security-Policy")}}-Header in derselben Antwort vorhanden sind, werden beide Richtlinien berücksichtigt.
Die in `Content-Security-Policy`-Headern festgelegte Richtlinie wird durchgesetzt. Die Richtlinie aus `Content-Security-Policy-Report-Only` erzeugt dagegen Berichte, wird aber nicht durchgesetzt.

Anders als eine normale Content Security Policy kann eine Richtlinie im reinen Berichtsmodus nicht über ein `<meta>`-Element übermittelt werden.

### Meldung von Verstößen

Die empfohlene Methode zur Meldung von CSP-Verstößen ist die [Reporting API](/de/docs/Web/API/Reporting_API). Dazu deklarieren Sie Endpunkte in {{HTTPHeader("Reporting-Endpoints")}} und legen mit der Direktive {{CSP("report-to")}} des `Content-Security-Policy`-Headers einen davon als Ziel für CSP-Berichte fest.

> [!WARNING]
> Sie können auch mit der CSP-Direktive {{CSP("report-uri")}} eine Ziel-URL für Berichte über CSP-Verstöße festlegen.
> Dabei wird über eine `POST`-Operation ein etwas anders aufgebauter JSON-Bericht mit dem {{HTTPHeader("Content-Type")}} `application/csp-report` gesendet.
> Dieser Ansatz ist veraltet. Bis {{CSP("report-to")}} von allen Browsern unterstützt wird, sollten Sie jedoch beide Direktiven angeben.
> Weitere Informationen zu diesem Ansatz finden Sie unter {{CSP("report-uri")}}.

Ein Server kann Clients mit dem HTTP-Antwort-Header {{HTTPHeader("Reporting-Endpoints")}} mitteilen, wohin sie Berichte senden sollen.
Dieser Header definiert eine oder mehrere Endpunkt-URLs als kommagetrennte Liste.
Um beispielsweise einen Meldeendpunkt namens `csp-endpoint` zu definieren, der Berichte unter `https://example.com/csp-reports` entgegennimmt, könnte der Antwort-Header des Servers so aussehen:

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
```

Wenn Sie mehrere Endpunkte für unterschiedliche Berichtstypen benötigen, geben Sie sie so an:

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports",
                     hpkp-endpoint="https://example.com/hpkp-reports"
```

Anschließend können Sie mit der Direktive {{CSP("report-to")}} des `Content-Security-Policy`-Headers festlegen, welcher definierte Endpunkt für die Meldung verwendet werden soll.
Um beispielsweise Berichte über CSP-Verstöße bei `default-src` an `https://example.com/csp-reports` zu senden, könnten Sie Antwort-Header wie die folgenden senden:

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
Content-Security-Policy: default-src 'self'; report-to csp-endpoint
```

Bei einem CSP-Verstoß sendet der Browser den Bericht als JSON-Objekt über eine HTTP-{{httpmethod("POST")}}-Operation an den angegebenen Endpunkt. Dabei verwendet er den {{HTTPHeader("Content-Type")}} `application/reports+json`.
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

Sie müssen einen Server einrichten, der Berichte mit diesem JSON-Format und Content-Type entgegennimmt.
Der Server kann die eingehenden Berichte anschließend entsprechend Ihren Anforderungen speichern oder verarbeiten.

## Siehe auch

- [CSP-Fehler und -Warnungen](/de/docs/Web/HTTP/Guides/CSP/Errors)
- [Cross-Site-Scripting mit einer Strict Content Security Policy eindämmen](https://web.dev/articles/strict-csp) auf web.dev (2024)
- [Content Security Policy: A successful mess between hardening and mitigation](https://infocondb.org/con/locomocosec/locomocosec-2019/content-security-policy-a-successful-mess-between-hardening-and-mitigation)
- [Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) auf owasp.org
- [CSP Evaluator](https://csp-evaluator.withgoogle.com/)
