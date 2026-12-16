---
title: Content Security Policy (CSP)
slug: Web/HTTP/Guides/CSP
l10n:
  sourceCommit: 5594ad425195a36bf2d0eafcedaedc0cb08f54d3
---

**Content Security Policy** (CSP) ist eine Funktion, die hilft, bestimmte Arten von Sicherheitsrisiken zu verhindern oder zu verringern. Sie besteht aus einer Reihe von Anweisungen, die eine Website an einen Browser übermittelt. Diese Anweisungen schränken ein, was der Code der Website tun darf.

CSP wird vor allem verwendet, um zu steuern, welche Ressourcen ein Dokument laden darf, insbesondere JavaScript-Ressourcen. Dies dient hauptsächlich dem Schutz vor {{Glossary("cross-site_scripting", "Cross-Site-Scripting")}}-Angriffen (XSS), bei denen Angreifer schädlichen Code in die Website einschleusen können.

Eine CSP kann auch anderen Zwecken dienen, etwa dem Schutz vor [Clickjacking](/de/docs/Web/Security/Attacks/Clickjacking) und der Sicherstellung, dass die Seiten einer Website über HTTPS geladen werden.

Dieser Leitfaden beschreibt zunächst, wie eine CSP an den Browser übermittelt wird und wie sie grundsätzlich aufgebaut ist.

Anschließend wird erläutert, wie Sie damit:

1. [steuern, welche Ressourcen geladen werden](#laden_von_ressourcen_steuern), um vor XSS zu schützen;
2. [die Einbettung einschränken](#schutz_vor_clickjacking), um vor Clickjacking zu schützen;
3. [unsichere Anfragen auf HTTPS umstellen](#unsichere_anfragen_auf_https_umstellen), damit alle Ressourcen möglichst über HTTPS bereitgestellt werden;
4. [die Verwendung von Trusted Types vorschreiben](#verwendung_von_trusted_types_vorschreiben), um clientseitige XSS-Angriffe abzuwehren.

Diese Anwendungsfälle sind voneinander unabhängig: Wenn Sie beispielsweise Schutz vor Clickjacking, aber keine Maßnahmen gegen XSS hinzufügen möchten, können Sie nur die dafür erforderlichen Direktiven festlegen.

Abschließend beschreiben wir [Strategien für die Bereitstellung einer CSP](#ihre_richtlinie_testen) und Werkzeuge, die diesen Prozess erleichtern.

## Überblick über CSP

Eine CSP sollte im Antwort-Header {{httpheader("Content-Security-Policy")}} an den Browser übermittelt werden. Der Header sollte bei allen Antworten auf alle Anfragen gesetzt sein, nicht nur beim Hauptdokument.

Sie können eine CSP auch über das Attribut [`http-equiv`](/de/docs/Web/HTML/Reference/Elements/meta/http-equiv) eines {{htmlelement("meta")}}-Elements im Dokument festlegen. Das ist für manche Anwendungsfälle nützlich, etwa für eine clientseitig gerenderte {{Glossary("SPA", "Single-Page-App")}}, die nur statische Ressourcen verwendet: So sind Sie nicht auf eine Serverinfrastruktur angewiesen. Allerdings unterstützt diese Möglichkeit nicht alle CSP-Funktionen.

Die Richtlinie besteht aus einer Reihe von _Direktiven_, die durch Semikolons getrennt sind. Jede Direktive steuert einen anderen Aspekt der Sicherheitsrichtlinie. Sie besteht aus einem Namen, einem Leerzeichen und einem Wert. Die Syntax des Werts kann je nach Direktive unterschiedlich sein.

Betrachten Sie beispielsweise die folgende CSP:

```http
Content-Security-Policy: default-src 'self'; img-src 'self' example.com
```

Sie legt zwei Direktiven fest:

- Die Direktive `default-src` wird auf `'self'` gesetzt.
- Die Direktive `img-src` wird auf `'self' example.com` gesetzt.

![Eine CSP, aufgeteilt in ihre Direktiven.](csp-overview.svg)

Die erste Direktive, `default-src`, weist den Browser an, nur Ressourcen zu laden, die denselben Ursprung wie das Dokument haben – sofern keine spezifischere Direktive für einen Ressourcentyp eine andere Richtlinie festlegt. Die zweite Direktive, `img-src`, erlaubt das Laden von Bildern mit demselben Ursprung sowie von Bildern, die über `example.com` bereitgestellt werden.

Im nächsten Abschnitt betrachten wir die Möglichkeiten zur Steuerung des Ladens von Ressourcen. Dies ist die Hauptfunktion einer CSP.

## Laden von Ressourcen steuern

Mit einer CSP lässt sich steuern, welche Ressourcen ein Dokument laden darf. Dies dient in erster Linie dem Schutz vor Cross-Site-Scripting-Angriffen (XSS).

In diesem Abschnitt erläutern wir zunächst, wie die Steuerung des Ladens von Ressourcen vor XSS schützen kann. Danach betrachten wir die Möglichkeiten, die CSP dafür bietet. Abschließend beschreiben wir eine besonders empfohlene Strategie: die „strikte CSP“.

### XSS und das Laden von Ressourcen

Bei einem Cross-Site-Scripting-Angriff (XSS) können Angreifer ihren Code im Kontext der angegriffenen Website ausführen. Dieser Code kann dann alles tun, was auch der eigene Code der Website tun könnte, beispielsweise:

- auf den Inhalt geladener Seiten der Website zugreifen oder ihn verändern;
- auf Inhalte im lokalen Speicher zugreifen oder sie verändern;
- HTTP-Anfragen mit den Zugangsdaten der Nutzer senden und sich so als diese ausgeben oder auf sensible Daten zugreifen.

Ein XSS-Angriff ist möglich, wenn eine Website Eingaben akzeptiert, die von Angreifern präpariert worden sein könnten – etwa URL-Parameter oder Kommentare zu einem Blogbeitrag – und sie ohne _Bereinigung_ in die Seite einfügt. Das bedeutet, dass nicht sichergestellt wird, dass die Eingaben nicht als JavaScript ausgeführt werden können.

Websites sollten sich gegen XSS schützen, indem sie solche Eingaben bereinigen, bevor sie in die Seite eingefügt werden.

> [!NOTE]
> Eine CSP kann auf zwei verschiedene Arten zum Schutz vor XSS beitragen:
>
> - Sie kann helfen sicherzustellen, dass Eingaben vor ihrer Verwendung auf Clientseite bereinigt werden. Dies behandeln wir später unter [Verwendung von Trusted Types vorschreiben](#verwendung_von_trusted_types_vorschreiben).
> - Indem sie das Laden von Ressourcen steuert, kann eine CSP eine zusätzliche Schutzebene gegen XSS bieten und die Website auch dann schützen, wenn die Bereinigung fehlschlägt. Dieser Schutzmechanismus wird in diesem Abschnitt behandelt.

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

Durch die Steuerung des Ladens von Ressourcen kann eine CSP vor all diesen Fällen schützen. Mit einer CSP können Sie:

- zulässige Quellen für JavaScript-Dateien und andere Ressourcen festlegen und so das Laden von `https://evil.example.com` unterbinden;
- Inline-Skript-Tags deaktivieren;
- nur Skript-Tags mit der richtigen {{Glossary("Nonce", "Nonce")}} oder dem richtigen Hash zulassen;
- Inline-Event-Handler deaktivieren;
- `javascript:`-URLs deaktivieren;
- gefährliche APIs wie `eval()` deaktivieren.

Im nächsten Abschnitt betrachten wir die CSP-Möglichkeiten dafür genauer.

> [!NOTE]
> Das Festlegen einer CSP ersetzt nicht die Bereinigung von Eingaben. Websites sollten Eingaben bereinigen _und_ eine CSP festlegen, um mehrere Schutzebenen gegen XSS bereitzustellen.

### Fetch-Direktiven

Fetch-Direktiven legen fest, welche Ressourcen einer bestimmten Kategorie ein Dokument laden darf, beispielsweise JavaScript, CSS-Stylesheets, Bilder oder Schriftarten.

Für verschiedene Ressourcentypen gibt es unterschiedliche Fetch-Direktiven. Zum Beispiel:

- [`script-src`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src) legt zulässige Quellen für JavaScript fest.
- [`style-src`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/style-src) legt zulässige Quellen für CSS-Stylesheets fest.
- [`img-src`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/img-src) legt zulässige Quellen für Bilder fest.

Eine besondere Fetch-Direktive ist `default-src`. Sie legt eine Ausweichrichtlinie für alle Ressourcen fest, deren Direktiven nicht ausdrücklich aufgeführt sind.

Eine vollständige Liste der Fetch-Direktiven finden Sie in der [Referenzdokumentation](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#fetch_directives).

Für jede Fetch-Direktive wird entweder das einzelne Schlüsselwort `'none'` oder eine beziehungsweise mehrere durch Leerzeichen getrennte _Quellausdrücke_ angegeben. Sind mehrere Quellausdrücke aufgeführt, ist eine Ressource erlaubt, sobald einer davon sie zulässt.

Die folgende CSP legt beispielsweise zwei Fetch-Direktiven fest:

- `default-src` erhält den einzelnen Quellausdruck `'self'`.
- `img-src` erhält zwei Quellausdrücke: `'self'` und `example.com`.

![CSP-Diagramm mit Quellausdrücken](csp-source-expressions.svg)

Das bewirkt Folgendes:

- Bilder müssen denselben Ursprung wie das Dokument haben oder von `example.com` geladen werden.
- Alle anderen Ressourcen müssen denselben Ursprung wie das Dokument haben.

In den nächsten Abschnitten beschreiben wir einige Möglichkeiten, das Laden von Ressourcen mit Quellausdrücken zu steuern. Obwohl wir diese Möglichkeiten getrennt erläutern, lassen sich die Ausdrücke im Allgemeinen kombinieren: Eine einzelne Fetch-Direktive kann beispielsweise sowohl Nonces als auch Hostnamen enthalten.

#### Ressourcen blockieren

Um einen Ressourcentyp vollständig zu blockieren, verwenden Sie das Schlüsselwort `'none'`. Die folgende Direktive blockiert beispielsweise sämtliche {{htmlelement("object")}}- und {{htmlelement("embed")}}-Ressourcen:

```http
Content-Security-Policy: object-src 'none'
```

`'none'` lässt sich innerhalb einer Direktive nicht mit anderen Methoden kombinieren: Werden neben `'none'` weitere Quellausdrücke angegeben, werden diese in der Praxis ignoriert.

#### Nonces

Eine `nonce` ist der empfohlene Ansatz, um das Laden von {{htmlelement("script")}}- und {{htmlelement("style")}}-Ressourcen einzuschränken.

Bei diesem Ansatz erzeugt der Server für jede HTTP-Antwort einen Zufallswert und fügt ihn in eine `script-src`- und/oder eine `style-src`-Direktive ein:

```http
Content-Security-Policy:
  script-src 'nonce-416d1177-4d12-4e3b-b7c9-f6c409789fb8'
```

Anschließend verwendet der Server diesen Wert als Wert des Attributs `nonce` für alle `<script>`- und/oder `<style>`-Tags, die er in das Dokument aufnehmen möchte.

Der Browser vergleicht die beiden Werte und lädt die Ressource nur, wenn sie übereinstimmen. Selbst wenn Angreifer JavaScript in die Seite einschleusen können, kennen sie die Nonce nicht, die der Server verwenden wird. Daher verweigert der Browser die Ausführung des Skripts.

Damit dieser Ansatz funktioniert, dürfen Angreifer die Nonce nicht erraten können.

**In der Praxis bedeutet das, dass die Nonce für jede HTTP-Antwort unterschiedlich und nicht vorhersehbar sein muss.**

Der Server kann daher kein statisches HTML bereitstellen, da er jedes Mal eine neue Nonce einfügen muss. Üblicherweise verwendet er dafür eine Template-Engine.

Außerdem sollten Sie verhindern, dass gemeinsam genutzte [HTTP-Caches](/de/docs/Web/HTTP/Guides/Caching), etwa CDNs oder Reverse-Proxys, Antworten mit einer Nonce speichern und erneut verwenden. Die HTTP-Caching-Spezifikationen verlangen nicht, dass gemeinsam genutzte Caches Antworten mit einer CSP-Nonce als nicht zwischenspeicherbar behandeln. Eine zwischengespeicherte Antwort könnte daher mit derselben Nonce an mehrere Nutzer ausgeliefert werden. Dadurch könnten Angreifer die Nonce erfahren und die Richtlinie umgehen. Setzen Sie bei Antworten mit Nonces den Header {{httpheader("Cache-Control")}} mit der Direktive [`private`](/de/docs/Web/HTTP/Reference/Headers/Cache-Control#private) (`Cache-Control: private`), um die Speicherung in gemeinsam genutzten Caches zu verhindern. Anders als `no-store`, das die Zwischenspeicherung vollständig deaktiviert, erlaubt diese Einstellung weiterhin die Zwischenspeicherung im Browser.

Das folgende [Express](/de/docs/Learn_web_development/Extensions/Server-side/Express_Nodejs)-Codebeispiel veranschaulicht dies:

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

Bei jeder Anfrage erzeugt der Server eine neue Nonce und fügt sie sowohl in die CSP als auch in die {{htmlelement("script")}}-Tags des zurückgegebenen Dokuments ein. Beachten Sie, dass der Server:

- für jede Anfrage eine neue Nonce erzeugt;
- Nonces sowohl für externe als auch für Inline-Skripte verwenden kann;
- für alle `<script>`-Tags im Dokument dieselbe Nonce verwendet;
- `Cache-Control: private` für die Antwort setzt.

Wichtig ist, dass der Server die Nonces mithilfe einer Template-Lösung gezielt einfügt, statt sie einfach in alle `<script>`-Tags einzutragen. Andernfalls könnte er versehentlich auch Skripten, die von Angreifern eingeschleust wurden, eine Nonce hinzufügen.

Nonces können nur für Elemente mit einem `nonce`-Attribut verwendet werden, also nur für `<script>`- und `<style>`-Elemente.

#### Hashes

Fetch-Direktiven können auch einen Hash des Skripts verwenden, um dessen Integrität sicherzustellen. Bei dieser Methode führt der Server folgende Schritte aus:

1. Er berechnet mithilfe einer {{Glossary("hash_function", "Hashfunktion")}} einen Hash des Skriptinhalts. Dafür wird SHA-256, SHA-384 oder SHA-512 verwendet.
2. Er codiert das Ergebnis mit {{Glossary("Base64", "Base64")}}.
3. Er stellt ein Präfix voran, das den verwendeten Hash-Algorithmus kennzeichnet: `sha256-`, `sha384-` oder `sha512-`.

Anschließend fügt er das Ergebnis der Direktive hinzu:

```http
Content-Security-Policy: script-src 'sha256-cd9827ad...'
```

Wenn der Browser das Dokument empfängt, berechnet er den Hash des Skripts, vergleicht das Ergebnis mit dem Wert aus dem Header und lädt das Skript nur bei Übereinstimmung.

Damit diese Methode für externe Skripte funktioniert, müssen diese zusätzlich das Attribut [`integrity`](/de/docs/Web/HTML/Reference/Elements/script#integrity) enthalten.

Das folgende Express-Codebeispiel veranschaulicht dies:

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

- Für jedes Skript im Dokument gibt es einen eigenen Hash.
- Für das externe Skript „main.js“ geben wir außerdem das Attribut `integrity` mit demselben Wert an.
- Anders als im Beispiel mit Nonces können sowohl die CSP als auch der Inhalt statisch sein, da die Hashes gleich bleiben. Hashbasierte Richtlinien eignen sich daher besser für statische Seiten oder Websites mit clientseitigem Rendering.

#### Schemabasierte Richtlinien

Fetch-Direktiven können ein Schema wie `https:` aufführen, um Ressourcen zuzulassen, die über dieses Schema bereitgestellt werden. So kann eine Richtlinie beispielsweise HTTPS für das Laden aller Ressourcen vorschreiben:

```http
Content-Security-Policy: default-src https:
```

#### Standortbasierte Richtlinien

Fetch-Direktiven können das Laden von Ressourcen anhand ihres Standorts steuern.

Das Schlüsselwort `'self'` erlaubt Ressourcen mit demselben Ursprung wie das Dokument:

```http
Content-Security-Policy: img-src 'self'
```

Sie können auch einen oder mehrere Hostnamen angeben, gegebenenfalls mit Wildcards. Dann sind nur Ressourcen zulässig, die von diesen Hosts bereitgestellt werden. Dies kann beispielsweise verwendet werden, um Inhalte von einem vertrauenswürdigen CDN zuzulassen.

```http
Content-Security-Policy: img-src *.example.org
```

Sie können mehrere Standorte angeben. Die folgende Direktive erlaubt nur Bilder, die denselben Ursprung wie das aktuelle Dokument haben, von einer Subdomain von „example.org“ oder von „example.com“ bereitgestellt werden:

```http
Content-Security-Policy: img-src 'self' *.example.org  example.com
```

#### Inline-JavaScript

Wenn eine CSP eine `default-src`- oder `script-src`-Direktive enthält, darf Inline-JavaScript nicht ausgeführt werden, sofern es nicht durch zusätzliche Maßnahmen zugelassen wird. Dazu gehören:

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

Mit dem Schlüsselwort `unsafe-inline` lässt sich diese Einschränkung aufheben. Die folgende Direktive verlangt beispielsweise, dass alle Ressourcen denselben Ursprung wie das Dokument haben, erlaubt aber Inline-JavaScript:

```http example-bad
Content-Security-Policy: default-src 'self' 'unsafe-inline'
```

> [!WARNING]
> Entwickler sollten `'unsafe-inline'` vermeiden, da es einen Großteil des Zwecks einer CSP zunichtemacht. Inline-JavaScript ist einer der häufigsten Angriffswege für XSS. Eines der grundlegenden Ziele einer CSP ist es, seine unkontrollierte Verwendung zu verhindern.

Inline-`<script>`-Elemente sind zulässig, wenn sie wie oben beschrieben durch eine Nonce oder einen Hash geschützt sind.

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

- String-Argumente für [`setTimeout()`](/de/docs/Web/API/Window/setTimeout) und [`setInterval()`](/de/docs/Web/API/Window/setInterval):

  ```js
  setTimeout("console.log('hello from setTimeout')", 1);
  ```

Mit dem Schlüsselwort `unsafe-eval` lässt sich dieses Verhalten aufheben. Aus denselben Gründen wie bei `unsafe-inline` gilt jedoch: **Entwickler sollten `unsafe-eval` vermeiden.**

Manchmal ist es schwierig, Verwendungen von `eval()` und den anderen Methoden zu entfernen. In solchen Fällen kann die [Trusted Types API](/de/docs/Web/API/Trusted_Types_API) die Verwendung sicherer machen, indem sie sicherstellt, dass die Eingabe einer festgelegten Richtlinie entspricht.
Um das Verhalten in diesem Fall aufzuheben, sollte das Schlüsselwort `trusted-types-eval` verwendet werden.
Anders als `unsafe-inline` hebt es die Einschränkung nur in Browsern auf, die Trusted Types unterstützen und in denen Trusted Types aktiviert sind. In Browsern ohne Trusted-Types-Unterstützung bleiben die Methoden somit blockiert.

Anders als `unsafe-inline` funktioniert das Schlüsselwort `unsafe-eval` auch in einer Direktive, die Nonce- oder Hash-Ausdrücke enthält.

### Strikte CSP

Um das Laden von Skripten zum Schutz vor XSS zu steuern, wird empfohlen, [nonce-](#nonces) oder [hashbasierte](#hashes) Fetch-Direktiven zu verwenden. Dies wird als _strikte CSP_ bezeichnet. Eine solche CSP bietet gegenüber einer standortbasierten CSP, die üblicherweise _Allowlist-CSP_ genannt wird, zwei wesentliche Vorteile:

- Allowlist-CSPs sind schwer korrekt zu konfigurieren. Häufig lassen Richtlinien versehentlich unsichere Domains zu und bieten daher keinen wirksamen Schutz vor XSS (siehe [CSP Is Dead, Long Live CSP! On the Insecurity of Whitelists and the Future of Content Security Policy](https://dl.acm.org/doi/pdf/10.1145/2976749.2978363)).
- Allowlist-CSPs können sehr umfangreich und schwer zu pflegen sein, insbesondere wenn Skripte verwendet werden, die Sie nicht kontrollieren. Laut [How I learned to stop worrying and love the Content Security Policy](https://www.netlify.com/blog/general-availability-content-security-policy-csp-nonce-integration/) müssten Entwickler allein für die Einbindung von Google Analytics 187 Google-Domains zur Allowlist hinzufügen.

Eine noncebasierte strikte CSP sieht so aus:

```http
Content-Security-Policy:
  script-src 'nonce-{RANDOM}';
  object-src 'none';
  base-uri 'none';
```

In dieser CSP:

- verwenden wir Nonces, um zu steuern, welche JavaScript-Ressourcen geladen werden dürfen;
- blockieren wir alle eingebetteten Objekte;
- blockieren wir jede Verwendung des `<base>`-Elements zum Festlegen einer Basis-URI.

Eine hashbasierte strikte CSP ist gleich aufgebaut, verwendet jedoch Hashes statt Nonces:

```http
Content-Security-Policy:
  script-src 'sha256-{HASHED_SCRIPT}';
  object-src 'none';
  base-uri 'none';
```

Noncebasierte Direktiven sind einfacher zu pflegen, wenn Sie Antworten einschließlich ihres Inhalts dynamisch erzeugen können. Andernfalls müssen Sie hashbasierte Direktiven verwenden. Bei diesen müssen Sie den Hash nach jeder Änderung am Skriptinhalt neu berechnen und eintragen.

#### Das Schlüsselwort `strict-dynamic`

Wie oben dargestellt, lässt sich eine strikte CSP nur schwer umsetzen, wenn Sie Skripte verwenden, die Sie nicht kontrollieren. Lädt ein Drittanbieter-Skript weitere Skripte oder verwendet es Inline-Skripte, schlägt dies fehl, weil das Drittanbieter-Skript die Nonce oder den Hash nicht weitergibt.

Das Schlüsselwort `strict-dynamic` hilft bei diesem Problem. Es kann in eine Fetch-Direktive aufgenommen werden und bewirkt Folgendes: Wenn ein Skript eine Nonce oder einen Hash hat, darf es weitere Skripte laden, die selbst weder eine Nonce noch einen Hash haben. Das Vertrauen, das einem Skript durch eine Nonce oder einen Hash gewährt wird, überträgt sich also auf die von ihm geladenen Skripte – und auf die Skripte, die _diese_ wiederum laden.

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

Es enthält ein Skript namens „main.js“, das ein weiteres Skript namens „main2.js“ erstellt und hinzufügt:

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

Das Skript „main.js“ darf geladen werden, weil sein Hash mit dem Wert in der CSP übereinstimmt. Sein Versuch, „main2.js“ zu laden, schlägt jedoch fehl.

Wenn wir `'strict-dynamic'` zur CSP hinzufügen, darf „main.js“ auch „main2.js“ laden:

```http
Content-Security-Policy:
  script-src 'sha256-gEh1+8U9S1vkEuQSmmUMTZjyNSu5tIoECP4UXIEjMTk='
  'strict-dynamic'
```

Das Schlüsselwort `'strict-dynamic'` erleichtert das Erstellen und Pflegen nonce- oder hashbasierter CSPs erheblich, besonders wenn eine Website Drittanbieter-Skripte verwendet. Allerdings macht es Ihre CSP weniger sicher: Wenn die eingebundenen Skripte `<script>`-Elemente auf Grundlage potenzieller XSS-Quellen erstellen, schützt die CSP nicht davor.

#### Inline-JavaScript und `eval()` umgestalten

Wie oben beschrieben, ist Inline-JavaScript in einer CSP standardmäßig nicht zulässig. Mit Nonces oder Hashes können Entwickler zwar Inline-`<script>`-Tags verwenden, andere unzulässige Muster müssen sie aber dennoch aus dem Code entfernen. Dazu zählen Inline-Event-Handler, `javascript:`-URLs und Verwendungen von `eval()`. Inline-Event-Handler sollten beispielsweise in der Regel durch Aufrufe von [`addEventListener()`](/de/docs/Web/API/EventTarget/addEventListener) ersetzt werden:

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

Mit der Direktive [`frame-ancestors`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors) können Sie steuern, welche Dokumente dieses Dokument gegebenenfalls in einen verschachtelten Browsing-Kontext wie ein {{htmlelement("iframe")}} einbetten dürfen. Dies schützt wirksam vor Clickjacking-Angriffen, denn diese setzen voraus, dass die angegriffene Website in eine von Angreifern kontrollierte Website eingebettet wird.

Die Syntax von `frame-ancestors` ist eine Teilmenge der Syntax von Fetch-Direktiven: Sie können entweder das einzelne Schlüsselwort `'none'` oder einen beziehungsweise mehrere Quellausdrücke angeben. Als Quellausdrücke sind allerdings nur Schemata, Hostnamen oder das Schlüsselwort `'self'` zulässig.

Sofern Ihre Website nicht eingebettet werden muss, sollten Sie `frame-ancestors` auf `'none'` setzen:

```http
Content-Security-Policy: frame-ancestors 'none'
```

Diese Direktive ist ein flexiblerer Ersatz für den Header {{httpheader("X-Frame-Options")}}.

## Unsichere Anfragen auf HTTPS umstellen

Webentwicklern wird dringend empfohlen, sämtliche Inhalte über HTTPS bereitzustellen. Bei der Umstellung einer Website auf HTTPS kommt es gelegentlich vor, dass das Hauptdokument bereits über HTTPS, seine Ressourcen aber noch über HTTP bereitgestellt werden – beispielsweise mit folgendem Markup:

```html
<script src="http://example.org/my-cat.js"></script>
```

Dies wird als _Mixed Content_ bezeichnet. Unsichere Ressourcen schwächen den Schutz durch HTTPS erheblich. Nach dem von Browsern implementierten [Mixed-Content-Algorithmus](/de/docs/Web/Security/Defenses/Mixed_content) werden unsichere Ressourcen eines über HTTPS bereitgestellten Dokuments in „aktualisierbare Inhalte“ und „blockierbare Inhalte“ eingeteilt. Aktualisierbare Inhalte werden auf HTTPS umgestellt; blockierbare Inhalte werden blockiert, wodurch die Seite möglicherweise nicht mehr richtig funktioniert.

Die endgültige Lösung für Mixed Content besteht darin, alle Ressourcen über HTTPS zu laden. Selbst wenn eine Website alle Inhalte über HTTPS bereitstellen kann, kann es für Entwickler jedoch sehr schwierig – bei archivierten Inhalten mitunter praktisch unmöglich – sein, alle zum Laden von Ressourcen verwendeten URLs umzuschreiben.

Die Direktive [`upgrade-insecure-requests`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/upgrade-insecure-requests) soll dieses Problem lösen. Sie hat keinen Wert: Um sie festzulegen, nehmen Sie einfach ihren Namen auf:

```http
Content-Security-Policy: upgrade-insecure-requests
```

Wenn diese Direktive für ein Dokument gesetzt ist, stellt der Browser HTTP-URLs in folgenden Fällen automatisch auf HTTPS um:

- Anfragen zum Laden von Ressourcen wie Bildern, Skripten oder Schriftarten;
- Navigationsanfragen, etwa über Linkziele, die denselben Ursprung wie das Dokument haben;
- Navigationsanfragen in verschachtelten Browsing-Kontexten wie iframes;
- das Absenden von Formularen.

Navigationsanfragen auf oberster Ebene, deren Ziel einen anderen Ursprung hat, werden dagegen nicht umgestellt.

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

Der Browser stellt den ersten Link auf HTTPS um, den zweiten jedoch nicht, da dieser zu einem anderen Ursprung führt.

Diese Direktive ersetzt nicht den Header {{httpheader("Strict-Transport-Security")}} (auch HSTS genannt), da sie externe Links zu einer Website nicht auf HTTPS umstellt. Websites sollten sowohl diese Direktive als auch den Header `Strict-Transport-Security` verwenden.

## Verwendung von Trusted Types vorschreiben

Mit den Direktiven [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) und [`trusted-types`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/trusted-types) können Sie sich gegen clientseitige [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) schützen. Sie stellen sicher, dass Eingaben eine Transformation durchlaufen haben, die sie sicher macht, bevor sie an eine Webplattform-API übergeben werden, die sie andernfalls als Code ausführen könnte.
Mit den Direktiven [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) und [`trusted-types`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/trusted-types) lässt sich die Verwendung der [Trusted Types API](/de/docs/Web/API/Trusted_Types_API) erzwingen.
So können Sie clientseitige [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) abwehren, indem Sie vorschreiben, dass jede Eingabe eine Transformationsfunktion durchlaufen muss. Dadurch kann sie sicher gemacht werden, bevor sie an eine Webplattform-API übergeben wird, die sie andernfalls als Code ausführen könnte.

### Injection Sinks und Bereinigung

Einige APIs der Webplattform werden als _Injection Sinks_ bezeichnet. Diese APIs nehmen Eingaben entgegen, üblicherweise als String, und können sie als Code interpretieren. In diesem Leitfaden haben wir bereits `eval()` betrachtet. Es gibt jedoch viele weitere Injection Sinks, etwa [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) und [`Document.write()`](/de/docs/Web/API/Document/write).

Wenn Angreifer Ihrer Website speziell präparierte Eingaben liefern können und die Website diese an einen Injection Sink übergibt, können sie schädlichen Code ausführen.

Einige Injection Sinks wie `eval()` lassen sich nur sehr schwer sicher verwenden. Wie bereits erläutert, [blockiert eine CSP sie normalerweise vollständig](#eval_and_similar_apis). Andere können sicherer gemacht werden, indem die Eingaben so verarbeitet werden, dass unsichere Bestandteile entfernt werden. Dieses Verfahren heißt [_Bereinigung_](/de/docs/Web/Security/Attacks/XSS#sanitization).

### Die Trusted Types API

Mit der [Trusted Types API](/de/docs/Web/API/Trusted_Types_API) können Sie _Trusted Types_ statt Strings an Injection Sinks übergeben. Trusted Types sind Objekte, die entstehen, wenn potenziell gefährliche Eingaben eine Transformationsfunktion durchlaufen. Üblicherweise bereinigt diese Transformation die Eingabe, indem sie Bestandteile entfernt, die eine Ausführung als Code ermöglichen könnten, etwa {{htmlelement("script")}}-Tags.

Standardmäßig kann Ihr Code entweder Trusted Types oder unbereinigte Strings an Injection Sinks übergeben. Wenn Sie jedoch die Direktive [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) mit dem Wert `'script'` in Ihre CSP aufnehmen, erlaubt der Browser Ihrer Website nur noch, Trusted Types an Injection Sinks zu übergeben. Der folgende Code löst beispielsweise eine Ausnahme aus:

```js example-bad
const possiblyXSS = "<p>I might be XSS</p>";
const target = document.querySelector("#target");

target.innerHTML = possiblyXSS;
// Will throw an exception if `require-trusted-types-for` is set
```

Trusted-Type-Objekte werden mit einem benutzerdefinierten _Richtlinienobjekt_ erstellt. Ihr Code kann beliebige Richtlinienobjekte erstellen – auch solche, deren Transformationsfunktion die Eingabe gar nicht bereinigt und daher keinen Schutz bietet. Um dieses Risiko zu verringern, können Sie die Direktive [`trusted-types`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/trusted-types) aufnehmen. Sie führt die Namen zulässiger Richtlinien auf, und der Browser erlaubt nur die Verwendung dieser benannten Richtlinien.

## Ihre Richtlinie testen

Um die Bereitstellung zu erleichtern, kann eine CSP im reinen Berichtsmodus eingesetzt werden.
Die Richtlinie wird dann nicht durchgesetzt. Verstöße werden jedoch an den in der Richtlinie angegebenen Reporting-Endpunkt gesendet. Mit einem Header für den reinen Berichtsmodus können Sie außerdem eine künftige Fassung der Richtlinie testen, ohne sie tatsächlich bereitzustellen.

Sie können Ihre Richtlinie über den HTTP-Header {{HTTPHeader("Content-Security-Policy-Report-Only")}} angeben:

```http
Content-Security-Policy-Report-Only: policy
```

Wenn sowohl ein {{HTTPHeader("Content-Security-Policy-Report-Only")}}-Header als auch ein {{HTTPHeader("Content-Security-Policy")}}-Header in derselben Antwort vorhanden sind, werden beide Richtlinien berücksichtigt.
Die in `Content-Security-Policy`-Headern angegebene Richtlinie wird durchgesetzt. Die `Content-Security-Policy-Report-Only`-Richtlinie erzeugt dagegen Berichte, wird aber nicht durchgesetzt.

Anders als eine normale Content Security Policy kann eine Richtlinie im reinen Berichtsmodus nicht in einem `<meta>`-Element übermittelt werden.

### Berichte über Verstöße

Die empfohlene Methode zur Meldung von CSP-Verstößen ist die [Reporting API](/de/docs/Web/API/Reporting_API): Definieren Sie Endpunkte in {{HTTPHeader("Reporting-Endpoints")}} und legen Sie mit der Direktive {{CSP("report-to")}} des Headers `Content-Security-Policy` einen davon als Ziel für CSP-Berichte fest.

> [!WARNING]
> Sie können auch die CSP-Direktive {{CSP("report-uri")}} verwenden, um eine Ziel-URL für Berichte über CSP-Verstöße festzulegen.
> Dabei wird über eine `POST`-Operation mit dem {{HTTPHeader("Content-Type")}} `application/csp-report` ein etwas anders aufgebauter JSON-Bericht gesendet.
> Dieser Ansatz ist veraltet. Sie sollten jedoch beide Direktiven angeben, bis {{CSP("report-to")}} von allen Browsern unterstützt wird.
> Weitere Informationen zu diesem Ansatz finden Sie unter {{CSP("report-uri")}}.

Ein Server kann Clients über den HTTP-Antwort-Header {{HTTPHeader("Reporting-Endpoints")}} mitteilen, wohin Berichte gesendet werden sollen.
Dieser Header definiert eine oder mehrere Endpunkt-URLs als kommagetrennte Liste.
Um beispielsweise einen Reporting-Endpunkt namens `csp-endpoint` zu definieren, der Berichte unter `https://example.com/csp-reports` entgegennimmt, könnte der Antwort-Header des Servers so aussehen:

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
```

Wenn Sie mehrere Endpunkte für unterschiedliche Berichtstypen verwenden möchten, geben Sie diese wie folgt an:

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports",
                     hpkp-endpoint="https://example.com/hpkp-reports"
```

Anschließend können Sie mit der Direktive {{CSP("report-to")}} des Headers `Content-Security-Policy` festlegen, welcher der definierten Endpunkte für Berichte verwendet werden soll.
Um beispielsweise Berichte über CSP-Verstöße bei `default-src` an `https://example.com/csp-reports` zu senden, könnten Sie folgende Antwort-Header verwenden:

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

Sie müssen einen Server einrichten, der Berichte mit dem angegebenen JSON-Format und Content-Type entgegennimmt.
Dieser Server kann die eingehenden Berichte anschließend so speichern oder verarbeiten, wie es Ihren Anforderungen am besten entspricht.

## Siehe auch

- [CSP-Fehler und -Warnungen](/de/docs/Web/HTTP/Guides/CSP/Errors)
- [Cross-Site-Scripting mit einer strikten Content Security Policy eindämmen](https://web.dev/articles/strict-csp) auf web.dev (2024)
- [Content Security Policy: A successful mess between hardening and mitigation](https://infocondb.org/con/locomocosec/locomocosec-2019/content-security-policy-a-successful-mess-between-hardening-and-mitigation)
- [Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) auf owasp.org
- [CSP Evaluator](https://csp-evaluator.withgoogle.com/)
