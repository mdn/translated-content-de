---
title: "`network`-Modul"
short-title: network
slug: Web/WebDriver/Reference/BiDi/Modules/network
l10n:
  sourceCommit: f264f416489b3327a0a0df6da52f634efc4b2973
---

Das Modul **`network`** enthält Befehle und Ereignisse zum Überwachen und Steuern der Netzwerkanfragen und -antworten des Browsers.

## Anfragen

In WebDriver BiDi hat jede Netzwerkanfrage des Browsers eine Anfrage-ID.
Dazu gehören Anfragen für eine Seite oder ihre Unterressourcen, etwa Stylesheets und Skripte, sowie Anfragen, die ein Skript mit [`fetch()`](/de/docs/Web/API/Window/fetch) ausführt.
Jedes Ereignis im Modul `network`, das sich auf die Anfrage bezieht, enthält diese ID im Feld `request` seines `request`-Objekts.
Anhand dieser ID können Sie Ereignisse derselben Anfrage zuordnen.

Eine Anfrage, die im Rahmen einer Navigation ein Dokument in einen [Kontext](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#contexts) lädt, hat eine Navigations-ID.
Dazu gehört die Anfrage für eine Navigation, die mit [`browsingContext.navigate`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/navigate) gestartet wurde.
Diese ID stimmt mit der Navigations-ID der [`browsingContext`-Ereignisse](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#events) für dieselbe Navigation überein, etwa [`browsingContext.navigationStarted`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/navigationStarted).
Anfragen für die Unterressourcen des Dokuments haben für `navigation` den Wert `null`.

## Lebenszyklus einer Anfrage

Um die Ereignisse zu empfangen, abonnieren Sie sie mit [`session.subscribe`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe).
Im Verlauf einer Anfrage sendet der Browser die folgenden Ereignisse in dieser Reihenfolge:

1. [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent) wird ausgelöst, bevor der Browser die Anfrage über das Netzwerk sendet oder aus seinem Cache bearbeitet.
2. [`network.responseStarted`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/responseStarted) wird ausgelöst, wenn der Browser die Antwort-Header empfangen hat.
3. [`network.responseCompleted`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/responseCompleted) wird ausgelöst, wenn der Browser den gesamten Antwort-Body empfangen hat.

Wenn der Server eine Authentifizierung verlangt, sendet der Browser nach `network.responseStarted` außerdem [`network.authRequired`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/authRequired).
Wenn die Anfrage zu irgendeinem Zeitpunkt fehlschlägt, etwa weil der Host nicht erreichbar ist oder die Seite die Anfrage abbricht, während der Body empfangen wird, sendet der Browser [`network.fetchError`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/fetchError).
Dies ist das letzte Ereignis im Lebenszyklus der Anfrage.

Wenn der Server mit einer Weiterleitung antwortet, sendet der Browser `network.responseStarted` und `network.responseCompleted` für die Weiterleitungsantwort und anschließend `network.beforeRequestSent` für die neue URL.
Alle Ereignisse für die ursprüngliche und die neue URL haben dieselbe Anfrage-ID, und der Wert des Felds `redirectCount` erhöht sich bei jeder Weiterleitung um eins.

## Intercepts

Ein Intercept ist eine Regel, mit der der Browser eine passende Anfrage oder deren Antwort an einer festgelegten Phase im [Lebenszyklus der Anfrage](#lebenszyklus_einer_anfrage) blockiert.
Je nach Phase kann der Client die blockierte Anfrage oder ihre Antwort prüfen, sie vor dem Fortsetzen der Anfrage ändern oder die Anfrage fehlschlagen lassen.
Fügen Sie einen Intercept mit [`network.addIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/addIntercept) hinzu. Der Befehl gibt eine Intercept-ID zurück. Entfernen Sie ihn mit [`network.removeIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/removeIntercept).

Der Browser ordnet Anfragen einem Intercept anhand der konfigurierten Phasen und optional anhand von URL-Mustern und den [Top-Level-Kontexten](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#top-level_context) zu, aus denen die Anfragen stammen.
Der Browser blockiert eine passende Anfrage nur, wenn die Session das Ereignis für diese Phase aus dem Kontext der Anfrage [abonniert](/de/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe) hat.
In diesem Fall ist `isBlocked` im Ereignis für diese Phase auf `true` gesetzt, und die Nutzdaten enthalten die IDs der passenden Intercepts.
Der Browser wartet dann, bis der Client einen der Befehle für diese Phase sendet.

### Intercept-Phasen

Eine Phase ist ein Punkt im Lebenszyklus einer Anfrage, an dem der Browser eine passende Anfrage oder ihre Antwort blockieren kann.

Die folgende Tabelle zeigt die Ereignisse und die für jede Phase verfügbaren Befehle:

| Phase               | Zeitpunkt der Blockierung                            | Ereignis                                                                                               | Befehle zum Fortsetzen oder Beenden der Anfrage                                                                                                                                                                                                                                                                |
| ------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `beforeRequestSent` | Bevor der Browser die Anfrage sendet                 | [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent) | [`network.continueRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/continueRequest), [`network.failRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/failRequest), [`network.provideResponse`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/provideResponse)             |
| `responseStarted`   | Nachdem der Browser die Antwort-Header empfangen hat | [`network.responseStarted`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/responseStarted)     | [`network.continueResponse`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/continueResponse), [`network.failRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/failRequest), [`network.provideResponse`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/provideResponse)           |
| `authRequired`      | Wenn der Server eine Authentifizierung verlangt      | [`network.authRequired`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/authRequired)           | [`network.continueResponse`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/continueResponse), [`network.continueWithAuth`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/continueWithAuth), [`network.provideResponse`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/provideResponse) |

Ein Befehl für eine andere Phase gibt den Fehler `invalid argument` zurück, und die Anfrage bleibt blockiert.
Eine Anfrage kann in einer späteren Phase erneut blockiert werden, entweder durch denselben oder durch einen anderen Intercept.

### Lebensdauer eines Intercepts

Intercepts gehören zu der Session, die sie hinzugefügt hat.
Das Entfernen eines Intercepts gibt Anfragen, die er bereits blockiert hat, nicht frei.
Wenn die Session endet, setzt der Browser jede von ihr blockierte Anfrage fort.

## Befehle

- [`network.addIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/addIntercept)
- [`network.continueRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/continueRequest)
- [`network.failRequest`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/failRequest)
- [`network.removeIntercept`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/removeIntercept)
- [`network.setCacheBehavior`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/setCacheBehavior)
- [`network.setExtraHeaders`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/setExtraHeaders)

## Ereignisse

- [`network.beforeRequestSent`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/beforeRequestSent)
- [`network.fetchError`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/fetchError)
- [`network.responseCompleted`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/responseCompleted)
- [`network.responseStarted`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/network/responseStarted)

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
