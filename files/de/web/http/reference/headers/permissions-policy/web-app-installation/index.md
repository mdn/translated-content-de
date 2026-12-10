---
title: "Permissions-Policy: Direktive web-app-installation"
short-title: web-app-installation
slug: Web/HTTP/Reference/Headers/Permissions-Policy/web-app-installation
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{SeeCompatTable}}

Die Direktive `web-app-installation` des HTTP-Headers {{HTTPHeader("Permissions-Policy")}} steuert, ob das aktuelle Dokument über die Methode [`Navigator.install()`](/de/docs/Web/API/Navigator/install) eine {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} installieren darf.

Wenn eine festgelegte Richtlinie die Verwendung blockiert, schlägt die Installation fehl.

## Syntax

```http
Permissions-Policy: web-app-installation=<allowlist>;
```

- `<allowlist>`
  - : Eine Liste von Origins, denen die Verwendung der Funktion gestattet ist. Weitere Informationen finden Sie unter [`Permissions-Policy` > Syntax](/de/docs/Web/HTTP/Reference/Headers/Permissions-Policy#syntax).

## Standardrichtlinie

Die Standard-Allowlist für `web-app-installation` ist `self`. Der Browsing-Kontext der obersten Ebene darf standardmäßig auf die Methode `Navigator.install()` zugreifen.

> [!NOTE]
> Code innerhalb von {{htmlelement("iframe")}}-Elementen darf `Navigator.install()` nicht verwenden. Daher lässt sich mit dieser Direktive lediglich die Verwendung von `install()` im eigenen Dokument blockieren, indem der Wert auf `()` gesetzt wird.

## Beispiele

### Installation von Web-Apps blockieren

Um zu verhindern, dass das Dokument der obersten Ebene PWAs mit der Methode `Navigator.install()` installiert, legen Sie im Header `Permissions-Policy` eine leere Allowlist fest:

```http
Permissions-Policy: web-app-installation=();
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Navigator.install()`](/de/docs/Web/API/Navigator/install)
- {{HTTPHeader("Permissions-Policy")}}-Header
- [Permissions Policy](/de/docs/Web/HTTP/Guides/Permissions_Policy)
