---
title: Textfragmente
slug: Web/URI/Reference/Fragment/Text_fragments
l10n:
  sourceCommit: 0ab30893d12c3217f2d57d5b3c68d3a11c642840
---

**Textfragmente** verlinken direkt auf bestimmte Textstellen einer Webseite, ohne dass die Person, die die Seite erstellt hat, eine ID hinzufügen muss. Sie verwenden eine spezielle Syntax im URL-Fragment. Mit dieser Funktion können Sie Deep Links zu Inhalten erstellen, über die Sie keine Kontrolle haben und denen möglicherweise keine IDs zugeordnet sind. Außerdem lassen sich Links so sinnvoller teilen, da Sie andere direkt auf bestimmte Wörter verweisen können. Browser unterscheiden sich möglicherweise darin, wie sie auf den verlinkten Text aufmerksam machen – üblicherweise scrollen sie ihn in den sichtbaren Bereich und heben ihn farblich hervor.

## Konzepte und Verwendung

Eine der wichtigsten Eigenschaften des Webs war schon immer die Möglichkeit, Links zwischen verschiedenen Dokumenten bereitzustellen – das macht _das Web_ zu einem Netz:

- Sie können auf den Anfang eines Dokuments verlinken, indem Sie dessen URL verwenden, zum Beispiel:
  - [https://developer.mozilla.org/de/docs/Web/HTML/Reference/Elements/a](/de/docs/Web/HTML/Reference/Elements/a).
- Sie können auf einen bestimmten Abschnitt eines Dokuments verlinken, indem Sie dessen URL um das _Dokumentfragment_ (die ID) dieses Abschnitts ergänzen, zum Beispiel:
  - [https://developer.mozilla.org/de/docs/Web/HTML/Reference/Elements/a#browser_compatibility](/de/docs/Web/HTML/Reference/Elements/a#browser_compatibility).

Das Problem bei Links auf bestimmte Dokumentfragmente besteht darin, dass die Person, die die verlinkte Seite erstellt hat, einen Anker setzen muss, auf den sich _tatsächlich_ verlinken lässt. Das zweite Beispiel oben verlinkt auf ein {{htmlelement("Heading_Elements", "h2")}}-Element mit der ID `browser_compatibility`:

```html
<h2 id="browser_compatibility">
  <a href="#browser_compatibility">Browser compatibility</a>
</h2>
```

Nicht alle Dokumente haben solche Anker. Und selbst wenn sie vorhanden sind, kann ein Link auf eine Überschrift deutlich weniger aussagekräftig sein als ein Link direkt auf die zitierte Textstelle. Hier helfen Textfragmente: Sie geben der Person, die den Link erstellt, die volle Kontrolle darüber, auf welchen Text verlinkt wird, ohne dass dafür spezielles Markup im Zieldokument erforderlich ist. So kann beispielsweise eine Suchmaschine in ihren Suchergebnissen auf einen bestimmten Satz verweisen; ein Klick auf den Link führt Sie dann direkt zu diesem Satz.

Textfragmente haben allerdings auch eine Einschränkung: Der Text in einem Dokument ist weniger beständig als dessen Struktur. Wird der Text im verlinkten Dokument geändert, stimmt das Fragment nicht mehr überein und der Browser navigiert zum Anfang der Seite. Für kurzlebige Links wie solche in Suchergebnissen ist das unproblematisch. Wenn ein Link jedoch langfristig funktionieren soll, sind Dokumentfragmente möglicherweise zuverlässiger.

## Syntax

```url
https://example.com#:~:text=[prefix-,]textStart[,textEnd][,-suffix]
```

Textfragmente sind eine Art URL-Fragment und werden nach dem `#` angegeben. Die wichtigsten Bestandteile sind:

- `:~:`
  - : Diese Zeichenfolge wird auch _Fragmentdirektive_ genannt. Sie teilt dem Browser mit, dass eine oder mehrere Anweisungen für den User Agent folgen. Diese werden beim Laden aus der URL entfernt, sodass Skripte der Seite nicht direkt mit ihnen interagieren können. Anweisungen für den User Agent werden auch Direktiven genannt.
- `text=`
  - : Eine Textdirektive. Sie übergibt dem Browser ein Textfragment und legt damit fest, auf welchen Text im verlinkten Dokument verwiesen werden soll.
- `textStart`
  - : Eine Zeichenfolge, die den Anfang des verlinkten Texts angibt.
- `textEnd` {{optional_inline}}
  - : Eine Zeichenfolge, die das Ende des verlinkten Texts angibt.
- `prefix-` {{optional_inline}}
  - : Eine Zeichenfolge, auf die ein Bindestrich folgt. Sie gibt an, welcher Text unmittelbar vor dem verlinkten Text stehen muss; dazwischen ist nur Leerraum zulässig. So kann der Browser den richtigen Text auswählen, wenn es mehrere Übereinstimmungen gibt.
- `-suffix` {{optional_inline}}
  - : Ein Bindestrich, auf den eine Zeichenfolge folgt. Sie gibt an, welcher Text unmittelbar nach dem verlinkten Text stehen muss; dazwischen ist nur Leerraum zulässig. So kann der Browser den richtigen Text auswählen, wenn es mehrere Übereinstimmungen gibt.

Unterstützende Browser scrollen zum ersten Textfragment im verlinkten Dokument, das mit der angegebenen Direktive übereinstimmt, und heben es hervor. Sie können auch mehrere Textfragmente in derselben URL angeben und hervorheben lassen, indem Sie sie durch kaufmännische Und-Zeichen (`&`) trennen.

### Hinweise zur Verwendung

- Zeichenfolgen, die als Werte für `textStart`, `textEnd`, `prefix-` und `-suffix` verwendet werden, müssen [prozentkodiert](/de/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent) sein. Darüber hinaus verlangt [der Standard](https://wicg.github.io/scroll-to-text-fragment/#syntax), dass das URL-sichere Bindestrichzeichen `'-'` ebenfalls prozentkodiert wird.
- Bei der Suche nach Übereinstimmungen wird die Groß- und Kleinschreibung nicht berücksichtigt.
- Die einzelnen Zeichenfolgen für `textStart`, `textEnd`, `prefix-` und `-suffix` müssen jeweils vollständig innerhalb desselben {{Glossary("Block-level_content", "Block-Level-Elements")}} liegen. Eine vollständige Übereinstimmung kann sich jedoch über mehrere Elementgrenzen erstrecken.
- Aus Sicherheitsgründen sollten Sie einen Link auf eine seitenübergreifende Seite bei Verwendung dieser Funktion in einem `noopener`-Kontext öffnen: Fügen Sie Ihren {{htmlelement("a")}}-Elementen `rel="noopener"` und Ihren [`window.open()`](/de/docs/Web/API/Window/open)-Aufrufen `noopener` hinzu.
- Textfragmente werden nur bei Navigationen berücksichtigt, die von Nutzenden ausgelöst werden.
- Textfragmente werden nur auf den Hauptframe angewendet. Text innerhalb von {{htmlelement("iframe")}}-Elementen wird nicht durchsucht, und eine Navigation innerhalb eines `iframe` aktiviert kein Textfragment.
- Websites, die diese Funktion deaktivieren möchten, können in Chromium-basierten Browsern einen [Document-Policy](https://wicg.github.io/document-policy/)-Headerwert senden, damit User Agents Textfragmente nicht verarbeiten:

  ```http
  Document-Policy: force-load-at-top
  ```

> [!NOTE]
> Wenn das angegebene Textfragment mit keinem Text im verlinkten Dokument übereinstimmt oder der Browser Textfragmente nicht unterstützt, wird das gesamte Textfragment ignoriert und stattdessen auf den Anfang des Dokuments verwiesen.

## Beispiele

### Textfragment mit textStart

- [https://example.com/#:~:text=for](https://example.com/#:~:text=for) scrollt zum ersten Vorkommen des Texts `for` im Dokument und hebt es hervor.
- [https://developer.mozilla.org/de/docs/Web/HTML/Reference/Elements/a#:~:text=human](/de/docs/Web/HTML/Reference/Elements/a#:~:text=human) scrollt zum ersten Vorkommen des Texts `human` im Dokument und hebt es hervor.
- [https://developer.mozilla.org/de/docs/Web/HTML/Reference/Elements/a#:~:text=linked%20URL](/de/docs/Web/HTML/Reference/Elements/a#:~:text=linked%20URL) scrollt zum ersten Vorkommen des Texts `linked URL` im Dokument und hebt es hervor.

### textStart und textEnd

- [https://developer.mozilla.org/de/docs/Web/HTML/Reference/Elements/a#:~:text=human,URL](/de/docs/Web/HTML/Reference/Elements/a#:~:text=human,url) scrollt zur ersten Textstelle, die mit `human` beginnt und mit `URL` endet, und hebt sie hervor.
- [https://developer.mozilla.org/de/docs/Web/HTML/Reference/Elements/a#:~:text=linked%20URL,defining%20a%20value](/de/docs/Web/HTML/Reference/Elements/a#:~:text=linked%20URL,defining%20a%20value) scrollt zur ersten Textstelle, die mit `linked URL` beginnt und mit `defining a value` endet, und hebt sie hervor. Beachten Sie, dass sich der hervorgehobene Text über mehrere Block-Level-Elemente erstreckt.

### Beispiele mit prefix- und/oder -suffix

- [https://example.com/#:~:text=it-,for](https://example.com/#:~:text=it-,for) scrollt zum zweiten Vorkommen des Texts `for` im Dokument und hebt es hervor.
- [https://developer.mozilla.org/de/docs/Web/HTML/Reference/Elements/a#:~:text=sent-,referrer](/de/docs/Web/HTML/Reference/Elements/a#:~:text=sent-,referrer) scrollt zum ersten Vorkommen des Texts `referrer`, vor dem unmittelbar `sent` steht, und hebt es hervor. Dies ist das fünfte Vorkommen von `referrer` im Dokument; ohne das Präfix würde das erste Vorkommen hervorgehoben.
- [https://developer.mozilla.org/de/docs/Web/HTML/Reference/Elements/a#:~:text=linked%20URL,-'s%20format](/de/docs/Web/HTML/Reference/Elements/a#:~:text=linked%20URL,-'s%20format) scrollt zum ersten Vorkommen des Texts `linked URL`, auf das unmittelbar `'s format` folgt, und hebt es hervor. Dies ist das fünfte Vorkommen von `linked URL` im Dokument; ohne das Suffix würde das erste Vorkommen hervorgehoben.
- [https://developer.mozilla.org/de/docs/Web/HTML/Reference/Elements/a#:~:text=downgrade%3A-,The%20Referer,be%20sent,-to%20origins](/de/docs/Web/HTML/Reference/Elements/a#:~:text=downgrade%3A-,The%20Referer,be%20sent,-to%20origins) scrollt zur Textstelle `The Referer ... be sent`, vor der `downgrade:` und nach der `to origins` steht, und hebt sie hervor. Dieses komplexere Beispiel zeigt, wie Sie mit einem Präfix und einem Suffix gezielt die Textstelle auswählen können, auf die Sie verlinken möchten. Entfernen Sie beispielsweise das Präfix und sehen Sie nach, welche Stelle dann gefunden wird.

### URLs mit mehreren Textfragmenten

Sie können mehrere Textfragmente in derselben URL angeben und hervorheben lassen, indem Sie sie durch kaufmännische Und-Zeichen (`&`) trennen. Hier sind zwei Beispiele:

- [https://developer.mozilla.org/de/docs/Web/HTML/Reference/Elements/a#:~:text=Causes&text=linked](/de/docs/Web/HTML/Reference/Elements/a#:~:text=causes&text=linked) scrollt zu den jeweils ersten Vorkommen der Zeichenfolgen `Causes` und `linked` und hebt sie hervor.
- [https://developer.mozilla.org/de/docs/Web/HTML/Reference/Elements/a#:~:text=linked%20URL,-'s%20format&text=Deprecated-,attributes,attribute](/de/docs/Web/HTML/Reference/Elements/a#:~:text=linked%20URL,-'s%20format&text=Deprecated-,attributes,attribute) scrollt zu zwei Textstellen und hebt sie hervor:
  - Das erste Vorkommen des Texts `linked URL`, auf das unmittelbar `'s format` folgt.
  - Die erste Textstelle, die mit `attributes` beginnt und mit `attribute` endet und vor der `Deprecated` steht.

Wenn eines oder mehrere Ihrer Textfragmente nicht hervorgehoben werden und Sie sicher sind, dass die Syntax korrekt ist, wird möglicherweise nur eine andere Stelle hervorgehoben als erwartet. Die Hervorhebung könnte vorhanden sein, aber außerhalb des sichtbaren Bereichs liegen.

### Darstellung übereinstimmender Textfragmente

Browser können den hervorgehobenen Text standardmäßig nach eigenem Ermessen gestalten. Das [CSS Pseudo-Elements Module Level 4](https://drafts.csswg.org/css-pseudo/#selectordef-target-text) definiert das Pseudoelement {{cssxref("::target-text")}}, mit dem Sie eine eigene Darstellung festlegen können.

In unserer [scroll-to-text-Demo](https://mdn.github.io/css-examples/target-text/index.html#:~:text=From%20the%20foregoing%20remarks%20we%20may%20gather%20an%20idea%20of%20the%20importance) verwenden wir beispielsweise folgendes CSS:

```css
::target-text {
  background-color: rebeccapurple;
  color: white;
}
```

Öffnen Sie den obigen Link in einem unterstützenden Browser, um die Wirkung zu sehen.

### Unterstützung der Funktion erkennen

Mit dem [`FragmentDirective`](/de/docs/Web/API/FragmentDirective)-Objekt, auf das über die Eigenschaft [`Document.fragmentDirective`](/de/docs/Web/API/Document/fragmentDirective) zugegriffen wird, können Sie prüfen, ob ein Browser Textfragmente unterstützt.

Führen Sie Folgendes in den Entwicklertools eines unterstützenden Browsers aus, während ein Tab mit einem oder mehreren gefundenen Textfragmenten geöffnet ist:

```js
document.fragmentDirective;
// returns an empty FragmentDirective object, if supported
// undefined otherwise
```

Derzeit dient diese Funktion hauptsächlich dazu, die Unterstützung zu erkennen. In Zukunft könnte das `FragmentDirective`-Objekt zusätzliche Informationen enthalten.

## Referenz

### API

- [`FragmentDirective`](/de/docs/Web/API/FragmentDirective)
  - : Ein Objekt, das die Textfragmente repräsentiert. Es ist derzeit leer und dient hauptsächlich dazu, die Unterstützung der Funktion zu erkennen.
- [`Document.fragmentDirective`](/de/docs/Web/API/Document/fragmentDirective)
  - : Gibt die [`FragmentDirective`](/de/docs/Web/API/FragmentDirective) für das aktuelle Dokument zurück.

### CSS

- {{cssxref("::target-text")}}
  - : Repräsentiert die hervorgehobenen Textfragmente im aktuellen Dokument. Damit können Sie deren Darstellung anpassen.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Kühn dorthin verlinken, wo noch niemand verlinkt hat: Textfragmente](https://web.dev/articles/text-fragments)
