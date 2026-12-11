---
title: "TrustedTypePolicyFactory: Methode createPolicy()"
short-title: createPolicy()
slug: Web/API/TrustedTypePolicyFactory/createPolicy
l10n:
  sourceCommit: 8996dd1af70d20893a3ff0cc040c11d9d1b6d30c
---

{{APIRef("Trusted Types API")}}{{AvailableInWorkers}}

Die Methode **`createPolicy()`** der Schnittstelle [`TrustedTypePolicyFactory`](/de/docs/Web/API/TrustedTypePolicyFactory) erstellt ein [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy)-Objekt, das die als `policyOptions` übergebenen Regeln implementiert.

## Syntax

```js-nolint
createPolicy(policyName, policyOptions)
```

### Parameter

- `policyName`
  - : Eine Zeichenfolge mit dem Namen der Richtlinie.
- `policyOptions` {{optional_inline}}
  - : Benutzerdefinierte Funktionen zum Umwandeln von Zeichenfolgen in vertrauenswürdige Werte.
    - `createHTML(input[,args])`
      - : Eine Callback-Funktion in Form einer Zeichenfolge, die Code enthält, der beim Erstellen eines [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Objekts ausgeführt wird.
    - `createScript(input[,args])`
      - : Eine Callback-Funktion in Form einer Zeichenfolge, die Code enthält, der beim Erstellen eines [`TrustedScript`](/de/docs/Web/API/TrustedScript)-Objekts ausgeführt wird.
    - `createScriptURL(input[,args])`
      - : Eine Callback-Funktion in Form einer Zeichenfolge, die Code enthält, der beim Erstellen eines [`TrustedScriptURL`](/de/docs/Web/API/TrustedScriptURL)-Objekts ausgeführt wird.

### Rückgabewert

Ein [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy)-Objekt.

### Ausnahmen

- {{jsxref("TypeError")}}
  - : Wird ausgelöst, wenn Richtliniennamen durch die [Content-Security-Policy-Direktive `trusted-types`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/trusted-types) eingeschränkt sind und dieser Name nicht auf der Zulassungsliste steht.
- {{jsxref("TypeError")}}
  - : Wird ausgelöst, wenn der Name bereits vergeben ist und die [Content-Security-Policy-Direktive trusted-types](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/trusted-types) nicht `allow-duplicates` verwendet.

## Beispiele

### Eine Richtlinie für HTML-Injection-Sinks erstellen

Der folgende Code erstellt eine Richtlinie namens `"myEscapePolicy"` mit einer für `createHTML()` definierten Funktion, die HTML bereinigt.

```js
const escapeHTMLPolicy = trustedTypes.createPolicy("myEscapePolicy", {
  createHTML: (string) => string.replace(/</g, "&lt;"),
});
```

### Eine Standardrichtlinie erstellen

Wenn auf einer Website Trusted Types über eine Content Security Policy erzwungen werden, deren Direktive [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) auf `'script'` gesetzt ist, akzeptieren alle Injection-Sinks nur Trusted-Type-Objekte. Wird eine Zeichenfolge an einen Injection-Sink übergeben, geschieht Folgendes:

- Wenn die Richtlinienfabrik eine [Standardrichtlinie](/de/docs/Web/API/Trusted_Types_API#the_default_policy) definiert hat, wird diese automatisch verwendet.
- Andernfalls löst der Browser einen Fehler aus.

Der folgende Code definiert eine Standardrichtlinie, die [`TrustedTypePolicy.createScriptURL()`](/de/docs/Web/API/TrustedTypePolicy/createScriptURL) implementiert. Die Implementierung gibt eine Meldung in der Konsole aus, um Entwickler daran zu erinnern, Trusted Types zu verwenden. Außerdem hängt sie Angaben zur Verwendung der Standardrichtlinie, zum Typ und zum Injection-Sink an den Rückgabewert an.

```js
trustedTypes.createPolicy("default", {
  createScriptURL(s, type, sink) {
    console.log("Please use trusted types.");
    return `${s}?default-policy-used&type=${encodeURIComponent(
      type,
    )}&sink=${encodeURIComponent(sink)}`;
  },
});
```

Wenn Code anschließend einem Sink, der eine [`TrustedScriptURL`](/de/docs/Web/API/TrustedScriptURL) akzeptiert (beispielsweise [`HTMLScriptElement.src`](/de/docs/Web/API/HTMLScriptElement/src)), eine Zeichenfolge zuweist, ruft der Browser `createScriptURL()` der Standardrichtlinie auf und verwendet dessen Rückgabewert:

```js
const scriptElement = document.createElement("script");
scriptElement.src = "https://cdn.example/script.js";
// Please use trusted types.
console.log(scriptElement.src);
// https://cdn.example/script.js?default-policy-used&type=TrustedScriptURL&sink=HTMLScriptElement%20src
```

Siehe auch [Die Standardrichtlinie](/de/docs/Web/API/Trusted_Types_API#the_default_policy). Beachten Sie, dass Standardrichtlinien nur während der Umstellung von älterem Code, der Eingaben direkt an Injection-Sinks übergibt, auf Code verwendet werden sollten, der Trusted Types ausdrücklich verwendet.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
