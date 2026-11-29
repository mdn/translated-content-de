---
title: scripting.RegisteredContentScript
slug: Mozilla/Add-ons/WebExtensions/API/scripting/RegisteredContentScript
l10n:
  sourceCommit: e21e38d7e664b58b5ff6f050dc4f43e247d98d11
---

Dieses Objekt enthält Angaben zu einem Script, das registriert werden soll oder bereits registriert ist.

## Typ

Werte dieses Typs sind Objekte. Sie enthalten die folgenden Eigenschaften:

- `allFrames` {{optional_inline}}
  - : `boolean`. Wenn `true` angegeben ist, wird das Script in alle Frames eingefügt, auch wenn ein Frame nicht der oberste Frame im Tab ist. Jeder Frame wird unabhängig darauf geprüft, ob er die URL-Anforderungen erfüllt. Das Script wird nicht in untergeordnete Frames eingefügt, wenn deren URLs die Anforderungen nicht erfüllen. Der Standardwert ist `false`; damit wird nur der oberste Frame berücksichtigt.
- `css` {{optional_inline}}
  - : `array` von `string`. Die Liste der CSS-Dateien, die in passende Seiten eingefügt werden. Sie werden in der Reihenfolge eingefügt, in der sie in diesem Array stehen.
- `cssOrigin` {{optional_inline}}
  - : `string`. Der Stilursprung für das Einfügen: entweder `"user"`, um das CSS als Benutzer-Stylesheet hinzuzufügen, oder `"author"`, um es als Autoren-Stylesheet hinzuzufügen. Der Standardwert ist `"author"`. Bei dieser Eigenschaft wird in Firefox und Safari nicht zwischen Groß- und Kleinschreibung unterschieden.
- `excludeMatches` {{optional_inline}}
  - : `array` von `string`. Ein Array von [Match-Patterns](/de/docs/Mozilla/Add-ons/WebExtensions/Match_patterns), die Seiten definieren, in die dieses Content Script andernfalls eingefügt würde, von denen es aber ausgeschlossen ist.
- `id`
  - : `string`. Die ID des Content Scripts, die beim API-Aufruf angegeben wurde.
- `js` {{optional_inline}}
  - : `array` von `string`. Ein Array von Pfaden zu JavaScript-Dateien im Erweiterungspaket, die in passende Seiten eingefügt werden. Die Scripts werden in der Reihenfolge eingefügt, in der sie in diesem Array stehen.
- `matches` {{optional_inline}}
  - : `array` von `string`. Ein Array von [Match-Patterns](/de/docs/Mozilla/Add-ons/WebExtensions/Match_patterns), die die Seiten definieren, in die dieses Content Script eingefügt wird. Muss für {{WebExtAPIRef("scripting.registerContentScripts()")}} angegeben werden.
- `matchOriginAsFallback` {{optional_inline}}
  - : `boolean`. Gibt an, ob Code in `about:`-, `data:`- und `blob:`-Seiten eingefügt wird, wenn deren Ursprung dem Muster in `matches` entspricht, selbst wenn der Dokumentursprung undurchsichtig ist (aufgrund der Verwendung von CSP oder einer iframe-Sandbox). Die Match-Patterns in `matches` müssen einen Pfad mit Platzhalter angeben. Der Standardwert ist `false`.
- `persistAcrossSessions` {{optional_inline}}
  - : `boolean`. Gibt an, ob dieses Content Script nach Browserneustarts, Browseraktualisierungen und Neustarts der Erweiterung erhalten bleibt. Der Standardwert ist `true`.
    > [!NOTE]
    > Wenn eine Erweiterung aktualisiert wird, werden Content Scripts entfernt. Um sie wiederherzustellen, fügen Sie dem Event-Handler für {{WebExtAPIRef("runtime.onInstalled")}} der Erweiterung Code hinzu, der auf den Grund `"update"` reagiert.
- `runAt` {{optional_inline}}
  - : {{WebExtAPIRef("extensionTypes.RunAt")}}. Gibt an, wann JavaScript-Dateien in die Webseite eingefügt werden. Der Standardwert ist `document_idle`. In Firefox beeinflusst `runAt` auch den Zeitpunkt, zu dem das CSS eingefügt wird. In Chrome beeinflusst `runAt` den Zeitpunkt des Einfügens von CSS nicht.
- `world` {{optional_inline}}
  - : {{WebExtAPIRef("scripting.ExecutionWorld")}}. Die Ausführungsumgebung, in der ein Script ausgeführt wird. Der Standardwert ist `ISOLATED`.

{{WebExtExamples}}

## Browser-Kompatibilität

{{Compat}}

> [!NOTE]
> Diese API basiert auf Chromiums API [`chrome.scripting`](https://developer.chrome.com/docs/extensions/reference/api/scripting#type-RegisteredContentScript).
