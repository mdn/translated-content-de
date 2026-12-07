---
title: Cross-Site-Scripting (XSS)
slug: Web/Security/Attacks/XSS
l10n:
  sourceCommit: 5268e5f9cc9a3ca9692d7fcac4573942bead9c25
---

Bei einem Cross-Site-Scripting-Angriff (XSS) gelingt es einem Angreifer, eine Zielwebsite dazu zu bringen, schädlichen Code auszuführen, als wäre er Teil der Website.

## Überblick

Ein Webbrowser lädt Code von vielen verschiedenen Websites herunter und führt ihn auf dem Computer des Benutzers aus. Einige dieser Websites sind besonders vertrauenswürdig und werden möglicherweise für sensible Vorgänge wie Finanztransaktionen oder medizinische Beratung genutzt. Bei anderen, etwa einer Website für Gelegenheitsspiele, besteht möglicherweise kein solches Vertrauensverhältnis. Eine Grundlage des Sicherheitsmodells des Browsers ist, dass diese Websites voneinander getrennt bleiben: Code von einer Website darf nicht auf Objekte oder {{Glossary("credential", "Anmeldedaten")}} einer anderen Website zugreifen können. Dies wird als [Same-Origin-Policy](/de/docs/Web/Security/Defenses/Same-origin_policy) bezeichnet.

![Diagramm zweier Websites im Browser, die voneinander getrennt sind](same-origin.svg)

Bei einem erfolgreichen XSS-Angriff umgeht der Angreifer die Same-Origin-Policy, indem er die Zielwebsite dazu bringt, schädlichen Code in ihrem eigenen Kontext auszuführen, als stamme er von derselben Origin. Der Code kann dann alles tun, was auch der eigene Code der Website tun kann, beispielsweise:

- Auf den gesamten Inhalt der geladenen Seiten der Website sowie auf Inhalte im lokalen Speicher zugreifen und/oder diese ändern
- HTTP-Anfragen mit den Anmeldedaten des Benutzers senden und sich dadurch als Benutzer ausgeben oder auf sensible Daten zugreifen

![Diagramm von Angreifercode, der auf der Zielwebsite ausgeführt wird](xss.svg)

Alle XSS-Angriffe setzen voraus, dass eine Website zwei Dinge tut:

1. Sie akzeptiert Eingaben, die von einem Angreifer stammen könnten.
2. Sie fügt diese Eingaben in eine Seite ein, ohne sie zu _bereinigen_: Das heißt, sie stellt nicht sicher, dass die Eingaben nicht als JavaScript ausgeführt werden können.

## Zwei XSS-Beispiele

In diesem Abschnitt betrachten wir zwei Beispielseiten, die für einen XSS-Angriff anfällig sind.

### Code-Injektion im Browser

Nehmen wir an, die Website der Bank des Benutzers lautet `my-bank.example.com`. Der Benutzer ist dort normalerweise angemeldet, und Code auf der Website kann auf seine Kontodaten zugreifen und Transaktionen ausführen. Die Website möchte eine personalisierte Willkommensnachricht für den aktuellen Benutzer anzeigen. Sie zeigt die Begrüßung in einem {{htmlelement("Heading_Elements", "heading")}}-Element an:

```html
<h1 id="welcome"></h1>
```

Die Seite erwartet den Namen des aktuellen Benutzers in einem [URL-Parameter](/de/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL#parameters). Sie liest den Parameterwert aus und erstellt daraus eine personalisierte Begrüßung:

```js
const params = new URLSearchParams(window.location.search);
const user = params.get("user");
const welcome = document.querySelector("#welcome");

welcome.innerHTML = `Welcome back, ${user}!`;
```

Angenommen, diese Seite wird unter `https://my-bank.example.com/welcome` bereitgestellt. Um die Schwachstelle auszunutzen, sendet ein Angreifer dem Benutzer einen Link wie diesen:

```html
<a
  href="https://my-bank.example.com/welcome?user=<img src=x onerror=alert('hello!')>">
  Get a free kitten!</a
>
```

Wenn der Benutzer auf den Link klickt:

1. Der Browser lädt die Seite.
2. Die Seite liest den URL-Parameter namens `user` aus. Sein Wert ist `<img src=x onerror=alert("hello!")>`.
3. Anschließend weist die Seite diesen Wert der `innerHTML`-Eigenschaft des `welcome`-Elements zu. Dadurch entsteht ein neues {{htmlelement("img")}}-Element mit dem `src`-Attributwert `x`.
4. Da der `src`-Wert einen Fehler verursacht, wird die [Event-Handler-Eigenschaft](/de/docs/Learn_web_development/Core/Scripting/Events#inline_event_handlers_%e2%80%94_dont_use_these) `onerror` ausgeführt. So kann der Angreifer seinen Code auf der Seite ausführen.

In diesem Fall zeigt der Code nur eine Meldung an. Auf einer echten Banking-Website könnte der Angreifercode jedoch alles tun, was auch der Frontend-Code der Bank tun kann.

### Code-Injektion auf dem Server

Betrachten wir als weiteres Beispiel eine Website mit einer Suchfunktion. Das HTML der Suchseite könnte so aussehen:

```html
<h1>Search</h1>

<form action="/results">
  <label for="mySearch">Search for an item:</label>
  <input id="mySearch" type="search" name="search" />
  <input type="submit" />
</form>
```

Wenn der Benutzer einen Suchbegriff eingibt und auf „Submit“ klickt, sendet der Browser eine GET-Anfrage an „/results“. Der Suchbegriff wird dabei als URL-Parameter übergeben:

```plain
https://example.org/results?search=bananas
```

Der Server möchte eine Liste von Suchergebnissen mit einer Überschrift anzeigen, aus der hervorgeht, wonach der Benutzer gesucht hat. Dazu liest er den Suchbegriff aus dem URL-Parameter aus. In [Express](/de/docs/Learn_web_development/Extensions/Server-side/Express_Nodejs) könnte das so aussehen:

```js
app.get("/results", (req, res) => {
  const searchQuery = req.query.search;
  const results = getResults(searchQuery); // Implementation not shown
  res.send(`
   <h1>You searched for ${searchQuery}</h1>
   <p>Here are the results: ${results}</p>`);
});
```

Um diese Schwachstelle auszunutzen, sendet ein Angreifer dem Benutzer einen Link wie diesen:

```html
<a href="http://example.org/results?search=<img src=x onerror=alert('hello')">
  Get a free kitten!</a
>
```

Wenn der Benutzer auf den Link klickt:

1. Der Browser sendet eine GET-Anfrage an den Server. Der URL-Parameter der Anfrage enthält den schädlichen Code.
2. Der Server liest den Wert des URL-Parameters aus und bettet ihn in die Seite ein.
3. Der Server sendet die Seite an den Browser zurück, der sie verarbeitet und den Code ausführt.

## Anatomie eines XSS-Angriffs

Wie alle XSS-Angriffe sind diese beiden Beispiele möglich, weil die Website:

1. Eingaben verwendet, die von einem Angreifer stammen könnten.
2. Die Eingaben ohne Bereinigung in die Seite einfügt.

In beiden Beispielen dient derselbe Weg als Einfallstor für die schädliche Eingabe: der URL-Parameter. Angreifer können jedoch auch andere Wege nutzen.

Betrachten wir beispielsweise einen Blog mit Kommentaren. In einem solchen Fall:

1. Erlaubt die Website allen Benutzern, über ein {{htmlelement("form")}}-Element Kommentare einzureichen.
2. Speichert sie die Kommentare in einer Datenbank.
3. Fügt sie die Kommentare in Seiten ein, die sie anderen Benutzern bereitstellt.

Werden die Kommentare nicht bereinigt, können sie als Einfallstor für XSS dienen. Diese Art von Angriff wird auch als _gespeichertes_ oder _persistentes_ XSS bezeichnet. Sie ist besonders schwerwiegend, weil der infizierte Inhalt bei jedem Aufruf der Seite an alle Benutzer ausgeliefert wird.

### Clientseitiges und serverseitiges XSS

Ein wesentlicher Unterschied zwischen den beiden Beispielen besteht darin, dass der schädliche Code an unterschiedlichen Stellen der Codebasis eingeschleust wird. Das spiegelt die jeweilige Architektur der Websites wider.

Eine Website mit clientseitigem Rendering, etwa eine {{Glossary("SPA", "Single-Page-App")}}, verändert Seiten im Browser. Dazu verwendet sie Web-APIs wie [`document.createElement()`](/de/docs/Web/API/Document/createElement) – entweder direkt oder indirekt über ein Framework wie React. Während dieses Vorgangs kann eine XSS-Injektion stattfinden. Das geschieht im ersten Beispiel: Ein auf der Seite ausgeführtes Skript weist den Wert des URL-Parameters der Eigenschaft [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) zu, die den Wert als HTML-Code interpretiert. So wird der schädliche Code im Browser eingeschleust.

Eine Website mit serverseitigem Rendering erstellt Seiten auf dem Server, meist indem sie mithilfe eines Frameworks wie Django oder Express Werte in Seitenvorlagen einfügt. Eine XSS-Injektion findet in diesem Fall, wenn überhaupt, während der Verarbeitung der Vorlage auf dem Server statt. Das zeigt das zweite Beispiel: Der Express-Code fügt den Wert des URL-Parameters in das zurückgegebene Dokument ein. Der XSS-Code wird anschließend ausgeführt, wenn der Browser die Seite verarbeitet.

Der grundsätzliche Ansatz zur Abwehr ist in beiden Fällen derselbe. Im nächsten Abschnitt gehen wir näher darauf ein. Die konkreten Werkzeuge und APIs unterscheiden sich jedoch.

## Schutz vor XSS

Wenn Sie externe Eingaben in Seiten Ihrer Website einfügen müssen, gibt es zwei wesentliche Schutzmaßnahmen gegen XSS:

1. Verwenden Sie _Ausgabekodierung_ und _Bereinigung_, damit Eingaben nicht ausführbar werden. Wenn Sie Inhalte im Browser rendern, können Sie mit der [Trusted Types API](/de/docs/Web/API/Trusted_Types_API) sicherstellen, dass Eingaben eine Bereinigungsfunktion durchlaufen, bevor sie in die Seite eingefügt werden.
2. Verwenden Sie eine [Content Security Policy](/de/docs/Web/HTTP/Guides/CSP) (CSP), um dem Browser vorzugeben, welche JavaScript- oder CSS-Ressourcen er ausführen darf. Dies ist eine zusätzliche Schutzmaßnahme: Falls die erste Maßnahme versagt und ausführbare Eingaben auf eine Seite gelangen, sollte eine korrekt konfigurierte CSP verhindern, dass der Browser sie ausführt.

### Ausgabekodierung

Bei der _Ausgabekodierung_ werden Zeichen in einer Eingabezeichenfolge, die potenziell gefährlich sind, maskiert. Dadurch werden sie als Text behandelt und nicht als Teil einer Sprache wie HTML interpretiert.

Das ist die richtige Wahl, wenn Eingaben als Text behandelt werden sollen – etwa wenn Ihre Website Vorlagen verwendet, die Eingaben in Inhalte einfügen, wie in diesem Auszug aus einer [Django-Vorlage](https://docs.djangoproject.com/en/stable/ref/templates/language/):

```django
<p>You searched for \{{ search_term }}.</p>
```

Die meisten modernen Template-Engines führen die Ausgabekodierung automatisch durch. Die Template-Engine von Django nimmt beispielsweise folgende Umwandlungen vor:

- `<` wird zu `&lt;`

- `>` wird zu `&gt;`

- `'` wird zu `&#x27;`

- `"` wird zu `&quot;`

- `&` wird zu `&amp;`

Wenn Sie also `<img src=x onerror=alert('XSS!')>` an die obige Django-Vorlage übergeben, wird die Eingabe zu `&lt;img src=x onerror=alert(&#x27;XSS!&#x27;)&gt;` umgewandelt und als folgender Text angezeigt:

> Sie haben nach &lt;img src=x onerror=alert('XSS!')&gt; gesucht.

Auch beim clientseitigen Rendering mit React werden in JSX eingebettete Werte automatisch kodiert. Betrachten Sie beispielsweise diese JSX-Komponente:

```jsx
import React from "react";

export function App(props) {
  return <div>Hello, {props.name}!</div>;
}
```

Wenn wir `<img src=x onerror=alert('XSS!')>` an `props.name` übergeben, wird Folgendes gerendert:

> Hallo, &lt;img src=x onerror=alert('XSS!')&gt;!

Eine der wichtigsten Maßnahmen zur Verhinderung von XSS-Angriffen ist die Verwendung einer bewährten Template-Engine mit zuverlässiger Ausgabekodierung. Lesen Sie deren Dokumentation, um mögliche Einschränkungen des angebotenen Schutzes zu verstehen.

#### Dokumentkontexte

Selbst wenn Sie eine Template-Engine verwenden, die HTML automatisch kodiert, müssen Sie darauf achten, an welcher Stelle des Dokuments Sie nicht vertrauenswürdige Inhalte einfügen. Angenommen, Sie haben eine Django-Vorlage wie diese:

```django
<div>\{{ my_input }}</div>
```

In diesem Kontext befindet sich die Eingabe innerhalb von `<div>`-Tags, sodass der Browser sie als HTML interpretiert. Sie müssen sich daher gegen den Fall schützen, dass `my_input` HTML mit ausführbarem Code enthält, etwa `<img src=x onerror="alert('XSS')">`. Die in Django integrierte Ausgabekodierung verhindert diesen Angriff, indem sie Zeichen wie `<` und `>` als HTML-Entities `&lt;` und `&gt;` kodiert.

Angenommen jedoch, die Vorlage sieht so aus:

```django
<div \{{ my_input }}></div>
```

In diesem Kontext behandelt der Browser die Variable `my_input` als HTML-Attribut. Da Django Anführungszeichen kodiert (`"` → `&quot;`, `'` → `&#x27;`), wird die Payload `onmouseover="alert('XSS')"` nicht ausgeführt.
Eine Payload ohne Anführungszeichen wie `onmouseover=alert(1)` (oder eine mit Backticks wie ``onmouseover=alert(`XSS`)``) wird dagegen weiterhin ausgeführt: Attributwerte müssen nicht in Anführungszeichen stehen, und Backticks werden standardmäßig nicht maskiert.

Der Browser verwendet unterschiedliche Regeln, um die verschiedenen Teile einer Webseite zu verarbeiten – HTML-Elemente und deren Inhalt, HTML-Attribute, Inline-Styles und Inline-Skripte. Welche Kodierung erforderlich ist, hängt vom Kontext ab, in den die Eingabe eingefügt wird.

Was in einem Kontext sicher ist, kann in einem anderen unsicher sein. Deshalb müssen Sie den Kontext verstehen, in den Sie nicht vertrauenswürdige Inhalte einfügen, und die dafür erforderlichen besonderen Maßnahmen umsetzen.

- **HTML-Kontexte**: Eingaben zwischen den Tags der meisten HTML-Elemente (außer {{htmlelement("style")}} oder {{htmlelement("script")}}) werden als HTML interpretiert. Die Kodierung durch Template-Engines ist hauptsächlich auf diesen Kontext ausgerichtet.
- **HTML-Attributkontexte**: Ob es sicher ist, Eingaben als HTML-Attributwerte einzufügen, hängt vom jeweiligen Attribut ab. Insbesondere Event-Handler-Attribute wie `onblur` sind unsicher; dasselbe gilt für das Attribut [`src`](/de/docs/Web/HTML/Reference/Elements/iframe#src) des {{htmlelement("iframe")}}-Elements.

  Außerdem müssen Platzhalter für eingefügte Attributwerte in Anführungszeichen stehen. Andernfalls kann ein Angreifer möglicherweise ein weiteres unsicheres Attribut in den bereitgestellten Wert einschleusen. In dieser Vorlage steht der eingefügte Wert nicht in Anführungszeichen:

  ```django example-bad
  <div class=\{{ my_class }}>...</div>
  ```

  Ein Angreifer kann dies ausnutzen, um mit einer Eingabe wie `some_id onmouseover=alert(1)` ein Event-Handler-Attribut einzuschleusen. Um den Angriff zu verhindern, setzen Sie den Platzhalter in Anführungszeichen:

  ```django example-good
    <div class="\{{ my_class }}">...</div>
  ```

- **JavaScript- und CSS-Kontexte**: Eingaben innerhalb von {{htmlelement("script")}}- oder {{htmlelement("style")}}-Tags einzufügen, ist fast immer unsicher.

### Bereinigung

Template-Engines erlauben Entwicklern in der Regel, die Ausgabekodierung zu deaktivieren. Das ist erforderlich, wenn Entwickler nicht vertrauenswürdige Inhalte als HTML statt als Text einfügen möchten. In Django deaktiviert beispielsweise der Filter [`safe`](https://docs.djangoproject.com/en/stable/ref/templates/language/#how-to-turn-it-off) die Ausgabekodierung; in React hat [`dangerouslySetInnerHTML`](https://react.dev/reference/react-dom/components/common#dangerously-setting-the-inner-html) denselben Effekt.

In diesem Fall müssen die Entwickler durch Bereinigung selbst sicherstellen, dass der Inhalt unbedenklich ist.

_Bereinigung_ bezeichnet das Entfernen unsicherer Bestandteile aus einer HTML-Zeichenfolge, beispielsweise von {{htmlelement("script")}}-Tags oder Inline-Event-Handlern. Da eine korrekte Bereinigung ebenso schwierig ist wie eine korrekte Ausgabekodierung, empfiehlt es sich, dafür eine bewährte Bibliothek eines Drittanbieters zu verwenden. [DOMPurify](https://github.com/cure53/DOMPurify) wird von vielen Fachleuten empfohlen, darunter [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html#html-sanitization).

Betrachten Sie beispielsweise diese HTML-Zeichenfolge:

```html
<div>
  <img src="x" onerror="alert('hello!')" />
  <script>
    alert("hello!");
  </script>
</div>
```

Wenn wir sie an DOMPurify übergeben, wird Folgendes zurückgegeben:

```html
<div>
  <img src="x" />
</div>
```

### Trusted Types

Eine Funktion zu haben, die eine Eingabezeichenfolge bereinigen kann, ist eine Sache. Alle Stellen in einer Codebasis zu finden, an denen Eingabezeichenfolgen bereinigt werden müssen, kann jedoch selbst eine sehr schwierige Aufgabe sein.

Wenn Sie clientseitiges Rendering im Browser implementieren, gibt es eine Reihe von Web-APIs, deren Verwendung mit nicht bereinigten, nicht vertrauenswürdigen Inhalten unsicher ist.

Die folgenden APIs interpretieren beispielsweise ihre Zeichenfolgenargumente als HTML und verwenden sie, um das DOM der Seite zu aktualisieren:

- [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) (wird intern auch von Reacts `dangerouslySetInnerHTML` verwendet)
- [`Element.outerHTML`](/de/docs/Web/API/Element/outerHTML)
- [`Element.insertAdjacentHTML()`](/de/docs/Web/API/Element/insertAdjacentHTML)
- [`Document.write()`](/de/docs/Web/API/Document/write)

Andere APIs führen ihre Argumente direkt als JavaScript aus. Beispiele dafür sind:

- [`eval()`](/de/docs/Web/JavaScript/Reference/Global_Objects/eval)
- [`Window.setTimeout()`](/de/docs/Web/API/Window/setTimeout) und [`Window.setInterval()`](/de/docs/Web/API/Window/setInterval)

Mit der [Trusted Types API](/de/docs/Web/API/Trusted_Types_API) können Entwickler sicherstellen, dass Eingaben immer bereinigt werden, bevor sie an eine dieser APIs übergeben werden.

Entscheidend für die Durchsetzung von Trusted Types ist die CSP-Direktive [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for). Wenn diese Direktive gesetzt ist, löst die Übergabe von Zeichenfolgenargumenten an unsichere APIs eine Ausnahme aus:

```js example-bad
const userInput = "I might be XSS";
const element = document.querySelector("#container");

element.innerHTML = userInput; // Throws a TypeError
```

Stattdessen müssen Entwickler einen _Trusted Type_ an eine dieser APIs übergeben. Ein Trusted Type ist ein Objekt, das aus einer Zeichenfolge durch ein [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy)-Objekt erzeugt wird. Dessen Implementierung legen die Entwickler fest. Zum Beispiel:

```js example-good
// Create a policy that can create TrustedHTML values
// by sanitizing the input strings with DOMPurify library.
const sanitizer = trustedTypes.createPolicy("my-policy", {
  createHTML: (input) => DOMPurify.sanitize(input),
});

const userInput = "I might be XSS";
const element = document.querySelector("#container");

const trustedHTML = sanitizer.createHTML(userInput);
element.innerHTML = trustedHTML;
```

> [!NOTE]
> Die Trusted Types API stellt keine Bereinigungsfunktion bereit. Sie ist ein Framework, mit dem Entwickler sicherstellen können, dass eine von ihnen bereitgestellte Bereinigungsfunktion aufgerufen wurde. Im obigen Beispiel verwenden die Entwickler DOMPurify innerhalb des Trusted-Types-Frameworks zur Bereinigung von HTML für entsprechende Einfügestellen.

### Eine CSP einsetzen

Ausgabekodierung und Bereinigung sollen verhindern, dass schädliche Skripte auf die Seiten einer Website gelangen. Eine der Hauptaufgaben einer Content Security Policy besteht darin, die Ausführung schädlicher Skripte zu verhindern, selbst wenn sie sich bereits auf einer Seite befinden. Sie dient also als zusätzliche Absicherung, falls die anderen Schutzmaßnahmen versagen.

Zur Eindämmung von XSS mit einer CSP wird eine [strenge CSP](/de/docs/Web/HTTP/Guides/CSP#strict_csp) empfohlen. Sie verwendet eine [Nonce](/de/docs/Web/HTTP/Guides/CSP#nonces) oder einen [Hash](/de/docs/Web/HTTP/Guides/CSP#hashes), um dem Browser mitzuteilen, welche Skripte im Dokument erwartet werden. Gelingt es einem Angreifer, schädliche `<script>`-Elemente einzufügen, fehlt ihnen die richtige {{Glossary("Nonce", "Nonce")}} oder der richtige Hash, und der Browser führt sie nicht aus. Darüber hinaus werden verschiedene häufige XSS-Angriffswege vollständig unterbunden: Inline-Event-Handler, `javascript:`-URLs und APIs wie `eval()`, die ihre Argumente als JavaScript ausführen.

## Checkliste der Schutzmaßnahmen

- Wenn Sie Eingaben im Browser oder auf dem Server in eine Seite einfügen, verwenden Sie eine Template-Engine, die Ausgabekodierung durchführt.
- Achten Sie auf den Kontext, in den Sie Eingaben einfügen, und stellen Sie sicher, dass dort die passende Ausgabekodierung erfolgt.
- Wenn Sie Eingaben als HTML einfügen müssen, bereinigen Sie sie mit einer bewährten Bibliothek. Erfolgt dies im Browser, verwenden Sie das Trusted-Types-Framework, um sicherzustellen, dass Ihre Bereinigungsfunktion die Eingaben verarbeitet.
- Implementieren Sie eine strenge CSP.

## Siehe auch

- [Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) auf [owasp.org](https://owasp.org/)
