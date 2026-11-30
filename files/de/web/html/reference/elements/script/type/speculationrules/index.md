---
title: HTML-Attributwert `<script type="speculationrules">`
short-title: speculationrules
slug: Web/HTML/Reference/Elements/script/type/speculationrules
l10n:
  sourceCommit: b75733c13882d6ec6df21bafd445551c9d77e470
---

Der Wert **`speculationrules`** des Attributs [`type`](/de/docs/Web/HTML/Reference/Elements/script/type) des [Elements `<script>`](/de/docs/Web/HTML/Reference/Elements/script) gibt an, dass der Inhalt des Elements Speculation Rules enthält.

Speculation Rules haben die Form einer JSON-Struktur, die festlegt, welche Ressourcen der Browser vorab abrufen oder rendern soll. Dies ist Teil der [Speculation Rules API](/de/docs/Web/API/Speculation_Rules_API).

> [!NOTE]
> Speculation Rules können auch in externen Textdateien definiert werden, auf die der HTTP-Header {{httpheader("Speculation-Rules")}} verweist. Dabei wird dieselbe [unten beschriebene JSON-Darstellung](#json-darstellung_von_speculation_rules) verwendet. Ein HTTP-Header ist nützlich, wenn Entwickler das Dokument selbst nicht direkt ändern können.

## Syntax

```html
<script type="speculationrules">
  // JSON object defining rules
</script>
```

> [!NOTE]
> Die Attribute `src`, `async`, `nomodule`, `defer`, `crossorigin`, `integrity` und `referrerpolicy` dürfen nicht angegeben werden.

### Ausnahmen

- {{jsxref("TypeError")}}
  - : Die Definition der Speculation Rules ist kein gültiges JSON-Objekt.

## Beschreibung

Ein `<script type="speculationrules">`-Element muss eine gültige JSON-Struktur enthalten, die Speculation Rules definiert. Die folgenden Beispiele zeigen getrennte Regeln für Prefetch und Prerender:

```html
<script type="speculationrules">
  {
    "prefetch": [
      {
        "urls": ["next.html", "next2.html"],
        "requires": ["anonymous-client-ip-when-cross-origin"],
        "referrer_policy": "no-referrer"
      }
    ]
  }
</script>
```

```html
<script type="speculationrules">
  {
    "prerender": [
      {
        "where": { "href_matches": "/next" },
        "eagerness": "eager"
      }
    ]
  }
</script>
```

### JSON-Darstellung von Speculation Rules

Die JSON-Struktur enthält auf der obersten Ebene ein oder mehrere Felder, die jeweils eine Aktion zum Definieren von Speculation Rules darstellen. Derzeit werden folgende Aktionen unterstützt:

- `"prefetch"` {{optional_inline}}
  - : Regeln für mögliche zukünftige Navigationen, bei denen der Response-Body des zugehörigen Dokuments vorab heruntergeladen werden soll. Dadurch kann sich die Leistung bei der Navigation zu diesen Dokumenten erheblich verbessern. Beachten Sie, dass keine der von der Seite referenzierten Subressourcen heruntergeladen wird.
- `"prerender"` {{optional_inline}} {{experimental_inline}}
  - : Regeln für mögliche zukünftige Navigationen, bei denen die zugehörigen Dokumente vollständig heruntergeladen, gerendert und in einem unsichtbaren Tab geladen werden sollen. Dazu gehören das Laden aller Subressourcen, die Ausführung des gesamten JavaScript-Codes sowie das Laden von Subressourcen und das Abrufen von Daten, die durch JavaScript ausgelöst werden. Bei der Navigation zu diesen Dokumenten wird die Seite sofort angezeigt, was zu erheblichen Leistungsverbesserungen führt.

> [!NOTE]
> Ausführliche Informationen zur effektiven Verwendung von Prefetch und Prerender finden Sie auf der Hauptseite zur [Speculation Rules API](/de/docs/Web/API/Speculation_Rules_API).

Jedes Aktionsfeld enthält ein Array mit einem oder mehreren Objekten. Jedes Objekt enthält eine einzelne Regel, die eine Gruppe von URLs und zugehörigen Parametern definiert.

Jedes Objekt kann die folgenden Eigenschaften enthalten:

- `"source"`
  - : Ein String, der die Quelle der URLs angibt, für die die Regel gilt. Diese Angabe ist optional, da sich der Wert immer aus anderen Eigenschaften ableiten lässt.

    Mögliche Werte sind:
    - `"document"`
      - : Gibt an, dass die URLs anhand von Navigationslinks im zugehörigen Dokument abgeglichen werden (definiert durch die Elemente {{htmlelement("a")}} und {{htmlelement("area")}}). Grundlage sind die Bedingungen eines `"where"`-Schlüssels. Da ein vorhandener `"where"`-Schlüssel `"source": "document"` impliziert, ist diese Angabe optional.
    - `"list"`
      - : Gibt an, dass die URLs aus einer Liste stammen, die im Schlüssel `"urls"` angegeben ist. Da ein vorhandener `"urls"`-Schlüssel `"source": "list"` impliziert, ist diese Angabe optional.

- `"urls"`
  - : Ein Array von Strings mit einer Liste der URLs, für die die Regel gelten soll. Die URLs können absolut oder relativ sein. Relative URLs werden relativ zur Basis-URL des Dokuments aufgelöst (bei einer Inline-Definition im Dokument) oder relativ zur URL der externen Ressource (wenn diese extern abgerufen wird). `"urls"` und `"where"` können nicht beide in derselben Regel gesetzt werden.

- `"where"`
  - : Ein Objekt mit den Bedingungen, anhand derer die Regel URLs im zugehörigen Dokument abgleicht. Das `"where"`-Objekt stellt damit einen Test dar, der für jeden Link auf der Seite ausgeführt wird, um festzustellen, ob die Speculation Rule auf ihn angewendet wird. `"where"` und `"urls"` können nicht beide in derselben Regel gesetzt werden.

    Dieses Objekt kann genau eine der folgenden Eigenschaften enthalten:
    - `"href_matches"`
      - : Ein String mit einem URL-Muster oder ein Array mit mehreren URL-Muster-Strings, die der standardmäßigen [Syntax der URL Pattern API](/de/docs/Web/API/URL_Pattern_API) entsprechen. Die Regel wird auf Links im Dokument angewendet, deren URLs mit dem Muster beziehungsweise den Mustern übereinstimmen.
    - `"relative_to"`
      - : Bei einer `"href_matches"`-Bedingung kann hier angegeben werden, relativ wozu der Abgleich erfolgen soll. Dies funktioniert genauso wie der [`"relative_to"`-Schlüssel auf Regelebene](#relative_to_2), betrifft jedoch nur eine einzelne `"href_matches"`-Bedingung innerhalb eines `"where"`-Schlüssels.
    - `"selector_matches"`
      - : Ein String mit einem [CSS-Selektor](/de/docs/Web/CSS/Guides/Selectors) oder ein Array mit mehreren CSS-Selektoren. Die Regel wird auf Links im Dokument angewendet, die mit diesen Selektoren übereinstimmen.
    - `"and"`
      - : Ein Array mit einem oder mehreren Objekten, die Bedingungen enthalten (`"href_matches"`, `"selector_matches"`, `"and"`, `"not"` oder `"or"`). Alle Bedingungen müssen erfüllt sein, damit die Regel angewendet wird.
    - `"not"`
      - : Ein Objekt mit einer Bedingung (`"href_matches"`, `"selector_matches"`, `"and"`, `"not"` oder `"or"`). Auf Links, die diese Bedingung erfüllen, wird die Regel _nicht_ angewendet. Auf alle Links, die die Bedingung _nicht_ erfüllen, wird sie angewendet.
    - `"or"`
      - : Ein Array mit einem oder mehreren Objekten, die Bedingungen enthalten (`"href_matches"`, `"selector_matches"`, `"and"`, `"not"` oder `"or"`). Es genügt, wenn eine der Bedingungen erfüllt ist, damit die Regel angewendet wird.

    `"where"`-Bedingungen können über mehrere Ebenen verschachtelt werden, um komplexe Bedingungen zu erstellen. Alternativ können Sie sie auf separate Regeln aufteilen, um sie einfach zu halten. Weitere Erläuterungen und mehrere Anwendungsbeispiele finden Sie in den [Beispielen zur `"where"`-Syntax](#where_syntax_examples).

- `"eagerness"`
  - : Ein String, der dem Browser einen Hinweis darauf gibt, wie früh er Linkziele per Prefetch oder Prerender laden soll, um Leistungsvorteile gegen den Ressourcenaufwand abzuwägen. Mögliche Werte sind:
    - `"immediate"`
      - : Der Autor hält es für sehr wahrscheinlich, dass dem Link gefolgt wird, und/oder das Abrufen des Dokuments könnte längere Zeit dauern. Prefetch oder Prerender sollte so früh wie möglich beginnen, vorbehaltlich beispielsweise der Nutzereinstellungen und Ressourcenbeschränkungen.
    - `"eager"`
      - : Der Autor möchte möglichst früh eine große Anzahl möglicher Navigationsziele per Prefetch oder Prerender laden. Dies sollte bereits bei einem schwachen Anzeichen dafür beginnen, dass einem Link gefolgt werden könnte. Beispielsweise könnte der Nutzer den Mauszeiger in Richtung des Links bewegen, den Link kurz mit dem Mauszeiger berühren oder fokussieren oder beim Scrollen anhalten, während der Link gut sichtbar ist.
    - `"moderate"`
      - : Der Autor möchte einen Mittelweg zwischen `eager` und `conservative`. Prefetch oder Prerender sollte beginnen, wenn es einen hinreichenden Hinweis darauf gibt, dass der Nutzer dem Link in naher Zukunft folgen wird. Beispielsweise könnte der Nutzer einen Link in den Viewport scrollen und ihn eine Zeit lang mit dem Mauszeiger berühren oder fokussieren.
    - `"conservative"`
      - : Der Autor möchte einen gewissen Nutzen aus spekulativem Laden ziehen und dafür nur einen relativ geringen Ressourcenaufwand in Kauf nehmen. Prefetch oder Prerender sollte erst beginnen, wenn der Nutzer anfängt, auf den Link zu klicken, beispielsweise bei [`mousedown`](/de/docs/Web/API/Element/mousedown_event) oder [`pointerdown`](/de/docs/Web/API/Element/pointerdown_event).

    Wenn `"eagerness"` nicht ausdrücklich angegeben ist, gilt für Listenregeln (`"urls"`) standardmäßig `immediate` und für Dokumentregeln (`"where"`) `conservative`. Der Browser berücksichtigt diesen Hinweis zusammen mit eigenen Heuristiken. Daher kann er einen Link auswählen, den der Autor als weniger dringend eingestuft hat als einen anderen, wenn er diesen Kandidaten für geeigneter hält.

- `"expects_no_vary_search"` {{experimental_inline}}
  - : Ein String, der dem Browser einen Hinweis darauf gibt, welcher Wert für den Header {{httpheader("No-Vary-Search")}} in den Responses der Dokumente gesetzt sein wird, für die Prefetch- oder Prerender-Anfragen gestellt werden. Der Browser kann damit im Voraus entscheiden, ob es sinnvoller ist, auf den Abschluss eines bereits laufenden Prefetch- oder Prerender-Vorgangs zu warten oder eine neue Abrufanfrage zu starten, wenn eine Speculation Rule zutrifft. Im [Beispiel zu `"expects_no_vary_search"`](#expects_no_vary_search_example) wird die Verwendung näher erläutert.

- `"form_submission"` {{experimental_inline}}
  - : Ein boolescher Wert.
    Bei `true` werden übereinstimmende URLs für eine Navigation durch eine Formularübermittlung vorab gerendert.
    Der Standardwert ist `false`; in diesem Fall kann eine Formularübermittlung die vorab gerenderte Seite nicht aktivieren.
    Beachten Sie, dass eine gewöhnliche Navigation zur selben URL, etwa durch Klicken auf einen Link, die vorab gerenderte Seite nicht anzeigt.

    Ein typischer Anwendungsfall ist das Vorabrendern von Ergebnisseiten für Suchanfragen aus einem `GET`-Suchformular, beispielsweise `/search.html?q=cats`. Beispiele finden Sie unter [Suchformularübermittlungen vorab rendern](#suchformularübermittlungen_vorab_rendern).

    Wird die vorab gerenderte Seite für eine Formularübermittlung vorbereitet, gelten dafür auch die Prüfungen des Browsers für Formularübermittlungen.
    Wenn beispielsweise die CSP-Direktive [`form-action`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/form-action) der Seite die Ziel-URL des Formulars blockiert, verschwendet der Browser keine Ressourcen für das Vorabrendern einer Seite, zu der das Formular niemals navigieren kann.

    Für die Verwendung von `"form_submission"` gelten einige Einschränkungen:

    - Das Feld `form_submission` ist nur für `"prerender"`-Aktionen relevant. Wenn eine Regel im `"prefetch"`-Array `"form_submission"` enthält, ignoriert der Browser diese Regel.
    - Vorab gerenderte Seiten werden immer mit {{httpmethod("GET")}} abgerufen. Eine Formularübermittlung mit {{httpmethod("POST")}} an eine übereinstimmende URL lädt die Seite daher wie üblich.

    [`"document"`](#document)-Regeln gleichen nur Links ab. Da die Übermittlungs-URL eines Formulars erst bekannt ist, nachdem der Nutzer das Formular ausgefüllt hat, verwenden Speculation Rules für Formularübermittlungen normalerweise [`"list"`](#list)-Regeln, in denen jede URL ausdrücklich angegeben wird.
    Für vorhersehbare Werte, etwa häufige Suchbegriffe, können Sie die Regel in das HTML der Seite aufnehmen.
    Sie können sie auch mit JavaScript hinzufügen, wenn eine Übermittlung wahrscheinlich erscheint, beispielsweise wenn der Nutzer beim Tippen in ein Suchfeld pausiert oder den Mauszeiger über die Schaltfläche zum Absenden bewegt.
    Der Browser hat keine integrierte Möglichkeit zu erkennen, wann ein Formular gleich übermittelt wird. Deshalb entscheidet die Seite, wann die Regel angewendet wird.

- `"referrer_policy"`
  - : Ein String, der eine bestimmte Referrer-Policy für Anfragen an die in der Regel angegebenen URLs festlegt. Mögliche Werte finden Sie unter [`Referrer-Policy`](/de/docs/Web/HTTP/Reference/Headers/Referrer-Policy). Damit kann die verweisende Seite speziell für die spekulative Anfrage eine strengere Policy festlegen als diejenige, die bereits für die Seite gilt – sei es standardmäßig oder durch `Referrer-Policy`.

    > [!NOTE]
    > Ein Cross-Site-Prefetch erfordert eine Referrer-Policy, die mindestens so streng ist wie der Standardwert `"strict-origin-when-cross-origin"` – also `"strict-origin-when-cross-origin"`, `"same-origin"`, `"strict-origin"` oder `"no-referrer"`. Eine weniger strenge Policy in den Speculation Rules setzt eine strengere Policy der verweisenden Seite außer Kraft, sofern sie für den Cross-Site-Fall noch streng genug ist.

    > [!NOTE]
    > Bei Dokumentregeln wird die für den übereinstimmenden Link festgelegte Referrer-Policy verwendet (beispielsweise über das Attribut [`referrerpolicy`](/de/docs/Web/HTML/Reference/Elements/a#referrerpolicy)), sofern die Regel keine Policy angibt, die sie überschreibt.

- `"relative_to"`
  - : Ein String, der angibt, relativ wozu URLs abgeglichen werden sollen. Mögliche Werte sind:
    - `document`
      - : URLs sollen relativ zu dem Dokument abgeglichen werden, für das die Speculation Rules festgelegt werden.
    - `ruleset`
      - : URLs sollen relativ zu der Datei abgeglichen werden, in der die Regeln angegeben sind. Dies ist der Standardwert.

    Diese Einstellung ist nur für Regeln relevant, die in einer externen Datei definiert sind (angegeben über den Header {{httpheader("Speculation-Rules")}}). Wenn die Regeln innerhalb des Dokuments angegeben werden, für das sie gelten (also in einem Inline-Element `<script>`), macht sie keinen Unterschied.

- `"requires"` {{experimental_inline}}
  - : Ein Array von Strings, die Fähigkeiten des Browsers beschreiben, der die Regel verarbeitet. Diese Fähigkeiten müssen vorhanden sein, damit die Regel auf die angegebenen URLs angewendet werden kann.

    > [!WARNING]
    > Prefetch-Vorgänge schlagen in Browsern, die eine angegebene Anforderung nicht erfüllen können, automatisch fehl – selbst wenn diese Browser die [Speculation Rules API](/de/docs/Web/API/Speculation_Rules_API) unterstützen.

    Mögliche Werte sind:
    - `"anonymous-client-ip-when-cross-origin"`
      - : (nur Prefetch) Gibt an, dass die Regel nur zutrifft, wenn der User Agent verhindern kann, dass die IP-Adresse des Clients für den Origin-Server sichtbar wird, wenn eine Cross-Origin-Prefetch-Anfrage gestellt wird. Wie genau dies funktioniert, hängt von der Implementierung des Browsers ab. Beispielsweise:
        - Die Chrome-Implementierung verbirgt die IP-Adresse über einen Proxy von Google. Deshalb funktioniert dies standardmäßig nur bei von Google kontrollierten Referrern (da die Übermittlung der Ziel-URLs an Google in diesem Fall keine zusätzliche Preisgabe privater Daten darstellt). Auf einer Website, die nicht Google gehört, treffen Regeln mit dieser Anforderung nur für Nutzer zu, die unter `chrome://settings/preloading` „Enhanced preloading“ aktivieren.
        - Andere Chromium-basierte Browser müssen eigene Lösungen bereitstellen. Umfassende Tests in allen Zielbrowsern sind empfehlenswert.
        - Eine zukünftige Safari-Implementierung könnte eine Lösung ähnlich [iCloud Private Relay](https://support.apple.com/en-us/102602) verwenden.
        - Eine zukünftige Firefox-Implementierung könnte auf dem Produkt [Mozilla VPN](https://www.mozilla.org/en-US/products/vpn/) basieren.

- `"tag"`
  - : Ein String zur Kennzeichnung einer Regel oder eines Regelsatzes. Er wird bei allen spekulativen Anfragen, für die diese Regel gilt, in den Request-Header {{HTTPHeader("Sec-Speculation-Tags")}} aufgenommen.

- `"target_hint"` {{experimental_inline}}
  - : Ein String, der angibt, wo die Seite erwartet, dass der vorab gerenderte Inhalt aktiviert wird.
    Diese Angabe wird für Prefetch nicht unterstützt.
    Zulässige Werte sind:
    - `"target_hint": "_blank"`
      - : Vorab gerenderten Inhalt auf einer neuen Seite öffnen.
    - `"target_hint": "_self"`
      - : Vorab gerenderten Inhalt auf der aktuellen Seite öffnen.
        Dies ist der Standardwert, wenn kein Wert angegeben wird.

> [!NOTE]
> Da Speculation Rules ein `<script>`-Element verwenden, müssen sie in der Direktive [`script-src`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src) der [`Content-Security-Policy`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy) ausdrücklich erlaubt werden, sofern die Website diese Direktive verwendet. Dazu wird der Wert `"inline-speculation-rules"` zusammen mit einer Hash- oder Nonce-Quelle hinzugefügt.

## Beispiele

### Prefetch und Prerender im selben Regelsatz

Die grundlegenden Beispiele im Abschnitt „Beschreibung“ enthielten getrennte Speculation Rules für Prefetch und Prerender. Beide lassen sich auch in einem einzigen Regelsatz definieren:

```html
<script type="speculationrules">
  {
    "prefetch": [
      {
        "urls": ["next.html", "next2.html"],
        "requires": ["anonymous-client-ip-when-cross-origin"],
        "referrer_policy": "no-referrer"
      }
    ],
    "prerender": [
      {
        "where": { "selector_matches": ".product-link" },
        "eagerness": "eager"
      }
    ]
  }
</script>
```

> [!NOTE]
> Dieser Codeausschnitt enthält ein Beispiel für eine Listenregel (`"urls"`) und eines für eine Dokumentregel (`"where"`).

### Mehrere Regelsätze

Eine einzelne HTML-Datei kann auch mehrere Regelsätze enthalten:

```html
<script type="speculationrules">
  {
    "prefetch": [
      {
        "urls": ["next.html", "next2.html"],
        "requires": ["anonymous-client-ip-when-cross-origin"],
        "referrer_policy": "no-referrer"
      }
    ]
  }
</script>
<script type="speculationrules">
  {
    "prerender": [
      {
        "where": { "selector_matches": ".product-link" },
        "eagerness": "eager"
      }
    ]
  }
</script>
```

Ebenso können mehrere Regeln in einem einzigen Regelsatz enthalten sein:

```html
<script type="speculationrules">
  {
    "prerender": [
      {
        "urls": ["one.html"]
      },
      {
        "urls": ["two.html"]
      }
    ]
  }
</script>
```

### Regeln dynamisch einfügen

Das folgende Beispiel erkennt, ob Speculation Rules unterstützt werden. Ist dies der Fall, fügt es per JavaScript dynamisch eine Prerender-Regel hinzu:

```js
if (
  HTMLScriptElement.supports &&
  HTMLScriptElement.supports("speculationrules")
) {
  const specScript = document.createElement("script");
  specScript.type = "speculationrules";
  const specRules = {
    prerender: [
      {
        urls: ["/next.html"],
      },
    ],
  };
  specScript.textContent = JSON.stringify(specRules);
  console.log("added speculation rules to: next.html");
  document.body.append(specScript);
}
```

### Beispiele für die `"where"`-Syntax

Eine Regel mit dem Dokument als Quelle enthält die Eigenschaft `"where"`. Dabei handelt es sich um ein Objekt mit Kriterien, die festlegen, welche Links im Dokument übereinstimmen. `"where"` stellt damit einen Test dar, der für jeden Link auf der Seite ausgeführt wird, um festzustellen, ob die Speculation Rule auf ihn angewendet wird.

Die einfachste Variante gleicht ein einzelnes URL-Muster oder einen einzelnen CSS-Selektor ab:

```json
{ "where": { "href_matches": "/next" } }
```

```json
{ "where": { "selector_matches": ".important-link" } }
```

`"href_matches"` und `"selector_matches"` können auch auf ein Array von Werten gesetzt werden, sodass mehrere URL-Muster oder CSS-Selektoren gleichzeitig abgeglichen werden:

```json
{ "where": { "href_matches": ["/next", "/profile"] } }
```

```json
{ "where": { "selector_matches": [".important-link", "#unique-link"] } }
```

URL-Muster und Selektoren können außerdem Platzhalterzeichen (`*`) enthalten. Dadurch kann ein einzelner Wert mit mehreren URLs übereinstimmen. Das folgende Objekt könnte beispielsweise `user/`, `user/settings`, `user/stats` usw. abgleichen.

```json
{ "where": { "href_matches": "/user/*" } }
```

Auch [Suchparameter (oder Query-Strings)](/de/docs/Web/API/URL/search) können mit `href_matches` berücksichtigt werden. Das folgende Objekt könnte beispielsweise alle Same-Origin-URLs mit einem Suchparameter `category` abgleichen, unabhängig davon, ob dieser der erste oder ein nachfolgender Parameter ist:

```json
{ "where": { "href_matches": "/*\\?*(^|&)category=*" } }
```

Jede Bedingung kann negiert werden, indem sie in eine `"not"`-Bedingung gesetzt wird. Das bedeutet: Wenn ein Link die Bedingung erfüllt, wird die Speculation Rule _nicht_ auf ihn angewendet; erfüllt er sie _nicht_, wird sie angewendet. Im folgenden Beispiel gilt die Regel für alle Links, die _nicht_ mit dem URL-Muster `/logout` übereinstimmen, nicht aber für Links, die `/logout` entsprechen:

```json
{ "where": { "not": { "href_matches": "/logout" } } }
```

#### Mehrere `"where"`-Bedingungen mit `"and"` oder `"or"` kombinieren

Mehrere Bedingungen können innerhalb von `"and"`- oder `"or"`-Bedingungen kombiniert werden. Ihre Werte sind Arrays mit mehreren Bedingungen. Damit eine Speculation Rule auf einen Link angewendet wird, müssen bei `"and"` alle und bei `"or"` mindestens eine dieser Bedingungen erfüllt sein. Mit `"and"` und `"or"` lassen sich Bedingungen über mehrere Ebenen verschachteln; für die Verschachtelungstiefe ist keine Grenze festgelegt.

Es kann hilfreich sein, sich das `"where"`-Objekt als Entsprechung einer `if`-Anweisung vorzustellen. Somit ist

```plain
{ and: [A, B, { or: [C, { not: D }] }] }
```

gleichbedeutend mit

```plain
if (A && B && (C || !D)) {
  apply a speculation rule
}
```

Im folgenden vollständigen Beispiel einer Speculation Rule werden alle Same-Origin-Seiten für Prefetch vorgesehen, außer denen, die bekanntermaßen problematisch sind: die Seite `/logout` und alle Links mit der Klasse `.no-prerender`:

```html
<script type="speculationrules">
  {
    "prefetch": [
      {
        "where": {
          "and": [
            { "href_matches": "/*" },
            { "not": { "href_matches": "/logout" } },
            { "not": { "selector_matches": ".no-prerender" } }
          ]
        }
      }
    ]
  }
</script>
```

> [!NOTE]
> Das obige `where`-Muster umfasst keine Cross-Site-Links. Diese werden für Prefetch unterstützt (sofern der Nutzer für die Zielwebsite keine Cookies gesetzt hat, um Tracking zu verhindern), nicht jedoch für Prerender.

### Beispiel für `"relative_to"`

Bei Regelsätzen, die extern abgerufen werden (also über den Response-Header {{httpheader("Speculation-Rules")}}), werden URLs in Listenregeln und URL-Muster in Dokumentregeln standardmäßig relativ zur URL der externen Textdatei aufgelöst, die sie enthält. Um URLs in einer Listenregel relativ zur Basis-URL des Dokuments aufzulösen, verwenden Sie `"relative_to"` wie folgt:

```json
{
  "urls": ["/home", "/about"],
  "relative_to": "document"
}
```

Bei Dokumentregeln kann `"relative_to"` direkt mit `"href_matches"` kombiniert werden. Die Basis-URL des Dokuments wird dann nur für Muster in dieser bestimmten Bedingung verwendet:

```json
{
  "where": {
    "or": [
      { "href_matches": "/home", "relative_to": "document" },
      { "href_matches": "/about" }
    ]
  }
}
```

Im obigen Beispiel wird nur das erste `"href_matches"` relativ zur Basis-URL des Dokuments abgeglichen.

`relative_to` ist vor allem dann relevant, wenn sich die JSON-Datei mit den Speculation Rules auf einem anderen Origin befindet als das Dokument, auf das sie angewendet werden soll:

1. Wenn sich das Dokument unter `https://example.com/some/subpage.html` und die Regeln unter `https://example.com/resources/rules.json` befinden, entspricht `/home` immer `https://example.com/home` – unabhängig davon, ob `relative_to` auf `document` oder `ruleset` gesetzt ist.

2. Wenn sich das Dokument dagegen unter `https://example.com/some/subpage.html` und die Regeln unter `https://other.example/resources/rules.json` befinden (beispielsweise auf einem Origin eines Drittanbieters oder einem Origin ohne Cookies), gilt:
   - Mit `"relative_to": "document"` entspricht `/home` der URL `https://example.com/home`.
   - Mit `"relative_to": "ruleset"` entspricht `/home` der URL `https://other.example/home`.

   Dies ist der typische Anwendungsfall für `"relative_to"`.

3. Ein weiterer möglicher (aber seltenerer) Anwendungsfall liegt vor, wenn URLs in der Form `home` statt `/home` angegeben werden. Wenn sich das Dokument unter `https://example.com/some/subpage.html` und die Regeln unter `https://example.com/resources/rules.json` befinden, gilt:
   - Mit `"relative_to": "document"` entspricht `home` der URL `https://example.com/some/home`.
   - Mit `"relative_to": "ruleset"` entspricht `home` der URL `https://example.com/resources/home`.

### Beispiel für `"expects_no_vary_search"`

Betrachten Sie die Übersichtsseite eines Nutzerverzeichnisses unter `/users`, an deren URL ein Parameter `id` angehängt wird, um Informationen zu einem bestimmten Nutzer aufzurufen, beispielsweise `/users?id=345`. Ob diese URL für Caching-Zwecke als identisch betrachtet werden sollte, hängt vom Verhalten der Anwendung ab:

1. Wenn der Parameter dazu führt, dass eine vollständig neue Seite mit den Informationen zum angegebenen Nutzer geladen wird, sollte die URL separat zwischengespeichert werden.
2. Wenn der Parameter lediglich den angegebenen Nutzer auf derselben Seite hervorhebt und vielleicht ein ausklappbares Panel mit dessen Daten öffnet, sollte die URL für Caching-Zwecke als identisch betrachtet werden. Dies könnte die Ladeleistung der Nutzerseiten verbessern und lässt sich mit einem {{httpheader("No-Vary-Search")}}-Header mit dem Wert `params=("id")` erreichen.

Welche Auswirkungen hat das auf Speculation Rules? Betrachten Sie den folgenden Code:

```html
<script type="speculationrules">
  {
    "prefetch": [
      {
        "urls": ["/users"]
      }
    ]
  }
</script>
<a href="/users?id=345">User Bob</a>
```

Was geschieht in diesem Fall, wenn der Nutzer eine Navigation zu `/users?id=345` beginnt, bevor die Header des Prefetch für `/users` eingegangen sind? Zu diesem Zeitpunkt weiß der Browser noch nicht, welcher `No-Vary-Search`-Wert gegebenenfalls geliefert wird. Wenn kein `No-Vary-Search`-Wert gesetzt wäre und sich die Anwendung eher wie in Option 1 oben verhielte, wäre der Prefetch nutzlos und der Browser müsste die separate Seite `/users?id=345` von Grund auf abrufen.

Um dies zu vermeiden, können wir angeben, welchen `No-Vary-Search`-Wert der Autor der Seite erwartet. Eine Speculation Rule kann ein Feld `"expects_no_vary_search"` enthalten, dessen Wert ein String mit der Darstellung des erwarteten Header-Werts ist:

```html
<script type="speculationrules">
  {
    "prefetch": [
      {
        "urls": ["/users"],
        "expects_no_vary_search": "params=(\"id\")"
      }
    ]
  }
</script>
<a href="/users?id=345">User Bob</a>
```

Dies zeigt an, dass vom Server das unter Option 2 beschriebene Verhalten erwartet wird. Beginnt eine Navigation, während ein Prefetch für `/users` läuft, weiß der Browser dadurch, dass er auf den Prefetch warten kann, statt sofort einen weiteren Abruf für `/users?id=345` zu starten.

Je nach verwendetem Muster können auch Dokumentregeln zusammen mit `"expects_no_vary_search"` verwendet werden. Beispielsweise im folgenden Fall:

```html
<script type="speculationrules">
  {
    "prefetch": [
      {
        "where": { "href_matches": "/users?id=*" },
        "expects_no_vary_search": "params=(\"id\")"
      }
    ]
  }
</script>
<a href="/users?id=012">User Bill</a>
<a href="/users?id=345">User Bob</a>
<a href="/users?id=678">User Ben</a>
```

Wenn der Mauszeiger über einen Link bewegt wird, beginnt der Browser, genau diesen Link per Prefetch abzurufen.

Bewegt der Nutzer den Mauszeiger über einen anderen Link, bevor der Prefetch abgeschlossen ist, teilt das `expects_no_vary_search`-Muster dem Browser mit, dass er den laufenden Prefetch nicht abbrechen muss. Denn in diesem Zusammenhang (und für Caching-Zwecke) verweisen alle `/users`-URLs mit Werten für den URL-Parameter `id` effektiv auf dieselbe Seite.

> [!WARNING]
> Bei der Verwendung von Prerender mit `No-Vary-Search` ist besondere Vorsicht geboten, da die Seite zunächst mit anderen URL-Parametern vorab gerendert werden kann. `No-Vary-Search` wird für URL-Parameter verwendet, bei denen der Server dieselbe Ressource liefert, die aber clientseitig aus verschiedenen Gründen genutzt werden (clientseitiges Rendering, UTM-Parameter für Analysen usw.). Da das erste Vorabrendern mit anderen URL-Parametern erfolgen kann, sollte Code, der von diesen Parametern abhängt, erst nach der Aktivierung der vorab gerenderten Seite ausgeführt werden.

Mehrere Parameter können als durch Leerzeichen getrenntes Array angegeben werden:

```html
<script type="speculationrules">
  {
    "prefetch": [
      {
        "where": { "href_matches": "/users?id=*" },
        "expects_no_vary_search": "params=(\"id\" \"order\" \"lang\")"
      }
    ]
  }
</script>
```

> [!NOTE]
> Da es sich um ein [strukturiertes Feld](https://www.rfc-editor.org/info/rfc8941/) handelt, sollten die Parameter – wie oben gezeigt – durch Leerzeichen getrennte Strings in Anführungszeichen sein und nicht durch Kommas getrennt, wie Entwickler es möglicherweise eher gewohnt sind.

### Beispiel für `eagerness`

Der folgende Satz von Dokumentregeln zeigt, wie Sie mit `eagerness` angeben können, wie früh der Browser die jeweiligen Gruppen übereinstimmender Links vorab rendern soll.

```html
<script type="speculationrules">
  {
    "prerender": [
      {
        "where": { "href_matches": "/*" },
        "eagerness": "conservative"
      },
      {
        "where": { "selector_matches": ".product-link" },
        "eagerness": "eager"
      }
    ]
  }
</script>
```

Hier geben wir Folgendes vor:

- Alle Same-Site-Links im Dokument sollen zurückhaltend vorab gerendert werden (also wenn der Nutzer beginnt, sie zu aktivieren).
- Alle Produktlinks im Dokument (hier Links mit einer `class` von `.product-link`) sollen frühzeitig vorab gerendert werden (also sobald sich ein Anzeichen dafür zeigt, dass der Nutzer zu ihnen navigieren könnte).

> [!NOTE]
> Die Auswirkungen der `eagerness`-Einstellungen sind für Listenregeln weniger nützlich. Standardmäßig werden URLs aus Listenregeln sofort per Prefetch abgerufen oder vorab gerendert, sobald die Regeln verarbeitet wurden. Das entspricht dem erwarteten Verhalten: Diese Regeln dienen dazu, URLs mit hoher Priorität ausdrücklich aufzulisten, damit sie möglichst schnell verfügbar sind. Deshalb hat `eager` in aktuellen Implementierungen dieselbe Wirkung wie `immediate`. Niedrigere `eagerness`-Werte sind für Prefetch und Prerender bei der Interaktion mit Links gedacht. In solchen Fällen werden Sie die Links auf der Seite eher mithilfe von Dokumentregeln ermitteln.

### Beispiel für `tag`

Ein `tag` kann auf der obersten Ebene eingefügt werden, um den gesamten Regelsatz zu kennzeichnen:

```html
<script type="speculationrules">
  {
    "tag": "my-rules",
    "prerender": [
      {
        "where": { "href_matches": "/*" },
        "eagerness": "conservative"
      }
    ]
  }
</script>
```

Oder um einzelne Regeln zu kennzeichnen:

```html
<script type="speculationrules">
  {
    "prefetch": [
      {
        "tag": "my-prefetch-rule",
        "urls": ["next.html"]
      }
    ],
    "prerender": [
      {
        "tag": "my-prerender-rule",
        "urls": ["next2.html"]
      }
    ]
  }
</script>
```

Weitere Beispiele finden Sie unter {{HTTPHeader("Sec-Speculation-Tags")}}.

### Suchformularübermittlungen vorab rendern

Dieses Beispiel zeigt, wie Sie die Ergebnisseite eines Suchformulars für häufige Suchbegriffe vorab rendern können. Dadurch kann sich die Wartezeit auf Ergebnisse verkürzen.

Wir beginnen mit einem typischen Suchformular:

```html
<form action="/search.html" method="get">
  <label for="site-search">Search the site:</label>
  <input type="search" id="site-search" name="q" />
  <button>Search</button>
</form>
```

Um die Ergebnisseiten für häufige Suchbegriffe vorab zu rendern, geben Sie für jeden Begriff eine URL an und setzen `"form_submission"` auf `true`:

```html
<script type="speculationrules">
  {
    "prerender": [
      {
        "urls": [
          "/search.html?q=cats",
          "/search.html?q=dogs",
          "/search.html?q=badgers"
        ],
        "form_submission": true
      }
    ]
  }
</script>
```

Wenn der Nutzer nach „cats“ sucht, aktiviert der Browser die vorab gerenderte Seite `/search.html?q=cats`, die nahezu sofort erscheint.

#### Dynamische Regeln für Formularübermittlungen

Eine statische Liste hilft nur bei Begriffen, die Sie im Voraus kennen. Stattdessen können Sie mit einem `input`-Event-Handler eine Regel für die aktuelle Eingabe des Nutzers hinzufügen:

```js
const input = document.getElementById("site-search");
let timer;
let rulesScript;

input.addEventListener("input", () => {
  clearTimeout(timer);
  timer = setTimeout(() => {
    // Remove the previous rule, including when the input has been emptied
    rulesScript?.remove();
    rulesScript = undefined;

    // Don't trim: the prerendered URL must exactly match the submitted URL
    const term = input.value;
    if (!term.trim()) return;

    const rules = {
      prerender: [
        {
          urls: [`/search.html?${new URLSearchParams({ q: term })}`],
          form_submission: true,
        },
      ],
    };

    rulesScript = document.createElement("script");
    rulesScript.type = "speculationrules";
    rulesScript.textContent = JSON.stringify(rules);
    document.head.append(rulesScript);
  }, 500);
});
```

### Beispiel für `target_hint`

Mit `target_hint` kann angegeben werden, in welchem Zielfenster passende vorab gerenderte Seiten geöffnet werden sollen:

```html
<script type="speculationrules">
  {
    "tag": "my-rules",
    "prerender": [
      {
        "eagerness": "eager",
        "target_hint": "_blank",
        "urls": ["page2.html"]
      }
    ]
  }
</script>
```

Die obigen Regeln ermöglichen es, die folgenden Links korrekt für ihre jeweiligen Ziele vorab zu rendern:

```html
<a href="page1.html">Open link in this window</a>
<a target="_blank" href="page2.html">Open link in new window</a>
```

`target_hint` wird nur für Listenregeln benötigt, die `urls` verwenden.
Für Dokumentregeln (die `where` verwenden) ist es nicht erforderlich, da sich das Ziel dort aus dem Attribut `target` des Link-Elements `<a>` ermitteln lässt.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Seiten in Chrome für sofortige Navigationen vorab rendern](https://developer.chrome.com/docs/web-platform/prerender-pages) auf developer.chrome.com
- [Spekulatives Laden](/de/docs/Web/Performance/Guides/Speculative_loading)
- [Speculation Rules API](/de/docs/Web/API/Speculation_Rules_API)
