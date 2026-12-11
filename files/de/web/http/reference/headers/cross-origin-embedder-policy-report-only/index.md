---
title: Cross-Origin-Embedder-Policy-Report-Only (COEP) header
short-title: Cross-Origin-Embedder-Policy-Report-Only
slug: Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy-Report-Only
l10n:
  sourceCommit: 6d2e3efdf9ac0f62935d504c1fe87f5128e81f37
---

Der HTTP-{{Glossary("response_header", "Response-Header")}} **`Cross-Origin-Embedder-Policy-Report-Only`** (COEP) konfiguriert die _reine Berichtsrichtlinie_ des aktuellen Dokuments für das Laden und Einbetten von Cross-Origin-Ressourcen, die im Modus `no-cors` angefordert werden.

Mit diesem Header können Website-Administratoren Meldungen über Ressourcen erhalten, die durch {{HTTPHeader("Cross-Origin-Embedder-Policy")}} blockiert würden, ohne deren Laden zu verhindern. So lässt sich die Richtlinie schrittweise einführen.

Verstöße gegen die Richtlinie können über die [Reporting API](/de/docs/Web/API/Reporting_API) gemeldet werden. Berichte können auf der Seite, für die die Richtlinie festgelegt wurde, mit einem [`ReportingObserver`](/de/docs/Web/API/ReportingObserver) beobachtet und an Server-Endpunkte gesendet werden. Diese werden in einem {{HTTPHeader("Reporting-Endpoints")}}-HTTP-Response-Header definiert und über den Parameter [`report-to`](#report-to_endpoint_name) ausgewählt. Weitere Informationen finden Sie unter [`COEPViolationReport`](/de/docs/Web/API/COEPViolationReport).

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">Header-Typ</th>
      <td>{{Glossary("Response_header", "Response-Header")}}</td>
    </tr>
  </tbody>
</table>

## Syntax

```http
Cross-Origin-Embedder-Policy-Report-Only: <token>; <parameter>
```

### Direktiven

Der Header sollte nur mit einem einzelnen Token und einem `report-to`-Endpunkt gesetzt werden.

Wird der Header mehrfach oder mit mehreren Token gesetzt, entspricht dies dem Wert `unsafe-none`. Ohne `report-to` hat der Header keine praktische Wirkung.

Der Wert `<token>` kann einer der folgenden sein:

- `unsafe-none`
  - : Ermöglicht dem Dokument, im Modus `no-cors` angeforderte Cross-Origin-Ressourcen **ohne** ausdrückliche Erlaubnis über den {{HTTPHeader("Cross-Origin-Resource-Policy")}}-Header zu laden.
    Dies ist der Standardwert.

- `require-corp`
  - : Ein Dokument kann nur Ressourcen vom selben Origin laden, die im Modus `no-cors` angefordert werden, oder Ressourcen, deren {{HTTPHeader("Cross-Origin-Resource-Policy")}}-Header ausdrücklich auf einen Wert gesetzt ist, der ihre Einbettung erlaubt.

    COEP blockiert das Laden von Cross-Origin-Ressourcen, sofern nicht eine der folgenden Bedingungen erfüllt ist:
    - Die Ressource wird im Modus `no-cors` angefordert und die Antwort enthält einen {{HTTPHeader("Cross-Origin-Resource-Policy")}}-Header, der das Laden in den Origin des Dokuments erlaubt.
    - Die Ressource wird im Modus `cors` angefordert, beispielsweise in HTML mit dem Attribut [`crossorigin`](/de/docs/Web/HTML/Reference/Attributes/crossorigin) oder in JavaScript durch eine Anfrage mit [`{mode="cors"}`](/de/docs/Web/API/RequestInit#cors).
      Beachten Sie, dass Anfragen im Modus `cors` weder durch COEP blockiert werden noch COEP-Verstöße auslösen. Sie müssen jedoch weiterhin durch CORS erlaubt sein.

- `credentialless`
  - : Ein Dokument kann Cross-Origin-Ressourcen, die im [Modus `no-cors`](/de/docs/Web/API/Request/mode) angefordert werden, **ohne** ausdrückliche Erlaubnis über den {{HTTPHeader("Cross-Origin-Resource-Policy")}}-Header laden.
    In diesem Fall werden die Anfragen ohne Anmeldedaten gesendet: Cookies werden in der Anfrage weggelassen und in der Antwort ignoriert.

    Für andere [Anfragemodi](/de/docs/Web/API/Request/mode#cors) verhält sich das Laden von Cross-Origin-Ressourcen wie bei [`require-corp`](#require-corp).
    Beispielsweise muss eine im Modus `cors` angeforderte Cross-Origin-Ressource CORS unterstützen und durch CORS erlaubt sein.

Der Wert `<parameter>` ist optional und kann Folgendes sein:

- `report-to <endpoint_name>` {{optional_inline}}
  - : `<endpoint_name>` ist der Name des Endpunkts, an den Richtlinienverstöße gesendet werden.
    Die Zuordnung des Namens zu einem bestimmten Endpunkt wird separat im {{httpheader("Reporting-Endpoints")}}-HTTP-Header definiert.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{HTTPHeader("Cross-Origin-Embedder-Policy")}}
- {{HTTPHeader("Cross-Origin-Opener-Policy")}}
- [`Window.crossOriginIsolated`](/de/docs/Web/API/Window/crossOriginIsolated) und [`WorkerGlobalScope.crossOriginIsolated`](/de/docs/Web/API/WorkerGlobalScope/crossOriginIsolated)
- [`ReportingObserver`](/de/docs/Web/API/ReportingObserver)
- [`COEPViolationReport`](/de/docs/Web/API/COEPViolationReport)
- [Reporting API](/de/docs/Web/API/Reporting_API)
- [Cross Origin Opener Policy](https://web.dev/articles/why-coop-coep#coep) in _Why you need "cross-origin isolated" for powerful features_ auf web.dev (2020)
- [COOP and COEP explained: Artur Janc, Charlie Reis, Anne van Kesteren](https://docs.google.com/document/d/1zDlfvfTJ_9e8Jdc8ehuV4zMEu9ySMCiTGMS9y0GU92k/edit?tab=t.0) (2020)
