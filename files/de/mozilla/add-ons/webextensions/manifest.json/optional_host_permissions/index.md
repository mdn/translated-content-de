---
title: optional_host_permissions
slug: Mozilla/Add-ons/WebExtensions/manifest.json/optional_host_permissions
l10n:
  sourceCommit: e21e38d7e664b58b5ff6f050dc4f43e247d98d11
---

<table class="fullwidth-table standard-table">
  <tbody>
    <tr>
      <th scope="row">Typ</th>
      <td><code>Array</code></td>
    </tr>
    <tr>
      <th scope="row">Erforderlich</th>
      <td>Nein</td>
    </tr>
    <tr>
      <th scope="row">Manifest-Version</th>
      <td>3 oder höher</td>
    </tr>
    <tr>
      <th scope="row">Beispiel</th>
      <td>
        <pre class="brush: json">
"optional_host_permissions": [
  "*://developer.mozilla.org/*",
  "*://*.example.org/*"
]</pre
        >
      </td>
    </tr>
  </tbody>
</table>

Verwenden Sie den Schlüssel `optional_host_permissions`, um zur Laufzeit Berechtigungen für den Zugriff anzufordern, die der Benutzer nach der Installation Ihrer Erweiterung erteilt. Diese Berechtigungen gelten für APIs Ihrer Erweiterung, die Host-Daten lesen oder ändern, etwa {{WebExtAPIRef("cookies")}}, {{WebExtAPIRef("webRequest")}} und {{WebExtAPIRef("tabs")}}. Der Wert dieses Schlüssels ist ein Array von [Match Patterns](/de/docs/Mozilla/Add-ons/WebExtensions/Match_patterns).

Weitere Informationen zum Definieren von Hosts finden Sie unter [`host_permissions`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/host_permissions).

Verwenden Sie die API {{webextapiref("permissions")}}, um zur Laufzeit eine optionale Host-Berechtigung anzufordern. Dabei wird dem Benutzer möglicherweise ein Dialog angezeigt, in dem er gefragt wird, ob er Ihrer Erweiterung die Berechtigung erteilen möchte.

> [!NOTE]
> [Benutzer können optionale Host-Berechtigungen aktivieren oder deaktivieren](https://support.mozilla.org/en-US/kb/manage-optional-permissions-extensions), und zwar auf der Registerkarte **Berechtigungen** der Erweiterung im Firefox-Add-ons-Manager. Erweiterungen, die optionale Host-Berechtigungen verwenden, können mit {{webextapiref("permissions.getAll()")}} prüfen, welche Berechtigungen der Benutzer erteilt hat, und mit {{webextapiref("permissions.onAdded")}} und {{webextapiref("permissions.onRemoved")}} erkennen, wann ein Benutzer Berechtigungen erteilt oder widerruft.

## Beispiel

```json
 "optional_host_permissions": ["*://developer.mozilla.org/*"]
```

Ermöglicht Ihrer Erweiterung, zur Laufzeit privilegierten Zugriff auf Seiten unter `developer.mozilla.org` anzufordern.

## Browser-Kompatibilität

{{Compat}}
