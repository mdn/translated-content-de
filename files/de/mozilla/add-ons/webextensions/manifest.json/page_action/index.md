---
title: page_action
slug: Mozilla/Add-ons/WebExtensions/manifest.json/page_action
l10n:
  sourceCommit: e21e38d7e664b58b5ff6f050dc4f43e247d98d11
---

<table class="fullwidth-table standard-table">
  <tbody>
    <tr>
      <th scope="row">Typ</th>
      <td><code>Object</code></td>
    </tr>
    <tr>
      <th scope="row">Erforderlich</th>
      <td>Nein</td>
    </tr>
    <tr>
      <th scope="row">Manifest-Version</th>
      <td>2 oder höher</td>
    </tr>
    <tr>
      <th scope="row">Beispiel</th>
      <td>
        <pre class="brush: json">
"page_action": {
  "default_icon": {
    "19": "button/geo-19.png",
    "38": "button/geo-38.png"
  },
  "default_title": "Whereami?",
  "default_popup": "popup/geo.html"
}</pre
        >
      </td>
    </tr>
  </tbody>
</table>

Eine Page Action ist ein Symbol, das Ihre Erweiterung in der Adressleiste des Browsers hinzufügt.

Ihre Erweiterung kann optional auch ein zugehöriges Popup bereitstellen, dessen Inhalt mit HTML, CSS und JavaScript festgelegt wird.

Sie müssen diesen Schlüssel angeben, um eine Page Action in Ihre Erweiterung aufzunehmen. Wenn er angegeben ist, können Sie die Schaltfläche mit der {{WebExtAPIRef("pageAction")}}-API programmgesteuert steuern.

Wenn Sie ein Popup bereitstellen, wird es geöffnet, sobald der Benutzer auf das Symbol klickt. Ihr im Popup ausgeführtes JavaScript kann dann die Interaktion des Benutzers damit verarbeiten. Wenn Sie kein Popup bereitstellen, wird beim Klicken auf das Symbol ein Klickereignis an die [Hintergrundskripte](/de/docs/Mozilla/Add-ons/WebExtensions/Anatomy_of_a_WebExtension#background_scripts) Ihrer Erweiterung gesendet.

Page Actions ähneln Browser Actions. Sie sind jedoch bestimmten Webseiten zugeordnet und nicht dem Browser als Ganzem. Wenn eine Aktion nur auf bestimmten Seiten relevant ist, sollten Sie eine Page Action verwenden und sie nur auf diesen Seiten anzeigen. Wenn eine Aktion für alle Seiten oder für den Browser selbst relevant ist, verwenden Sie eine Browser Action.

Während Browser Actions standardmäßig angezeigt werden, sind Page Actions standardmäßig ausgeblendet. Sie können eine Page Action für einen bestimmten Tab anzeigen, indem Sie {{WebExtAPIRef("pageAction.show()")}} aufrufen und dabei die `id` des Tabs übergeben. Mit der Eigenschaft `show_matches` können Sie dieses Standardverhalten ebenfalls ändern.

## Syntax

Der Schlüssel `page_action` ist ein Objekt, das die folgenden optionalen Eigenschaften haben kann:

- [`browser_style`](/de/docs/Mozilla/Add-ons/WebExtensions/user_interface/Browser_styles) {{optional_inline}} {{deprecated_inline}}
  - : `Boolean`. Der Standardwert ist `false`.

    > [!WARNING]
    > Setzen Sie `browser_style` nicht auf true: Ab Firefox 118 wird dies in Manifest V3 nicht unterstützt. Siehe [Migration von `browser_style` zu Manifest V3](/de/docs/Mozilla/Add-ons/WebExtensions/user_interface/Browser_styles#manifest_v3_migration).

    In Firefox finden Sie das Stylesheet unter `chrome://browser/content/extension.css` beziehungsweise unter `chrome://browser/content/extension-mac.css` auf macOS. Die Beispielerweiterung [latest-download](https://github.com/mdn/webextensions-examples/tree/main/latest-download) verwendet `browser_style` in ihrem Popup.

- `default_icon` {{optional_inline}}
  - : `Object` oder `String`. Geben Sie damit ein Symbol für die Aktion an.

    Es wird empfohlen, hier zwei Symbole bereitzustellen (19 × 19 Pixel und 38 × 38 Pixel) und sie in einem Objekt mit den Eigenschaften `"19"` und `"38"` anzugeben, wie hier:

    ```json
    "default_icon": {
      "19": "geo-19.png",
      "38": "geo-38.png"
    }
    ```

    In diesem Fall wählt der Browser die passende Symbolgröße für die Pixeldichte des Bildschirms aus.

    Sie können hier auch einfach eine Zeichenfolge angeben:

    ```json
    "default_icon": "geo.png"
    ```

    In diesem Fall wird das Symbol auf die Größe der Symbolleiste skaliert und kann unscharf erscheinen.

    Sie können ein SVG-Symbol verwenden. Mit einer Medienabfrage für `prefers-color-scheme` können Sie das Symbol außerdem an helle und dunkle Themes anpassen. Zum Beispiel:

    ```css
    #outside {
      fill: black;
    }
    #inside {
      fill: red;
    }
    @media (prefers-color-scheme: dark) {
      #outside {
        fill: white;
      }
      #inside {
        fill: black;
      }
    }
    ```

    Weitere Informationen finden Sie im Beispiel [themed-icons](https://github.com/mdn/webextensions-examples/tree/main/themed-icons).

    > [!NOTE]
    > In dunklen Benutzeroberflächen-Themes wird auf SVG-Symbole implizit ein CSS-Filter angewendet. Dieser Filter wird in Firefox Desktop Version 152 deaktiviert ([Firefox-Bug 2016509](https://bugzil.la/2016509)). Um SVG-Symbole bei deaktiviertem CSS-Filter zu testen, erstellen Sie eine boolesche `about:config`-Einstellung namens `extensions.webextensions.pageActionIconDarkModeFilter.enabled` und setzen Sie sie auf `false`. In Firefox Desktop Nightly ist der Filter ab Version 149 standardmäßig deaktiviert.

- `default_popup` {{optional_inline}}
  - : `String`. Der Pfad zu einer HTML-Datei, die das Popup definiert. Die HTML-Datei kann CSS- und JavaScript-Dateien über `<link>`- und `<script>`-Elemente einbinden, genau wie eine normale Webseite.

    Verwenden Sie jedoch kein `<script>`-Element mit eingebettetem Code, da dies zu einem Fehler aufgrund der Content Security Policy führt. Stattdessen muss das `<script>`-Element über das Attribut `src` eine separate Skriptdatei laden.

    Anders als auf einer normalen Webseite kann JavaScript, das im Popup ausgeführt wird, auf alle [WebExtension-APIs](/de/docs/Mozilla/Add-ons/WebExtensions/API) zugreifen, sofern die Erweiterung über die entsprechenden [Berechtigungen](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions) verfügt. Dies ist eine [lokalisierbare Eigenschaft](/de/docs/Mozilla/Add-ons/WebExtensions/Internationalization#internationalizing_manifest.json).

- `default_title` {{optional_inline}}
  - : `String`. Tooltip für das Symbol, der angezeigt wird, wenn der Benutzer den Mauszeiger darüber bewegt. Dies ist eine [lokalisierbare Eigenschaft](/de/docs/Mozilla/Add-ons/WebExtensions/Internationalization#internationalizing_manifest.json).

- `hide_matches` {{optional_inline}}
  - : `Array` aus `string`-Werten. Blendet die Page Action standardmäßig für Seiten aus, deren URLs einem der angegebenen [Übereinstimmungsmuster](/de/docs/Mozilla/Add-ons/WebExtensions/Match_patterns) entsprechen, mit Ausnahme von `<all_urls>`.

    Beachten Sie, dass Page Actions standardmäßig immer ausgeblendet sind, sofern `show_matches` nicht angegeben wird. Daher ist diese Eigenschaft nur sinnvoll, wenn auch `show_matches` angegeben ist. Ihre Muster haben Vorrang vor denen in `show_matches`.

    Betrachten Sie beispielsweise diesen Wert:

    ```json
    "page_action": {
      "show_matches": ["https://*.mozilla.org/*"],
      "hide_matches": ["https://developer.mozilla.org/*"]
    }
    ```

    Damit wird die Page Action standardmäßig für alle HTTPS-URLs unter der Domain `"mozilla.org"` angezeigt, mit Ausnahme von Seiten unter `"developer.mozilla.org"`.

- `show_matches` {{optional_inline}}
  - : `Array` aus `string`-Werten. Zeigt die Page Action standardmäßig für Seiten an, deren URLs einem der angegebenen [Übereinstimmungsmuster](/de/docs/Mozilla/Add-ons/WebExtensions/Match_patterns) entsprechen. Siehe auch `hide_matches`.

- `pinned` {{optional_inline}} {{deprecated_inline}}
  - : `Boolean`. Optional. Der Standardwert ist `true`. Legt fest, ob die Page Action standardmäßig in der Adressleiste erscheinen soll, wenn der Benutzer die Erweiterung installiert. Diese Eigenschaft wird seit Firefox 89 nicht mehr unterstützt.

## Beispiel

```json
"page_action": {
  "default_icon": {
    "19": "button/geo-19.png",
    "38": "button/geo-38.png"
  }
}
```

Eine Page Action mit lediglich einem Symbol, das in zwei verschiedenen Größen angegeben ist. Die Hintergrundskripte der Erweiterung können mit Code wie dem folgenden Klickereignisse empfangen, wenn der Benutzer auf das Symbol klickt:

```js
browser.pageAction.onClicked.addListener(handleClick);
```

```json
"page_action": {
  "default_icon": {
    "19": "button/geo-19.png",
    "38": "button/geo-38.png"
  },
  "default_title": "Whereami?",
  "default_popup": "popup/geo.html"
}
```

Eine Page Action mit einem Symbol, einem Titel und einem Popup. Das Popup wird angezeigt, wenn der Benutzer auf das Symbol klickt.

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`browser_action`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/browser_action)
- [`sidebar_action`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/sidebar_action)
- [Browser-Styles](/de/docs/Mozilla/Add-ons/WebExtensions/user_interface/Browser_styles)
