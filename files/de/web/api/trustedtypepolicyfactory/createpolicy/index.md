---
title: "TrustedTypePolicyFactory: Methode createPolicy()"
short-title: createPolicy()
slug: Web/API/TrustedTypePolicyFactory/createPolicy
l10n:
  sourceCommit: 7efbaca51434b652347fbec19c2bab59fc747124
---

{{APIRef("Trusted Types API")}}{{AvailableInWorkers}}

Die Methode **`createPolicy()`** der Schnittstelle [`TrustedTypePolicyFactory`](/de/docs/Web/API/TrustedTypePolicyFactory) erstellt ein [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy)-Objekt, das die als `policyOptions` übergebenen Regeln implementiert.

## Syntax

```js-nolint
createPolicy(policyName, policyOptions)
```

### Parameter

- `policyName`
  - : Ein String mit dem Namen der Richtlinie.
- `policyOptions` {{optional_inline}}
  - : Benutzerdefinierte Funktionen zum Umwandeln von Strings in vertrauenswürdige Werte.
    - `createHTML(input[,args])`
      - : Eine Callback-Funktion in Form eines Strings, der Code enthält, der beim Erstellen eines [`TrustedHTML`](/de/docs/Web/API/TrustedHTML)-Objekts ausgeführt wird.
    - `createScript(input[,args])`
      - : Eine Callback-Funktion in Form eines Strings, der Code enthält, der beim Erstellen eines [`TrustedScript`](/de/docs/Web/API/TrustedScript)-Objekts ausgeführt wird.
    - `createScriptURL(input[,args])`
      - : Eine Callback-Funktion in Form eines Strings, der Code enthält, der beim Erstellen eines [`TrustedScriptURL`](/de/docs/Web/API/TrustedScriptURL)-Objekts ausgeführt wird.

### Rückgabewert

Ein [`TrustedTypePolicy`](/de/docs/Web/API/TrustedTypePolicy)-Objekt.

### Ausnahmen

- {{jsxref("TypeError")}}
  - : Wird ausgelöst, wenn Richtliniennamen durch die [Content-Security-Policy-Direktive `trusted-types`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/trusted-types) eingeschränkt sind und dieser Name nicht auf der Zulassungsliste steht.
- {{jsxref("TypeError")}}
  - : Wird ausgelöst, wenn der Name bereits verwendet wird und die [Content-Security-Policy-Direktive `trusted-types`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/trusted-types) `allow-duplicates` nicht verwendet.

## Beispiele

### Erstellen einer Richtlinie für HTML-Injection-Sinks

Der folgende Code erstellt eine Richtlinie mit dem Namen `"myEscapePolicy"` und einer für `createHTML()` definierten Funktion, die HTML bereinigt.

```js
const escapeHTMLPolicy = trustedTypes.createPolicy("myEscapePolicy", {
  createHTML: (string) => string.replace(/</g, "&lt;"),
});
```

### Erstellen einer Standardrichtlinie

Auf einer Website, auf der Trusted Types durch eine Content Security Policy erzwungen werden, deren Direktive [`require-trusted-types-for`](/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) auf `'script'` gesetzt ist, erwartet jeder Injection-Sink ein Trusted-Type-Objekt. Wird stattdessen ein String eingefügt, kommt eine [Standardrichtlinie](/de/docs/Web/API/Trusted_Types_API#the_default_policy) zum Einsatz.

Die Standardrichtlinie gibt eine Meldung in der Konsole aus, um Entwickler daran zu erinnern, diesen Teil der Anwendung so umzugestalten, dass er ein Trusted-Type-Objekt verwendet. Außerdem hängt sie Angaben zur Verwendung der Standardrichtlinie, zum Typ und zum Injection-Sink an den zurückgegebenen Wert an.

```js
trustedTypes.createPolicy("default", {
  createScriptURL(s, type, sink) {
    console.log("Please refactor.");
    return `${s}?default-policy-used&type=${encodeURIComponent(
      type,
    )}&sink=${encodeURIComponent(sink)}`;
  },
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
