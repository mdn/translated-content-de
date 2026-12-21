---
title: Tracking
slug: Web/Privacy/Tracking
l10n:
  sourceCommit: 3e7da1d2a751f3295e23ba1f394eea58da14a189
---

**Tracking** bezeichnet das Sammeln und Verknüpfen von Informationen über die Aktivitäten einer Person auf mehreren Websites. Dadurch kann ein Tracker ein Profil erstellen, das zahlreiche persönliche Informationen enthalten oder Rückschlüsse darauf ermöglichen kann.

Ein Grund für Tracking ist, dass der Browserverlauf einer Person insbesondere für die Werbebranche wertvoll ist: Er ermöglicht es, Werbung gezielt auf ihre Interessen auszurichten. Das kann die Privatsphäre erheblich verletzen, denn der Browserverlauf kann sensible Einzelheiten über Aktivitäten, Überzeugungen und Beziehungen offenlegen. Solche Informationen werden häufig ohne Wissen oder Einwilligung der betroffenen Person gesammelt und an Dritte weitergegeben. Deshalb versuchen Browser und Browser-Erweiterungen, Websites daran zu hindern, Nutzer zu verfolgen.

In der ersten Hälfte dieses Leitfadens betrachten wir die wichtigsten Methoden von Trackern:

- [Zustandsbehaftetes Tracking](#zustandsbehaftetes_tracking): Die clientseitige Komponente des Trackers speichert eine Kennung für die Person und sendet sie an den Server des Trackers, wenn die Person eine erfasste Seite besucht.

- [Fingerprinting](#fingerprinting): Ähnlich wie beim zustandsbehafteten Tracking wird eine Kennung verwendet. Statt sie zu speichern, leitet der Tracker sie jedoch aus charakteristischen Merkmalen der Umgebung der Person ab.

- [Navigationsbasiertes Tracking](#navigationsbasiertes_tracking): Bei einer Navigation wird eine Nutzerkennung von der verlinkenden Website an die Zielwebsite übertragen, beispielsweise über einen URL-Parameter.

- [Bounce-Tracking](#bounce-tracking): Eine Variante des navigationsbasierten Trackings, bei der eine Navigation zunächst zu einem Drittanbieter-Tracker führt, bevor sie zum beabsichtigten Ziel weitergeleitet wird.

In der zweiten Hälfte betrachten wir die [Schutzmaßnahmen](#anti-tracking), die Browser gegen Tracker implementiert haben.

## Zustandsbehaftetes Tracking

Beim _zustandsbehafteten Tracking_ besteht der Tracker aus einem Server, der Informationen über verfolgte Personen verwaltet, und einer Clientkomponente. Diese ist in zahlreiche Webseiten eingebettet, die eine Person besuchen könnte.

Für den Tracker gibt es meist einen guten Grund, andere Websites zum Einbetten seiner Clientkomponente zu bewegen. Beispielsweise könnte er eine Social-Media-Website betreiben und kleine clientseitige Komponenten bereitstellen, mit denen andere Websites das Teilen ihrer Seiten auf einem Social-Media-Profil ermöglichen.

Die eingebettete Clientkomponente speichert eine Kennung für die Person im clientseitigen Speicher des Browsers. Immer wenn die Person eine Seite lädt, in die die Komponente eingebettet ist, sendet diese die Kennung an den Server. Der Server fügt die Seite daraufhin der Liste der Seiten hinzu, die mit dieser Person verknüpft sind.

![Zwei Seiten, cat-videos.example und yak-videos.example, betten jeweils eine Tracker-Clientkomponente ein. Beide Komponenten lesen die Nutzerkennung 123456 aus dem Tracker-Speicher des Browsers und melden den Besuch an den Tracker-Server, der beide Seiten unter dieser Kennung erfasst.](stateful-tracking.svg)

In dieser Architektur ist die eingebettete Clientkomponente eine _Drittanbieterressource_. Im nächsten Abschnitt betrachten wir den Unterschied zwischen Erst- und Drittanbietern genauer.

### Erst- und Drittanbieter

Wenn eine Person eine Website besucht, zeigt die Adressleiste des Browsers den Namen der {{Glossary("site", "Website")}} an. Auch der Inhalt der Website macht deutlich, mit wem die Person interagiert. Alle von dieser Website bereitgestellten Ressourcen – darunter Dokumente, Skripte, Stylesheets und Bilder – sind _Erstanbieterressourcen_. Ressourcen, die von einer anderen Website bereitgestellt werden, sind _Drittanbieterressourcen_.

Häufige Beispiele für Drittanbieterressourcen sind:

- Unterressourcen wie Skripte oder Bilder, die beispielsweise mithilfe von {{htmlelement("script")}}- oder {{htmlelement("img")}}-Tags in das Dokument des Erstanbieters geladen, aber von einer anderen Website bereitgestellt werden.

- Ein separates Dokument mit eigenen Unterressourcen, das von einer anderen Website bereitgestellt und innerhalb eines {{htmlelement("iframe")}} in das Dokument des Erstanbieters eingebettet wird. In diesem Fall wird das Drittanbieterdokument in einem eigenen Kontext geladen, der gemäß den Regeln der [Same-Origin-Policy](/de/docs/Web/Security/Defenses/Same-origin_policy) vom Erstanbieter isoliert ist.

![Eine Seite auf cat-videos.example lädt Erstanbieterressourcen (script.js und img.png) von ihrer eigenen Website und Drittanbieterressourcen (einen iframe, ein Skript und ein Bild) von tracker.example.](first-and-third-party.svg)

Im obigen Beispiel beabsichtigen Nutzer möglicherweise nicht, mit der Website `third-party.example` zu interagieren, oder wissen nicht einmal, dass sie existiert. Das macht Tracking aus Sicht des Datenschutzes besonders problematisch: Es verletzt das Prinzip der [_Transparenz_](/de/docs/Web/Privacy/Privacy_primer#requesting_personal_data), nach dem Nutzer wissen sollten, wie und mit wem ihre personenbezogenen Daten geteilt werden. Da sie direkt mit dem Erstanbieter interagieren, ist die Annahme nicht unvernünftig, dass sie Daten, die sie diesem Anbieter mitteilen, mit ihm teilen möchten. Die Beteiligung eines Drittanbieters ist ihnen dagegen in der Regel nicht ersichtlich – und damit auch nicht, dass dieser möglicherweise Daten über sie sammelt.

### Zustandsbehaftetes Tracking mit Drittanbieter-Cookies

Tracker können Kennungen mit verschiedenen clientseitigen Speicher-APIs ablegen, etwa mit [local storage](/de/docs/Web/API/Web_Storage_API) oder [IndexedDB](/de/docs/Web/API/IndexedDB_API). Meist verwenden sie jedoch [Cookies](/de/docs/Web/HTTP/Guides/Cookies).

Ein wesentlicher Vorteil von Cookies für Tracker ist, dass der Server die Kennung in seiner Antwort auf eine HTTP-Anfrage setzen kann. Der Browser sendet sie bei späteren Anfragen an diesen Server automatisch mit, sofern das Cookie mit `SameSite=None` und `Secure` gesetzt wurde.
Dadurch lässt sich die Clientseite eines Trackers ausschließlich mit HTML-Elementen implementieren; aktives Skripting ist nicht erforderlich.

Um Cookies zu verwenden, setzt ein Tracker beispielsweise den folgenden Ablauf um:

1. Die Zielseiten betten eine vom Tracker bereitgestellte Drittanbieterressource ein. Das könnte etwa ein Bild oder ein {{htmlelement("iframe")}} mit einer Werbeanzeige sein.
2. Wenn eine Person eine der Zielseiten lädt, fordert der Browser die Drittanbieterressource vom Server des Trackers an. Enthält die Anfrage noch keine Cookies, erzeugt der Server eine Kennung für die Person und setzt sie in der Antwort als Cookie.
3. Wenn dieselbe Person später eine weitere Zielseite lädt, fordert der Browser die Drittanbieterressource erneut an. Die Anfrage enthält nun das zuvor gesetzte Cookie. So weiß der Server, dass dieselbe Person – oder zumindest dasselbe Browserprofil – beide Seiten besucht hat.

![Diagramm zur Verwendung von Drittanbieter-Cookies durch einen Tracker.](tracking-cookies.svg)

Die in diesem Fall ausgetauschten Cookies gehören zu einer anderen Website als der Hauptseite. Die Hauptseite, deren URL in der Adressleiste steht, ist die Website, die die Person besuchen möchte; die Cookies gehören dagegen zur Website des Trackers. Solche Cookies heißen _Drittanbieter-Cookies_. Ein großer Teil der Bemühungen von Browsern, Tracking zu verhindern, besteht darin, ihre Verwendung zu blockieren oder einzuschränken.

> [!NOTE]
> Drittanbieter-Cookies werden auch als _websiteübergreifende Cookies_ bezeichnet.

### Verdecktes zustandsbehaftetes Tracking

Verdecktes zustandsbehaftetes Tracking ist eine Variante des zustandsbehafteten Trackings. Dabei speichern Tracker Kennungen nicht über clientseitige Speicher-APIs, sondern in Bereichen der Webplattform, die nicht als allgemeiner Speicher vorgesehen sind.

Ein Beispiel ist {{Glossary("HSTS", "HTTP Strict Transport Security (HSTS)")}}: Eine Website teilt dem Browser mit, dass er für Verbindungen immer [HTTPS](/de/docs/Web/Security/Defenses/Transport_Layer_Security) verwenden soll, selbst wenn die URL HTTP als Schema angibt. Dadurch kann eine einzelne Domain ein Bit Information speichern. Registriert ein Tracker mehrere Domains und veranlasst den Browser, Ressourcen von ihnen zu laden, kann er eine vollständige Kennung codieren. Weitere Einzelheiten zu dieser Technik finden Sie unter [Schutz vor HSTS-Missbrauch](https://webkit.org/blog/8146/protecting-against-hsts-abuse/).

Solche gespeicherten Kennungen werden mitunter „Supercookies“ genannt, weil sie beim Löschen von Cookies im Browser erhalten bleiben. Genau das macht sie für Tracker attraktiv.

Jede Form von Web-Tracking schadet in der Regel der Privatsphäre. Bei Tracking über Speicher-APIs haben Nutzer, Browser und Browser-Erweiterungen jedoch mehr Möglichkeiten zur Kontrolle als bei verdeckten Methoden.

Beispielsweise:

- Die Entwicklertools des Browsers können gespeicherte Cookies anzeigen.
- Nutzer können Cookies löschen.
- Browser und Browser-Erweiterungen können Cookies entsprechend den Einstellungen der Nutzer automatisch löschen.

Selbst wenn Nutzer diese Werkzeuge nicht verwenden, können Datenschutzforschende und -organisationen damit Tracking erkennen und darauf aufmerksam machen. Das unterstützt die Entwicklung von Werkzeugen und Vorschriften zum Schutz der Privatsphäre aller Nutzer.

Verdecktes Tracking ist schädlicher, weil es versucht, sich dieser Sichtbarkeit und Kontrolle zu entziehen.

Weitere Einzelheiten finden Sie in [Unsanctioned Web Tracking](https://www.w3.org/2001/tag/doc/unsanctioned-tracking/) des W3C.

## Fingerprinting

Fingerprinting ähnelt dem verdeckten zustandsbehafteten Tracking. Die Kennung – der Fingerabdruck – wird jedoch nicht vom Tracker gespeichert, sondern aus charakteristischen Merkmalen der Umgebung einer Person abgeleitet.

Der Tracker kann diese Merkmale zu einem Fingerabdruck kombinieren, der häufig ausreicht, um einen einzelnen Browser eindeutig zu identifizieren.

Es gibt zwei Hauptarten: _passives_ und _aktives_ Fingerprinting.

Passives Fingerprinting nutzt Merkmale, die sich beobachten lassen, ohne dass die Website Code auf dem Gerät der Person ausführen muss. Dazu gehören:

- die IP-Adresse des Geräts
- HTTP-Anfrage-Header, insbesondere der {{httpheader("User-Agent")}}-Header
- Einzelheiten der TLS-Verbindung, beispielsweise die verfügbaren Cipher Suites

Beim aktiven Fingerprinting führt die Website Code auf dem Gerät aus, um zusätzliche Merkmale zu ermitteln, beispielsweise:

- die auf dem System verfügbaren Video- oder Audio-Codecs
- die auf dem System installierten Schriftarten
- die Größe und Auflösung des Bildschirms

Aktives Fingerprinting kann Trackern einen wesentlich genaueren Fingerabdruck liefern, der eher ausreicht, um eine Person zu identifizieren. Für Browser ist es allerdings leichter zu erkennen und daher leichter zu bekämpfen.

Da Fingerprinting die Sichtbarkeit und Kontrolle durch Nutzer umgeht, gilt es ebenso wie [verdecktes zustandsbehaftetes Tracking](#verdecktes_zustandsbehaftetes_tracking) als verdeckte Methode.

## Navigationsbasiertes Tracking

Beim navigationsbasierten Tracking wird eine Navigation genutzt, um eine Nutzerkennung von der verlinkenden Website an das Ziel zu übertragen. Meist wird die Kennung dem Link hinzugefügt – eine Technik, die als _Link Decoration_ bezeichnet wird:

```html
<a href="https://cat-videos.example/resource?userId=123456">More cats!</a>
```

Navigationsbasiertes Tracking unterscheidet sich etwas von den bisher betrachteten Methoden: Es verwendet nicht zwangsläufig eine eingebettete Drittanbieterressource. Außerdem werden die Daten nicht immer an einen für die Person unsichtbaren Drittanbieter weitergegeben; sie können auch von einer Erstanbieter-Website an eine andere übertragen werden.

## Bounce-Tracking

Bounce-Tracking, auch Redirect-Tracking genannt, ist eine Variante des navigationsbasierten Trackings. Der Link führt dabei zunächst zum Tracker statt zum erwarteten Ziel. Der Tracker kann Cookies setzen und empfangen, bevor er den Browser sofort an das erwartete Ziel weiterleitet. Das kann so schnell geschehen, dass die Person es nicht bemerkt.

![Ein Link auf cat-videos.example führt zu tracker.example und enthält more-cat-videos.example als Weiterleitungsparameter. Der Browser navigiert zu tracker.example. Dort werden Erstanbieter-Cookies gesetzt und gelesen, bevor der Browser zu more-cat-videos.example weitergeleitet wird.](redirect-tracking.svg)

Für Tracker hat Bounce-Tracking den Vorteil, dass es auch funktioniert, wenn der Browser Drittanbieter-Cookies blockiert oder einschränkt. Da der Browser zum Tracker navigiert ist, gilt dieser vorübergehend als Erstanbieter und darf daher Cookies setzen und empfangen.

## Anti-Tracking

Weil Tracking die Privatsphäre erheblich verletzen kann, haben Browser und Browser-Erweiterungen verschiedene Techniken entwickelt und implementiert, um Websites am Verfolgen von Nutzern zu hindern. Dieser Abschnitt gibt einen Überblick über die Techniken der Browser.

Zunächst betrachten wir jedoch einige Gründe, weshalb Browser die von Trackern verwendeten Techniken nicht einfach vollständig deaktivieren können.

> [!NOTE]
> In diesem Abschnitt sprechen wir von Anti-Tracking-Maßnahmen der _Browser_. Browser-Erweiterungen sind jedoch ebenfalls ein wichtiger Bestandteil des Schutzes vor Tracking und verwenden viele der hier beschriebenen Techniken.
>
> Insbesondere in weit verbreiteten Browsern können Erweiterungen Tracker sogar wirksamer blockieren, weil sie konsequenter entscheiden können, welche Ressourcen blockiert werden.

### Herausforderungen beim Anti-Tracking

Zwei Aspekte machen es für Browser unpraktikabel, die von Trackern verwendeten Techniken einfach zu deaktivieren: Erstens gibt es legitime Anwendungen für diese Techniken. Zweitens kann das Unterbinden von Tracking die Funktion von Websites beeinträchtigen.

#### Legitime Anwendungen von Tracking-Techniken

Die für Tracking verwendeten Techniken haben auch legitime Anwendungen. Für einen Browser kann es schwierig sein, zwischen legitimer und unerwünschter Verwendung zu unterscheiden.

Wenn wir beispielsweise über websiteübergreifendes Tracking sprechen, verwenden wir eine {{glossary("site", "specific definition of \"site\"")}}. Es gibt jedoch Situationen, in denen Nutzer zwei Server als Teil derselben Organisation ansehen, obwohl sie technisch unterschiedliche Websites sind. Das kann etwa der Fall sein, wenn eine Organisation Websites in verschiedenen Ländern betreibt, beispielsweise `example.co.uk` und `example.ca`. Nutzer könnten erwarten, dass ihr Anmeldestatus oder ihre Einstellungen auf beiden Websites erhalten bleiben. Dafür müssen die Websites etwas implementieren, das technisch unter unsere Definition von Tracking fällt.

Auch bei der [föderierten Anmeldung](/de/docs/Web/Security/Authentication/Federated_identity) müssen Websites Zustandsinformationen austauschen: Die Website, bei der sich die Person anmelden möchte, muss sich mit dem {{Glossary("identity_provider", "Identitätsanbieter")}} abstimmen. [Manche Implementierungen sind dabei auf Drittanbieter-Cookies angewiesen](/de/docs/Web/Security/Authentication/Federated_identity#third-party_cookies).

#### Anti-Tracking und die Zuverlässigkeit von Websites

Eine Website, die Nutzer verfolgt, funktioniert möglicherweise nicht mehr richtig, wenn ihr Tracker blockiert wird. Beispielsweise könnte ihr Code voraussetzen, dass der Tracker vorhanden ist, und andernfalls fehlschlagen.

In solchen Fällen müssen Browser manchmal abwägen, ob der Schaden durch das Zulassen des Trackers größer ist als der Nutzen der Website. Unter anderem deshalb bieten Browser konfigurierbare Anti-Tracking-Stufen an: Nutzer können selbst entscheiden, welcher Ausgleich ihren Prioritäten entspricht.

### Anti-Tracking-Techniken

Dieser Abschnitt gibt einen Überblick über die wichtigsten Schutzmaßnahmen, die Browser gegen Tracking einsetzen. In der Regel kombinieren sie mehrere Techniken und wenden je nach Situation und Konfiguration unterschiedliche Maßnahmen an – beispielsweise, wenn privates Surfen aktiviert ist.

#### Tracker erkennen

Manche Anti-Tracking-Techniken richten sich gegen jede Ressource, die eine bestimmte Funktion nutzt. Ein Browser könnte beispielsweise alle Drittanbieter-Cookies einschränken. Für ein gezielteres Vorgehen versuchen Browser jedoch mitunter, Ressourcen zu erkennen, bei denen es sich wahrscheinlich um Tracker handelt.

So kann ein Browser zwischen Trackern und Websites unterscheiden, die dieselben Techniken für legitime Zwecke einsetzen. Gegen Tracker kann er dadurch strengere Maßnahmen ergreifen.

Browser verwenden hauptsächlich zwei Methoden, um Tracker zu erkennen:

- **Listen bekannter Tracker**: Browser erkennen Tracker mitunter anhand einer Liste von Domains, die bekanntermaßen Tracker bereitstellen. Die Einträge können nach Zweck oder Technik des Trackings klassifiziert sein. Bei der Verarbeitung von Ressourcenanfragen prüft der Browser die Liste und entscheidet, ob er das Laden vollständig blockiert oder die Möglichkeiten der Ressource einschränkt. Der größte Nachteil solcher Listen ist, dass sie laufend gepflegt werden müssen.

- **Verhaltensanalyse**: Browser erkennen wahrscheinliche Tracker mitunter anhand ihres Verhaltens – beispielsweise daran, wie häufig eine Domain als Drittanbieter oder in iframes erscheint oder Weiterleitungen auslöst.

#### Bekannte Tracker blockieren

Hat ein Browser eine Ressource als Tracker erkannt, kann er ihr Laden vollständig blockieren. Aus Datenschutzsicht ist das die sicherste Option. Zugleich steigt das Risiko, dass die einbettende Website nicht mehr funktioniert – entweder weil der Inhalt des Trackers ein wichtiger Bestandteil der Website ist oder weil der Code der Website seine Anwesenheit voraussetzt.

Deshalb ist das vollständige Blockieren von Trackern oft nicht die Standardeinstellung, kann aber von Nutzern aktiviert werden.

#### Speicher-APIs blockieren

Als weniger einschneidende Maßnahme können Browser das Laden einer Ressource zulassen, ihr aber das Lesen und Schreiben von Daten im Gerätespeicher verwehren. Das betrifft Cookies, local storage, IndexedDB und Caches. Diese Maßnahme sollte gegen Tracking wirksam sein, das auf dem [Speichern von Kennungen über Web-Speicher-APIs](#zustandsbehaftetes_tracking) beruht.

#### Partitionierter Speicher

Eine weniger strenge Alternative zum Blockieren des Zugriffs auf Speicher-APIs ist _partitionierter Speicher_.

Ein eingebetteter Drittanbieter-Tracker kann eine Nutzerkennung auf verschiedenen Websites speichern und wieder abrufen, weil der Zugriff auf seinen Speicherbereich normalerweise nur von seiner eigenen {{Glossary("origin", "Origin")}} abhängt. Ein Tracker von `tracker.com` kann also auf denselben Speicher zugreifen, unabhängig davon, ob er in `example.co.uk` oder `example.ca` eingebettet ist.

![Diagramm, das zeigt, wie ein Tracker mit nicht partitioniertem Speicher Daten websiteübergreifend verknüpfen kann.](unpartitioned-storage.svg)

Bei partitioniertem Speicher hängt der Zugriff auf einen Speicherbereich nicht nur von der Origin der eingebetteten Ressource ab, sondern auch von der Website des Top-Level-Dokuments. Ein Tracker von `tracker.com` greift somit je nach einbettender Seite auf einen anderen Speicherbereich zu. Dadurch kann er diese beiden Einbettungen nicht miteinander verknüpfen.

![Diagramm, das zeigt, wie ein Tracker Daten bei Verwendung von partitioniertem Speicher nicht websiteübergreifend verknüpfen kann.](partitioned-storage.svg)

Dies wird auch _Double-Keying_ genannt: Der Speicher für eingebettete Inhalte wird über die Kombination aus der Origin des eingebetteten Inhalts und der Website des Top-Level-Dokuments zugeordnet und abgerufen.

Partitionierung lässt sich nicht nur auf [Speicher-APIs der Webplattform](#tracking_using_client-side_storage_apis) wie Cookies, [`local storage`](/de/docs/Web/API/Window/localStorage) und [IndexedDB](/de/docs/Web/API/IndexedDB_API) anwenden, sondern auch auf andere Möglichkeiten, mit denen ein Tracker Zustandsinformationen erhalten kann. Dazu gehören Methoden des [verdeckten zustandsbehafteten Trackings](#verdecktes_zustandsbehaftetes_tracking), etwa der HTTP-Cache. Ein in eine Seite eingebetteter Tracker würde dann beispielsweise nicht dieselben zwischengespeicherten HTTP-Ressourcen sehen wie derselbe Tracker auf einer anderen Seite.

Weitere Einzelheiten, einschließlich einer Liste aller bekannten Browser-Zustandsinformationen, die von der Partitionierung betroffen sein könnten, finden Sie unter [Partitionierung clientseitigen Speichers](https://privacycg.github.io/storage-partitioning/).

#### Schutz vor Link Decoration

Um Link Decoration entgegenzuwirken, können Browser Linkparameter entfernen, die offenbar für Tracking verwendet werden.

#### Schutz vor Bounce-Tracking

Wie beschrieben ermöglicht [Bounce-Tracking](#bounce-tracking), auch Redirect-Tracking genannt, einem Tracker beim Schreiben in oder Lesen aus dem Speicher als Erstanbieter aufzutreten. So kann er Beschränkungen für eingebettete Inhalte umgehen.

Die Spezifikation [Navigational Tracking Mitigations](https://privacycg.github.io/nav-tracking-mitigations/) beschreibt eine Schutzmaßnahme gegen Bounce-Tracking. Dabei:

- markiert der Browser Websites, über die eine Navigation weitergeleitet wurde;
- prüft er regelmäßig, ob die Person innerhalb eines bestimmten Zeitraums direkt mit einer markierten Website interagiert hat. Der Zeitraum ist konfigurierbar; die Spezifikation schlägt 45 Tage vor. Als Interaktion gelten beispielsweise das Anklicken von Schaltflächen oder Eingaben;
- löscht der Browser den Speicher einer markierten Website, wenn die Person im festgelegten Zeitraum nicht mit ihr interagiert hat.

Diese Schutzmaßnahme wird im Allgemeinen nur angewendet, wenn Drittanbieter-Cookies blockiert oder Drittanbieter-Speicher partitioniert werden. Der Grund dafür ist, dass Bounce-Tracking gerade dazu dient, Beschränkungen für Drittanbieter-Speicher zu umgehen. Ohne solche Beschränkungen haben Tracker keinen Anlass, diese Technik einzusetzen.

#### Schutz vor Fingerprinting

Zum Schutz vor Fingerprinting versuchen Browser, Websites möglichst wenige unterscheidungskräftige Informationen bereitzustellen. Die Menge solcher Informationen wird mitunter als _Fingerprinting-Oberfläche_ bezeichnet.

Um diese Oberfläche zu verkleinern, werden Browser-APIs, die für Fingerprinting genutzt werden können, bewusst so implementiert, dass sie weniger genaue Informationen zurückgeben. Beispielsweise liefert die Eigenschaft [`navigator.hardwareConcurrency`](/de/docs/Web/API/Navigator/hardwareConcurrency) die Anzahl der logischen Prozessoren, die dem Browser zur Verfügung stehen. Statt die tatsächliche Anzahl zu melden, können Browser stets denselben Wert oder einen von zwei möglichen Werten zurückgeben.

Solche ungenaueren Ergebnisse machen die APIs weniger nützlich. Der Schutz vor Fingerprinting erfordert daher oft einen Kompromiss zwischen Nutzen und Privatsphäre. Auch deshalb bieten Browser häufig verschiedene Schutzstufen an. In einer stärker auf Datenschutz ausgerichteten Konfiguration könnte ein Browser beispielsweise für die aktuelle Zeitzone oder das Gebietsschema immer denselben Wert zurückgeben. Solche Änderungen können die Zuverlässigkeit von Websites erheblich beeinträchtigen.

Browser können Fingerprinting auch erschweren, indem sie APIs, die unterscheidungskräftige Informationen preisgeben, gar nicht erst implementieren, sofern das Risiko größer erscheint als ihr Nutzen.

Der Schutz vor Fingerprinting wird sowohl von einzelnen Browserherstellern als auch im Prozess der Webstandardisierung entwickelt. Von Personen, die Standards entwickeln, wird erwartet, dass sie die Datenschutzfolgen neuer Web-APIs berücksichtigen und Schutzmaßnahmen in deren Entwurf einbeziehen. Ausführliche Informationen dazu finden Sie unter [Fingerprinting in Webspezifikationen eindämmen](https://www.w3.org/TR/fingerprinting-guidance/).

### Beschränkungen lockern

Im Abschnitt [Herausforderungen beim Anti-Tracking](#herausforderungen_beim_anti-tracking) haben wir gesehen, dass zu strenge Beschränkungen legitime Anwendungen von Tracking-Techniken verhindern und die Zuverlässigkeit von Websites beeinträchtigen können.

Zum Abschluss betrachten wir zwei Methoden, mit denen Browser ihre Beschränkungen für Websites _lockern_ können, um solche Probleme zu vermeiden.

#### Heuristische Ansätze

Bei diesen Ansätzen erkennen Browser Muster, bei denen Nutzer aktiv an einer Interaktion mit einem Drittanbieter beteiligt sind. Besonders relevant sind Muster, die auf eine der [legitimen Anwendungen von Tracking-Techniken](#legitime_anwendungen_von_tracking-techniken) hindeuten, etwa eine föderierte Anmeldung. Erkennt ein Browser ein solches Muster, kann er die Speicherbeschränkungen lockern, die er normalerweise für Drittanbieterinhalte durchsetzt.

#### Storage Access API

Die [Storage Access API](/de/docs/Web/API/Storage_Access_API) ermöglicht es einem Skript, durch Aufrufen der API [`Document.requestStorageAccess()`](/de/docs/Web/API/Document/requestStorageAccess) Zugriff auf [nicht partitionierten](#partitionierter_speicher) Speicher anzufordern.

Bei einer solchen Anfrage kann der Browser die Person fragen, ob er den Zugriff gewähren soll. Er kann aber auch eigene Regeln anwenden. Dazu können Hinweise gehören, dass der Drittanbieter an einer föderierten Anmeldung beteiligt ist, sowie benutzerdefinierte Regeln, die den Zugriff auf nicht partitionierten Speicher erlauben oder verweigern.

## Siehe auch

- [Partitionierung clientseitigen Speichers](https://privacycg.github.io/storage-partitioning/) (Privacy Community Group)
- [Maßnahmen gegen navigationsbasiertes Tracking](https://privacycg.github.io/nav-tracking-mitigations/) (Privacy Community Group)
- [Die Storage Access API](https://privacycg.github.io/storage-access/) (Privacy Community Group)
- [Nicht genehmigtes Web-Tracking](https://www.w3.org/2001/tag/doc/unsanctioned-tracking/) (W3C Technical Architecture Group)
- [Fingerprinting in Webspezifikationen eindämmen](https://www.w3.org/TR/fingerprinting-guidance/) (W3C)
- [Tracking-Schutz in WebKit](https://webkit.org/tracking-prevention/) (webkit.org)
- [Mozillas Anti-Tracking-Richtlinie](https://wiki.mozilla.org/Security/Anti_tracking_policy) (mozilla.org)
- [Fingerprinting in der Praxis](https://fingerprinting.study/) (fingerprinting.study)
- [Schützen Sie Ihre Spuren](https://coveryourtracks.eff.org/) (eff.org)
