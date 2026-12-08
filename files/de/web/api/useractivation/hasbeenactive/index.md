---
title: "UserActivation: Eigenschaft hasBeenActive"
short-title: hasBeenActive
slug: Web/API/UserActivation/hasBeenActive
l10n:
  sourceCommit: a6ffd8652853633f4563bc8a653f200818d3b793
---

{{APIRef("HTML DOM")}}

Die schreibgeschützte Eigenschaft **`hasBeenActive`** der Schnittstelle [`UserActivation`](/de/docs/Web/API/UserActivation) gibt an, ob das aktuelle Fenster über eine {{Glossary("sticky_activation", "dauerhafte Benutzeraktivierung")}} verfügt.

## Wert

Ein boolescher Wert.

## Beschreibung

Der Wert ist `true`, wenn der Benutzer seit dem Laden der Seite mit ihr interagiert hat oder wenn die dauerhafte Aktivierung von der vorherigen Seite im selben Tab oder Frame übernommen wurde.
Das bedeutet, dass `hasBeenActive` auch dann `true` sein kann, wenn der Benutzer nicht mit der aktuellen Seite interagiert hat.
Weitere Informationen finden Sie unter [Dauerhafte Aktivierung](/de/docs/Web/API/UserActivation#sticky_activation) in [`UserActivation`](/de/docs/Web/API/UserActivation).

## Beispiele

### Prüfen, ob jemals eine Benutzeraktion ausgeführt wurde

Verwenden Sie die Eigenschaft `hasBeenActive`, um zu prüfen, ob die Seite über eine dauerhafte Aktivierung verfügt.

```js
if (navigator.userActivation.hasBeenActive) {
  // proceed with auto-playing an animation, for example
}
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`UserActivation`](/de/docs/Web/API/UserActivation)
- [`UserActivation.isActive`](/de/docs/Web/API/UserActivation/isActive)
- [Funktionen, die eine Benutzeraktivierung voraussetzen](/de/docs/Web/Security/Defenses/User_activation)
