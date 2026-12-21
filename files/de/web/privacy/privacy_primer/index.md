---
title: Einführung in den Datenschutz
slug: Web/Privacy/Privacy_primer
l10n:
  sourceCommit: 3e7da1d2a751f3295e23ba1f394eea58da14a189
---

Dieser Leitfaden bietet Webentwicklern eine Einführung in den Datenschutz. Er gibt einen Überblick über die Grundsätze, die eine Website beachten muss, um die Privatsphäre ihrer Nutzer zu respektieren.

Er basiert weitgehend auf den Grundsätzen der Erklärung [W3C Privacy Principles](https://w3ctag.github.io/privacy-principles/). Anders als dieses Dokument behandelt der Leitfaden jedoch nur Grundsätze, die für Webentwickler gelten, nicht solche für Browserentwickler oder die Gestaltung von Standards.

Er ist in drei Hauptabschnitte gegliedert:

- [Warum Datenschutz wichtig ist](#warum_datenschutz_wichtig_ist)
- [Umgang mit personenbezogenen Daten von Nutzern](#umgang_mit_personenbezogenen_daten)
- [Wiedererkennung und Tracking von Nutzern](#wiedererkennung_und_tracking_von_nutzern)

## Warum Datenschutz wichtig ist

Die Privatsphäre Ihrer Nutzer zu respektieren, ist zunächst einmal aus ethischer Sicht richtig.

Außerdem können Sie so Vertrauen bei Ihren Nutzern aufbauen, die Ihre Dienste dadurch mehr schätzen werden. Umgekehrt kann schlechte Presse infolge von Datenschutzverletzungen erheblichen Schaden anrichten.

Schließlich ist es sehr wahrscheinlich, dass Sie viele der Grundsätze in diesem Artikel aufgrund gesetzlicher Vorschriften einhalten _müssen_, etwa wegen der [Datenschutz-Grundverordnung (DSGVO) der Europäischen Union](https://gdpr.eu/) und des [California Consumer Privacy Act (CCPA)](https://www.oag.ca.gov/privacy/ccpa).

## Umgang mit personenbezogenen Daten

Websites haben häufig einen berechtigten Grund, personenbezogene Daten von Nutzern zu erheben und zu verarbeiten. Um die Privatsphäre der Nutzer zu respektieren, müssen Websites sowohl die erhobenen Daten als auch deren Verwendung an den Absichten der Nutzer ausrichten. Sie sollten also nur Daten erheben, die Nutzer preisgeben möchten, und diese nur so verwenden, wie es die Nutzer beabsichtigen.

### Personenbezogene Daten

Personenbezogene Daten werden in der [Datenschutz-Grundverordnung (DSGVO)](https://gdpr.eu/article-4-definitions/) wie folgt definiert:

> alle Informationen, die sich auf eine identifizierte oder identifizierbare natürliche Person beziehen

Dazu gehören:

- Daten, mit denen eine Person unmittelbar identifiziert werden kann, etwa Name, Sozialversicherungsnummer, Geburtsdatum oder Anschrift.
- Körperliche Merkmale wie Körpergröße, Augenfarbe oder ethnische Zugehörigkeit.
- Gesellschaftsbezogene Angaben wie Religionszugehörigkeit oder politische Einstellung.
- Alle anderen Informationen, die einer Person zugeordnet sind, etwa medizinische, finanzielle oder berufliche Informationen.

### Personenbezogene Daten anfordern

Websites sollten nur personenbezogene Daten erheben, die Nutzer bereitstellen möchten, und nur solche, die sie tatsächlich benötigen. Beispielsweise könnte eine Shopping-Website Einkäufe ohne die Erstellung eines Kontos ermöglichen. Dadurch erhebt sie weniger personenbezogene Daten und vereinfacht zugleich den Einkauf.

Wenn Websites Daten anfordern, sollten sie:

- [Transparent sein](https://w3ctag.github.io/privacy-principles/#transparency): Sie sollten klar erklären, welche Daten sie anfordern und wie diese verwendet werden.
- [Eine Einwilligung einholen](https://w3ctag.github.io/privacy-principles/#consent-principles): Sie sollten Benutzeroberflächen so gestalten, dass diese die tatsächlichen Absichten der Nutzer ehrlich zu ermitteln versuchen. Benutzeroberflächen sollten Nutzer also nicht dazu verleiten, mehr Daten preiszugeben, als sie eigentlich möchten – etwa indem sie das Teilen von Daten einfacher machen als die Ablehnung oder Nutzer auffordern, Bedingungen zuzustimmen, deren Verständnis man von ihnen nicht erwarten kann.

### Personenbezogene Daten verwenden

Websites sollten personenbezogene Daten nur für die Zwecke verwenden, die sie bei der Anforderung angegeben haben.

Wenn möglich, sollten Websites personenbezogene Daten vor ihrer Verwendung so verarbeiten, dass einzelne Nutzer nicht identifizierbar sind. Dieses Verfahren wird als _De-Identifizierung_ bezeichnet. Eine Website könnte beispielsweise nur Daten verwenden und weitergeben, die über viele Personen hinweg aggregiert wurden, statt eine Sammlung einzelner Datenpunkte zu nutzen.

Websites sollten die erhobenen personenbezogenen Daten vor unbefugtem Zugriff durch Dritte schützen. In der Regel bedeutet das, gespeicherte personenbezogene Daten zu verschlüsseln und sie nur über ein sicheres Protokoll wie TLS zu übertragen. Wird ein unbefugter Zugriff festgestellt, sollte die Website die betroffenen Nutzer so schnell wie möglich benachrichtigen.

Websites sollten personenbezogene Daten löschen, sobald sie diese nicht mehr benötigen.

### Nutzern die Verwaltung ihrer Daten ermöglichen

Websites sollten Nutzern ermöglichen, die von ihnen bereitgestellten personenbezogenen Daten zu verwalten. Dazu gehört die Möglichkeit:

- Gespeicherte personenbezogene Daten einzusehen, zu berichtigen, zu exportieren und zu löschen.
- Eine erteilte Einwilligung zur Verwendung ihrer Daten zu widerrufen.

Websites sollten Nutzern diese Vorgänge genauso einfach machen wie die ursprüngliche Bereitstellung ihrer Daten. Sie sollten es Nutzern also nicht leicht machen, Daten zu teilen, und ihnen deren Löschung gleichzeitig erschweren.

Websites sollten Nutzer nicht benachteiligen, wenn diese ihre Rechte ausüben. Widerruft beispielsweise ein Nutzer seine Einwilligung zur Verwendung seiner Daten und verweigert die Website ihm daraufhin den Zugang zu einem Dienst, der nicht von diesen Daten abhängt, könnte dies als Benachteiligung gelten.

### Eine Datenschutzerklärung veröffentlichen

Websites sollten eine Datenschutzerklärung veröffentlichen, damit Nutzer verstehen können, wie die Website ihre Daten verwendet. Die Erklärung sollte Folgendes beschreiben:

- Welche personenbezogenen Daten die Website erhebt.
- Wie die Daten verwendet werden.
- Welche Maßnahmen die Website ergreift, um die Daten vor unbefugtem Zugriff zu schützen.
- An welche Dritten die Website Daten weitergibt, einschließlich der Erklärung, dass sie vor der Weitergabe die Einwilligung der Nutzer einholt.
- Wie lange die Website die Daten aufbewahrt, bevor sie gelöscht werden.
- Wie Nutzer ihre Daten einsehen und verwalten können.

## Wiedererkennung und Tracking von Nutzern

**Wiedererkennung von Nutzern** bedeutet festzustellen, dass eine Identität zu derselben Person gehört wie eine zuvor beobachtete Identität. Websites haben häufig einen berechtigten Grund, Nutzer wiederzuerkennen. Beispielsweise muss die Website einer Bibliothek einem Nutzer anzeigen können, welche Bücher er ausgeliehen hat. Dazu muss sie wissen, dass es sich um denselben Nutzer handelt, der diese Bücher ausgeliehen hat. Websites verwenden dafür üblicherweise [Cookies](/de/docs/Web/HTTP/Guides/Cookies).

Die Wiedererkennung eines Nutzers wird manchmal auch als _Tracking_ bezeichnet.

### Tracking-Techniken

Websites können verschiedene Techniken verwenden, um Nutzer zu tracken. Das W3C-Dokument [Unsanctioned Web Tracking](https://www.w3.org/2001/tag/doc/unsanctioned-tracking/) unterscheidet zwei Kategorien von Techniken:

1. Techniken, die auf ausdrücklichen Webstandards beruhen, etwa [Cookies](/de/docs/Web/HTTP/Guides/Cookies) oder andere [clientseitige Speicher-APIs](/de/docs/Web/API/Web_Storage_API).
2. Techniken, die nicht darauf beruhen, etwa {{Glossary("fingerprinting", "Fingerprinting")}}. Diese nutzen typischerweise Informationen aus, die von nicht dafür vorgesehenen Web-APIs preisgegeben werden. Diese zweite Kategorie stellt _nicht autorisiertes Tracking_ dar.

Websites sollten zum Tracken von Nutzern **nur Techniken der ersten Kategorie verwenden**. Der Grund dafür ist, dass diese Techniken sichtbar sind und von Nutzern kontrolliert werden können – entweder direkt im Browser oder mithilfe von Erweiterungen. Nutzer können beispielsweise sehen, welche Cookies gesetzt wurden, und sie löschen. Eine Erweiterung kann Cookies auch automatisch blockieren oder in bestimmten Situationen löschen.

Selbst wenn einzelne Nutzer diese Kontrollmöglichkeiten nicht verwenden, können Datenschutzforscher und -organisationen Tracking erkennen und öffentlich darauf aufmerksam machen, wenn es solche ausdrücklichen Techniken nutzt. Das unterstützt die Entwicklung von Werkzeugen und Vorschriften, die zum Schutz der Privatsphäre aller Nutzer beitragen können.

Nicht autorisiertes Tracking wird manchmal auch als _verdecktes Tracking_ bezeichnet, um zu betonen, dass es für Nutzer weder sichtbar noch kontrollierbar ist.

### Kontextübergreifendes Tracking

Bei der Wiedererkennung können Beobachtungen innerhalb desselben Kontexts oder aus unterschiedlichen Kontexten miteinander verknüpft werden. Ein _Kontext_ ist subjektiv definiert: Er ist eine Umgebung, die Nutzer als getrennt von anderen Kontexten wahrnehmen.

In der Regel entspricht ein Kontext einer {{Glossary("site", "Site")}}. Daher gilt:

- Wenn eine Site erkennt, dass zwei getrennte Anfragen an sie vom selben Nutzer stammen, ist das typischerweise eine Wiedererkennung innerhalb desselben Kontexts.
- Wenn eine Site erkennt, dass eine Anfrage an sie vom selben Nutzer stammt wie eine Anfrage an eine andere Site, ist das typischerweise eine kontextübergreifende Wiedererkennung.

Das muss jedoch nicht immer so sein, da die Definition eines Kontexts subjektiv ist: Ein Nutzer könnte zwei Sites als einen einzigen Kontext wahrnehmen. Beispielsweise könnte er „mit meiner Bank interagieren“ als einen einzigen Kontext betrachten, auch wenn dies die Interaktion mit mehreren Sites umfasst, etwa `my-bank.example.co.uk` und `my-bank.example.com`.

Um die Privatsphäre der Nutzer zu respektieren, **sollten Sites kontextübergreifendes Tracking vermeiden, es sei denn, die Nutzer wünschen es und können kontrollieren, ob es stattfindet**.

Ein gutes Beispiel für eine Situation, in der kontextübergreifendes Tracking legitim ist, ist die [föderierte Anmeldung](/de/docs/Web/Security/Authentication/Federated_identity). Dabei muss ein externer {{Glossary("identity_provider", "Identitätsanbieter")}} einen Nutzer wiedererkennen, der versucht, sich bei einer anderen Site anzumelden. In dieser Situation möchte der Nutzer vom Drittanbieter wiedererkannt werden.

Websites setzen kontextübergreifendes Tracking üblicherweise mithilfe von [Drittanbieter-Cookies](/de/docs/Web/Privacy/Guides/Third-party_cookies) um.

### Verhinderung von Tracking in Webbrowsern

Die meisten Webbrowser verfügen über eine Form der Tracking-Verhinderung. Obwohl sich die Details unterscheiden, folgen die entsprechenden Regeln im Wesentlichen den oben beschriebenen Grundsätzen. Browser versuchen also, nicht autorisiertes Tracking so weit wie möglich und kontextübergreifendes Tracking vollständig zu verhindern – außer in bestimmten legitimen Fällen.

Wenn Sites die oben genannten Grundsätze befolgen, können sie daher sicherstellen, dass sie in möglichst vielen Browsern funktionieren.

Eine ausführlichere Erläuterung der Tracking-Techniken und der Schutzmaßnahmen von Browsern finden Sie unter [Tracking](/de/docs/Web/Privacy/Tracking).

## Siehe auch

- [Datenschutzgrundsätze](https://w3ctag.github.io/privacy-principles/#dfn-context) (W3C)
- [Datenschutz lernen](https://web.dev/learn/privacy) (web.dev)
