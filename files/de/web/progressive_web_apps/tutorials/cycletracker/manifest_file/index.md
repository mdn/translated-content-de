---
title: "CycleTracker: Manifest und Icons"
short-title: Manifest und Icons
slug: Web/Progressive_web_apps/Tutorials/CycleTracker/Manifest_file
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{PreviousMenuNext("Web/Progressive_web_apps/Tutorials/CycleTracker/JavaScript_functionality", "Web/Progressive_web_apps/Tutorials/CycleTracker/Service_workers", "Web/Progressive_web_apps/Tutorials/CycleTracker")}}

Eine PWA-Manifestdatei ist eine JSON-Datei, die Informationen über die Funktionen einer App bereitstellt. Dadurch kann die App nach der Installation auf dem Gerät der Nutzer wie eine native App aussehen und sich auch so verhalten. Das Manifest enthält Metadaten zu Ihrer App, darunter ihren Namen, ihre Icons und Vorgaben für ihre Darstellung.

Laut Spezifikation sind alle Manifest-Schlüssel (oder -Member) optional. Manche Browser, Betriebssysteme und App-Anbieter verlangen jedoch [bestimmte Member](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable#required_manifest_members), damit eine Web-App als PWA gilt. Wenn Sie einen Namen oder Kurznamen, eine Start-URL, ein Icon, das bestimmte Mindestanforderungen erfüllt, und den Anzeigemodus der PWA angeben, erfüllt Ihre App die Manifest-Anforderungen einer PWA.

Eine minimale Manifestdatei für unsere App zur Verfolgung des Menstruationszyklus könnte so aussehen:

```json
{
  "short_name": "CT",
  "start_url": "./",
  "icons": [
    {
      "src": "icon-512.png",
      "sizes": "512x512"
    }
  ],
  "display": "standalone"
}
```

Bevor wir die Manifestdatei speichern und in unserer HTML-Datei darauf verlinken, können wir ein weiterhin kompaktes, aber aussagekräftigeres JSON-Objekt erstellen, das Identität, Darstellung und Icons der PWA definiert. Das obige Beispiel würde funktionieren. Sehen wir uns aber die Member darin sowie einige weitere Member an, mit denen sich das Erscheinungsbild unserer CycleTracker-PWA genauer festlegen lässt.

## App-Identität

Damit Ihre PWA identifiziert werden kann, muss das JSON einen `name`- oder `short_name`-Member oder beide enthalten. Zusätzlich kann es eine `description` enthalten.

- [`name`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/name)
  - : Der Name der PWA. Er wird unter anderem verwendet, wenn das Betriebssystem Anwendungen auflistet, und als Beschriftung neben dem App-Icon angezeigt.
- [`short_name`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/short_name)
  - : Der Name der PWA, der angezeigt wird, wenn für den `name` nicht genügend Platz vorhanden ist. Er wird als Beschriftung für Icons auf Smartphone-Bildschirmen verwendet, unter anderem im Dialog „Zum Home-Bildschirm hinzufügen“ unter iOS.

Wenn sowohl `name` als auch `short_name` vorhanden sind, wird in den meisten Fällen `name` verwendet. `short_name` kommt zum Einsatz, wenn für den App-Namen nur wenig Platz zur Verfügung steht.

- [`description`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/description)
  - : Eine Erklärung, was die Anwendung tut. Sie bietet eine {{Glossary("accessible_description", "barrierefreie Beschreibung")}} des Zwecks und der Funktion der Anwendung.

### Aufgabe

Schreiben Sie die ersten Zeilen Ihrer Manifestdatei. Sie können den folgenden Text, zurückhaltendere oder aussagekräftigere Werte sowie eine Beschreibung Ihrer Wahl verwenden.

### Beispiellösung

```json
{
  "name": "CycleTracker: Period Tracking app",
  "short_name": "CT",
  "description": "Securely and confidentially track your menstrual cycle. Enter the start and end dates of your periods, saving your private data to your browser on your device, without sharing it with the rest of the world."
}
```

## App-Darstellung

Das Erscheinungsbild einer installierten PWA und ihrer Offline-Ansicht wird im Manifest definiert. Zu den Manifest-Membern für die Darstellung gehören `start_url` und `display` sowie Member, mit denen Sie [die Farben Ihrer App anpassen](/de/docs/Web/Progressive_web_apps/How_to/Customize_your_app_colors) können, darunter `theme_color` und `background_color`.

- [`start_url`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/start_url)
  - : Die Startseite, die geöffnet wird, wenn jemand die PWA startet.

- [`display`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/display)
  - : Steuert den Anzeigemodus der App. Mögliche Werte sind `fullscreen`, `standalone`, bei dem die [PWA als eigenständige Anwendung](/de/docs/Web/Progressive_web_apps/How_to/Create_a_standalone_app) angezeigt wird, `minimal-ui`, das einer eigenständigen Ansicht ähnelt, aber UI-Elemente zur Steuerung der Navigation bietet, und `browser`, das die App in einer regulären Browseransicht öffnet.

Außerdem gibt es den Member [`orientation`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/orientation), der die Standardausrichtung der PWA als `portrait` oder `landscape` festlegt. Da unsere App in beiden Ausrichtungen gut funktioniert, lassen wir diesen Member weg.

### Farben

- [`theme_color`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/theme_color)
  - : Die Standardfarbe für [UI-Elemente des Betriebssystems und des Browsers](/de/docs/Web/Progressive_web_apps/How_to/Customize_your_app_colors#define_a_theme_color), etwa die Statusleiste auf manchen Mobilgeräten und die Titelleiste der Anwendung auf Desktop-Betriebssystemen.
- [`background_color`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/background_color)
  - : Eine Platzhalterfarbe, die als [Hintergrund der App](/de/docs/Web/Progressive_web_apps/How_to/Customize_your_app_colors#customize_the_app_window_background_color) angezeigt wird, bis das CSS geladen ist. Für einen nahtlosen Übergang zwischen dem Start und dem vollständigen Laden der App empfiehlt es sich, den {{cssxref("&lt;color&gt;")}}-Wert zu verwenden, der für die App als {{cssxref("background-color")}} festgelegt ist.

### Aufgabe

Ergänzen Sie die Manifestdatei, die Sie in der vorherigen Aufgabe begonnen haben, um Angaben zur Darstellung.

### Beispiellösung

Da die Beispielanwendung aus einer einzelnen Seite in einem Unterverzeichnis besteht, können wir `"./"` als `start_url` verwenden oder den Member ganz weglassen. Aus demselben Grund können wir die App ohne Browser-UI anzeigen, indem wir `display` auf `standalone` setzen.

In [unserem CSS](/de/docs/Web/Progressive_web_apps/Tutorials/CycleTracker/HTML_and_CSS#css_content) ist `background-color: #eeffee;` für den `body`-Elementselektor festgelegt. Wir verwenden `#eeffee`, um einen nahtlosen Übergang von der Platzhalteransicht zur geladenen App zu gewährleisten.

```json
{
  "name": "...",
  "short_name": "...",
  "description": "...",
  "start_url": "./",
  "theme_color": "#eeffee",
  "background_color": "#eeffee",
  "display": "standalone"
}
```

## App-Icons

PWA-Icons helfen Nutzern, Ihre App zu erkennen, machen sie optisch ansprechender und erleichtern es, sie zu finden. Das PWA-App-Icon erscheint auf Startbildschirmen, in App-Launchern oder in Suchergebnissen von App-Stores. Die Größe des dargestellten Icons und die Anforderungen an die Datei hängen davon ab, wo und von wem es angezeigt wird. Im Manifest legen Sie die Bilder fest.

Im JSON-Objekt des Manifests gibt der Member `icons` ein Array aus einem oder mehreren Icon-Objekten für verschiedene Kontexte an. Jedes Objekt hat die Member `src` und `sizes` sowie optional `type` und `purpose`. Der `src`-Member jedes Icon-Objekts gibt die Quelle einer einzelnen Bilddatei an. Der `sizes`-Member enthält eine durch Leerzeichen getrennte Liste von Größen, für die das jeweilige Bild verwendet werden soll, oder das Schlüsselwort `any`. Der Wert hat dasselbe Format wie das Attribut [`sizes`](/de/docs/Web/HTML/Reference/Elements/link#sizes) des Elements {{HTMLElement("link")}}. Der `type`-Member gibt den MIME-Typ des Bildes an.

```json
{
  "name": "MyApp",
  "icons": [
    {
      "src": "icons/tiny.webp",
      "sizes": "48x48"
    },
    {
      "src": "icons/small.png",
      "sizes": "72x72 96x96 128x128 256x256",
      "purpose": "maskable"
    },
    {
      "src": "icons/large.png",
      "sizes": "512x512"
    },
    {
      "src": "icons/scalable.svg",
      "sizes": "any"
    }
  ]
}
```

Alle Icons sollten ein einheitliches Erscheinungsbild haben, damit Nutzer Ihre PWA wiedererkennen. Je größer ein Icon ist, desto mehr Details kann es enthalten. Zwar sind alle Icon-Dateien quadratisch, manche Betriebssysteme stellen sie jedoch in anderen Formen dar und schneiden dafür Teile ab oder „maskieren“ das Icon. Andere verkleinern und zentrieren ein nicht maskierbares Icon vor einem Hintergrund. Die [Safe Zone](/de/docs/Web/Progressive_web_apps/How_to/Define_app_icons#support_masking) ist der innere Bereich von 80 % der Bilddatei, der auch dann richtig dargestellt wird, wenn das Icon kreisförmig maskiert wird. Mit dem Member `purpose` können Icons als sicher maskierbar gekennzeichnet werden: Der Wert `maskable` definiert das [Icon als adaptiv](https://web.dev/articles/maskable-icon).

In Safari und damit auch unter iOS und iPadOS haben [nicht standardisierte `apple-touch-icon`-Angaben](/de/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata#adding_custom_icons_to_your_site), die Sie über {{HTMLElement("link")}} im {{HTMLElement("head")}} des HTML-Dokuments einfügen, Vorrang vor den im Manifest definierten Icons.

### Aufgabe

Fügen Sie der Manifestdatei, an der Sie arbeiten, die Icons hinzu.

Als Anspielung auf die Wörter „cycle“ und „period“ in CycleTracker und passend zu unserer grünen Themenfarbe könnten alle unsere Icon-Bilder hellgrüne Quadrate mit einem grünen Kreis sein. Die kleinste Datei, `circle.ico`, könnte nur einen Kreis enthalten, der sowohl den Punkt als Satzzeichen („period“) als auch die Themenfarbe der App darstellt. Die dazwischenliegenden Bilder `circle.svg`, `tire.svg` und `wheel.svg` könnten mit zunehmender Größe mehr Details zeigen: von einem einfachen Kreis über einen Reifen bis zu einem detaillierten Rad mit Speichen und Schatten für die größten Icons. Das Gestalten von Icons liegt allerdings außerhalb des Rahmens dieses Tutorials.

```html hidden
<div>
  <img alt="a green circle" src="circle.svg" role="img" />
  <img alt="a simple wheel" src="tire.svg" role="img" />
  <img alt="a detailed wheel" src="wheel.svg" role="img" />
</div>
```

```css hidden
div {
  display: flex;
  gap: 5px;
}
img {
  width: 33%;
}
```

{{EmbedLiveSample("app_iconography", 600, 250)}}

### Beispiellösung

```json
{
  "name": "...",
  "short_name": "...",
  "description": "...",
  "start_url": "...",
  "theme_color": "...",
  "background_color": "...",
  "display": "...",
  "icons": [
    {
      "src": "circle.ico",
      "sizes": "48x48"
    },
    {
      "src": "icons/circle.svg",
      "sizes": "72x72 96x96",
      "purpose": "maskable"
    },
    {
      "src": "icons/tire.svg",
      "sizes": "128x128 256x256"
    },
    {
      "src": "icons/wheel.svg",
      "sizes": "512x512"
    }
  ]
}
```

## Das Manifest zur App hinzufügen

Sie haben jetzt eine vollständig nutzbare Manifestdatei. Speichern Sie sie und verlinken Sie sie in unserer HTML-Datei.

Die Dateiendung des Manifests kann, wie in der Spezifikation vorgeschlagen, `.webappmanifest` sein. Da es sich um eine JSON-Datei handelt, wird jedoch meist die von Browsern unterstützte Endung `.json` verwendet.

Bei PWAs muss die Manifestdatei im HTML-Dokument der App verlinkt sein. Unsere App ist bereits voll funktionsfähig, aber noch keine PWA, weil die Verknüpfung zu unserer externen JSON-Manifestdatei fehlt. Um die externe JSON-Ressource einzubinden, verwenden wir das Element `<link>` mit dem Attribut `rel="manifest"` und setzen das Attribut `href` auf den Speicherort der Ressource.

```html
<link rel="manifest" href="cycletracker.json" />
```

Das Element `<link>` wird am häufigsten verwendet, um Stylesheets und bei PWAs die erforderliche Manifestdatei zu verlinken. Darüber hinaus dient es unter anderem dazu, [Website-Icons festzulegen](/de/docs/Web/HTML/Reference/Attributes/rel#icon), sowohl Favicons als auch Icons für den Startbildschirm und Apps auf Mobilgeräten.

```html
<link rel="icon" href="icons/circle.svg" />
```

Wenn Sie die Endung `.webmanifest` verwenden, setzen Sie `type="application/manifest+json"`, falls Ihr Server diesen MIME-Typ nicht unterstützt.

### Aufgabe

Speichern Sie die Manifestdatei, die Sie in den vorherigen Schritten erstellt haben, und verlinken Sie sie anschließend in der Datei `index.html`.

Optional können Sie in Ihrem HTML auch ein Shortcut-Icon verlinken.

### Beispiellösung

Der {{HTMLelement("head")}} von `index.html` könnte jetzt so aussehen:

```html
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width" />
  <title>Cycle Tracker</title>
  <link rel="stylesheet" href="style.css" />
  <link rel="manifest" href="cycletracker.json" />
  <link rel="icon" href="icons/circle.svg" />
</head>
```

Sehen Sie sich die [Datei `cycletracker.json`](https://mdn.github.io/pwa-examples/cycletracker/manifest_file/cycletracker.json) und den [Quellcode des Projekts](https://github.com/mdn/pwa-examples/tree/main/cycletracker/manifest_file) auf GitHub an.

Wenn eine Manifestdatei vorhanden ist und die Website über eine `https://`-URL (oder `localhost`) geladen wird, erkennen [die meisten Browser](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable#installation_from_browser_ui) sie als PWA; manche bieten auch ihre Installation an. Damit unsere PWA offline funktioniert, müssen wir noch einen Service Worker hinzufügen.

## Manifestdateien debuggen

Einige Entwicklerwerkzeuge für Browser bieten Einblicke in das App-Manifest. In den Entwicklerwerkzeugen von Edge, Firefox und Chrome sind die Manifest-Member und ihre Werte im Bereich „Application“ sichtbar.

![In den Entwicklerwerkzeugen enthält der linke Bereich Links zum Manifest. Rechts steht „App Manifest“; der Dateiname ist ein Link zur JSON-Datei.](debugger_devtools.jpg)

Der Bereich „App Manifest“ zeigt den Namen der Manifestdatei als Link sowie Abschnitte für Identität, Darstellung und Icons.

![Die Manifest-Member für Identität und Darstellung mit ihren Werten, sofern vorhanden.](manifest_identity_and_presentation.jpg)

Unterstützte Manifest-Member werden zusammen mit allen angegebenen Werten angezeigt. In diesem Screenshot sind auch `orientation` und `id` aufgeführt, obwohl wir diese Member nicht angegeben haben. Im App-Bereich können Sie die Manifest-Member einsehen und zusätzliche Hinweise erhalten: In diesem Beispiel erfahren wir, dass wir das Feld `id` auf „/“ setzen müssen, um eine App-ID anzugeben, die der aktuellen Identität entspricht.

Chrome und Edge zeigen außerdem Fehler und Warnungen, Protokoll-Handler sowie Informationen an, mit denen sich Manifest und Icons verbessern lassen.

Unsere Web-App hat keine Protokoll-Handler; dieses Thema wird in diesem Tutorial nicht behandelt. Hätten wir welche hinzugefügt, würden sie unter „Protocol Handlers“ erscheinen. Da dieser Abschnitt leer ist, verlinken die Entwicklerwerkzeuge stattdessen auf weiterführende Informationen zum Thema.

![Die vier Icons aus der Manifestdatei, ohne Hintergrund, da die Option „show only the minimum safe area for maskable icons“ aktiviert ist.](manifest_icons.jpg)

Der Manifestbereich zeigt außerdem Informationen zum sicheren Bereich für maskierbare Icons und einen Link zu einem [PWA-Bildgenerator](https://www.pwabuilder.com/imageGenerator). Dieses Tool erstellt mehr als 100 quadratische PNG-Bilder für Android, Apple-Betriebssysteme und Windows sowie ein JSON-Objekt, das alle Bilder und ihre Größen auflistet. Die erzeugten Bilder entsprechen möglicherweise nicht Ihren Anforderungen. Die Liste der für jedes Betriebssystem erzeugten Bildgrößen zeigt jedoch, wie unterschiedlich die Umgebungen sind, in denen PWAs bereitgestellt und angezeigt werden können.

Mit den Entwicklerwerkzeugen lässt sich erkennen, welche Manifest-Member unterstützt werden. Beachten Sie, dass die Firefox-Entwicklerwerkzeuge Einträge für `dir`, `lang`, `orientation`, `scope` und `id` anzeigen, obwohl diese Member in unserer Manifestdatei fehlen. Firefox zeigt für jedes Icon auch den Wert des Members `purpose` an. Wenn `purpose` nicht ausdrücklich festgelegt ist, wird `any` angezeigt.

![Der Manifestbereich in den Firefox-Entwicklerwerkzeugen: Für die nicht angegebenen Member dir, scope und id werden Werte angezeigt, für lang und orientation dagegen keine.](manifest_firefox.jpg)

## Nächster Schritt

Damit unsere PWA offline funktioniert, müssen wir [einen Service Worker hinzufügen](/de/docs/Web/Progressive_web_apps/Tutorials/CycleTracker/Service_workers). Das werden wir ohne Framework tun.

{{PreviousMenuNext("Web/Progressive_web_apps/Tutorials/CycleTracker/JavaScript_functionality", "Web/Progressive_web_apps/Tutorials/CycleTracker/Service_workers", "Web/Progressive_web_apps/Tutorials/CycleTracker")}}
