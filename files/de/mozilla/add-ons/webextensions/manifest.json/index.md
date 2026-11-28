---
title: manifest.json
slug: Mozilla/Add-ons/WebExtensions/manifest.json
l10n:
  sourceCommit: a7a29a52744438c207ab630908ce027b5d3c5de0
---

> [!NOTE]
> Dieser Artikel beschreibt die manifest.json für Web-Erweiterungen. Wenn Sie Informationen zur manifest.json in PWAs suchen, lesen Sie den Artikel zum [Web App Manifest](/de/docs/Web/Progressive_web_apps/Manifest).

Die Datei `manifest.json` ist die einzige Datei, die jede Erweiterung enthalten muss, die WebExtension-APIs verwendet.

Mit `manifest.json` legen Sie grundlegende Metadaten Ihrer Erweiterung fest, beispielsweise Name und Version. Außerdem können Sie Aspekte ihrer Funktionalität angeben, etwa background scripts, content scripts und browser actions.

Die Datei ist im {{Glossary("JSON", "JSON")}}-Format gehalten, mit einer Ausnahme: Sie darf Kommentare im `//`-Stil enthalten.

## Liste der manifest.json-Schlüssel

Dies sind die Schlüssel von `manifest.json`. Sofern nicht anders angegeben, sind sie ab Manifest V2 verfügbar:

- [action](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/action) (ab Manifest V3)
- [author](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/author)
- [background](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/background)
- [browser_action](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/browser_action) (nur Manifest V2)
- [browser_specific_settings](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/browser_specific_settings)
- [chrome_settings_overrides](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/chrome_settings_overrides)
- [chrome_url_overrides](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/chrome_url_overrides)
- [commands](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/commands)
- [content_scripts](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_scripts)
- [content_security_policy](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_security_policy)
- [dark_theme](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/dark_theme)
- [declarative_net_request](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/declarative_net_request)
- [default_locale](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/default_locale)
- [description](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/description)
- [developer](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/developer)
- [devtools_page](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/devtools_page)
- [dictionaries](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/dictionaries)
- [externally_connectable](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/externally_connectable) (in Firefox nicht unterstützt)
- [homepage_url](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/homepage_url)
- [host_permissions](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/host_permissions) (ab Manifest V3)
- [icons](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/icons)
- [incognito](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/incognito)
- [message_serialization](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/message_serialization) (in Firefox nicht unterstützt)
- [manifest_version](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/manifest_version)
- [name](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/name)
- [omnibox](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/omnibox)
- [optional_host_permissions](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/optional_host_permissions) (ab Manifest V3)
- [optional_permissions](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/optional_permissions)
- [options_page](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/options_page)
- [options_ui](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/options_ui)
- [page_action](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/page_action) (in Chrome nur Manifest V2)
- [permissions](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions)
- [protocol_handlers](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/protocol_handlers) (nur Firefox)
- [sandbox](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/sandbox)
- [short_name](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/short_name)
- [sidebar_action](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/sidebar_action)
- [storage](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/storage) (in Firefox nicht unterstützt)
- [theme](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/theme)
- [theme_experiment](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/theme_experiment) (nur Firefox) (experimentell)
- [user_scripts](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/user_scripts) (nur Manifest V2)
- [version](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/version)
- [version_name](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/version_name)
- [web_accessible_resources](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/web_accessible_resources)

### Hinweise zu manifest.json-Schlüsseln

- `"manifest_version"`, `"version"` und `"name"` sind die einzigen Pflichtschlüssel.
- `"default_locale"` muss vorhanden sein, wenn das Verzeichnis `_locales` vorhanden ist. Andernfalls darf der Schlüssel nicht vorhanden sein.
- `"browser_specific_settings"` wird in Google Chrome nicht unterstützt.

### Zur Laufzeit auf manifest.json-Schlüssel zugreifen

Sie können im JavaScript Ihrer Erweiterung mit der Funktion {{WebExtAPIRef("runtime.getManifest()")}} auf deren Manifest zugreifen:

```js
browser.runtime.getManifest().version;
```

## Beispiel

Der folgende Block zeigt die grundlegende Syntax einiger häufig verwendeter Manifest-Schlüssel.

> [!NOTE]
> Dieses Beispiel ist nicht zum direkten Kopieren und Einfügen gedacht. Welche Schlüssel Sie benötigen, hängt von der Erweiterung ab, die Sie entwickeln.

Vollständige Beispielerweiterungen finden Sie unter [Beispielerweiterungen](/de/docs/Mozilla/Add-ons/WebExtensions/Examples).

```json
{
  "browser_specific_settings": {
    "gecko": {
      "id": "@addon-example",
      "strict_min_version": "42.0"
    }
  },

  "background": {
    "scripts": ["jquery.js", "my-background.js"]
  },

  "browser_action": {
    "default_icon": {
      "19": "button/geo-19.png",
      "38": "button/geo-38.png"
    },
    "default_title": "Whereami?",
    "default_popup": "popup/geo.html"
  },

  "commands": {
    "toggle-feature": {
      "suggested_key": {
        "default": "Ctrl+Shift+Y",
        "linux": "Ctrl+Shift+U"
      },
      "description": "Send a 'toggle-feature' event"
    }
  },

  "content_security_policy": "script-src 'self' https://example.com; object-src 'self'",

  "content_scripts": [
    {
      "exclude_matches": ["*://developer.mozilla.org/*"],
      "matches": ["*://*.mozilla.org/*"],
      "js": ["borderify.js"]
    }
  ],

  "default_locale": "en",

  "description": "…",

  "icons": {
    "48": "icon.png",
    "96": "icon@2x.png"
  },

  "manifest_version": 2,

  "name": "…",

  "page_action": {
    "default_icon": {
      "19": "button/geo-19.png",
      "38": "button/geo-38.png"
    },
    "default_title": "Whereami?",
    "default_popup": "popup/geo.html"
  },

  "permissions": ["webNavigation"],

  "version": "0.1",

  "user_scripts": {
    "api_script": "apiscript.js"
  },

  "web_accessible_resources": ["images/my-image.png"]
}
```

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- JavaScript-API {{WebExtAPIRef("permissions")}}
