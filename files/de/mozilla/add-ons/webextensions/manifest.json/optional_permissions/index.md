---
title: optional_permissions
slug: Mozilla/Add-ons/WebExtensions/manifest.json/optional_permissions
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
      <td>2 oder höher</td>
    </tr>
    <tr>
      <th scope="row">Beispiel</th>
      <td>
        <pre class="brush: json">
"optional_permissions": [
  "webRequest"
]</pre>
      </td>
    </tr>
  </tbody>
</table>

Verwenden Sie den Schlüssel `optional_permissions`, um Berechtigungen aufzulisten, die Sie zur Laufzeit anfordern möchten, nachdem Ihre Erweiterung installiert wurde.

Der Schlüssel [`permissions`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions) listet Berechtigungen auf, die Ihre Erweiterung vor der Installation benötigt. Im Gegensatz dazu listet `optional_permissions` Berechtigungen auf, die Ihre Erweiterung bei der Installation nicht benötigt, aber nach der Installation anfordern kann. Verwenden Sie die API {{webextapiref("permissions.request()")}}, um eine Berechtigung anzufordern. Dabei wird den Nutzern ein Dialog angezeigt, in dem sie aufgefordert werden, Ihrer Erweiterung die Berechtigung zu erteilen, sofern nicht alle angeforderten Berechtigungen ohne Nachfrage erteilt werden.

Hinweise dazu, wie Sie Berechtigungsanfragen zur Laufzeit gestalten können, damit Nutzer sie mit größerer Wahrscheinlichkeit genehmigen, finden Sie unter [Berechtigungen zur Laufzeit anfordern](https://extensionworkshop.com/documentation/develop/request-the-right-permissions/#request_permissions_at_runtime).

> [!NOTE]
> Nutzer können [optionale Berechtigungen im Firefox-Add-ons-Manager verwalten](https://support.mozilla.org/en-US/kb/manage-optional-permissions-extensions). Erweiterungen, die optionale Berechtigungen verwenden, können mit {{webextapiref("permissions.getAll()")}} prüfen, welche Berechtigungen Nutzer erteilt haben, und mit {{webextapiref("permissions.onAdded")}} und {{webextapiref("permissions.onRemoved")}} erkennen, wann Nutzer Berechtigungen erteilen oder widerrufen.

Der Schlüssel kann Host-Berechtigungen und API-Berechtigungen enthalten.

## Host-Berechtigungen

Diese werden als [Übereinstimmungsmuster](/de/docs/Mozilla/Add-ons/WebExtensions/Match_patterns) angegeben, genau wie die Host-Berechtigungen, die Sie im Schlüssel [`permissions`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions#host_permissions) angeben können.

> [!NOTE]
> Wenn Sie Manifest V3 oder höher verwenden, sollten optionale Host-Berechtigungen mit dem Manifest-Schlüssel [`optional_host_permissions`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/optional_host_permissions) angegeben werden.
>
> Firefox hat `optional_host_permissions` mit Version 128 eingeführt; siehe [Bug 1766026](https://bugzil.la/1766026). Firefox erlaubt weiterhin die Verwendung von `optional_permissions` zur Angabe optionaler Hosts, aber diese Unterstützung ist [veraltet](https://bugzil.la/1897580). Daher wird die Verwendung von `optional_host_permissions` empfohlen.
>
> In Chrome (Manifest V3) können Sie optionale Hosts nicht in `optional_permissions` angeben und müssen `optional_host_permissions` verwenden.

## API-Berechtigungen

Die optionalen API-Berechtigungen sind:

- [`activeTab`](/de/docs/Mozilla/Add-ons/WebExtensions/activeTab_permission)
- `background`
- `bookmarks`
- `browserSettings`
- `browsingData`
- `clipboardRead`
- `clipboardWrite`
- `contentSettings`
- `contextMenus`
- `cookies`
- `debugger`
- `declarativeNetRequest`
- `declarativeNetRequestFeedback`
- `declarativeNetRequestWithHostAccess`
- `devtools`
- `downloads`
- `downloads.open`
- `find`
- `geolocation`
- `history`
- `idle`
- `management`
- `nativeMessaging`
- `notifications`
- `pageCapture`
- `pkcs11`
- `privacy`
- `proxy`
- `publicSuffix`
- `scripting`
- `search`
- `sessions`
- `tabHide`
- `tabGroups`
- `tabs`
- `topSites`
- `userScripts` ([nur optional](#ausschließlich_optionale_berechtigungen))
- `webNavigation`
- `webRequest`
- `webRequestBlocking`
- `webRequestFilterResponse`
- `webRequestFilterResponse.serviceWorkerScript`

Informationen zur browserspezifischen Unterstützung finden Sie in der Kompatibilitätstabelle.

Diese optionalen Berechtigungen werden ohne Nachfrage erteilt:

- `activeTab`
- `cookies`
- `idle`
- `publicSuffix`
- `tabGroups`
- `webRequest`
- `webRequestBlocking`
- `webRequestFilterResponse`
- `webRequestFilterResponse.serviceWorkerScript`

### Ausschließlich optionale Berechtigungen

Optionale Berechtigungen können im Allgemeinen im Schlüssel [`permissions`](/de/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions#api_permissions) verwendet und damit bei der Installation angefordert werden. Einige Browser unterstützen jedoch Berechtigungen, die ausschließlich optional sind und nur zur Laufzeit angefordert werden können. In Firefox können Nutzer solche Berechtigungen beispielsweise über die [Optionsseite der Erweiterung](/de/docs/Mozilla/Add-ons/WebExtensions/user_interface/Options_pages) oder mithilfe von {{webextapiref("permissions.request()")}} erteilen. Ausschließlich optionale Berechtigungen müssen über die API {{webextapiref("permissions.request()")}} einzeln und ohne weitere Berechtigungen angefordert werden.

Die ausschließlich optionalen API-Berechtigungen sind:

- `userScripts` (siehe [userScripts-Berechtigung](/de/docs/Mozilla/Add-ons/WebExtensions/API/userScripts#permissions))

## Beispiele

```json
 "optional_permissions": ["*://developer.mozilla.org/*"]
```

Ermöglicht der Erweiterung ausschließlich in Manifest V2, privilegierten Zugriff auf Seiten unter developer.mozilla.org anzufordern.

```json
  "optional_permissions": ["tabs"]
```

Ermöglicht der Erweiterung, Zugriff auf die privilegierten Teile der `tabs`-API anzufordern.

```json
  "optional_permissions": ["*://developer.mozilla.org/*", "tabs"]
```

Ermöglicht der Erweiterung ausschließlich in Manifest V2, beide oben genannten Berechtigungen anzufordern.

## Browser-Kompatibilität

{{Compat}}
