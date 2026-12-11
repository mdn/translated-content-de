---
title: "CSPViolationReport: disposition-Eigenschaft"
short-title: disposition
slug: Web/API/CSPViolationReport/disposition
l10n:
  sourceCommit: be83e528d8ad641e7978c5e166562072081d28f4
---

{{APIRef("Reporting API")}}

Die Eigenschaft **`disposition`** des [`CSPViolationReport`](/de/docs/Web/API/CSPViolationReport)-Dictionary gibt an, ob der User Agent so konfiguriert ist, dass er Verstöße gegen die [Content Security Policy (CSP)](/de/docs/Web/HTTP/Guides/CSP) durchsetzt oder nur meldet.

## Wert

Mögliche Werte sind:

- `"enforce"`
  - : Die Richtlinie wird durchgesetzt und die Ressourcenanforderung wird blockiert.
    Dies gilt für Verstöße gegen Richtlinien, die mit {{httpheader("Content-Security-Policy")}} festgelegt wurden.
- `"report"`
  - : Der Verstoß wird gemeldet, aber die Ressourcenanforderung wird nicht blockiert.
    Dies gilt für Verstöße gegen Richtlinien, die mit {{httpheader("Content-Security-Policy-Report-Only")}} festgelegt wurden.

## Beispiele

### CSP-Verstoß durch ein Inline-Skript mit Anzeige von disposition

Dieses Beispiel löst mit einem Inline-Skript einen CSP-Verstoß aus und meldet ihn mithilfe eines [`ReportingObserver`](/de/docs/Web/API/ReportingObserver).
Der Wert von `disposition` wird protokolliert.

#### HTML

Die folgende HTML-Datei verwendet das Element [`<meta>`](/de/docs/Web/HTML/Reference/Elements/meta), um `default-src` in {{httpheader('Content-Security-Policy')}} auf `self` festzulegen. Dadurch können Skripte und andere Ressourcen von derselben Domain geladen werden, Inline-Skripte dürfen jedoch nicht ausgeführt werden.
Das Dokument enthält außerdem ein Inline-Skript, das daher einen CSP-Verstoß auslösen sollte.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta
      http-equiv="Content-Security-Policy"
      content="default-src 'self'; report-to csp-endpoint" />
    <meta
      http-equiv="Reporting-Endpoints"
      content="csp-endpoint='https://example.com/csp-reports'" />
    <script src="main.js"></script>
    <title>CSP: Violation due to inline script</title>
  </head>
  <body>
    <h1>CSP: Violation due to inline script</h1>
    <script>
      const int = 4;
    </script>
  </body>
</html>
```

#### JavaScript (main.js)

Das obige Dokument lädt auch das externe Skript `main.js`, das unten gezeigt wird.
Da es von derselben Domain wie das HTML geladen wird, wird es von der CSP nicht blockiert.

Das Skript erstellt einen neuen [`ReportingObserver`](/de/docs/Web/API/ReportingObserver), um Berichte über CSP-Verstöße vom Typ `"csp-violation"` zu beobachten.
Bei jedem Aufruf der Callback-Funktion lesen wir den Inhalt des ersten Eintrags im Berichtsarray aus und protokollieren damit die Datei, Zeile und Spalte des Verstoßes in der Konsole.

```js
// main.js
const observer = new ReportingObserver(
  (reports, observer) => {
    const cspViolationBody = reports[0].body;
    console.log(`disposition: ${cspViolationBody.disposition}`);
    // For example: "enforce"
  },
  {
    types: ["csp-violation"],
    buffered: true,
  },
);

observer.observe();
```

Beachten Sie, dass das zurückgegebene Array mehrere Berichte enthalten kann. Der Kürze halber protokollieren wir jedoch nur die Werte des ersten Elements.

#### Ergebnisse

Wenn der obige Code bereitgestellt wird, sieht die Protokollausgabe wie folgt aus:

```plain
disposition: enforce
```

> [!NOTE]
> Wenn `Content-Security-Policy-Report-Only` aktiviert wäre, hätte `disposition` den Wert `report`.
> Beachten Sie jedoch, dass `Content-Security-Policy-Report-Only` als HTTP-Header ausgeliefert werden muss: Es kann nicht wie oben im Element `<meta>` festgelegt werden.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`SecurityPolicyViolationEvent.disposition`](/de/docs/Web/API/SecurityPolicyViolationEvent/disposition)
