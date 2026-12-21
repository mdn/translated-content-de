---
title: "Content-Security-Policy: report-to-Direktive"
short-title: report-to
slug: Web/HTTP/Reference/Headers/Content-Security-Policy/report-to
l10n:
  sourceCommit: 36bfabf968e076e3f04248b42ee53773084f2a98
---

Die **`report-to`**-Direktive von `Content-Security-Policy` gibt den Namen des Endpunkts an, den der Browser verwenden soll, um CSP-Verstöße und [Skript-Hashes](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#report-hash_algorithm) zu melden.

Wenn ein CSP-Verstoß auftritt, wird ein Bericht erstellt, der eine serialisierte Instanz des Objekts [`CSPViolationReport`](/de/docs/Web/API/CSPViolationReport) enthält.
Dieser Bericht wird mithilfe der in der [Reporting API](/de/docs/Web/API/Reporting_API) definierten allgemeinen Mechanismen an die URL gesendet, die dem Endpunktnamen entspricht.

Wenn die Richtlinie eines der Schlüsselwörter `'report-sha256'`, `'report-sha384'` oder `'report-sha512'` enthält, sendet der Browser außerdem für jedes Skript, das das Dokument lädt, einen Hash-Bericht an denselben Endpunkt.
Weitere Informationen finden Sie unter [Skripte mithilfe von Hash-Berichten überwachen](/de/docs/Web/HTTP/Guides/CSP#monitoring_scripts_with_hash_reporting) im CSP-Leitfaden.

Der Server muss die Zuordnung zwischen Endpunktnamen und den entsprechenden URLs separat im HTTP-Antwortheader {{HTTPHeader("Reporting-Endpoints")}} bereitstellen.

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">CSP-Version</th>
      <td>3</td>
    </tr>
    <tr>
      <th scope="row">Direktivtyp</th>
      <td>{{Glossary("Reporting_directive", "Reporting-Direktive")}}</td>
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
Es kann sich auch um den Namen einer Gruppe handeln, die der Server im HTTP-Antwortheader {{HTTPHeader("Report-To")}} {{deprecated_inline}} bereitstellt.

### Syntax von Berichten über Verstöße

Ein Bericht über einen CSP-Verstoß ist ein als JSON serialisiertes Objekt vom Typ [`CSPViolationReport`](/de/docs/Web/API/CSPViolationReport) mit einer `type`-Eigenschaft, deren Wert `"csp-violation"` ist.
Berichte werden über eine {{httpmethod("POST")}}-Anfrage mit dem {{HTTPHeader("Content-Type")}} `application/reports+json` an die Zielendpunkte gesendet.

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

Beachten Sie, dass die anderen Beispiele auf dieser Seite `report-uri` nicht zeigen.

## Beispiele

### Einen Endpunkt für Berichte über CSP-Verstöße festlegen

Ein Server kann die Zuordnung zwischen Endpunktnamen und URLs mithilfe des Headers {{HTTPHeader("Reporting-Endpoints")}} in der HTTP-Antwort definieren.
Es kann ein beliebiger Name verwendet werden: Hier wurde `name-of-endpoint` gewählt.

```http
Reporting-Endpoints: name-of-endpoint="https://example.com/csp-reports"
```

Der Server kann diesen Endpunktnamen mithilfe der `report-to`-Direktive als Ziel für Berichte über CSP-Verstöße festlegen:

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
