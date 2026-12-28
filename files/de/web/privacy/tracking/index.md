---
title: Tracking
slug: Web/Privacy/Tracking
l10n:
  sourceCommit: db8bd6d72258b5879def624f7198c23ba5a3d9b2
---

**Tracking** bezeichnet das Sammeln und Verknüpfen von Informationen über die Aktivitäten einer Person auf mehreren Websites. Dadurch kann ein Tracker ein Profil dieser Person erstellen, das zahlreiche personenbezogene Informationen enthalten oder Rückschlüsse darauf ermöglichen kann.

Ein Grund für Tracking ist, dass der Browserverlauf einer Person wertvoll ist, insbesondere für die Werbebranche: Er ermöglicht es, Werbung gezielt auf die Interessen dieser Person abzustimmen. Das kann die Privatsphäre erheblich beeinträchtigen. Browserverläufe können sensible Einzelheiten über Aktivitäten, Überzeugungen und Beziehungen offenlegen. Solche Informationen werden häufig ohne Wissen oder Einwilligung der betroffenen Person gesammelt und an Dritte weitergegeben. Deshalb versuchen Browser und Browser-Erweiterungen, das Tracking von Nutzern durch Websites zu verhindern.

In der ersten Hälfte dieses Leitfadens betrachten wir die wichtigsten Methoden von Trackern:

- [Zustandsbehaftetes Tracking](#zustandsbehaftetes_tracking): Der clientseitige Teil des Trackers speichert eine Kennung für die Person und sendet sie an den Server des Trackers, wenn die Person eine erfasste Seite besucht.

- [Fingerprinting](#fingerprinting): Ähnlich wie beim zustandsbehafteten Tracking wird eine Kennung verwendet. Statt sie zu speichern, leitet der Tracker sie jedoch aus unterscheidbaren Merkmalen der Umgebung der Person ab.

- [Navigationsbasiertes Tracking](#navigationsbasiertes_tracking): Eine Navigation wird genutzt, um eine Nutzerkennung von der verlinkenden Website an das Ziel zu übertragen, beispielsweise über einen URL-Parameter.

- [Bounce-Tracking](#bounce-tracking): Eine Variante des navigationsbasierten Trackings, bei der die Navigation zunächst zu einem Tracker eines Drittanbieters führt und erst danach zum beabsichtigten Ziel weitergeleitet wird.

In der zweiten Hälfte betrachten wir die [Schutzmaßnahmen](#schutz_vor_tracking), die Browser zum Schutz vor Trackern implementiert haben.

## Zustandsbehaftetes Tracking

Beim _zustandsbehafteten Tracking_ besteht der Tracker aus einem Server, der Informationen über erfasste Personen verwaltet, und einer Client-Komponente. Diese ist in zahlreiche Webseiten eingebettet, die eine Person möglicherweise besucht.

Der Tracker hat in der Regel einen guten Grund, andere Websites zum Einbetten seines Clients zu bewegen. Beispielsweise könnte er eine Social-Media-Website betreiben und kleine clientseitige Komponenten bereitstellen, mit denen andere Websites ihren Besuchern ermöglichen, die einbettende Seite in ihrem Social-Media-Profil zu teilen.

Der eingebettete Client speichert im clientseitigen Speicher des Browsers eine Kennung für die Person. Jedes Mal, wenn diese eine Seite lädt, in die der Client eingebettet ist, sendet der Client die Kennung an den Server. Dieser fügt die Seite der Liste der mit dieser Person verknüpften Seiten hinzu.

![Zwei Seiten, cat-videos.example und yak-videos.example, betten jeweils einen Tracker-Client ein. Jeder Client liest die Nutzerkennung 123456 aus dem Tracker-Speicher des Browsers und meldet den Besuch an den Tracker-Server, der beide Seiten dieser Kennung zuordnet.](stateful-tracking.svg)

In dieser Architektur ist die eingebettete Client-Komponente eine _Drittanbieterressource_. Im nächsten Abschnitt betrachten wir den Unterschied zwischen Erst- und Drittanbietern genauer.

### Erst- und Drittanbieter

Wenn eine Person eine Website besucht, zeigt die Adressleiste des Browsers den Namen der {{Glossary("site", "Site")}} an. Auch der Inhalt der Site macht deutlich, mit wem die Person interagiert. Alle von dieser Site bereitgestellten Ressourcen – darunter Dokumente, Skripte, Stylesheets und Bilder – sind _Erstanbieterressourcen_. Ressourcen, die von einer anderen Site bereitgestellt werden, sind _Drittanbieterressourcen_.

Häufige Beispiele für Drittanbieterressourcen sind:

- Unterressourcen wie Skripte oder Bilder, die beispielsweise über {{htmlelement("script")}}- oder {{htmlelement("img")}}-Tags in das Dokument des Erstanbieters geladen, aber von einer anderen Site bereitgestellt werden.

- Ein separates Dokument mit eigenen Unterressourcen, das von einer anderen Site bereitgestellt und über ein {{htmlelement("iframe")}} in das Dokument des Erstanbieters eingebettet wird. In diesem Fall wird das Drittanbieterdokument in einem eigenen Kontext geladen, der gemäß der [Same-Origin-Policy](/de/docs/Web/Security/Defenses/Same-origin_policy) vom Erstanbieter isoliert ist.

![Eine Seite auf cat-videos.example lädt Erstanbieterressourcen (script.js und img.png) von der eigenen Site sowie Drittanbieterressourcen (ein iframe, ein Skript und ein Bild) von tracker.example.](first-and-third-party.svg)

Im obigen Beispiel haben die Nutzer möglicherweise nicht vor, mit der Site `third-party.example` zu interagieren, und wissen unter Umständen nicht einmal, dass sie existiert. Das macht Tracking für die Privatsphäre besonders problematisch: Es verletzt den Grundsatz der [_Transparenz_](/de/docs/Web/Privacy/Privacy_primer#requesting_personal_data), nach dem Nutzer wissen sollten, wie und mit wem ihre personenbezogenen Daten geteilt werden. Da Nutzer direkt mit dem Erstanbieter interagieren, ist die Annahme nicht abwegig, dass sie die dort angegebenen Daten mit ihm teilen möchten. Die Beteiligung eines Drittanbieters ist für sie dagegen normalerweise nicht erkennbar – und damit auch nicht, dass er möglicherweise Daten über sie sammelt.

### Zustandsbehaftetes Tracking mit Drittanbieter-Cookies

Tracker können Kennungen mit verschiedenen clientseitigen Speicher-APIs speichern, etwa mit [local storage](/de/docs/Web/API/Web_Storage_API) oder [IndexedDB](/de/docs/Web/API/IndexedDB_API). Meist verwenden sie jedoch [Cookies](/de/docs/Web/HTTP/Guides/Cookies).

Ein wesentlicher Vorteil von Cookies für Tracker ist, dass der Server die Kennung in seiner Antwort auf eine HTTP-Anfrage setzen kann. Der Browser sendet sie bei späteren Anfragen an diesen Server automatisch mit, sofern das Cookie mit `SameSite=None` und `Secure` gesetzt wurde.
Dadurch kann die Clientseite eines Trackers ausschließlich mit HTML-Elementen und ohne aktive Skripte implementiert werden.

Für die Verwendung von Cookies setzt ein Tracker beispielsweise folgenden Ablauf um:

1. Die Zielseiten betten eine Drittanbieterressource ein, die der Tracker bereitstellt. Das kann etwa ein Bild oder ein {{htmlelement("iframe")}} mit einer Anzeige sein.
2. Wenn eine Person eine der Zielseiten lädt, fordert der Browser die Drittanbieterressource beim Server des Trackers an. Enthält die Anfrage noch keine Cookies, erzeugt der Server eine Kennung für die Person und setzt sie in der Antwort als Cookie.
3. Wenn dieselbe Person das nächste Mal eine der Zielseiten lädt, fordert der Browser die Drittanbieterressource erneut beim Server des Trackers an. Die Anfrage enthält nun das zuvor gesetzte Cookie. Der Server weiß damit, dass dieselbe Person – oder zumindest dasselbe Browserprofil – beide Seiten besucht hat.

![Diagramm zur Verwendung von Drittanbieter-Cookies durch einen Tracker.](tracking-cookies.svg)

In diesem Fall gehören die ausgetauschten Cookies zu einer anderen Site als der Hauptseite. Die Hauptseite, deren URL in der Adressleiste erscheint, ist die Site, die die Person besuchen möchte. Die Cookies gehören dagegen zur Site des Trackers. Solche Cookies heißen _Drittanbieter-Cookies_. Ein großer Teil der Maßnahmen, mit denen Browser Tracking verhindern, besteht darin, ihre Verwendung zu blockieren oder einzuschränken.

> [!NOTE]
> Drittanbieter-Cookies werden manchmal auch _Cross-Site-Cookies_ genannt.

### Verdecktes zustandsbehaftetes Tracking

Verdecktes zustandsbehaftetes Tracking ist eine Variante des zustandsbehafteten Trackings. Dabei speichern Tracker Kennungen nicht über clientseitige Speicher-APIs, sondern in Teilen der Webplattform, die nicht als allgemeiner Speicher vorgesehen sind.

Ein Beispiel ist {{Glossary("HSTS", "HTTP Strict Transport Security (HSTS)")}}. Damit teilt eine Website dem Browser mit, dass er für Verbindungen immer [HTTPS](/de/docs/Web/Security/Defenses/Transport_Layer_Security) verwenden soll, selbst wenn die URL das Schema HTTP enthält. So kann eine einzelne Domain ein Bit Information speichern. Indem ein Tracker mehrere Domains registriert und den Browser dazu bringt, Ressourcen von ihnen zu laden, kann er eine vollständige Kennung codieren. Weitere Einzelheiten zu dieser Technik finden Sie unter [Schutz vor HSTS-Missbrauch](https://webkit.org/blog/8146/protecting-against-hsts-abuse/).

Solche gespeicherten Kennungen werden manchmal „Supercookies“ genannt, weil sie beim Löschen der Browser-Cookies nicht entfernt werden. Genau das macht sie für Tracker attraktiv.

Web-Tracking beeinträchtigt in der Regel die Privatsphäre. Nutzer, Browser und Browser-Erweiterungen können Tracking über Speicher-APIs jedoch leichter kontrollieren als Tracking mit verdeckteren Methoden.

Beispielsweise:

- Die Entwicklerwerkzeuge des Browsers können Nutzern die gespeicherten Cookies anzeigen.
- Nutzer können Cookies löschen.
- Browser und Browser-Erweiterungen können Cookies entsprechend den Einstellungen der Nutzer automatisch löschen.

Selbst wenn Nutzer diese Möglichkeiten nicht selbst verwenden, können Forschende und Organisationen im Bereich Datenschutz damit Tracking erkennen und darauf aufmerksam machen. Das unterstützt die Entwicklung von Werkzeugen und Regeln zum Schutz der Privatsphäre aller Nutzer.

Verdecktes Tracking ist schädlicher, weil es versucht, sich dieser Sichtbarkeit und Kontrolle zu entziehen.

Weitere Einzelheiten finden Sie im W3C-Dokument [Nicht genehmigtes Web-Tracking](https://www.w3.org/2001/tag/doc/unsanctioned-tracking/).

## Fingerprinting

Fingerprinting ähnelt dem verdeckten zustandsbehafteten Tracking. Die Kennung – der Fingerprint – wird jedoch nicht vom Tracker gespeichert, sondern aus unterscheidbaren Merkmalen der Umgebung einer Person abgeleitet.

Der Tracker kann diese Merkmale zu einem Fingerprint kombinieren, der oft ausreicht, um einen einzelnen Browser eindeutig zu identifizieren.

Es gibt zwei Hauptarten von Fingerprinting: _passives_ und _aktives_ Fingerprinting.

Passives Fingerprinting nutzt Merkmale, die sich beobachten lassen, ohne dass die Site Code auf dem Gerät der Person ausführen muss. Dazu gehören:

- Die IP-Adresse des Geräts
- HTTP-Anfrage-Header, insbesondere der {{httpheader("User-Agent")}}-Header
- Einzelheiten der TLS-Verbindung, beispielsweise die verfügbaren Cipher Suites

Beim aktiven Fingerprinting führt die Website Code auf dem Gerät aus, um weitere Merkmale zu ermitteln, beispielsweise:

- Die auf dem System verfügbaren Video- oder Audio-Codecs
- Die auf dem System installierten Schriftarten
- Die Größe und Auflösung des Bildschirms

Aktives Fingerprinting kann Trackern einen wesentlich detaillierteren Fingerprint liefern, der eine Person eher eindeutig identifiziert. Für Browser ist es allerdings leichter zu erkennen und damit zu bekämpfen.

Da Fingerprinting die Sichtbarkeit und Kontrolle durch Nutzer umgeht, gilt es ebenso wie [verdecktes zustandsbehaftetes Tracking](#verdecktes_zustandsbehaftetes_tracking) als verdeckte Methode.

## Navigationsbasiertes Tracking

Beim navigationsbasierten Tracking wird eine Navigation genutzt, um eine Kennung für eine Person von der verlinkenden Site an das Ziel zu übertragen. In der Regel wird die Kennung dem Link hinzugefügt. Diese Technik wird _Link Decoration_ genannt:

```html
<a href="https://cat-videos.example/resource?userId=123456">More cats!</a>
```

Navigationsbasiertes Tracking unterscheidet sich etwas von den anderen betrachteten Methoden: Es verwendet nicht unbedingt eine eingebettete Drittanbieterressource, und die Daten werden nicht immer an einen für die Person unsichtbaren Drittanbieter weitergegeben. Sie können auch von einer Erstanbieter-Site an eine andere übertragen werden.

## Bounce-Tracking

Bounce-Tracking, auch Redirect-Tracking genannt, ist eine Variante des navigationsbasierten Trackings. Der Link führt dabei zum Tracker statt zum erwarteten Ziel. Der Tracker kann seine Cookies setzen und empfangen, bevor er den Browser sofort zum erwarteten Ziel weiterleitet. Das kann so schnell geschehen, dass es der Person nicht auffällt.

![Ein Link auf cat-videos.example verweist auf tracker.example und enthält more-cat-videos.example als Weiterleitungsparameter. Der Browser navigiert zu tracker.example. Dort werden Erstanbieter-Cookies gesetzt und gelesen, bevor der Browser zu more-cat-videos.example weitergeleitet wird.](redirect-tracking.svg)

Für Tracker hat Bounce-Tracking den Vorteil, dass es auch dann funktioniert, wenn der Browser Drittanbieter-Cookies blockiert oder einschränkt. Da der Browser zum Tracker navigiert ist, gilt dieser vorübergehend als Erstanbieter und darf Cookies setzen und empfangen – selbst wenn Drittanbieter-Cookies blockiert sind.

## Schutz vor Tracking

Da Tracking die Privatsphäre erheblich beeinträchtigen kann, haben Browser und Browser-Erweiterungen verschiedene Techniken entwickelt und implementiert, um das Tracking von Nutzern durch Websites zu verhindern. In diesem Abschnitt skizzieren wir die Maßnahmen von Browsern gegen Tracking.

Zunächst betrachten wir jedoch einige Gründe, warum Browser die von Trackern verwendeten Techniken nicht einfach deaktivieren können.

> [!NOTE]
> In diesem Abschnitt geht es um Schutzmaßnahmen von _Browsern_. Browser-Erweiterungen sind jedoch ebenfalls ein wichtiger Bestandteil des Schutzes vor Tracking und verwenden viele der hier beschriebenen Techniken.
>
> Insbesondere bei weitverbreiteten Browsern können Erweiterungen Tracker sogar wirksamer blockieren, weil sie bei der Entscheidung, was blockiert werden soll, konsequenter vorgehen können.

### Herausforderungen beim Schutz vor Tracking

Zwei Aspekte machen es für Browser unpraktikabel, die von Trackern verwendeten Techniken einfach zu deaktivieren: Erstens gibt es legitime Verwendungszwecke für diese Techniken. Zweitens kann das Deaktivieren von Tracking die Funktion von Websites beeinträchtigen.

#### Legitime Verwendungszwecke von Tracking-Techniken

Die beim Tracking eingesetzten Techniken haben auch legitime Verwendungszwecke. Für den Browser kann es schwierig sein festzustellen, ob eine bestimmte Verwendung legitim ist.

Wenn wir beispielsweise über Cross-Site-Tracking sprechen, verwenden wir eine {{glossary("site", "specific definition of \"site\"")}}. Es gibt jedoch Situationen, in denen Nutzer zwei Server als dieselbe Einheit ansehen, obwohl sie technisch gesehen zu unterschiedlichen Sites gehören. Das kann etwa der Fall sein, wenn eine Organisation verschiedene Sites in verschiedenen Ländern betreibt, beispielsweise `example.co.uk` und `example.ca`. Nutzer erwarten dann möglicherweise, dass ihr Anmeldestatus oder ihre Einstellungen auf beiden Sites erhalten bleiben. Dafür müssen die Sites jedoch etwas implementieren, das technisch unter unsere Definition von Tracking fällt.

Eine weitere Situation, in der Sites Zustandsinformationen austauschen müssen, ist die [föderierte Anmeldung](/de/docs/Web/Security/Authentication/Federated_identity). Dabei muss sich die Website, auf der sich eine Person anmelden möchte, mit dem {{Glossary("identity_provider", "Identitätsanbieter")}} abstimmen. [Manche Implementierungen stützen sich dabei auf Drittanbieter-Cookies](/de/docs/Web/Security/Authentication/Federated_identity#third-party_cookies).

#### Schutz vor Tracking und Zuverlässigkeit von Websites

Eine Website, die Nutzer trackt, funktioniert möglicherweise nicht richtig, wenn ihr Tracker blockiert wird. Beispielsweise könnte der Code der Website voraussetzen, dass der Tracker vorhanden ist, und andernfalls fehlschlagen.

In solchen Fällen müssen Browser mitunter abwägen, ob der Schaden durch das Zulassen des Trackers größer ist als der Nutzen der Website. Das ist ein Grund dafür, dass Browser konfigurierbare Schutzstufen anbieten: Nutzer können selbst entscheiden, welche Abwägung ihren Vorstellungen entspricht.

### Techniken zum Schutz vor Tracking

Dieser Abschnitt gibt einen Überblick über die wichtigsten Maßnahmen, die Browser gegen Tracking einsetzen. Üblicherweise kombinieren Browser mehrere dieser Techniken und wenden je nach Situation und Konfiguration unterschiedliche Maßnahmen an – etwa dann, wenn privates Surfen aktiviert ist.

#### Tracker erkennen

Manche Schutzmaßnahmen richten sich gegen alle Ressourcen, die ein bestimmtes Merkmal verwenden. Beispielsweise könnte ein Browser sämtliche Drittanbieter-Cookies einschränken. Für ein gezielteres Vorgehen versuchen Browser jedoch manchmal, Ressourcen zu erkennen, bei denen es sich wahrscheinlich um Tracker handelt.

So kann ein Browser zwischen Trackern und Websites unterscheiden, die Tracking-Techniken für legitime Zwecke verwenden. Dadurch kann er gegen Tracker strengere Maßnahmen ergreifen.

Browser nutzen vor allem zwei Methoden, um Tracker zu erkennen:

- **Listen bekannter Tracker**: Browser erkennen Tracker mitunter anhand einer Liste von Domains, die bekanntermaßen Tracker bereitstellen. Tracker können nach dem Zweck des Trackings und/oder den verwendeten Techniken eingeteilt werden. Beim Verarbeiten von Ressourcenanfragen prüfen Browser die Liste und entscheiden, ob sie das Laden der Ressource vollständig blockieren oder ihre Möglichkeiten einschränken. Der größte Nachteil solcher Listen ist, dass sie ständig gepflegt werden müssen.

- **Verhaltensanalyse**: Browser erkennen wahrscheinliche Tracker mitunter anhand ihres Verhaltens – beispielsweise daran, wie häufig eine Domain als Drittanbieter oder in iframes erscheint oder Weiterleitungen auslöst.

#### Bekannte Tracker blockieren

Sobald ein Browser eine Ressource als Tracker erkannt hat, kann er entscheiden, sie gar nicht erst zu laden. Aus Sicht der Privatsphäre ist das die sicherste Möglichkeit. Allerdings steigt dadurch das Risiko, dass die einbettende Website nicht mehr richtig funktioniert: Der Inhalt des Trackers könnte ein wichtiger Teil der Website sein, oder der Code der Website könnte voraussetzen, dass der Tracker vorhanden ist.

Deshalb ist das vollständige Blockieren von Trackern oft nicht die Standardeinstellung, sondern eine Option, die Nutzer konfigurieren können.

#### Speicher-APIs blockieren

Als weniger drastische Maßnahme können Browser zulassen, dass die Ressource geladen wird, ihr aber das Lesen und Schreiben von Daten im Gerätespeicher verweigern. Das betrifft Cookies, local storage, IndexedDB und Caches. Diese Maßnahme sollte gegen Tracking wirksam sein, das vom [Speichern von Kennungen über Webspeicher-APIs](#zustandsbehaftetes_tracking) abhängt.

#### Partitionierter Speicher

Eine weniger strenge Alternative zum Blockieren des Zugriffs auf Speicher-APIs ist _partitionierter Speicher_.

Ein eingebetteter Drittanbieter-Tracker kann die Kennung einer Person speichern und wieder abrufen, wenn er in verschiedene Websites eingebettet ist. Das liegt daran, dass der Zugriff auf seinen Speicherbereich allein von seinem eigenen {{Glossary("origin", "Origin")}} abhängt. Ein Tracker von `tracker.com` kann also auf denselben Speicher zugreifen, unabhängig davon, ob er in `example.co.uk` oder `example.ca` eingebettet ist.

![Diagramm, das zeigt, wie ein Tracker mithilfe von nicht partitioniertem Speicher Daten über mehrere Sites hinweg verknüpfen kann.](unpartitioned-storage.svg)

Bei partitioniertem Speicher hängt der Zugriff auf einen bestimmten Speicherbereich nicht nur vom Origin der eingebetteten Ressource ab, sondern auch von der Site des Top-Level-Dokuments. Ein Tracker von `tracker.com` greift somit je nach der Seite, in die er eingebettet ist, auf einen anderen Speicherbereich zu. Dadurch kann er die beiden Instanzen nicht miteinander verknüpfen.

![Diagramm, das zeigt, dass ein Tracker bei Verwendung von partitioniertem Speicher Daten nicht über mehrere Sites hinweg verknüpfen kann.](partitioned-storage.svg)

Dies wird auch als _Double-Keying_ bezeichnet: Der Speicher für eingebettete Inhalte wird anhand der Kombination aus dem Origin des eingebetteten Inhalts und der Site des Top-Level-Dokuments zugeordnet und abgerufen.

Die Partitionierung lässt sich nicht nur auf [Speicher-APIs der Webplattform](#tracking_using_client-side_storage_apis) wie Cookies, [`local storage`](/de/docs/Web/API/Window/localStorage) und [IndexedDB](/de/docs/Web/API/IndexedDB_API) anwenden. Sie kann auch andere Methoden erfassen, mit denen Tracker einen Zustand dauerhaft speichern – darunter Methoden des [verdeckten zustandsbehafteten Trackings](#verdecktes_zustandsbehaftetes_tracking), etwa den HTTP-Cache. Ein Tracker, der in eine Seite eingebettet ist, würde dann beispielsweise nicht dieselben zwischengespeicherten HTTP-Ressourcen sehen wie derselbe Tracker auf einer anderen Seite.

Weitere Einzelheiten, einschließlich einer Liste aller bekannten Arten von Browserzustand, die von der Speicherpartitionierung betroffen sein könnten, finden Sie unter [Partitionierung clientseitigen Speichers](https://privacycg.github.io/storage-partitioning/).

#### Schutz vor Link Decoration

Um Link Decoration entgegenzuwirken, können Browser Link-Parameter entfernen, die offenbar für Tracking verwendet werden.

#### Schutz vor Bounce-Tracking

Wie beschrieben, kann ein Tracker beim [Bounce-Tracking](#bounce-tracking) beziehungsweise Redirect-Tracking beim Schreiben oder Lesen von Daten im Speicher als Erstanbieter auftreten. Auf diese Weise kann er Einschränkungen für eingebettete Inhalte umgehen.

Die Spezifikation [Maßnahmen gegen navigationsbasiertes Tracking](https://privacycg.github.io/nav-tracking-mitigations/) beschreibt eine Schutzmaßnahme gegen Bounce-Tracking. Dabei geht der Browser folgendermaßen vor:

- Er markiert Sites, über die eine Navigation weitergeleitet wurde.
- Er prüft regelmäßig, ob die Person innerhalb eines bestimmten Zeitraums direkt mit den markierten Sites interagiert hat. Der Zeitraum ist konfigurierbar; die Spezifikation schlägt 45 Tage vor. Als Interaktion gilt beispielsweise das Anklicken von Schaltflächen oder das Eingeben von Daten.
- Hat die Person innerhalb des festgelegten Zeitraums nicht mit einer markierten Site interagiert, löscht der Browser deren gespeicherte Daten.

Diese Schutzmaßnahme wird im Allgemeinen nur angewendet, wenn Drittanbieter-Cookies blockiert sind oder Drittanbieterspeicher partitioniert ist. Der Grund dafür ist, dass Bounce-Tracking speziell dazu dient, Einschränkungen für Drittanbieterspeicher zu umgehen. Ohne solche Einschränkungen haben Tracker keinen Anlass, diese Technik einzusetzen.

#### Schutz vor Fingerprinting

Zum Schutz vor Fingerprinting versuchen Browser, Websites möglichst wenige unterscheidbare Informationen bereitzustellen. Die Gesamtheit solcher Informationen wird manchmal als _Fingerprinting-Oberfläche_ bezeichnet.

Um diese Oberfläche zu verkleinern, werden Browser-APIs, die sich für Fingerprinting eignen, bewusst so implementiert, dass sie weniger genaue Informationen zurückgeben. Beispielsweise gibt die Eigenschaft [`navigator.hardwareConcurrency`](/de/docs/Web/API/Navigator/hardwareConcurrency) die Anzahl der logischen Prozessoren an, die dem Browser zur Verfügung stehen. Statt die tatsächliche Anzahl zu melden, können Browser immer denselben Wert oder stets einen von zwei möglichen Werten zurückgeben.

Durch diese Vergröberung werden die APIs weniger nützlich. Die Bekämpfung von Fingerprinting erfordert daher häufig eine Abwägung zwischen Nutzbarkeit und Privatsphäre. Auch deshalb bieten Browser oft unterschiedliche Schutzstufen an, sodass Nutzer diese Abwägung selbst treffen können. In einer stärker auf Privatsphäre ausgerichteten Konfiguration könnte ein Browser beispielsweise für die aktuelle Zeitzone oder Locale immer denselben Wert zurückgeben. Solche Änderungen können die Zuverlässigkeit von Websites erheblich beeinträchtigen.

Browser können Fingerprinting auch erschweren, indem sie APIs, die unterscheidbare Informationen liefern würden, nicht implementieren – sofern das Risiko höher eingeschätzt wird als der Nutzen der API.

Schutzmaßnahmen gegen Fingerprinting entstehen sowohl bei den einzelnen Browseranbietern als auch im Prozess der Entwicklung von Webstandards. Von den Entwicklern der Standards wird erwartet, dass sie die Auswirkungen neuer Web-APIs auf die Privatsphäre berücksichtigen und Schutzmaßnahmen in deren Gestaltung einbeziehen. Ausführlichere Informationen finden Sie unter [Maßnahmen gegen Browser-Fingerprinting in Webspezifikationen](https://www.w3.org/TR/fingerprinting-guidance/).

### Einschränkungen lockern

Im Abschnitt [Herausforderungen beim Schutz vor Tracking](#herausforderungen_beim_schutz_vor_tracking) haben wir gesehen, dass zu strenge Einschränkungen von Tracking-Techniken legitime Anwendungsfälle verhindern und die Zuverlässigkeit von Websites beeinträchtigen können.

Zum Abschluss betrachten wir zwei Methoden, mit denen Browser die für Websites geltenden Einschränkungen _lockern_ können, um solche Probleme zu vermeiden.

#### Heuristische Ansätze

Bei diesen Ansätzen erkennen Browser Muster, bei denen die Person aktiv an einer Interaktion mit einem Drittanbieter beteiligt ist. Besonders relevant sind Muster, die auf einen der [legitimen Verwendungszwecke von Tracking-Techniken](#legitime_verwendungszwecke_von_tracking-techniken) hindeuten, etwa eine föderierte Anmeldung. Erkennt der Browser ein solches Muster, kann er die Speicherbeschränkungen lockern, die er andernfalls für Drittanbieterinhalte anwenden würde.

#### Storage Access API

Die [Storage Access API](/de/docs/Web/API/Storage_Access_API) ermöglicht es einem Skript, durch Aufrufen von [`Document.requestStorageAccess()`](/de/docs/Web/API/Document/requestStorageAccess) Zugriff auf [nicht partitionierten](#partitionierter_speicher) Speicher anzufordern.

Wenn ein Skript den Zugriff anfordert, kann der Browser die Person fragen, ob er ihn gewähren soll. Er kann aber auch eigene Regeln anwenden. Dazu gehören Hinweise darauf, dass der Drittanbieter an einer föderierten Anmeldung beteiligt ist, sowie benutzerdefinierte Regeln, die den Zugriff auf nicht partitionierten Speicher erlauben oder verweigern.

## Siehe auch

- [Partitionierung clientseitigen Speichers](https://privacycg.github.io/storage-partitioning/) (Privacy Community Group)
- [Maßnahmen gegen navigationsbasiertes Tracking](https://privacycg.github.io/nav-tracking-mitigations/) (Privacy Community Group)
- [Die Storage Access API](https://privacycg.github.io/storage-access/) (Privacy Community Group)
- [Nicht genehmigtes Web-Tracking](https://www.w3.org/2001/tag/doc/unsanctioned-tracking/) (W3C Technical Architecture Group)
- [Maßnahmen gegen Browser-Fingerprinting in Webspezifikationen](https://www.w3.org/TR/fingerprinting-guidance/) (W3C)
- [Tracking-Schutz in WebKit](https://webkit.org/tracking-prevention/) (webkit.org)
- [Mozillas Anti-Tracking-Richtlinie](https://wiki.mozilla.org/Security/Anti_tracking_policy) (mozilla.org)
- [Fingerprinting in der Praxis](https://fingerprinting.study/) (fingerprinting.study)
- [Verwischen Sie Ihre Spuren](https://coveryourtracks.eff.org/) (eff.org)
