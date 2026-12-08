---
title: HTML-Attributwert `<script type="speculationrules">`
short-title: speculationrules
slug: Web/HTML/Reference/Elements/script/type/speculationrules
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

Der Wert **`speculationrules`** des Attributs [`type`](/de/docs/Web/HTML/Reference/Elements/script/type) des [Elements `<script>`](/de/docs/Web/HTML/Reference/Elements/script) gibt an, dass der Inhalt des Elements Spekulationsregeln enthält.

Spekulationsregeln haben die Form einer JSON-Struktur, die festlegt, welche Ressourcen der Browser vorab abrufen oder vorab rendern soll. Dies ist Teil der [Speculation Rules API](/de/docs/Web/API/Speculation_Rules_API).

> [!NOTE]
> Spekulationsregeln können auch in externen Textdateien definiert werden, auf die der HTTP-Header {{httpheader("Speculation-Rules")}} verweist. Dabei wird dieselbe [unten beschriebene JSON-Darstellung](#json-darstellung_von_spekulationsregeln) verwendet. Ein HTTP-Header ist nützlich, wenn Entwickler das Dokument selbst nicht direkt ändern können.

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
  - : Die Definition der Spekulationsregeln ist kein gültiges JSON-Objekt.

## Beschreibung

Ein Element `<script type="speculationrules">` muss eine gültige JSON-Struktur enthalten, die Spekulationsregeln definiert. Die folgenden Beispiele zeigen getrennte Regeln für Prefetching und Prerendering:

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

### JSON-Darstellung von Spekulationsregeln

Die JSON-Struktur enthält auf oberster Ebene ein oder mehrere Felder, von denen jedes eine Aktion zur Definition von Spekulationsregeln repräsentiert. Derzeit werden folgende Aktionen unterstützt:

- `"prefetch"` {{optional_inline}}
  - : Regeln für mögliche künftige Navigationen, bei denen der Antworttext des zugehörigen Dokuments vorab heruntergeladen werden soll. Wird später zu einem dieser Dokumente navigiert, kann dies die Leistung erheblich verbessern. Beachten Sie, dass keine der von der Seite referenzierten Unterressourcen heruntergeladen wird.
- `"prerender"` {{optional_inline}} {{experimental_inline}}
  - : Regeln für mögliche künftige Navigationen, bei denen die zugehörigen Dokumente vollständig heruntergeladen, gerendert und in einem unsichtbaren Tab geladen werden sollen. Dazu gehören das Laden aller Unterressourcen, die Ausführung des gesamten JavaScript sowie das Laden von Unterressourcen und das Abrufen von Daten, die durch JavaScript angestoßen werden. Wird später zu einem dieser Dokumente navigiert, erfolgt die Navigation unmittelbar, was die Leistung erheblich verbessert.

> [!NOTE]
> Ausführliche Informationen zur effektiven Verwendung von Prefetching und Prerendering finden Sie auf der Hauptseite der [Speculation Rules API](/de/docs/Web/API/Speculation_Rules_API).

Jedes Aktionsfeld enthält ein Array mit einem oder mehreren Objekten. Jedes Objekt enthält eine einzelne Regel, die eine Gruppe von URLs und zugehörige Parameter definiert.

Jedes Objekt kann die folgenden Eigenschaften enthalten:

- `"source"`
  - : Ein String, der die Quelle der URLs angibt, für die die Regel gilt. Die Angabe ist optional, da sich der Wert immer aus anderen Eigenschaften ableiten lässt.

    Mögliche Werte sind:
    - `"document"`
      - : Gibt an, dass die URLs aus Navigationslinks im zugehörigen Dokument ermittelt werden (definiert durch die Elemente {{htmlelement("a")}} und {{htmlelement("area")}}), und zwar anhand der Bedingungen eines `"where"`-Schlüssels. Da ein `"where"`-Schlüssel `"source": "document"` impliziert, ist die Angabe optional.
    - `"list"`
      - : Gibt an, dass die URLs aus einer Liste stammen, die im Schlüssel `"urls"` angegeben ist. Da ein `"urls"`-Schlüssel `"source": "list"` impliziert, ist die Angabe optional.

- `"urls"`
  - : Ein Array von Strings, das eine Liste von URLs enthält, auf die die Regel angewendet werden soll. Die URLs können absolut oder relativ sein. Relative URLs werden relativ zur Basis-URL des Dokuments aufgelöst (wenn die Regel direkt im Dokument steht) oder relativ zur URL der externen Ressource (wenn die Regel extern abgerufen wird). `"urls"` und `"where"` können nicht in derselben Regel festgelegt werden.

- `"where"`
  - : Ein Objekt mit den Bedingungen, anhand derer die Regel mit URLs im zugehörigen Dokument abgeglichen wird. Das `"where"`-Objekt stellt damit eine Prüfung dar, die für jeden Link auf der Seite durchgeführt wird, um festzustellen, ob die Spekulationsregel für ihn gilt. `"where"` und `"urls"` können nicht in derselben Regel festgelegt werden.

    Dieses Objekt kann genau eine der folgenden Eigenschaften enthalten:
    - `"href_matches"`
      - : Ein String mit einem URL-Muster oder ein Array mit mehreren URL-Muster-Strings gemäß der [Syntax der URL Pattern API](/de/docs/Web/API/URL_Pattern_API). Die Regel wird auf Links im Dokument angewendet, deren URLs mit dem oder den Mustern übereinstimmen.
    - `"relative_to"`
      - : Gibt bei einer `"href_matches"`-Bedingung an, relativ wozu der Abgleich erfolgen soll. Dies funktioniert genauso wie der [`"relative_to"`-Schlüssel auf Regelebene](#relative_to_2), betrifft jedoch nur eine einzelne `"href_matches"`-Bedingung innerhalb eines `"where"`-Schlüssels.
    - `"selector_matches"`
      - : Ein String mit einem [CSS-Selektor](/de/docs/Web/CSS/Guides/Selectors) oder ein Array mit mehreren CSS-Selektoren. Die Regel wird auf Links im Dokument angewendet, auf die diese Selektoren zutreffen.
    - `"and"`
      - : Ein Array mit einem oder mehreren Objekten, die Bedingungen enthalten (`"href_matches"`, `"selector_matches"`, `"and"`, `"not"` oder `"or"`). Alle Bedingungen müssen zutreffen, damit die Regel angewendet wird.
    - `"not"`
      - : Ein Objekt mit einer Bedingung (`"href_matches"`, `"selector_matches"`, `"and"`, `"not"` oder `"or"`). Trifft die Bedingung zu, wird die Regel _nicht_ angewendet. Auf alle Links, auf die die Bedingung _nicht_ zutrifft, wird die Regel angewendet.
    - `"or"`
      - : Ein Array mit einem oder mehreren Objekten, die Bedingungen enthalten (`"href_matches"`, `"selector_matches"`, `"and"`, `"not"` oder `"or"`). Es genügt, wenn eine der Bedingungen zutrifft, damit die Regel angewendet wird.

    `"where"`-Bedingungen können über mehrere Ebenen verschachtelt werden, um komplexe Bedingungen zu erstellen. Alternativ können Sie sie auf separate Regeln aufteilen, um die einzelnen Regeln einfach zu halten. Weitere Erläuterungen und Anwendungsbeispiele finden Sie in den [Beispielen zur `"where"`-Syntax](#where_syntax_examples).

- `"eagerness"`
  - : Ein String, der dem Browser einen Hinweis gibt, wie früh er Linkziele vorab abrufen oder rendern soll, um Leistungsvorteile und Ressourcenverbrauch gegeneinander abzuwägen. Mögliche Werte sind:
    - `"immediate"`
      - : Der Autor geht davon aus, dass dem Link sehr wahrscheinlich gefolgt wird und/oder das Abrufen des Dokuments viel Zeit in Anspruch nehmen kann. Prefetching oder Prerendering sollte so bald wie möglich beginnen, vorbehaltlich Faktoren wie Benutzereinstellungen und Ressourcenbeschränkungen.
    - `"eager"`
      - : Der Autor möchte für eine große Zahl möglicher Navigationen möglichst früh Prefetching oder Prerendering durchführen. Es sollte bereits bei einem schwachen Hinweis beginnen, dass einem Link gefolgt werden könnte. Beispielsweise könnte der Benutzer den Mauszeiger in Richtung des Links bewegen, kurz mit der Maus darauf verweilen oder ihn fokussieren oder beim Scrollen anhalten, während der Link gut sichtbar ist.
    - `"moderate"`
      - : Der Autor möchte ein Gleichgewicht zwischen `eager` und `conservative` erreichen. Prefetching oder Prerendering sollte beginnen, wenn es einen hinreichenden Hinweis darauf gibt, dass der Benutzer dem Link in naher Zukunft folgen wird. Beispielsweise könnte der Benutzer einen Link in den sichtbaren Bereich scrollen und eine Weile mit der Maus darauf verweilen oder ihn fokussieren.
    - `"conservative"`
      - : Der Autor möchte einen gewissen Nutzen aus dem spekulativen Laden ziehen und dafür nur einen geringen zusätzlichen Ressourcenverbrauch in Kauf nehmen. Prefetching oder Prerendering sollte erst beginnen, wenn der Benutzer anfängt, auf den Link zu klicken, beispielsweise bei [`mousedown`](/de/docs/Web/API/Element/mousedown_event) oder [`pointerdown`](/de/docs/Web/API/Element/pointerdown_event).

    Wenn `"eagerness"` nicht ausdrücklich angegeben ist, verwenden Listenregeln (`"urls"`) standardmäßig `immediate` und Dokumentregeln (`"where"`) standardmäßig `conservative`. Der Browser berücksichtigt diesen Hinweis zusammen mit seinen eigenen Heuristiken. Daher kann er einen Link auswählen, für den der Autor eine geringere Eagerness angegeben hat als für einen anderen, wenn er ihn für die bessere Wahl hält.

- `"expects_no_vary_search"` {{experimental_inline}}
  - : Ein String, der dem Browser einen Hinweis darauf gibt, welcher Wert des Headers {{httpheader("No-Vary-Search")}} in Antworten für Dokumente gesetzt sein wird, für die er Prefetch- oder Prerender-Anfragen sendet. Der Browser kann damit im Voraus entscheiden, ob es sinnvoller ist, den Abschluss eines bereits laufenden Prefetchings oder Prerenderings abzuwarten oder bei Übereinstimmung mit der Spekulationsregel eine neue Abrufanfrage zu starten. Weitere Erläuterungen finden Sie im [Beispiel zu `"expects_no_vary_search"`](#expects_no_vary_search_example).

- `"form_submission"` {{experimental_inline}} {{non-standard_inline}}
  - : Ein boolescher Wert.
    Bei `true` werden passende URLs für eine Navigation durch das Absenden eines Formulars vorab gerendert.
    Der Standardwert ist `false`. In diesem Fall kann das Absenden eines Formulars die vorab gerenderte Seite nicht aktivieren.
    Beachten Sie, dass bei einer gewöhnlichen Navigation zur selben URL, etwa durch einen Klick auf einen Link, die vorab gerenderte Seite nicht angezeigt wird.

    Ein typischer Anwendungsfall ist das Prerendering von Ergebnisseiten für Suchanfragen aus einem `GET`-Suchformular, etwa `/search.html?q=cats`. Beispiele finden Sie unter [Prerendering beim Absenden von Suchformularen](#prerendering_beim_absenden_von_suchformularen).

    Wird das Prerendering für das Absenden eines Formulars vorbereitet, gelten dafür auch die Prüfungen des Browsers für Formularübermittlungen.
    Wenn beispielsweise die CSP-Direktive [`form-action`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/form-action) der Seite die Ziel-URL des Formulars blockiert, verschwendet der Browser keine Ressourcen für das Prerendering einer Seite, zu der das Formular nie navigieren kann.

    Für die Verwendung von `"form_submission"` gelten einige Einschränkungen:

    - Das Feld `form_submission` ist nur für `"prerender"`-Aktionen relevant. Enthält eine Regel im `"prefetch"`-Array `"form_submission"`, ignoriert der Browser diese Regel.
    - Prerender-Anfragen verwenden immer {{httpmethod("GET")}}. Beim Absenden eines Formulars mit {{httpmethod("POST")}} an eine passende URL wird die Seite daher normal geladen.

    [`"document"`](#document)-Regeln gleichen nur Links ab. Da die Ziel-URL eines Formulars erst bekannt ist, nachdem der Benutzer das Formular ausgefüllt hat, verwenden Spekulationsregeln für Formularübermittlungen normalerweise [`"list"`](#list)-Regeln, in denen jede URL ausdrücklich angegeben wird.
    Für vorhersehbare Werte wie beliebte Suchbegriffe können Sie die Regel in den HTML-Code der Seite aufnehmen.
    Sie können sie auch mit JavaScript hinzufügen, sobald eine Übermittlung wahrscheinlich erscheint – beispielsweise wenn der Benutzer beim Tippen in ein Suchfeld pausiert oder mit der Maus über der Absenden-Schaltfläche verweilt.
    Der Browser verfügt über keine integrierte Möglichkeit, ein bevorstehendes Absenden eines Formulars zu erkennen. Die Seite entscheidet daher, wann die Regel angewendet wird.

- `"referrer_policy"`
  - : Ein String, der eine bestimmte Referrer-Richtlinie für Anfragen an die in der Regel angegebenen URLs festlegt. Mögliche Werte finden Sie unter [`Referrer-Policy`](/de/docs/Web/HTTP/Reference/Headers/Referrer-Policy). Damit kann die verweisende Seite speziell für die spekulative Anfrage eine strengere Richtlinie festlegen als die Richtlinie, die für die Seite bereits gilt – entweder standardmäßig oder durch `Referrer-Policy`.

    > [!NOTE]
    > Prefetching über Website-Grenzen hinweg erfordert eine Referrer-Richtlinie, die mindestens so streng ist wie der Standardwert `"strict-origin-when-cross-origin"` – also `"strict-origin-when-cross-origin"`, `"same-origin"`, `"strict-origin"` oder `"no-referrer"`. Eine weniger strenge Richtlinie in den Spekulationsregeln überschreibt eine strengere Richtlinie der verweisenden Seite, sofern sie für Anfragen über Website-Grenzen hinweg noch ausreichend streng ist.

    > [!NOTE]
    > Bei Dokumentregeln wird die für den passenden Link angegebene Referrer-Richtlinie verwendet, beispielsweise über das Attribut [`referrerpolicy`](/de/docs/Web/HTML/Reference/Elements/a#referrerpolicy), sofern die Regel keine Richtlinie angibt, die sie überschreibt.

- `"relative_to"`
  - : Ein String, der angibt, relativ wozu URLs beim Abgleich von Links interpretiert werden sollen. Mögliche Werte sind:
    - `document`
      - : URLs werden relativ zu dem Dokument abgeglichen, für das die Spekulationsregeln festgelegt werden.
    - `ruleset`
      - : URLs werden relativ zu der Datei abgeglichen, in der die Regeln angegeben sind. Dies ist der Standardwert.

    Diese Einstellung ist nur für Regeln relevant, die in einer externen Datei definiert sind (angegeben über den Header {{httpheader("Speculation-Rules")}}). Wenn die Regeln direkt in dem Dokument stehen, für das sie gelten (also in einem Inline-Element `<script>`), macht die Einstellung keinen Unterschied.

- `"requires"` {{experimental_inline}}
  - : Ein Array von Strings mit Funktionen, über die der Browser beim Parsen der Regel verfügen muss, damit die Regel auf die angegebenen URLs angewendet wird.

    > [!WARNING]
    > Prefetch-Anfragen schlagen in Browsern, die eine angegebene Anforderung nicht erfüllen können, automatisch fehl – selbst wenn sie die [Speculation Rules API](/de/docs/Web/API/Speculation_Rules_API) unterstützen.

    Mögliche Werte sind:
    - `"anonymous-client-ip-when-cross-origin"`
      - : (Nur für Prefetching) Gibt an, dass die Regel nur dann zutrifft, wenn der User Agent verhindern kann, dass die IP-Adresse des Clients für den Ursprungsserver sichtbar wird, falls eine ursprungsübergreifende Prefetch-Anfrage gesendet wird. Wie dies genau funktioniert, hängt von der Implementierung des Browsers ab. Beispiele:
        - Die Implementierung von Chrome verbirgt die IP-Adresse mithilfe eines Proxys von Google. Daher funktioniert dies standardmäßig nur für Referrer unter Kontrolle von Google (da das Senden der Ziel-URLs an Google in diesem Fall keine zusätzliche Preisgabe privater Informationen darstellt). Auf einer Website, die nicht Google gehört, treffen Regeln mit dieser Anforderung nur auf Benutzer zu, die unter `chrome://settings/preloading` die Option „Enhanced preloading“ aktivieren.
        - Andere Chromium-basierte Browser müssen eigene Lösungen bereitstellen. Es empfiehlt sich, die Funktion in allen Zielbrowsern gründlich zu testen.
        - Eine künftige Implementierung in Safari könnte eine Lösung ähnlich [iCloud Private Relay](https://support.apple.com/en-us/102602) verwenden.
        - Eine künftige Implementierung in Firefox könnte auf dem Produkt [Mozilla VPN](https://www.mozilla.org/en-US/products/vpn/) basieren.

- `"tag"`
  - : Ein String zur Kennzeichnung einer Regel oder eines Regelsatzes. Er wird bei allen von dieser Regel erfassten spekulativen Anfragen in den Anfrage-Header {{HTTPHeader("Sec-Speculation-Tags")}} aufgenommen.

- `"target_hint"` {{experimental_inline}}
  - : Ein String, der angibt, wo die Seite erwartet, dass der vorab gerenderte Inhalt aktiviert wird.
    Die Direktive wird für Prefetch-Spekulationen nicht unterstützt.
    Zulässige Werte sind:
    - `"target_hint": "_blank"`
      - : Vorab gerenderten Inhalt in einer neuen Seite öffnen.
    - `"target_hint": "_self"`
      - : Vorab gerenderten Inhalt auf der aktuellen Seite öffnen.
        Dies ist der Standardwert, wenn keiner angegeben wird.

> [!NOTE]
> Da Spekulationsregeln ein Element `<script>` verwenden, müssen sie in der Direktive [`script-src`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src) der [`Content-Security-Policy`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy) ausdrücklich zugelassen werden, sofern die Website diese Direktive verwendet. Dazu wird der Wert `"inline-speculation-rules"` zusammen mit einer Hash- oder Nonce-Quelle hinzugefügt.

## Beispiele

### Prefetching und Prerendering im selben Regelsatz

Die einfachen Beispiele im Abschnitt „Beschreibung“ definieren getrennte Spekulationsregeln für Prefetching und Prerendering. Beides lässt sich auch in einem einzigen Regelsatz definieren:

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
> Dieser Codeausschnitt zeigt ein Beispiel für eine Listenregel (`"urls"`) und eines für eine Dokumentregel (`"where"`).

### Mehrere Regelsätze

Eine einzelne HTML-Datei darf auch mehrere Regelsätze enthalten:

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

Ebenso sind mehrere Regeln in einem einzigen Regelsatz möglich:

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

### Dynamisches Einfügen von Regeln

Das folgende Beispiel prüft, ob Spekulationsregeln unterstützt werden. Falls ja, fügt es dynamisch mit JavaScript eine Prerender-Spekulationsregel hinzu:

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

### Beispiele zur `"where"`-Syntax

Eine dokumentbasierte Regel enthält die Eigenschaft `"where"`. Ihr Wert ist ein Objekt mit Kriterien, die festlegen, welche Links im Dokument übereinstimmen. `"where"` stellt damit eine Prüfung dar, die für jeden Link auf der Seite durchgeführt wird, um festzustellen, ob die Spekulationsregel für ihn gilt.

Die einfachste Variante gleicht ein einzelnes URL-Muster oder einen einzelnen CSS-Selektor ab:

```json
{ "where": { "href_matches": "/next" } }
```

```json
{ "where": { "selector_matches": ".important-link" } }
```

Für `"href_matches"` und `"selector_matches"` kann auch ein Array von Werten angegeben werden. So lassen sich mehrere URL-Muster oder CSS-Selektoren gleichzeitig abgleichen:

```json
{ "where": { "href_matches": ["/next", "/profile"] } }
```

```json
{ "where": { "selector_matches": [".important-link", "#unique-link"] } }
```

URL-Muster und Selektoren können außerdem Platzhalterzeichen (`*`) enthalten, sodass ein einzelner Wert auf mehrere URLs zutrifft. Das folgende Objekt könnte beispielsweise mit `user/`, `user/settings`, `user/stats` usw. übereinstimmen.

```json
{ "where": { "href_matches": "/user/*" } }
```

Auch [Suchparameter (oder Query-Strings)](/de/docs/Web/API/URL/search) können mit `href_matches` erfasst werden. Das folgende Objekt könnte beispielsweise mit allen URLs desselben Ursprungs übereinstimmen, die einen Suchparameter `category` enthalten – unabhängig davon, ob er der erste oder ein nachfolgender Parameter ist:

```json
{ "where": { "href_matches": "/*\\?*(^|&)category=*" } }
```

Jede Bedingung kann durch Einfügen in eine `"not"`-Bedingung verneint werden. Das bedeutet: Trifft die Bedingung auf einen Link zu, wird die Spekulationsregel _nicht_ angewendet; trifft sie _nicht_ zu, wird sie angewendet. Im folgenden Beispiel gilt die Regel für alle Links, die _nicht_ mit dem URL-Muster `/logout` übereinstimmen, aber nicht für Links, die mit `/logout` übereinstimmen:

```json
{ "where": { "not": { "href_matches": "/logout" } } }
```

#### Mehrere `"where"`-Bedingungen mit `"and"` oder `"or"` kombinieren

Mehrere Bedingungen können innerhalb einer `"and"`- oder `"or"`-Bedingung kombiniert werden. Deren Wert ist jeweils ein Array mit mehreren Bedingungen. Bei `"and"` müssen alle, bei `"or"` muss mindestens eine davon zutreffen, damit die Spekulationsregel für einen Link gilt. Mit `"and"` und `"or"` lassen sich Bedingungen über mehrere Ebenen verschachteln; eine Grenze für die Verschachtelungstiefe ist nicht festgelegt.

Es kann hilfreich sein, sich das `"where"`-Objekt wie eine `if`-Anweisung vorzustellen. Somit ist

```plain
{ and: [A, B, { or: [C, { not: D }] }] }
```

gleichbedeutend mit

```plain
if (A && B && (C || !D)) {
  apply a speculation rule
}
```

Im folgenden vollständigen Beispiel einer Spekulationsregel werden alle Seiten desselben Ursprungs für das Prefetching vorgesehen, mit Ausnahme derjenigen, die bekanntermaßen problematisch sind: die Seite `/logout` und alle Links mit der Klasse `.no-prerender`:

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
> Das obige `where`-Muster umfasst keine Links zu anderen Websites. Solche Links werden für Prefetching unterstützt (sofern der Benutzer für die Zielwebsite keine Cookies gesetzt hat, um Tracking zu verhindern), nicht jedoch für Prerendering.

### Beispiel zu `"relative_to"`

Bei Regelsätzen, die extern abgerufen werden (also über den Antwort-Header {{httpheader("Speculation-Rules")}}), werden URLs in Listenregeln und URL-Muster in Dokumentregeln standardmäßig relativ zur URL der externen Textdatei aufgelöst. Um URLs in einer Listenregel relativ zur Basis-URL des Dokuments aufzulösen, verwenden Sie `"relative_to"` wie folgt:

```json
{
  "urls": ["/home", "/about"],
  "relative_to": "document"
}
```

Bei Dokumentregeln kann `"relative_to"` direkt mit `"href_matches"` kombiniert werden. Dann wird die Basis-URL des Dokuments nur für Muster in dieser bestimmten Bedingung verwendet:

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

`relative_to` ist vor allem dann relevant, wenn die JSON-Datei mit den Spekulationsregeln einen anderen Ursprung hat als das Dokument, auf das sie angewendet werden soll:

1. Befindet sich das Dokument unter `https://example.com/some/subpage.html` und befinden sich die Regeln unter `https://example.com/resources/rules.json`, entspricht `/home` immer `https://example.com/home` – unabhängig davon, ob `relative_to` auf `document` oder `ruleset` gesetzt ist.

2. Befindet sich das Dokument dagegen unter `https://example.com/some/subpage.html` und befinden sich die Regeln unter `https://other.example/resources/rules.json` (beispielsweise bei einem Drittanbieter oder auf einem Ressourcenursprung ohne Cookies), gilt:
   - Mit `"relative_to": "document"` entspricht `/home` der URL `https://example.com/home`.
   - Mit `"relative_to": "ruleset"` entspricht `/home` der URL `https://other.example/home`.

   Dies ist der typische Anwendungsfall für `"relative_to"`.

3. Ein weiterer möglicher, aber seltenerer Anwendungsfall liegt vor, wenn Ihre URLs in der Form `home` statt `/home` angegeben sind. Befindet sich das Dokument unter `https://example.com/some/subpage.html` und befinden sich die Regeln unter `https://example.com/resources/rules.json`, gilt:
   - Mit `"relative_to": "document"` entspricht `home` der URL `https://example.com/some/home`.
   - Mit `"relative_to": "ruleset"` entspricht `home` der URL `https://example.com/resources/home`.

### Beispiel zu `"expects_no_vary_search"`

Betrachten Sie die Startseite eines Benutzerverzeichnisses, `/users`, an deren URL ein Parameter `id` angehängt wird, um Informationen über einen bestimmten Benutzer anzuzeigen, beispielsweise `/users?id=345`. Ob diese URL für das Caching als identisch gelten soll, hängt vom Verhalten der Anwendung ab:

1. Führt der Parameter dazu, dass eine vollständig neue Seite mit den Informationen zum angegebenen Benutzer geladen wird, sollte die URL separat zwischengespeichert werden.
2. Führt der Parameter dazu, dass der angegebene Benutzer auf derselben Seite hervorgehoben und möglicherweise ein ausklappbares Panel mit seinen Daten angezeigt wird, sollte die URL für das Caching als gleichwertig gelten. Dies könnte das Laden der Benutzerseiten beschleunigen und lässt sich mit einem {{httpheader("No-Vary-Search")}}-Header mit dem Wert `params=("id")` erreichen.

Wie wirkt sich das auf Spekulationsregeln aus? Betrachten Sie den folgenden Code:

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

Was geschieht in diesem Fall, wenn der Benutzer eine Navigation zu `/users?id=345` beginnt, bevor die Header für das Prefetching von `/users` eingegangen sind? Zu diesem Zeitpunkt weiß der Browser noch nicht, ob und welcher Wert für `No-Vary-Search` gesetzt wird. Wäre kein `No-Vary-Search`-Wert gesetzt und entspräche das Verhalten der Anwendung eher der obigen Option 1, wäre das Prefetching vergeblich gewesen. Der Browser müsste die separate Seite `/users?id=345` von Grund auf neu abrufen.

Um dies zu vermeiden, können wir einen Hinweis darauf geben, welchen `No-Vary-Search`-Wert der Seitenautor erwartet. Eine Spekulationsregel kann ein Feld `"expects_no_vary_search"` enthalten, dessen Wert eine String-Darstellung des erwarteten Header-Werts ist:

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

Dies zeigt an, dass der Server voraussichtlich das unter Option 2 beschriebene Verhalten bereitstellt. Beginnt eine Navigation, während `/users` noch vorab abgerufen wird, weiß der Browser dadurch, dass er das laufende Prefetching abwarten kann, statt sofort eine weitere Anfrage für `/users?id=345` zu starten.

Je nach verwendetem Muster können auch Dokumentregeln mit `"expects_no_vary_search"` kombiniert werden. Im folgenden Fall beispielsweise:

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

Wenn der Benutzer mit der Maus über einem Link verweilt, beginnt der Browser, genau diesen Link vorab abzurufen.

Verweilt der Benutzer vor Abschluss des Prefetchings mit der Maus über einem anderen Link, zeigt das `expects_no_vary_search`-Muster dem Browser an, dass er das laufende Prefetching nicht abbrechen muss. In diesem Kontext – und für das Caching – verweisen alle `/users`-URLs mit Werten für den URL-Parameter `id` effektiv auf dieselbe Seite.

> [!WARNING]
> Bei der Verwendung von Prerendering mit `No-Vary-Search` ist besondere Vorsicht geboten, da die Seite zunächst mit anderen URL-Parametern vorab gerendert werden kann. `No-Vary-Search` wird für URL-Parameter verwendet, bei denen der Server dieselbe Ressource ausliefert, die der Client jedoch aus verschiedenen Gründen nutzt (clientseitiges Rendering, UTM-Parameter für Analysemessungen usw.). Da das anfängliche Prerendering andere URL-Parameter verwenden kann, sollte Code, der von ihnen abhängt, erst nach der Aktivierung der vorab gerenderten Seite ausgeführt werden.

Mehrere Parameter können als Array mit durch Leerzeichen getrennten Werten angegeben werden:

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
> Da es sich um ein [strukturiertes Feld](https://www.rfc-editor.org/info/rfc8941/) handelt, sollten die Parameter – wie oben gezeigt – in Anführungszeichen stehende, durch Leerzeichen getrennte Strings sein. Sie dürfen nicht durch Kommas getrennt werden, auch wenn Entwickler dies möglicherweise eher gewohnt sind.

### Beispiel zu `eagerness`

Der folgende Satz von Dokumentregeln zeigt, wie `eagerness` verwendet werden kann, um dem Browser Hinweise darauf zu geben, wie früh er die jeweiligen passenden Links vorab rendern soll.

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

Damit geben wir folgende Hinweise:

- Alle im Dokument enthaltenen Links derselben Website sollen konservativ vorab gerendert werden (also dann, wenn der Benutzer beginnt, sie zu aktivieren).
- Produktlinks im Dokument (hier Links mit einer `class` von `.product-link`) sollen frühzeitig vorab gerendert werden (also bereits, wenn der Benutzer eine Bewegung in Richtung einer Navigation zu ihnen macht).

> [!NOTE]
> Bei Listenregeln sind Einstellungen für `eagerness` weniger nützlich. Standardmäßig werden URLs aus Listenregeln sofort vorab abgerufen oder gerendert, sobald die Regeln geparst wurden. Das entspricht dem vorgesehenen Zweck: Listenregeln dienen dazu, URLs mit hoher Priorität ausdrücklich aufzulisten, die möglichst schnell verfügbar sein sollen. Daher hat `eager` in aktuellen Implementierungen dieselbe Wirkung wie `immediate`. Niedrigere `eagerness`-Einstellungen dienen dazu, Prefetching oder Prerendering bei einer Interaktion mit Links zu starten. In solchen Fällen verwenden Sie eher Dokumentregeln, um die Links auf der Seite zu finden.

### Beispiel zu `tag`

Ein `tag` kann auf oberster Ebene eingefügt werden, um den gesamten Regelsatz zu kennzeichnen:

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

Es können auch einzelne Regeln gekennzeichnet werden:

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

### Prerendering beim Absenden von Suchformularen

Dieses Beispiel zeigt, wie Sie die Ergebnisseite eines Suchformulars für beliebte Suchbegriffe vorab rendern können, um die Wartezeit auf Ergebnisse möglicherweise zu verkürzen.

Wir beginnen mit einem typischen Suchformular:

```html
<form action="/search.html" method="get">
  <label for="site-search">Search the site:</label>
  <input type="search" id="site-search" name="q" />
  <button>Search</button>
</form>
```

Um die Ergebnisseiten für beliebte Suchbegriffe vorab zu rendern, listen Sie für jeden Begriff eine URL auf und setzen Sie `"form_submission"` auf `true`:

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

Sucht der Benutzer nach „cats“, aktiviert der Browser die vorab gerenderte Seite `/search.html?q=cats`, die nahezu sofort erscheint.

#### Dynamische Regeln für Formularübermittlungen

Eine statische Liste hilft nur bei Begriffen, die Sie im Voraus vorhersagen. Stattdessen können Sie einen `input`-Event-Handler verwenden, um eine Regel für die aktuelle Eingabe des Benutzers hinzuzufügen:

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

### Beispiel zu `target_hint`

Mit `target_hint` lässt sich das Zielfenster angeben, in dem passende vorab gerenderte Inhalte geöffnet werden:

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

Die obigen Regeln ermöglichen, dass die folgenden Links für ihre jeweiligen Ziele korrekt vorab gerendert werden:

```html
<a href="page1.html">Open link in this window</a>
<a target="_blank" href="page2.html">Open link in new window</a>
```

`target_hint` wird nur für Listenregeln benötigt, die `urls` verwenden.
Für Dokumentregeln (die `where` verwenden) wird es nicht benötigt, da sich das Ziel dort aus dem Attribut `target` des Link-Elements `<a>` ergibt.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Seiten in Chrome für sofortige Navigationen vorab rendern](https://developer.chrome.com/docs/web-platform/prerender-pages) auf developer.chrome.com
- [Spekulatives Laden](/de/docs/Web/Performance/Guides/Speculative_loading)
- [Speculation Rules API](/de/docs/Web/API/Speculation_Rules_API)
