---
title: Intl.Locale.prototype.region
short-title: region
slug: Web/JavaScript/Reference/Global_Objects/Intl/Locale/region
l10n:
  sourceCommit: cd2ae2c77d77edf7ff31c9b331ad45a428c59043
---

Die **`region`**-Zugriffseigenschaft von {{jsxref("Intl.Locale")}}-Instanzen gibt die mit diesem Locale verknüpfte Weltregion zurück (in der Regel ein Land).

## Beschreibung

Die Region ist eines der grundlegenden Attribute eines Locale. Sie ermöglicht es, Unterschiede innerhalb derselben Sprache zu berücksichtigen, etwa zwischen verschiedenen Ländern. Englisch wird beispielsweise sowohl im Vereinigten Königreich als auch in den Vereinigten Staaten gesprochen, doch Rechtschreibung und andere Sprachkonventionen unterscheiden sich zwischen den beiden Ländern. Wenn die Region eines Locale bekannt ist, können JavaScript-Entwickler sicherstellen, dass Inhalte ihrer Websites und Anwendungen in verschiedenen Teilen der Welt korrekt angezeigt werden.

Der Wert der Eigenschaft `region` wird bei der Erstellung festgelegt: entweder durch den Teil des Locale-Bezeichners nach `script` oder durch die Option `region` des Konstruktors {{jsxref("Intl/Locale/Locale", "Intl.Locale()")}}. Sind beide vorhanden, hat die Option Vorrang. Ist keines von beiden vorhanden, hat die Eigenschaft den Wert `undefined` (abgesehen von bestimmten Kanonisierungen).

Der Set-Accessor von `region` ist `undefined`. Sie können diese Eigenschaft nicht direkt ändern.

## Beispiele

Wie andere Locale-Subtags kann die Region dem {{jsxref("Intl.Locale")}}-Objekt über den Locale-String oder über ein Konfigurationsobjekt als Argument des Konstruktors hinzugefügt werden.

### Eine Region über den Locale-String hinzufügen

Falls vorhanden, ist die Region der dritte Teil eines gültigen Unicode-Sprachbezeichners (wenn `script` vorhanden ist, andernfalls der zweite Teil). Sie kann dem ursprünglichen Locale-Bezeichner hinzugefügt werden, der an den Konstruktor {{jsxref("Intl/Locale/Locale", "Intl.Locale()")}} übergeben wird. Beachten Sie, dass die Region kein erforderlicher Bestandteil eines Locale-Bezeichners ist.

```js
const locale = new Intl.Locale("en-Latn-US");
console.log(locale.region); // "US"
```

### Eine Region über das Konfigurationsobjekt hinzufügen

Der Konstruktor {{jsxref("Intl/Locale/Locale", "Intl.Locale()")}} akzeptiert optional ein Konfigurationsobjekt als Argument. Setzen Sie dessen Eigenschaft `region` auf die gewünschte Region und übergeben Sie das Objekt anschließend an den Konstruktor.

```js
const locale = new Intl.Locale("fr-Latn", { region: "FR" });
console.log(locale.region); // "FR"
```

### Kanonisierung, die eine Region ergänzt

Das Sprach-Tag `swc` für Kongo-Swahili wird zu `sw-CD` kanonisiert.

```js
const locale = new Intl.Locale("swc");
console.log(locale.region); // "CD"
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{jsxref("Intl.Locale")}}
- [Unicode-Regionstabelle](https://www.unicode.org/cldr/charts/47/supplemental/territory_containment_un_m_49.html)
