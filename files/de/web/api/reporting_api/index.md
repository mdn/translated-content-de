---
title: Reporting API
slug: Web/API/Reporting_API
l10n:
  sourceCommit: 36bfabf968e076e3f04248b42ee53773084f2a98
---

{{DefaultAPISidebar("Reporting API")}}{{AvailableInWorkers}}

Die Reporting API bietet einen allgemeinen Mechanismus, mit dem Webanwendungen Berichte zu verschiedenen Plattformfunktionen – beispielsweise zur [Content Security Policy](/de/docs/Web/HTTP/Guides/CSP), zur [Permissions-Policy](/de/docs/Web/HTTP/Reference/Headers/Permissions-Policy) oder zur Verwendung veralteter Funktionen – auf einheitliche Weise bereitstellen können.

## Konzepte und Verwendung

Verschiedene Funktionen und Probleme der Webplattform erzeugen Informationen, die für Webentwickler nützlich sind, wenn sie Fehler beheben oder ihre Websites auf andere Weise verbessern möchten. Dazu gehören Informationen über:

- Verstöße gegen die [Content Security Policy](/de/docs/Web/HTTP/Guides/CSP).
- Verstöße gegen die [Permissions-Policy](/de/docs/Web/HTTP/Reference/Headers/Permissions-Policy).
- Verstöße gegen die [Integrity-Policy](/de/docs/Web/HTTP/Reference/Headers/Integrity-Policy).
- Verstöße gegen die [Cross-Origin-Embedder-Policy](/de/docs/Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy).
- Die Verwendung veralteter Funktionen (wenn Sie etwas verwenden, das in Browsern bald nicht mehr funktioniert).
- Abstürze.
- Eingriffe des User Agents (wenn der Browser etwas blockiert, das Ihr Code auszuführen versucht, weil es beispielsweise als Sicherheitsrisiko oder als störend eingestuft wird, etwa automatisch abgespielte Audioinhalte).

Die Reporting API soll einen einheitlichen Mechanismus bereitstellen, mit dem Entwicklern solche Informationen als Berichte in Form von JavaScript-Objekten zur Verfügung gestellt werden können.

Berichte können über JavaScript-Reporting-Observer abgerufen oder an einen entfernten Server-Endpunkt gesendet werden. Die Berichtstypen und beide Verfahren werden in den folgenden Abschnitten beschrieben.

### Berichtstypen

Berichte, die an Reporting-Observer übermittelt werden, sind Instanzen von Dictionary-Objekten. Sie besitzen alle die Eigenschaften `type`, `url` und `body`. Dabei gibt `type` den Berichtstyp an, während der Inhalt von `body` vom Berichtstyp abhängt.

Berichte, die an Reporting-Endpunkte gesendet werden, sind im Wesentlichen identisch. Der einzige Unterschied besteht darin, dass Serverberichte JSON-Serialisierungen der Objekte mit den zusätzlichen Feldern `user_agent` und `age` sind.

Die folgende Tabelle enthält die dokumentierten Berichtstypen, die zugehörigen Bericht-Dictionaries und Hinweise zu den Verstößen. Beachten Sie, dass mit Ausnahme von `crash`- und `csp-hash`-Berichten alle aufgeführten Berichte von Observern erfasst und an Server-Endpunkte gesendet werden können. `crash`-Berichte können nicht in JavaScript erfasst werden, weil die beobachtete Seite abgestürzt ist. `csp-hash`-Berichte werden ausschließlich an Server-Endpunkte gesendet.

| Typ                            | Berichtsobjekt                                                                          | Hinweise                                                                                              |
| ------------------------------ | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `coep`                         | [`COEPViolationReport`](/de/docs/Web/API/COEPViolationReport)                           | Verstöße gegen {{httpheader("Cross-Origin-Embedder-Policy")}} (COEP)                                  |
| `coop`                         | `COOPViolationReport`                                                                   | Verstöße gegen {{httpheader("Cross-Origin-Opener-Policy")}} (COOP)                                    |
| `crash`                        | [`CrashReport`](/de/docs/Web/API/CrashReport)                                           | Berichte über Browserabstürze                                                                         |
| `csp-hash`                     | Keines (nur Server)                                                                     | [CSP-Hash-Berichte](/de/docs/Web/HTTP/Guides/CSP#monitoring_scripts_with_hash_reporting)              |
| `csp-violation`                | [`CSPViolationReport`](/de/docs/Web/API/CSPViolationReport)                             | Verstöße gegen die [Content Security Policy (CSP)](/de/docs/Web/HTTP/Guides/CSP)                      |
| `deprecation`                  | [`DeprecationReport`](/de/docs/Web/API/DeprecationReport)                               | Von der Website verwendete veraltete Funktionen                                                       |
| `integrity-violation`          | [`IntegrityViolationReport`](/de/docs/Web/API/IntegrityViolationReport)                 | Verstöße gegen {{httpheader("Integrity-Policy")}}                                                     |
| `intervention`                 | [`InterventionReport`](/de/docs/Web/API/InterventionReport)                             | Vom User Agent blockierte Funktionen, etwa Anzeigen, die die Seitenleistung erheblich beeinträchtigen |
| `permissions-policy-violation` | [`PermissionsPolicyViolationReport`](/de/docs/Web/API/PermissionsPolicyViolationReport) | Verstöße gegen {{httpheader("Permissions-Policy")}}                                                   |

Eine Liste der Typen kann auch im Parameter [`options.types`](/de/docs/Web/API/ReportingObserver/ReportingObserver#types) angegeben werden, der an den `ReportingObserver()`-Konstruktor übergeben wird.

### Reporting-Observer

Berichte können über [`ReportingObserver`](/de/docs/Web/API/ReportingObserver)-Objekte abgerufen werden, die mittels JavaScript innerhalb der Website erstellt werden, für die Sie Berichte erfassen möchten. Dieses Verfahren ist weniger ausfallsicher als das Senden von Berichten an einen Server, da ein Seitenabsturz verhindern kann, dass Sie die Berichte abrufen. Es ist jedoch einfacher einzurichten und flexibler.

Ein `ReportingObserver`-Objekt wird mit dem [`ReportingObserver()`](/de/docs/Web/API/ReportingObserver/ReportingObserver)-Konstruktor erstellt, dem zwei Parameter übergeben werden:

- Eine Callback-Funktion mit zwei Parametern: einem Array der Berichte, die sich in der Berichtswarteschlange des Observers befinden, und einer Referenz auf dasselbe `ReportingObserver`-Objekt. Dadurch lässt sich die Beobachtung direkt aus dem Callback heraus steuern. Der Callback wird ausgeführt, wenn die Beobachtung beginnt.
- Ein Options-Dictionary, mit dem Sie die zu erfassenden [Berichtstypen](/de/docs/Web/API/ReportingObserver/ReportingObserver#types) angeben und festlegen können, ob Berichte, die vor der Erstellung des Observers erzeugt wurden, erfasst werden sollen (`buffered: true`).

Anschließend stehen Methoden zur Verfügung, um mit dem Erfassen von Berichten zu beginnen ([`ReportingObserver.observe()`](/de/docs/Web/API/ReportingObserver/observe)), die derzeit in der Berichtswarteschlange befindlichen Berichte abzurufen ([`ReportingObserver.takeRecords()`](/de/docs/Web/API/ReportingObserver/takeRecords)) und den Observer zu trennen, sodass er keine weiteren Berichte erfassen kann ([`ReportingObserver.disconnect()`](/de/docs/Web/API/ReportingObserver/disconnect)).

### Reporting-Server-Endpunkte

Der User Agent kann Berichte auch mittels einer `POST`-Anfrage mit dem {{HTTPHeader("Content-Type")}} `application/reports+json` an entfernte _Server-Endpunkte_ senden. Die meisten Berichte sind Serialisierungen des entsprechenden Dictionarys für den jeweiligen [Berichtstyp](#berichtstypen). Beispielsweise ist ein Bericht über einen CSP-Verstoß die Serialisierung eines [`CSPViolationReport`](/de/docs/Web/API/CSPViolationReport)-Objekts. Eine Ausnahme bilden `csp-hash`-Berichte, für die es kein entsprechendes Dictionary gibt: Ihr Format wird unter [Skripte mit Hash-Berichten überwachen](/de/docs/Web/HTTP/Guides/CSP#monitoring_scripts_with_hash_reporting) beschrieben.

An Endpunkte gesendete Berichte können unabhängig davon abgerufen werden, ob die zugehörigen Websites noch ausgeführt werden. Das ist nützlich: Ein Absturz kann beispielsweise eine Website zum Stillstand bringen und die Ausführung sämtlichen Codes beenden. Ein Bericht kann dennoch abgerufen werden und Entwicklern Hinweise auf die Ursache liefern.

> [!NOTE]
> Die Zustellung von Berichten ist nicht vollständig garantiert – bei einem schwerwiegenden Fehler kann ein Bericht möglicherweise nicht erfasst werden.

Der HTTP-Header {{httpheader("Reporting-Endpoints")}} wird verwendet, um Namen und URLs verschiedener Endpunkte anzugeben, die dem User Agent für die Übermittlung von Berichten zur Verfügung stehen. Diese Endpunkte können anschließend in bestimmten HTTP-Antwort-Headern angegeben werden, um festzulegen, an welchen Endpunkt (oder in manchen Fällen an welche Endpunkte) die zugehörigen Berichte übermittelt werden. Berichtstypen ohne zugehörigen HTTP-Header, etwa `crash`-, `deprecation`- und `intervention`-Berichte, werden üblicherweise an den [Reporting-Endpunkt `"default"`](/de/docs/Web/HTTP/Reference/Headers/Reporting-Endpoints#default_reporting_endpoint) gesendet. Dabei handelt es sich lediglich um einen Endpunkt mit dem Namen „default“, der über den Header `Reporting-Endpoints` angegeben wird.

Die Möglichkeiten, Server-Endpunkte für die einzelnen Berichtstypen festzulegen, sind nachstehend aufgeführt:

`coep`

- `report-to`-Parameter in {{HTTPHeader("Cross-Origin-Embedder-Policy")}} oder {{HTTPHeader("Cross-Origin-Embedder-Policy-Report-Only")}}

`csp-violation`

- {{CSP("report-to")}}-Direktive in {{HTTPHeader("Content-Security-Policy")}} oder {{HTTPHeader("Content-Security-Policy-Report-Only")}}.

`csp-hash`

- {{CSP("report-to")}}-Direktive in {{HTTPHeader("Content-Security-Policy")}} oder {{HTTPHeader("Content-Security-Policy-Report-Only")}}, wenn die Richtlinie eines der Schlüsselwörter [`'report-sha256'`, `'report-sha384'` oder `'report-sha512'`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#report-hash_algorithm) enthält.

`integrity-violation`

- [`endpoints`](/de/docs/Web/HTTP/Reference/Headers/Integrity-Policy#endpoints)-Feld in {{httpheader("Integrity-Policy")}} oder {{httpheader("Integrity-Policy-Report-Only")}}

`permissions-policy-violation`

- `report-to`-Parameter in {{HTTPHeader("Permissions-Policy")}} oder {{HTTPHeader("Permissions-Policy-Report-Only")}}
- [`"default"`-Endpunkt](/de/docs/Web/HTTP/Reference/Headers/Reporting-Endpoints#default_reporting_endpoint)

`crash`

- `crash-reporting`-Endpunkt
- `default`-Endpunkt.

`deprecation`

- `default`-Endpunkt.

`intervention`

- `default`-Endpunkt.

### Berichte über WebDriver erzeugen

Die Spezifikation der Reporting API definiert außerdem eine [WebDriver](/de/docs/Web/WebDriver)-Erweiterung namens Generate Test Report, mit der sich die Erzeugung von Berichten während automatisierter Tests simulieren lässt. Über WebDriver erzeugte Berichte werden von allen registrierten `ReportingObserver`-Objekten auf der geladenen Website erfasst. Dies ist noch nicht dokumentiert.

## Schnittstellen

- [`CrashReportContext`](/de/docs/Web/API/CrashReportContext)
  - : Stellt Methoden bereit, mit denen beliebige Daten für den aktuellen Browsing-Kontext der obersten Ebene aufgezeichnet werden können. Bei einem Browserabsturz werden diese Daten einem [`CrashReport`](/de/docs/Web/API/CrashReport) hinzugefügt und an einen Reporting-Endpunkt gesendet.
- [`ReportingObserver`](/de/docs/Web/API/ReportingObserver)
  - : Ein Objekt, mit dem Berichte bei ihrer Erzeugung erfasst und abgerufen werden können.

### Verwandte Schnittstellen

- [`SecurityPolicyViolationEvent`](/de/docs/Web/API/SecurityPolicyViolationEvent)
  - : Repräsentiert das Ereignisobjekt eines `securitypolicyviolation`-Ereignisses, das bei einem CSP-Verstoß auf einem Element, Dokument oder Worker ausgelöst wird.
    Dies ist als Teil der HTTP-Spezifikationen zur [Content Security Policy (CSP)](/de/docs/Web/HTTP/Guides/CSP) definiert.

## Dictionaries

- [`COEPViolationReport`](/de/docs/Web/API/COEPViolationReport)
  - : Enthält Einzelheiten zu einem Verstoß gegen {{httpheader("Cross-Origin-Embedder-Policy")}} (COEP).
- [`CrashReport`](/de/docs/Web/API/CrashReport)
  - : Enthält Einzelheiten zu einem Browserabsturz.
- [`CSPViolationReport`](/de/docs/Web/API/CSPViolationReport)
  - : Enthält Einzelheiten zu einem CSP-Verstoß.
    Dies ist als Teil der HTTP-Spezifikationen zur [Content Security Policy (CSP)](/de/docs/Web/HTTP/Guides/CSP) definiert.
- [`DeprecationReport`](/de/docs/Web/API/DeprecationReport)
  - : Enthält Einzelheiten zu veralteten Funktionen der Webplattform, die von einer Website verwendet werden.
- [`InterventionReport`](/de/docs/Web/API/InterventionReport)
  - : Enthält Einzelheiten zu einem Bericht über einen Eingriff, der erzeugt wird, wenn der Browser eine Anfrage der Website ablehnt, beispielsweise aus Sicherheitsgründen.
- [`IntegrityViolationReport`](/de/docs/Web/API/IntegrityViolationReport)
  - : Enthält Informationen über eine Ressource, die blockiert wurde, weil sie die von ihrer {{httpheader("Integrity-Policy")}} geforderten Garantien für Subresource Integrity nicht erfüllt hat, oder die bei einer über {{httpheader("Integrity-Policy-Report-Only")}} festgelegten Richtlinie im Berichtsmodus blockiert würde.
    Dies ist als Teil der [Subresource-Integrity](/de/docs/Web/Security/Defenses/Subresource_Integrity)-Spezifikation definiert.
- [`PermissionsPolicyViolationReport`](/de/docs/Web/API/PermissionsPolicyViolationReport)
  - : Enthält Einzelheiten zu einem Verstoß gegen {{httpheader("Permissions-Policy")}}.

## Verwandte HTTP-Header

Diese HTTP-Antwort-Header definieren die Endpunkte, an die Berichte gesendet werden.

- {{HTTPHeader("Reporting-Endpoints")}}
  - : Legt Namen und URLs von Reporting-Endpunkten fest.
    Diese Endpunkte können in der `report-to`-Direktive verwendet werden, die mit verschiedenen HTTP-Headern genutzt werden kann, darunter {{httpheader("Content-Security-Policy")}} und {{HTTPHeader("Content-Security-Policy-Report-Only")}}.
- {{HTTPHeader("Report-To")}} {{deprecated_inline}}
  - : Ist nicht mehr Teil der Reporting API, wird aber noch von einigen Browsern unterstützt. Dieser Header legt Namen und URLs von Gruppen von Reporting-Endpunkten fest. Diese Gruppen können mit verschiedenen HTTP-Headern verwendet werden, insbesondere für [Network Error Logging](/de/docs/Web/HTTP/Guides/Network_Error_Logging), das noch nicht für die Unterstützung von `Reporting-Endpoints` aktualisiert wurde. Andere Berichte der Reporting API sollten stattdessen `Reporting-Endpoints` verwenden, um künftig besser unterstützt zu werden.

## Beispiele

### Berichte über veraltete Funktionen

Dieses Beispiel zeigt, wie Sie mithilfe eines [`ReportingObserver`](/de/docs/Web/API/ReportingObserver) `"deprecation"`-Berichte auf einer Seite erfassen, die solche Berichte auslöst.

Wir haben uns für die Anzeige eines `"deprecation"`-Berichts entschieden, weil dafür keine bestimmten HTTP-Header gesetzt werden müssen. Das Beispiel kann daher als interaktives MDN-Beispiel ausgeführt werden.

```html hidden
<pre id="log"></pre>
```

```css hidden
#log {
  height: 200px;
  margin: 10px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText = `${logElement.innerText}${text}\n`;
  logElement.scrollTop = logElement.scrollHeight;
}
```

#### JavaScript

Zunächst erstellen wir ein neues [`ReportingObserver`](/de/docs/Web/API/ReportingObserver)-Objekt, das Berichte des Typs `"deprecation"` erfasst. Dabei übergeben wir einen Callback, der die Berichte empfängt und protokolliert.

```js
const options = {
  types: ["deprecation"],
  buffered: true,
};

const observer = new ReportingObserver((reports, observer) => {
  reports.forEach((report) => {
    log(JSON.stringify(report, null, 2));
  });
}, options);

// Start the observer
observer.observe();
```

Anschließend führen wir den folgenden Code aus, der synchrones XHR verwendet (eine veraltete API). Beachten Sie, dass dieser Code nach dem Observer definiert ist, den er auslöst, sobald der Observer aktiv ist.

```js
const xhr = new XMLHttpRequest();
xhr.open("GET", "/", false); // false = synchronous (deprecated)
xhr.send();
```

#### Ergebnisse

In Browsern, die Berichte über veraltete Funktionen unterstützen, sollte unten ein Bericht angezeigt werden. Beachten Sie, dass `type` den Wert `"deprecation"` hat.

{{EmbedLiveSample("reporting_deprecated_features", "100%", "280px")}}

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Content Security Policy](/de/docs/Web/HTTP/Guides/CSP)
- [`Permissions-Policy`](/de/docs/Web/HTTP/Reference/Headers/Permissions-Policy)
