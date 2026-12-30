---
title: Einführung in Express/Node
slug: Learn_web_development/Extensions/Server-side/Express_Nodejs/Introduction
l10n:
  sourceCommit: 5e297b14adb56c580de43c29fe2c58807ba19c8d
---

{{NextMenu("Learn_web_development/Extensions/Server-side/Express_Nodejs/development_environment", "Learn_web_development/Extensions/Server-side/Express_Nodejs")}}

In diesem ersten Artikel über Express beantworten wir die Fragen „Was ist Node?“ und „Was ist Express?“ und geben Ihnen einen Überblick darüber, was das Web-Framework Express auszeichnet. Wir stellen die wichtigsten Funktionen und einige der grundlegenden Bausteine einer Express-Anwendung vor. Eine Entwicklungsumgebung, in der Sie diese ausprobieren können, haben Sie zu diesem Zeitpunkt allerdings noch nicht.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        Ein allgemeines Verständnis der <a href="/de/docs/Learn_web_development/Extensions/Server-side/First_steps">serverseitigen Webprogrammierung</a> und insbesondere der Funktionsweise von <a href="/de/docs/Learn_web_development/Extensions/Server-side/First_steps/Client-Server_overview">Client-Server-Interaktionen auf Websites</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Ziel:</th>
      <td>
        Sie lernen kennen, was Express ist, wie es mit Node zusammenhängt, welche Funktionen es bietet und aus welchen grundlegenden Bausteinen eine Express-Anwendung besteht.
      </td>
    </tr>
  </tbody>
</table>

## Einführung in Node

[Node](https://nodejs.org/) (genauer: _Node.js_) ist eine plattformübergreifende Open-Source-Laufzeitumgebung, mit der Entwickler alle Arten von serverseitigen Werkzeugen und Anwendungen in {{Glossary("JavaScript", "JavaScript")}} erstellen können.
Die Laufzeitumgebung ist für den Einsatz außerhalb eines Browsers gedacht, also direkt auf einem Computer oder unter einem Serverbetriebssystem. Deshalb enthält sie keine browserspezifischen JavaScript-APIs, bietet aber Unterstützung für herkömmliche Betriebssystem-APIs, darunter Bibliotheken für HTTP und das Dateisystem.

Aus Sicht der Webserverentwicklung bietet Node mehrere Vorteile:

- Hohe Leistung! Node wurde entwickelt, um Durchsatz und Skalierbarkeit von Webanwendungen zu optimieren, und eignet sich gut für viele häufige Aufgaben der Webentwicklung, etwa Echtzeit-Webanwendungen.
- Der Code wird in „ganz normalem JavaScript“ geschrieben. Wenn Sie sowohl clientseitigen als auch serverseitigen Code schreiben, müssen Sie daher seltener gedanklich zwischen verschiedenen Sprachen wechseln.
- JavaScript entwickelt sich schnell weiter und profitiert im Vergleich zu anderen traditionellen Webserversprachen wie Java und PHP von den neuesten Verbesserungen im Sprachdesign.
- Der Node-Paketmanager (npm) bietet Zugriff auf Hunderttausende wiederverwendbare Pakete. Er verfügt außerdem über eine hervorragende Auflösung von Abhängigkeiten und kann zur Automatisierung eines Großteils der Build-Toolchain eingesetzt werden.
- Node.js ist portabel. Es ist für alle gängigen Betriebssysteme sowie bei den meisten Webhosting-Anbietern verfügbar. Wenn Sie Ihren Server geschrieben haben, können Sie davon ausgehen, dass er ohne zusätzliche Anpassungen überall läuft.
- Node verfügt über ein sehr aktives Ökosystem von Drittanbietern und eine Entwicklergemeinschaft mit vielen Menschen, die bereit sind zu helfen.

Mit dem HTTP-Paket von Node können Sie einen einfachen Webserver erstellen.

### Hallo Node.js

Das folgende Beispiel erstellt einen Webserver, der auf HTTP-Anfragen jeglicher Art an die URL `http://127.0.0.1:8000/` wartet. Wenn eine Anfrage eingeht, antwortet das Skript mit der Zeichenfolge „Hello World“. Falls Sie Node bereits installiert haben, können Sie das Beispiel mit diesen Schritten ausprobieren:

1. Öffnen Sie ein Terminal (unter Windows ein Befehlszeilenprogramm).
2. Erstellen Sie einen Ordner für das Programm, beispielsweise `test-node`, und wechseln Sie dorthin, indem Sie den folgenden Befehl in Ihr Terminal eingeben:

   ```bash
   cd test-node
   ```

3. Erstellen Sie mit einem Texteditor Ihrer Wahl eine Datei namens `hello.mjs` und fügen Sie den folgenden Code ein:

   ```js
   // Load HTTP module
   import http from "node:http";

   const hostname = "127.0.0.1";
   const port = 8000;

   // Create HTTP server
   const server = http.createServer((req, res) => {
     // Set the response HTTP header with HTTP status and Content type
     res.writeHead(200, { "Content-Type": "text/plain" });

     // Send the response body "Hello World"
     res.end("Hello World\n");
   });

   // Prints a log once the server starts listening
   server.listen(port, hostname, () => {
     console.log(`Server running at http://${hostname}:${port}/`);
   });
   ```

4. Speichern Sie die Datei in dem zuvor erstellten Ordner.
5. Wechseln Sie zurück zum Terminal und geben Sie den folgenden Befehl ein:

   ```bash
   node hello.mjs
   ```

Rufen Sie abschließend `http://localhost:8000` in Ihrem Webbrowser auf. Links oben auf einer ansonsten leeren Webseite sollte der Text **Hello World** erscheinen.

> [!NOTE]
> Wenn Sie Node.js-Code ausprobieren möchten, ohne lokal etwas einrichten zu müssen, bietet Scrimbas [Exkurs: Das HTTP-Modul](https://scrimba.com/learn-nodejs-c00ho9qqh6/~07du?via=mdn) <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> eine interaktive Anleitung zum Einrichten eines einfachen Servers mit dem HTTP-Paket von Node.

## Web-Frameworks

Die HTTP-Bibliothek von Node stellt nur die _Grundbausteine_ bereit. Wenn Sie gängige Webfunktionen wie verschiedene HTTP-Methoden (z. B. `GET`, `POST`, `DELETE`), unterschiedliche URL-Pfade („Routen“), statische Dateien oder Templates zur dynamischen Erzeugung von Antworten umsetzen möchten, reicht Node allein nicht weit. Sie müssen den Code entweder selbst schreiben oder ein Web-Framework verwenden, statt das Rad neu zu erfinden.

## Einführung in Express

[Express](https://expressjs.com/) ist das beliebteste Web-Framework für Node.js und bildet die zugrunde liegende Bibliothek für mehrere andere beliebte Node.js-Frameworks. Es bietet Mechanismen, um:

- Handler für Anfragen mit unterschiedlichen HTTP-Methoden an verschiedenen URL-Pfaden (Routen) zu schreiben.
- Rendering-Engines für „Views“ einzubinden, um Antworten zu erzeugen, indem Daten in Templates eingefügt werden.
- Allgemeine Einstellungen einer Webanwendung festzulegen, etwa den Port für Verbindungen und den Speicherort der Templates, mit denen Antworten gerendert werden.
- An beliebiger Stelle in der Verarbeitungskette einer Anfrage zusätzliche „Middleware“ einzubinden.

Obwohl _Express_ selbst recht minimalistisch ist, haben Entwickler kompatible Middleware-Pakete für nahezu jedes Problem der Webentwicklung erstellt. Es gibt Bibliotheken für Cookies, Sessions, Benutzeranmeldungen, URL-Parameter, `POST`-Daten, Sicherheitsheader und _vieles_ mehr. Eine Liste der vom Express-Team gepflegten Middleware-Pakete finden Sie unter [Express Middleware](https://expressjs.com/en/resources/middleware/) (zusammen mit einer Liste einiger beliebter Pakete von Drittanbietern).

> [!NOTE]
> Diese Flexibilität ist ein zweischneidiges Schwert. Zwar gibt es Middleware-Pakete für nahezu jedes Problem und jede Anforderung, doch die Auswahl der richtigen Pakete kann schwierig sein. Außerdem gibt es nicht _die eine richtige Art_, eine Anwendung zu strukturieren. Viele Beispiele im Internet sind nicht optimal oder zeigen nur einen kleinen Teil dessen, was für die Entwicklung einer Webanwendung erforderlich ist.

## Woher kommen Node und Express?

Node wurde erstmals 2009 veröffentlicht, zunächst nur für Linux. Der Paketmanager npm erschien 2010; native Unterstützung für Windows kam 2012 hinzu. Wenn Sie mehr erfahren möchten, lesen Sie den Artikel auf [Wikipedia](https://en.wikipedia.org/wiki/Node.js#History).

Express wurde erstmals im November 2010 veröffentlicht. Die API liegt derzeit in der Hauptversion 5 vor. Informationen zu Änderungen in der aktuellen Version finden Sie im [Änderungsprotokoll](https://github.com/expressjs/express/releases); ausführlichere historische Versionshinweise stehen auf [GitHub](https://github.com/expressjs/express/blob/master/History.md).

## Wie beliebt sind Node und Express?

Die Beliebtheit eines Web-Frameworks ist wichtig: Sie gibt Hinweise darauf, ob es weiterhin gepflegt wird und welche Ressourcen voraussichtlich verfügbar sind, etwa Dokumentation, zusätzliche Bibliotheken und technische Unterstützung.

Es gibt kein leicht verfügbares, eindeutiges Maß für die Beliebtheit serverseitiger Frameworks. Sie können sie allerdings anhand von Größen wie der Anzahl der GitHub-Projekte und Stack-Overflow-Fragen zu den jeweiligen Plattformen abschätzen. Die bessere Frage lautet, ob Node und Express „beliebt genug“ sind, um die Probleme wenig verbreiteter Plattformen zu vermeiden. Werden sie weiterentwickelt? Können Sie Hilfe bekommen, wenn Sie sie benötigen? Können Sie bezahlte Arbeit finden, wenn Sie Express lernen?

Angesichts der vielen bekannten Unternehmen, die Express einsetzen, der Zahl der Menschen, die zur Codebasis beitragen, und der vielen kostenlosen wie kostenpflichtigen Unterstützungsangebote lautet die Antwort: Ja, _Express_ ist ein beliebtes Framework!

> [!NOTE]
> Das Node-Ökosystem gehört zu den sich am schnellsten weiterentwickelnden Ökosystemen aller Programmiersprachen. Express ist älter als die meisten seiner Konkurrenten und verliert bei Leistung, Ergonomie, Integration mit Frontend-Frameworks und ähnlichen Aspekten etwas von seinem Wettbewerbsvorsprung. Es ist jedoch schon so lange im Einsatz, dass Sie ihm weiterhin überall begegnen werden. Außerdem lassen sich die meisten Konzepte aus diesem Tutorial leicht auf neue Frameworks übertragen.

## Gibt Express eine bestimmte Vorgehensweise vor?

Web-Frameworks bezeichnen sich häufig als „opinionated“ oder „unopinionated“ – sie geben also eine bestimmte Vorgehensweise vor oder lassen die Entscheidung offen.

Frameworks, die eine bestimmte Vorgehensweise vorgeben, haben Vorstellungen davon, wie eine Aufgabe „richtig“ gelöst werden sollte. Sie ermöglichen häufig eine schnelle Entwicklung _in einem bestimmten Anwendungsbereich_, weil die passende Vorgehensweise meist gut verstanden und dokumentiert ist. Bei Problemen außerhalb ihres Hauptbereichs können sie jedoch weniger flexibel sein und bieten tendenziell weniger Auswahl bei Komponenten und Lösungsansätzen.

Frameworks, die keine bestimmte Vorgehensweise vorgeben, schränken dagegen viel weniger ein, wie Komponenten zum Erreichen eines Ziels verbunden werden oder welche Komponenten überhaupt zum Einsatz kommen. Dadurch können Entwickler leichter die für eine Aufgabe am besten geeigneten Werkzeuge einsetzen. Allerdings müssen sie diese Komponenten selbst finden.

Express gibt keine bestimmte Vorgehensweise vor. Sie können nahezu jede kompatible Middleware in fast beliebiger Reihenfolge in die Verarbeitungskette für Anfragen einfügen. Sie können die Anwendung in einer oder mehreren Dateien und mit einer beliebigen Verzeichnisstruktur organisieren. Manchmal haben Sie vielleicht sogar das Gefühl, zu viele Möglichkeiten zu haben!

## Wie sieht Express-Code aus?

Bei einer herkömmlichen datengesteuerten Website wartet eine Webanwendung auf HTTP-Anfragen eines Webbrowsers oder eines anderen Clients. Wenn eine Anfrage eingeht, ermittelt die Anwendung anhand des URL-Musters und gegebenenfalls anhand zugehöriger Informationen in `POST`- oder `GET`-Daten, welche Aktion erforderlich ist. Je nach Bedarf liest oder schreibt sie anschließend Daten in einer Datenbank oder führt andere Aufgaben aus, um die Anfrage zu bearbeiten. Danach sendet die Anwendung eine Antwort an den Webbrowser. Häufig erzeugt sie dazu dynamisch eine HTML-Seite, indem sie abgerufene Daten in Platzhalter eines HTML-Templates einfügt.

Express bietet Methoden, mit denen Sie festlegen, welche Funktion für eine bestimmte HTTP-Methode (`GET`, `POST`, `PUT` usw.) und ein bestimmtes URL-Muster („Route“) aufgerufen wird. Weitere Methoden bestimmen, welche Template-Engine („View-Engine“) verwendet wird, wo sich Template-Dateien befinden und welches Template zum Rendern einer Antwort dient. Mit Express-Middleware können Sie Unterstützung für Cookies, Sessions und Benutzer sowie das Auslesen von `POST`-/`GET`-Parametern hinzufügen. Sie können jeden von Node unterstützten Datenbankmechanismus verwenden; Express legt kein datenbankbezogenes Verhalten fest.

Die folgenden Abschnitte erläutern einige Dinge, die Ihnen bei der Arbeit mit _Express_- und _Node_-Code häufig begegnen werden.

### Hello World mit Express

Betrachten wir zunächst das Standardbeispiel [Hello World](https://expressjs.com/en/starter/hello-world/) von Express. Die einzelnen Teile besprechen wir weiter unten und in den folgenden Abschnitten.

> [!NOTE]
> Wenn Sie Node und Express bereits installiert haben oder sie wie im [nächsten Artikel](/de/docs/Learn_web_development/Extensions/Server-side/Express_Nodejs/development_environment) beschrieben installieren, fügen Sie `"type": "module"` zu Ihrer **package.json** hinzu. Speichern Sie diesen Code in einer Textdatei namens **app.js** und starten Sie ihn in einer Bash-Eingabeaufforderung mit:
>
> ```bash
> node ./app.js
> ```

```js
import express from "express";

const app = express();
const port = 3000;

app.get("/", (req, res) => {
  res.send("Hello World!");
});

app.listen(port, () => {
  console.log(`Example app listening on port ${port}!`);
});
```

Die ersten beiden Anweisungen importieren das express-Modul und erstellen eine [Express-Anwendung](https://expressjs.com/en/5x/api/application/). Dieses Objekt heißt üblicherweise `app` und verfügt über Methoden zum Routing von HTTP-Anfragen, zum Konfigurieren von Middleware, zum Rendern von HTML-Views, zum Registrieren einer Template-Engine und zum Ändern von [Anwendungseinstellungen](https://expressjs.com/en/5x/api/application/#application-settings). Diese Einstellungen steuern das Verhalten der Anwendung, etwa den Umgebungsmodus oder ob bei Routendefinitionen zwischen Groß- und Kleinschreibung unterschieden wird.

Der mittlere Teil des Codes – die drei Zeilen, die mit `app.get` beginnen – zeigt eine _Routendefinition_. Die Methode `app.get()` legt eine Callback-Funktion fest, die bei jeder HTTP-`GET`-Anfrage an den Pfad (`'/'`) relativ zum Stammverzeichnis der Website aufgerufen wird. Die Callback-Funktion erhält ein Anfrage- und ein Antwortobjekt als Argumente und ruft [`send()`](https://expressjs.com/en/5x/api/response/#ressend) auf dem Antwortobjekt auf, um die Zeichenfolge „Hello World!“ zurückzugeben.

Der letzte Block startet den Server auf einem festgelegten Port (`'3000'`) und gibt eine Protokollmeldung auf der Konsole aus. Während der Server läuft, können Sie `localhost:3000` im Browser aufrufen, um die Beispielantwort zu sehen.

> [!NOTE]
> [Die Express-Dokumentation](https://expressjs.com/en/starter/hello-world/) enthält Anleitungen sowohl für ECMAScript-Module (mit `import`-/`export`-Deklarationen) als auch für CommonJS-Module (mit `require()` und `module.exports`). ECMAScript-Module sind der offizielle JavaScript-Standard und werden in diesem Tutorial verwendet. Wählen Sie beim Lesen der offiziellen Dokumentation für die Codeblöcke den Tab „ESM“.

### Module importieren und erstellen

Ein Modul ist eine JavaScript-Bibliothek oder -Datei, die Sie mit einer [`import`](/de/docs/Web/JavaScript/Reference/Statements/import)-Deklaration in anderen Code importieren können. _Express_ selbst ist ein Modul; das gilt auch für die Middleware- und Datenbankbibliotheken, die wir in unseren _Express_-Anwendungen verwenden.

Dieses Tutorial verwendet [ECMAScript-Module (ESM)](/de/docs/Web/JavaScript/Guide/Modules). Setzen Sie `"type": "module"` in der **package.json** Ihres Projekts, damit Node dessen **.js**-Dateien als ES-Module behandelt. Weitere Informationen zur Funktionsweise von ESM in Node finden Sie in der [Node-ESM-Referenz](https://nodejs.org/api/esm.html).

Der folgende Code zeigt am Beispiel des _Express_-Frameworks, wie Sie ein Modul anhand seines Namens importieren. Wir importieren den Default-Export des Moduls unter dem Namen `express` und rufen ihn anschließend auf, um eine [Express-Anwendung](https://expressjs.com/en/5x/api/application/) zu erstellen. Danach können wir auf die Eigenschaften und Funktionen des Anwendungsobjekts zugreifen.

```js
import express from "express";

const app = express();
```

Sie können auch eigene Module erstellen, die sich auf dieselbe Weise importieren lassen.

> [!NOTE]
> Es ist _sinnvoll_, eigene Module zu erstellen. So können Sie Ihren Code in überschaubare Teile aufgliedern – eine monolithische Anwendung in einer einzigen Datei ist schwer zu verstehen und zu pflegen. Module helfen außerdem dabei, Ihren Namensraum zu verwalten, da beim Verwenden eines Moduls nur die Variablen importiert werden, die Sie ausdrücklich exportieren.

Um Objekte außerhalb eines Moduls verfügbar zu machen, verwenden Sie eine [`export`](/de/docs/Web/JavaScript/Reference/Statements/export)-Deklaration. Das folgende Modul **square.js** exportiert beispielsweise die Funktionen `area()` und `perimeter()`:

```js
export function area(width) {
  return width * width;
}

export function perimeter(width) {
  return 4 * width;
}
```

Diese benannten Exporte können wir wie gezeigt importieren und aufrufen:

```js
import { area } from "./square.js";

console.log(`The area of a square with a width of 4 is ${area(4)}`);
```

Relative Importe müssen die Dateierweiterung enthalten. Um über ein einzelnes Objekt auf alle benannten Exporte zuzugreifen, verwenden Sie einen Namespace-Import:

```js
import * as square from "./square.js";

console.log(
  `The perimeter of a square with a width of 4 is ${square.perimeter(4)}`,
);
```

Sie können auch einen einzelnen Wert als _Default-Export_ des Moduls exportieren:

```js
export default function area(width) {
  return width * width;
}
```

Importieren Sie einen Default-Export ohne geschweifte Klammern und wählen Sie dabei einen lokalen Namen:

```js
import squareArea from "./square.js";

console.log(squareArea(4));
```

Weitere Informationen finden Sie unter [Module: ECMAScript-Module](https://nodejs.org/api/esm.html) (Node-API-Dokumentation).

### Asynchrone APIs verwenden

JavaScript-Code verwendet für Vorgänge, deren Abschluss etwas Zeit beanspruchen kann, häufig asynchrone statt synchrone APIs. Bei einer synchronen API muss jeder Vorgang abgeschlossen sein, bevor der nächste beginnen kann. Die folgenden Funktionen zur Protokollausgabe sind beispielsweise synchron und geben den Text der Reihe nach auf der Konsole aus (zuerst „First“, dann „Second“).

```js
console.log("First");
console.log("Second");
```

Bei einer asynchronen API beginnt dagegen ein Vorgang, und die API gibt sofort die Kontrolle zurück, noch bevor der Vorgang abgeschlossen ist. Nach dessen Abschluss stößt die API über einen geeigneten Mechanismus weitere Aktionen an. Der folgende Code gibt beispielsweise „Second, First“ aus: Obwohl die Methode `setTimeout()` zuerst aufgerufen wird und sofort zurückkehrt, ist ihr Vorgang erst einige Sekunden später abgeschlossen.

```js
setTimeout(() => {
  console.log("First");
}, 3000);
console.log("Second");
```

Nicht blockierende asynchrone APIs sind in Node noch wichtiger als im Browser, weil _Node_-Anwendungen häufig als ereignisgesteuerte Ausführungsumgebung mit einem einzigen Thread geschrieben werden. „Ein einziger Thread“ bedeutet, dass alle Anfragen an den Server auf demselben Thread bearbeitet werden, statt dafür separate Prozesse zu starten. Dieses Modell ist hinsichtlich Geschwindigkeit und Serverressourcen sehr effizient. Ruft jedoch eine Ihrer Funktionen eine synchrone Methode auf, deren Ausführung lange dauert, blockiert sie nicht nur die aktuelle Anfrage, sondern auch alle anderen Anfragen, die Ihre Webanwendung bearbeitet.

Eine asynchrone API kann Ihrer Anwendung auf verschiedene Weise mitteilen, dass ein Vorgang abgeschlossen ist. Früher wurde beim Aufruf der asynchronen API meist eine Callback-Funktion registriert, die nach Abschluss des Vorgangs aufgerufen wird. Diesen Ansatz verwendet auch das obige Beispiel.

> [!NOTE]
> Callbacks können recht unübersichtlich werden, wenn mehrere voneinander abhängige asynchrone Vorgänge nacheinander ausgeführt werden müssen. Dabei entstehen mehrere Ebenen verschachtelter Callbacks. Dieses Problem ist als „Callback-Hölle“ bekannt.

> [!NOTE]
> Eine gängige Konvention in Node und Express sind „Error-First-Callbacks“. Dabei ist der erste Wert, den Ihre _Callback-Funktion_ erhält, ein Fehlerwert; die folgenden Argumente enthalten Daten bei erfolgreicher Ausführung. Warum dieser Ansatz nützlich ist, erklärt der Blogbeitrag [The Node.js Way - Understanding Error-First Callbacks](https://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/) (fredkschott.com).

Moderner JavaScript-Code verwendet zur Steuerung asynchroner Programmabläufe häufiger [Promises](/de/docs/Web/JavaScript/Reference/Global_Objects/Promise) und [async/await](/de/docs/Web/JavaScript/Reference/Statements/async_function).
Verwenden Sie nach Möglichkeit Promises. Wenn Sie mit Code arbeiten, der Callbacks verwendet, können Sie die Node.js-Funktion [`util.promisify`](https://nodejs.org/api/util.html#utilpromisifyoriginal) nutzen, um Callbacks bequem in Promises umzuwandeln.

### Route-Handler erstellen

In unserem Express-Beispiel _Hello World_ (siehe oben) haben wir eine Route-Handler-Funktion (einen Callback) für HTTP-`GET`-Anfragen an das Stammverzeichnis der Website (`'/'`) definiert.

```js
app.get("/", (req, res) => {
  res.send("Hello World!");
});
```

Die Callback-Funktion erhält ein Anfrage- und ein Antwortobjekt als Argumente. In diesem Fall ruft sie [`send()`](https://expressjs.com/en/5x/api/response/#ressend) auf dem Antwortobjekt auf, um die Zeichenfolge „Hello World!“ zurückzugeben. Es gibt [weitere Antwortmethoden](https://expressjs.com/en/guide/routing/#response-methods), mit denen sich der Anfrage-Antwort-Zyklus beenden lässt. Beispielsweise können Sie [`res.json()`](https://expressjs.com/en/5x/api/response/#resjson) aufrufen, um eine JSON-Antwort zu senden, oder [`res.sendFile()`](https://expressjs.com/en/5x/api/response/#ressendfile), um eine Datei zu senden.

> [!NOTE]
> Sie können die Argumente in Callback-Funktionen beliebig benennen. Beim Aufruf des Callbacks ist das erste Argument jedoch immer die Anfrage und das zweite die Antwort. Wählen Sie am besten Namen, an denen Sie im Funktionskörper erkennen, mit welchem Objekt Sie arbeiten.

Das Objekt der _Express-Anwendung_ bietet außerdem Methoden zum Definieren von Route-Handlern für alle anderen HTTP-Methoden. Sie werden größtenteils genauso verwendet:

`checkout()`, `copy()`, **`delete()`**, **`get()`**, `head()`, `lock()`, `merge()`, `mkactivity()`, `mkcol()`, `move()`, `m-search()`, `notify()`, `options()`, `patch()`, **`post()`**, `purge()`, **`put()`**, `report()`, `search()`, `subscribe()`, `trace()`, `unlock()`, `unsubscribe()`.

Eine besondere Routing-Methode ist `app.all()`. Sie wird bei jeder HTTP-Methode aufgerufen und dient dazu, Middleware-Funktionen für einen bestimmten Pfad bei allen Anfragemethoden einzubinden. Das folgende Beispiel aus der Express-Dokumentation zeigt einen Handler, der für Anfragen an `/secret` unabhängig von der verwendeten HTTP-Methode ausgeführt wird, sofern diese vom [http-Modul](https://nodejs.org/docs/latest/api/http.html#httpmethods) unterstützt wird.

```js
app.all("/secret", (req, res, next) => {
  console.log("Accessing the secret section…");
  next(); // pass control to the next handler
});
```

Mit Routen können Sie bestimmte Zeichenmuster in einer URL abgleichen, Werte aus der URL extrahieren und sie als Parameter an den Route-Handler übergeben – als Attribute des übergebenen Anfrageobjekts.

Oft ist es sinnvoll, Route-Handler für einen bestimmten Teil einer Website zusammenzufassen und über ein gemeinsames Routenpräfix zugänglich zu machen. Bei einer Website mit einem Wiki könnten beispielsweise alle wiki-bezogenen Routen in einer Datei stehen und über das Präfix _/wiki/_ erreichbar sein. In _Express_ verwenden Sie dazu das Objekt [`express.Router`](https://expressjs.com/en/guide/routing/#expressrouter). Beispielsweise können wir unsere Wiki-Routen in einem Modul namens **wiki.js** erstellen und anschließend das `Router`-Objekt exportieren:

```js
// wiki.js - Wiki route module

import { Router } from "express";

const router = Router();

// Home page route
router.get("/", (req, res) => {
  res.send("Wiki home page");
});

// About page route
router.get("/about", (req, res) => {
  res.send("About this wiki");
});

export default router;
```

> [!NOTE]
> Das Hinzufügen von Routen zum `Router`-Objekt funktioniert genauso wie das Hinzufügen von Routen zum `app`-Objekt, das zuvor gezeigt wurde.

Um den Router in der Hauptdatei unserer Anwendung zu verwenden, würden wir das Routenmodul (**wiki.js**) mit `import` importieren und anschließend `use()` auf der _Express_-Anwendung aufrufen, um den Router in die Middleware-Verarbeitungskette einzufügen. Die beiden Routen sind dann unter `/wiki/` und `/wiki/about/` erreichbar.

```js
import wiki from "./wiki.js";

// …
app.use("/wiki", wiki);
```

Im späteren Abschnitt [Routen und Controller](/de/docs/Learn_web_development/Extensions/Server-side/Express_Nodejs/routes) erfahren Sie mehr über die Arbeit mit Routen und insbesondere über die Verwendung von `Router`.

### Middleware verwenden

Middleware kommt in Express-Anwendungen vielfach zum Einsatz: vom Bereitstellen statischer Dateien über die Fehlerbehandlung bis zur Komprimierung von HTTP-Antworten. Routenfunktionen beenden den HTTP-Anfrage-Antwort-Zyklus, indem sie eine Antwort an den HTTP-Client zurückgeben. Middleware-Funktionen führen dagegen _üblicherweise_ eine Operation an der Anfrage oder Antwort aus und rufen dann die nächste Funktion im „Stack“ auf. Das kann weitere Middleware oder ein Route-Handler sein. In welcher Reihenfolge Middleware aufgerufen wird, legen die Anwendungsentwickler fest.

> [!NOTE]
> Middleware kann beliebige Operationen und beliebigen Code ausführen, das Anfrage- und Antwortobjekt ändern und _auch den Anfrage-Antwort-Zyklus beenden_. Wenn sie den Zyklus nicht beendet, muss sie `next()` aufrufen, um die Kontrolle an die nächste Middleware-Funktion weiterzugeben. Andernfalls bleibt die Anfrage unbeantwortet.

Die meisten Anwendungen verwenden Middleware von _Drittanbietern_, um häufige Aufgaben der Webentwicklung zu vereinfachen. Dazu zählen Cookies, Sessions, Benutzerauthentifizierung, der Zugriff auf `POST`- und JSON-Daten einer Anfrage sowie Protokollierung. Sie finden eine [Liste der vom Express-Team gepflegten Middleware-Pakete](https://expressjs.com/en/resources/middleware/), die auch andere beliebte Pakete von Drittanbietern enthält. Weitere Express-Pakete sind über den Paketmanager npm verfügbar.

Um Middleware von Drittanbietern zu verwenden, müssen Sie sie zunächst mit npm in Ihrer Anwendung installieren.
Die Middleware [morgan](https://expressjs.com/en/resources/middleware/morgan/) zur Protokollierung von HTTP-Anfragen installieren Sie beispielsweise so:

```bash
npm install morgan
```

Anschließend können Sie `use()` auf dem Objekt der _Express-Anwendung_ aufrufen, um die Middleware zum Stack hinzuzufügen:

```js
import express from "express";
import logger from "morgan";

const app = express();
app.use(logger("dev"));
// …
```

> [!NOTE]
> Middleware- und Routing-Funktionen werden in der Reihenfolge aufgerufen, in der sie deklariert wurden. Bei manchen Middleware-Funktionen ist diese Reihenfolge wichtig: Wenn etwa Session-Middleware von Cookie-Middleware abhängt, muss der Cookie-Handler zuerst hinzugefügt werden. Middleware wird fast immer vor den Routen eingerichtet. Andernfalls haben Ihre Route-Handler keinen Zugriff auf die Funktionen, die Ihre Middleware bereitstellt.

Sie können eigene Middleware-Funktionen schreiben und werden das wahrscheinlich auch tun müssen – und sei es nur für die Fehlerbehandlung. Der **einzige** Unterschied zwischen einer Middleware-Funktion und einem Route-Handler-Callback besteht darin, dass eine Middleware-Funktion ein drittes Argument, `next`, erhält. Wenn sie den Anfragezyklus nicht selbst abschließt, muss sie dieses Argument aufrufen. Beim Aufruf der Middleware-Funktion enthält `next` die _nächste_ aufzurufende Funktion.

Mit `app.use()` können Sie eine Middleware-Funktion für _alle Antworten_ zur Verarbeitungskette hinzufügen. Für eine bestimmte HTTP-Methode verwenden Sie die entsprechende Methode, etwa `app.get()` oder `app.post()`. In beiden Fällen geben Sie Routen auf die gleiche Weise an; bei `app.use()` ist die Route allerdings optional.

Das folgende Beispiel zeigt, wie Sie die Middleware-Funktion mit beiden Ansätzen hinzufügen können, jeweils mit und ohne Route.

```js
import express from "express";

const app = express();

// An example middleware function
function middlewareFunction(req, res, next) {
  // Perform some operations
  next(); // Call next() so Express will call the next middleware function in the chain.
}

// Function added with use() for all routes and verbs
app.use(middlewareFunction);

// Function added with use() for a specific route
app.use("/some-route", middlewareFunction);

// A middleware function added for a specific HTTP verb and route
app.get("/", middlewareFunction);

app.listen(3000);
```

> [!NOTE]
> Oben deklarieren wir die Middleware-Funktion separat und setzen sie anschließend als Callback ein. Bei unserer vorherigen Route-Handler-Funktion haben wir den Callback direkt an der Stelle seiner Verwendung deklariert. In JavaScript sind beide Ansätze gültig.

Die Express-Dokumentation enthält ausführliche Informationen über das [Verwenden](https://expressjs.com/en/guide/using-middleware/) und [Schreiben](https://expressjs.com/en/guide/writing-middleware/) von Express-Middleware.

### Statische Dateien bereitstellen

Mit der Middleware [express.static](https://expressjs.com/en/5x/api/express/#expressstatic) können Sie statische Dateien bereitstellen, darunter Bilder, CSS und JavaScript. `static()` ist die einzige Middleware-Funktion, die tatsächlich **Teil** von _Express_ ist. Mit der folgenden Zeile stellen Sie beispielsweise Bilder sowie CSS- und JavaScript-Dateien aus einem Verzeichnis namens **public** bereit, das sich auf derselben Ebene befindet wie das Verzeichnis, aus dem Sie node aufrufen:

```js
app.use(express.static("public"));
```

Jede Datei im Verzeichnis public ist erreichbar, indem Sie ihren Dateinamen – _relativ_ zum Basisverzeichnis „public“ – an die Basis-URL anhängen. Zum Beispiel:

```plain
http://localhost:3000/images/dog.jpg
http://localhost:3000/css/style.css
http://localhost:3000/js/app.js
http://localhost:3000/about.html
```

Sie können `static()` mehrfach aufrufen, um Dateien aus mehreren Verzeichnissen bereitzustellen. Findet eine Middleware-Funktion eine Datei nicht, wird die Anfrage an die folgende Middleware weitergegeben. Die Aufrufreihenfolge richtet sich nach der Reihenfolge Ihrer Deklarationen.

```js
app.use(express.static("public"));
app.use(express.static("media"));
```

Statt die Dateien direkt über die Basis-URL zugänglich zu machen, können Sie für Ihre statischen URLs auch ein virtuelles Präfix erstellen. Im folgenden Beispiel [geben wir einen Mount-Pfad an](https://expressjs.com/en/5x/api/application/#appuse), sodass die Dateien mit dem Präfix „/media“ geladen werden:

```js
app.use("/media", express.static("public"));
```

Die Dateien im Verzeichnis `public` können Sie nun über das Pfadpräfix `/media` laden.

```plain
http://localhost:3000/media/images/dog.jpg
http://localhost:3000/media/video/cat.mp4
http://localhost:3000/media/cry.mp3
```

> [!NOTE]
> Siehe auch [Statische Dateien in Express bereitstellen](https://expressjs.com/en/starter/static-files/).

### Fehler behandeln

Fehler werden von einer oder mehreren speziellen Middleware-Funktionen behandelt. Diese haben statt der üblichen drei vier Argumente: `(err, req, res, next)`. Zum Beispiel:

```js
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).send("Something broke!");
});
```

Sie können beliebigen benötigten Inhalt zurückgeben, müssen aber nach allen anderen Aufrufen von `app.use()` und den Routen registriert werden. So sind sie die letzte Middleware in der Verarbeitungskette für Anfragen.

Express verfügt über einen integrierten Error-Handler, der alle verbleibenden Fehler behandelt, die in der Anwendung auftreten können. Diese standardmäßige Middleware-Funktion zur Fehlerbehandlung wird am Ende des Middleware-Stacks hinzugefügt. Wenn Sie einen Fehler an `next()` übergeben und ihn nicht in einem Error-Handler behandeln, übernimmt der integrierte Error-Handler. Er sendet den Fehler zusammen mit dem Stack-Trace an den Client.

> [!NOTE]
> In der Produktionsumgebung wird der Stack-Trace nicht ausgegeben. Um die Anwendung im Produktionsmodus auszuführen, setzen Sie die Umgebungsvariable `NODE_ENV` auf `"production"`.

> [!NOTE]
> HTTP404 und andere „Fehler“-Statuscodes werden nicht als Fehler behandelt. Wenn Sie sie behandeln möchten, können Sie dafür eine Middleware-Funktion hinzufügen. Weitere Informationen finden Sie in den [FAQ](https://expressjs.com/en/starter/faq/#how-do-i-handle-404-responses).

Weitere Informationen finden Sie unter [Fehlerbehandlung](https://expressjs.com/en/guide/error-handling/) (Express-Dokumentation).

### Datenbanken verwenden

_Express_-Anwendungen können jeden von _Node_ unterstützten Datenbankmechanismus nutzen. _Express_ selbst legt keine zusätzlichen Verhaltensweisen oder Anforderungen für die Datenbankverwaltung fest. Zur Auswahl stehen unter anderem PostgreSQL, MySQL, Redis, SQLite und MongoDB.

Um eine Datenbank zu verwenden, müssen Sie zunächst ihren Treiber mit npm installieren. Den Treiber für die beliebte NoSQL-Datenbank MongoDB installieren Sie beispielsweise mit diesem Befehl:

```bash
npm install mongodb
```

Die Datenbank selbst kann lokal oder auf einem Cloud-Server installiert sein. In Ihrem Express-Code importieren Sie den Treiber, stellen eine Verbindung zur Datenbank her und führen anschließend Operationen zum Erstellen, Lesen, Aktualisieren und Löschen von Daten aus (CRUD).
Das folgende Beispiel zeigt, wie Sie mit MongoDB Datensätze zu „mammal“ finden:

```js
import { MongoClient } from "mongodb";

const uri = "mongodb://localhost:27017";
const client = new MongoClient(uri);

async function run() {
  try {
    await client.connect();
    const db = client.db("animals");
    const mammals = await db.collection("mammals").find().toArray();
    console.log(mammals);
  } finally {
    await client.close();
  }
}

run().catch(console.error);
```

Ein weiterer beliebter Ansatz ist der indirekte Zugriff auf die Datenbank über einen Object Relational Mapper („ORM“). Dabei definieren Sie Ihre Daten als „Objekte“ oder „Modelle“, die der ORM dem zugrunde liegenden Datenbankformat zuordnet. Als Entwickler können Sie so weiterhin in JavaScript-Objekten statt in Datenbankstrukturen denken. Außerdem gibt es eine klare Stelle, an der eingehende Daten validiert und geprüft werden können. In einem späteren Artikel gehen wir näher auf Datenbanken ein.

Weitere Informationen finden Sie unter [Datenbankintegration](https://expressjs.com/en/guide/database-integration/) (Express-Dokumentation).

### Daten rendern (Views)

Mit Template-Engines – in _Express_ auch „View-Engines“ genannt – legen Sie die _Struktur_ eines Ausgabedokuments in einem Template fest. Dazu verwenden Sie Platzhalter für Daten, die beim Erzeugen einer Seite eingefügt werden. Templates dienen häufig zur Erzeugung von HTML, können aber auch andere Dokumenttypen erzeugen.

Express unterstützt mehrere Template-Engines, insbesondere Pug (früher „Jade“), Mustache und EJS. Jede hat ihre Stärken für bestimmte Anwendungsfälle; Vergleiche finden Sie leicht über eine Internetsuche.

Im Code für Ihre Anwendungseinstellungen legen Sie über die Einstellungen 'views' und 'view engine' fest, welche Template-Engine verwendet werden soll und wo Express nach Templates suchen soll. Das zeigt das folgende Beispiel. Sie müssen außerdem das Paket mit Ihrer Template-Bibliothek installieren.

```js
import express from "express";
import path from "node:path";

const app = express();

// Set directory to contain the templates ('views')
app.set("views", path.join(import.meta.dirname, "views"));

// Set view engine to use, in this case 'some_template_engine_name'
app.set("view engine", "some_template_engine_name");
```

Wie das Template aussieht, hängt von der verwendeten Engine ab. Angenommen, Sie haben eine Template-Datei namens „index.\<template_extension>“ mit Platzhaltern für die Datenvariablen 'title' und „message“. Dann würden Sie [`Response.render()`](https://expressjs.com/en/5x/api/response/#resrender) in einer Route-Handler-Funktion aufrufen, um die HTML-Antwort zu erzeugen und zu senden:

```js
app.get("/", (req, res) => {
  res.render("index", { title: "About dogs", message: "Dogs rock!" });
});
```

Weitere Informationen finden Sie unter [Template-Engines mit Express verwenden](https://expressjs.com/en/guide/using-template-engines/) (Express-Dokumentation).

### Dateistruktur

Express macht keine Vorgaben für die Struktur einer Anwendung oder die verwendeten Komponenten. Routen, Views, statische Dateien und andere anwendungsspezifische Logik können auf beliebig viele Dateien in einer beliebigen Verzeichnisstruktur verteilt sein. Sie können zwar die gesamte _Express_-Anwendung in einer einzigen Datei unterbringen, normalerweise ist es aber sinnvoll, sie nach Funktionen – etwa Kontoverwaltung, Blogs oder Diskussionsforen – und nach architektonischen Aufgabenbereichen aufzuteilen. Wenn Sie beispielsweise eine {{Glossary("MVC", "MVC-Architektur")}} verwenden, könnten dies Model, View und Controller sein.

In einem späteren Kapitel erstellen wir ein modulares Anwendungsgrundgerüst, das wir für die Entwicklung von Webanwendungen erweitern können.

## Zusammenfassung

Herzlichen Glückwunsch! Sie haben den ersten Schritt auf Ihrem Weg mit Express und Node geschafft. Sie sollten nun die wichtigsten Vorteile von Express und Node kennen und ungefähr wissen, wie die zentralen Bestandteile einer Express-Anwendung aussehen können: Routen, Middleware, Fehlerbehandlung und Template-Code. Da Express keine bestimmte Vorgehensweise vorgibt, liegt es weitgehend an Ihnen, wie Sie diese Teile zusammenfügen und welche Bibliotheken Sie verwenden.

Express ist bewusst ein sehr schlankes Webanwendungs-Framework. Ein großer Teil seines Nutzens und Potenzials ergibt sich daher aus Bibliotheken und Funktionen von Drittanbietern. Diese sehen wir uns in den folgenden Artikeln genauer an. Im nächsten Artikel richten wir eine Node-Entwicklungsumgebung ein, damit Sie Express-Code in Aktion erleben können.

## Siehe auch

- [Node.js lernen](https://scrimba.com/learn-nodejs-c00ho9qqh6?via=mdn) von Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> bietet eine unterhaltsame, interaktive Einführung in Node.js.
- [Express.js lernen](https://scrimba.com/learn-expressjs-c062las154?via=mdn) von Scrimba <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> baut auf dem vorherigen Link auf und zeigt, wie Sie mit dem Express-Framework serverseitige Websites erstellen.
- [JavaScript-Module](/de/docs/Web/JavaScript/Guide/Modules)
- [Module auf verschiedenen Plattformen](/de/docs/Web/JavaScript/Guide/Modules/Modules_across_platforms)
- [ECMAScript-Module](https://nodejs.org/api/esm.html) (Node-API-Dokumentation)
- [Express](https://expressjs.com/) (Startseite)
- [Grundlegendes Routing](https://expressjs.com/en/starter/basic-routing/) (Express-Dokumentation)
- [Routing-Leitfaden](https://expressjs.com/en/guide/routing/) (Express-Dokumentation)
- [Template-Engines mit Express verwenden](https://expressjs.com/en/guide/using-template-engines/) (Express-Dokumentation)
- [Middleware verwenden](https://expressjs.com/en/guide/using-middleware/) (Express-Dokumentation)
- [Middleware für Express-Anwendungen schreiben](https://expressjs.com/en/guide/writing-middleware/) (Express-Dokumentation)
- [Datenbankintegration](https://expressjs.com/en/guide/database-integration/) (Express-Dokumentation)
- [Statische Dateien in Express bereitstellen](https://expressjs.com/en/starter/static-files/) (Express-Dokumentation)
- [Fehlerbehandlung](https://expressjs.com/en/guide/error-handling/) (Express-Dokumentation)

{{NextMenu("Learn_web_development/Extensions/Server-side/Express_Nodejs/development_environment", "Learn_web_development/Extensions/Server-side/Express_Nodejs")}}
