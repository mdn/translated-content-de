---
title: "CookieChangeEvent: changed-Eigenschaft"
short-title: changed
slug: Web/API/CookieChangeEvent/changed
l10n:
  sourceCommit: 2d2abad854acffc31250e64cc22d58a26b1f228d
---

{{securecontext_header}}{{APIRef("Cookie Store API")}}

Die schreibgeschützte Eigenschaft **`changed`** der Schnittstelle [`CookieChangeEvent`](/de/docs/Web/API/CookieChangeEvent) gibt ein Array der geänderten Cookies zurück.

Cookies, die mit einem Ablaufdatum in der Vergangenheit erstellt wurden, sind darin nicht enthalten, da sie sofort gelöscht werden.

## Wert

Ein Array von Objekten, die die geänderten Cookies enthalten. Das Format jedes Cookie-Objekts entspricht dem Objekt, das von [`CookieStore.get()`](/de/docs/Web/API/CookieStore/get) zurückgegeben wird.

## Beispiele

In diesem Beispiel protokolliert der Event-Listener die Eigenschaft `changed` in der Konsole, wenn das Cookie gesetzt wird. Das erste Element des Arrays enthält ein Objekt, das das gerade gesetzte Cookie repräsentiert.

```js
cookieStore.addEventListener("change", (event) => {
  console.log(event.changed[0]);
});

const oneDay = 24 * 60 * 60 * 1000;
cookieStore.set({
  name: "cookie1",
  value: "cookie1-value",
  expires: Date.now() + oneDay,
  domain: "example.com",
});
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}
