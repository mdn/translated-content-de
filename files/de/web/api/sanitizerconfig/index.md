---
title: SanitizerConfig
slug: Web/API/SanitizerConfig
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("HTML Sanitizer API")}}

Das **`SanitizerConfig`**-Dictionary der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) legt fest, welche Elemente, Attribute, Kommentare und Verarbeitungsanweisungen erlaubt sind oder entfernt werden sollen, wenn HTML-Strings in ein [`Element`](/de/docs/Web/API/Element) oder eine [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) eingefügt oder wenn ein HTML-String als [`Document`](/de/docs/Web/API/Document) geparst wird.

Beachten Sie, dass normalerweise [`Sanitizer`](/de/docs/Web/API/Sanitizer)-Instanzen anstelle von `SanitizerConfig`-Objekten verwendet werden, da sie sich effizienter gemeinsam nutzen und ändern lassen.

## Instanzeigenschaften

- `elements`
  - : Ein Array, das angibt, welche Elemente bei der Bereinigung von HTML erlaubt sind. Optional können auch die erlaubten oder zu entfernenden Attribute dieser Elemente angegeben werden.

    Jedes Element kann durch seinen Namen (einen String) oder als Objekt mit den folgenden Eigenschaften angegeben werden:
    - `name`
      - : Ein String mit dem Namen des Elements.
    - `namespace` {{optional_inline}}
      - : Ein String mit dem Namespace des Elements.
        Der Standard-Namespace ist `"http://www.w3.org/1999/xhtml"`.
    - `attributes` {{optional_inline}}
      - : Ein Array, das angibt, welche Attribute bei der Bereinigung von HTML für dieses (erlaubte) Element zulässig sind.

        Jedes Attribut kann durch seinen Namen (einen String) oder als Objekt mit den folgenden Eigenschaften angegeben werden:
        - `name`
          - : Ein String mit dem Namen des Attributs.
        - `namespace` {{optional_inline}}
          - : Ein String mit dem Namespace des Attributs. Der Standardwert ist `null`.

    - `removeAttributes` {{optional_inline}}
      - : Ein Array, das angibt, welche Attribute bei der Bereinigung von HTML von diesem (erlaubten) Element entfernt werden sollen.

        Jedes Attribut kann durch seinen Namen (einen String) oder als Objekt mit den folgenden Eigenschaften angegeben werden:
        - `name`
          - : Ein String mit dem Namen des Attributs.
        - `namespace` {{optional_inline}}
          - : Ein String mit dem Namespace des Attributs. Der Standardwert ist `null`.

- `removeElements`
  - : Ein Array, das angibt, welche Elemente bei der Bereinigung von HTML entfernt werden sollen.

    Jedes Element kann durch seinen Namen (einen String) oder als Objekt mit den folgenden Eigenschaften angegeben werden:
    - `name`
      - : Ein String mit dem Namen des Elements.
    - `namespace` {{optional_inline}}
      - : Ein String mit dem Namespace des Elements.
        Der Standard-Namespace ist `"http://www.w3.org/1999/xhtml"`.

- `replaceWithChildrenElements`
  - : Ein Array, das angibt, welche Elemente bei der Bereinigung von HTML durch ihren Inhalt ersetzt werden sollen.
    Dies wird hauptsächlich verwendet, um Formatierungen aus Text zu entfernen. Beispielsweise könnten Sie damit `<b>some text</b>` in `some text` umwandeln.

    Jedes Element kann durch seinen Namen (einen String) oder als Objekt mit den folgenden Eigenschaften angegeben werden:
    - `name`
      - : Ein String mit dem Namen des Elements.
    - `namespace` {{optional_inline}}
      - : Ein String mit dem Namespace des Elements.
        Der Standard-Namespace ist `"http://www.w3.org/1999/xhtml"`.

- `attributes`
  - : Ein Array, das angibt, welche Attribute bei der Bereinigung von HTML erlaubt sind.

    Jedes Attribut kann durch seinen Namen (einen String) oder als Objekt mit den folgenden Eigenschaften angegeben werden:
    - `name`
      - : Ein String mit dem Namen des Attributs.
    - `namespace` {{optional_inline}}
      - : Ein String mit dem Namespace des Attributs. Der Standardwert ist `null`.

- `removeAttributes`
  - : Ein Array, das angibt, welche Attribute bei der Bereinigung von HTML von Elementen entfernt werden sollen.

    Jedes Attribut kann durch seinen Namen (einen String) oder als Objekt mit den folgenden Eigenschaften angegeben werden:
    - `name`
      - : Ein String mit dem Namen des Attributs.
    - `namespace` {{optional_inline}}
      - : Ein String mit dem Namespace des Attributs. Der Standardwert ist `null`.

- `processingInstructions`
  - : Ein Array, das angibt, welche {{Glossary("processing_instruction", "Verarbeitungsanweisungen")}} bei der Bereinigung von HTML erlaubt sind.

- `comments`
  - : `true`, wenn Kommentare erlaubt sind, und `false`, wenn sie entfernt werden sollen.
- `dataAttributes`
  - : `true`, wenn alle `data-*`-Attribute erlaubt sind. In diesem Fall dürfen `data-*`-Attribute nicht im `attributes`-Array aufgeführt sein.
    Bei `false` müssen alle zu erlaubenden `data-*`-Attribute im `attributes`-Array aufgeführt sein.

## Beschreibung

Eine **`SanitizerConfig`** legt fest, welche Elemente, Attribute, Kommentare und Verarbeitungsanweisungen erlaubt sind oder entfernt werden sollen, wenn HTML-Strings in ein [`Element`](/de/docs/Web/API/Element) oder eine [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) eingefügt oder wenn ein HTML-String als [`Document`](/de/docs/Web/API/Document) geparst wird.

Eine Instanz dieses Typs kann an den [`Sanitizer()`](/de/docs/Web/API/Sanitizer/Sanitizer)-Konstruktor übergeben werden, um einen [`Sanitizer`](/de/docs/Web/API/Sanitizer) zu konfigurieren. Sie wird auch von [`Sanitizer.get()`](/de/docs/Web/API/Sanitizer/get) zurückgegeben.
Sie kann außerdem beim Aufruf der [Bereinigungsmethoden](/de/docs/Web/API/HTML_Sanitizer_API#sanitization_methods) als Parameter `option.sanitizer` übergeben werden:

- [`setHTML()`](/de/docs/Web/API/Element/setHTML) oder [`setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe) für [`Element`](/de/docs/Web/API/Element).
- [`setHTML()`](/de/docs/Web/API/ShadowRoot/setHTML) oder [`setHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/setHTMLUnsafe) für [`ShadowRoot`](/de/docs/Web/API/ShadowRoot).
- Die statischen Methoden [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) oder [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static).

### Gültige Konfiguration

Die Struktur des Konfigurationsobjekts erlaubt es, widersprüchliche oder redundante Filteroptionen anzugeben, beispielsweise ein Element sowohl in einer Liste erlaubter als auch in einer Liste zu entfernender Elemente oder ein Attribut mehrfach in derselben Liste.
Um Mehrdeutigkeiten zu vermeiden, verlangen Methoden, die eine `SanitizerConfig`-Instanz entgegennehmen, ein _gültiges_ Konfigurationsobjekt. Bei einer ungültigen Konfiguration lösen sie einen {{jsxref("TypeError")}} aus.

Für eine gültige Sanitizer-Konfiguration gilt:

- Entweder das Array `elements` oder das Array `removeElements` darf definiert sein, aber nicht beide.

  > [!NOTE]
  > Wenn das Array `removeElements` definiert ist, können keine Attribute für einzelne Elemente festgelegt werden, da diese den Elementen im Array `elements` zugeordnet werden.

- Entweder das globale Array `attributes` oder das globale Array `removeAttributes` darf definiert sein, aber nicht beide.
- Das Array `replaceWithChildrenElements` darf, falls es definiert ist, keine Elemente enthalten, die auch in `elements` oder `removeElements` vorkommen.
- Kein Array darf Elemente oder Attribute mehrfach enthalten.
- Wenn das globale Array `attributes` definiert ist:
  - Ein Element darf `attributes`, `removeAttributes`, beide oder keines von beiden definieren.
  - Das `attributes`-Array eines Elements darf keine Werte enthalten, die auch im globalen `attributes`-Array vorkommen.
  - Das `removeAttributes`-Array eines Elements darf nur Werte enthalten, die auch im globalen `attributes`-Array vorkommen.
  - Wenn `dataAttributes` den Wert `true` hat, dürfen die globalen und elementspezifischen Attribut-Arrays keine `data-*`-Attribute enthalten, da diese automatisch erlaubt sind.
- Wenn das globale Array `removeAttributes` definiert ist:
  - Ein Element darf entweder `attributes` oder `removeAttributes` angeben, aber nicht beide.
  - Das `attributes`- oder `removeAttributes`-Array eines Elements darf, sofern eines davon definiert ist, keine Werte enthalten, die auch im globalen `removeAttributes`-Array vorkommen.
  - Der boolesche Wert `dataAttributes` darf nicht definiert sein.

Das leere Objekt `{}` ist eine gültige Konfiguration.

> [!NOTE]
> Die obigen Bedingungen sind aus Sicht von Webentwicklern formuliert.
> Die [in der Spezifikation definierte Gültigkeitsprüfung](https://html.spec.whatwg.org/multipage/dynamic-markup-insertion.html#dom-sanitizerconfig-valid) unterscheidet sich geringfügig, da sie nach der Kanonisierung der Konfiguration ausgeführt wird. Dabei werden beispielsweise `removeElements` ergänzt, wenn weder `elements` noch `removeElements` angegeben ist, und Standard-Namespaces hinzugefügt.

### Konfigurationen zum Erlauben und Entfernen

Eine wesentliche Folge des vorherigen Abschnitts ist, dass eine gültige Konfiguration entweder die Arrays `elements` oder `removeElements` (aber nicht beide) und entweder die Arrays `attributes` oder `removeAttributes` (aber nicht beide) angeben kann.

Eine Konfiguration mit einem `elements`- und/oder `attributes`-Array wird als [Konfiguration zum Erlauben](/de/docs/Web/API/HTML_Sanitizer_API#allow_configurations) bezeichnet. Sie definiert das Bereinigungsverhalten anhand der Werte, die in der Ausgabe enthalten sein dürfen.
Eine [Konfiguration zum Entfernen](/de/docs/Web/API/HTML_Sanitizer_API#remove_configurations) enthält `removeElements` und/oder `removeAttributes` und definiert das Verhalten anhand der Werte, die aus der Ausgabe entfernt werden.

## Beispiele

### Eine Konfiguration zum Erlauben erstellen

Dieses Beispiel zeigt, wie Sie eine Sanitizer-Konfiguration zum Erlauben erstellen können, die bestimmte Elemente und Attribute zulässt, {{htmlelement("b")}}-Elemente durch ihre Kindelemente ersetzt und Kommentare in der Ausgabe erlaubt. Außerdem müssen `data-*`-Attribute ausdrücklich im `attributes`-Array aufgeführt sein, damit sie aufgenommen werden.
Das Konfigurationsobjekt wird an den [`Sanitizer()`](/de/docs/Web/API/Sanitizer/Sanitizer)-Konstruktor übergeben.

```js
const sanitizer = new Sanitizer({
  elements: ["div", "p", "script"],
  attributes: ["id"],
  replaceWithChildrenElements: ["b"],
  processingInstructions: ["start", "end", "marker"],
  comments: true,
  dataAttributes: false,
});
```

### Eine Konfiguration zum Entfernen erstellen

Dieses Beispiel zeigt, wie Sie eine Sanitizer-Konfiguration zum Entfernen erstellen können, die sowohl Elemente als auch Attribute entfernt.

```js
const sanitizer = new Sanitizer({
  removeElements: ["span", "script"],
  removeAttributes: ["lang", "id"],
  comments: false,
});
```

### Elemente erlauben und Attribute entfernen

Dieses Beispiel zeigt, wie Sie eine „hybride“ Sanitizer-Konfiguration erstellen können, die bestimmte Elemente erlaubt und bestimmte Attribute entfernt.
Ebenso können Sie eine Konfiguration angeben, die Elemente entfernt und Attribute erlaubt.

```js
const sanitizer = new Sanitizer({
  elements: ["span", "script"],
  removeAttributes: ["lang", "id"],
});
```

Beachten Sie, dass eine Konfiguration mit Arrays sowohl zum Erlauben als auch zum Entfernen von Elementen oder mit Arrays sowohl zum Erlauben als auch zum Entfernen von Attributen keine [gültige Konfiguration](#gültige_konfiguration) ist und zu einem `TypeError` führt.

### Ungültige Konfigurationen

Dieser Abschnitt zeigt mehrere ungültige Konfigurationen.
Sie lösen einen `TypeError` aus.

Ungültig, weil sowohl `elements` als auch `removeElements` definiert sind:

```js
const sanitizer1 = new Sanitizer({
  elements: ["span", "script"],
  removeElements: ["div", "b"],
});
```

Ungültig, weil {{htmlelement("span")}} sowohl in `elements` als auch in `replaceWithChildrenElements` enthalten ist:

```js
const sanitizer2 = new Sanitizer({
  elements: ["span", "div"],
  replaceWithChildrenElements: ["span"],
});
```

Ungültig, weil das redundante Attribut `"data-test"` definiert ist, obwohl `dataAttributes` den Wert `true` hat:

```js
const sanitizer3 = new Sanitizer({
  attributes: ["lang", "id", "data-test"],
  dataAttributes: true,
});
```

Ungültig, weil sowohl `removeAttributes` als auch `dataAttributes` definiert sind:

```js
const sanitizer4 = new Sanitizer({
  removeAttributes: ["lang", "id"],
  dataAttributes: true,
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
