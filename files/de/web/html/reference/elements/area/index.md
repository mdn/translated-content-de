---
title: HTML-Element `<area>` für Bereiche in Imagemaps
short-title: <area>
slug: Web/HTML/Reference/Elements/area
l10n:
  sourceCommit: 4c49a3a8522efd16ed41d9e1852ca932e15c6a87
---

Das **`<area>`**-Element von [HTML](/de/docs/Web/HTML) definiert einen Bereich innerhalb einer Imagemap mit vordefinierten anklickbaren Bereichen. Eine _Imagemap_ ermöglicht es, geometrische Bereiche eines Bildes mit {{Glossary("Hyperlink", "Hyperlinks")}} zu verknüpfen.

Dieses Element wird nur innerhalb eines {{HTMLElement("map")}}-Elements verwendet.

{{InteractiveExample("HTML Demo: &lt;area&gt;", "tabbed-taller")}}

```html interactive-example
<map name="infographic">
  <area
    shape="poly"
    coords="129,0,260,95,129,138"
    href="https://developer.mozilla.org/docs/Web/HTTP"
    alt="HTTP" />
  <area
    shape="poly"
    coords="260,96,209,249,130,138"
    href="https://developer.mozilla.org/docs/Web/HTML"
    alt="HTML" />
  <area
    shape="poly"
    coords="209,249,49,249,130,139"
    href="https://developer.mozilla.org/docs/Web/JavaScript"
    alt="JavaScript" />
  <area
    shape="poly"
    coords="48,249,0,96,129,138"
    href="https://developer.mozilla.org/docs/Web/API"
    alt="Web APIs" />
  <area
    shape="poly"
    coords="0,95,128,0,128,137"
    href="https://developer.mozilla.org/docs/Web/CSS"
    alt="CSS" />
</map>
<img
  usemap="#infographic"
  src="/shared-assets/images/examples/mdn-info.png"
  alt="MDN infographic" />
```

```css interactive-example
img {
  display: block;
  margin: 0 auto;
  width: 260px;
  height: 260px;
}
```

## Attribute

Zu den Attributen dieses Elements gehören die [globalen Attribute](/de/docs/Web/HTML/Reference/Global_attributes).

- `alt`
  - : Ein alternativer Text, der in Browsern angezeigt wird, die keine Bilder darstellen.
    Der Text sollte so formuliert sein, dass er Nutzern dieselbe Auswahl bietet wie das Bild, wenn es ohne den alternativen Text angezeigt wird.
    Dieses Attribut ist nur erforderlich, wenn das Attribut [`href`](#href) verwendet wird.
- `coords`
  - : Das Attribut `coords` legt die Koordinaten für Größe, Form und Position eines `<area>` anhand des Attributs [`shape`](#shape) fest.
    Dieses Attribut darf nicht verwendet werden, wenn `shape` auf `default` gesetzt ist.
    - `rect`: Der Wert lautet `x1,y1,x2,y2`.
      Er gibt die Koordinaten der linken oberen und der rechten unteren Ecke des Rechtecks an.
      Beispielsweise sind in `<area shape="rect" coords="0,0,253,27" href="#" target="_blank" alt="Mozilla">` die Koordinaten `0,0` und `253,27` angegeben. Sie bezeichnen die linke obere beziehungsweise die rechte untere Ecke des Rechtecks.
    - `circle`: Der Wert lautet `x,y,radius`. Er gibt die Koordinaten des Kreismittelpunkts und den Radius an.
      Beispiel: `<area shape="circle" coords="130,136,60" href="#" target="_blank" alt="MDN">`
    - `poly`: Der Wert lautet `x1,y1,x2,y2,..,xn,yn`. Er gibt die Koordinaten der Eckpunkte des Polygons an.
      Wenn das erste und das letzte Koordinatenpaar nicht übereinstimmen, ergänzt der Browser das letzte Koordinatenpaar, um das Polygon zu schließen.

    Die Werte sind Zahlen in CSS-Pixeln. Unser [Formgenerator](/de/docs/Web/CSS/Guides/Shapes/Shape_generator) kann Ihnen helfen, die `coords`-Syntax zu erzeugen, indem Sie Punkte auf einem von Ihnen hochgeladenen Bild auswählen.

- `download`
  - : Falls dieses Attribut vorhanden ist, gibt es an, dass die verknüpfte Ressource heruntergeladen und nicht im Browser angezeigt werden soll.
    Eine vollständige Beschreibung des Attributs [`download`](/de/docs/Web/HTML/Reference/Elements/a#download) finden Sie unter {{HTMLElement("a")}}.
- `href`
  - : Das Ziel des Hyperlinks für den Bereich.
    Sein Wert ist eine gültige URL.
    Dieses Attribut kann weggelassen werden. In diesem Fall stellt das `<area>`-Element keinen Hyperlink dar.
- `hreflang` {{experimental_inline}}
  - : Die Sprache der verknüpften Ressource als {{Glossary("BCP_47_language_tag", "BCP-47-Sprachtag")}}.
    Browser berücksichtigen es nicht, aber Skripte und andere Werkzeuge können es auslesen, um Lesern die Sprache der verknüpften Ressource mitzuteilen.
    Setzen Sie dieses Attribut nur, wenn auch das Attribut [`href`](#href) vorhanden ist.
- `interestfor` {{experimental_inline}} {{non-standard_inline}}
  - : Definiert das `<area>`-Element als **Interest Invoker**. Sein Wert ist die `id` des Zielelements, das auf irgendeine Weise beeinflusst wird – normalerweise indem es ein- oder ausgeblendet wird –, wenn Interesse am Invoker-Element entsteht oder verloren geht (beispielsweise wenn der Mauszeiger darüberbewegt oder davon entfernt wird oder das Element den Fokus erhält oder verliert). Weitere Einzelheiten und Beispiele finden Sie unter [Interest Invokers verwenden](/de/docs/Web/API/Popover_API/Using_interest_invokers).
- `ping`
  - : Enthält eine durch Leerzeichen getrennte Liste von URLs, an die der Browser im Hintergrund {{HTTPMethod("POST")}}-Anfragen mit dem Inhalt `PING` sendet, wenn dem Hyperlink gefolgt wird.
    Wird üblicherweise für Tracking verwendet.
- `referrerpolicy`
  - : Eine Zeichenfolge, die angibt, welcher Referrer beim Abrufen der Ressource verwendet wird:
    - `no-referrer`: Der Header {{HTTPHeader("Referer")}} wird nicht gesendet.
    - `no-referrer-when-downgrade`: Der Header {{HTTPHeader("Referer")}} wird nicht an {{Glossary("origin", "Origins")}} ohne {{Glossary("TLS", "TLS")}} ({{Glossary("HTTPS", "HTTPS")}}) gesendet.
    - `origin`: Der gesendete Referrer wird auf die Origin der verweisenden Seite beschränkt: ihr [Schema](/de/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL), ihren {{Glossary("host", "Host")}} und ihren {{Glossary("port", "Port")}}.
    - `origin-when-cross-origin`: Der an andere Origins gesendete Referrer wird auf Schema, Host und Port beschränkt. Bei Navigationen innerhalb derselben Origin wird weiterhin der Pfad übermittelt.
    - `same-origin`: Bei Anfragen innerhalb {{Glossary("Same-origin_policy", "derselben Origin")}} wird ein Referrer gesendet; Cross-Origin-Anfragen enthalten dagegen keine Referrer-Informationen.
    - `strict-origin`: Die Origin des Dokuments wird nur dann als Referrer gesendet, wenn das Sicherheitsniveau des Protokolls gleich bleibt (HTTPS→HTTPS), nicht jedoch an ein weniger sicheres Ziel (HTTPS→HTTP).
    - `strict-origin-when-cross-origin` (Standard): Bei einer Anfrage innerhalb derselben Origin wird eine vollständige URL gesendet. Wenn das Sicherheitsniveau des Protokolls gleich bleibt (HTTPS→HTTPS), wird nur die Origin gesendet. An ein weniger sicheres Ziel (HTTPS→HTTP) wird kein Header gesendet.
    - `unsafe-url`: Der Referrer enthält die Origin _und_ den Pfad (aber nicht das [Fragment](/de/docs/Web/API/HTMLAnchorElement/hash), das [Passwort](/de/docs/Web/API/HTMLAnchorElement/password) oder den [Benutzernamen](/de/docs/Web/API/HTMLAnchorElement/username)).
      **Dieser Wert ist unsicher**, da er Origins und Pfade TLS-geschützter Ressourcen an unsichere Origins weitergibt.

- [`rel`](/de/docs/Web/HTML/Reference/Attributes/rel)
  - : Bei Ankern mit dem Attribut [`href`](#href) gibt dieses Attribut die Beziehung zwischen dem Linkziel und dem Link an.
    Der Wert ist eine durch Leerzeichen getrennte Liste von Linktypen.
    Die Werte und ihre Semantik werden von einer zuständigen Stelle registriert und können für den Autor des Dokuments von Bedeutung sein.
    Wenn keine andere Beziehung angegeben ist, ist die Standardbeziehung leer. Verwenden Sie dieses Attribut nur, wenn das Attribut [`href`](#href) vorhanden ist.
- `shape`
  - : Die Form des zugehörigen anklickbaren Bereichs. Die HTML-Spezifikationen definieren die Werte `rect` für einen rechteckigen Bereich, `circle` für einen kreisförmigen Bereich, `poly` für ein Polygon und `default` für den gesamten Bereich außerhalb der definierten Formen.
- `target`
  - : Ein Schlüsselwort oder ein vom Autor festgelegter Name des {{Glossary("browsing_context", "Browsing Contexts")}}, in dem die verknüpfte Ressource angezeigt wird.
    Die folgenden Schlüsselwörter haben eine besondere Bedeutung:
    - `_self` (Standard): Zeigt die Ressource im aktuellen Browsing Context an.
    - `_blank`: Zeigt die Ressource in einem neuen, unbenannten Browsing Context an.
    - `_parent`: Zeigt die Ressource im übergeordneten Browsing Context des aktuellen Contexts an, wenn sich die aktuelle Seite in einem Frame befindet.
      Gibt es keinen übergeordneten Context, verhält sich der Wert wie `_self`.
    - `_top`: Zeigt die Ressource im obersten Browsing Context an (dem Vorfahren des aktuellen Browsing Contexts, der keinen übergeordneten Context hat).
      Gibt es keinen übergeordneten Context, verhält sich der Wert wie `_self`.

    Verwenden Sie dieses Attribut nur, wenn das Attribut [`href`](#href) vorhanden ist.

    > [!NOTE]
    > Wenn Sie `target="_blank"` für `<area>`-Elemente setzen, ergibt sich implizit dasselbe `rel`-Verhalten wie bei [`rel="noopener"`](/de/docs/Web/HTML/Reference/Attributes/rel/noopener): `window.opener` wird nicht gesetzt. Informationen zur Unterstützung finden Sie unter [Browser-Kompatibilität](#browser-kompatibilität).

- `type` {{experimental_inline}}
  - : Gibt mit einem {{Glossary("MIME_type", "MIME-Typ")}}, beispielsweise `application/pdf`, einen Hinweis auf das Format der verknüpften URL.
    Browser berücksichtigen es nicht, aber Skripte und andere Werkzeuge können es auslesen, um Lesern mitzuteilen, welche Art von Datei der Link öffnet.
    Setzen Sie dieses Attribut nur, wenn auch das Attribut [`href`](#href) vorhanden ist.

## Beispiele

### Bild mit anklickbaren Bereichen

```html
<map name="primary">
  <area
    shape="circle"
    coords="75,75,75"
    href="left.html"
    alt="Click to go Left" />
  <area
    shape="circle"
    coords="275,75,75"
    href="right.html"
    alt="Click to go Right" />
</map>
<img
  usemap="#primary"
  src="https://dummyimage.com/350x150"
  alt="350 x 150 pic" />
```

{{ EmbedLiveSample('Image with clickable areas', 360, 160) }}

## Technische Zusammenfassung

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">
        <a href="/de/docs/Web/HTML/Guides/Content_categories">Inhaltskategorien</a>
      </th>
      <td>
        <a href="/de/docs/Web/HTML/Guides/Content_categories#flow_content">Flow content</a>,
        <a href="/de/docs/Web/HTML/Guides/Content_categories#phrasing_content">phrasing content</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Erlaubter Inhalt</th>
      <td>Keiner; es ist ein {{Glossary("void_element", "leeres Element")}}.</td>
    </tr>
    <tr>
      <th scope="row">Weglassen von Tags</th>
      <td>Ein Start-Tag ist erforderlich; ein End-Tag darf nicht vorhanden sein.</td>
    </tr>
    <tr>
      <th scope="row">Erlaubte Elternelemente</th>
      <td>
        Jedes Element, das <a href="/de/docs/Web/HTML/Guides/Content_categories#phrasing_content">phrasing content</a> akzeptiert. Das <code>&#x3C;area></code>-Element muss {{HTMLElement("map")}} als Vorfahren haben; dieses muss jedoch nicht das direkte Elternelement sein.
      </td>
    </tr>
    <tr>
      <th scope="row">Implizite ARIA-Rolle</th>
      <td>
        <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/link_role"><code>link</code></a>, wenn das Attribut <a href="#href"><code>href</code></a> vorhanden ist, andernfalls
        <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/generic_role"><code>generic</code></a>
      </td>
    </tr>
    <tr>
      <th scope="row">Erlaubte ARIA-Rollen</th>
      <td>Kein <code>role</code> erlaubt</td>
    </tr>
    <tr>
      <th scope="row">DOM-Schnittstelle</th>
      <td>[`HTMLAreaElement`](/de/docs/Web/API/HTMLAreaElement)</td>
    </tr>
  </tbody>
</table>

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
