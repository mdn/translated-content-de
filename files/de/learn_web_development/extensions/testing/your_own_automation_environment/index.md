---
title: Eine eigene Testautomatisierungsumgebung einrichten
short-title: Einrichtung der Automatisierungsumgebung
slug: Learn_web_development/Extensions/Testing/Your_own_automation_environment
l10n:
  sourceCommit: 891f4399e0d469c5bc140cedad717fca8e726f3a
---

{{PreviousMenu("Learn_web_development/Extensions/Testing/Automated_testing", "Learn_web_development/Extensions/Testing")}}

In diesem Artikel erfahren Sie, wie Sie eine eigene Automatisierungsumgebung installieren und mit Selenium/WebDriver und einer Testbibliothek wie selenium-webdriver für Node eigene Tests ausführen. Außerdem sehen wir uns an, wie Sie Ihre lokale Testumgebung mit kommerziellen Werkzeugen wie den im vorherigen Artikel besprochenen integrieren.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        Vertrautheit mit den grundlegenden Sprachen
        <a href="/de/docs/Learn_web_development/Core/Structuring_content">HTML</a>,
        <a href="/de/docs/Learn_web_development/Core/Styling_basics">CSS</a> und
        <a href="/de/docs/Learn_web_development/Core/Scripting">JavaScript</a>;
        ein grundlegendes Verständnis der
        <a href="/de/docs/Learn_web_development/Extensions/Testing/Introduction">Prinzipien browserübergreifender Tests</a> und
        <a href="/de/docs/Learn_web_development/Extensions/Testing/Automated_testing">automatisierter Tests</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Ziel:</th>
      <td>
        Zeigen, wie Sie lokal eine Selenium-Testumgebung einrichten und damit Tests ausführen und wie Sie sie mit Werkzeugen wie Sauce Labs und BrowserStack integrieren.
      </td>
    </tr>
  </tbody>
</table>

## Selenium

[Selenium](https://www.selenium.dev/) ist das beliebteste Werkzeug zur Browserautomatisierung. Es gibt weitere Möglichkeiten, aber Selenium lässt sich am besten über WebDriver verwenden: eine leistungsfähige API, die auf Selenium aufbaut und einen Browser aufruft, um ihn zu automatisieren. So lassen sich Aktionen wie „Diese Webseite öffnen“, „Den Mauszeiger über dieses Element auf der Seite bewegen“, „Diesen Link anklicken“ oder „Prüfen, ob der Link diese URL öffnet“ ausführen. Das ist ideal für automatisierte Tests.

Wie Sie WebDriver installieren und verwenden, hängt von der Programmierumgebung ab, in der Sie Ihre Tests schreiben und ausführen möchten. Für die meisten gängigen Umgebungen gibt es ein Paket oder Framework, das WebDriver und die erforderlichen Bindings installiert, um aus der jeweiligen Sprache mit WebDriver zu kommunizieren – beispielsweise Java, C#, Ruby, Python oder JavaScript (Node). Weitere Informationen zur Einrichtung von Selenium für verschiedene Sprachen finden Sie unter [Ein Selenium-WebDriver-Projekt einrichten](https://www.selenium.dev/documentation/webdriver/getting_started/).

Verschiedene Browser benötigen unterschiedliche Treiber, damit WebDriver mit ihnen kommunizieren und sie steuern kann. Unter [Von Selenium unterstützte Plattformen](https://www.selenium.dev/downloads/) erfahren Sie unter anderem, wo Sie die Browser-Treiber erhalten.

Wir behandeln das Schreiben und Ausführen von Selenium-Tests mit Node.js, weil der Einstieg schnell und einfach ist und Frontend-Entwickler mit dieser Umgebung eher vertraut sind.

> [!NOTE]
> Wenn Sie erfahren möchten, wie Sie WebDriver mit anderen serverseitigen Umgebungen verwenden, finden Sie unter [Von Selenium unterstützte Plattformen](https://www.selenium.dev/downloads/) hilfreiche Links.

### Selenium in Node einrichten

1. Richten Sie zunächst ein neues npm-Projekt ein, wie im vorherigen Kapitel unter [Node und npm einrichten](/de/docs/Learn_web_development/Extensions/Testing/Automated_testing#setting_up_node_and_npm) beschrieben. Geben Sie ihm einen anderen Namen, beispielsweise `selenium-test`.
2. Installieren Sie als Nächstes ein Framework, mit dem Sie Selenium aus Node heraus verwenden können. Wir wählen das offizielle [selenium-webdriver](https://www.npmjs.com/package/selenium-webdriver) von Selenium, da die Dokumentation recht aktuell erscheint und das Paket gut gepflegt wird. Wenn Sie andere Optionen bevorzugen, sind [webdriver.io](https://webdriver.io/) und [nightwatch.js](https://nightwatchjs.org/) ebenfalls eine gute Wahl. Führen Sie zur Installation von selenium-webdriver den folgenden Befehl aus. Stellen Sie dabei sicher, dass Sie sich in Ihrem Projektordner befinden:

   ```bash
   npm install selenium-webdriver
   ```

> [!NOTE]
> Auch wenn Sie selenium-webdriver bereits installiert und die Browser-Treiber heruntergeladen haben, sollten Sie diese Schritte ausführen. So stellen Sie sicher, dass alles auf dem neuesten Stand ist.

Als Nächstes müssen Sie die passenden Treiber herunterladen, damit WebDriver die Browser steuern kann, die Sie testen möchten. Auf der Seite zu [selenium-webdriver](https://www.npmjs.com/package/selenium-webdriver) finden Sie Angaben dazu, wo Sie diese erhalten (siehe die Tabelle im ersten Abschnitt). Einige Browser sind nur für bestimmte Betriebssysteme verfügbar. Wir beschränken uns daher auf Firefox und Chrome, die auf allen wichtigen Betriebssystemen verfügbar sind.

1. Laden Sie die neuesten Treiber [GeckoDriver](https://github.com/mozilla/geckodriver/releases/) (für Firefox) und [ChromeDriver](https://googlechromelabs.github.io/chrome-for-testing/#stable) herunter.
2. Entpacken Sie sie an einem leicht zugänglichen Ort, beispielsweise im Stammverzeichnis Ihres Benutzerverzeichnisses.
3. Fügen Sie den Speicherort der Treiber `chromedriver` und `geckodriver` zur Systemvariablen `PATH` hinzu. Verwenden Sie dafür den absoluten Pfad vom Stammverzeichnis Ihrer Festplatte zum Verzeichnis, das die Treiber enthält. Wenn Sie beispielsweise macOS verwenden, Ihr Benutzername „bob“ lautet und Sie die Treiber im Stammverzeichnis Ihres Benutzerverzeichnisses abgelegt haben, lautet der Pfad `/Users/bob`.

> [!NOTE]
> Zur Erinnerung: Der Pfad, den Sie zu `PATH` hinzufügen, muss auf das Verzeichnis mit den Treibern zeigen, nicht auf die Treiberdateien selbst! Das ist ein häufiger Fehler.

So legen Sie die Variable `PATH` unter macOS und den meisten Linux-Systemen fest:

1. Öffnen Sie Ihre Datei `.zprofile` (oder `.bash_profile`, wenn Ihr System die Shell `bash` verwendet).
   > [!NOTE]
   > Wenn Sie versteckte Dateien nicht sehen können, müssen Sie sie einblenden. Siehe [Versteckte Dateien unter macOS ein- und ausblenden](https://ianlunn.co.uk/articles/quickly-showhide-hidden-files-mac-os-x-mavericks/) oder [Versteckte Ordner unter Ubuntu anzeigen](https://askubuntu.com/questions/470837/how-to-show-hidden-folders-in-file-manager-nautilus-on-ubuntu).
2. Fügen Sie Folgendes am Ende der Datei ein und passen Sie den Pfad an den tatsächlichen Pfad auf Ihrem Computer an:

   ```bash
   # Add WebDriver browser drivers to PATH
   export PATH=$PATH:/Users/bob
   ```

3. Speichern und schließen Sie die Datei. Starten Sie anschließend Ihr Terminal beziehungsweise Ihre Eingabeaufforderung neu, damit Ihre Shell-Konfiguration erneut geladen wird.
4. Überprüfen Sie, ob die neuen Pfade in der Variablen `PATH` enthalten sind, indem Sie Folgendes in Ihr Terminal eingeben:

   ```bash
   echo $PATH
   ```

   Die Variable sollte im Terminal ausgegeben werden.

> [!NOTE]
> Um die Variable `PATH` unter Windows festzulegen, folgen Sie der Anleitung unter [Wie kann ich meinem Systempfad einen neuen Ordner hinzufügen?](https://stackoverflow.com/questions/44272416/add-a-folder-to-the-path-environment-variable-in-windows-10-with-screenshots)

Probieren wir mit einem kurzen Test aus, ob alles funktioniert.

1. Erstellen Sie in Ihrem Projektverzeichnis eine neue Datei namens `duck_test.js`.
2. Fügen Sie den folgenden Inhalt ein und speichern Sie die Datei:

   ```js
   const { Builder, Browser, By, Key, until } = require("selenium-webdriver");

   (async function example() {
     const driver = await new Builder().forBrowser(Browser.FIREFOX).build();
     try {
       await driver.get("https://duckduckgo.com/");
       await driver.findElement(By.name("q")).sendKeys("webdriver", Key.RETURN);
       await driver.wait(until.titleIs("webdriver at DuckDuckGo"), 1000);
       console.log("Test passed!");
     } catch (e) {
       console.log(`Error: ${e}`);
     } finally {
       await driver.sleep(2000); // Delay long enough to see search page!
       await driver.quit();
     }
   })();
   ```

   > [!NOTE]
   > Diese Funktion ist eine {{Glossary("IIFE", "IIFE")}} (Immediately Invoked Function Expression, sofort aufgerufener Funktionsausdruck).

3. Stellen Sie im Terminal sicher, dass Sie sich in Ihrem Projektordner befinden, und geben Sie den folgenden Befehl ein:

   ```bash
   node duck_test
   ```

Firefox sollte sich nun automatisch öffnen! DuckDuckGo wird automatisch in einem Tab geladen, „webdriver“ wird in das Suchfeld eingegeben und die Suchschaltfläche wird angeklickt. WebDriver wartet dann eine Sekunde und greift anschließend auf den Dokumenttitel zu. Wenn er „webdriver at DuckDuckGo“ lautet, wird eine Meldung ausgegeben, dass der Test bestanden wurde.

Danach warten wir zwei Sekunden. Anschließend schließt WebDriver die Firefox-Instanz und beendet den Test.

## In mehreren Browsern gleichzeitig testen

Sie können den Test auch gleichzeitig in mehreren Browsern ausführen. Probieren wir es aus!

1. Erstellen Sie in Ihrem Projektverzeichnis eine weitere Datei namens `duck_test_multiple.js`. Sie können die Verweise auf andere Browser, die wir hinzugefügt haben, nach Belieben ändern oder entfernen – je nachdem, welche Browser auf Ihrem Betriebssystem zum Testen verfügbar sind. Stellen Sie sicher, dass die passenden Browser-Treiber auf Ihrem System eingerichtet sind. Welche Zeichenfolge Sie für andere Browser in der Methode `.forBrowser()` verwenden müssen, erfahren Sie in der Referenz zum [Browser-Enum](https://www.selenium.dev/selenium/docs/api/javascript/global.html#Browser).
2. Fügen Sie den folgenden Inhalt in die Datei ein und speichern Sie sie:

   ```js
   const { Builder, Browser, By, Key } = require("selenium-webdriver");

   const driverFx = new Builder().forBrowser(Browser.FIREFOX).build();
   const driverChr = new Builder().forBrowser(Browser.CHROME).build();

   async function searchTest(driver) {
     try {
       await driver.get("https://duckduckgo.com/");
       await driver.findElement(By.name("q")).sendKeys("webdriver", Key.RETURN);
       await driver.sleep(2000);
       const title = await driver.getTitle();
       if (title === "webdriver at DuckDuckGo") {
         console.log("Test passed");
       } else {
         console.log("Test failed");
       }
     } finally {
       driver.quit();
     }
   }

   searchTest(driverFx);
   searchTest(driverChr);
   ```

3. Stellen Sie im Terminal sicher, dass Sie sich in Ihrem Projektordner befinden, und geben Sie den folgenden Befehl ein:

   ```bash
   node duck_test_multiple
   ```

> [!NOTE]
> Wenn Sie einen Mac verwenden und Safari testen möchten, erhalten Sie möglicherweise eine Fehlermeldung wie „Could not create a session: You must enable the 'Allow Remote Automation' option in Safari's Develop menu to control Safari via WebDriver.“ Folgen Sie in diesem Fall der Anweisung und versuchen Sie es erneut.
>
> Möglicherweise erhalten Sie auch die Meldung, dass Sie eine Treiber-App nicht öffnen können, weil sie nicht aus einer verifizierten Quelle heruntergeladen wurde. In diesem Fall können Sie die Sicherheitseinstellung nur für diese Treiber-App außer Kraft setzen. Klicken Sie beispielsweise auf einem Mac mit gedrückter <kbd>Ctrl</kbd>-Taste auf die App, wählen Sie _Öffnen_ und im daraufhin angezeigten Dialogfeld erneut _Öffnen_.

Wir haben denselben Test wie zuvor ausgeführt, ihn diesmal aber in eine Funktion namens `searchTest()` eingebettet. Wir haben neue Instanzen mehrerer Browser erstellt und jede davon an die Funktion übergeben, damit der Test in allen Browsern durchgeführt wird.

Sehen wir uns als Nächstes die Grundlagen der WebDriver-Syntax etwas genauer an.

## WebDriver-Syntax im Schnelldurchlauf

Sehen wir uns einige wichtige Merkmale der WebDriver-Syntax an. Ausführlichere Informationen finden Sie in der [JavaScript-API-Referenz zu selenium-webdriver](https://www.selenium.dev/selenium/docs/api/javascript/) sowie im Abschnitt [Selenium WebDriver](https://www.selenium.dev/documentation/webdriver/) der Selenium-Dokumentation. Dort finden Sie zahlreiche Beispiele in verschiedenen Sprachen.

### Einen neuen Test starten

Um einen neuen Test zu starten, müssen Sie das Modul `selenium-webdriver` einbinden und den Konstruktor `Builder` sowie das Interface `Browser` importieren:

```js
const { Builder, Browser } = require("selenium-webdriver");
```

Mit dem Konstruktor `Builder()` erstellen Sie eine neue Treiberinstanz. Durch Verketten der Methode `forBrowser()` legen Sie fest, mit welchem Browser Sie testen möchten. Am Ende verketten Sie die Methode `build()`, um die Treiberinstanz tatsächlich zu erstellen. Ausführliche Informationen dazu finden Sie in der [Referenz zur Klasse Builder](https://www.selenium.dev/selenium/docs/api/javascript/Builder.html).

```js
let driver = new Builder().forBrowser(Browser.FIREFOX).build();
```

Sie können bestimmte Konfigurationsoptionen für die zu testenden Browser festlegen, beispielsweise eine bestimmte Version und ein Betriebssystem in der Methode `forBrowser()`:

```js
let driver = new Builder().forBrowser(Browser.FIREFOX, "130", "MAC").build();
```

Sie können diese Optionen auch über eine Umgebungsvariable festlegen, beispielsweise so:

```bash
SELENIUM_BROWSER=firefox:130:MAC
```

Erstellen wir einen neuen Test, mit dem wir diesen Code näher untersuchen können. Erstellen Sie in Ihrem Selenium-Testprojektverzeichnis eine Datei namens `quick_test.js` und fügen Sie den folgenden Code hinzu:

```js
const { Builder, Browser } = require("selenium-webdriver");

(async function example() {
  const driver = await new Builder().forBrowser(Browser.FIREFOX).build();
})();
```

Sie können das Beispiel testen, indem Sie den folgenden Befehl in Ihr Terminal eingeben:

```bash
node quick_test
```

### Das zu testende Dokument laden

Um die Seite zu laden, die Sie testen möchten, verwenden Sie die Methode `get()` der zuvor erstellten Treiberinstanz, beispielsweise so:

```js
driver.get("http://www.google.com");
```

> [!NOTE]
> Einzelheiten zu den Funktionen in diesem und den folgenden Abschnitten finden Sie in der [Referenz zur Klasse WebDriver](https://www.selenium.dev/selenium/docs/api/javascript/WebDriver.html).

Sie können jede beliebige URL verwenden, die auf Ihre Ressource verweist, einschließlich einer `file://`-URL zum Testen eines lokalen Dokuments:

```js
driver.get("file:///Users/bob/git/examples/test_file.html");
```

oder

```js
driver.get("http://localhost:8888/test_file.html");
```

Es ist jedoch besser, eine Adresse auf einem entfernten Server zu verwenden, damit der Code flexibler bleibt. Wenn Sie später einen entfernten Server für Ihre Tests verwenden (siehe unten), funktioniert Ihr Code mit lokalen Pfaden nicht mehr.

Aktualisieren Sie Ihre Funktion `example()` wie folgt, ersetzen Sie den Platzhalterpfad durch den tatsächlichen lokalen Pfad zu einer HTML-Datei auf Ihrem Computer und führen Sie den Test erneut aus:

```js
const { Builder, Browser } = require("selenium-webdriver");

(async function example() {
  const driver = await new Builder().forBrowser(Browser.FIREFOX).build();
  driver.get("file:///Users/bob/git/examples/test_file.html");
})();
```

### Mit dem Dokument interagieren

Nun haben wir ein Dokument zum Testen. Als Nächstes müssen wir damit interagieren. Dazu wählen wir normalerweise zunächst ein bestimmtes Element aus, dessen Verhalten wir prüfen möchten. In WebDriver können Sie [UI-Elemente auf viele Arten auswählen](https://www.selenium.dev/documentation/webdriver/elements/), unter anderem anhand von ID, Klasse oder Elementname. Die eigentliche Auswahl erfolgt mit der Methode `findElement()`, der Sie eine Auswahlmethode als Parameter übergeben. Um beispielsweise ein Element anhand seiner ID auszuwählen:

```js
const element = driver.findElement(By.id("myElementId"));
```

Besonders nützlich ist die Auswahl anhand von CSS: Mit der Methode `By.css()` können Sie ein Element über einen CSS-Selektor auswählen.

Aktualisieren Sie Ihre Funktion `example()` wie folgt und führen Sie das Beispiel aus:

```js
const { Builder, Browser, By } = require("selenium-webdriver");

(async function example() {
  const driver = await new Builder().forBrowser(Browser.FIREFOX).build();
  driver.get(
    "https://mdn.github.io/learning-area/tools-testing/cross-browser-testing/accessibility/native-keyboard-accessibility.html",
  );
  const button = driver.findElement(By.css("button:nth-of-type(1)"));
})();
```

### Das Element testen

Es gibt viele Möglichkeiten, mit Ihren Webdokumenten und den darin enthaltenen Elementen zu interagieren. Nützliche Beispiele finden Sie in der WebDriver-Dokumentation ab [Textwerte abrufen](https://www.selenium.dev/documentation/webdriver/elements/information/#text-content).

Wenn wir den Text innerhalb unserer Schaltfläche abrufen möchten, können wir Folgendes tun:

```js
button.getText().then((text) => {
  console.log(`Button text is '${text}'`);
});
```

Fügen Sie dies wie unten gezeigt am Ende der Funktion `example()` hinzu:

```js
const { Builder, Browser, By } = require("selenium-webdriver");

(async function example() {
  const driver = await new Builder().forBrowser(Browser.FIREFOX).build();

  driver.get(
    "https://mdn.github.io/learning-area/tools-testing/cross-browser-testing/accessibility/native-keyboard-accessibility.html",
  );

  const button = driver.findElement(By.css("button:nth-of-type(1)"));

  button.getText().then((text) => {
    console.log(`Button text is '${text}'`);
  });
})();
```

Führen Sie das Beispiel wie zuvor mit `node` aus. Die Beschriftung der Schaltfläche sollte in der Konsole ausgegeben werden.

Probieren wir etwas Nützlicheres aus. Ersetzen Sie den vorherigen Code wie unten gezeigt durch `button.click();`:

```js
const { Builder, Browser, By } = require("selenium-webdriver");

(async function example() {
  const driver = await new Builder().forBrowser(Browser.FIREFOX).build();
  driver.get(
    "https://mdn.github.io/learning-area/tools-testing/cross-browser-testing/accessibility/native-keyboard-accessibility.html",
  );

  const button = driver.findElement(By.css("button:nth-of-type(1)"));

  button.click();
})();
```

Führen Sie den Test erneut aus. Die Schaltfläche wird angeklickt und ein `alert()`-Popup sollte erscheinen. Damit wissen wir zumindest, dass die Schaltfläche funktioniert!

Sie können auch mit dem Popup interagieren. Aktualisieren Sie die Funktion `example()` wie folgt und testen Sie sie erneut:

```js
const { Builder, Browser, By, until } = require("selenium-webdriver");

(async function example() {
  const driver = await new Builder().forBrowser(Browser.FIREFOX).build();

  driver.get(
    "https://mdn.github.io/learning-area/tools-testing/cross-browser-testing/accessibility/native-keyboard-accessibility.html",
  );

  const button = driver.findElement(By.css("button:nth-of-type(1)"));

  button.click();

  await driver.wait(until.alertIsPresent());

  const alert = driver.switchTo().alert();

  alert.getText().then((text) => {
    console.log(`Alert text is '${text}'`);
  });

  alert.accept();
})();
```

Versuchen wir als Nächstes, Text in die Formularelemente einzugeben. Aktualisieren Sie die Funktion `example()` wie folgt und führen Sie den Test erneut aus:

```js
const { Builder, Browser, By, Key } = require("selenium-webdriver");

(async function example() {
  const driver = await new Builder().forBrowser(Browser.FIREFOX).build();
  driver.get(
    "https://mdn.github.io/learning-area/tools-testing/cross-browser-testing/accessibility/native-keyboard-accessibility.html",
  );

  const input = driver.findElement(By.id("name"));
  input.sendKeys("Bob Smith");

  input.sendKeys(Key.TAB);

  const input2 = driver.findElement(By.id("age"));
  input2.sendKeys("65");
})();
```

Tastendrücke, die sich nicht durch normale Zeichen darstellen lassen, können Sie mithilfe von Eigenschaften des Objekts `Key` übermitteln. Im obigen Beispiel haben wir Folgendes verwendet, um mit der Tabulatortaste zwischen Formulareingaben zu wechseln:

```js
input.sendKeys(Key.TAB);
```

### Auf den Abschluss eines Vorgangs warten

Manchmal soll WebDriver warten, bis ein Vorgang abgeschlossen ist, bevor der Test fortgesetzt wird. Wenn Sie beispielsweise eine neue Seite laden, sollten Sie warten, bis ihr DOM vollständig geladen ist, bevor Sie versuchen, mit ihren Elementen zu interagieren. Andernfalls schlägt der Test wahrscheinlich fehl.

In unserem Test `duck_test_multiple.js` haben wir beispielsweise diese Zeile eingefügt:

```js
await driver.sleep(2000);
```

Die Methode `sleep()` akzeptiert einen Wert, der die Wartezeit in Millisekunden angibt. Sie gibt eine {{jsxref("Promise")}} zurück, die nach Ablauf dieser Zeit aufgelöst wird. Mit dem Schlüsselwort `await` halten wir die umschließende Funktion an, bis die Promise aufgelöst ist. Danach wird der Code ausgeführt, der auf die Methode folgt.

Wir können auch unserem Test `quick_test.js` eine Methode `sleep()` hinzufügen. Aktualisieren Sie dazu Ihre Funktion `example()` wie folgt:

```js
const { Builder, Browser, By, Key } = require("selenium-webdriver");

(async function example() {
  const driver = await new Builder().forBrowser(Browser.FIREFOX).build();
  driver.get(
    "https://mdn.github.io/learning-area/tools-testing/cross-browser-testing/accessibility/native-keyboard-accessibility.html",
  );

  const input = driver.findElement(By.id("name"));
  input.sendKeys("Bob Smith");

  driver.sleep(1000).then(() => {
    input.getAttribute("value").then((value) => {
      if (value !== "") {
        console.log("Form input filled out");
      } else {
        console.log("Text could not be entered");
      }
    });
  });
})();
```

Führen Sie den aktualisierten Code aus. WebDriver füllt nun das erste Formularfeld aus, wartet eine Sekunde und prüft dann, ob das Feld einen Wert enthält (also nicht leer ist). Dazu ruft WebDriver mit `getAttribute()` den Wert des Attributs `value` ab. Anschließend gibt der Test in der Konsole aus, ob er erfolgreich war.

> [!NOTE]
> Es gibt außerdem eine Methode namens [`wait()`](https://www.selenium.dev/selenium/docs/api/javascript/WebDriver.html#wait), die eine Bedingung für eine bestimmte Zeit wiederholt prüft und anschließend mit der Codeausführung fortfährt. Sie verwendet auch die [util-Bibliothek](https://www.selenium.dev/selenium/docs/api/javascript/lib_until.js.html), die häufig verwendete Bedingungen für `wait()` definiert.

### Treiber nach Gebrauch beenden

Wenn ein Test abgeschlossen ist, sollten Sie alle geöffneten Treiberinstanzen mit der Methode `driver.quit()` beenden, damit sie nicht unnötig Ressourcen verbrauchen. Aktualisieren Sie `quick_test.js` wie folgt:

```js
const { Builder, Browser, By, Key } = require("selenium-webdriver");

(async function example() {
  const driver = await new Builder().forBrowser(Browser.FIREFOX).build();
  driver.get(
    "https://mdn.github.io/learning-area/tools-testing/cross-browser-testing/accessibility/native-keyboard-accessibility.html",
  );

  const input = driver.findElement(By.id("name"));
  input.sendKeys("Bob Smith");

  driver.sleep(1000).then(() => {
    input
      .getAttribute("value")
      .then((value) => {
        if (value !== "") {
          console.log("Form input filled out");
        } else {
          console.log("Text could not be entered");
        }
      })
      .finally(() => {
        driver.quit();
      });
  });
})();
```

Wenn Sie den Test jetzt ausführen, sollte er durchlaufen und die Browserinstanz anschließend geschlossen werden.

## Bewährte Vorgehensweisen für Tests

Über bewährte Vorgehensweisen beim Schreiben von Tests wurde viel geschrieben. Gute Hintergrundinformationen finden Sie unter [Testpraktiken](https://www.selenium.dev/documentation/test_practices/). Achten Sie grundsätzlich darauf, dass Ihre Tests folgende Eigenschaften haben:

1. **Geeignete Strategien zur Elementlokalisierung verwenden:** Wenn Sie [mit dem Dokument interagieren](#mit_dem_dokument_interagieren), sollten Sie Locators und Page Objects verwenden, die sich voraussichtlich nicht ändern. Wenn Sie ein Element testen möchten, stellen Sie sicher, dass es eine stabile ID oder eine Position auf der Seite hat, die sich über einen CSS-Selektor auswählen lässt und sich nicht schon bei der nächsten Überarbeitung der Website ändert. Ihre Tests sollten möglichst robust sein und nicht bei jeder Änderung fehlschlagen.
2. **Atomare Tests schreiben:** Jeder Test sollte nur eine Sache prüfen. So lässt sich leicht nachvollziehen, welche Testdatei welches Kriterium prüft. Der oben betrachtete Test `duck_test.js` ist in dieser Hinsicht recht gut, weil er nur eine Sache prüft: ob der Titel einer Suchergebnisseite korrekt gesetzt ist. Wir könnten ihm einen aussagekräftigeren Namen geben, damit auch nach dem Hinzufügen weiterer Tests leicht erkennbar ist, was er tut. Vielleicht wäre `results_page_title_set_correctly.js` etwas besser?
3. **Unabhängige Tests schreiben:** Jeder Test sollte für sich funktionieren und nicht von anderen Tests abhängen.

Außerdem sollten wir die Ausgabe von Testergebnissen erwähnen. In den obigen Beispielen haben wir Ergebnisse mit einfachen `console.log()`-Anweisungen ausgegeben. Da all das in JavaScript erfolgt, können Sie aber jedes beliebige System zur Testausführung und Ergebnisberichterstattung verwenden, etwa [Mocha](https://mochajs.org/), [Chai](https://www.chaijs.com/) oder ein anderes Werkzeug. Sehen wir uns ein kurzes Beispiel an:

1. Erstellen Sie in Ihrem Projektverzeichnis einen Unterordner namens `test` und darin eine neue Datei namens `mocha_test.js`. Fügen Sie folgenden Inhalt ein:

   ```js
   "use strict";

   const assert = require("assert");

   const { Builder, Capabilities, By } = require("selenium-webdriver");

   describe("Alert", () => {
     it("should have the correct text content - this is from the first button", (done) => {
       let driver = new Builder()
         .withCapabilities(Capabilities.firefox())
         .build();

       driver
         .get(
           "http://mdn.github.io/learning-area/tools-testing/cross-browser-testing/accessibility/native-keyboard-accessibility.html",
         )
         .then(() => driver.findElement(By.css("button:nth-of-type(1)")))
         .then((button) => button.click())
         .then(() => driver.switchTo().alert())
         .then((alert) => alert.getText())
         .then((text) => assert.equal(text, "This is from the first button"))
         .then(() => driver.quit())
         .then(done)
         .catch((err) => done(err));
     });
   });
   ```

   Dieses Beispiel verwendet eine lange Kette von Promises, um alle erforderlichen Testschritte auszuführen. Die Promise-basierten Methoden von WebDriver müssen aufgelöst werden, damit der Test ordnungsgemäß funktioniert.

2. Installieren Sie das Mocha-Testframework, indem Sie den folgenden Befehl in Ihrem Projektverzeichnis ausführen:

   ```bash
   npm install --save-dev mocha
   ```

3. Sie können den Test – und alle weiteren Tests in Ihrem Verzeichnis `test` – nun mit dem folgenden Befehl ausführen:

   ```bash
   npx mocha --no-timeouts
   ```

4. Verwenden Sie das Flag `--no-timeouts`, damit Ihre Tests nicht wegen des willkürlichen Timeouts von Mocha (drei Sekunden) fehlschlagen.

> [!NOTE]
> [saucelabs-sample-test-frameworks](https://github.com/saucelabs-sample-test-frameworks) enthält mehrere nützliche Beispiele dafür, wie Sie verschiedene Kombinationen aus Test- und Assertion-Werkzeugen einrichten.

## Tests auf entfernten Servern ausführen

Tests auf entfernten Servern auszuführen ist kaum schwieriger, als sie lokal auszuführen. Sie müssen lediglich Ihre Treiberinstanz erstellen und dabei einige zusätzliche Angaben machen: die Eigenschaften des Browsers, in dem Sie testen möchten, die Adresse des Servers und gegebenenfalls die Zugangsdaten, die Sie für den Zugriff benötigen.

### BrowserStack

Erstellen wir ein Beispiel dafür, wie Sie einen Selenium-Test auf [BrowserStack](https://www.browserstack.com/automate) ausführen:

1. Erstellen Sie in Ihrem Projektverzeichnis eine neue Datei namens `bstack_duck_test.js`.
2. Fügen Sie den folgenden Inhalt ein:

   ```js
   const { Builder, By, Key } = require("selenium-webdriver");

   // Input capabilities
   const capabilities = {
     "bstack:options": {
       os: "OS X",
       osVersion: "Sonoma",
       browserVersion: "17.0",
       local: "false",
       seleniumVersion: "3.14.0",
       userName: "YOUR-USER-NAME",
       accessKey: "YOUR-ACCESS-KEY",
     },
     browserName: "Safari",
   };

   const driver = new Builder()
     .usingServer("http://hub-cloud.browserstack.com/wd/hub")
     .withCapabilities(capabilities)
     .build();

   (async function bStackGoogleTest() {
     try {
       await driver.get("https://duckduckgo.com/");
       await driver.findElement(By.name("q")).sendKeys("webdriver", Key.RETURN);
       await driver.sleep(2000);
       const title = await driver.getTitle();
       if (title === "webdriver at DuckDuckGo") {
         console.log("Test passed");
       } else {
         console.log("Test failed");
       }
     } finally {
       await driver.sleep(4000); // Delay long enough to see search page!
       await driver.quit();
     }
   })();
   ```

3. Rufen Sie Ihren Benutzernamen und Zugriffsschlüssel auf der BrowserStack-Seite [Konto- und Profildetails](https://www.browserstack.com/accounts/profile/details) ab (siehe _Username and Access Keys_).
4. Ersetzen Sie im Code die Platzhalter `YOUR-USER-NAME` und `YOUR-ACCESS-KEY` durch Ihren tatsächlichen Benutzernamen und Zugriffsschlüssel. Bewahren Sie diese Daten sicher auf.
5. Führen Sie Ihren Test mit dem folgenden Befehl aus:

   ```bash
   node bstack_google_test
   ```

   Der Test wird an BrowserStack gesendet und das Ergebnis in Ihrer Konsole ausgegeben. Daran zeigt sich, wie wichtig ein Mechanismus zur Ausgabe von Testergebnissen ist!

6. Wenn Sie jetzt zum [BrowserStack-Automate-Dashboard](https://automate.browserstack.com/dashboard/) zurückkehren, sehen Sie Ihren Test in der Liste. Dort finden Sie unter anderem eine Videoaufzeichnung des Tests und mehrere ausführliche Protokolle mit Informationen dazu:
   ![Ergebnisse automatisierter Tests in BrowserStack](bstack_automated_results.png)

> [!NOTE]
> Der Menüpunkt _Resources_ im BrowserStack-Automatisierungs-Dashboard enthält viele nützliche Informationen zur Ausführung automatisierter Tests. Informationen speziell für Node finden Sie unter [Selenium mit NodeJS](https://www.browserstack.com/docs/automate/selenium/getting-started/nodejs).

#### BrowserStack-Testdetails programmatisch ergänzen

Mit der BrowserStack-REST-API und weiteren Funktionen können Sie Ihrem Test zusätzliche Angaben hinzufügen: etwa ob er bestanden wurde, warum er bestanden wurde und zu welchem Projekt er gehört. BrowserStack kennt diese Angaben standardmäßig nicht.

Aktualisieren wir unsere Demo `bstack_duck_test.js`, um zu zeigen, wie das funktioniert:

1. Installieren Sie das Modul [axios](https://www.npmjs.com/package/axios), indem Sie den folgenden Befehl in Ihrem Projektverzeichnis ausführen:

   ```bash
   npm install axios
   ```

2. Importieren Sie das Modul axios, damit Sie Anfragen an die BrowserStack-REST-API senden können. Fügen Sie ganz oben in Ihrem Code die folgende Zeile hinzu:

   ```js
   const axios = require("axios");
   ```

3. Erweitern Sie nun unser Objekt `capabilities` um einen Projektnamen. Fügen Sie vor der schließenden geschweiften Klammer die folgende Zeile ein und setzen Sie am Ende der vorherigen Zeile ein Komma. Sie können die Build- und Projektnamen anpassen, um die Tests in verschiedenen Ansichten des BrowserStack-Automatisierungs-Dashboards zu organisieren:

   ```js
   const capabilities = {
     // …
     project: "DuckDuckGo test 2",
   };
   ```

4. Als Nächstes rufen wir die `sessionId` der aktuellen Sitzung ab und erstellen damit sowie mit `userName` und `accessKey` die URL für Anfragen zur Aktualisierung der BrowserStack-Daten. Fügen Sie die folgenden Zeilen direkt unter dem Block ein, der das Objekt `driver` erstellt (beginnend mit `const driver = new Builder()`):

   ```js
   let sessionId;
   let bstackURL;

   driver.session_.then((sessionData) => {
     sessionId = sessionData.id_;
     bstackURL = `https://${capabilities["bstack:options"].userName}:${capabilities["bstack:options"].accessKey}@www.browserstack.com/automate/sessions/${sessionId}.json`;
   });
   ```

5. Aktualisieren Sie schließlich den `if...else`-Block weiter unten im Code, damit je nach Erfolg oder Fehlschlag des Tests die passenden API-Aufrufe an BrowserStack gesendet werden:

   ```js
   if (title === "webdriver at DuckDuckGo") {
     console.log("Test passed");
     axios.put(bstackURL, {
       status: "passed",
       reason: "DuckDuckGo results showed correct title",
     });
   } else {
     console.log("Test failed");
     axios.put(bstackURL, {
       status: "failed",
       reason: "DuckDuckGo results showed wrong title",
     });
   }
   ```

Nach Abschluss des Tests senden wir einen API-Aufruf an BrowserStack, um den Teststatus auf bestanden oder fehlgeschlagen zu setzen und den Grund für das Ergebnis anzugeben.

Wenn Sie jetzt zu Ihrem [BrowserStack-Automate-Dashboard](https://automate.browserstack.com/dashboard/) zurückkehren, sehen Sie Ihre Testsitzung wie zuvor, nun aber mit Ihren zusätzlichen Angaben. Der Status lautet „PASSED“ und der über die REST-API gemeldete Grund für das Bestehen wird angezeigt:

![Benutzerdefinierte Ergebnisse in BrowserStack](bstack_custom_results.png)

### Sauce Labs

Sehen wir uns ein Beispiel an, das zeigt, wie Selenium-Tests auf Sauce Labs ausgeführt werden:

1. Erstellen Sie in Ihrem Projektverzeichnis eine neue Datei namens `sauce_google_test.js`.
2. Fügen Sie den folgenden Inhalt ein:

   ```js
   const { Builder, By, Key } = require("selenium-webdriver");

   const username = "YOUR-USER-NAME";
   const accessKey = "YOUR-ACCESS-KEY";

   const driver = new Builder()
     .withCapabilities({
       browserName: "chrome",
       platform: "Windows XP",
       version: "43.0",
       username,
       accessKey,
     })
     .usingServer(
       `https://${username}:${accessKey}@ondemand.saucelabs.com:443/wd/hub`,
     )
     .build();

   driver.get("http://www.google.com");

   driver.findElement(By.name("q")).sendKeys("webdriver");

   driver.sleep(1000).then(() => {
     driver.findElement(By.name("q")).sendKeys(Key.TAB);
   });

   driver.findElement(By.name("btnK")).click();

   driver.sleep(2000).then(() => {
     driver.getTitle().then((title) => {
       if (title === "webdriver - Google Search") {
         console.log("Test passed");
       } else {
         console.log("Test failed");
       }
     });
   });

   driver.quit();
   ```

3. Rufen Sie Ihren Benutzernamen und Zugriffsschlüssel in Ihren [Sauce-Labs-Benutzereinstellungen](https://app.saucelabs.com/user-settings) ab. Ersetzen Sie im Code die Platzhalter `YOUR-USER-NAME` und `YOUR-ACCESS-KEY` durch die tatsächlichen Werte. Bewahren Sie diese Daten sicher auf.
4. Führen Sie Ihren Test mit dem folgenden Befehl aus:

   ```bash
   node sauce_google_test
   ```

   Der Test wird an Sauce Labs gesendet und das Ergebnis in Ihrer Konsole ausgegeben. Daran zeigt sich, wie wichtig ein Mechanismus zur Ausgabe von Testergebnissen ist!

5. Wenn Sie jetzt Ihr [Sauce-Labs-Dashboard für automatisierte Tests](https://app.saucelabs.com/dashboard/tests) aufrufen, sehen Sie Ihren Test in der Liste. Dort können Sie Videos, Screenshots und weitere Daten einsehen.
   ![Automatisierter Test in Sauce Labs](sauce_labs_automated_test.png)

> [!NOTE]
> Der [Platform Configurator von Sauce Labs](https://saucelabs.com/products/platform-configurator#/) ist ein nützliches Werkzeug, um anhand des gewünschten Browsers und Betriebssystems Capability-Objekte für Ihre Treiberinstanzen zu erstellen.

> [!NOTE]
> Weitere hilfreiche Informationen zu Tests mit Sauce Labs und Selenium finden Sie unter [Erste Schritte mit Selenium für automatisierte Website-Tests](https://docs.saucelabs.com/web-apps/automated-testing/selenium/) und [Selenium-Tests mit Node.js sofort ausführen](https://docs.saucelabs.com/web-apps/automated-testing/selenium/sample-scripts/#nodejs).

#### Sauce-Labs-Testdetails programmatisch ergänzen

Mit der Sauce-Labs-API können Sie Ihrem Test zusätzliche Angaben hinzufügen, etwa ob er bestanden wurde und wie er heißt. Sauce Labs kennt diese Angaben standardmäßig nicht!

Gehen Sie dazu wie folgt vor:

1. Installieren Sie den Node-Wrapper für Sauce Labs mit dem folgenden Befehl (erfordert Node.js 22.19.0 oder neuer):

   ```bash
   npm install saucelabs --save-dev
   ```

2. Ergänzen Sie in `sauce_google_test.js` neben dem Selenium-Import den Import für Sauce Labs:

   ```js
   const SauceLabs = require("saucelabs").default;
   ```

3. Erstellen Sie unterhalb der vorhandenen Deklarationen von `username` und `accessKey` einen Sauce-Labs-Client:

   ```js
   const saucelabs = new SauceLabs({
     user: username,
     key: accessKey,
   });
   ```

4. Ersetzen Sie den gesamten Code nach der Deklaration von `driver`, einschließlich des ursprünglichen Aufrufs `driver.quit()`, durch den folgenden Code. Die Selenium-Sitzungs-ID ist zugleich die Sauce-Labs-Job-ID; `getId()` ruft sie aus der Sitzung ab:

   ```js
   async function runTest() {
     try {
       const session = await driver.getSession();
       await driver.get("https://www.google.com");
       await driver.findElement(By.name("q")).sendKeys("webdriver", Key.ENTER);
       await driver.sleep(2000);
       const title = await driver.getTitle();
       const testPassed = title === "webdriver - Google Search";
       console.log(testPassed ? "Test passed" : "Test failed");

       await saucelabs.updateJob(username, session.getId(), {
         name: "Google search results page title test",
         passed: testPassed,
       });
     } finally {
       await driver.quit();
     }
   }

   runTest().catch((error) => {
     console.error(error);
     process.exitCode = 1;
   });
   ```

Der Aufruf `saucelabs.updateJob()` erfasst das Ergebnis, bevor die Browsersitzung geschlossen wird. Der Block `finally` schließt die Sitzung auch dann, wenn der Test oder die Aktualisierung fehlschlägt.

Wenn Sie jetzt zu Ihrem [Sauce-Labs-Dashboard für automatisierte Tests](https://app.saucelabs.com/dashboard/tests) zurückkehren, sollten Sie sehen, dass Ihrem neuen Job die aktualisierten Daten zugeordnet sind:

![Aktualisierte Jobinformationen in Sauce Labs](sauce_labs_updated_job_info.png)

### Ein eigener entfernter Server

Wenn Sie keinen Dienst wie Sauce Labs oder BrowserStack verwenden möchten, können Sie einen eigenen entfernten Testserver einrichten. Sehen wir uns an, wie das geht.

1. Der entfernte Selenium-Server benötigt Java. Laden Sie auf der [Downloadseite für Java SE](https://www.oracle.com/java/technologies/downloads/) das neueste JDK für Ihre Plattform herunter und installieren Sie es.
2. Laden Sie als Nächstes den neuesten [eigenständigen Selenium-Server](https://selenium-release.storage.googleapis.com/index.html) herunter. Er dient als Proxy zwischen Ihrem Skript und den Browser-Treibern. Wählen Sie die neueste stabile Versionsnummer (keine Beta-Version) und aus der Liste eine Datei, deren Name mit „selenium-server-standalone“ beginnt. Legen Sie die heruntergeladene Datei an einem geeigneten Ort ab, beispielsweise in Ihrem Benutzerverzeichnis. Falls Sie den Speicherort noch nicht zu `PATH` hinzugefügt haben, tun Sie dies jetzt (siehe [Selenium in Node einrichten](#selenium_in_node_einrichten)).
3. Starten Sie den eigenständigen Server, indem Sie Folgendes in ein Terminal auf Ihrem Servercomputer eingeben:

   ```bash
   java -jar selenium-server-standalone-3.0.0.jar
   ```

   Passen Sie dabei den Dateinamen der `.jar`-Datei so an, dass er genau mit Ihrer Datei übereinstimmt.

4. Der Server läuft unter `http://localhost:4444/wd/hub`. Rufen Sie diese Adresse auf, um zu sehen, was angezeigt wird.

Nachdem der Server läuft, erstellen wir einen Demotest, der auf dem entfernten Selenium-Server ausgeführt wird.

1. Erstellen Sie eine Kopie Ihrer Datei `google_test.js`, nennen Sie sie `google_test_remote.js` und legen Sie sie in Ihrem Projektverzeichnis ab.
2. Aktualisieren Sie die Codezeile, die mit `const driver = …` beginnt, wie folgt:

   ```js
   const driver = new Builder()
     .forBrowser(Browser.FIREFOX)
     .usingServer("http://localhost:4444/wd/hub")
     .build();
   ```

3. Führen Sie Ihren Test aus. Er sollte wie erwartet ablaufen, diesmal jedoch auf dem eigenständigen Server:

   ```bash
   node google_test_remote.js
   ```

Das ist ziemlich praktisch. Wir haben das lokal getestet, aber Sie könnten den Server mit den passenden Browser-Treibern auf nahezu jedem Server einrichten und Ihre Skripte über die URL verbinden, unter der Sie ihn bereitstellen.

## Selenium in CI-Werkzeuge integrieren

Sie können Selenium und verwandte Werkzeuge wie Sauce Labs auch in Werkzeuge für {{Glossary("continuous_integration", "Continuous Integration")}} (CI) integrieren. So können Sie Ihre Tests über ein CI-Werkzeug ausführen und Änderungen nur dann in Ihr Code-Repository übernehmen, wenn die Tests bestehen.

Eine ausführliche Betrachtung dieses Themas würde den Rahmen dieses Artikels sprengen. Für den Einstieg empfehlen wir Travis CI: Es ist wahrscheinlich eines der am einfachsten einzurichtenden CI-Werkzeuge und lässt sich gut mit Web-Werkzeugen wie GitHub und Node integrieren.

Für den Einstieg eignen sich beispielsweise:

- [Travis CI für absolute Anfänger](https://docs.travis-ci.com/user/for-beginners)
- [Ein Node.js-Projekt erstellen](https://docs.travis-ci.com/user/languages/javascript-with-nodejs/) (mit Travis)
- [Sauce Labs mit Travis CI verwenden](https://docs.travis-ci.com/user/sauce-connect/)

> [!NOTE]
> Wenn Sie fortlaufende Tests mit **codefreier Automatisierung** durchführen möchten, können Sie [Endtest](https://endtest.io/) oder [TestingBot](https://testingbot.com/) verwenden.

## Zusammenfassung

Wir hoffen, dass Ihnen dieses Modul Spaß gemacht hat und Sie nun genug über das Schreiben und Ausführen automatisierter Tests wissen, um Ihre eigenen Tests zu erstellen.

{{PreviousMenu("Learn_web_development/Extensions/Testing/Automated_testing", "Learn_web_development/Extensions/Testing")}}
