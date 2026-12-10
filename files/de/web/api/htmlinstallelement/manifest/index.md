---
title: "HTMLInstallElement: manifest-Eigenschaft"
short-title: manifest
slug: Web/API/HTMLInstallElement/manifest
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

Die **`manifest`**-Eigenschaft der [`HTMLInstallElement`](/de/docs/Web/API/HTMLInstallElement)-Schnittstelle gibt eine URL zurück, die auf das [Web-App-Manifest](/de/docs/Web/Progressive_web_apps/Manifest) der zu installierenden {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} verweist, und ermöglicht es, diese URL festzulegen.

Sie spiegelt den Wert des [`manifest`](/de/docs/Web/HTML/Reference/Elements/install#manifest)-Attributs des `<install>`-Elements wider.

## Wert

Ein String, der die URL des Web-App-Manifests darstellt.

Wenn das `manifest`-Attribut für das Element gesetzt ist, enthält diese Eigenschaft die URL des Web-App-Manifests als String. Der Wert der Eigenschaft ist immer eine absolute URL: Wenn der Attributwert als relative URL angegeben ist, wird er relativ zur Basis-URL des aktuellen Dokuments aufgelöst.

Wenn das `manifest`-Attribut für dieses Element nicht gesetzt ist, lautet der Wert `null`.

## Beispiele

### Grundlegende Verwendung

Betrachten Sie das folgende `<install>`-Element:

```html
<install manifest="manifest.json" manifestId="https://example.com/index.html">
  Install this app
</install>
```

Sie können `manifest` und `manifestId` wie folgt in der Konsole ausgeben (die in Kommentaren gezeigten Ausgaben setzen voraus, dass die Basis-URL der Website `https://example.com` ist):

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

- [`manifestId`](/de/docs/Web/API/HTMLInstallElement/manifestId)-Eigenschaft
- {{htmlelement("install")}}-Element
  - [`manifest`](/de/docs/Web/HTML/Reference/Elements/install#manifest)-Attribut
