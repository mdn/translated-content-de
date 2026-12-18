---
title: "Content-Security-Policy: report-to-Direktive"
short-title: report-to
slug: Web/HTTP/Reference/Headers/Content-Security-Policy/report-to
l10n:
  sourceCommit: 4e0d95b83d6cb560aeabb5b8d3b5d457deb26748
---

Die **`report-to`**-Direktive von `Content-Security-Policy` gibt den Namen des Endpunkts an, den der Browser zum Melden von CSP-Verstößen verwenden soll.

Wenn ein CSP-Verstoß auftritt, wird ein Bericht erstellt, der eine serialisierte Instanz des [`CSPViolationReport`](/de/docs/Web/API/CSPViolationReport)-Objekts enthält.
Dieser Bericht wird über die allgemeinen Mechanismen der [Reporting API](/de/docs/Web/API/Reporting_API) an die URL gesendet, die dem Endpunktnamen entspricht.

Der Server muss die Zuordnung zwischen Endpunktnamen und den zugehörigen URLs separat im HTTP-Antwortheader {{HTTPHeader("Reporting-Endpoints")}} bereitstellen.

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">CSP-Version</th>
      <td>3</td>
    </tr>
    <tr>
      <th scope="row">Direktivtyp</th>
      <td>{{Glossary("Reporting_directive", "Berichtsdirektive")}}</td>
    </tr>
    <tr>
      <th colspan="2" scope="row">
        Diese Direktive wird im Element {{HTMLElement("meta")}} nicht unterstützt.
      </th>
    </tr>
  </tbody>
</table>

## Syntax

```http
Content-Security-Policy: …; report-to <endpoint_name>
```

`<endpoint_name>` ist der Name eines Endpunkts, der durch den HTTP-Antwortheader {{HTTPHeader("Reporting-Endpoints")}} bereitgestellt wird.
Es kann auch der Name einer Gruppe sein, die der Server im HTTP-Antwortheader {{HTTPHeader("Report-To")}} {{deprecated_inline}} bereitstellt.

### Syntax von Verstoßberichten

Ein CSP-Verstoßbericht ist ein JSON-serialisiertes [`CSPViolationReport`](/de/docs/Web/API/CSPViolationReport)-Objekt mit einer `type`-Eigenschaft, deren Wert `"csp-violation"` ist.
Berichte werden mit einer {{httpmethod("POST")}}-Anfrage und dem {{HTTPHeader("Content-Type")}} `application/reports+json` an die Zielendpunkte gesendet.

Das JSON für einen einzelnen Bericht könnte so aussehen:

```json
{
  "age": 53531,
  "body": {
    "blockedURL": "inline",
    "columnNumber": 39,
    "disposition": "enforce",
    "documentURL": "https://example.com/csp-report",
    "effectiveDirective": "script-src-elem",
    "lineNumber": 121,
    "originalPolicy": "default-src 'self'; report-to csp-endpoint-name",
    "referrer": "https://www.google.com/",
    "sample": "console.log(\"lo\")",
    "sourceFile": "https://example.com/csp-report",
    "statusCode": 200
  },
  "type": "csp-violation",
  "url": "https://example.com/csp-report",
  "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/127.0.0.0 Safari/537.36"
}
```

## Hinweise zur Verwendung

Die `report-to`-Direktive soll `report-uri` ersetzen.
Wenn eine Richtlinie beide Direktiven enthält, ignorieren Browser, die `report-to` unterstützen, die `report-uri`-Direktive.
Sie können beide Direktiven wie folgt angeben:

```http
Content-Security-Policy: …; report-uri https://endpoint.example.com; report-to endpoint_name
```

Beachten Sie, dass `report-uri` in den anderen Beispielen dieses Artikels nicht angegeben wird.

## Beispiele

### Einen Endpunkt für CSP-Verstoßberichte festlegen

Ein Server kann die Zuordnung zwischen Endpunktnamen und URLs über den Header {{HTTPHeader("Reporting-Endpoints")}} in der HTTP-Antwort definieren.
Dafür kann ein beliebiger Name verwendet werden; hier wurde `name-of-endpoint` gewählt.

```http
Reporting-Endpoints: name-of-endpoint="https://example.com/csp-reports"
```

Der Server kann diesen Endpunktnamen mit der `report-to`-Direktive als Ziel für CSP-Verstoßberichte festlegen:

```http
Content-Security-Policy: default-src 'self'; report-to name-of-endpoint
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{HTTPHeader("Reporting-Endpoints")}}
- {{HTTPHeader("Content-Security-Policy")}}
- {{HTTPHeader("Content-Security-Policy-Report-Only")}}
- [Reporting API](/de/docs/Web/API/Reporting_API)
