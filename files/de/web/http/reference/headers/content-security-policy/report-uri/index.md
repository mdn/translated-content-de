---
title: "Content-Security-Policy: report-uri-Direktive"
short-title: report-uri
slug: Web/HTTP/Reference/Headers/Content-Security-Policy/report-uri
l10n:
  sourceCommit: 4e0d95b83d6cb560aeabb5b8d3b5d457deb26748
---

> [!WARNING]
> Die Direktive {{CSP("report-to")}} soll `report-uri` ersetzen.
> Wenn eine Richtlinie beide Direktiven enthält, ignorieren Browser, die `report-to` unterstützen, `report-uri`.
>
> Sie können beide Direktiven wie folgt angeben:
>
> ```http
> Content-Security-Policy: …; report-uri https://endpoint.example.com; report-to endpoint_name
> ```

Die veraltete **`report-uri`**-Direktive des HTTP-Headers {{HTTPHeader("Content-Security-Policy")}} (CSP) weist den User Agent an, Versuche zu melden, gegen die Content Security Policy zu verstoßen.
Diese Verstoßberichte bestehen aus [JSON-Dokumenten](#syntax_des_verstoßberichts), die per HTTP-`POST`-Anfrage an die angegebene URI gesendet werden.

Die Direktive hat für sich genommen keine Wirkung, sondern erhält erst in Kombination mit anderen Direktiven eine Bedeutung.

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">CSP-Version</th>
      <td>1</td>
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
Content-Security-Policy: report-uri <uri>;
Content-Security-Policy: report-uri <uri> <uri>;
```

- \<uri>
  - : Eine URI, die angibt, wohin der Bericht gesendet werden muss.

### Syntax des Verstoßberichts

Das JSON-Berichtsobjekt wird per HTTP-`POST`-Anfrage mit dem {{HTTPHeader("Content-Type")}} `application/csp-report` gesendet.

> [!NOTE]
> Verstoßberichte sollten als Daten betrachtet werden, die von Angreifern kontrolliert werden können.
> Ihr Inhalt sollte vor dem Speichern oder Darstellen ordnungsgemäß bereinigt werden.
> Dies gilt insbesondere für die Eigenschaft [script-sample](#script-sample), falls sie vorhanden ist.

Das JSON-Berichtsobjekt hat eine einzige Eigenschaft auf oberster Ebene, `"csp-report"`. Diese enthält ein Objekt mit den folgenden Eigenschaften:

- `blocked-uri`
  - : Die URI der Ressource, deren Laden durch die Content Security Policy blockiert wurde.
    Wenn die blockierte URI einen anderen Origin als `document-uri` hat, wird sie auf Schema, Host und Port gekürzt.
- `disposition`
  - : Entweder `"enforce"` oder `"report"`, je nachdem, ob der Header {{HTTPHeader("Content-Security-Policy-Report-Only")}} oder der Header `Content-Security-Policy` verwendet wird.
- `document-uri`
  - : Die URI des Dokuments, in dem der Verstoß aufgetreten ist.
- `effective-directive`
  - : Die Direktive, deren Durchsetzung den Verstoß verursacht hat.
    Einige Browser geben möglicherweise andere Werte an. Chrome kann beispielsweise `style-src-elem`/`style-src-attr` angeben, selbst wenn `style-src` die durchgesetzte Direktive war.
- `original-policy`
  - : Die ursprüngliche Richtlinie, wie sie im HTTP-Header `Content-Security-Policy` angegeben wurde.
- `referrer` {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : Der Referrer des Dokuments, in dem der Verstoß aufgetreten ist.
- `script-sample`
  - : Die ersten 40 Zeichen des Inline-Skripts, Event-Handlers oder Styles, das beziehungsweise der den Verstoß verursacht hat.
    Verstöße, die von externen Dateien ausgehen, werden nicht in den Bericht aufgenommen.

    Dies gilt nur für Verstöße gegen [`script-src*`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src) und [`style-src*`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/style-src), wenn die entsprechende `Content-Security-Policy`-Direktive das Schlüsselwort [`'report-sample'`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#report-sample) enthält.

- `status-code`
  - : Der HTTP-Statuscode der Ressource, auf der das globale Objekt instanziiert wurde.
- `violated-directive` {{deprecated_inline}}
  - : Die Direktive, deren Durchsetzung den Verstoß verursacht hat. `violated-directive` ist eine frühere Bezeichnung für das Feld `effective-directive` und enthält denselben Wert.

## Beispiele

### CSP-Verstoßbericht mit Content-Security-Policy

Betrachten wir eine Seite unter `http://example.com/signup.html`.
Sie verwendet die folgende Richtlinie, die alles außer Stylesheets verbietet, die von `cdn.example.com` geladen werden.

```http
Content-Security-Policy: default-src 'none'; style-src cdn.example.com; report-uri /_/csp-reports
```

Der HTML-Code von `signup.html` sieht so aus:

```html
<!doctype html>
<html lang="en-US">
  <head>
    <meta charset="UTF-8" />
    <title>Sign Up</title>
    <link rel="stylesheet" href="css/style.css" />
  </head>
  <body>
    Here be content.
  </body>
</html>
```

Erkennen Sie den Fehler? Stylesheets dürfen nur von `cdn.example.com` geladen werden, die Website versucht jedoch, eines von ihrem eigenen Origin (`http://example.com`) zu laden.
Ein Browser, der CSP durchsetzen kann, würde beim Aufrufen des Dokuments den folgenden Verstoßbericht als `POST`-Anfrage an `http://example.com/_/csp-reports` senden:

```json
{
  "csp-report": {
    "blocked-uri": "http://example.com/css/style.css",
    "disposition": "enforce",
    "document-uri": "http://example.com/signup.html",
    "effective-directive": "style-src-elem",
    "original-policy": "default-src 'none'; style-src cdn.example.com; report-uri /_/csp-reports",
    "referrer": "",
    "status-code": 200,
    "violated-directive": "style-src-elem"
  }
}
```

Wie Sie sehen, enthält der Bericht in `blocked-uri` den vollständigen Pfad zur Ressource, die den Verstoß verursacht hat.
Das ist nicht immer der Fall.
Wenn `signup.html` beispielsweise versuchen würde, CSS von `http://anothercdn.example.com/stylesheet.css` zu laden, würde der Browser _nicht_ den vollständigen Pfad aufnehmen, sondern nur den Origin (`http://anothercdn.example.com`), um zu verhindern, dass vertrauliche Informationen über Cross-Origin-Ressourcen preisgegeben werden.
Die CSP-Spezifikation [erläutert dieses Verhalten](https://w3c.github.io/webappsec-csp/#security-violation-reports).

### CSP-Verstoßbericht mit Content-Security-Policy-Report-Only

Die Direktive `report-uri` kann auch mit dem Response-Header {{httpheader("Content-Security-Policy-Report-Only")}} verwendet werden.
Mit diesem Header kann der Browser Verstöße zu Testzwecken melden, ohne sie zu blockieren.

Der HTTP-Header würde weitgehend gleich aussehen.

```http
Content-Security-Policy-Report-Only: default-src 'none'; style-src cdn.example.com; report-uri /_/csp-reports
```

Der Bericht wäre bis auf den Wert `"report"` für `disposition` und natürlich den Wert von `"original-policy"` identisch:

```json
{
  "csp-report": {
    "blocked-uri": "http://example.com/css/style.css",
    "disposition": "report",
    "document-uri": "http://example.com/signup.html",
    "effective-directive": "style-src-elem",
    "original-policy": "default-src 'none'; style-src cdn.example.com; report-uri /_/csp-reports",
    "referrer": "",
    "status-code": 200,
    "violated-directive": "style-src-elem"
  }
}
```

### Protokollierung von CSP-Verstößen

Angenommen, ein Server sendet Antworten mit dem folgenden `Content-Security-Policy`-Header:

```http
Content-Security-Policy: default-src https:; report-uri /csp-violation-report-endpoint/
```

Unter `/csp-violation-report-endpoint/` könnte beispielsweise ein PHP-Skript wie das folgende ausgeführt werden. Es protokolliert die JSON-Daten mit den Einzelheiten des Verstoßes und sendet eine E-Mail an einen Administrator, wenn der Verstoß der erste Eintrag in der Protokolldatei ist:

```php
<?php

// Start configure
$log_file = dirname(__FILE__) . "/csp-violations.log";
$log_file_size_limit = 1000000; // bytes - once exceeded no further entries are added
$email_address = "admin@example.com";
$email_subject = "Content-Security-Policy violation";
// End configuration

$current_domain = preg_replace("/www\./i", "", $_SERVER["SERVER_NAME"]);
$email_subject = $email_subject . " on " . $current_domain;

http_response_code(204); // HTTP 204 No Content

$json_data = file_get_contents("php://input");

// We pretty print the JSON before adding it to the log file
if (($json_data = json_decode($json_data))) {
  $json_data = json_encode(
    $json_data,
    JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES,
  );

  if (!file_exists($log_file)) {
    // Send an email
    $message =
      "The following Content-Security-Policy violation occurred on " .
      $current_domain . ":\n\n" .
      $json_data .
      "\n\nFurther CPS violations will be logged to the following log file, but no further email notifications will be sent until this log file is deleted:\n\n" .
      $log_file;
    mail(
      $email_address,
      $email_subject,
      $message,
      "Content-Type: text/plain;charset=utf-8",
    );
  } else if (filesize($log_file) > $log_file_size_limit) {
    exit(0);
  }

  file_put_contents($log_file, $json_data, FILE_APPEND | LOCK_EX);
}
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{HTTPHeader("Content-Security-Policy")}}
- {{HTTPHeader("Content-Security-Policy-Report-Only")}}
- {{CSP("report-to")}}
