---
title: PushManager
slug: Web/API/PushManager
l10n:
  sourceCommit: 7e06373508609bf607639a2c63b70c7cf215b186
---

{{ApiRef("Push API")}}{{SecureContext_Header}}{{AvailableInWorkers}}

Die Schnittstelle **`PushManager`** der [Push API](/de/docs/Web/API/Push_API) bietet die Möglichkeit, Benachrichtigungen von Drittanbieter-Servern zu empfangen und URLs für Push-Benachrichtigungen anzufordern.

Der Zugriff auf diese Schnittstelle erfolgt über die Eigenschaft [`ServiceWorkerRegistration.pushManager`](/de/docs/Web/API/ServiceWorkerRegistration/pushManager).

## Statische Eigenschaften

- [`PushManager.supportedContentEncodings`](/de/docs/Web/API/PushManager/supportedContentEncodings_static) {{ReadOnlyInline}}
  - : Gibt ein Array unterstützter Inhaltskodierungen zurück, mit denen die Nutzdaten einer Push-Nachricht verschlüsselt werden können.

## Instanzmethoden

- [`PushManager.getSubscription()`](/de/docs/Web/API/PushManager/getSubscription)
  - : Ruft ein bestehendes Push-Abonnement ab. Die Methode gibt ein {{jsxref("Promise")}} zurück, das mit einem [`PushSubscription`](/de/docs/Web/API/PushSubscription)-Objekt erfüllt wird, das Einzelheiten zu einem bestehenden Abonnement enthält. Besteht kein Abonnement, wird das Promise mit dem Wert `null` erfüllt.
- [`PushManager.permissionState()`](/de/docs/Web/API/PushManager/permissionState)
  - : Gibt ein {{jsxref("Promise")}} zurück, das mit dem Berechtigungsstatus des aktuellen `PushManager` erfüllt wird. Dieser ist entweder `'granted'`, `'denied'` oder `'prompt'`.
- [`PushManager.subscribe()`](/de/docs/Web/API/PushManager/subscribe)
  - : Meldet sich bei einem Push-Dienst an. Die Methode gibt ein {{jsxref("Promise")}} zurück, das mit einem [`PushSubscription`](/de/docs/Web/API/PushSubscription)-Objekt erfüllt wird, das Einzelheiten zu einem Push-Abonnement enthält. Ein neues Push-Abonnement wird erstellt, wenn für den aktuellen Service Worker noch kein Abonnement besteht.

## Beispiel

```js
this.onpush = (event) => {
  console.log(event.data);
  // From here we can write the data to IndexedDB, send it to any open
  // windows, display a notification, etc.
};

navigator.serviceWorker
  .register("serviceworker.js")
  .then((serviceWorkerRegistration) => {
    serviceWorkerRegistration.pushManager.subscribe().then(
      (pushSubscription) => {
        console.log(pushSubscription.endpoint);
        // The push subscription details needed by the application
        // server are now available, and can be sent to it using,
        // for example, the fetch() API.
      },
      (error) => {
        console.error(error);
      },
    );
  });
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Push API](/de/docs/Web/API/Push_API)
- [Service Worker API](/de/docs/Web/API/Service_Worker_API)
