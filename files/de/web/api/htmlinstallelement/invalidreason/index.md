---
title: "HTMLInstallElement: invalidReason-Eigenschaft"
short-title: invalidReason
slug: Web/API/HTMLInstallElement/invalidReason
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

Die schreibgeschützte Eigenschaft **`invalidReason`** der Schnittstelle [`HTMLInstallElement`](/de/docs/Web/API/HTMLInstallElement) ist ein Aufzählungswert, der angibt, warum das zugehörige {{htmlelement("install")}}-Element ungültig ist (siehe [Ungültigkeit und Blockierung](/de/docs/Web/HTML/Guides/Permission_elements#validation_and_blocking)).
Ein ungültiges Element kann seine Funktion nicht erfüllen.

Mit der Eigenschaft [`HTMLInstallElement.isValid`](/de/docs/Web/API/HTMLInstallElement/isValid) können Sie prüfen, ob das `<install>`-Element gültig ist. Änderungen an `invalidReason` oder `isValid` können Sie mit dem Ereignis [`validationstatuschange`](/de/docs/Web/API/HTMLInstallElement/validationstatuschange_event) erkennen.

## Wert

Ein Aufzählungswert, der einen [Grund für die Ungültigkeit](/de/docs/Web/HTML/Guides/Permission_elements#invalid_reasons) angibt, oder die leere Zeichenfolge (`""`), wenn das Element gültig ist.

## Beispiele

### Ungültigkeit wegen unzureichenden Kontrasts

Wenn wir das folgende `<install>`-Element in eine PWA einfügen:

```html
<install class="bad-contrast"></install>
```

Und es mit dem folgenden CSS gestalten:

```css
.bad-contrast {
  background-color: red;
  color: orange;
}
```

Dann installiert das `<install>`-Element die PWA nicht, und seine Eigenschaft `invalidReason` gibt `style_invalid` zurück. Sie könnten den Wert so protokollieren:

```js
const installElem = document.querySelector("install");
console.log(installElem.invalidReason);
```

### Ungültigkeit wegen Verwendung in einem `<iframe>`

Wenn wir das folgende `<install>`-Element in eine Seite einfügen:

```html
<install></install>
```

Und diese Seite anschließend mithilfe eines `<iframe>` in eine PWA einbetten:

```html
<iframe src="install-content.html"></iframe>
```

Dann installiert das `<install>`-Element die PWA nicht, und seine Eigenschaft `invalidReason` gibt `illegal_subframe` zurück.

### Gründe für die Ungültigkeit erkunden

In unserem [Beispiel zum Erkunden von Gründen für die Ungültigkeit](https://mdn.github.io/pwa-examples/install-demos/exploring-invalid-reasons/) ([Quellcode](https://github.com/mdn/pwa-examples/tree/main/install-demos/exploring-invalid-reasons)) sehen Sie einige der verschiedenen Gründe, aus denen ein `<install>`-Element ungültig sein kann.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`HTMLInstallElement.isValid`](/de/docs/Web/API/HTMLInstallElement/isValid)
- Ereignis [`validationstatuschange`](/de/docs/Web/API/HTMLInstallElement/validationstatuschange_event)
- Element {{htmlelement("install")}}
