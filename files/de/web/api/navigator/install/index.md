---
title: "Navigator: install()-Methode"
short-title: install()
slug: Web/API/Navigator/install
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}

Die Methode **`navigator.install()`** weist den Browser an, eine {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} zu installieren, sofern sie die Voraussetzungen dafür erfüllt. Dabei kann es sich um die App handeln, aus der die Methode aufgerufen wird, oder um eine App an einem anderen Speicherort auf derselben oder einer anderen Origin.

## Syntax

```js-nolint
install()
install(options)
```

### Parameter

- `options` {{optional_inline}}
  - : Ein Optionsobjekt. Wird es weggelassen, versucht der Browser, das aktuelle Dokument als PWA zu installieren. Das Objekt kann die folgenden Eigenschaften enthalten:
    - `manifest`
      - : Ein String mit einer URL, die auf das [Web-App-Manifest](/de/docs/Web/Progressive_web_apps/Manifest) der zu installierenden PWA verweist.
    - `manifestId` {{optional_inline}}
      - : Ein String mit einer URL, die die ID der zu installierenden PWA repräsentiert. Diese Eigenschaft kann weggelassen werden, wenn das unter `manifest` angegebene Manifest ein gültiges [`id`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id)-Feld enthält.

### Rückgabewert

Ein Promise, das bei erfolgreicher Installation mit einem leeren Objekt erfüllt wird.

### Ausnahmen

Das Promise kann aus folgenden Gründen zurückgewiesen werden:

- `AbortError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Installation wurde vom Benutzer oder vom User Agent abgebrochen.
- `DataError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Installation ist fehlgeschlagen, weil die bereitgestellten Daten unzureichend waren – beispielsweise weil das Manifest nicht wohlgeformt war oder weder im Manifest noch beim Methodenaufruf eine `manifestId` angegeben wurde.
- {{jsxref("TypeError")}}
  - : Tritt auf, wenn:

    - Das `options`-Objekt angegeben wurde, aber die Eigenschaft `manifest` fehlt.
    - Die Werte für `manifest` oder `manifestId` ungültig oder leer sind.

Die folgenden Ausnahmen können synchron ausgelöst werden:

- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Methode `install()` wurde in einem eingebetteten `<iframe>` oder während des Prerenderings aufgerufen.
- `NotAllowedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Methode `install()` wurde ohne transiente Benutzeraktivierung aufgerufen.
- `SecurityError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Methode `install()` wurde durch eine Permissions Policy oder durch Sandbox-Einschränkungen untersagt.

## Beschreibung

Die Funktion `install()` bietet Entwicklern eine programmatische Möglichkeit, einen {{htmlelement("button")}} oder ein anderes Steuerelement zu erstellen, mit dem eine {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} auf dem Gerät des Benutzers installiert wird. Die App muss die grundlegenden Kriterien für die [Installierbarkeit](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable#installability) einer PWA erfüllen.

Dabei wird derselbe Bestätigungsdialog für die Installation verwendet wie bei der integrierten Installationsfunktion des Browsers. Die Methode bietet jedoch einige Vorteile: Entwickler können damit einen Installationsablauf gestalten, der über unterstützte Browser hinweg einheitlicher ist, flexibler platziert werden kann und leichter zu finden ist.

> [!NOTE]
> Mit {{htmlelement("install")}} gibt es ein entsprechendes HTML-Element, das einen deklarativen Mechanismus zum Erstellen einer solchen Installationsschaltfläche bietet.

> [!NOTE]
> Code, der innerhalb von {{htmlelement("iframe")}}-Elementen ausgeführt wird, darf `Navigator.install()` nicht verwenden.

### Verwendungsszenarien

Es gibt drei unterschiedliche Szenarien, in denen `install()` nützlich ist:

1. **Installation von derselben Origin: Aktuelle Website installieren.** Wenn Sie Benutzern lediglich ermöglichen möchten, die gerade besuchte Website als PWA zu installieren, können Sie die Methode `install()` bei einem Benutzerinteraktionsereignis ohne `options`-Objekt aufrufen. Der Browser findet das Manifest der App dann über ihr [`<link rel="manifest"> `](/de/docs/Web/HTML/Reference/Attributes/rel/manifest)-Element.

   ```js
   installBtn.addEventListener("click", () => {
     navigator.install();
   });
   ```

2. **Installation von derselben Origin: Mehrere Apps von einer Einstiegsseite installieren.** Wenn Ihre Website mehrere PWAs in getrennten Unterverzeichnissen enthält, können Sie auf der Startseite mehrere Installationsschaltflächen bereitstellen. Diese rufen `install()` mit unterschiedlichen `manifest`-Optionen auf, die auf die Manifeste der jeweiligen Apps verweisen.

   ```js
   installBtn1.addEventListener("click", () => {
     navigator.install({
       manifest: "https://example.com/app1/manifest.json",
     });
   });

   installBtn2.addEventListener("click", () => {
     navigator.install({
       manifest: "https://example.com/app2/manifest.json",
     });
   });

   installBtn3.addEventListener("click", () => {
     navigator.install({
       manifest: "https://example.com/app3/manifest.json",
     });
   });
   ```

3. **Installation von einer anderen Origin: App-Store eines Drittanbieters.** Ein App-Katalog eines Drittanbieters kann die Installation beliebiger Apps mit einem Klick ermöglichen, indem er auf das jeweilige App-Manifest verweist:

   ```js
   installBtn1.addEventListener("click", () => {
     navigator.install({
       manifest: "https://example1.com/app/manifest.json",
     });
   });

   installBtn2.addEventListener("click", () => {
     navigator.install({
       manifest: "https://example2.com/app/manifest.json",
     });
   });
   ```

Für die Werte von `manifest` und `manifestId` können Sie absolute oder relative URLs angeben. Eine relative URL wird anhand der Basis-URL des aktuellen Dokuments aufgelöst.

Wenn der Aufruf von `install()` ein `manifest` enthält, läuft die Berechtigungsabfrage anders ab: Benutzer werden nicht nur gefragt, ob sie die jeweilige App installieren möchten, sondern auch, ob sie der aktuellen Website die Berechtigung zum Installieren von Apps erteilen. Die zugrunde liegende Berechtigungsfunktion heißt `web-app-installation` und kann mithilfe der [Permissions API](/de/docs/Web/API/Permissions_API) programmatisch überwacht werden.

### `manifestId` angeben

Für die Installation einer App ist eine Manifest-ID erforderlich, die die Identität der App repräsentiert. Die bisherigen Beispiele setzen voraus, dass die App-Manifeste ein [`id`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id)-Feld enthalten. Dies ist die empfohlene Vorgehensweise: Siehe [Immer eine `id` angeben](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id#always_include_an_id). Da der Browser die ID im Manifest finden kann, müssen Sie bei Ihren `install()`-Aufrufen keine `manifestId`-Eigenschaft angeben.

Wenn Ihr Manifest kein `id`-Feld enthält, verwendet der Browser dessen [`start_url`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/start_url) als ID. Sie müssen diese URL dann zusätzlich in der Eigenschaft `manifestId` des `install()`-Aufrufs angeben. Stimmt sie nicht mit der ID der App überein, schlägt die Installation mit einem `DataError` fehl.

Beispiel:

```js
installBtn.addEventListener("click", () => {
  navigator.install({
    manifest: "https://example.com/app1/manifest.json",
    manifestId: "https://example1.com/app/index.html",
  });
});
```

## Sicherheitsaspekte

Die Methode `Navigator.install()` ist auf [sichere Kontexte](/de/docs/Web/Security/Defenses/Secure_Contexts) (HTTPS) beschränkt. Außerdem muss der Benutzer kürzlich mit der Seite interagiert haben (eine [transiente Benutzeraktivierung](/de/docs/Web/Security/Defenses/User_activation) ist erforderlich).

Der Zugriff auf die API wird zudem über die {{httpheader("Permissions-Policy/web-app-installation", "web-app-installation")}}-Direktive von {{httpheader("Permissions-Policy")}} gesteuert. Da Code innerhalb von {{htmlelement("iframe")}}-Elementen `install()` nicht verwenden darf, dient diese Direktive ausschließlich dazu, die Verwendung von `install()` im eigenen Dokument zu unterbinden, indem ihr Wert auf `()` gesetzt wird.

Wenn `Navigator.install()` mit einem Optionsobjekt aufgerufen wird, werden Benutzer außerdem gebeten, der aktuellen Website die Berechtigung zum Installieren von Apps zu erteilen. Der aktuelle Berechtigungsstatus kann über die [Permissions API](/de/docs/Web/API/Permissions_API) abgefragt werden (der Name der Berechtigungsfunktion lautet `web-app-installation`).

## Beispiele

Vollständige Demos finden Sie hier:

- [Die aktuelle App mit `install()` installieren](https://mdn.github.io/pwa-examples/install-demos/install-method-app/) ([Quellcode](https://github.com/mdn/pwa-examples/tree/main/install-demos/install-method-app))
- [Mehrere Apps von einer Katalogseite mit `install()` installieren](https://mdn.github.io/pwa-examples/install-demos/install-method-catalog/) ([Quellcode](https://github.com/mdn/pwa-examples/tree/main/install-demos/install-method-catalog))

### Aktuelles Dokument installieren

Um das aktuelle Dokument als PWA zu installieren, können Sie die Methode `install()` bei einem Benutzerinteraktionsereignis ohne `options`-Objekt aufrufen, sofern das Web-App-Manifest ein [`id`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id)-Feld enthält. Der Browser findet das Manifest der App über ihr [`<link rel="manifest"> `](/de/docs/Web/HTML/Reference/Attributes/rel/manifest)-Element.

```js
installBtn.addEventListener("click", () => {
  navigator.install();
});
```

### Andere Dokumente installieren

Ein App-Katalog eines Drittanbieters kann die Installation beliebiger Apps mit einem Klick ermöglichen, indem er deren Manifeste über die `manifest`-Eigenschaft der Funktion `install()` angibt:

```js
installBtn1.addEventListener("click", () => {
  navigator.install({
    manifest: "https://example1.com/app/manifest.json",
  });
});

installBtn2.addEventListener("click", () => {
  navigator.install({
    manifest: "https://example2.com/app/manifest.json",
  });
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{htmlelement("install")}}
- Die {{httpheader("Permissions-Policy/web-app-installation", "web-app-installation")}}-[Permissions Policy](/de/docs/Web/HTTP/Guides/Permissions_Policy)
- [Permissions API](/de/docs/Web/API/Permissions_API)
- [Installation aus Ihrer PWA heraus auslösen](/de/docs/Web/Progressive_web_apps/How_to/Trigger_install_prompt)
- [PWAs installierbar machen](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)
- [Web-Apps installieren und deinstallieren](/de/docs/Web/Progressive_web_apps/Guides/Installing)
