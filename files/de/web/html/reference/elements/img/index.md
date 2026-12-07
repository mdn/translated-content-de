---
title: "`<img>`: HTML-Element zum Einbetten von Bildern"
short-title: <img>
slug: Web/HTML/Reference/Elements/img
l10n:
  sourceCommit: 2eb93d648e77aba083dff71b6a2e3fa115fc41e3
---

Das **`<img>`**-Element von [HTML](/de/docs/Web/HTML) bettet ein Bild in das Dokument ein.

{{InteractiveExample("HTML Demo: &lt;img&gt;", "tabbed-standard")}}

```html interactive-example
<img
  class="fit-picture"
  src="/shared-assets/images/examples/grapefruit-slice.jpg"
  alt="Grapefruit slice atop a pile of other slices" />
```

```css interactive-example
.fit-picture {
  width: 250px;
}
```

## Attribute

Dieses Element unterstützt die [globalen Attribute](/de/docs/Web/HTML/Reference/Global_attributes).

- `alt`
  - : Definiert Text, der das Bild auf der Seite ersetzen kann.

    > [!NOTE]
    > Browser zeigen Bilder nicht immer an. Es gibt verschiedene Situationen, in denen ein Browser Bilder möglicherweise nicht anzeigt, zum Beispiel:
    >
    > - Nichtvisuelle Browser, etwa solche, die von Menschen mit Sehbeeinträchtigungen verwendet werden
    > - Benutzer entscheiden sich gegen die Anzeige von Bildern, etwa um Bandbreite zu sparen oder aus Datenschutzgründen
    > - Das Bild ist ungültig oder hat einen [nicht unterstützten Typ](/de/docs/Web/Media/Guides/Formats/Image_types)
    >
    > In diesen Fällen kann der Browser das Bild durch den Text im `alt`-Attribut des Elements ersetzen. Geben Sie deshalb und aus weiteren Gründen nach Möglichkeit immer einen aussagekräftigen Wert für `alt` an.

    Wenn Sie dieses Attribut auf eine leere Zeichenfolge setzen (`alt=""`), bedeutet das, dass das Bild _kein_ wesentlicher Bestandteil des Inhalts ist, sondern beispielsweise der Dekoration dient oder ein Tracking-Pixel ist. Nichtvisuelle Browser können es dann beim {{Glossary("Engine/Rendering", "Rendern")}} auslassen. Visuelle Browser blenden außerdem das Symbol für ein fehlerhaftes Bild aus, wenn das `alt`-Attribut leer ist und das Bild nicht angezeigt werden konnte.

    Dieses Attribut wird auch verwendet, wenn ein Bild kopiert und als Text eingefügt oder ein verlinktes Bild als Lesezeichen gespeichert wird.

- `attributionsrc` {{deprecated_inline}} {{non-standard_inline}}
  - : Gibt an, dass der Browser zusammen mit der Bildanfrage einen {{httpheader("Attribution-Reporting-Eligible")}}-Header senden soll.

    Serverseitig wird dies verwendet, um das Senden eines {{httpheader("Attribution-Reporting-Register-Source")}}- oder {{httpheader("Attribution-Reporting-Register-Trigger")}}-Headers in der Antwort auszulösen und damit eine bildbasierte [Attributionsquelle](/de/docs/Web/API/Attribution_Reporting_API/Registering_sources#html-based_event_sources) beziehungsweise einen [Attributionstrigger](/de/docs/Web/API/Attribution_Reporting_API/Registering_triggers#html-based_attribution_triggers) zu registrieren. Welcher Antwort-Header gesendet werden soll, hängt vom Wert des `Attribution-Reporting-Eligible`-Headers ab, der die Registrierung ausgelöst hat.

    Das entsprechende Quell- oder Triggerereignis wird ausgelöst, sobald der Browser die Antwort mit der Bilddatei empfängt.

    > [!NOTE]
    > Weitere Einzelheiten finden Sie unter [Attribution Reporting API](/de/docs/Web/API/Attribution_Reporting_API).

    Sie können dieses Attribut auf zwei Arten setzen:
    - Als boolesches Attribut, also nur mit dem Namen `attributionsrc`. Dadurch wird der {{httpheader("Attribution-Reporting-Eligible")}}-Header an denselben Server gesendet, auf den das `src`-Attribut verweist. Dies eignet sich, wenn die Registrierung der Attributionsquelle oder des Attributionstriggers auf demselben Server erfolgt. Bei der Registrierung eines Attributionstriggers ist diese Eigenschaft optional; wird sie weggelassen, wird ein boolescher Wert verwendet.
    - Mit einem Wert, der eine oder mehrere URLs enthält, zum Beispiel:

    ```html
    <img
      src="image-file.png"
      alt="My image file description"
      attributionsrc="https://a.example/register-source
                         https://b.example/register-source" />
    ```

    Dies ist nützlich, wenn sich die angeforderte Ressource nicht auf einem Server befindet, den Sie kontrollieren, oder wenn Sie die Registrierung der Attributionsquelle auf einem anderen Server abwickeln möchten. In diesem Fall können Sie eine oder mehrere URLs als Wert von `attributionsrc` angeben. Bei der Ressourcenanfrage wird der {{httpheader("Attribution-Reporting-Eligible")}}-Header zusätzlich zum Ursprung der Ressource an die in `attributionSrc` angegebenen URLs gesendet. Diese URLs können dann mit einem {{httpheader("Attribution-Reporting-Register-Source")}}- oder {{httpheader("Attribution-Reporting-Register-Trigger")}}-Header antworten, um die Registrierung abzuschließen.

    > [!NOTE]
    > Wenn Sie mehrere URLs angeben, können mehrere Attributionsquellen für dieselbe Funktion registriert werden. Sie könnten beispielsweise verschiedene Kampagnen auswerten, für die unterschiedliche Berichte auf Grundlage unterschiedlicher Daten erstellt werden.

- `controls` {{experimental_inline}}
  - : Ein boolesches Attribut, das vom User-Agent definierte Bedienelemente für das Bild aktiviert, beispielsweise eine Schaltfläche für die Vollbildansicht. Interaktionsereignisse des Benutzers werden unterdrückt, während dieser mit den Bedienelementen des User-Agents interagiert. Welche Bedienelemente bereitgestellt werden, hängt von der Implementierung ab. Unterstützende User-Agents können beispielsweise integrierte Benutzeroberflächen für die Interaktion mit räumlichen Bildern und Panoramabildern bereitstellen.

- [`crossorigin`](/de/docs/Web/HTML/Reference/Attributes/crossorigin)
  - : Gibt an, ob das Bild über eine {{Glossary("CORS", "CORS")}}-Anfrage abgerufen werden muss. Bilddaten eines [CORS-fähigen Bildes](/de/docs/Web/HTML/How_to/CORS_enabled_image), das über eine CORS-Anfrage zurückgegeben wurde, können im {{HTMLElement("canvas")}}-Element wiederverwendet werden, ohne als „[tainted](/de/docs/Web/HTML/How_to/CORS_enabled_image#security_and_tainted_canvases)“ markiert zu werden.

    Wenn das `crossorigin`-Attribut _nicht_ angegeben ist, wird eine Anfrage ohne CORS gesendet, also ohne den {{httpheader("Origin")}}-Anfrage-Header. Der Browser markiert das Bild als „tainted“ und beschränkt den Zugriff auf seine Bilddaten, sodass es nicht in {{HTMLElement("canvas")}}-Elementen verwendet werden kann.

    Wenn das `crossorigin`-Attribut angegeben ist, wird eine CORS-Anfrage mit dem {{httpheader("Origin")}}-Anfrage-Header gesendet. Erlaubt der Server der anfragenden Website jedoch keinen ursprungsübergreifenden Zugriff auf die Bilddaten – weil er entweder keinen {{httpheader("Access-Control-Allow-Origin")}}-Antwort-Header sendet oder den Ursprung der Website in keinem gesendeten {{httpheader("Access-Control-Allow-Origin")}}-Antwort-Header angibt –, blockiert der Browser das Laden des Bildes und protokolliert einen CORS-Fehler in der Konsole der Entwicklerwerkzeuge.

    Zulässige Werte:
    - `anonymous`
      - : Eine CORS-Anfrage wird ohne Anmeldeinformationen gesendet, also ohne {{Glossary("cookie", "Cookies")}}, [X.509-Zertifikate](https://datatracker.ietf.org/doc/html/rfc5280) oder {{httpheader("Authorization")}}-Anfrage-Header.
    - `use-credentials`
      - : Die CORS-Anfrage wird mit allen Anmeldeinformationen gesendet, also mit Cookies, X.509-Zertifikaten und dem `Authorization`-Anfrage-Header. Erlaubt der Server der anfragenden Website die gemeinsame Nutzung von Anmeldeinformationen nicht, indem er keinen `Access-Control-Allow-Credentials: true`-Antwort-Header sendet, markiert der Browser das Bild als „tainted“ und beschränkt den Zugriff auf seine Bilddaten.

    Hat das Attribut einen ungültigen Wert, behandeln Browser es so, als wäre `anonymous` angegeben. Weitere Informationen finden Sie unter [CORS-Einstellungsattribute](/de/docs/Web/HTML/Reference/Attributes/crossorigin).

- `decoding`
  - : Dieses Attribut gibt dem Browser einen Hinweis, ob er das Bild zusammen mit dem Rendern der übrigen DOM-Inhalte in einem einzigen Darstellungsschritt dekodieren soll, sodass das Ergebnis „korrekter“ wirkt (`sync`), oder ob er zunächst die übrigen DOM-Inhalte rendern und anzeigen und erst danach das Bild dekodieren und anzeigen soll (`async`). In der Praxis bedeutet `async`, dass der nächste Zeichenvorgang nicht auf die Dekodierung des Bildes wartet.

    Bei statischen `<img>`-Elementen ist eine wahrnehmbare Auswirkung von `decoding` oft schwer zu erkennen. Während die Bilddateien aus dem Netzwerk oder dem Cache abgerufen werden, erscheinen die Bilder anfangs wahrscheinlich leer und werden anschließend ohnehin unabhängig verarbeitet. Die „Synchronisierung“ der Inhaltsaktualisierungen fällt daher weniger auf. Die Blockierung des Renderns während der Dekodierung lässt sich jedoch messen – auch wenn sie oft sehr kurz ist und mit bloßem Auge nur schwer wahrgenommen werden kann. Eine ausführlichere Analyse finden Sie unter [What does the image decoding attribute actually do?](https://www.tunetheweb.com/blog/what-does-the-image-decoding-attribute-actually-do/) (tunetheweb.com, 2023).

    Unterschiedliche `decoding`-Werte können deutlicher erkennbare Auswirkungen haben, wenn `<img>`-Elemente mit JavaScript dynamisch in das DOM eingefügt werden. Weitere Einzelheiten finden Sie unter [`HTMLImageElement.decoding`](/de/docs/Web/API/HTMLImageElement/decoding).

    Zulässige Werte:
    - `sync`
      - : Das Bild synchron mit dem Rendern der übrigen DOM-Inhalte dekodieren und alles gemeinsam anzeigen.
    - `async`
      - : Das Bild asynchron dekodieren, nachdem die übrigen DOM-Inhalte gerendert und angezeigt wurden.
    - `auto`
      - : Keine bevorzugte Dekodierungsart; der Browser entscheidet, was für den Benutzer am besten ist. Dies ist der Standardwert.

- [`elementtiming`](/de/docs/Web/HTML/Reference/Attributes/elementtiming)
  - : Markiert das Bild zur Beobachtung durch die [`PerformanceElementTiming`](/de/docs/Web/API/PerformanceElementTiming)-API. Der angegebene Wert wird zur Kennung des beobachteten Bildelements. Weitere Informationen finden Sie auch auf der Seite zum Attribut [`elementtiming`](/de/docs/Web/HTML/Reference/Attributes/elementtiming).

- [`fetchpriority`](/de/docs/Web/HTML/Reference/Attributes/fetchpriority)
  - : Gibt einen Hinweis auf die relative Priorität beim Abrufen des Bildes. Zulässige Werte:
    - `high`
      - : Das Bild mit hoher Priorität im Verhältnis zu anderen Bildern abrufen.
    - `low`
      - : Das Bild mit niedriger Priorität im Verhältnis zu anderen Bildern abrufen.
    - `auto`
      - : Keine bevorzugte Abrufpriorität festlegen.
        Dies ist der Standardwert.
        Er wird verwendet, wenn kein Wert oder ein ungültiger Wert angegeben ist.
- `height`
  - : Die intrinsische Höhe des Bildes in Pixeln. Der Wert muss eine Ganzzahl ohne Einheit sein.

    > [!NOTE]
    > Wenn Sie `height` und [`width`](#width) angeben, kann der Browser das {{Glossary("aspect_ratio", "Seitenverhältnis")}} des Bildes berechnen, bevor es geladen wird. Anhand dieses Seitenverhältnisses reserviert er den für die Anzeige benötigten Platz. Das verringert oder verhindert eine Layoutverschiebung, wenn das Bild heruntergeladen und auf dem Bildschirm gezeichnet wird. Weniger Layoutverschiebungen tragen wesentlich zu einer guten Benutzererfahrung und Web-Performance bei.

- `ismap`
  - : Dieses boolesche Attribut gibt an, dass das Bild Teil einer [serverseitigen Image-Map](https://en.wikipedia.org/wiki/Image_map#Server-side) ist. In diesem Fall werden die Koordinaten, an denen der Benutzer auf das Bild geklickt hat, an den Server gesendet.

    > [!NOTE]
    > Dieses Attribut ist nur zulässig, wenn das `<img>`-Element ein Nachfahre eines {{htmlelement("a")}}-Elements mit einem gültigen [`href`](/de/docs/Web/HTML/Reference/Elements/a#href)-Attribut ist. Dadurch erhalten Benutzer ohne Zeigegerät ein alternatives Linkziel.

- `loading`
  - : Gibt an, wie der Browser das Bild laden soll:
    - `eager`
      - : Lädt das Bild sofort, unabhängig davon, ob es sich gerade im {{Glossary("visual_viewport", "visuellen Viewport")}} befindet. Dies ist der Standardwert.
    - `lazy`
      - : Verschiebt das Laden des Bildes, bis es eine vom Browser berechnete Entfernung zum Viewport erreicht.

        Lazy Loading vermeidet den Verbrauch von Netzwerk- und Speicherbandbreite für das Bild, bis hinreichend sicher ist, dass es benötigt wird. Das verbessert die Performance in den meisten typischen Anwendungsfällen.

        Explizite [`width`](#width)- und [`height`](#height)-Attribute werden für alle Bilder empfohlen, um Layoutverschiebungen zu vermeiden. Für Bilder mit Lazy Loading sind sie jedoch besonders wichtig. Solche Bilder werden nie geladen, wenn sie keinen sichtbaren Teil eines Elements schneiden – selbst dann nicht, wenn ihr Laden dies ändern würde –, da ungeladene Bilder eine `width` und `height` von `0` haben. Besonders störend ist es für Benutzer, wenn sich der im Viewport sichtbare Inhalt während des Lesens neu anordnet.

        Bilder mit Lazy Loading, die sich im visuellen Viewport befinden, sind möglicherweise noch nicht sichtbar, wenn das [`load`](/de/docs/Web/API/Window/load_event)-Ereignis von Window ausgelöst wird. Das liegt daran, dass sich dieses Ereignis nach Bildern richtet, die sofort geladen werden: Bilder mit Lazy Loading werden nicht berücksichtigt, selbst wenn sie sich beim ersten Laden der Seite im visuellen Viewport befinden.

        Das Laden wird nur verzögert, wenn JavaScript aktiviert ist. Dies dient dem Schutz vor Tracking: Würde ein User-Agent Lazy Loading bei deaktiviertem Scripting unterstützen, könnte eine Website die ungefähre Scrollposition eines Benutzers während einer Sitzung verfolgen. Dazu müsste sie Bilder so im Markup der Seite platzieren, dass ein Server erkennen kann, wie viele Bilder wann angefordert werden.

- `referrerpolicy`
  - : Eine Zeichenfolge, die angibt, welcher Referrer beim Abrufen der Ressource verwendet werden soll:
    - `no-referrer`: Der {{HTTPHeader("Referer")}}-Header wird nicht gesendet.
    - `no-referrer-when-downgrade`: Der {{HTTPHeader("Referer")}}-Header wird nicht an {{Glossary("origin", "Ursprünge")}} ohne {{Glossary("TLS", "TLS")}} ({{Glossary("HTTPS", "HTTPS")}}) gesendet.
    - `origin`: Der gesendete Referrer wird auf den Ursprung der verweisenden Seite beschränkt: ihr [Schema](/de/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL), ihren {{Glossary("host", "Host")}} und ihren {{Glossary("port", "Port")}}.
    - `origin-when-cross-origin`: Der an andere Ursprünge gesendete Referrer wird auf Schema, Host und Port beschränkt. Bei Navigationen innerhalb desselben Ursprungs wird weiterhin der Pfad mitgesendet.
    - `same-origin`: Bei Anfragen an {{Glossary("Same-origin_policy", "denselben Ursprung")}} wird ein Referrer gesendet; ursprungsübergreifende Anfragen enthalten dagegen keine Referrer-Informationen.
    - `strict-origin`: Der Ursprung des Dokuments wird nur dann als Referrer gesendet, wenn das Sicherheitsniveau des Protokolls gleich bleibt (HTTPS→HTTPS), nicht aber an ein weniger sicheres Ziel (HTTPS→HTTP).
    - `strict-origin-when-cross-origin` (Standardwert): Bei einer Anfrage an denselben Ursprung wird die vollständige URL gesendet. Bei ursprungsübergreifenden Anfragen wird nur der Ursprung gesendet, wenn das Sicherheitsniveau des Protokolls gleich bleibt (HTTPS→HTTPS). An ein weniger sicheres Ziel (HTTPS→HTTP) wird kein Header gesendet.
    - `unsafe-url`: Der Referrer enthält den Ursprung _und_ den Pfad, jedoch nicht das [Fragment](/de/docs/Web/API/HTMLAnchorElement/hash), das [Passwort](/de/docs/Web/API/HTMLAnchorElement/password) oder den [Benutzernamen](/de/docs/Web/API/HTMLAnchorElement/username). **Dieser Wert ist unsicher**, da er Ursprünge und Pfade TLS-geschützter Ressourcen an unsichere Ursprünge preisgibt.

- `sizes`
  - : Ein oder mehrere durch Kommas getrennte Werte, bei denen es sich um Quellgrößen oder das Schlüsselwort `auto` handeln kann.
    Laut Spezifikation darf das `sizes`-Attribut nur vorhanden sein, wenn `srcset` Breiten-Deskriptoren verwendet.
    - **Quellgröße**
      - : Eine **Quellgröße** besteht aus:
        1. Einer [Medienbedingung](/de/docs/Web/CSS/Guides/Media_queries/Using#syntax), die beim letzten Eintrag der Liste entfällt.
        2. Einem Quellgrößenwert.

        Die folgende Quellgröße schlägt beispielsweise eine `1000px` breite Bildquelle vor, wenn der _Viewport_ höchstens 500px breit ist.

        ```css
        (width <= 500px) 1000px
        ```

        Medienbedingungen beschreiben Eigenschaften des _{{Glossary("viewport", "Viewports")}}_, nicht des _Bildes_.
        Da ein Quellgrößen-Deskriptor festlegt, welche Breite beim Layout für das Bild verwendet wird, basiert die Medienbedingung in der Regel – aber nicht zwingend – auf {{cssxref("@media/width")}}.

        Quellgrößenwerte geben die vorgesehene Anzeigegröße des Bildes an.
        {{Glossary("User_agent", "User-Agents")}} verwenden die aktuelle Quellgröße, um eine der im `srcset`-Attribut angegebenen Quellen auszuwählen, wenn diese Quellen mit Breiten-Deskriptoren (`w`) beschrieben sind.
        Der in `sizes` definierte `w`-Wert bestimmt die standardmäßige Layoutbreite des Bildes.
        Ohne {{Glossary("CSS", "CSS")}} rendert der Browser das Bild in dieser Größe, unabhängig von den physischen Pixelabmessungen der heruntergeladenen Datei.

        Ein Quellgrößenwert kann jede nicht negative [Länge](/de/docs/Web/CSS/Reference/Values/length) sein.
        Er darf außer den [mathematischen Funktionen](/de/docs/Web/CSS/Reference/Values/Functions#math_functions) keine CSS-Funktionen verwenden.
        Einheiten werden wie bei [Media Queries](/de/docs/Web/CSS/Guides/Media_queries) interpretiert. Das bedeutet, dass sich alle relativen Längeneinheiten auf das Wurzelelement des Dokuments beziehen und nicht auf das `<img>`-Element. Ein `em`-Wert bezieht sich beispielsweise auf die Schriftgröße des Wurzelelements, nicht auf die Schriftgröße des Bildes. [Prozentwerte](/de/docs/Web/CSS/Reference/Values/percentage) sind nicht zulässig. Wird das `sizes`-Attribut nicht angegeben, hat es den Standardwert `100vw` (die Breite des Viewports).

    - `auto`
      - : Das Schlüsselwort `auto` weist den Browser an, die erwartete Layoutbreite des Elements für die Auswahl des anzuzeigenden Bildes zu verwenden.
        Er soll also die [konkrete Größe](/de/docs/Web/CSS/Reference/Values/image#concrete_size) des Bildes verwenden, die nach Anwendung des HTML- und CSS-Layouts berechnet wird.
        Dies ist nur in Verbindung mit `loading="lazy"` gültig, da beim Laden des Bildes voraussichtlich bereits CSS und andere Layoutinformationen zur Verfügung stehen.

        Mit `auto` müssen Sie die Medienbedingungen für Ihr Layout nicht zweimal angeben: einmal für das Layout und einmal für die Auswahl eines geeigneten Bildes zum Abrufen und Anzeigen.

        Kann `auto` nicht aufgelöst werden – weil der Browser es nicht unterstützt oder weil das Bild noch keine Layoutgröße hat –, greift der Browser zur Bestimmung der Breite zunächst auf die _Quellgrößen_ in der Liste zurück, dann auf die am Element definierten `width`-/`height`-Attribute und schließlich auf die im Stylesheet des User-Agents definierte intrinsische Standardgröße für `<img>`-Elemente (300px × 150px).

        Für eine bessere Abwärtskompatibilität mit Browsern, die `auto` nicht unterstützen, können Sie im `sizes`-Attribut nach `auto` Ersatzgrößen angeben.
        Sie sollten außerdem die Attribute `width` und `height` des Elements auf die intrinsischen Abmessungen des größten Bildes in Ihrem `srcset` setzen. So kann der Browser anhand des richtigen Seitenverhältnisses Platz reservieren:

        ```html
        <img
          loading="lazy"
          width="200"
          height="200"
          sizes="auto, (max-width: 30em) 100vw, (max-width: 50em) 50vw, calc(33vw - 100px)"
          srcset="
            swing-200.jpg   200w,
            swing-400.jpg   400w,
            swing-800.jpg   800w,
            swing-1600.jpg 1600w
          "
          src="swing-400.jpg"
          alt="Kettlebell Swing" />
        ```

- `src`
  - : Die {{Glossary("URL", "URL")}} des Bildes. Bei einem `<img>`-Element muss mindestens eines der Attribute `src` und [`srcset`](#srcset) vorhanden sein. Wenn [`srcset`](#srcset) angegeben ist, wird `src` auf eine von zwei Arten verwendet:
    - Als Ersatz für Browser, die `srcset` nicht unterstützen.
    - Wenn `srcset` den „x“-Deskriptor verwendet, entspricht `src` einer Quelle mit dem Pixeldichte-Deskriptor `1x`. Das durch `src` angegebene Bild wird also auf Bildschirmen mit geringer Pixeldichte verwendet, beispielsweise auf typischen Displays mit 72 DPI oder 96 DPI.

- `srcset`
  - : Eine oder mehrere durch Kommas getrennte Zeichenfolgen, die mögliche Bildquellen für den {{Glossary("user_agent", "User-Agent")}} angeben.

    Jede Zeichenfolge besteht aus:
    1. Einer {{Glossary("URL", "URL")}} zu einem Bild
    2. Optional einem Leerraumzeichen, gefolgt von einem der folgenden Deskriptoren:
       - Einem Breiten-Deskriptor (einer positiven Ganzzahl, unmittelbar gefolgt von `w`). Er _muss_ mit der intrinsischen Breite des referenzierten Bildes übereinstimmen. Der Breiten-Deskriptor wird durch die im `sizes`-Attribut angegebene Quellgröße geteilt, um die effektive Pixeldichte zu berechnen. Wenn Sie beispielsweise eine Bildressource bereitstellen möchten, die verwendet wird, sobald der Renderer ein 450 Pixel breites Bild benötigt, verwenden Sie den Breiten-Deskriptor `450w`. Enthält ein `srcset` „w“-Deskriptoren, verwendet der Browser sie zusammen mit dem `sizes`-Attribut, um eine Ressource auszuwählen.
       - Einem Pixeldichte-Deskriptor (einer positiven Gleitkommazahl, unmittelbar gefolgt von `x`). Er gibt an, bei welcher Pixeldichte des Displays die entsprechende Bildressource verwendet werden soll. Wenn Sie beispielsweise eine Bildressource für die doppelte Standard-Pixeldichte bereitstellen möchten, verwenden Sie den Pixeldichte-Deskriptor `2x` oder `2.0x`.

    Wird kein Deskriptor angegeben, erhält die Quelle den Standard-Deskriptor `1x`. Breiten- und Pixeldichte-Deskriptoren im selben `srcset`-Attribut zu mischen, ist ungültig. Auch doppelte Deskriptoren sind ungültig, beispielsweise zwei Quellen im selben `srcset`, die beide mit `2x` beschrieben werden.

    Leerraumzeichen werden ignoriert, abgesehen vom Leerraumzeichen zwischen der URL und dem zugehörigen Bedingungs-Deskriptor. Dazu gehören Leerraumzeichen am Anfang und Ende sowie vor oder nach jedem Komma. Enthält eine Zeichenfolge für einen Bildkandidaten jedoch weder einen Deskriptor noch ein Leerraumzeichen nach der URL, muss die nächste Zeichenfolge für einen Bildkandidaten – sofern vorhanden – mit mindestens einem Leerraumzeichen beginnen. Andernfalls wird das Komma als Teil der URL betrachtet.

    Wenn `srcset` beim `<img>`-Element `x`-Deskriptoren verwendet, berücksichtigen Browser auch die URL im `src`-Attribut (falls vorhanden) als Kandidaten und weisen ihr den Standard-Deskriptor `1x` zu. Verwendet das `srcset`-Attribut dagegen Breiten-Deskriptoren, wird `src` nicht berücksichtigt; stattdessen wird das `sizes`-Attribut verwendet.

    Der User-Agent wählt nach eigenem Ermessen eine der verfügbaren Quellen aus. Dadurch hat er erheblichen Spielraum, die Auswahl an Faktoren wie Benutzereinstellungen oder {{Glossary("bandwidth", "Bandbreitenbedingungen")}} anzupassen. Ein Beispiel finden Sie in unserem Tutorial zu [responsiven Bildern](/de/docs/Web/HTML/Guides/Responsive_images).

- `width`
  - : Die intrinsische Breite des Bildes in Pixeln. Der Wert muss eine Ganzzahl ohne Einheit sein.
- `usemap`
  - : Die Teil-{{Glossary("URL", "URL")}} (beginnend mit `#`) einer dem Element zugeordneten [Image-Map](/de/docs/Web/HTML/Reference/Elements/map).

    > [!NOTE]
    > Sie können dieses Attribut nicht verwenden, wenn sich das `<img>`-Element innerhalb eines {{htmlelement("a")}}- oder {{HTMLElement("button")}}-Elements befindet.

### Veraltete Attribute

- `align` {{deprecated_inline}}
  - : Richtet das Bild an seinem umgebenden Kontext aus. Verwenden Sie anstelle dieses Attributs die {{Glossary("CSS", "CSS")}}-Eigenschaften {{cssxref('float')}} und/oder {{cssxref('vertical-align')}}. Zulässige Werte:
    - `top`
      - : Entspricht `vertical-align: top` oder `vertical-align: text-top`
    - `middle`
      - : Entspricht `vertical-align: -moz-middle-with-baseline`
    - `bottom`
      - : Der Standardwert; entspricht `vertical-align: unset` oder `vertical-align: initial`
    - `left`
      - : Entspricht `float: left`
    - `right`
      - : Entspricht `float: right`

- `border` {{deprecated_inline}}
  - : Die Breite eines Rahmens um das Bild. Verwenden Sie stattdessen die {{Glossary("CSS", "CSS")}}-Eigenschaft {{cssxref('border')}}.
- `hspace` {{deprecated_inline}}
  - : Die Anzahl der Pixel Leerraum links und rechts vom Bild. Verwenden Sie stattdessen die CSS-Eigenschaft {{cssxref('margin')}}.
- `longdesc` {{deprecated_inline}}
  - : Ein Link zu einer ausführlicheren Beschreibung des Bildes. Mögliche Werte sind eine {{Glossary("URL", "URL")}} oder eine Element-[`id`](/de/docs/Web/HTML/Reference/Global_attributes/id).

    > [!NOTE]
    > Dieses Attribut gilt laut [HTML-Spezifikation](https://html.spec.whatwg.org/multipage/obsolete.html#element-attrdef-img-longdesc) als veraltet. Seine Zukunft ist ungewiss; Autoren sollten stattdessen eine {{Glossary("WAI", "WAI")}}-{{Glossary("ARIA", "ARIA")}}-Alternative wie [`aria-describedby`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby) oder [`aria-details`](/de/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-details) verwenden.

- `name` {{deprecated_inline}}
  - : Ein Name für das Element. Verwenden Sie stattdessen das Attribut [`id`](/de/docs/Web/HTML/Reference/Global_attributes/id).
- `vspace` {{deprecated_inline}}
  - : Die Anzahl der Pixel Leerraum oberhalb und unterhalb des Bildes. Verwenden Sie stattdessen die CSS-Eigenschaft {{cssxref('margin')}}.

## Verwendungshinweise

Für jedes `<img>`-Element benötigen Sie mindestens zwei Attribute. Meistens sind dies `src` und `alt`.

- Das `src`-Attribut enthält den Pfad zum Bild, das Sie einbetten möchten. Es ist nicht erforderlich, wenn das Attribut [srcset](/de/docs/Web/API/HTMLImageElement/srcset) vorhanden ist. Mindestens eines der Attribute `src` oder `srcset` muss jedoch angegeben werden.
- Das `alt`-Attribut enthält einen Textersatz für das Bild. Dieser ist erforderlich und für die Barrierefreiheit **äußerst nützlich**: Screenreader lesen ihren Benutzern den Attributwert vor, damit diese wissen, was das Bild bedeutet. Alternativtext wird auch auf der Seite angezeigt, wenn das Bild aus irgendeinem Grund nicht geladen werden kann, beispielsweise wegen eines Netzwerkfehlers, einer Inhaltssperre oder eines nicht mehr gültigen Links.

Es gibt viele weitere Attribute für unterschiedliche Zwecke:

- Steuerung von [Referrern](/de/docs/Web/HTTP/Reference/Headers/Referrer-Policy) und {{Glossary("CORS", "CORS")}} für Sicherheit und Datenschutz: siehe [`crossorigin`](#crossorigin) und [`referrerpolicy`](#referrerpolicy).
- Verwenden Sie sowohl [`width`](#width) als auch [`height`](#height), um die intrinsische Größe des Bildes festzulegen. Dadurch kann es bereits vor dem Laden Platz einnehmen und Layoutverschiebungen werden verringert.
- Hinweise für responsive Bilder mit [`sizes`](#sizes) und [`srcset`](#srcset); siehe auch das {{htmlelement("picture")}}-Element und unser Tutorial zu [responsiven Bildern](/de/docs/Web/HTML/Guides/Responsive_images).

Der [Leitfaden zu Bilddateitypen und -formaten](/de/docs/Web/Media/Guides/Formats/Image_types) enthält Informationen zu unterstützten Bildformaten und allgemeine Empfehlungen für deren Einsatz.

### Fehler beim Laden von Bildern

Wenn beim Laden oder Rendern eines Bildes ein Fehler auftritt und für das [`error`](/de/docs/Web/API/HTMLElement/error_event)-Ereignis ein `onerror`-Event-Handler festgelegt wurde, wird dieser aufgerufen. Das kann unter anderem in folgenden Situationen passieren:

- Die Attribute `src` oder `srcset` sind leer (`""`) oder `null`.
- Die `src`-{{Glossary("URL", "URL")}} entspricht der URL der Seite, auf der sich der Benutzer gerade befindet.
- Das Bild ist so beschädigt, dass es nicht geladen werden kann.
- Die Metadaten des Bildes sind so beschädigt, dass seine Abmessungen nicht ermittelt werden können, und in den Attributen des `<img>`-Elements wurden keine Abmessungen angegeben.
- Das Bild liegt in einem Format vor, das der {{Glossary("user_agent", "User-Agent")}} nicht unterstützt.

### Gestaltung mit CSS

`<img>` ist ein {{Glossary("replaced_elements", "ersetztes Element")}}. Sein {{cssxref("display")}}-Wert ist standardmäßig `inline`, seine Standardabmessungen werden jedoch wie bei `inline-block` durch die intrinsischen Werte des eingebetteten Bildes bestimmt. Sie können Eigenschaften wie {{cssxref("border")}}/{{cssxref("border-radius")}}, {{cssxref("padding")}}/{{cssxref("margin")}}, {{cssxref("width")}}, {{cssxref("height")}} usw. für ein Bild festlegen.

`<img>` hat keine Grundlinie. Werden Bilder daher in einem Inline-Formatierungskontext mit {{cssxref("vertical-align", "vertical-align: baseline")}} verwendet, liegt die Unterkante des Bildes auf der Grundlinie des Textes.

Mit der Eigenschaft {{cssxref("object-position")}} können Sie das Bild innerhalb der Box des Elements positionieren. Mit {{cssxref("object-fit")}} können Sie seine Größe innerhalb der Box anpassen, beispielsweise festlegen, ob es in die Box eingepasst werden oder sie auch dann ausfüllen soll, wenn es dafür beschnitten werden muss.

Abhängig von seinem Typ kann ein Bild eine intrinsische Breite und Höhe haben. Bei manchen Bildtypen sind intrinsische Abmessungen jedoch nicht erforderlich. {{Glossary("SVG", "SVG")}}-Bilder haben beispielsweise keine intrinsischen Abmessungen, wenn für ihr {{SVGElement("svg")}}-Wurzelelement weder `width` noch `height` festgelegt ist.

## Barrierefreiheit

### Aussagekräftige Alternativbeschreibungen verfassen

Der Wert eines `alt`-Attributs sollte den Bildinhalt klar und knapp durch Text ersetzen. Er sollte weder beschreiben, dass ein Bild vorhanden ist, noch den Dateinamen des Bildes wiedergeben. Wenn das `alt`-Attribut bewusst weggelassen wird, weil es für das Bild keine textliche Entsprechung gibt, sollten Sie andere Möglichkeiten in Betracht ziehen, die Aussage des Bildes zu vermitteln.

#### Nicht so

```html example-bad
<img alt="image" src="penguin.jpg" />
```

#### So

```html example-good
<img alt="A Penguin on a beach." src="penguin.jpg" />
```

Ein wichtiger Test für die Barrierefreiheit besteht darin, den Inhalt des `alt`-Attributs zusammen mit dem vorangehenden Text zu lesen und zu prüfen, ob beides zusammen dieselbe Bedeutung wie das Bild vermittelt. Wenn vor dem Bild beispielsweise der Satz „Auf meinen Reisen sah ich ein niedliches kleines Tier:“ steht, könnte ein Screenreader das Beispiel unter _Nicht so_ als „Auf meinen Reisen sah ich ein niedliches kleines Tier: Bild“ vorlesen. Das ergibt keinen Sinn. Das Beispiel unter _So_ könnte er dagegen als „Auf meinen Reisen sah ich ein niedliches kleines Tier: Ein Pinguin an einem Strand.“ vorlesen, was sinnvoll ist.

Bei Bildern, die eine Aktion auslösen – beispielsweise innerhalb eines {{htmlelement("a")}}- oder {{htmlelement("button")}}-Elements –, sollten Sie im Wert des `alt`-Attributs die ausgelöste Aktion beschreiben. Sie könnten beispielsweise `alt="next page"` statt `alt="arrow right"` schreiben. Sie können auch eine zusätzliche optionale Beschreibung in einem `title`-Attribut angeben; Screenreader lesen diese möglicherweise vor, wenn der Benutzer sie anfordert.

Fehlt bei einem Bild das `alt`-Attribut, geben manche Screenreader stattdessen den Dateinamen des Bildes aus. Das kann verwirrend sein, wenn der Dateiname den Bildinhalt nicht widerspiegelt.

- [Entscheidungsbaum für Alternativtexte • Bilder • WAI-Tutorials zur Barrierefreiheit im Web](https://www.w3.org/WAI/tutorials/images/decision-tree/)
- [Alternativtexte: Der umfassende Leitfaden — Axess Lab](https://axesslab.com/alt-texts/)
- [Gute Alternativtexte gestalten: Eine Einführung | Deque](https://www.deque.com/blog/great-alt-text-introduction/)
- [MDN: WCAG verstehen, Erläuterungen zu Richtlinie 1.1](/de/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable#guideline_1.1_—_providing_text_alternatives_for_non-text_content)
- [Erfolgskriterium 1.1.1 verstehen | W3C: WCAG 2.0 verstehen](https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html)

### SVG als Bild kennzeichnen

Aufgrund eines [VoiceOver-Fehlers](https://webkit.org/b/216364) kündigt VoiceOver SVG-Bilder nicht korrekt als Bilder an. Fügen Sie allen `<img>`-Elementen mit SVG-Quelldateien [`role="img"`](/de/docs/Web/Accessibility/ARIA/Reference/Roles/img_role) hinzu, damit assistive Technologien das SVG korrekt als Bildinhalt ankündigen.

```html
<img src="mdn.svg" alt="MDN" role="img" />
```

### Das title-Attribut

Das Attribut [`title`](/de/docs/Web/HTML/Reference/Global_attributes/title) ist kein geeigneter Ersatz für das `alt`-Attribut. Vermeiden Sie außerdem, den Wert des `alt`-Attributs in einem `title`-Attribut desselben Bildes zu wiederholen. Andernfalls lesen manche Screenreader denselben Text möglicherweise zweimal vor, was verwirrend sein kann.

Das `title`-Attribut sollte auch nicht für zusätzliche Bildunterschriften verwendet werden, die die `alt`-Beschreibung ergänzen. Benötigt ein Bild eine Bildunterschrift, verwenden Sie die Elemente [`figure`](/de/docs/Web/HTML/Reference/Elements/figure) und [`figcaption`](/de/docs/Web/HTML/Reference/Elements/figcaption).

Der Wert des `title`-Attributs wird Benutzern normalerweise als Tooltip angezeigt, kurz nachdem sich der Mauszeiger über dem Bild nicht mehr bewegt. Dies _kann_ zusätzliche Informationen vermitteln. Sie sollten jedoch nicht davon ausgehen, dass Benutzer den Tooltip jemals sehen: Möglicherweise verwenden sie nur eine Tastatur oder einen Touchscreen. Besonders wichtige oder nützliche Informationen sollten Sie daher mit einer der oben genannten Methoden direkt im Inhalt darstellen, statt `title` zu verwenden.

- [Das HTML-title-Attribut verwenden – aktualisiert | Vispero](https://vispero.com/resources/using-the-html-title-attribute-updated/)

## Beispiele

### Alternativtext

Das folgende Beispiel bettet ein Bild in die Seite ein und enthält einen Alternativtext für die Barrierefreiheit.

```html
<img src="/shared-assets/images/examples/favicon144.png" alt="MDN" />
```

{{ EmbedLiveSample('Alternative_text', '100%', '160') }}

### Bild als Link

Dieses Beispiel baut auf dem vorherigen auf und zeigt, wie Sie das Bild in einen Link verwandeln. Verschachteln Sie dazu das `<img>`-Tag innerhalb von {{HTMLElement("a")}}. Der Alternativtext sollte die Ressource beschreiben, auf die der Link verweist – so, als würden Sie stattdessen einen Textlink verwenden.

```html
<a href="https://developer.mozilla.org">
  <img
    src="/shared-assets/images/examples/favicon144.png"
    alt="Visit the MDN site" />
</a>
```

{{ EmbedLiveSample('Image_link', '100%', '160') }}

### Das srcset-Attribut verwenden

In diesem Beispiel fügen wir ein `srcset`-Attribut mit einem Verweis auf eine hochauflösende Version des Logos hinzu. Auf hochauflösenden Geräten wird diese anstelle des `src`-Bildes geladen. Das im `src`-Attribut referenzierte Bild gilt bei {{Glossary("User_agent", "User-Agents")}}, die `srcset` unterstützen, als `1x`-Kandidat.

```html
<img
  src="/shared-assets/images/examples/favicon72.png"
  alt="MDN"
  srcset="/shared-assets/images/examples/favicon144.png 2x" />
```

{{EmbedLiveSample("Using_the_srcset_attribute", "100%", "160")}}

### Die Attribute srcset und sizes verwenden

Bei {{Glossary("User_agent", "User-Agents")}}, die `srcset` unterstützen, wird das `src`-Attribut ignoriert, wenn `w`-Deskriptoren enthalten sind. Trifft die Medienbedingung `(width <= 600px)` zu, wird das 200 Pixel breite Bild geladen, da es `200px` am nächsten kommt. Andernfalls wird das andere Bild geladen.

```html
<img
  src="clock-demo-200px.png"
  alt="The time is 12:45."
  srcset="clock-demo-200px.png 200w, clock-demo-400px.png 400w"
  sizes="(width <= 600px) 200px, 50vw" />
```

{{EmbedLiveSample("Using_the_srcset_and_sizes_attributes", "100%", 350)}}

> [!NOTE]
> Um die Größenänderung in Aktion zu sehen, {{LiveSampleLink('Using_the_srcset_and_sizes_attributes', 'sehen Sie sich das Beispiel auf einer separaten Seite an')}}. Dort können Sie die Größe des Inhaltsbereichs tatsächlich ändern.

## Sicherheits- und Datenschutzaspekte

Obwohl `<img>`-Elemente für harmlose Zwecke verwendet werden, können sie unerwünschte Folgen für die Sicherheit und Privatsphäre der Benutzer haben. Weitere Informationen und Gegenmaßnahmen finden Sie unter [Referer-Header: Datenschutz- und Sicherheitsaspekte](/de/docs/Web/Privacy/Guides/Referer_header:_privacy_and_security_concerns).

## Technische Zusammenfassung

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">
        <a href="/de/docs/Web/HTML/Guides/Content_categories"
          >Inhaltskategorien</a
        >
      </th>
      <td>
        <a href="/de/docs/Web/HTML/Guides/Content_categories#flow_content"
          >Flussinhalt</a
        >,
        <a href="/de/docs/Web/HTML/Guides/Content_categories#phrasing_content"
          >Textinhalt</a
        >,
        <a href="/de/docs/Web/HTML/Guides/Content_categories#embedded_content"
          >eingebetteter Inhalt</a
        >,
        <a href="/de/docs/Web/HTML/Guides/Content_categories#palpable_content"
          >wahrnehmbarer Inhalt</a
        >. Wenn das Element ein <code>usemap</code>-Attribut hat, gehört es auch zur Kategorie interaktiver Inhalte.
      </td>
    </tr>
    <tr>
      <th scope="row">Zulässiger Inhalt</th>
      <td>Keiner; es ist ein {{Glossary("void_element", "leeres Element")}}.</td>
    </tr>
    <tr>
      <th scope="row">Weglassen von Tags</th>
      <td>Ein Start-Tag ist erforderlich; ein End-Tag darf nicht vorhanden sein.</td>
    </tr>
    <tr>
      <th scope="row">Zulässige Elternelemente</th>
      <td>Jedes Element, das eingebetteten Inhalt akzeptiert.</td>
    </tr>
    <tr>
      <th scope="row">Implizite ARIA-Rolle</th>
      <td>
        <ul>
          <li>
            mit nicht leerem <code>alt</code>-Attribut oder ohne
            <code>alt</code>-Attribut:
            <code
              ><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/img_role"
                ><code>img</code></a
              ></code
            >
          </li>
          <li>
            mit leerem <code>alt</code>-Attribut:
            <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/presentation_role"
              ><code>presentation</code></a
            >
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <th scope="row">Zulässige ARIA-Rollen</th>
      <td>
        <ul>
          <li>
            mit nicht leerem <code>alt</code>-Attribut:
            <ul>
              <li>
                <code
                  ><a
                    href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/button_role"
                    >button</a
                  ></code
                >
              </li>
              <li>
                <code
                  ><a
                    href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/checkbox_role"
                    >checkbox</a
                  ></code
                >
              </li>
              <li><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/link_role"><code>link</code></a></li>
              <li><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/menuitem_role"><code>menuitem</code></a></li>
              <li><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/menuitemcheckbox_role"><code>menuitemcheckbox</code></a></li>
              <li><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/menuitemradio_role"><code>menuitemradio</code></a></li>
              <li><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/option_role"><code>option</code></a></li>
              <li><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/progressbar_role"><code>progressbar</code></a></li>
              <li><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/scrollbar_role"><code>scrollbar</code></a></li>
              <li><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/separator_role"><code>separator</code></a></li>
              <li><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/slider_role"><code>slider</code></a></li>
              <li>
                <code
                  ><a
                    href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/switch_role"
                    >switch</a
                  ></code
                >
              </li>
              <li>
                <code
                  ><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/tab_role"
                    >tab</a
                  ></code
                >
              </li>
              <li><a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/treeitem_role"><code>treeitem</code></a></li>
            </ul>
          </li>
          <li>
            mit leerem <code>alt</code>-Attribut: <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/none_role"><code>none</code></a>
            oder <a href="/de/docs/Web/Accessibility/ARIA/Reference/Roles/presentation_role"><code>presentation</code></a>
          </li>
          <li>
            ohne <code>alt</code>-Attribut ist keine <code>role</code> zulässig
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <th scope="row">DOM-Schnittstelle</th>
      <td>[`HTMLImageElement`](/de/docs/Web/API/HTMLImageElement)</td>
    </tr>
  </tbody>
</table>

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Die Elemente {{HTMLElement("picture")}}, {{HTMLElement("object")}} und {{HTMLElement("embed")}}
- {{cssxref("object-fit")}}, {{cssxref("object-position")}}, {{cssxref("image-orientation")}}, {{cssxref("image-rendering")}} und {{cssxref("image-resolution")}}: bildbezogene CSS-Eigenschaften
- Die Schnittstelle [`HTMLImageElement`](/de/docs/Web/API/HTMLImageElement) für dieses Element
- [HTML-Bilder](/de/docs/Learn_web_development/Core/Structuring_content/HTML_images)
- [Leitfaden zu Bilddateitypen und -formaten](/de/docs/Web/Media/Guides/Formats/Image_types)
- [Responsive Bilder](/de/docs/Web/HTML/Guides/Responsive_images)
