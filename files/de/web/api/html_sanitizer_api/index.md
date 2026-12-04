---
title: HTML Sanitizer API
slug: Web/API/HTML_Sanitizer_API
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{DefaultAPISidebar("HTML Sanitizer API")}}

Die **HTML Sanitizer API** ermöglicht es Entwicklern, HTML-Zeichenfolgen zu verarbeiten und unerwünschte Elemente, Attribute, Kommentare und Verarbeitungsanweisungen herauszufiltern, bevor die Inhalte in das DOM oder ein Shadow-DOM eingefügt werden.

## Konzepte und Verwendung

Webanwendungen müssen häufig auf Clientseite mit nicht vertrauenswürdigem HTML arbeiten, beispielsweise im Rahmen einer clientseitigen Template-Lösung, beim Darstellen nutzergenerierter Inhalte oder beim Einbinden von Daten in einen Frame von einer anderen Website.

Das Einfügen von nicht vertrauenswürdigem HTML kann eine Website für verschiedene [Arten von Angriffen](/de/docs/Web/Security/Attacks) anfällig machen.
Insbesondere funktionieren [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS), indem nicht vertrauenswürdiges HTML in das DOM eingefügt wird, das anschließend JavaScript im Kontext der aktuellen Origin ausführt. Dadurch kann bösartiger Code so ausgeführt werden, als stamme er von der Origin der Website.
Diese Angriffe lassen sich abmildern, indem unsichere HTML-Elemente und -Attribute entfernt werden, bevor sie in das DOM eingefügt werden.

Die HTML Sanitizer API bietet mehrere Methoden, um unerwünschte HTML-Elemente oder -Attribute aus einer HTML-Eingabe zu entfernen, bevor diese in das DOM eingefügt wird.
Es gibt XSS-sichere Varianten (beispielsweise [`Element.setHTML()`](/de/docs/Web/API/Element/setHTML)), die alle unsicheren Elemente und Attribute entfernen, sowie potenziell unsichere Varianten (beispielsweise [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe)), die Entwicklern die vollständige Kontrolle darüber geben, welche HTML-Elemente oder -Attribute zugelassen werden.

### Bereinigungsmethoden

Die HTML Sanitizer API bietet XSS-sichere und XSS-unsichere Methoden, um HTML-Zeichenfolgen in ein [`Element`](/de/docs/Web/API/Element), ein [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) oder [`CharacterData`](/de/docs/Web/API/CharacterData) einzufügen und um HTML in ein [`Document`](/de/docs/Web/API/Document) zu parsen.

Alle Methoden nehmen das einzufügende HTML und optional einen [`Sanitizer`](/de/docs/Web/API/Sanitizer) oder eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) als Argumente entgegen. Das Sanitizer-Objekt legt fest, welche HTML-Elemente, Attribute, Kommentare und Verarbeitungsanweisungen vor dem Einfügen aus der Eingabe herausgefiltert werden.

Die Methoden verwenden kontextabhängiges HTML-Parsing. Dabei können Elemente je nach Parsing-Kontext verworfen oder anders angeordnet werden (beispielsweise ein {{htmlelement("col")}}-Element außerhalb eines {{htmlelement("table")}}-Elements).

Auch nachdem eine HTML-Eingabe mit diesen Methoden bereinigt wurde, ist es nicht sicher, das HTML zu serialisieren und mit Methoden wie `innerHTML` erneut zu parsen. Weitere Informationen finden Sie im Abschnitt [Erneutes Parsen und mutiertes XSS (mXSS)](#re-parsing_and_mutated_xss_mxss) weiter unten in diesem Dokument.

#### Sichere Methoden

Die HTML Sanitizer API definiert die folgenden _sicheren Methoden_:

- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static)
- [`Element.setHTML()`](/de/docs/Web/API/Element/setHTML) und [`ShadowRoot.setHTML()`](/de/docs/Web/API/ShadowRoot/setHTML)
- [`Element.appendHTML()`](/de/docs/Web/API/Element/appendHTML) und [`ShadowRoot.appendHTML()`](/de/docs/Web/API/ShadowRoot/appendHTML)
- [`Element.prependHTML()`](/de/docs/Web/API/Element/prependHTML) und [`ShadowRoot.prependHTML()`](/de/docs/Web/API/ShadowRoot/prependHTML)
- [`Element.afterHTML()`](/de/docs/Web/API/Element/afterHTML) und [`CharacterData.afterHTML()`](/de/docs/Web/API/CharacterData/afterHTML)
- [`Element.beforeHTML()`](/de/docs/Web/API/Element/beforeHTML) und [`CharacterData.beforeHTML()`](/de/docs/Web/API/CharacterData/beforeHTML)
- [`Element.replaceWithHTML()`](/de/docs/Web/API/Element/replaceWithHTML) und [`CharacterData.replaceWithHTML()`](/de/docs/Web/API/CharacterData/replaceWithHTML)

Die sicheren Methoden entfernen XSS-unsichere Elemente und Attribute immer, indem sie die [XSS-sichere Basiskonfiguration](#xss-sichere_basiskonfiguration) anwenden.

Wenn kein Sanitizer als Parameter übergeben wird, verwenden sie die [Standardkonfiguration des Sanitizers](#standardkonfiguration_des_sanitizers). Diese entfernt zusätzlich zur XSS-sicheren Basiskonfiguration weitere Elemente und Attribute, die bei einer Eingabe durch Nutzer für andere Arten von Angriffen verwendet werden könnten.

Wenn ein Sanitizer übergeben wird, wird er zusätzlich zur XSS-sicheren Basiskonfiguration angewendet. Die XSS-sichere Basiskonfiguration kann bei den sicheren Methoden nicht entfernt werden.

Zum Einfügen nicht vertrauenswürdiger HTML-Inhalte sollten die sicheren Methoden anstelle von [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML), [`Element.outerHTML`](/de/docs/Web/API/Element/outerHTML) oder [`ShadowRoot.innerHTML`](/de/docs/Web/API/ShadowRoot/innerHTML) verwendet werden. Beispielsweise können Sie [`Element.setHTML()`](/de/docs/Web/API/Element/setHTML) mit dem Standard-Sanitizer in den meisten Fällen als direkten Ersatz für [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) verwenden.

Dieselben Methoden können auch zum Einfügen vertrauenswürdiger HTML-Zeichenfolgen verwendet werden, die keine XSS-unsicheren Elemente enthalten müssen.

Da diese Methoden XSS-unsichere Elemente und Attribute aus Eingabezeichenfolgen entfernen, werden sie nicht mithilfe der [Trusted Types API](/de/docs/Web/API/Trusted_Types_API) abgesichert oder validiert.

#### Unsichere Methoden

Die HTML Sanitizer API definiert die folgenden _unsicheren Methoden_:

- [`Document.parseHTMLUnsafe()`](/de/docs/Web/API/Document/parseHTMLUnsafe_static)
- [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe) und [`ShadowRoot.setHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/setHTMLUnsafe)
- [`Element.appendHTMLUnsafe()`](/de/docs/Web/API/Element/appendHTMLUnsafe) und [`ShadowRoot.appendHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/appendHTMLUnsafe)
- [`Element.prependHTMLUnsafe()`](/de/docs/Web/API/Element/prependHTMLUnsafe) und [`ShadowRoot.prependHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/prependHTMLUnsafe)
- [`Element.afterHTMLUnsafe()`](/de/docs/Web/API/Element/afterHTMLUnsafe) und [`CharacterData.afterHTMLUnsafe()`](/de/docs/Web/API/CharacterData/afterHTMLUnsafe)
- [`Element.beforeHTMLUnsafe()`](/de/docs/Web/API/Element/beforeHTMLUnsafe) und [`CharacterData.beforeHTMLUnsafe()`](/de/docs/Web/API/CharacterData/beforeHTMLUnsafe)
- [`Element.replaceWithHTMLUnsafe()`](/de/docs/Web/API/Element/replaceWithHTMLUnsafe) und [`CharacterData.replaceWithHTMLUnsafe()`](/de/docs/Web/API/CharacterData/replaceWithHTMLUnsafe)

Die unsicheren Methoden verwenden die Sanitizer-Konfiguration, die als Argument übergeben wird. Wenn kein Sanitizer übergeben wird, werden alle im jeweiligen Kontext zulässigen HTML-Elemente und -Attribute eingefügt.

##### Sicherheitsaspekte der unsicheren Methoden

Das Suffix „Unsafe“ in den Methodennamen weist darauf hin, dass diese Methoden – anders als „sichere“ Methoden wie [`Element.setHTML()`](/de/docs/Web/API/Element/setHTML) – nicht erzwingen, dass alle XSS-unsicheren HTML-Elemente und -Attribute entfernt werden.

Mit einem geeigneten Sanitizer können die Methoden diese Elemente und Attribute zwar entfernen, sie müssen aber weder einen wirksamen noch überhaupt einen Sanitizer verwenden! Daher können sie einen Angriffsweg für [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) darstellen, wenn potenziell unsichere, von Nutzern bereitgestellte Zeichenfolgen ohne vorherige Bereinigung in das DOM eingefügt werden.

Sie sollten dieses Risiko mindern, indem Sie stets [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Objekte statt Zeichenfolgen übergeben und [Trusted Types mithilfe der CSP-Direktive erzwingen](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types) [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for).
Dadurch wird sichergestellt, dass die Eingabe eine Transformationsfunktion durchläuft. Diese kann die Eingabe [bereinigen](/de/docs/Web/Security/Attacks/XSS#sanitization) und potenziell gefährliches Markup (wie {{htmlelement("script")}}-Elemente und Event-Handler-Attribute) entfernen, bevor es eingefügt wird.

Durch die Verwendung von `TrustedHTML` lässt sich der Bereinigungscode an wenigen Stellen überprüfen, statt über sämtliche [Einfügestellen](/de/docs/Web/API/Trusted_Types_API#injection_sink_interfaces) verteilt zu sein.
Wenn Sie `TrustedHTML` verwenden, sollten Sie der Methode keinen Sanitizer übergeben müssen.

##### Wann sollten die unsicheren Methoden verwendet werden?

Die unsicheren Methoden sollten nahezu nie verwendet werden, wenn eine entsprechende sichere Methode verfügbar ist. Denn es gibt nur sehr wenige Fälle – wenn überhaupt –, in denen von Nutzern bereitgestellte HTML-Eingaben XSS-unsichere Elemente enthalten müssen. Die sicheren Methoden sind nicht nur sicher (wie ihr Name schon sagt!), sondern machen es auch unnötig, Trusted Types zu berücksichtigen.

Die Verwendung unsicherer Methoden kann sinnvoll sein, wenn Sie in einem Sonderfall HTML-Eingaben zulassen müssen, die eine bekannte Menge unsicherer HTML-Elemente oder -Attribute enthalten.

In diesem Fall können Sie `setHTML()` nicht verwenden, da die Methode alle unsicheren Elemente und Attribute entfernt. Sie könnten `setHTMLUnsafe()` ohne Sanitizer oder `innerHTML` verwenden, würden damit aber alle unsicheren Elemente und Attribute zulassen.

Besser ist es, `setHTMLUnsafe()` mit einem Sanitizer aufzurufen, der nur die gefährlichen Elemente und Attribute zulässt, die tatsächlich benötigt werden. Das ist zwar weiterhin unsicher, aber sicherer, als alle zuzulassen. Am besten verwenden Sie hierfür die [Standardkonfiguration des Sanitizers](#standardkonfiguration_des_sanitizers) und passen sie so an, dass die benötigten gefährlichen Elemente und Attribute zugelassen werden.

Stellen Sie sich vor, Ihr Code ist darauf angewiesen, die unsicheren Handler `onclick` und `onerror` verwenden zu können (die nur aus vertrauenswürdigen Quellen stammen sollten).
Der folgende Code zeigt, wie sich die verschiedenen Methoden und Sanitizer in diesem Fall auswirken.

```js
const target = document.querySelector("#target");

const input = "<img src=x onclick=alert('onclick') onerror=alert('onerror')>";

// Safe - removes all XSS-unsafe elements and attributes (including the `onclick` and `onerror` handlers).
target.setHTML(input);

// Removes no event handler attributes so provides no protection.
target.setHTMLUnsafe(input);
target.innerHTML = input;

// Safe - removes all XSS-unsafe elements and attributes (including the `onclick` and `onerror` handlers) as uses the unaltered default sanitizer.
const configSafe = new Sanitizer();
target.setHTMLUnsafe(input, { sanitizer: configSafe });

// Removes all XSS-unsafe elements and attributes except `onclick` and `onerror`
const configLessSafe = new Sanitizer();
configLessSafe.allowAttribute("onclick");
configLessSafe.allowAttribute("onerror");
target.setHTMLUnsafe(input, { sanitizer: configLessSafe });
```

#### Erneutes Parsen und mutiertes XSS (mXSS)

Auch nachdem eine HTML-Eingabe mit diesen Methoden bereinigt wurde, ist es nicht sicher, das HTML zu serialisieren und mit `innerHTML` erneut zu parsen.

Der folgende Code ist beispielsweise unsicher.

```js example-bad
div.setHTML(unsafeString); // Safe
const serializedHTML = div.innerHTML; // No longer sanitized!
otherElement.innerHTML = serializedHTML;
```

Der Grund dafür ist, dass die Bereinigung kontextabhängig ist. Wenn Sie `setHTML()` für ein bestimmtes Element aufrufen, werden die in diesem Kontext unsicheren Elemente und Attribute entfernt. Wenn Sie das HTML serialisieren und direkt in einem anderen Element verwenden, kann es immer noch Elemente enthalten, die in diesem anderen Element unsicher sind.

Folgendes wäre sicher (wenn auch sinnlos):

```js example-good
div.setHTML(unsafeString); // Safe
const serializedHTML = div.innerHTML; // Serialized as a plain string
otherDiv.setHTML(serializedHTML); // Safe — re-sanitized by setHTML()
```

Eine Klasse von Angriffen, die diese Schwachstelle ausnutzt, wird als [Mutation XSS](https://html.spec.whatwg.org/multipage/dynamic-markup-insertion.html#sanitizer-security-mxss) bezeichnet.

Die einfache Regel, um dieses Problem zu vermeiden, lautet: Fügen Sie HTML-Zeichenfolgen ausschließlich mit sicheren Methoden wie `setHTML()` ein.

### Sanitizer-Konfigurationen

Eine Sanitizer-Konfiguration legt fest, welches HTML bei der Verwendung des Sanitizers zugelassen, ersetzt oder entfernt wird. Dazu gehören Elemente, Attribute, `data-*`-Attribute, {{Glossary("Processing_instruction", "Verarbeitungsanweisungen")}} und Kommentare.

Es gibt zwei Möglichkeiten, eine Sanitizer-Konfiguration zu definieren. Beide können an alle Bereinigungsmethoden übergeben werden:

- [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) ist ein Dictionary-Objekt, das Arrays für zugelassene und nicht zugelassene Elemente und Attribute sowie boolesche Eigenschaften definiert. Letztere geben unter anderem an, ob Kommentare, Verarbeitungsanweisungen und Datenattribute zugelassen oder ausgelassen werden.

  Um Redundanz und Mehrdeutigkeit zu vermeiden, darf eine einzelne Konfiguration nur bestimmte Kombinationen von Konfigurationsoptionen enthalten.
  Die zulässigen Kombinationen sind im folgenden Abschnitt [Zulassungs- und Entfernungskonfigurationen](#zulassungs-_und_entfernungskonfigurationen) zusammengefasst und unter [Gültige Konfiguration](/de/docs/Web/API/SanitizerConfig#valid_configuration) ausführlich beschrieben.

- [`Sanitizer`](/de/docs/Web/API/Sanitizer) ist im Wesentlichen ein Wrapper um eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig). Er stellt Methoden bereit, mit denen Sie die Konfiguration bequem ändern und sicherstellen können, dass sie gültig bleibt.

  Beispielsweise können Sie mit einer Methode ein zugelassenes Element hinzufügen. Dabei wird das Element auch aus dem Array `replaceWithChildrenElements` entfernt, falls es dort vorhanden ist.
  Das Interface bietet außerdem Methoden, um eine Kopie der zugrunde liegenden [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) zurückzugeben und den Sanitizer XSS-sicher zu machen.
  Es kann die bei seiner Erstellung verwendete Sanitizer-Konfiguration normalisieren, sodass sie leichter zu verstehen und wiederzuverwenden ist.

Sie können zwar beide Formen in allen Bereinigungsmethoden verwenden, `Sanitizer` lässt sich jedoch wahrscheinlich effizienter gemeinsam nutzen und wiederverwenden als `SanitizerConfig`.

#### Zulassungs- und Entfernungskonfigurationen

Sie können eine Konfiguration auf zwei Arten erstellen:

- Als _Zulassungskonfiguration_: Sie legen die Elemente und/oder Attribute fest, die Sie in der Ausgabe zulassen.
- Als _Entfernungskonfiguration_: Sie legen fest, welche Elemente und/oder Attribute in der Ausgabe nicht vorhanden sein dürfen.

Diese Mengen werden als Arrays in den Feldern `elements` und `attributes` beziehungsweise `removeElements` und `removeAttributes` des Konfigurationsobjekts angegeben.
In derselben Konfiguration dürfen Sie für Elemente oder Attribute nicht gleichzeitig Zulassungs- und Entfernungs-Arrays angeben. Andere Kombinationen von Feldern sind jedoch zulässig.
Die folgende Tabelle zeigt die zulässigen Kombinationen.

| Element-Arrays                | Attribut-Arrays                   | Gültig? |
| ----------------------------- | --------------------------------- | ------- |
| `elements`                    | -                                 | ✔️      |
| `elements`                    | `attributes`                      | ✔️      |
| `elements`                    | `removeAttributes`                | ✔️      |
| `removeElements`              | -                                 | ✔️      |
| `removeElements`              | `attributes`                      | ✔️      |
| `removeElements`              | `removeAttributes`                | ✔️      |
| -                             | `attributes`                      | ✔️      |
| -                             | `removeAttributes`                | ✔️      |
| `elements` + `removeElements` | (beliebig)                        | ❌      |
| (beliebig)                    | `attributes` + `removeAttributes` | ❌      |
| -                             | -                                 | ✔️      |

Eine Zulassungskonfiguration kann in ihrem Array `elements` optional festlegen, ob Attribute für einzelne Elemente zugelassen und/oder entfernt werden sollen.
Welche Einstellungen für diese elementspezifischen Attribute zulässig sind, hängt davon ab, ob globale `attributes` oder `removeAttributes` definiert sind.
Der Abschnitt [Gültige Konfiguration](/de/docs/Web/API/SanitizerConfig#valid_configuration) beschreibt die Einschränkungen.

Im Allgemeinen ist eine „Zulassungskonfiguration“ sowohl für Elemente als auch für Attribute sicherer: Sie führen die Elemente und/oder Attribute auf, die Sie benötigen und für sicher halten, statt alle, die gefährlich sind oder künftig als gefährlich gelten könnten.
Wenn Sie ein leeres Konfigurationsobjekt angeben, wird eine leere Zulassungskonfiguration verwendet.

##### Zulassungskonfigurationen

Mit „Zulassungskonfigurationen“ legen Sie die Elemente und Attribute fest, die Sie _zulassen_ möchten (oder durch ihre Kindelemente ersetzen möchten). Alle anderen Elemente und Attribute in der Eingabe werden verworfen.
So lässt sich leicht nachvollziehen, welche Elemente nach dem Parsen des HTML im DOM zugelassen werden.
Sie sind nützlich, wenn Sie genau wissen, welche HTML-Elemente und -Attribute Sie in einem bestimmten Kontext einfügen möchten.

Zulassungskonfigurationen werden erstellt, indem Sie einen `Sanitizer` definieren, der eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) mit den Arrays [`elements`](/de/docs/Web/API/SanitizerConfig#elements) und/oder [`attributes`](/de/docs/Web/API/SanitizerConfig#attributes) umschließt (nicht jedoch mit den Arrays `removeElements` oder `removeAttributes`).

Die folgende Konfiguration wird beispielsweise erstellt, indem eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) übergeben wird, die {{htmlelement("p")}}- und {{htmlelement("div")}}-Elemente sowie die Attribute `cite` und `onclick` für jedes zugelassene Element erlaubt.
Außerdem ersetzt sie {{htmlelement("b")}}-Elemente durch ihre Kindknoten.

```js
const sanitizer = new Sanitizer({
  elements: ["p", "div"],
  replaceWithChildrenElements: ["b"],
  attributes: ["cite", "onclick"],
});
```

Dieselbe Konfiguration kann auch mit Methoden von [`Sanitizer`](/de/docs/Web/API/Sanitizer) erstellt werden.
Beachten Sie, dass der Konstruktor `Sanitizer()` im folgenden Code ein leeres Objekt erhält. Dadurch entsteht ein `Sanitizer`, dessen zugrunde liegende Konfiguration sowohl ein `elements`- als auch ein `attributes`-Array enthält – mit anderen Worten eine „Zulassungskonfiguration“.

```js
// Create empty sanitizer
const sanitizer = new Sanitizer({});

// Use Sanitizer methods to update the properties.
sanitizer.allowElement("p");
sanitizer.allowElement("div");
sanitizer.replaceElementWithChildren("b");
sanitizer.allowAttribute("cite");
sanitizer.allowAttribute("onclick");
```

##### Entfernungskonfigurationen

In „Entfernungskonfigurationen“ geben Sie die HTML-Elemente und -Attribute an, die entfernt werden sollen. Alle anderen Elemente und Attribute werden vom Sanitizer zugelassen (können aber blockiert werden, wenn Sie eine sichere Bereinigungsmethode verwenden oder das Element im jeweiligen Kontext nicht zulässig ist).

Entfernungskonfigurationen werden mit einer [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) erstellt, die die Arrays [`removeElements`](/de/docs/Web/API/SanitizerConfig#removeelements) und/oder [`removeAttributes`](/de/docs/Web/API/SanitizerConfig#removeattributes) enthält (nicht jedoch die Arrays `elements` oder `attributes`).

Die folgende `Sanitizer`-Konfiguration würde beispielsweise dieselben Elemente und Attribute entfernen, die im vorherigen Code zugelassen wurden:

```js
const sanitizer = new Sanitizer({
  removeElements: ["p", "div"],
  removeAttributes: ["cite", "onclick"],
  replaceWithChildrenElements: ["b"],
});
```

Die Konfiguration kann auch mit Methoden von [`Sanitizer`](/de/docs/Web/API/Sanitizer) erstellt werden.
Damit eine „Entfernungskonfiguration“ entsteht, müssen wir beim Erstellen des Objekts das Array `removeElements` oder `removeAttributes` angeben (wenn nur eines der Arrays angegeben wird, wird das andere bei der Normalisierung definiert).

```js
const sanitizer = new Sanitizer({
  removeElements: [],
});
sanitizer.removeElement("p");
sanitizer.removeElement("div");
sanitizer.replaceElementWithChildren("b");
sanitizer.removeAttribute("cite");
sanitizer.removeAttribute("onclick");
```

#### `Sanitizer`-Konfigurationen erweitern und einschränken

[`Sanitizer`](/de/docs/Web/API/Sanitizer) wird empfohlen, wenn Sie ein Konfigurationsobjekt verwenden, das Sie möglicherweise wiederverwenden oder ändern möchten.
Ob der Sanitizer eine Zulassungs- oder Entfernungskonfiguration verwendet, hängt von der [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig) ab, die bei der Erstellung des Objekts übergeben wird.
Wenn Sie beispielsweise ein Konfigurationsobjekt mit dem Array `elements` oder `attributes` (oder ein leeres Objekt) übergeben, verwendet der Sanitizer eine Zulassungskonfiguration.

In den obigen Beispielen haben wir eine Zulassungskonfiguration erstellt und anschließend [`allowElement()`](/de/docs/Web/API/Sanitizer/allowElement), [`allowAttribute()`](/de/docs/Web/API/Sanitizer/allowAttribute) und [`replaceElementWithChildren()`](/de/docs/Web/API/Sanitizer/replaceElementWithChildren) aufgerufen, um weitere Elemente und Attribute zuzulassen. Entsprechend haben wir eine Entfernungskonfiguration erstellt und [`removeElement()`](/de/docs/Web/API/Sanitizer/removeElement) und [`removeAttribute()`](/de/docs/Web/API/Sanitizer/removeAttribute) aufgerufen, um weitere zu entfernende Elemente und Attribute festzulegen.

Sie können die Zulassungsmethoden auch für eine Entfernungskonfiguration und die Entfernungsmethoden für eine Zulassungskonfiguration aufrufen – sie verhalten sich dort jedoch anders.
Wenn Sie Zulassungsmethoden für einen Sanitizer mit Zulassungskonfiguration aufrufen, werden die angegebenen Elemente und Attribute den zugrunde liegenden Arrays `elements` und `attributes` hinzugefügt.
Bei einem Sanitizer mit Entfernungskonfiguration gibt es diese Arrays jedoch nicht. Stattdessen wird das angegebene Element beziehungsweise Attribut aus dem entsprechenden Array `removeElements` oder `removeAttributes` _entfernt_, sofern es dort vorhanden ist.
Das funktioniert, weil das Zulassen eines Elements in einer Zulassungskonfiguration dem „Nichtentfernen“ eines Elements in einer Entfernungskonfiguration entspricht.

Sie können alle `Sanitizer`-Methoden sowohl für einen Sanitizer mit Zulassungs- als auch mit Entfernungskonfiguration aufrufen. Die Methode nimmt alle möglichen Änderungen vor, die zu einer gültigen Konfiguration führen.
Wenn Sie beispielsweise ein Element hinzufügen, fügt die Methode es je nach Konfigurationstyp entweder zu `elements` hinzu oder entfernt es aus `removeElements`, sofern es dort vorhanden ist. Außerdem entfernt sie dasselbe Element aus dem Array [`replaceWithChildrenElements`](/de/docs/Web/API/SanitizerConfig#replacewithchildrenelements), sofern es dort vorhanden ist.

Einige Vorgänge, die bei einer Zulassungskonfiguration möglich sind, sind bei einer Entfernungskonfiguration nicht möglich.
Beispielsweise werden Attribute für einzelne Elemente im Array `elements` definiert, das bei einem Sanitizer mit Entfernungskonfiguration nicht vorhanden ist.

Die Methoden geben `true` oder `false` zurück, um anzuzeigen, ob sie die zugrunde liegende Konfiguration geändert haben.
Wenn Sie also `allowElement()` für eine Zulassungskonfiguration aufrufen und das angegebene Element noch nicht vorhanden ist, wird es dem Array `elements` hinzugefügt und die Methode gibt `true` zurück.
Ist das Element bereits vorhanden, gibt die Methode dagegen `false` zurück.
Beachten Sie: Wenn Sie dieselbe Methode aufrufen, um ein elementspezifisches Attribut festzulegen, gibt sie bei einem Sanitizer mit Entfernungskonfiguration `false` zurück, da diese Änderung dort nicht möglich ist.

### Integrierte Konfigurationen

#### XSS-sichere Basiskonfiguration

Die XSS-sichere Basiskonfiguration entfernt die Bestandteile, die am häufigsten für XSS-Angriffe verwendet werden:

- Unsichere HTML-Elemente: {{htmlelement("base")}}, {{htmlelement("embed")}}, {{htmlelement("frame")}}, {{htmlelement("iframe")}}, {{htmlelement("object")}} und {{htmlelement("script")}}.
- Unsichere SVG-Elemente: {{SVGElement("script")}} und SVG-{{SVGElement("use")}}.
- Alle Event-Handler-Attribute, beispielsweise `onafterprint` oder `onbeforeinput`.
- [`javascript:`-URLs](/de/docs/Web/URI/Reference/Schemes/javascript).

Die XSS-sichere Basiskonfiguration wird automatisch auf die [sicheren Bereinigungsmethoden](#sichere_methoden) angewendet. Sie kann bei diesen Methoden nicht entfernt werden. Jeder zusätzliche Sanitizer – ob Standard-Sanitizer oder benutzerdefiniert – wird zusätzlich zu dieser Basiskonfiguration angewendet.

Bei den [unsicheren Bereinigungsmethoden](#unsichere_methoden) wird die XSS-sichere Basiskonfiguration nicht automatisch verwendet.

Sie können auch [`removeUnsafe()`](/de/docs/Web/API/Sanitizer/removeUnsafe) für eine [`Sanitizer`](/de/docs/Web/API/Sanitizer)-Instanz aufrufen, um die XSS-sichere Basiskonfiguration anzuwenden und den Sanitizer XSS-sicher zu machen.

#### Standardkonfiguration des Sanitizers

Die Standardkonfiguration des Sanitizers ist restriktiver als die XSS-sichere Basiskonfiguration. Sie definiert den Sanitizer, der verwendet wird, wenn Sie eine der [sicheren Bereinigungsmethoden](#sichere_methoden) ohne Sanitizer-Objekt aufrufen.

Sie wird auch vom [`Sanitizer()`-Konstruktor](/de/docs/Web/API/Sanitizer/Sanitizer) verwendet, wenn keine Konfiguration angegeben wird.

Die Standardkonfiguration ist restriktiver als die XSS-sichere Basiskonfiguration und entfernt zusätzlich Folgendes:

1. Elemente, die für Clickjacking, Spoofing oder andere Angriffe verwendet werden könnten.
2. Attribute, die für Clickjacking, Spoofing oder andere Angriffe verwendet werden könnten.
3. Verarbeitungsanweisungen und Kommentare.
4. `data-*`-Attribute.

Damit bietet sie einen Sanitizer mit einer minimalen Angriffsfläche, der dennoch für die meisten Anwendungsfälle der Bereinigung geeignet ist.

Eine Liste der zugelassenen Elemente und Attribute finden Sie unter [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).

### Bereinigung und Trusted Types

Die [Trusted Types API](/de/docs/Web/API/Trusted_Types_API) bietet Mechanismen, die sicherstellen, dass Eingaben eine benutzerdefinierte Transformationsfunktion durchlaufen, bevor sie an eine API übergeben werden, die diese Eingaben möglicherweise ausführt.
Diese Transformationsfunktion wird meist zur Bereinigung der Eingabe verwendet, muss dies aber nicht tun: Die API soll es Entwicklern vor allem erleichtern, den Bereinigungscode zu überprüfen, und nicht festlegen, wie oder ob eine Bereinigung erfolgt.

Die sicheren HTML-Bereinigungsmethoden verwenden keine Trusted Types.
Da sie stets alle XSS-unsicheren Elemente und Attribute herausfiltern, bevor die HTML-Eingabe eingefügt wird, ist es nicht erforderlich, die Eingabezeichenfolge zu bereinigen oder die Methoden zu überprüfen.

Die unsicheren HTML-Bereinigungsmethoden können dagegen – abhängig vom Sanitizer – nicht vertrauenswürdiges HTML einfügen und unterstützen daher Trusted Types.
Die Methoden können entweder eine Zeichenfolge oder ein `TrustedHTML` als Eingabe entgegennehmen.
Wenn zusätzlich ein Sanitizer angegeben wird, wird zuerst die Transformationsfunktion und anschließend der Sanitizer angewendet.

Beachten Sie, dass das Verhalten der Transformationsfunktion in diesem Fall von der Richtlinie der Website abhängt (die beispielsweise jede Verwendung unsicherer Methoden ablehnen kann).

### Bereinigungsbibliotheken von Drittanbietern

Vor der Sanitizer API filterten Entwickler Eingabezeichenfolgen üblicherweise mit Bibliotheken von Drittanbietern wie [DOMPurify](https://github.com/cure53/DOMPurify), möglicherweise aufgerufen aus Transformationsfunktionen für Trusted Types.

Bei Verwendung der sicheren HTML-Bereinigungsmethoden sollten diese Bibliotheken nicht erforderlich sein. Die API ist in den Browser integriert und kann den Parsing-Kontext sowie ausführbaren Code besser berücksichtigen als externe Parser-Bibliotheken.

Bei den unsicheren HTML-Methoden und Trusted Types können sie je nach Trusted-Types-Richtlinie der Website nützlich sein.

## Interfaces

- [`Sanitizer`](/de/docs/Web/API/Sanitizer)
  - : Ein wiederverwendbares Sanitizer-Konfigurationsobjekt, das festlegt, welche Elemente und Attribute beim Bereinigen nicht vertrauenswürdiger HTML-Zeichenfolgen zugelassen oder entfernt werden sollen.
    Es wird in Methoden verwendet, die HTML-Zeichenfolgen in das DOM oder ein Document einfügen.
- [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)
  - : Ein Dictionary, das eine Sanitizer-Konfiguration definiert.
    Es kann an denselben Stellen wie [`Sanitizer`](/de/docs/Web/API/Sanitizer) verwendet werden, ist aber bei Verwendung und Wiederverwendung wahrscheinlich weniger effizient.

## Beispiele

Die folgenden Beispiele zeigen, wie Sie die Sanitizer API mit dem _Standard-Sanitizer_ verwenden.

### `Element.setHTML()` mit dem Standard-Sanitizer verwenden

In den meisten Fällen kann `Element.setHTML()` ohne übergebenen Sanitizer als direkter Ersatz für [`Element.innerHTML`](/de/docs/Web/API/Element/innerHTML) verwendet werden.
Der folgende Code zeigt, wie die Methode die HTML-Eingabe bereinigt, bevor sie in ein Element mit der ID `target` eingefügt wird.

```js
const untrustedString = "abc <script>alert(1)<" + "/script> def"; // Untrusted HTML (perhaps from user input)
const someTargetElement = document.getElementById("target");

// someElement.innerHTML = untrustedString;
someElement.setHTML(untrustedString);

console.log(target.innerHTML); // abc def
```

Das `{{htmlelement("script")}}`-Element wird weder vom Standard-Sanitizer noch von der Methode `setHTML()` zugelassen. Daher wird `alert()` entfernt.

Beachten Sie, dass `Element.setHTMLUnsafe()` mit dem Standard-Sanitizer dieselben HTML-Elemente, Attribute, Kommentare und Verarbeitungsanweisungen bereinigt.
Der wesentliche Unterschied besteht darin, dass die Eingabe bei Verwendung dieser Methode mit Trusted Types weiterhin einer Überprüfung unterliegen kann:

```js
someElement.setHTMLUnsafe(untrustedString);
```

### Eine Zulassungskonfiguration für den Sanitizer verwenden

Dieser Code zeigt, wie Sie `Element.setHTMLUnsafe()` mit einem Sanitizer verwenden können, der ausschließlich {{htmlelement("p")}}-, {{htmlelement("b")}}- und {{htmlelement("div")}}-Elemente zulässt.
Alle anderen Elemente in der Eingabezeichenfolge würden entfernt.

```js
const sanitizer = new Sanitizer({ elements: ["p", "b", "div"] });
someElement.setHTMLUnsafe(untrustedString, { sanitizer });
```

Beachten Sie, dass Sie in diesem Fall normalerweise `setHTML()` verwenden sollten.
Sie sollten `Element.setHTMLUnsafe()` nur verwenden, wenn Sie XSS-unsichere Elemente oder Attribute zulassen müssen.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
