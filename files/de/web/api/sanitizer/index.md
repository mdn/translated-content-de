---
title: Sanitizer
slug: Web/API/Sanitizer
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("HTML Sanitizer API")}}

Die **`Sanitizer`**-Schnittstelle der [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) definiert ein Konfigurationsobjekt. Dieses legt fest, welche Elemente, Attribute, Kommentare und Verarbeitungsanweisungen zulässig sind oder entfernt werden sollen, wenn HTML-Zeichenfolgen in ein [`Element`](/de/docs/Web/API/Element) oder eine [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) eingefügt werden oder wenn eine HTML-Zeichenfolge als [`Document`](/de/docs/Web/API/Document) geparst wird.

## Konstruktoren

- [`Sanitizer()`](/de/docs/Web/API/Sanitizer/Sanitizer)
  - : Erstellt ein `Sanitizer`-Objekt und gibt es zurück. Optional kann mit einer [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) ein benutzerdefiniertes Bereinigungsverhalten festgelegt werden.

## Instanzmethoden

- [`Sanitizer.allowElement()`](/de/docs/Web/API/Sanitizer/allowElement)
  - : Legt fest, dass ein Element vom Sanitizer zugelassen wird, optional mit einem Array zulässiger oder unzulässiger Attribute.
- [`Sanitizer.allowProcessingInstruction()`](/de/docs/Web/API/Sanitizer/allowProcessingInstruction) {{experimental_inline}}
  - : Legt fest, dass eine Verarbeitungsanweisung vom Sanitizer zugelassen wird.
- [`Sanitizer.get()`](/de/docs/Web/API/Sanitizer/get)
  - : Gibt die aktuelle `Sanitizer`-Konfiguration als Instanz des Dictionaries [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) zurück.
- [`Sanitizer.removeElement()`](/de/docs/Web/API/Sanitizer/removeElement)
  - : Legt fest, dass ein Element vom Sanitizer entfernt wird.
- [`Sanitizer.removeProcessingInstruction()`](/de/docs/Web/API/Sanitizer/removeProcessingInstruction) {{experimental_inline}}
  - : Entfernt eine Verarbeitungsanweisung, sodass sie vom Sanitizer nicht mehr zugelassen wird.
- [`Sanitizer.removeUnsafe()`](/de/docs/Web/API/Sanitizer/removeUnsafe)
  - : Aktualisiert die Sanitizer-Konfiguration so, dass XSS-unsicheres HTML entfernt wird.
- [`Sanitizer.replaceElementWithChildren()`](/de/docs/Web/API/Sanitizer/replaceElementWithChildren)
  - : Legt fest, dass ein Element durch seine untergeordneten HTML-Elemente ersetzt wird.
- [`Sanitizer.allowAttribute()`](/de/docs/Web/API/Sanitizer/allowAttribute)
  - : Legt fest, dass ein Attribut für jedes Element zulässig ist.
- [`Sanitizer.removeAttribute()`](/de/docs/Web/API/Sanitizer/removeAttribute)
  - : Legt fest, dass ein Attribut von jedem Element entfernt wird.
- [`Sanitizer.setComments()`](/de/docs/Web/API/Sanitizer/setComments)
  - : Legt fest, ob Kommentare vom Sanitizer zugelassen oder entfernt werden.
- [`Sanitizer.setDataAttributes()`](/de/docs/Web/API/Sanitizer/setDataAttributes)
  - : Legt fest, ob Datenattribute von Elementen vom Sanitizer zugelassen oder entfernt werden.

## Beschreibung

Ein `Sanitizer` ist ein wiederverwendbares Konfigurationsobjekt. Es legt fest, welche Elemente, Attribute, Kommentare und Verarbeitungsanweisungen zulässig sind oder entfernt werden sollen, wenn HTML-Zeichenfolgen in ein [`Element`](/de/docs/Web/API/Element) oder eine [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) eingefügt werden oder wenn eine HTML-Zeichenfolge als [`Document`](/de/docs/Web/API/Document) geparst wird.

Er kann mit den von der HTML Sanitizer API definierten [Bereinigungsmethoden](/de/docs/Web/API/HTML_Sanitizer_API#sanitization_methods) verwendet werden.

Eine `Sanitizer`-Instanz kann aus einer [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) erstellt werden und fungiert im Wesentlichen als Wrapper für dieses Objekt. `Sanitizer` und `SanitizerConfig` können mit denselben Methoden verwendet werden. Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist es voraussichtlich effizienter, einen `Sanitizer` zu verwenden und ihn bei Bedarf zu ändern.
Wird dem Konstruktor keine `SanitizerConfig` übergeben, wird der Sanitizer mit der [Standardkonfiguration für Sanitizer](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration) erstellt. Diese entfernt XSS-unsichere Elemente und Attribute sowie weitere Elemente und Attribute, die möglicherweise für andere Angriffe wie Clickjacking und Spoofing verwendet werden können.

Beachten Sie, dass jeder `Sanitizer` durch einen Aufruf von [`Sanitizer.removeUnsafe()`](/de/docs/Web/API/Sanitizer/removeUnsafe) XSS-sicher gemacht werden kann. Andere potenziell gefährliche Elemente und Attribute, die von der Standardkonfiguration entfernt werden, können jedoch weiterhin vorhanden sein.

### `Sanitizer` mit den Bereinigungsmethoden verwenden

Die Standardkonfiguration von `Sanitizer` wird automatisch verwendet, wenn an [`Element.setHTML`](/de/docs/Web/API/Element/setHTML) oder die anderen sicheren Bereinigungsmethoden kein `Sanitizer` übergeben wird.
Dies ist eine sinnvolle Standardeinstellung, da sie die Angriffsfläche begrenzt und zugleich die meisten Anwendungsfälle ermöglicht.

Wenn diesen Methoden ein benutzerdefinierter Sanitizer übergeben wird, werden auch alle XSS-unsicheren Elemente und Attribute entfernt, die dieser Sanitizer zulässt.
Beachten Sie, dass dabei zwar dieselben Elemente wie bei [`Sanitizer.removeUnsafe()`](/de/docs/Web/API/Sanitizer/removeUnsafe) entfernt werden, der übergebene `Sanitizer` durch den Vorgang aber nicht verändert wird: Bei Verwendung mit einer unsicheren Methode wäre er weiterhin „unsicher“.

Die unsicheren Bereinigungsmethoden führen standardmäßig keine Bereinigung durch.
Wie bereits erwähnt, können Sie jedoch [`Sanitizer.removeUnsafe()`](/de/docs/Web/API/Sanitizer/removeUnsafe) aufrufen, um XSS-unsichere Elemente zu entfernen. Wenn Sie die Standardkonfiguration verwenden möchten, sollten Sie die sicheren Methoden nutzen.

## Beispiele

Weitere Beispiele finden Sie unter [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) und auf den Seiten der einzelnen Methoden.
Im Folgenden zeigen wir einige Beispiele dafür, wie Sie verschiedene Sanitizer-Konfigurationen erstellen können.

### Einen Standard-Sanitizer erstellen

Der Standard-Sanitizer wird wie unten gezeigt erstellt.

```js
const sanitizer = new Sanitizer();
```

Die XSS-sicheren [Bereinigungsmethoden](/de/docs/Web/API/HTML_Sanitizer_API#sanitization_methods) erstellen denselben Sanitizer automatisch, wenn keine Optionen übergeben werden.

### Einen leeren Sanitizer erstellen

Um einen leeren Sanitizer zu erstellen, übergeben Sie dem Konstruktor ein leeres Objekt.
Die resultierende Sanitizer-Konfiguration ist eine [Entfernungskonfiguration](/de/docs/Web/API/HTML_Sanitizer_API#remove_configurations) mit leeren Arrays.

```js
const sanitizer = new Sanitizer({});
console.log(sanitizer.get());
/*
{
  "comments": true,
  "removeAttributes": [],
  "removeElements": []
}
*/
```

### Einen Sanitizer mit Zulassungsliste erstellen

Dieses Beispiel zeigt, wie Sie einen Sanitizer erstellen können, der nur eine Teilmenge der Attribute und Elemente zulässt.

Der Code verwendet zunächst den Konstruktor [`Sanitizer()`](/de/docs/Web/API/Sanitizer/Sanitizer), um einen `Sanitizer` zu erstellen. Dabei wird eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) angegeben, die die Elemente `<div>`, `<p>` und `<script>` zulässt.

Anschließend lässt das Beispiel mit `allowElement()` zusätzlich `<span>`-Elemente und mit `allowAttribute()` das Attribut `id` für jedes Element zu. Mit der Methode `replaceElementWithChildren()` wird festgelegt, dass `<b>`-Elemente durch ihren Inhalt ersetzt werden sollen. Auch dies ist eine Form der Zulassung, da ausdrücklich festgelegt wird, welche Bestandteile erhalten bleiben.
Zuletzt legen wir fest, dass Kommentare erhalten bleiben sollen.

```js
const sanitizer = new Sanitizer({ elements: ["div", "p", "script"] });
sanitizer.allowElement("span");
sanitizer.allowAttribute("id");
sanitizer.replaceElementWithChildren("b");
sanitizer.setComments(true);
sanitizer.allowProcessingInstruction("marker");
```

### Einen Sanitizer mit Entfernungsliste erstellen

Dieses Beispiel zeigt, wie Sie einen Sanitizer erstellen können, bei dem festgelegt wird, welche Bestandteile aus der Eingabe entfernt werden sollen.

Der Code verwendet zunächst den Konstruktor [`Sanitizer()`](/de/docs/Web/API/Sanitizer/Sanitizer), um einen `Sanitizer` zu erstellen. Dabei wird eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) angegeben, die die Elemente `<span>` und `<script>` entfernt.
Anschließend fügen wir mit `removeElement()` `<h6>` zum Array der zu entfernenden Elemente hinzu und entfernen mit `removeAttribute()` `lang` aus der Attributliste. Außerdem entfernen wir Kommentare.

```js
const sanitizer = new Sanitizer({ removeElements: ["span", "script"] });
sanitizer.removeElement("h6");
sanitizer.removeAttribute("lang");
sanitizer.setComments(false);
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
