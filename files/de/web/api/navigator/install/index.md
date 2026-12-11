---
title: "Navigator: install()-Methode"
short-title: install()
slug: Web/API/Navigator/install
l10n:
  sourceCommit: 832482e02d94d0a0fa864620c922366c09522ae1
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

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
      - : Ein String mit einer URL, die die ID der zu installierenden PWA darstellt. Diese Eigenschaft kann weggelassen werden, wenn das unter `manifest` angegebene Manifest ein gültiges [`id`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id)-Feld enthält.

### Rückgabewert

Ein Promise, das bei erfolgreicher Installation mit einem leeren Objekt erfüllt wird.

### Ausnahmen

Das Promise kann aus folgenden Gründen zurückgewiesen werden:

- `AbortError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Installation wurde durch den Benutzer oder den User Agent abgebrochen.
- `DataError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Installation ist fehlgeschlagen, weil die bereitgestellten Daten unzureichend waren – beispielsweise weil das Manifest nicht korrekt formatiert war oder weder im Manifest noch beim Methodenaufruf eine `manifestId` angegeben wurde.
- {{jsxref("TypeError")}}
  - : Tritt auf, wenn:

    - das `options`-Objekt angegeben wurde, aber die Eigenschaft `manifest` fehlt.
    - die Werte für `manifest` oder `manifestId` ungültig oder leer sind.

Die folgenden Ausnahmen können synchron ausgelöst werden:

- `InvalidStateError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Methode `install()` wurde in einem eingebetteten `<iframe>` oder während des Prerenderings aufgerufen.
- `NotAllowedError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Die Methode `install()` wurde ohne transiente Benutzeraktivierung aufgerufen.
- `SecurityError` [`DOMException`](/de/docs/Web/API/DOMException)
  - : Der Aufruf der Methode `install()` wurde durch eine Permissions Policy oder durch Sandbox-Einschränkungen untersagt.

## Beschreibung

Die Funktion `install()` bietet Entwicklern eine programmatische Möglichkeit, einen {{htmlelement("button")}} oder ein anderes Steuerelement zu erstellen, mit dem sich eine {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} auf dem Gerät des Benutzers installieren lässt. Die App muss die grundlegenden Kriterien für die [Installierbarkeit](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable#installability) von PWAs erfüllen.

Dabei wird derselbe Bestätigungsdialog wie bei der integrierten Installationsfunktion des Browsers verwendet. Die Methode bietet jedoch einige Vorteile: Entwickler können damit einen Installationsablauf gestalten, der in unterstützenden Browsern einheitlicher ist, sich flexibler platzieren lässt und leichter zu finden ist.

> [!NOTE]
> Mit {{htmlelement("install")}} gibt es ein entsprechendes HTML-Element, das einen deklarativen Mechanismus zum Erstellen einer solchen Installationsschaltfläche bietet.

> [!NOTE]
> Code innerhalb von {{htmlelement("iframe")}}-Elementen darf `Navigator.install()` nicht verwenden.

### Einsatzszenarien

Es gibt drei unterschiedliche Einsatzszenarien, in denen `install()` nützlich ist:

1. **Installation von derselben Origin: Aktuelle Website installieren.** Wenn Sie Benutzern lediglich ermöglichen möchten, die gerade angezeigte Website als PWA zu installieren, können Sie die Methode `install()` bei einem Benutzerinteraktionsereignis ohne `options`-Objekt aufrufen. Der Browser findet das Manifest der App dann über ihr [`<link rel="manifest">`](/de/docs/Web/HTML/Reference/Attributes/rel/manifest)-Element.

   ```js
   installBtn.addEventListener("click", () => {
     navigator.install();
   });
   ```

2. **Installation von derselben Origin: Mehrere Apps über eine Landingpage installieren.** Wenn Ihre Website mehrere PWAs in separaten Unterverzeichnissen enthält, können Sie auf der Startseite mehrere Installationsschaltflächen bereitstellen. Diese rufen `install()` jeweils mit einer anderen `manifest`-Option auf, die auf das Manifest der zu installierenden App verweist.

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

Wenn der Aufruf von `install()` ein `manifest` enthält, läuft die Berechtigungsabfrage anders ab: Benutzer werden nicht nur gefragt, ob sie die jeweilige App installieren möchten, sondern müssen auch bestätigen, dass die aktuelle Website Apps installieren darf. Die zugrunde liegende Berechtigung heißt `web-app-installation` und kann mithilfe der [Permissions API](/de/docs/Web/API/Permissions_API) programmatisch überwacht werden.

### `manifestId` angeben

Für die Installation einer App ist eine Manifest-ID erforderlich, die die Identität der App festlegt. Die vorherigen Beispiele setzen voraus, dass die App-Manifeste ein [`id`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id)-Feld enthalten. Dies ist die empfohlene Vorgehensweise: Siehe [Immer eine `id` angeben](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id#always_include_an_id). Da der Browser die ID im Manifest finden kann, müssen Sie in Ihren `install()`-Aufrufen keine `manifestId`-Eigenschaft angeben.

Wenn Ihr Manifest kein `id`-Feld enthält, verwendet der Browser den Wert von [`start_url`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/start_url) aus dem Manifest als ID. Sie müssen diesen Wert dann aber auch in der Eigenschaft `manifestId` des `install()`-Aufrufs angeben. Stimmt er nicht mit der ID der App überein, schlägt die Installation mit einem `DataError` fehl.

Zum Beispiel:

```js
installBtn.addEventListener("click", () => {
  navigator.install({
    manifest: "https://example.com/app1/manifest.json",
    manifestId: "https://example1.com/app/index.html",
  });
});
```

## Sicherheitsaspekte

Die Methode `Navigator.install()` ist auf [sichere Kontexte](/de/docs/Web/Security/Defenses/Secure_Contexts) (HTTPS) beschränkt. Außerdem muss der Benutzer kürzlich mit der Seite interagiert haben ([transiente Benutzeraktivierung](/de/docs/Web/Security/Defenses/User_activation) ist erforderlich).

Der Zugriff auf die API wird außerdem über die {{httpheader("Permissions-Policy/web-app-installation", "web-app-installation")}}-Direktive der {{httpheader("Permissions-Policy")}} gesteuert. Da Code innerhalb von {{htmlelement("iframe")}}-Elementen `install()` nicht verwenden darf, besteht der einzige Einsatzzweck dieser Direktive darin, die Verwendung von `install()` im eigenen Dokument zu blockieren, indem der Wert auf `()` gesetzt wird.

Wird `Navigator.install()` mit einem Optionsobjekt aufgerufen, werden Benutzer außerdem gebeten, der aktuellen Website die Berechtigung zur Installation von Apps zu erteilen. Der aktuelle Berechtigungsstatus kann über die [Permissions API](/de/docs/Web/API/Permissions_API) abgefragt werden (der Name der Berechtigung lautet `web-app-installation`).

## Beispiele

Vollständige Demos finden Sie hier:

- [Die aktuelle App mit `install()` installieren](https://mdn.github.io/pwa-examples/install-demos/install-method-app/) ([Quellcode](https://github.com/mdn/pwa-examples/tree/main/install-demos/install-method-app))
- [Mehrere Apps von einer Katalogseite mit `install()` installieren](https://mdn.github.io/pwa-examples/install-demos/install-method-catalog/) ([Quellcode](https://github.com/mdn/pwa-examples/tree/main/install-demos/install-method-catalog))

### Aktuelles Dokument installieren

Um das aktuelle Dokument als PWA zu installieren, können Sie die Methode `install()` bei einem Benutzerinteraktionsereignis ohne `options`-Objekt aufrufen, sofern das Web-App-Manifest ein [`id`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id)-Feld enthält. Der Browser findet das Manifest der App über ihr [`<link rel="manifest">`](/de/docs/Web/HTML/Reference/Attributes/rel/manifest)-Element.

```js
installBtn.addEventListener("click", () => {
  navigator.install();
});
```

### Andere Dokumente installieren

Ein App-Katalog eines Drittanbieters kann die Installation beliebiger Apps mit einem Klick ermöglichen, indem er deren Manifeste über die `manifest`-Eigenschaften in Aufrufen der Funktion `install()` angibt:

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
