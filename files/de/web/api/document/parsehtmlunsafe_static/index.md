---
title: "Dokument: Statische Methode parseHTMLUnsafe()"
short-title: parseHTMLUnsafe()
slug: Web/API/Document/parseHTMLUnsafe_static
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

> [!WARNING]
> Diese Methode parst ihre Eingabe als HTML und schreibt das Ergebnis in das DOM.
> Solche APIs gelten als [Injection Sinks](/de/docs/Web/API/Trusted_Types_API#concepts_and_usage) und können ein Einfallstor für [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) sein, wenn die Eingabe ursprünglich von einem Angreifer stammt.
>
> Sie können dieses Risiko verringern, indem Sie stets `TrustedHTML`-Objekte statt Zeichenfolgen übergeben und [Trusted Types erzwingen](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types).
> Weitere Informationen finden Sie unter [Sicherheitsaspekte](#sicherheitsaspekte).

> [!NOTE]
> Statt dieser Methode sollte nach Möglichkeit fast immer [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) verwendet werden, da diese Methode stets [XSS-sicher](/de/docs/Web/API/HTML_Sanitizer_API#safe_methods) ist.

Die statische Methode **`parseHTMLUnsafe()`** des [`Document`](/de/docs/Web/API/Document)-Objekts parst eine HTML-Eingabe und kann dabei optional unerwünschte HTML-Elemente und -Attribute herausfiltern, um eine neue [`Document`](/de/docs/Web/API/Document)-Instanz zu erstellen.

## Syntax

```js-nolint
Document.parseHTMLUnsafe(input)
Document.parseHTMLUnsafe(input, options)
```

### Parameter

- `input`
  - : Eine [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Instanz oder eine Zeichenfolge mit dem zu parsenden HTML.
- `options` {{optional_inline}}
  - : Ein Optionsobjekt mit den folgenden optionalen Parametern:
    - `sanitizer` {{optional_inline}}
      - : Ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt, das festlegt, welche Elemente der Eingabe zugelassen oder entfernt werden.
        Dies kann auch eine Zeichenfolge mit dem Wert `"default"` sein. In diesem Fall wird ein `Sanitizer` mit der (XSS-sicheren) [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration) angewendet.
        Wird dieser Parameter nicht angegeben, wird kein Sanitizer verwendet.

        Wenn Sie dieselbe Konfiguration mehrfach verwenden, ist es voraussichtlich effizienter, einen `Sanitizer` zu verwenden und ihn bei Bedarf anzupassen.

### Rückgabewert

Ein [`Document`](/de/docs/Web/API/Document).

### Ausnahmen

- {{jsxref("TypeError")}}
  - : Wird ausgelöst, wenn:
    - für `html` eine Zeichenfolge übergeben wird, während [Trusted Types](/de/docs/Web/API/Trusted_Types_API) [durch eine CSP erzwungen werden](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types) und keine Standardrichtlinie definiert ist.
    - für `options.sanitizer` Folgendes übergeben wird:
      - Eine [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig), die nicht [gültig](/de/docs/Web/API/SanitizerConfig#valid_configuration) ist.
        Beispielsweise eine Konfiguration, die sowohl `elements` als auch `removeElements` enthält.
      - Eine Zeichenfolge mit einem anderen Wert als `"default"`.
      - Ein Wert, der weder ein [`Sanitizer`](/de/docs/Web/API/Sanitizer)- oder [`SanitizerConfig`](/de/docs/Web/API/SanitizerConfig)-Objekt noch eine Zeichenfolge ist.

## Beschreibung

Mit der statischen Methode **`parseHTMLUnsafe()`** lässt sich eine neue [`Document`](/de/docs/Web/API/Document)-Instanz erstellen. Dabei können optional unerwünschte Elemente und Attribute herausgefiltert werden.
Das resultierende `Document` hat den [Inhaltstyp](/de/docs/Web/API/Document/contentType) „text/html“, den [Zeichensatz](/de/docs/Web/API/Document/characterSet) UTF-8 und die URL „about:blank“.

Das eingegebene HTML kann [deklarative Shadow Roots](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) enthalten.
Definiert die HTML-Zeichenfolge mehr als einen [deklarativen Shadow Root](/de/docs/Web/HTML/Reference/Elements/template#declarative_shadow_dom) in einem bestimmten Shadow Host, wird nur der erste [`ShadowRoot`](/de/docs/Web/API/ShadowRoot) erstellt. Nachfolgende Deklarationen werden als {{htmlelement("template")}}-Elemente innerhalb dieses Shadow Roots geparst.

`parseHTMLUnsafe()` führt standardmäßig keine Bereinigung durch.
Wird kein Sanitizer als Parameter übergeben, werden alle HTML-Entitäten aus der Eingabe eingefügt.

### Sicherheitsaspekte

Der Namenszusatz „Unsafe“ weist darauf hin, dass die Methode – anders als [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static) – nicht erzwingt, dass alle für XSS unsicheren HTML-Elemente und -Attribute entfernt werden.
Mit einem geeigneten Sanitizer kann sie dies zwar tun, sie muss aber weder einen wirksamen Sanitizer noch überhaupt einen Sanitizer verwenden.
Die Methode kann daher ein Einfallstor für [Cross-Site-Scripting-Angriffe (XSS)](/de/docs/Web/Security/Attacks/XSS) sein, wenn potenziell unsichere, von Benutzern bereitgestellte Zeichenfolgen ohne vorherige Bereinigung in das DOM eingefügt werden.

Sie sollten dieses Risiko verringern, indem Sie stets [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Objekte statt Zeichenfolgen übergeben und [Trusted Types](/de/docs/Web/API/Trusted_Types_API#using_a_csp_to_enforce_trusted_types) mithilfe der CSP-Direktive [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) erzwingen.
Dadurch wird sichergestellt, dass die Eingabe eine Transformationsfunktion durchläuft, die potenziell gefährliches Markup – etwa {{htmlelement("script")}}-Elemente und Event-Handler-Attribute – vor dem Einfügen [entfernen kann](/de/docs/Web/Security/Attacks/XSS#sanitization).

Durch die Verwendung von `TrustedHTML` können Sie den Bereinigungscode an wenigen Stellen prüfen und auf seine Wirksamkeit kontrollieren, statt ihn über alle Ihre Injection Sinks hinweg prüfen zu müssen.
Bei Verwendung von `TrustedHTML` sollten Sie der Methode keinen Sanitizer übergeben müssen.

Wenn Sie aus irgendeinem Grund `TrustedHTML` (oder, noch besser, `setHTML()`) nicht verwenden können, ist die nächstsicherere Option, `setHTMLUnsafe()` mit der XSS-sicheren [Standardkonfiguration des Sanitizers](/de/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration) zu verwenden.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`Document.parseHTML()`](/de/docs/Web/API/Document/parseHTML_static)
- [`Element.setHTML()`](/de/docs/Web/API/Element/setHTML) und [`Element.setHTMLUnsafe()`](/de/docs/Web/API/Element/setHTMLUnsafe)
- [`ShadowRoot.setHTML()`](/de/docs/Web/API/ShadowRoot/setHTML) und [`ShadowRoot.setHTMLUnsafe()`](/de/docs/Web/API/ShadowRoot/setHTMLUnsafe)
- [`DOMParser.parseFromString()`](/de/docs/Web/API/DOMParser/parseFromString) zum Parsen von HTML oder XML in einen DOM-Baum
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
