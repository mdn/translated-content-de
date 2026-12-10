---
title: HTML-Element `<install>`
short-title: <install>
slug: Web/HTML/Reference/Elements/install
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{SeeCompatTable}}

Das [HTML](/de/docs/Web/HTML)-Element **`<install>`** erstellt eine Schaltfläche, die den Browser beim Anklicken anweist, eine {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} zu installieren, sofern diese installierbar ist. Dabei kann es sich um die App handeln, die die Schaltfläche enthält, oder um eine App an einem anderen Speicherort desselben oder eines anderen Ursprungs.

## Attribute

Dieses Element unterstützt die [globalen Attribute](/de/docs/Web/HTML/Reference/Global_attributes).

- `manifest` {{experimental_inline}}
  - : Eine Zeichenfolge mit einer URL, die auf das [Web-App-Manifest](/de/docs/Web/Progressive_web_apps/Manifest) der zu installierenden PWA verweist. Wird das Attribut weggelassen, versucht der Browser, das aktuelle Dokument als PWA zu installieren.

- `manifestId` {{experimental_inline}}
  - : Eine Zeichenfolge mit einer URL, die die ID der zu installierenden PWA darstellt. Das Attribut kann weggelassen werden, wenn auch `manifest` weggelassen wird oder wenn `manifest` angegeben ist und das referenzierte Manifest ein [`id`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id)-Feld enthält.

    Wird `manifestId` ohne `manifest` angegeben, schlägt die Installation fehl.

Für die Werte von `manifest` und `manifestId` können Sie absolute oder relative URLs angeben. Die durch diese Werte dargestellten URLs sind jedoch immer absolut: Eine relative URL wird anhand der Basis-URL des aktuellen Dokuments aufgelöst.

## Beschreibung

Das Element `<install>` stellt ein deklaratives, vom Browser definiertes Steuerelement bereit, das den Browser anweist, eine {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} auf dem Gerät der nutzenden Person zu installieren. Es ist ein [Berechtigungselement](/de/docs/Web/HTML/Guides/Permission_elements).

Dabei wird derselbe Bestätigungsdialog für die Installation verwendet wie bei der integrierten Installationsfunktion des Browsers. Das Element bietet jedoch einige Vorteile: Entwickler können damit eine Installationserfahrung schaffen, die über unterstützende Browser hinweg einheitlicher ist, flexibler eingebunden werden kann und leichter zu finden ist.

> [!NOTE]
> Es gibt eine entsprechende DOM-Methode, [`Navigator.install()`](/de/docs/Web/API/Navigator/install), die einen programmatischen Mechanismus zum Erstellen einer solchen Installationsschaltfläche bereitstellt.

Die DOM-API-Schnittstelle des Elements, [`HTMLInstallElement`](/de/docs/Web/API/HTMLInstallElement), stellt Funktionen bereit, um den aktuellen Gültigkeitsstatus, die Manifest-URL und die Manifest-ID abzurufen. Außerdem bietet sie Ereignisse, mit denen Sie auf Änderungen des Gültigkeitsstatus reagieren und das Ergebnis des Installationsversuchs erfassen können.

Weitere Informationen zu Funktionen, die `<install>` mit anderen Berechtigungselementen gemeinsam hat – etwa zum Festlegen der Sprache der Schaltfläche, zu Fallback-Inhalten, Validierung und Blockierungsmechanismen, Einschränkungen bei der Gestaltung sowie Barrierefreiheitsfunktionen – finden Sie im [Leitfaden zu Berechtigungselementen](/de/docs/Web/HTML/Guides/Permission_elements).

### Verwendungsszenarien

Es gibt drei verschiedene Szenarien, in denen `<install>` nützlich ist:

1. **Installation vom selben Ursprung: Aktuelle Website installieren.** Wenn Sie lediglich ermöglichen möchten, dass Nutzende die gerade angezeigte Website als PWA installieren, können Sie ein `<install>`-Element ohne Attribute bereitstellen. Der Browser findet das Manifest der App über deren [`<link rel="manifest">`](/de/docs/Web/HTML/Reference/Attributes/rel/manifest)-Element.

   ```html
   <install></install>
   ```

2. **Installation vom selben Ursprung: Mehrere Apps von einer Startseite installieren.** Wenn Ihre Website mehrere PWAs in getrennten Unterverzeichnissen enthält, können Sie auf der Startseite mehrere `<install>`-Elemente mit unterschiedlichen `manifest`-Attributen bereitstellen, die auf die Manifeste der jeweiligen Apps verweisen.

   ```html
   <p>
     Install app1:
     <install manifest="https://example.com/app1/manifest.json"></install>
   </p>
   <p>
     Install app2:
     <install manifest="https://example.com/app2/manifest.json"></install>
   </p>
   <p>
     Install app3:
     <install manifest="https://example.com/app3/manifest.json"></install>
   </p>
   ```

3. **Ursprungsübergreifende Installation: App-Store eines Drittanbieters.** Ein App-Katalog eines Drittanbieters kann die Installation beliebiger Apps mit einem Klick ermöglichen, indem er auf die jeweiligen App-Manifeste verweist:

   ```html
   <p>
     Install app1:
     <install manifest="https://example1.com/app/manifest.json"></install>
   </p>
   <p>
     Install app2:
     <install manifest="https://example2.com/app/manifest.json"></install>
   </p>
   ```

### `manifestId` angeben

Für die Installation einer App ist eine Manifest-ID erforderlich, die die Identität der App darstellt. In den bisherigen Beispielen auf dieser Seite wurde angenommen, dass die App-Manifeste ein [`id`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id)-Feld enthalten. Das ist die empfohlene Vorgehensweise: Siehe [Immer ein `id` angeben](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id#always_include_an_id). Da der Browser die ID im Manifest finden kann, sind in Ihren `<install>`-Elementen keine `manifestId`-Attribute erforderlich.

Wenn Ihr Manifest kein `id`-Feld enthält, verwendet der Browser dessen [`start_url`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/start_url) als ID. Sie müssen diesen Wert jedoch zusätzlich im `manifestId`-Attribut des `<install>`-Elements angeben. Stimmt er nicht mit der ID der App überein, schlägt die Installation fehl ([`InstallResultEvent.result`](/de/docs/Web/API/InstallResultEvent/result) hat dann den Wert `invalid-data`).

Zum Beispiel:

```html
<p>
  Install app1:
  <install
    manifest="https://example1.com/app/manifest.json"
    manifestId="https://example1.com/app/index.html">
  </install>
</p>
```

### Voraussetzungen für die Installation einer PWA über `<install>`

Damit eine App über ein `<install>`-Element installiert werden kann, müssen die folgenden Voraussetzungen erfüllt sein:

- Die App muss die grundlegenden Kriterien für die [Installierbarkeit](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable#installability) einer PWA erfüllen: Sie muss ein gültiges Manifest haben und über HTTPS oder von einer `localhost`-Adresse bereitgestellt werden.
- Für die App muss eine Manifest-ID verfügbar sein, entweder über das `id`-Feld der Manifestdatei oder über das `manifestId`-Attribut des `<install>`-Elements.
- Das `<install>`-Element muss sich in einem Browsing-Kontext auf oberster Ebene befinden. Innerhalb eines {{htmlelement("iframe")}} funktioniert es nicht.

## Sicherheitsaspekte

Das `<install>`-Element ist auf [sichere Kontexte](/de/docs/Web/Security/Defenses/Secure_Contexts) (HTTPS) beschränkt.

## Beispiele

Vollständige Demos finden Sie hier:

- [Aktuelle App mit `<install>` installieren](https://mdn.github.io/pwa-examples/install-demos/install-element-app/) ([Quellcode](https://github.com/mdn/pwa-examples/tree/main/install-demos/install-element-app))
- [Mehrere Apps von einer Katalogseite mit `<install>` installieren](https://mdn.github.io/pwa-examples/install-demos/install-element-catalog/) ([Quellcode](https://github.com/mdn/pwa-examples/tree/main/install-demos/install-element-catalog))

### Aktuelles Dokument installieren

Um das aktuelle Dokument als PWA zu installieren, können Sie ein `<install>`-Element ohne Attribute einfügen. Die daraus entstehende Installationsschaltfläche funktioniert, sofern das Web-App-Manifest ein [`id`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/id)-Feld enthält. Der Browser findet das Manifest der App über deren [`<link rel="manifest">`](/de/docs/Web/HTML/Reference/Attributes/rel/manifest)-Element.

```html
<install></install>
```

### Andere Dokumente installieren

Ein App-Katalog eines Drittanbieters kann die Installation beliebiger Apps mit einem Klick ermöglichen. Dazu enthält er `<install>`-Elemente, deren `manifest`-Attribute die jeweiligen App-Manifeste angeben:

```html
<p>
  Install app1:
  <install manifest="https://example1.com/app/manifest.json"></install>
</p>
<p>
  Install app2:
  <install manifest="https://example2.com/app/manifest.json"></install>
</p>
```

## Technische Zusammenfassung

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">
        <a href="/de/docs/Web/HTML/Guides/Content_categories"
          >Inhaltskategorien</a
        >
      </th>
      <td>
        <a href="/de/docs/Web/HTML/Guides/Content_categories#flow_content"
          >Fließinhalt</a
        >,
        <a href="/de/docs/Web/HTML/Guides/Content_categories#phrasing_content"
          >Textinhalt</a
        >, interaktiver Inhalt, wahrnehmbarer Inhalt.
      </td>
    </tr>
    <tr>
      <th scope="row">Erlaubter Inhalt</th>
      <td>Beliebiger geeigneter transparenter Fallback-Inhalt.</td>
    </tr>
    <tr>
      <th scope="row">Weglassen von Tags</th>
      <td>Keines; sowohl das Start- als auch das End-Tag sind erforderlich.</td>
    </tr>
    <tr>
      <th scope="row">Erlaubte Elternelemente</th>
      <td>Jedes Element, das Textinhalt akzeptiert.</td>
    </tr>
    <tr>
      <th scope="row">Implizite ARIA-Rolle</th>
      <td>
        <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/button_role"
          ><code>button</code></a
        >
      </td>
    </tr>
    <tr>
      <th scope="row">Erlaubte ARIA-Rollen</th>
      <td>
        <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/button_role"><code>button</code></a>
      </td>
    </tr>
    <tr>
      <th scope="row">DOM-Schnittstelle</th>
      <td>[`HTMLInstallElement`](/de/docs/Web/API/HTMLInstallElement)</td>
    </tr>
  </tbody>
</table>

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`HTMLInstallElement`](/de/docs/Web/API/HTMLInstallElement)
- [`Navigator.install()`](/de/docs/Web/API/Navigator/install)
- [Installation aus Ihrer PWA heraus auslösen](/de/docs/Web/Progressive_web_apps/How_to/Trigger_install_prompt)
- [PWAs installierbar machen](/de/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)
- [Web-Apps installieren und deinstallieren](/de/docs/Web/Progressive_web_apps/Guides/Installing)
