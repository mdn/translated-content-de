---
title: "HTMLInstallElement: manifestId-Eigenschaft"
short-title: manifestId
slug: Web/API/HTMLInstallElement/manifestId
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

Die **`manifestId`**-Eigenschaft der [`HTMLInstallElement`](/de/docs/Web/API/HTMLInstallElement)-Schnittstelle liest und setzt die ID der zu installierenden {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}}.

Sie spiegelt den Wert des [`manifestId`](/de/docs/Web/HTML/Reference/Elements/install#manifestId)-Attributs des `<install>`-Elements wider.

## Wert

Ein String, der die ID der zu installierenden PWA angibt.

Wenn das `manifestId`-Attribut für das Element gesetzt ist, enthält diese Eigenschaft einen String, der die URL des Web-App-Manifests angibt. Der Eigenschaftswert ist immer eine absolute URL: Wenn der Attributwert als relative URL angegeben wird, wird er relativ zur Basis-URL des aktuellen Dokuments aufgelöst.

Wenn das `manifestId`-Attribut für dieses Element nicht gesetzt ist, lautet der Wert `null`.

## Beispiele

### Grundlegende Verwendung

Betrachten Sie das folgende `<install>`-Element:

```html
<install manifest="manifest.json" manifestId="https://example.com/index.html">
  Install this app
</install>
```

Sie können `manifest` und `manifestId` wie folgt protokollieren (die in den Kommentaren gezeigten Ausgaben setzen voraus, dass die Basis-URL der Website `https://example.com` ist):

```js
const installElem = document.querySelector("install");
console.log(installElem.manifest);
// https://example.com/manifest.json
console.log(installElem.manifestId);
// https://example.com/index.html
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`manifest`](/de/docs/Web/API/HTMLInstallElement/manifest)-Eigenschaft
- {{htmlelement("install")}}-Element
  - [`manifestId`](/de/docs/Web/HTML/Reference/Elements/install#manifestid)-Attribut
